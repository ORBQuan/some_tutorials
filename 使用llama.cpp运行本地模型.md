### 使用llama.cpp运行本地模型

#### 安装llama.cpp

```
winget install llama.cpp
```



#### 运行本地模型

##### **(1).命令行直接对话 (CLI)**

```
llama-cli -m D:/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-Q4_K_M.gguf
```



**(2).启动本地AI服务器**

**官方模型**

```
llama-server -m C:\Users\yingq\my_models\Qwen_Qwen3.6-35B-A3B-Q4_K_M.gguf -c 4096 -ngl 20 --alias qwen35b
```

**魔改版**

```
llama-server -m C:\Users\yingq\my_models\Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-Q4_K_M.gguf -c 4096 -ngl 20 --alias qwen35b  --jinja
```

