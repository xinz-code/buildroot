# NXP i.MX 91 FRDM 开发板资料汇总

本文件汇总了 **NXP FRDM-IMX91** 开发板的硬件规格、官方核心文档入口、启动与调试说明，以及在本 Buildroot 仓库中的编译烧录方法。

---

## 1. 官方资料与下载入口

> 注：NXP 官网新版 PDF 与原理图包多通过官方门户分发（部分文档需登录免费 NXP 账号下载），请直接从以下官方入口获取最新版本：

| 资料名称 | 文档编号 / 说明 | 官方链接 |
| :--- | :--- | :--- |
| **FRDM-IMX91 产品主页** | 包含全部文档、原理图、BOM、Gerber、软件 BSP | https://www.nxp.com/FRDM-IMX91 |
| **快速入门指南（网页版）** | `GS-FRDM-IMX91`：开箱、接线、上电与首次启动指南 | https://www.nxp.com/document/guide/getting-started-with-frdm-imx91:GS-FRDM-IMX91 |
| **硬件用户手册** | `UM12262`：FRDM-IMX91 Board User Manual（框图、电源、拨码开关、引脚定义） | 在产品主页 Documentation 标签页搜索 `UM12262` |
| **Wi-Fi / 蓝牙模组指南** | `UM12298`：Getting Started with IW610 Module on FRDM i.MX 91 | 在产品主页 Documentation 标签页搜索 `UM12298` |
| **i.MX 91 处理器主页** | 包含工业版数据手册 `IMX91IEC`、商业版 `IMX91CEC` 及参考手册 `IMX91RM` | https://www.nxp.com/imx91 |
| **FRDM-IMX91S 变体主页** | 256MB QSPI NAND Flash 版本资料 | https://www.nxp.com/design/development-boards/frdm-imx91s:FRDM-IMX91S |

---

## 2. 核心硬件规格（FRDM-IMX91）

- **处理器**：NXP i.MX 91（单核 Arm Cortex-A55，最高主频 1.4 GHz）
- **内存与存储**：
  - 1 GB LPDDR4
  - 8 GB eMMC（FRDM-IMX91S 为 256 MB QSPI NAND Flash）
  - 1 × MicroSD 卡槽（`P13`）
- **无线与网络**：
  - 板载三模无线模块（IW610 / u-blox MAYA-W4）：Wi-Fi 6 (802.11ax) + Bluetooth LE 5.4 + 802.15.4
  - 双路 1 Gbps 以太网口（Port 1 支持 TSN）
- **常用接口**：
  - `P1`：USB Type-C 供电口
  - `P16`：USB Type-C 调试口（内置双路串口，如 `/dev/ttyACM0` 和 `/dev/ttyACM1`，Cortex-A55 控制台通常为第 1 路，波特率 `115200 8N1`）
  - USB Type-A、40-pin 扩展排针、CAN-FD、ADC 扩展接口

---

## 3. 启动拨码开关（SW1[1-4]）

| 启动模式 | `SW1[1-4]` | 说明 |
| :--- | :--- | :--- |
| **eMMC 启动（出厂默认）** | `0100` | USDHC1 8-bit eMMC 5.1（出厂预刷 NXP Linux Demo） |
| **MicroSD 卡启动** | `1100` | USDHC2 4-bit SD3.0（运行 Buildroot 镜像需拨到此档） |

---

## 4. 本仓库 Buildroot 编译与烧录

本仓库已保留两套针对 FRDM-IMX91 的配置（需在 Linux / WSL2 / Docker 环境下编译）：

1. **主线方案**（`configs/imx91frdm_defconfig`）：主线 Linux 内核 + 主线 U-Boot
   ```bash
   make imx91frdm_defconfig
   make
   ```
2. **NXP 官方 BSP 方案**（`configs/freescale_imx91frdm_defconfig`）：`nxp-imx/linux-imx` + `nxp-imx/uboot-imx`
   ```bash
   make freescale_imx91frdm_defconfig
   make
   ```

编译完成后，完整可启动镜像位于 `output/images/sdcard.img`，写入 SD 卡：

```bash
# 请先用 lsblk 或 cat /proc/partitions 确认 SD 卡设备名，避免写错盘
sudo dd if=output/images/sdcard.img of=/dev/<your-sd-device> bs=4M status=progress conv=fsync
```

更多板级说明可参考仓库自带的 `board/freescale/imx91frdm/readme.txt`。
