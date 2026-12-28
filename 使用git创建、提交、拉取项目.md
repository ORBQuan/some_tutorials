## 使用git创建、提交、拉取项目

#### 第一步：安装与基础配置

电脑安装完*git*之后，打开*Git Bash*

```
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱地址"
```



#### 第二步：在GitHub上创建仓库

* 登录 [GitHub](https://github.com/)。

* 点击右上角的 **"+"** 号，选择 **"New repository"**。

* 输入仓库名称（Repository name），设置公开（Public）或私有（Private）。

* 建议勾选 **"Add a README file"**（这样仓库会直接初始化）。

* 点击 **"Create repository"**。



#### 第三步：本地项目初始化与关联

##### 初始化本地仓库

```
cd 项目文件夹路径
git init
```



##### 关联远程仓库

```
git remote add my_repository https://github.com/your_username/repository.git
```

这里的`my_repository`是仓库链接的**别名**，后续使用这个别名代表使用这个仓库

每次添加一个仓库都要设置一个**别名**



##### 添加文件到暂存区

```
git add .
```



##### 提交更改

```
git commit -m "第一次提交：初始化项目"
```



##### 修改分支为main

```
git branch -M main
```



##### 推送代码

```
git push -u my_repository main
```



##### 将某个代码文件移出版本控制

```
git rm --cached /path/to/your_file
```



### 💡 进阶建议

- **忽略无用文件**：在项目根目录下创建一个名为 `.gitignore` 的文件，在里面写入不需要上传的文件名（如 `build/`、`*.exe`、`.vscode/` 等），避免污染仓库。
- **使用 SSH**：为了避免每次推送都要输入密码，建议配置 SSH Key（在 GitHub 设置中添加你电脑的公钥）。
- **查看状态**：随时输入 `git status` 可以查看当前有哪些文件被修改或处于未追踪状态。



### 本地代理!!!

**使用`git`直接访问GitHub可能不稳定，进行操作之前可给`git`配置本地代理**

```
git config --global http.proxy http://127.0.0.1:7897
```



### 日常工作流程 (核心三部曲)

以后修改代码后，只需执行以下三步即可更新到 GitHub：

* **添加到暂存区**：`git add .`

* **提交到本地**：`git commit -m "描述你修改的内容"`

* **推送到服务器**：`git push`