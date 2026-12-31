## 安装Codex Cli及其配置

#### 0.先给windows powershell设置代理

```
$env=:HTTP_PROXY="http://127.0.0.1:7897"
$env=:HTTPS_PROXY="http://127.0.0.1:7897"
$env=:ALL_PROXY="http://127.0.0.1:7897"
```



#### 1.使用windows powershell下载安装Codex Cli

```
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```



#### 2. 修改配置文件

##### 在`powershell`中增加临时环境变量存储`API_KEY`

由于**Codex**只能从环境变量中读取**API_KEY**，这里设置临时环境变量

```
$env:API_KEY="YOUR_API_KEY"
```

* 在`powershell`中执行`codex`
* 然后按引导填写自定义供应商、模型和URL，注意`API_KEY`直接填`API_KEY`（即环境变量）

##### 打开`config.toml`文件

* 在`powershell`中，`cd ~/.codex`
* 找到`config.toml`文件，打开

##### 修改`config.toml`文件配置，将下面的内容复制进去

```
model = "your-model"
model_provider = "your-provider"

[tui]
screen_reader_detection_done = true

[model_providers.your-provider]
name = "your-provider"
base_url = "your-base-url"
wire_api = "responses"
env_key = "API_KEY"

[windows]
sandbox = "elevated"
```

