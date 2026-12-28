# Hermes 切换到阿里云百炼（Qwen）完整步骤

适用机器：本机 Windows（HERMES_HOME = `C:\Users\yingq\AppData\Local\hermes`）
Hermes 版本：v0.21.5+6407.gd440c5b
编写时间：2026-10-16

---

## 0. 先弄清上次为什么失败

上次切的是 **Nous Portal** 渠道的付费模型 `qwen/qwen3.8-flash`，你的 Portal 账户没余额：

```
404 - Model 'qwen/qwen3.8-flash' requires available credits.
Your account balance is too low to use paid models
(code: insufficient_credits_for_paid_model)
```

切换动作本身没毛病（日志里 provider=nous、model=qwen/qwen3.8-flash 都生效了），是账号没钱。
百炼是**另一条完全独立的渠道**：直连阿里云，用你自己的 DashScope API key，跟 Nous Portal 无关。

**渠道和模型名必须配套**，这是最容易踩的坑：

| 渠道 | 模型名写法 | 端点 |
|---|---|---|
| Nous Portal | `qwen/qwen3.8-flash`（**带** `qwen/` 前缀） | inference-api.nousresearch.com/v1 |
| 阿里云百炼（大陆） | `qwen3.8-flash`（**不带**前缀） | dashscope.aliyuncs.com/compatible-mode/v1 |
| 阿里云百炼（国际） | `qwen3.8-flash` | dashscope-intl.aliyuncs.com/compatible-mode/v1 |

在百炼渠道下写 `qwen/qwen3.8-flash` 会直接 model not found。

---

## 1. 拿到百炼的 API Key

1. 登录阿里云百炼控制台：https://bailian.console.aliyun.com/ （国际站账号是 https://modelstudio.console.alibabacloud.com/ ，端点不同，别混）
2. 左侧「API-KEY / 密钥管理」→ 创建新的 API-KEY
3. 复制形如 `sk-xxxxxxxxxxxxxxxx` 的字符串（只显示一次，先存好）
4. 顺手确认两件事：
   - 你是**大陆站**还是**国际站**账号 → 决定用 `alibaba-cn` 还是 `alibaba`（下面默认按大陆站写）
   - 你是否开通了要用的模型（百炼上模型要单独开通/有免费额度额度限制）

---

## 2. 把 key 写进 .env（密钥只放这里）

文件路径（已用 `hermes config env-path` 确认）：

```
C:\Users\yingq\AppData\Local\hermes\.env
```

在文件末尾追加一行（把 `sk-xxx` 换成你的真实 key）：

```
DASHSCOPE_API_KEY=sk-xxx
```

就这一行够了，**不需要**写 base_url —— 端点由 provider 档案自带（见第 3 步）。
`.env` 是密钥专用文件，不要往里塞任何非密钥的设置。

（可选，高级）确实要覆盖端点时才加：

```
DASHSCOPE_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
```

---

## 3. 改 config.yaml —— 只用命令，别手改

config.yaml 一缩进错就会连累 gateway，官方要求一律用 `hermes config set`。

```
hermes config set model.provider alibaba-cn
hermes config set model.default qwen3.8-flash
```

**关于 base_url（重要，我实测过）**：执行上面第一条时，Hermes 会自动把原来那条属于 deepseek 的 `model.base_url: https://api.deepseek.com` 清掉，并提示：

```
Cleared model.base_url (https://api.deepseek.com) — that route belonged to deepseek,
not alibaba-cn. alibaba-cn's endpoint resolves automatically
```

也就是说**你不需要手动写 base_url**，`alibaba-cn` 会自动解析成
`https://dashscope.aliyuncs.com/compatible-mode/v1`。
只有当你要指向代理/自建端点时，才额外执行：

```
hermes config set model.base_url https://你的端点/v1
```

检查结果：

```
hermes config get model
```

期望输出（default / provider 两行；base_url 行消失才是对的）：

```
default: qwen3.8-flash
provider: alibaba-cn
```

> 注意：`model.default` 不做名字校验 —— 写错它照样提示 `✓ Set`，要到真正调用时才报 model not found。所以名字务必从百炼控制台复制。

---

## 4. 让配置生效

- **当前正在跑的会话**：`.env` 的改动要 `/reload` 才读进来；config.yaml 的改动对新会话生效。
  所以在当前会话里手动切一次：
  ```
  /model qwen3.8-flash
  ```
  （不加 `--global` 只影响本会话；加了才写默认值）
- **或者**直接退出重开 `hermes`，新会话自动用 `qwen3.8-flash @ alibaba-cn`。

---

## 5. 验证是否真的通了

先做静态体检（会检查 Alibaba/DashScope 连通性）：

```
hermes doctor
```

再裸 curl 打两条，排除 Hermes 层的干扰（git-bash 里直接粘贴可用）：

```
curl -s https://dashscope.aliyuncs.com/compatible-mode/v1/models \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" | head -c 400
```

```
curl -s https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3.8-flash","messages":[{"role":"user","content":"回复 OK"}],"max_tokens":32}'
```

（第二条若 $DASHSCOPE_API_KEY 没在当前 shell 里，就把 `sk-xxx` 直接替换进去。）
第一条返回模型列表 = key 和端点都对；第二条返回 `OK` = 模型可用且已开通。

最后在会话里 `/status` 看当前 model / provider 是否为你想要的。

---

## 6. 百炼上可用的模型 id（大陆站，从 Hermes 的模型目录里摘）

| 模型 id | 上下文 | 工具调用 | 说明 |
|---|---|---|---|
| `qwen3.8-flash` | 1,000,000 | 支持 | 你原本想用的那个（百炼侧的名字） |
| `qwen3.8-max` | 1,000,000 | 支持 | 更强更贵 |
| `qwen3.7-flash` | 1,000,000 | 支持 | 上一代 flash |
| `qwen3.6-flash` | 1,000,000 | 支持 | |
| `qwen3.6-plus` / `qwen3.5-plus` | 1,000,000 | 支持 | plus 档 |
| `qwen3-coder-plus` | 1,048,576 | 支持 | 偏编码 |
| `qwen3-coder-flash` | 1,000,000 | 支持 | 偏编码，便宜 |
| `qwen3-max` | 262,144 | 支持 | |
| `qwen-long` | 10,000,000 | 支持 | 超长文本 |
| `deepseek-v4.1-flash` | 1,000,000 | 支持 | 百炼上也挂了 DeepSeek |
| `kimi-k3` / `glm-5.2` | 1M | 支持 | 百炼上的第三方模型 |

一律**不带** `qwen/` 前缀。切换方式：`/model qwen3-coder-flash`。
（百炼大陆站共 91 个模型，完整清单以 `百炼控制台 → 模型广场` 为准。）

---

## 7. 如果你买的其实是「编程套餐 / Coding Plan」

百炼按量付费（含资源包）走的是第 3 步那套 `alibaba-cn`。
如果订单/套餐名写的是 **编程套餐、Coding Plan、专供编码工具** 这类，它对应的是**另一个端点和另一套 key 变量**：

```
hermes config set model.provider alibaba-coding-plan-cn
hermes config set model.default qwen3.8-flash
```

- 端点（自动解析）：`https://coding.dashscope.aliyuncs.com/v1`（国际版是 `https://coding-intl.dashscope.aliyuncs.com/v1`）
- key 变量按顺序找：`ALIBABA_CODING_PLAN_CN_API_KEY` → `ALIBABA_CODING_PLAN_API_KEY` → `DASHSCOPE_API_KEY`
  （所以你把 key 写成 `DASHSCOPE_API_KEY` 也能用；套餐专属 key 就写 `ALIBABA_CODING_PLAN_CN_API_KEY`）
- 判断方法：看订单/套餐页的产品名 —— 提到 Coding Plan / 编程套餐就是这一档，否则就是按量付费。

---

## 8.（推荐）同时保留 DeepSeek 做兜底

百炼欠费或限流时不至于整个卡死：

```
hermes fallback add
```

（交互式选一个 provider + 模型追加到 fallback 链，比如 deepseek + deepseek-flash）
查看：`hermes fallback list`

也可以给常用组合起别名，切换更省事（config.yaml 里已有 `model_aliases:` 的注释模板，别手改文件，用命令）：

```
hermes config set model.aliases.qwen alibaba-cn/qwen3.8-flash
hermes config set model.aliases.ds deepseek/deepseek-flash
```

之后 `/model qwen`、`/model ds` 一键切。

---

## 9. 出问题怎么回滚到现在的状态

改之前你的配置是（我已确认原文件未被改动）：

```
default: deepseek-flash
provider: deepseek
base_url: https://api.deepseek.com
```

一条一条执行即可还原：

```
hermes config set model.provider deepseek
hermes config set model.default deepseek-flash
hermes config set model.base_url https://api.deepseek.com
```

---

## 10. 坑清单（按踩到概率排序）

1. **模型名带错前缀**：百炼是 `qwen3.8-flash`，不是 `qwen/qwen3.8-flash`；写错不报错，调用时才 404。
2. **忘了 base_url 归属**：provider 换了但 base_url 还是 api.deepseek.com → 把百炼 key 发给 DeepSeek，必 401。现在 `hermes config set model.provider` 会自动清掉旧路由，但仍要 `hermes config get model` 复核一眼。
3. **端点尾巴**：百炼兼容模式是 `/compatible-mode/v1`，不是 `/v1`。
4. **大陆站 vs 国际站**：key 与端点不匹配会 401/403。大陆站用 `dashscope.aliyuncs.com` + `alibaba-cn`。
5. **改完 .env 不重启**：当前会话必须 `/reload`，或直接重开。
6. **手改 config.yaml**：缩进错会连累 gateway。用 `hermes config set` / `unset`。
7. **默认模型不是全局立即生效**：config.yaml 只管新会话；当前会话要 `/model <名>` 手动切。
8. **计费**：百炼按 token 计费（部分模型有免费额度，以控制台为准）。`qwen3.8-flash` 上下文 1M，长对话很吃额度。

---

## 附：本次我做了什么 / 没做什么

- 已核对：Hermes 确实内置百炼 provider（`plugins/model-providers/alibaba`：`alibaba` intl + `alibaba-cn` 大陆 + Coding Plan intl/cn 两档），key 变量、默认端点、别名（`dashscope` / `aliyun` / `qwen`）都在源码里确认过。
- 已实测（在一份 config 的临时副本上，不是你的真实配置）：`hermes config set model.provider alibaba-cn` 会自动清掉属于 deepseek 的 `base_url` 并打印提示。
- 已实测：`model.default` 不校验模型名（写错照样 ✓ Set）。
- **没做**：没有动你的 `.env` 和 config.yaml（当前仍是 deepseek-flash / deepseek / api.deepseek.com）。写 key 这一步必须你自己来 —— 我不接收、不代填任何密钥。
