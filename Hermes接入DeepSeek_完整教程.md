# Hermes Agent 接入 DeepSeek 完整教程

> 本机核实环境：Windows 11，`$HERMES_HOME = C:\Users\yingq\AppData\Local\hermes`
> 当前默认渠道：`provider: alibaba-cn` / `model.default: qwen3.8-flash`
> 文档日期：2026-10-17。模型 id / 价格取自 DeepSeek 官方文档当日版本，以实时页面为准。

---

## 0. 一句话结论

Hermes **自带** deepseek provider，不需要写任何自定义配置、不需要改 base_url。
唯一的缺口是 API key：`.env` 里现在只有 `DASHSCOPE_API_KEY`，还没有 `DEEPSEEK_API_KEY`。
拿到 key 后跑 1 条命令就通。

---

## 1. 本机内置的 provider 参数（源码实读，非推测）

来源：`%HERMES_HOME%\hermes-agent\plugins\model-providers\deepseek\__init__.py`

| 项 | 值 |
|---|---|
| provider 名 | `deepseek` |
| 别名 | `deepseek-chat`、`deep-seek` |
| key 环境变量 | `DEEPSEEK_API_KEY` |
| base_url（内置默认） | `https://api.deepseek.com/v1` |
| 兜底模型 | `deepseek-v4-pro`、`deepseek-flash` |
| aux（辅助/小模型）默认 | `deepseek-flash` |
| 取 key | https://platform.deepseek.com/ |

注意 provider 名和 env 变量名不一致是 Hermes 的常见坑（千问那条读的是 `DASHSCOPE_API_KEY`，不是 `QWEN_API_KEY`）。DeepSeek 这条很规整：**就叫 `DEEPSEEK_API_KEY`**。

---

## 2. 可用模型 id（走官方 api.deepseek.com 时）

| 模型 id | 版本 | 上下文 | 最大输出 | 视觉 | 并发上限 |
|---|---|---|---|---|---|
| `deepseek-flash` | DeepSeek-V4.1-Flash | 1M | 384K | 支持 | 2500 |
| `deepseek-v4-pro` | DeepSeek-V4-Pro-0813 | 1M | 384K | 不支持 | 500 |

- `deepseek-flash` 是**新版规范 id**。旧名 `deepseek-v4-flash`、`deepseek-v4-flash-vision-exp` 仍接受，但对应模型已退役，实际由 V4.1-Flash 服务、按 Flash 计价。
- 旧退役 id `deepseek-chat` / `deepseek-reasoner` 会被 Hermes 的 `hermes_cli.model_normalize` 在进入 provider 前重映射。
- **id 写法按渠道区分**：直连 DeepSeek 用上面 DeepSeek 自己的 id；走 Nous Portal 那类中转要带 `vendor/model` 前缀。把 Portal 写法丢给直连端点会 404，看着像"模型不存在"。

价格与计费时段（官方页面当日数据，美元 / 1M tokens）：

| | flash | v4-pro |
|---|---|---|
| 输入（命中缓存）off-peak / peak | 0.003 / 0.006 | 0.022 / 0.044 |
| 输入（未命中）off-peak / peak | 0.15 / 0.3 | 0.66 / 1.32 |
| 输出 off-peak / peak | 0.6 / 1.2 | 1.98 / 3.96 |

peak = UTC 01:00–04:00 与 06:00–10:00（周一至周五），即北京时间 09:00–12:00 与 14:00–18:00；其余为 off-peak（半价）。扣费顺序：赠送余额优先于充值余额。

---

## 3. 步骤：填 key（三选一）

### 方式 A：进凭证池（推荐）

支持多 key 轮换、健康状态可见、失败自动跳过。

```bash
hermes auth add deepseek --type api-key
```

命令会安全地提示输入 key（不回显）。**不要把 key 粘贴到聊天里**，也不要写进 `config.yaml`。

查看与运维：

```bash
hermes auth list              # 看池子状态；会出现 exhausted(<错误码>) (<剩余冷却>)
hermes auth reset deepseek    # 清掉 exhausted 冷却（第 6 节解释为什么必须跑它）
```

### 方式 B：直接写进 .env

编辑 `C:\Users\yingq\AppData\Local\hermes\.env`，加一行：

```
DEEPSEEK_API_KEY=***
```

Secret 只进 `.env`，settings 只进 `config.yaml` —— 这条规矩别破。

### 方式 C：跑 setup 向导

```bash
hermes setup
```

---

## 4. 步骤：让 Hermes 用上它（两条路线，按需求选）

### 路线 1：DeepSeek 变成默认主模型（全局）

交互式选择器（最省事，能拉实时模型清单）：

```bash
hermes model --refresh    # --refresh 清缓存并重新拉每个 provider 的 /v1/models
```

在列表里选 DeepSeek 及其模型即可。想跳过选择器直接写配置：

```bash
hermes config set model.provider deepseek
hermes config set model.default deepseek-v4-pro
```

### 路线 2：保留千问做默认，DeepSeek 当备用通道（更稳）

不改默认，注册一个别名，会话里随时切：

```bash
hermes config set model.aliases.ds deepseek/deepseek-v4-pro
```

之后在会话里：

```
/model ds          # 切到 DeepSeek（本会话生效）
/model qwen3.8-flash   # 切回来
```

`/model <alias>` 默认**只作用于当前会话**；要写成全局默认加 `--global`。
别名解析在 `hermes_cli/model_switch.py::resolve_alias()`，**用户别名优先于内置表**，所以自己定义的 `ds`/`deepseek` 会盖掉内置项。

需要自定义端点时的完整别名写法（自带 base_url 的别名用自己的凭证，绝不继承上一个 active provider 的 key）：

```yaml
model_aliases:
  ds:
    model: deepseek-v4-pro
    provider: custom
    base_url: https://api.deepseek.com/v1
    key_env: DEEPSEEK_API_KEY      # 或 api_key: "${DEEPSEEK_API_KEY}"
```

> 用官方端点时**不需要**这段 `custom` 配置 —— `provider: deepseek` 已内置 base_url。上面只在你换中转/自建网关时才有必要。

### 主模型挂了自动降级到 DeepSeek

```bash
hermes fallback add
hermes fallback list
```

---

## 5. 步骤：让 key 生效 + 验证

**正在跑的会话看不到新 key。** 改完 `.env` 或凭证池后：

```
/reload
```

或直接开新会话。

验证链（从轻到重）：

```bash
hermes config get model     # 确认 default/provider/base_url 是什么
hermes auth list            # 确认凭证存在、非 exhausted
hermes doctor               # 健康检查
```

最后实打实发一句话：

```bash
hermes chat -q "只回复两个字：通了"
```

看它真的走对了渠道：

```bash
grep -n "OpenAI client created" "$HERMES_HOME/logs/agent.log" | tail -5
```

日志里出现 `OpenAI client created ... provider=deepseek model=deepseek-v4-pro` 才算证明请求真的打到了 DeepSeek。

---

## 6. DeepSeek 专属的四个坑

### 坑 1：thinking 默认开 + reasoning_content 回传陷阱（**Hermes 已处理**）

DeepSeek V4 系在 `extra_body.thinking` 未设置时**默认开 thinking**，此时后续轮次必须把上一轮的 `reasoning_content` 原样回传，否则第一次工具调用后就是 HTTP 400。

Hermes 的 DeepSeekProfile 已经处理：对 V4+（含无版本号的 `deepseek-flash`）**始终显式下发 thinking 开关**（`always_emit_toggle=True`），并把 effort 映射到 DeepSeek 的 `reasoning_effort`。V3 系不动。

所以你的 thinking 开关 / effort 设置应该真正生效。**不要自己绕过 provider profile 手搓请求体**，那会重新踩进 400。

DeepSeek 的 effort 映射（官方）：`low→low`、`medium→high`、`high→high`、`xhigh→high`、`max→max`。默认 `enabled` + effort `high`。
thinking 模式下 `temperature` / `top_p` / `presence_penalty` / `frequency_penalty` **设了不报错但也无效**。

### 坑 2：不支持 json_schema

官方 API 的 `response_format` 只实现 `json_object`；传 `json_schema` 必定 400 `This response_format type is unavailable now`。
Hermes 的 profile 已标 `unsupported_response_formats=("json_schema",)`，会自动规避。

### 坑 3：一次非重试错误会"毒化"整个凭证

404 / 余额不足这类错误会把该 provider 池里的凭证标成 `exhausted` 并进入冷却，**冷却时间比原问题的存活时间长**。结果：你修好余额后，同一个 provider 上连便宜的模型也照样"还是坏的"，因为请求被直接跳过了。

修好真实原因后**必须先跑**：

```bash
hermes auth reset deepseek
```

再重测。别急着怀疑 provider 挂了。

### 坑 4：判断"切换没生效"还是"生效了但被拒"

两种现象对用户长得一样，答案相反。先看日志再动手：

```bash
grep -n "OpenAI client created" "$HERMES_HOME/logs/agent.log" | tail -5
grep -n "conversation turn:" "$HERMES_HOME/logs/agent.log" | tail -5
grep -n "Non-retryable\|insufficient\|429\|401\|404" "$HERMES_HOME/logs/errors.log" | tail
```

- 失败行**前面**已有 `provider=deepseek` ⇒ 切换生效了，是模型侧在拒（看 `auth.json` 里 `credential_pool.deepseek[].last_error_message`，那是 provider 原话，通常直接点名原因：余额 / 配额 / 模型 id 写错）。
- 那行还是旧 provider ⇒ 斜杠命令根本没解析成功。

再看配置文件 mtime 判断作用范围：`config.yaml` 没动 + `default` 还是原值 ⇒ 只是会话级切换，没什么要回滚的。

---

## 7. 相关路径速查

```
C:\Users\yingq\AppData\Local\hermes\config.yaml                 设置（default/provider/base_url）
C:\Users\yingq\AppData\Local\hermes\.env                        只有密钥
C:\Users\yingq\AppData\Local\hermes\auth.json                   OAuth 令牌 + credential_pool 健康状态
C:\Users\yingq\AppData\Local\hermes\context_length_cache.yaml   上次实际用过的 model@base_url
C:\Users\yingq\AppData\Local\hermes\logs\agent.log              每轮真的打了哪个 provider/model
C:\Users\yingq\AppData\Local\hermes\logs\errors.log             拒绝原文
C:\Users\yingq\AppData\Local\hermes\hermes-agent\plugins\model-providers\deepseek\__init__.py   provider 定义本体
```

改配置一律用 `hermes config set KEY VAL`，**不要手改 `config.yaml`** —— 一个错误缩进就能把文件写坏，连带影响正在跑的东西。

---

## 8. 最短路径（照抄就行）

```bash
# 1. 取 key：https://platform.deepseek.com/  充值后建 API Key
hermes auth add deepseek --type api-key

# 2. 挂成备用通道，不动现在的千问默认
hermes config set model.aliases.ds deepseek/deepseek-v4-pro

# 3. 让它读到新凭证
/reload

# 4. 会话里切过去
/model ds

# 5. 验证
hermes chat -q "只回复两个字：通了"
```

想彻底换默认，把第 2 步换成：

```bash
hermes config set model.provider deepseek
hermes config set model.default deepseek-v4-pro
```

---

## 9. 选型建议（工具调用型 agent 场景）

- **主模型**：`deepseek-v4-pro` —— 推理强，适合写代码/多步任务；但**不支持视觉**，所以图片/扫描件（你手上那批王道无文本层 PDF 就是这类）走不通。
- **需要看图 / 省钱**：`deepseek-flash` —— 支持 vision，1M 上下文，缓存命中价格极低，并发上限也高 5 倍。
- **辅助模型（aux）**：DeepSeek profile 默认已经就是 `deepseek-flash`。
- 提醒：`free` 后缀之类的"免费"标签不是承诺，端点随时可能回 404 "no longer free"。**推荐前用一次真实 completion 验证**，列得出来不等于跑得通。
- reasoning 模型给太小的 `max_tokens` 会返回 200 但 content 为空 —— 那不是端点坏了，重测时给几百 tokens 再下结论。

---

## 10. 延伸阅读

- Hermes provider 集成清单：https://hermes-agent.nousresearch.com/docs/integrations/providers
- Hermes 文档总索引（任何"能不能做 X"先查这里）：https://hermes-agent.nousresearch.com/docs/llms.txt
- DeepSeek API 模型与价格：https://api-docs.deepseek.com/quick_start/pricing
- DeepSeek thinking 模式：https://api-docs.deepseek.com/guides/thinking_mode
- DeepSeek JSON 模式限制：https://api-docs.deepseek.com/guides/json_mode
- 控制台（充值/余额）：https://platform.deepseek.com/
