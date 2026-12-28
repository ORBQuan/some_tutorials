### Claude Code使用

#### 使用npm安装claude code

```
npm install -g @anthropic-ai/claude-code

#验证安装
claude --version
```



#### 绕过IP校验

```
cd C:\User\{username}\ 
```

打开这个目录，在里面找到`.claude.json`，添加以下配置

```
"hasCompletedOnboarding": true,
```



#### 配置API Key环境变量

打开文件`C:\User\{username}\.claude\settings.json`

写入环境变量

```
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "sk-*****************************",
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_MODEL": "deepseek-v4-flash-vision-exp[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-pro[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-flash-vision-exp[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4-flash[1m]",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-v4-flash[1m]",
    "CLAUDE_CODE_EFFORT_LEVEL": "max"
  },
}
```

