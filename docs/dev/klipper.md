---
title: 编译Klipper
---

> 如果需要重新刷写控制板固件请前往 控制板固件中心 直接下载KiriPNP服务器编译好的对应控制板固件进行刷写；下位机绝大部分配置项由上位机进行下发，通常来说无需手动编译固件进行刷写。

## 准备工作
*  运行Linux操作系统的主机一台(教程以Ubuntu为例)
*  固件烧写工具（如stlink）
本教程所使用的环境：
* Windows WSL Ubuntu  20.04.6
## 下载Klipper
下载klipper之前需要更换Linux设备源为国内源，推荐使用 [USTC Open Source Software Mirror](https://mirrors.ustc.edu.cn/)，根据相应的操作系统修改源文件。
本教程以Ubuntu为例，找到对应的源，点击help：
![[Pasted image 20250830180518.png]]
根据教程执行命令修改文件
![[Pasted image 20250830180614.png]]
![[Pasted image 20250830180920.png]]
执行完成后通常需要更新软件包列表
```shell
sudo apt update
```
![[Pasted image 20250830180816.png]]
安装git
```shell
sudo apt install -y git
```
![[Pasted image 20250830180904.png]]
下载 klipper
```shell
git clone https://github.com/Klipper3d/klipper
```
![[Pasted image 20250830181031.png]]
## 安装环境
```bash
sudo apt install -y build-essential libncurses-dev avrdude gcc-avr binutils-avr avr-libc libnewlib-arm-none-eabi gcc-arm-none-eabi binutils-arm-none-eabi pkg-config
```

![[Pasted image 20250830181149.png]]
## 编译Klipper
移动到klipper目录内
```bash
cd klipper
```
配置编译信息
```bash
make menuconfig
```
![[Pasted image 20250830181339.png]]
![[Pasted image 20250830181350.png]]
敲击空格可选中/取消选中，根据控制板具体情况进行配置，下方配置示例仅供参考
![[Pasted image 20250830181448.png]]
配置完成后按下 `ESC` 退出，并按下`Y`保存配置
![[Pasted image 20250830181526.png]]
![[Pasted image 20250830181542.png]]
> 如果您是控制板作者，需要将该`.config`文件提供给KiriPNP服务器进行持续编译。

输入`make`开始编译
![[Pasted image 20250830181642.png]]
等待编译完成后，找到编译后的文件
![[Pasted image 20250830181704.png]]
```
	Linking out/klipper.elf
	Creating bin file out/klipper.bin
```
现在将该文件导出后刷入MCU重新上电即可。
> Tips: Windows WSL会将计算机的硬盘挂载到WSL系统的`/mnt`下，如`C:/`即为`/mnt/c/`
