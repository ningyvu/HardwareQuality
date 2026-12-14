<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" alt="license" /></a>
</p>

## Hardware Quality Check Script - [硬件质量体检脚本 (CN)](README.md)

This repository is an **AGPL-3.0** fork maintained at [ningyvu/HardwareQuality](https://github.com/ningyvu/HardwareQuality), based on `xykt/HardwareQuality` prior to its license change. Sponsor banners and upstream report uploads have been removed, IP detection uses `nodequality.org`, and `NQENV` host metadata passthrough has been expanded for accurate host reporting inside [NodeQuality](https://github.com/ningyvu/NodeQuality)'s BenchOS sandbox.

**Supported OS / Platforms: Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux**

- Bilingual support (Chinese / English)
- Clean, single-screen optimized terminal formatting
- Supports servers / VPS / containers / bare metal on x86_64 and ARM64
- Comprehensive hardware info collection for motherboard, CPU, GPU, memory, disks, and NICs
- Automated `sysbench` / `fio` / `Geekbench5` benchmarking with weighted hardware scoring
- Host OS, kernel, virtualization, locale, timezone, SMART/NVMe health, and RAID detection
- JSON output and ANSI / JSON / plain-text file export

## Usage

##### Standard Check:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -E
```

##### Fast Mode:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -EF
```

##### Disk Mode:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -ED
```

##### Verbose Mode:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -EV
```

##### Specify Disk Test Directory:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -E -d /path/to/testdir
```

##### Skip Specific Sections:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -E -S 1234567
```

##### JSON Output ([Example Output](res/output.json)):
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -Ej
```

##### Export Report to ANSI / JSON / Plain Text:
```bash
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -E -o /path/to/file.ansi
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -E -o /path/to/file.json
bash <(curl -sL https://github.com/ningyvu/HardwareQuality/raw/main/hardware.sh) -E -o /path/to/file.txt
```

##### Other Options:
- `-l cn|en`: Select language
- `-n`: Skip OS and dependency checks
- `-y`: Auto-install dependencies
- `-f`: Show full IP address and paths
- `-p`: Privacy mode (disables Geekbench5 to ensure zero uploads)
- `-h`: Show help

## Acknowledgments & License

- Licensed under **AGPL-3.0**, forked from [xykt/HardwareQuality](https://github.com/xykt/HardwareQuality) (AGPL-3.0 release).
- Thanks to [酒神@Nodeseek](https://www.nodeseek.com/space/9#/general) for technical support and feedback on the original script.
