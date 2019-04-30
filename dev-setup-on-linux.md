![](./image/XRADIOTECHLOGO.png)

 中文 | EN

[主页](./Home) | [产品](./Products) | [下载](./Download) | [开发指南](./Developer) | [FAQ](./FAQ) | [联系我们](./Home#联系我们) | [购买样品](./Store)

---
[开发指南](./Developer)  > Linux开发环境搭建

### 1. 选择Linux开发平台
  * 推荐使用Ubuntu平台
### 2. 下载安装工具链
  * 下载[ARM GCC工具链Linux压缩包](https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q2-update/+download/gcc-arm-none-eabi-4_9-2015q2-20150609-linux.tar.bz2).
  * 解压缩该工具包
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