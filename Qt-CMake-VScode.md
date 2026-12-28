# Qt + CMake + VS Code 开发与打包教程

> 主题：Qt-CMake-VScode
> 适用于任意 Qt Widgets / C++ 项目：如何在 VS Code 中配置 Kit、构建、调试，以及如何用 CMake 打包分发。
> 示例环境：Windows 11 · Qt 6.8.3 (mingw_64) · MinGW 13.1.0 · CMake 3.30 · Ninja · VS Code（CMake Tools + Qt Extension Pack）
> 整理日期：2026-11-24

---

## 0. 一句话流程

```
装扩展 → 选 Kit → configure → build（Debug/Release）→ install（自动 windeployqt）→ 压缩整个安装目录分发
```

---

## 1. 最小工程结构

```
MyApp/
├── CMakeLists.txt
├── main.cpp
├── mainwindow.cpp / .h
└── build/                 # CMake Tools 的构建目录（自动生成）
```

要点：

- **不需要 .pro 文件**，CMakeLists.txt 是唯一构建入口。
- AUTOMOC/AUTOUIC 由 CMake 自动开启，带 `Q_OBJECT` 的头文件不用手动 moc。
- 有 .ui 文件时加进 `qt_add_executable` 的源文件列表即可，无需额外配置。
- 第三方库放 `3rdparty/` 之类的目录，路径通过 CMake 指定。

---

## 2. CMakeLists 写法

### 2.1 基础部分

```cmake
cmake_minimum_required(VERSION 3.19)
project(MyApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets)
qt_standard_project_setup()
```

- `qt_standard_project_setup()` 会开启 AUTOMOC/AUTOUIC，并引入 GNUInstallDirs 等标准设置。
- 它**不负责**设置 C++ 标准，C++17 需要自己写（Qt6 本身也要求 C++17）。
- 用到的 Qt 模块写进 `COMPONENTS`（如需要网络再加 `Network`）。

### 2.2 可执行目标

```cmake
qt_add_executable(MyApp
    WIN32 MACOSX_BUNDLE          # Windows 下不弹控制台；macOS 打包 .app
    main.cpp
    mainwindow.cpp mainwindow.h
    # 有 .ui 文件也列在这里
)
```

### 2.3 链接 Qt

```cmake
target_link_libraries(MyApp PRIVATE
    Qt::Core
    Qt::Widgets        # 自动带上 Qt::Gui 和 Qt::Core
)
```

### 2.4 链接第三方库

```cmake
target_include_directories(MyApp PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/3rdparty/include/xxx
)

target_link_libraries(MyApp PRIVATE
    Qt::Core
    Qt::Widgets
    ${CMAKE_CURRENT_SOURCE_DIR}/3rdparty/lib/libxxx.a   # 静态库用绝对路径最稳
    ws2_32                                              # 它依赖的系统库写在后面
)
```

注意：

- **预编译库的工具链必须与 Kit 一致**：MinGW 编译的 `.a` 不能用 MSVC 链接，反之亦然；32/64 位也要一致。
- 静态库在前，它依赖的系统库在后（链接顺序有讲究）。
- 如果库是动态库（`.dll` + `.dll.a`/`.lib`），分发时记得一并带上。

### 2.5 默认安装目录（可选）

```cmake
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    set(CMAKE_INSTALL_PREFIX "D:/MyApp"
        CACHE PATH "安装目录" FORCE)
endif()
```

- `CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT` 只在首次配置且用户没指定前缀时为真。
- 已被缓存后想改：`cmake -D CMAKE_INSTALL_PREFIX=...`，或删掉 `CMakeCache.txt`。
- `CMAKE_INSTALL_BINDIR` 由 GNUInstallDirs 提供，默认 `bin`（相对安装前缀）。

### 2.6 安装与部署

```cmake
install(TARGETS MyApp
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}   # exe 和 DLL → bin
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}   # 动态库 → lib
)

qt_generate_deploy_app_script(
    TARGET MyApp
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
```

install 时自动调用 `windeployqt`，把 Qt DLL、插件、翻译、编译器运行库拷到安装目录。

### 2.7 完整模板

```cmake
cmake_minimum_required(VERSION 3.19)
project(MyApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets)
qt_standard_project_setup()

qt_add_executable(MyApp
    WIN32 MACOSX_BUNDLE
    main.cpp
    mainwindow.cpp mainwindow.h
)

target_link_libraries(MyApp PRIVATE Qt::Core Qt::Widgets)

install(TARGETS MyApp
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_app_script(
    TARGET MyApp
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
```

---

## 3. qmake → CMake 对照表

| qmake | CMake |
|---|---|
| `QT += core gui widgets` | `find_package(Qt6 ... COMPONENTS Core Widgets)` + `target_link_libraries(... Qt::Core Qt::Widgets)` |
| `CONFIG += c++17` | `set(CMAKE_CXX_STANDARD 17)` |
| `INCLUDEPATH += path` | `target_include_directories(... path)` |
| `LIBS += -Lpath -lfoo -lbar` | `target_link_libraries(... /path/libfoo.a bar)` |
| `TARGET = xxx` + `TEMPLATE = app` | `qt_add_executable(xxx ...)` |
| 无自动部署 | `install()` + `qt_generate_deploy_app_script()` |
| 构建目录由 Qt Creator 管理 | CMake Tools 使用 `build/`，或 `-B` 指定 |

---

## 4. VS Code 配置与使用

### 4.1 安装扩展

- **CMake Tools**（微软）：构建、运行、调试、变体切换。
- **Qt Extension Pack**（Qt 官方）：识别本机 Qt 安装，注册带 `qt.toolchain.cmake` 的 Kit。

Qt 安装根目录写在 VS Code 设置里：

```json
"qt-core.qtInstallationRoot": "C:\\Qt"
```

### 4.2 选择 Kit（最重要的一步）

> **首次打开工程必须先做这一步，否则 CMake 找不到 Qt 或工具链不匹配。**

1. `Ctrl+Shift+P` 打开命令面板；
2. 输入并执行 **`CMake: Select a Kit`**；
3. 在列表中选择**路径中带 `qt.toolchain.cmake` 的那一项**（Qt 扩展按已安装的 Qt 版本生成），例如：

   ```
   Qt 6.8.3 (MinGW 13.1.0)
   工具链: C:\Qt\6.8.3\mingw_64\lib\cmake\Qt6\qt.toolchain.cmake
   ```

4. 选中后 CMake Tools 会自动 configure，生成 `build/`。

**为什么重要：**

- `qt.toolchain.cmake` 会一并设置编译器（gcc/g++）、Qt 路径、平台和架构参数，无需手写 `CMAKE_PREFIX_PATH`。
- 不选或选错会出问题：`find_package(Qt6)` 找不到 Qt；或编译器与 Qt/第三方库的 ABI 不匹配（例如 MinGW 工程误用 MSVC）导致链接失败。
- **一个工程只用一套 Kit**。换 Kit 等于换工具链，需要删掉构建目录重新配置，不要混用。
- 如果列表里没有 Qt 项：确认 `qt-core.qtInstallationRoot` 正确 → 执行 `CMake: Scan for Kits` → 仍没有则用 `CMake: Edit User-Local CMake Kits` 手动指定 toolchain 文件。

### 4.3 构建目录

- 默认 `${workspaceFolder}/build`。
- 可在设置里改：`"cmake.buildDirectory": "${workspaceFolder}/build"`。
- 多个工程/多个配置时，建议不同配置用不同目录（见 4.7）。

### 4.4 Debug / Release 切换

状态栏的 `⚙ Build`、`🐞 Debug`、`▷ Run` **都不是 Debug 专用**，它们跟随**当前 variant**：

| 操作 | 方式 |
|---|---|
| 切换构建类型 | `Ctrl+Shift+P` → `CMake: Select Variant` → Debug / Release / RelWithDebInfo |
| 构建 | 状态栏 `⚙ Build` 或 `CMake: Build` |
| 运行（无调试器） | 状态栏 `▷`（bug 图标右边）或 `CMake: Run Without Debugging` |
| 调试 | 状态栏 `🐞` 或 `CMake: Debug` |

要点：

- 切换 variant 只重新 configure，**不会自动重编译**，必须再 Build 一次。
- 构建类型显示在 CMake Tools 的状态栏/Project Status 视图中；如果看不到 variant 选择器，用命令面板即可。
- 状态栏右侧的 `Win32` 是 C/C++ 插件的配置指示，**不是** CMake 构建类型。
- 编辑器右上角/F5 的"运行"依赖 `launch.json`；没有配置时用不了，直接用 CMake Tools 的按钮。
- 运行报错找不到 `Qt6Core.dll`，多半是 PATH 环境问题，不是 Debug/Release 问题。

### 4.5 重新构建的三种粒度

| 命令（命令面板） | 行为 |
|---|---|
| `CMake: Build` | 增量构建 |
| `CMake: Clean Rebuild` | clean + 全量重编，保留 CMake 配置 |
| `CMake: Delete Cache and Reconfigure` | 删 `CMakeCache.txt`/CMakeFiles 后重新 configure |

彻底重来也可以直接删 `build/` 目录后点 Build，CMake Tools 会自动重新配置。

### 4.6 Debug 与 Release 的差别

| 项目 | Debug | Release |
|---|---|---|
| 编译参数 | `-g`，无优化 | `-O3 -DNDEBUG`，无 `-g` |
| Qt DLL | `Qt6Cored.dll` 等带 `d` | `Qt6Core.dll` 等 |
| 断点 | 可靠 | 优化后可能跳行/失效 |
| 体积/性能 | 大、慢 | 小、快 |

要"带优化又能调试"：variant 选 `RelWithDebInfo`（`-O2 -g`）。

切换 variant 会改写同一构建目录的缓存，Debug/Release 来回切会反复全量重编。

### 4.7 （可选）CMakePresets 分开构建目录

在项目根目录新建 `CMakePresets.json`，Debug/Release 各用独立目录，互不干扰：

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "debug",
      "displayName": "MinGW Debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build-debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_PREFIX_PATH": "C:/Qt/6.8.3/mingw_64",
        "CMAKE_C_COMPILER": "C:/Qt/Tools/mingw1310_64/bin/gcc.exe",
        "CMAKE_CXX_COMPILER": "C:/Qt/Tools/mingw1310_64/bin/g++.exe",
        "CMAKE_MAKE_PROGRAM": "C:/Qt/Tools/Ninja/ninja.exe"
      }
    },
    {
      "name": "release",
      "displayName": "MinGW Release",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build-release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release",
        "CMAKE_PREFIX_PATH": "C:/Qt/6.8.3/mingw_64",
        "CMAKE_C_COMPILER": "C:/Qt/Tools/mingw1310_64/bin/gcc.exe",
        "CMAKE_CXX_COMPILER": "C:/Qt/Tools/mingw1310_64/bin/g++.exe",
        "CMAKE_MAKE_PROGRAM": "C:/Qt/Tools/Ninja/ninja.exe"
      }
    }
  ]
}
```

有了 presets，在 CMake Tools 底部切换 configure preset 即可。

---

## 5. 打包与分发

### 5.1 命令

```bash
# 1) 配置 Release 构建目录（只需第一次）
cmake -S "<源码目录>" -B "<构建目录>" \
      -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH="C:/Qt/6.8.3/mingw_64"

# 2) 编译（install 不会替你编译）
cmake --build "<构建目录>"

# 3) 安装 = 打包（在构建目录内执行时可直接写 cmake --install .）
cmake --install "<构建目录>"
```

- `cmake --install` **只安装、不编译、不删除**。
- 打包用的配置取决于构建目录配置时的 `CMAKE_BUILD_TYPE`；对 Debug 目录 install 出来的就是 Debug 包。
- Ninja 是单配置生成器，不需要 `--config Release`。
- 需要装到别处：`--prefix "D:/somewhere"`，或在 CMakeLists 里设置默认前缀。

### 5.2 安装后的目录结构

```
<安装目录>/
├── bin\
│   ├── MyApp.exe
│   ├── Qt6Core.dll / Qt6Gui.dll / Qt6Widgets.dll
│   ├── libgcc_s_seh-1.dll / libstdc++-6.dll / libwinpthread-1.dll
│   ├── opengl32sw.dll（软件 OpenGL 兜底）
│   ├── D3Dcompiler_47.dll（可用 --no-system-d3d-compiler 省掉）
│   └── qt.conf                 # [Paths] Prefix = .. → 指向上一级找插件
├── plugins\                    # platforms/qwindows.dll、styles、imageformats、tls 等
└── translations\               # Qt 组件翻译
```

**分发必须带整个安装目录**，不能只拷 `bin`——插件在 `plugins\`，靠 `bin\qt.conf` 的 `Prefix = ..` 找到；只拷 bin 会在别的机器上报 "could not find or load the Qt platform plugin"。

对方机器：同架构 Windows（Qt 6.8 要求 Win10/11），无需安装 Qt / 编译器 / IDE，解压双击即可。

### 5.3 install 的两个坑

1. **install 不清理旧文件**：先装 Debug 再装 Release，或改了部署选项后重装，旧 DLL/翻译会残留。
   重打前先清空安装目录（或删掉对应旧文件）。
2. **install 不重新编译**：源码改过要先 build，再 install。

### 5.4 打包验证

```bash
# exe 与构建目录里的产物是否一致
sha256sum "<构建目录>/MyApp.exe" "<安装目录>/bin/MyApp.exe"

# 依赖是否齐全（MinGW 的 objdump）
objdump -p "<安装目录>/bin/MyApp.exe" | grep "DLL Name"

# 有没有 Debug DLL（出现 Qt6Cored.dll 就是 Debug 包）
ls "<安装目录>/bin" | grep -i "d\.dll"
```

最后在干净环境（或最小 PATH）里双击启动一次确认。

### 5.5 压缩分发

```powershell
Compress-Archive -Path "<安装目录>\*" -DestinationPath "MyApp_Release.zip" -Force
```

---

## 6. 包体积优化

以 Qt 6.8 MinGW + windeployqt 的默认部署为例，典型构成（Release）：

| 组件 | 大小 | 说明 |
|---|---|---|
| Qt6 库（Core/Gui/Widgets 等） | ~27 MB | 必需 |
| `opengl32sw.dll` | **20 MB** | 软件 OpenGL 兜底，虚拟机/远程桌面/老机器才用得上 |
| `translations\` | **5.1 MB** | Qt 组件多语言翻译；界面文字写死中文则用不到 |
| `D3Dcompiler_47.dll` | **4 MB** | Direct3D 着色器编译器 |
| plugins（qwindows、styles、imageformats、tls…） | ~2.7 MB | `platforms/qwindows.dll` 必需 |
| 编译器运行库（libstdc++/libgcc/libwinpthread） | ~2.4 MB | 必需（动态链接时） |

- **默认部署约 60 MB**；真正必需的部分只有 ~30 MB。
- qmake 工程没有自动部署，手动精简拷贝的包会更小，但两者不是同一套流程。

### 可选精简配置

```cmake
qt_generate_deploy_app_script(
    TARGET MyApp
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
    NO_TRANSLATIONS                     # 省 5.1 MB
    DEPLOY_TOOL_OPTIONS
        --no-opengl-sw                  # 省 20 MB
        --no-system-d3d-compiler        # 省 4 MB
)
```

| 配置 | 体积（参考） |
|---|---|
| 默认 | ~60 MB |
| 只加 `--no-system-d3d-compiler` | ~57 MB |
| 三项全加 | ~33 MB |

取舍：

- `--no-opengl-sw`：正常显卡驱动的 Win10/11 无影响；要发给虚拟机、远程桌面、老旧机器则**保留**。
- `NO_TRANSLATIONS`：界面文字写死的程序可安全去掉。
- `--no-system-d3d-compiler`：一般安全；若用到 Qt 的 D3D 渲染后端则保留。
- 想再省（Qt6Network、tls、imageformats 等插件/模块）需用 `PRE_EXCLUDE_REGEXES`/`POST_EXCLUDE_REGEXES`，风险较高，不建议。

---

## 7. 踩坑清单

1. **Kit 选错（最常见）**：必须选带 `qt.toolchain.cmake` 的 Kit。选错会导致找不到 Qt、编译器与库 ABI 不匹配、链接失败。
2. **第三方预编译库要匹配工具链**：MinGW 的 `.a` 不能用 MSVC；位数（32/64）也要一致。
3. **静态库链接顺序**：静态库在前，它依赖的系统库在后。
4. **同一构建目录被多个 IDE 共用**：VS Code 与 Qt Creator 来回切换 variant 会互相覆盖缓存，反复全量重编；长期建议 CMakePresets 分目录。
5. **install ≠ build**：只改代码不 build 就 install，装进去的还是旧 exe。
6. **install ≠ clean**：旧文件不会被删，切换部署选项/构建类型后要手动清理。
7. **只分发 `bin` 会丢插件**：必须带 `plugins\`、`translations\` 和 `qt.conf` 的相对布局。
8. **Release 下断点不可靠**：优化 + 无 `-g`；调试用 Debug，要优化又要符号用 RelWithDebInfo。
9. **VS Code 的 F5**：`launch.json` 为空时不可用；CMake Tools 状态栏按钮不依赖它。
10. **构建类型别被 `Win32` 字样误导**：那是 C/C++ 扩展的配置名。
11. **windeployqt 会多带模块**：例如 QtNetwork 及配套插件，即使代码里没直接用；属正常现象。

---

## 8. 常用命令速查

```bash
# 配置（Release）
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_PREFIX_PATH="C:/Qt/6.8.3/mingw_64"

# 构建
cmake --build build

# 全量重编
cmake --build build --clean-first

# 安装 / 打包
cmake --install build

# 安装到指定目录
cmake --install build --prefix "D:/somewhere"
```

| VS Code 命令面板 | 用途 |
|---|---|
| `CMake: Select a Kit` | **选择带 qt.toolchain.cmake 的 Kit（首次必做）** |
| `CMake: Select Variant` | 切换 Debug/Release |
| `CMake: Build` | 增量构建 |
| `CMake: Clean Rebuild` | 清理后全量构建 |
| `CMake: Delete Cache and Reconfigure` | 删缓存重新配置 |
| `CMake: Run Without Debugging` | 运行当前 variant |
| `CMake: Debug` | 调试当前 variant |
