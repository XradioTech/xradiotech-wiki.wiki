![](./image/XRADIOTECHLOGO.png)

 中文 | EN

[主页](./Home) | [产品](./Products) | [下载](./Download) | [开发指南](./Developer) | [FAQ](./FAQ) | [联系我们](./Home#联系我们) | [购买样品](./store)

---
[开发指南](./Developer)  > Windows开发环境搭建

### 1. 安装Cygwin工具
  * 从Cygwin官方网站下载Cygwin终端setup-x86.exe
  * 运行setup-x86.exe安装Cygwin工具包（**注意：安装路径不要包含中文路径或者空格**）
  * 选择想要安装的工具包（**make, git, wget, binutils， vim**等）  
    ![cygwin-select-tools](./image/cygwin-select-tools.png)  
### 2. 下载安装工具链
  * 下载[ARM GCC工具链Windows安装文件](https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q2-update/+download/gcc-arm-none-eabi-4_9-2015q2-20150609-win32.exe).
  * 运行安装文件安装工具链
### 3. 设置编译环境
  * 从github上下载XR871SDK仓库 (git clone https://github.com/XradioTech/XR871SDK.git)  
  * 修改根目录gcc.mk中的CC_DIR变量设置工具链的安装路径为上述gcc工具安装目录
```
  CC_DIR := ~/tools/gcc-arm-none-eabi-4_9-2015q2/bin
```
### 4. 尝试编译示例工程
```
cd project/wlan_demo/gcc
make lib -j4
make
make image
```