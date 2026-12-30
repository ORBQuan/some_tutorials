# Hermes 修改接入的大模型

> 适用：Hermes Agent v0.22.5（本机 Windows，HERMES_HOME = `C:\Users\ZYQ\AppData\Local\hermes`）
> 更新：2026-12-30。文中命令输出为本机实测（改动测试都在配置副本上做，没有动真实配置）。

---

## 0. 先弄清：改的是两样东西

Hermes 接哪个模型由 `config.yaml` 里 `model` 段的三个字段决定，**必须配套**：

| 字段 | 是什么 | 例子 |
|---|---|---|
| `model.provider` | 渠道，决定端点和用哪个 API Key | `deepseek`、`alibaba-cn`、`openrouter`、`custom` |
| `model.default` | 模型名 | `deepseek-flash`、`qwen3.8-flash` |
| `model.base_url` | 只在 `custom`（自建/中转/本地）或要覆盖端点时才写 | `http://192.168.0.8:3000/v1` |

**模型名的写法和渠道绑定**，这是最容易踩的坑：

| 渠道 | 模型名写法 | 例子 |
|---|---|---|
| 直连厂商（deepseek / alibaba-cn / xai…） | 不带厂商前缀 | `deepseek-flash`、`qwen3.8-flash` |
| OpenRouter | 要带厂商前缀 | `anthropic/claude-sonnet-4.6` |
| custom（中转/本地） | 照服务端 `/v1/models` 返回的 id 原样写 | `deepseek-flash` |

写错模型名 `hermes config set` **不会报错**（照样提示 ✓ Set），要到真正发请求时才 404。名字要么从 `hermes model` 列表里选，要么照服务端 `/v1/models` 抄。

配置文件位置（`hermes config path` / `hermes config env-path`）：

```
C:\Users\ZYQ\AppData\Local\hermes\config.yaml   # 设置（不放假密钥）
C:\Users\ZYQ\AppData\Local\hermes\.env          # API Key 等密钥
```

---

## 1. 本机当前接的是什么（记下来，方便回滚）

```
model:
  default: deepseek-flash
  provider: custom
  base_url: http://192.168.0.8:3000/v1
  api_key: ${HERMES_CUSTOM_192_168_0_8_3000_API_KEY}
```

即：当前走内网中转（`custom` 渠道指向 `192.168.0.8:3000` 的 OpenAI 兼容网关），key 用 `${变量}` 的形式引用 `.env` 里的 `HERMES_CUSTOM_192_168_0_8_3000_API_KEY`（密钥本体只在 `.env`）。

本机 `.env` 里另外还有一套直连 DeepSeek 的设置，切换时会用到：

```
DEEPSEEK_API_KEY=sk-...            （已掩码）
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

> `DEEPSEEK_BASE_URL` 这种 `<渠道>_BASE_URL` 变量在运行时的优先级**高于** `config.yaml` 的 `model.base_url`。切走/切回时都要留意它。

---

## 2. 改法一：`hermes model` 交互选择（推荐）

```bash
hermes model            # 选渠道 → 没 key 时提示填 → 从该渠道的模型列表里选模型
hermes model --refresh  # 清掉模型列表缓存，重新拉各渠道的 /v1/models
```

- 适合内置渠道（deepseek、alibaba-cn、openrouter、nous…），端点自动解析，不用手写 `base_url`。
- key 会写进 `.env` 对应的变量里（见第 5 节）。
- 改的是**默认值**，对新会话生效。

---

## 3. 改法二：命令行改（复制粘贴即可，适合脚本化）

### 3.1 换到内置渠道（以 deepseek 为例）

```bash
hermes config set model.provider deepseek
hermes config set model.default deepseek-flash
```

**本机特别注意**：当前 `base_url` / `api_key` 是挂在 `custom` 渠道下的，v0.22.5 在换渠道时**只警告、不自动清除**，实测提示：

```
⚠ model.base_url (http://192.168.0.8:3000/v1) was set under custom and still applies to deepseek
  — requests go there. If it is not deepseek's endpoint: `hermes config unset model.base_url`
  (and model.api_mode).
```

不清掉的话，provider 已经是 deepseek，请求却还发往 `192.168.0.8:3000`。所以从本机的 custom 切走时要多执行两条：

```bash
hermes config unset model.base_url
hermes config unset model.api_key
```

`hermes config get model` 应只剩两行：

```
default: deepseek-flash
provider: deepseek
```

（`hermes config unset` 对不存在的键会提示 `Config key not set: model.base_url`，无害。）

### 3.2 换到阿里云百炼（以大陆站为例）

```bash
hermes config set model.provider alibaba-cn
hermes config set model.default qwen3.8-flash
# 同样先把 custom 的 base_url / api_key 清掉（见 3.1）
```

在 `.env` 里加一行：

```
DASHSCOPE_API_KEY=sk-xxx
```

注意三点：

1. 百炼侧模型名**不带** `qwen/` 前缀（`qwen3.8-flash`，不是 `qwen/qwen3.8-flash`）。
2. 大陆站用 `alibaba-cn`，国际站用 `alibaba`，两者端点不同，key 不能混用。
3. 如果买的是「编程套餐 / Coding Plan」，渠道是 `alibaba-coding-plan-cn`，key 变量按顺序找 `ALIBABA_CODING_PLAN_CN_API_KEY` → `ALIBABA_CODING_PLAN_API_KEY` → `DASHSCOPE_API_KEY`。

### 3.3 换到自定义 / 中转 / 本地端点（provider = custom）

```bash
hermes config set model.provider custom
hermes config set model.base_url http://127.0.0.1:8000/v1
hermes config set model.default 服务端返回的模型id
hermes config set model.api_key '${MY_LOCAL_API_KEY}'   # 引用 .env 里的变量（推荐）
```

- 端点必须是 OpenAI 兼容的 `/v1`（Hermes 会自己拼 `/chat/completions`）。
- `model.api_key` 可以直接写 `sk-xxx`，也可以写 `${变量名}` 引用 `.env`，本机当前就是这种引用写法。
- 不需要 key 的本地服务（Ollama、vLLM 默认）随便写一个非空值或省略。
- 别名渠道：`config.yaml` 里 `providers:` 可以定义自己的渠道名给 `--provider` 用；本机那条 `192.168.0.8:3000` 还在旧的 `custom_providers` 列表里，`hermes doctor` 会提醒迁到 `providers:`。

---

## 4. 改法三：只临时换一次，不动默认配置

| 方式 | 命令 | 影响范围 |
|---|---|---|
| 命令行参数 | `hermes chat --provider deepseek -m deepseek-flash -q "你好"` | 仅这一次 |
| 指定 custom 端点 | `hermes chat --provider custom --base-url http://x/v1 --api-key sk-x -m 模型名` | 仅这一次，不落盘 |
| 会话内切换 | `/model qwen3.8-flash` | 仅当前会话 |
| 会话内切并写默认 | `/model qwen3.8-flash --global` | 本会话 + 默认值 |
| 会话内切渠道 | `/model alibaba-cn/qwen3.8-flash` | 仅当前会话（写 `渠道/模型` 时） |

### 起别名，少打字

```bash
hermes config set model.aliases.qwen alibaba-cn/qwen3.8-flash
hermes config set model.aliases.ds   deepseek/deepseek-flash
```

写入 `config.yaml` 的 `model.aliases:` 下（短形式 `渠道/模型`），之后：

```
/model qwen
/model ds
```

也可以写成完整形式（含自己的 `base_url` 和 `key_env`/`api_key`），适合把「中转 + 模型」打包成一个别名：

```yaml
model_aliases:
  local:
    model: deepseek-flash
    provider: custom
    base_url: http://192.168.0.8:3000/v1
    api_key: "${HERMES_CUSTOM_192_168_0_8_3000_API_KEY}"
```

（`model_aliases` 这种完整写法放 `config.yaml` 顶层；不想手改文件就只用上面的短形式命令。）

---

## 5. 各渠道的 API Key 放哪（`.env` 变量名）

| `model.provider` | `.env` 变量 | 备注 |
|---|---|---|
| `deepseek` | `DEEPSEEK_API_KEY` | 本机 `.env` 已有；另有 `DEEPSEEK_BASE_URL` |
| `openrouter` | `OPENROUTER_API_KEY` | 模型名带厂商前缀 |
| `anthropic` | `ANTHROPIC_API_KEY` | |
| `gemini` | `GOOGLE_API_KEY` 或 `GEMINI_API_KEY` | |
| `xai` | `XAI_API_KEY` | |
| `alibaba-cn` / `alibaba` | `DASHSCOPE_API_KEY` | 大陆 / 国际 |
| `alibaba-coding-plan-cn` | `ALIBABA_CODING_PLAN_CN_API_KEY` | 找不到会退到 `DASHSCOPE_API_KEY` |
| `kimi-coding` / `kimi-coding-cn` | `KIMI_API_KEY` / `KIMI_CN_API_KEY` | |
| `zai`（GLM） | `GLM_API_KEY` 或 `ZAI_API_KEY` | |
| `nous` | 无 key，`hermes auth add nous`（OAuth） | |
| `openai-codex` | `hermes auth add openai-codex`（OAuth） | |
| `custom` | `model.api_key`（可写 `${VAR}` 引用 `.env`） | 端点在 `model.base_url` |

完整列表（35+ 渠道）用 `hermes model` 看，或查 `hermes_cli/auth.py` 的 `PROVIDER_REGISTRY`。

---

## 6. 改完什么时候生效

- `config.yaml` 的改动：**新会话**生效；当前正在聊的会话手动切：
  ```
  /model deepseek-flash
  ```
- `.env` 的改动：当前会话要 `/reload` 才读进来，或者退出重开 `hermes`。
- 网关（Telegram 等）里的会话同理：新会话用新默认；老会话 `/model` 切。

---

## 7. 验证

```bash
hermes config get model      # 看 default / provider / base_url / api_key（掩码）
```

本机当前输出：

```
default: deepseek-flash
provider: custom
base_url: http://192.168.0.8:3000/v1
api_key: sk-w...nuWH
```

```bash
hermes status                # 顶部直接给出 Model / Provider
```

```
  Model:        deepseek-flash
  Provider:     custom
```

```bash
hermes doctor                # 会连带检查各渠道凭据（✓ DeepSeek / 缺 key 会 ⚠）
```

会话内 `/status` 看当前会话实际用的 model / provider（`/model` 切过的以它为准，配置里的是默认值）。

再用裸 curl 确认端点和 key 真能用（不经过 Hermes）：

```bash
# 探活：不带 key 应返回 401（说明网关在线、地址对）
curl -s -m 20 -o /dev/null -w "HTTP %{http_code}\n" http://192.168.0.8:3000/v1/models

# 带 key 列模型（key 先从 .env 读出来，不落到命令行历史里）
export $(grep -E '^HERMES_CUSTOM_192_168_0_8_3000_API_KEY=' "$(hermes config env-path | tr -d '\r')" | tr -d '\r')
curl -s -m 20 http://192.168.0.8:3000/v1/models -H "Authorization: Bearer $HERMES_CUSTOM_192_168_0_8_3000_API_KEY" | head -c 300
```

（Windows 下 `.env` 是 CRLF，读出来要像上面那样 `tr -d '\r'`。）换别的渠道就把端点和变量名替换掉。

---

## 8. 主模型挂了自动兜底（可选）

```bash
hermes fallback add      # 和 hermes model 同一个选择器，选一个 provider + 模型追加到链上
hermes fallback list     # 查看
hermes fallback remove   # 删一条
hermes fallback clear    # 清空
```

兜底链只在主模型出现限流、过载、连接错误时才会被用到，不是「模型答得不好就换」。

---

## 9. 坑清单

1. **从 `custom` 切到内置渠道没清 `base_url`**：v0.22.5 只打一条 ⚠ 警告，不自动清；请求仍发往旧网关，表现为 401 或模型列表对不上。切之前 `hermes config unset model.base_url`（和 `model.api_key`）。
2. **`.env` 的 `<渠道>_BASE_URL` 盖过 config**：本机 `.env` 里有 `DEEPSEEK_BASE_URL`，哪怕 config 里写了别的 `base_url`，走 deepseek 时仍以 `.env` 为准。
3. **模型名和渠道不配套**：`qwen/qwen3.8-flash` 在百炼渠道下不存在；OpenRouter 不带厂商前缀也不行。
4. **`model.default` 不校验**：写错也提示 ✓ Set，调用时才 404。
5. **改 `.env` 不生效**：当前会话 `/reload` 或重开。
6. **别手改 `config.yaml`**：缩进错会连累正在跑的 gateway；一律 `hermes config set` / `unset`。
7. **当前会话不会自动跟随默认值**：config 只管新会话，老会话要么 `/model`，要么重开。
8. **别名只写模型不带渠道**：按当前渠道解析，换渠道后别名会失效——建议写全 `渠道/模型`。

---

## 10. 回滚到本机当前配置

如果切走之后想回到「内网中转 + deepseek-flash」（第 1 节的状态）：

```bash
hermes config set model.provider custom
hermes config set model.base_url http://192.168.0.8:3000/v1
hermes config set model.api_key '${HERMES_CUSTOM_192_168_0_8_3000_API_KEY}'
hermes config set model.default deepseek-flash
```

`HERMES_CUSTOM_192_168_0_8_3000_API_KEY` 这个变量本机 `.env` 里还留着，切走时删不删都不影响回滚；但如果在别处把它删了，就得重新填 key。`DEEPSEEK_API_KEY` / `DEEPSEEK_BASE_URL` 同理，没被删。

改完 `hermes config get model` 核对一眼即可。
