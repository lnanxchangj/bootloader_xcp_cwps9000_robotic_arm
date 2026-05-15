# bootloader_xcp_cwps9000_robotic_arm

本项目是基于 STM32 的 Bootloader 工程，配合 OpenBLT 实现 XCP 协议刷写功能，适用于 CWPS9000 机械臂控制系统。

## 项目结构

| 目录 | 说明 |
|------|------|
| `Core/` | STM32 HAL 核心代码 |
| `Drivers/` | STM32 标准外设驱动 |
| `MDK-ARM/` | Keil MDK 工程文件 |
| `OpenBLT/` | OpenBLT Bootloader 源码 |

## 开发环境

- **IDE**: Keil MDK-ARM
- **芯片型号**: STM32 (具体型号参考 .ioc 文件)
- **Bootloader**: OpenBLT
- **刷写协议**: XCP (Universal Measurement and Calibration Protocol)

## 使用说明

1. 使用 Keil MDK 打开 `MDK-ARM/` 目录下的工程文件。
2. 编译并下载 Bootloader 固件到目标设备。
3. 通过 XCP 上位机或工具进行应用程序的在线刷写。

## 注意事项

- 请确保 Bootloader 和 Application 的 Flash 地址分配正确，避免覆盖。
- 使用 OpenBLT 时，需按照其文档配置对应的通信接口（如 CAN、UART 等）。

## 相关链接

- [OpenBLT 官方文档](https://www.feaser.com/openblt/doku.php)
- [XCP 协议简介](https://www.asam.net/standards/detail/mcd-1-xcp/)

---

**仓库地址**: https://github.com/lnanxchangj/bootloader_xcp_cwps9000_robotic_arm

