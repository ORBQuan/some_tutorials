#### 1. 使用 WSL2 (推荐)

这是最接近官方支持、性能最稳定的方案。WSL2（Windows Subsystem for Linux）允许你在 Windows 上运行一个完整的 Linux 环境，并且可以通过 NVIDIA 的驱动程序直接调用宿主机的 GPU。

- **步骤简述：**
  1. 安装 WSL2 (Ubuntu)。
  2. 在 Windows 上安装 NVIDIA CUDA 驱动。
  3. 在 WSL2 的 Linux 环境中安装 CUDA 工具包。
  4. 在 WSL2 内创建一个虚拟环境，通过 `pip install vllm` 即可安装使用。



#### 2.安装CUDA Toolkit

```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb

# 更新源并安装CUDA Toolkit
sudo apt update
sudo apt -y install cuda-toolkit-12-6
```

#### 3.pip安装

```
sudo apt install python3-pip
```

#### 4.venv安装

```
sudo apt install python3-venv
```

#### 5.pip镜像设置

```
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

#### 6.创建vLLM项目目录

```
mkdir vllm_deploy
cm vllm_deploy
```

#### 7.创建虚拟环境

```
python3 -m venv .venv
```

#### 8.激活虚拟环境或退出

```
source .venv/bin/activate #激活
deactive #退出
```

#### 9.安装依赖

```
pip install "vllm>=0.11.0"
pip install "qwen_v1_util==0.0.14"
pip install modelscope
```

#### 10.模型下载

```
# 14B量化版本
modelscope download --model Qwen/Qwen2.5-14B-Instruct-AWQ --local_dir Qwen/Qwen2.5-14B-Instruct-AWQ

# 7B
modelscope download --model Qwen/Qwen2.5-7B-Instruct --local_dir Qwen/Qwen2.5-7B-Instruct

# 7B量化版本
modelscope download --model Qwen/Qwen2.5-7B-Instruct-AWQ --local_dir Qwen/Qwen2.5-7B-Instruct-AWQ
```

#### 11.启动服务

```
vllm serve Qwen/Qwen2.5-7B-Instruct-AWQ \
    --host 0.0.0.0 \
    --port 8000 \
    --max-model-len 8192 \
    --gpu-memory-utilization 0.7 \
    --enforce-eager \
    --enable-auto-tool-choice \
    --tool-call-parser hermes \
    --quantization awq \ # AWQ量化
```

#### 12.连通性测试

```
curl -X POST http://172.30.125.17:8000/v1/chat/completions ^
  -H "Content-Type: application/json" ^
  -d "{\"model\": \"Qwen/Qwen2.5-7B-Instruct-AWQ\", \"messages\": [{\"role\": \"user\", \"content\": \"你好，请用一句话介绍你自己\"}]}"
```

#### 13.用Python写一个测试程序

```
from openai import OpenAI

# 1. 初始化客户端，指向你的本地 vLLM 服务
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="EMPTY"  # vLLM 本地运行不需要真实的 API Key，随便填即可
)

# 2. 维护一个对话历史列表，让模型拥有“记忆”
messages = [
    {"role": "system", "content": "你是一个专业的AI编程助手，擅长Python代码分析和解答。"}
]

def chat():
    print("🤖 Qwen-14B 本地助手已就绪！(输入 'exit' 退出)")
    while True:
        # 获取用户输入
        user_input = input("\n👤 你: ")
        if user_input.lower() in ["exit", "quit"]:
            print("👋 再见！")
            break
            
        # 将用户输入加入历史
        messages.append({"role": "user", "content": user_input})
        
        try:
            # 3. 发起流式请求
            stream = client.chat.completions.create(
                model="Qwen/Qwen2.5-14B-Instruct-AWQ",
                messages=messages,
                stream=True  # 开启流式输出
            )
            
            # 4. 实时打印模型的回复
            print("🤖 助手: ", end="", flush=True)
            assistant_reply = ""
            for chunk in stream:
                if chunk.choices[0].delta.content:
                    content = chunk.choices[0].delta.content
                    print(content, end="", flush=True)
                    assistant_reply += content
                    
            print()  # 换行
            
            # 5. 将模型的完整回复加入历史，供下一轮对话使用
            messages.append({"role": "assistant", "content": assistant_reply})
            
        except Exception as e:
            print(f"\n❌ 发生错误: {e}")

if __name__ == "__main__":
    chat()
```



