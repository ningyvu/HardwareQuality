<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" alt="license" /></a>
</p>

## 硬件质量体检脚本 - [Hardware Quality Check Script (EN)](README_EN.md)

本仓库基于 `xykt/HardwareQuality` 变更协议前的 **AGPL-3.0** 版本分叉维护（[ningyvu/HardwareQuality](https://github.com/ningyvu/HardwareQuality)），移除了赞助商横幅与第三方上报，接入自建 `nodequality.org` IP 检测接口，并增强了 `NQENV` 宿主机元数据透传（供 [NodeQuality](https://github.com/ningyvu/NodeQuality) 在 BenchOS 沙箱内准确读取宿主机系统信息）。

**支持 OS/Platform：Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux**

- 中英文双语言支持
- 精美排版，直观显示，多终端单屏优化展示，便于截图分享
- 支持服务器 / VPS 虚拟机 / 容器 / 裸金属，覆盖 x86_64 与 ARM64 架构
- CPU / GPU / 内存 / 硬盘 / 主板 / 声卡 / 网卡等全面硬件信息采集
- 自动化 `sysbench` / `fio` / `Geekbench5` 测评，直观展示加权硬件评分
- 自动识别操作系统发行版、内核版本、虚拟化类型、区域设置与运行状态
- 支持 SATA / NVMe / RAID 设备识别、SMART/NVMe 健康度解析与 `fio` 多工况读写测试
- 支持 JSON 输出与 ANSI / JSON / 纯文本文件导出

## 使用方法

##### 标准检测：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh)
```

##### 快速模式：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -F
```

##### 硬盘模式：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -D
```

##### 深度模式：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -V
```

##### 指定硬盘检测路径：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -d /path/to/testdir
```

##### 跳过任意章节：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -S 1234567
```

##### 中英文双语支持：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -l cn|en
```

##### JSON 输出（[输出示例](res/output.json)）：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -j
```

##### 输出报告 ANSI / JSON / 纯文本至文件：
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -o /path/to/file.ansi
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -o /path/to/file.json
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -o /path/to/file.txt
```

##### 其他常用参数：
- `-n`：跳过系统检测及依赖安装
- `-y`：自动安装依赖
- `-f`：报告展示完整 IP 地址及路径信息
- `-p`：隐私模式（禁用会上传结果的 Geekbench5 测试，确保零上传）
- `-h`：查看完整帮助信息

## 致谢与协议

- 本项目遵循 **AGPL-3.0** 协议开源，源自 [xykt/HardwareQuality](https://github.com/xykt/HardwareQuality) 在 AGPL-3.0 协议下发布的版本。
- 感谢 [酒神@Nodeseek](https://www.nodeseek.com/space/9#/general) 对原版脚本提供的技术支持与建议。
