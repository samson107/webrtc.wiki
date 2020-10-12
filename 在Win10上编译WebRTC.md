# 1. 安装 Visual Studio 并配置环境

## 1.1. 下载 Visual Studio 安装程序
下载社区版即可：https://visualstudio.microsoft.com/zh-hans/downloads/

## 1.2. 安装核心模块及组件
- 安装“工作负载”中“使用c++的桌面开发”
- 安装“单个组件”中“Windows 10 SDK”本例子使用“10.0.19041.0”
- 安装“单个组件”中“MSCV v140 - VS 2015 C++ 生成工具(v14.00)”
- 安装“单个组件”中“适用于最新v142生成工具的C++ ATL(x86和x64)”
- 安装“单个组件”中“适用于最新v142生成工具的C++ MFC(x86和x64)”
- 安装“单个组件”中“Windows通用CRT SDK”

## 1.3. 安装 Debugging Tools For Windows
- 打开：控制面板->程序与功能
- 找到 Windows Software Development Kit，并点击“更改”
- 勾选 Debugging Tools for Windows

# 2. 下载并配置 depot_tools 工具（CMD命令行下操作）
## 2.1. 配置代理
```
git config --global http.proxy "http://127.0.0.1:1080"
git config --global https.proxy "http://127.0.0.1:1080"
set http_proxy=http://127.0.0.1:1080
set https_proxy=http://127.0.0.1:1080
```

## 2.2. 下载 depot_tools 代码
`
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
`

## 2.3. 添加depot_tools目录到PATH
以下是以 depot_tools 下载目录为 E:\Work\OpenSource\WebRTC\depot_tools 作例子

```
set PATH=E:\Work\OpenSource\WebRTC\depot_tools;%PATH%
set DEPOT_TOOLS_WIN_TOOLCHAIN=0
set VS2019_INSTALL=C:\Program Files (x86)\Microsoft Visual Studio\2019\Community
```

# 3. 下载 WebRTC 代码
## 3.1. 下载 WebRTC 代码
新建 webrtc_src 目录用于存放代码
```
mkdir webrtc_src
cd webrtc_src
fetch --nohooks webrtc
```

## 3.2. 配置环境
其中 WINDOWSSDKDIR 为 Windows 10 SDK 的安装目录
```
set WINDOWSSDKDIR=D:\Windows Kits\10
set GYP_MSVS_VERSION=2019
set GYP_MSVS_OVERRIDE_PATH=C:\Program Files (x86)\Microsoft Visual Studio\2019\Community
set GYP_GENERATORS=msvs
```

## 3.3. 同步代码
```
gclient sync -f
```

## 3.4. 恢复环境（去除代理配置）
```
git config -–global -–unset http.proxy
git config -–global -–unset https.proxy
```

# 4. 编译 WebRTC
## 4.1. 生成 Visual Studio 工程
```
gn gen out/Default --ide=vs
```

## 4.2. 打开工程
生成工程成功后，在 out/Default 目录中会生成 all.sln
用 Visual Studio 打开该工程即可进行编译

## 4.3. 测试编译
在 Visual Studio 工程目录中，找到 examples 目录
找到 peerconnection_client 及 peerconnection_server 编译成功即可运行测试