# 已知的坑

我们做参考实现时实际踩过的坑（2026-11，Raspberry Pi OS Lite 64 位 Trixie、Grafana 13）。详细过程见参考实现的 `JOURNAL.md`。

## 写系统

| 坑 | 怎么办 |
|---|---|
| 电脑上同时插着移动硬盘，写卡时选错盘会把硬盘清空 | 写卡前列出所有磁盘，按容量、名字、接口确认；脚本里加保护（例如只允许小于 64 GB 的 USB 设备） |
| Windows 上读卡器报的总线类型是 `USB` 不是 `SD`，按 `SD` 找会漏 | 按容量和名字找 |
| `rpi-imager --cli` 在 Windows 上无输出直接返回 1 | 让用户用 Imager 图形界面写卡最简单；AI 代写时可以直接按字节写 `.img` 并读回校验 |
| 新版系统首次开机配置改用 **cloud-init**（`bootfs` 里的 `user-data`、`network-config`） | 改这两个文件时用 LF 换行、无 BOM、不用制表符（YAML 对这些敏感） |
| 重写 SD 卡后再 ssh，报主机指纹变了、拒绝连接 | `ssh-keygen -R plant.local` 后重连 |
| Lite 版没有 `iw` | 看 Wi‑Fi 用 `nmcli dev wifi` |

## SSH

| 坑 | 怎么办 |
|---|---|
| Windows PowerShell 用管道把公钥写进树莓派，sshd 不认 | PowerShell 管道会给内容加 UTF-8 BOM。用 Git Bash 的 `ssh-copy-id`，或把公钥 base64 后在树莓派上解码写入 |
| `ssh pi@plant.local 'i2cdetect -y 1'` 提示找不到命令 | 非登录 shell 的 PATH 没有 `/usr/sbin`；写全路径或登录进去再运行 |
| WSL2 解析不了 `plant.local` | mDNS 过不了 WSL2 的 NAT。用 IP，或在 WSL 里调 `powershell.exe` 的 `Resolve-DnsName plant.local` 拿 IP |
| WSL 和 Windows 的 ssh 密钥是两套 | WSL 里也要 `ssh-copy-id` 一次才能免密 |

## Grafana

| 坑 | 怎么办 |
|---|---|
| Grafana 12+ 的 `grafana cli` 不再自动找安装目录 | 要加 `--homepath /usr/share/grafana`；或干脆不用它装插件 |
| SQLite 数据源插件 `frser-sqlite-datasource` 的官方包放在 Google 存储，国内直连下不动；`grafana cli` 走代理也只有几十 KB/s | 有代理就用 `curl -x` 直接下 zip 解压到 `/var/lib/grafana/plugins`；没代理用国内镜像：<https://gitee.com/lnfsink/plant-assets/releases>（4.0.6，SHA256 `e5ce2354dd26ba9bea56b37f9ed4050cc917a46b858a0a191e1cafda382bf18a`），下载后务必校验 |
| 插件只有全平台通用包（约 92 MB），没有单独的 arm64 包 | 正常，照下 |
| 仪表盘 SQL 用 `$__unixEpochFrom()` / `$__unixEpochTo()` 报 `missing named argument` | 这是 MySQL/Postgres 数据源的宏，**SQLite 插件不支持**。改用全局变量 `$__from / 1000`、`$__to / 1000` |
| 只用单元测试和模拟数据验证过的面板，到真 Grafana 上才报错 | 尽早在真 Grafana 上打开面板看一眼 |
| Grafana 冷启动约 1 分钟，期间 3000 端口连不上 | 正常，等一会儿 |
| 1GB 树莓派上 Grafana 常驻约 300 MiB，剩余可用约 520 MiB | 其他程序别常驻；采集用定时任务跑完就退出 |

## 网络（国内）

| 东西 | 情况 |
|---|---|
| Grafana apt 源（apt.grafana.com） | 直连约 8 MB/s，不用换镜像 |
| GitHub Releases | 直连只有几十 KB/s |
| Raspberry Pi 系统镜像（downloads.raspberrypi.com） | 直连可用 |

## 硬件

| 坑 | 怎么办 |
|---|---|
| 所有传感器都要接 **3.3 V**，接 5 V 会损坏树莓派 GPIO | 接线前对照引脚表，先断电再接 |
| 一根 3.3 V / SDA / SCL 针脚要分给好几个模块 | 用迷你面包板分线，免焊 |
| DS18B20 需要上拉电阻，且要开启 1‑Wire | 数据线和 3.3 V 之间接 4.7 kΩ；开启 1‑Wire 后要重启一次 |
| 树莓派发热会让旁边的温湿度传感器读数偏高、湿度偏低 | 温湿度传感器离树莓派远一点，或单独装通风罩 |

## 购物

| 坑 | 怎么办 |
|---|---|
| 淘宝桌面版的命令行工具要开「AI 代理」，但这个设置不是每个账号都有 | 改用浏览器打开京东或淘宝网页版 |
| 搜索结果的价格是某个便宜规格的起步价 | 进详情页选好规格再看价格 |
| 闲鱼上价格低得反常的「全新」商品 | 先问清楚；卖家回复不正经就放弃 |
