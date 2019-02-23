![](./image/XRADIOTECHLOGO.png)

 中文 | EN

[主页](./Home) | 产品 | [文档](./Documents) | [下载](./Download) | [开发者](./Developer) | [FAQ](./FAQ) | [联系我们](./Home#联系我们)

---
芯片 | [模组](./Products-Module) | [开发板](./Products-EVB) | [SDK](./Products-EVB) 

## 芯片简介
|&emsp;&emsp;&emsp;&emsp;&emsp;|**无线射频芯片**|
|:---|:---|
|![](./image/XR819.png)|XR819是一颗全集成2.4GHz无线收发芯片，它兼容IEEE 802.11b/g/n标准，采用SDIO2.0接口通信，其主要应用于移动设备无线连接应用<br>[了解更多](./doc-xr819)|
|![](./image/XR819EC.png)|XR819EC是一颗全集成2.4GHz无线收发芯片，它兼容IEEE 802.11b/g/n标准，采用SDIO2.0接口通信，其软件专门为**RTOS系统**设计，可以支持到μCOS，RT-Thread等多种平台<br>[了解更多](./doc-xr819EC)|
|![](./image/XR829.png)|XR829是一颗全集成单芯片WiFi/BT二合一射频芯片，其支持2.4GHz IEEE 802.11b/g/n无线标准，并支持Bluetooth 2.1/4.0/4.1标准，主要应用于近距离无线连接应用，如平板，运动DV等<br>[了解更多](./doc-xr829)|
||**无线MCU**|
|![](./image/XR809.png)|XR809是一颗高集成度单芯片WiFi MCU，集成Cortex-M4F内核，802.11b/g/n无线子系统以及电源管理系统，并集成TCP/IP协议栈和WiFi协议栈，因而能够方便的通过UART/SPI接口与其他微控制器实现网络连接功能<br>**典型应用**: 串口WiFi模组<br>[了解更多](./doc-xr809)|
|![](./image/XR871GT.png)|XR819GT是一颗高集成度低功耗WiFi MCU，集成Cortex-M4F内核，802.11b/g/n无线子系统以及电源管理系统，并集成TCP/IP协议栈和WiFi协议栈，得益于其低功耗特性，XR871GT能够被应用于**低功耗网络连接应用**<br>**典型应用**: 电池低功耗IPC<br>[了解更多](./doc-xr871GT)|
|![](./image/XR871ET.png)|XR871ET是一颗高集成度低功耗WiFi MCU，集成Cortex-M4F内核，802.11b/g/n无线子系统以及电源管理系统，并集成TCP/IP协议栈和WiFi协议栈，接口丰富，具有如UART/SPI/I2C/PWM/ADC/SDIO等基础接口，还具有如PCM/CSI/DMIC等音频图像接口，使其广泛应用于**智能语音识别，音乐播放，语音播报**等领域<br>**典型应用**: 智能语音机器人，音乐播放器<br>[了解更多](./doc-xr871ET)|
||**应用MCU**|
|![](./image/XR32.png)|XR32F4是一颗32位高性能低功耗应用型MCU，其内部集成Cortex-M4F内核，主频高达192MHz，并集成832KB SRAM和16Mbit Flash，主要应用于指纹算法，语音识别算法领域<br>**典型应用**: 指纹模块，语音模块<br>[了解更多](./doc-xr32f4)|

## 简要规格

|&emsp;&emsp;&emsp;&emsp;&emsp;|XR819/XR819EC|XR829|
|:---|:---|:---|
|WLAN| 802.11b/g/n| 802.11b/g/n|
|BT| -| BT2.1 EDR，BLE4.0/4.1/4.2|
|带宽| HT20| HT20/HT40|
|接口| SDIO2.0| SDIO2.0<br>UART, PCM|
|封装| QFN40, 5x5|  QFN40, 5x5|
|||

<br>

|&emsp;&emsp;&emsp;&emsp;&emsp;|XR809|XR871ET|XR871GT|XR32F429C2|
|:---|:---|:---|:---|:---|
|CPU| Cortex-M4F| Cortex-M4F| Cortex-M4F| Cortex-M4F|
|CPU频率| 160MHz| 192MHz| 192MHz| 192MHz|
|SRAM| 384KB| 448KB| 448KB| 832KB|
|FLASH| 16Mbit| -| -| 16Mbit|
|WiFi| 2.4G 802.11b/g/n<br>HT20| 2.4G 802.11b/g/n<br>HT20| 2.4G 802.11b/g/n<br>HT20|-|
|电源| 2.7-5.5V| 2.7-5.5V| 2.7-5.5V| 2.7-5.5V|
|封装| QFN52, 6x6| QFN52, 6x6| QFN52, 6x6| QFN52, 6x6|
|时钟| 24MHz/26MHz| 24MHz| 24MHz<br>32768| 24MHz<br>32768|
|工作温度| -40~85℃| -40~85℃| -40~85℃| -40~85℃|
|接口|GPIO x 23<br>UART x 2<br>SPI x 2<br>I2C x1<br>PWM x4<br>ADC x3<br>SDIO x 1<br>IR TX/RX<br><br><br><br>|GPIO x 31<br>UART x 3<br>SPI x 2<br>I2C x2<br>PWM x8<br>ADC x8<br>SDIO x 1<br>IR TX/RX<br>I2S x 1<br>DMIC x1<br>CSI x1|GPIO x 31<br>UART x 3<br>SPI x 2<br>I2C x2<br>PWM x8<br>ADC x8<br>SDIO x 1<br>IR TX/RX<br>I2S x 1<br>DMIC x1<br>CSI x1|GPIO x 31<br>UART x 3<br>SPI x 2<br>I2C x2<br>PWM x8<br>ADC x8<br>SDIO x 1<br>IR TX/RX<br>I2S x 1<br>DMIC x1<br>CSI x1|
||||
