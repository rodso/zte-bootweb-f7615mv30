# ZTE-BootWeb — F7615MV30 (ZX279133) 适配版

把 [czghzh/ZTE-BootWeb](https://github.com/czghzh/ZTE-BootWeb) 的裸机网页恢复台移植到
**ZTE ZXHN F7615MV30**（ZX279133 / XG-PON AX3000 / 256 MiB SPI-NAND / 512 MiB DDR）。
用 `-DBOARD_F7615MV30` 编译；不加该宏时仍是原来的 F7610U / F4610U / F7610M0 目标。

## 为什么可以直接移植

ZX279131 与 ZX279133 的裸机寄存器几乎完全一致，所以 `start.S`、`hw.c` 的
SPIFC / UART0 / GPIO / CRC / SHA1、`eth_httpd.c` 的 PP / Switch / MDIO 驱动全部复用：

| 模块 | BootWeb (ZX279131) | F7615MV30 (ZX279133) | 结论 |
|---|---|---|---|
| UART0 | 0x10d0d000 | 0x10d0d000 | 相同 |
| SPIFC | 0x10d0f000 | 0x10d0f000 | 相同 |
| GPIO | 0x10d10000 | 0x10d10000 | 相同 |
| MDIO0 | 0x14f01000 | 0x14f01000 | 相同 |
| PP (pps) | 0x18000000 | 0x18000000 | 相同 |
| SW | 0x1a000000 | 0x1a000000 | 相同 |
| LSP0/1 CRPM、TOPCRM | 0x10d00000 / 0x14f00000 / 0x10e10000 | 同 | 相同 |
| 4× GE PHY 地址 | 10,11,12,13 | 0x0A..0x0D | 相同 |

真正需要改的是**板级策略**：

| 项目 | F7610U 原版 | 本适配版 |
|---|---|---|
| 闪存布局 | OEM 13/12 分区，middleware(mtd6) + kernel2(mtd8) | OpenWrt 5 分区：u-boot / others / parameter tags / kernel / ubi |
| BootWeb 存放 | mtd6 @ 0x580000 | u-boot 分区空闲块 @ **0x200000**（避开 env 0x280000） |
| U-Boot env | mtd1 + 0xA0000 (blk 6) | **blk 20 = 0x280000** |
| 内核位置 | UBI 的 `kernel` 卷 | **kernel 裸分区 0x700000**，FIT，`bootm ...#config-1` |
| UBI 卷 | kernel + rootfs + rootfs_data | **rootfs + rootfs_data**（233 MiB） |
| SPI-NAND | Winbond/HYF，OOB 64 | skyhigh，OOB **128** |
| 恢复台 IP | 192.168.1.1 + DHCP 下发 192.168.1.100 | **通用版 192.168.1.1 + DHCP；bench 版 192.168.0.250 无 DHCP** |
| 进入方式 | 物理按键 / zte-boot | **Reset / WPS 按键（实测）或 zte-boot** |
| 2.5G lan1 | — | 由 **U-Boot `ping`** 初始化 RTL8226，内核用 fixed-link |

## 两种编译档位（重要）

恢复台地址在**编译期**选择，源码同一份、只换一个宏：

| 档位 | 构建命令 | 恢复台 | DHCP | 用途 |
|---|---|---|---|---|
| **通用版（默认/发布）** | `make BOARD=f7615mv30` | `192.168.1.1` | 开，下发 `192.168.1.100` | **给别人用、独立使用、Release 资产**。电脑设自动获取即可 |
| **bench 版（本机专用）** | `make BOARD=f7615mv30 BENCH=1` | `192.168.0.250` | 关 | **仅本机开发台**：电脑固定 `192.168.0.205`，绝不改网络 |

- 通用版遵循 ZTE-BootWeb 上游惯例（`192.168.1.1` + DHCP）：任何人插上网线、
  电脑自动获取 IP，浏览器打开 `http://192.168.1.1/` 即可进恢复台。
- bench 版只是本机调试的历史配置，**不要发布、不要给别人**。
- CI 同时产出 `bootweb-generic.uImage`（发布用）和 `bootweb-bench.uImage`（本机用）。
- Release 里的 `bootweb.uImage` 是**通用版**。

## 硬约束（务必遵守）

- **本机 IP 固定 192.168.0.205，绝不能改**——因此本机测试时只能用 **bench 版**
  （`192.168.0.250` / 无 DHCP），不会污染局域网 DNS/网关。
- 通用版（含 DHCP）只在独立使用场景发布；本机不要刷通用版。
- 设备 dnsmasq / DHCP / DNS 保持关闭（这是设备 OpenWrt 侧，与恢复台裸机 DHCP 无关）。
- 恢复台请把网线插在 **lan2 / lan3 / lan4（1GbE）**：2.5G 的 RTL8226 走 U-Boot 私有
  outerphy 通道，裸机驱动够不到它。

## 分区与写保护（128 KiB / block）

```
blk   0..15   U-Boot 代码               只读（RSA 校验链，绝不写）
blk  16..18   bootweb.uImage            可写 0x200000..0x260000
blk      19   zxbw_state                可写 0x260000
blk  20..21   U-Boot env（+冗余）       可写 0x280000
blk  22..23   空闲 / state 备用
blk  24..39   others                   只读
blk  40..55   parameter tags            只读（Wi-Fi 校准 / MAC / SN）
blk  56..183  kernel  16 MiB           可写（裸 FIT）
blk 184..2047 ubi     233 MiB          可写（rootfs + rootfs_data）
```

## 编译

本机没有 aarch64 交叉工具链时用 GitHub Actions（`.github/workflows/build-bootweb.yml`）：

```bash
# 云端
git push    # 或手动 workflow_dispatch
# 产物 artifact: bootweb-f7615mv30/bootweb.uImage

# 本地（Ubuntu）
sudo apt install -y build-essential gcc-aarch64-linux-gnu python3
# 通用版（发布用，192.168.1.1 + DHCP）
make -C bootweb clean all BOARD=f7615mv30 CROSS_COMPILE=aarch64-linux-gnu-
# bench 版（本机专用，192.168.0.250 无 DHCP）
make -C bootweb clean all BOARD=f7615mv30 BENCH=1 CROSS_COMPILE=aarch64-linux-gnu-
```

校验：`bootweb.uImage` 为 Legacy uImage，load/entry = 0x8f000000，
ARM64 Standalone，镜像名 `F7615MV30 BootWeb`，头/数据 CRC32 均有效。
CI 现在同时产出 `bootweb-generic.uImage` 与 `bootweb-bench.uImage`。

**CI 已通过**（`rodso/zte-bootweb-f7615mv30` run `48493858320`，commit `23f5876`），
同时产出两个档位：

| 项 | **通用版**（发布用 `bootweb.uImage`） | bench 版（`bootweb-bench.uImage`） |
|---|---|---|
| 恢复台 / DHCP | 192.168.1.1 / 开 | 192.168.0.250 / 关 |
| 总大小 | 48028 B | 47276 B |
| sha256 | `801b89a07b071a38ad7f413242363e3b83d4a482628127be16bd0adf809d8c41` | `1be1f3bb9069d13a8fc8968d476ae410af02c7d926a059c2f35303152cb69bba` |
| header CRC / data CRC | `6bf0a056` / `389d2eb4` | `12097d51` / `244c3f3a` |
| load / entry | 0x8f000000 | 0x8f000000 |
| os / arch / type / comp | 17 / 22 / 1 / 0 | 17 / 22 / 1 / 0 |

两个镜像的 header/data CRC、load/entry、入口字节（非 note 数据）以及恢复台 IP 都已由 CI
校验；远端 Release 下载文件与 sha256sums 逐项 MATCH。

> **重要修复（commit `83b2a14`）**：`aarch64-linux-gnu-ld` 默认插入的
> `.note.gnu.build-id` 会被 `objcopy -O binary` 算进裸镜像头部，使入口指令
> 整体后移 48 字节；`bootm` 跳到 `0x8f000000` 执行的是 note 数据，立即
> `Synchronous Abort`。链接脚本已加 `/DISCARD/ : { *(.note .note.*) }`。
> **此前 Release 中的旧版 uImage 刷进 flash 会崩，务必使用上表版本。**

**真机验证（2026-12-10）**：TFTP 加载本镜像到 RAM 后 `bootm`，按住 WPS：

```
[BootWeb] Hold Reset / WPS button within 3s for Web recovery...
[BootWeb] Button GPIO 30 held -> entering Web recovery
[BootWeb] Starting HTTP Recovery Server (http://192.168.0.250/)...
```

确认 WPS（gpio1.14 / 全局 542，低有效）可进入恢复台。此处 URL 是当时 bench 版；
发布版会把这里显示成 `http://192.168.1.1/`（由 `BW_CONSOLE_URL` 编译期决定）。

预编译产物见本仓库 [Releases](https://github.com/rodso/zte-bootweb-f7615mv30/releases)。注意 `all` 目标在
`BOARD=f7615mv30` 下**只编译 bootweb.uImage**：ZX279131 的
`ctl/zx_bootweb_ctl` 分区布局是硬编码的，对本板无用，本板用 `zte-boot`。

## 现场实测发现（2026-12-09）

在设备 `192.168.0.250` 上做只读 dry-run 时确认了两件必须处理的事：

1. **mtd0 原本是只读的**：`mtdinfo /dev/mtd0` 显示
   `Device is writable: false`，`/sys/class/mtd/mtd0/flags = 0x0`。
   原 DTS 的 `u-boot` 分区带 `read-only`，`flash_erase` / `nandwrite`
   会直接 EPERM。已推送 ZWRT 提交 `f0fc774` 去掉该属性（**只改 u-boot
   一个分区**，others / parameter tags 仍只读），必须刷入新固件后安装器
   才能写入。

2. **设备当前 U-Boot env 的 bootcmd 是坏的**：实际存的是
   ```
   bootcmd="ping 192.168.0.205
   ```
   带前导引号、被截断，没有 `mtd read kernel; bootm ...`。应是之前用串口
   设置 2.5G 所需的 ping 前置时引号/分号处理出错。**也就是说设备目前不能
   冷启动**，重启会停在 U-Boot 提示符；现在跑的 Linux 是那次手动启动后
   一直没重启。安装器生成的 `bw-env.bin` 会把它换成完整 bootcmd，
   因此装 BootWeb 的同时也修复了冷启动。

### 建议操作顺序（顺序不能颠倒）

刷固件必然重启，而重启会立刻暴露坏 bootcmd，所以先修引导再刷机：

1. 准备带可写 mtd0 的固件 `r0-f0fc774`（见
   [rodso/f7615mv30-openwrt Releases](https://github.com/rodso/f7615mv30-openwrt/releases)）。
2. 用 `tools/make_bootfix_env.py` **在你自己的设备上现场生成**
   `bw-env-bootfix-only.bin`：
   ```bash
   # 通过 SSH 读取本机 /dev/mtd0（推荐）
   python3 tools/make_bootfix_env.py --host 192.168.0.250
   # 或用安装器 dry-run 已生成的 mtd0 备份
   python3 tools/make_bootfix_env.py --mtd0 backups/mtd0_u-boot_<时间戳>.bin
   ```
   它会保留**你自己设备**的全部原 env，只把 bootcmd 换成完整值；
   **不要使用别人生成的 env 块**（含对方设备的 MAC / 参数）。
   然后通过 TTL 串口进 U-Boot（重启后因 bootcmd 损坏本就会停在提示符），
   用 TFTP 把它写到 `0x280000`：
   ```
   tftp 0x82000000 bw-env-bootfix-only.bin
   nand erase 0x280000 0x20000
   nand write 0x82000000 0x280000 0x20000
   ```
   这个 env 只把 bootcmd 修成正常值（不含 BootWeb、不加 `.flags`），
   专门用来**先让设备恢复正常冷启动**。不建议在串口里直接敲带引号和
   分号的长 `setenv`——当前这个坏 bootcmd 就是那样来的。
3. `sysupgrade` 刷入新固件，重启后应能自行进入 Linux。
4. 跑 `install_f7615mv30.py --apply` 装 BootWeb（此时再写一次完整 env）。
5. 保留 TTL 串口与 mtd0 备份，验证 `http://192.168.0.250/` 后再撤。

## 安装（在电脑上运行，通过 SSH）

前置条件：设备已刷入带 **u-boot 分区可写** 的固件（DTS 去掉 `read-only`），
SSH 免密可用，`mtd` / `flash_erase` / `nandwrite` 存在（ImmortalWrt 默认都有）。

```bash
# 1. 先干跑，只备份、只生成文件，不写设备
python3 tools/install_f7615mv30.py --image dist/bootweb.uImage

# 2. 确认输出无误后真正安装
python3 tools/install_f7615mv30.py --image dist/bootweb.uImage --apply

# 3. 重启（首次自动进恢复台）
ssh root@192.168.0.250 reboot
```

> **首次启动的坑**：安装器把 state 写成 `mode=2`（一次性进恢复台），而恢复台
> 是**死循环**、没有退出路径。如果网线插在 2.5G 口（lan1）、或电脑不同网段，
> 就既进不了网页也没法回 OpenWrt，只能断电。想先正常启动、之后靠按键进恢复台，
> 安装完就把 state 改回正常模式（不要重启）：
>
> ```bash
> ssh root@192.168.0.250 '
>   flash_erase /dev/mtd0 0x260000 1 &&
>   nandwrite -s 0x260000 -p /dev/mtd0 /usr/share/bootweb/state-owrt.bin &&
>   sync'
> # 回读确认 mode=0（前 12 字节 5a 58 42 57 01 00 00 00 00 00 00 00）
> ssh root@192.168.0.250 'dd if=/dev/mtd0 bs=2048 skip=1216 count=1 | hexdump -C | head -1'
> ```

安装器会：
1. 校验 `/proc/mtd` 是 F7615MV30 的 5 分区布局；
2. 把整个 u-boot 分区备份到 `backups/mtd0_u-boot_<时间戳>.bin`；
3. 读取现有 U-Boot env 并保留全部变量，仅替换 `bootcmd` 与 `.flags`，
   `.flags` 排在 `bootcmd` 之后（U-Boot env_import 的要求）；
4. 擦除 blk16..20 并写入 bootweb.uImage、state、env，回读校验；
5. 安装 `/usr/sbin/zte-boot` 与两个 state 模板。

新的 bootcmd（保留 2.5G 必需的 ping，并让 BootWeb 返回后继续原启动链）：

```
ping 192.168.0.205;
nand read 0x8f000000 0x200000 0x40000; bootm 0x8f000000;
mtd read kernel 0x88000000; bootm 0x88000000#config-1
```

`0x8f000000` 必须等于 uImage 的 load/entry 地址：裸机程序链接在
`0x8f000000`（`bootweb.ld`），是位置相关的，U-Boot standalone 不会替它重定位。

### 关于 bootcmd 里的 ping（换环境 / 交付给别人时）

`ping 192.168.0.205` **不是联网检测，也不需要那台机器存在**。它的唯一作用是
触发原厂 U-Boot 的 `eth bring-up`（`outerphy info init → xmac0 → uni serdes init`），
把 RTL8226 的 SerDes 配成 2500BASE-X。这一步在发 ARP/ICMP **之前**就完成了，
ping 通不通与结果无关。

同系列 ZX279133 / RTL8226 板（D840N）的断电 A/B 实测：

| 场景 | 结果 |
|---|---|
| bootcmd 含 ping | `1e:7580=0x9416`、`758d=0x801e`（送码）、`a434=0x1a1c`、carrier=1 / 2500 Mbps |
| bootcmd 不含 ping | PHY 未初始化、无 carrier、2.5G 口不通 |
| ping 目标可达 | 0.54 s |
| ping 目标不可达 | `host ... is not alive`，0.99 s，PHY 照样初始化完毕 |

U-Boot 的 ping 只发一轮、失败即返回；bootcmd 用 `;` 分隔，ping 返回非零
**不会中断**后面的 `nand read / bootm`。因此：

- 设备拿到任何网段、给任何人用，都**不需要**存在一台 `192.168.0.205`；
  启动只多不到 1 秒，日志里出现 `host ... is not alive` 属正常。
- **不要删掉 ping，也不要把 `;` 改成 `&&`**（后者会因 ping 失败中断启动）。
- `ipaddr` / `serverip` 只影响 U-Boot 阶段的 ping / TFTP。日常启动不用管；
  只有要在新环境用 U-Boot TFTP 恢复时，才按现场改这两个变量。
- **未实测边界**：拔掉网线、或线只插在 1GbE 口时冷启动，U-Boot 是否仍完整
  跑一遍 outerphy 初始化没有验证过。交付前建议现场断电冷启动实测一次。

**回滚**：`python3 tools/install_f7615mv30.py --restore backups/mtd0_u-boot_xxx.bin --apply`
（推荐，直接整块写回 mtd0）。注意 `.flags=bootcmd:sr` 中的 `r` 会阻止 U-Boot
`setenv bootcmd` 修改该变量，所以在 U-Boot 里回滚要先用
`setenv .flags` 清掉标志，或直接用上面的 `--restore`。

## 使用

### 物理按键进入恢复台（2026-12-10 实测）

在**开机的前 3 秒内**按住下列任一按键即可进入恢复台，松开则正常引导 OpenWrt：

| 按键 | GPIO | 全局编号 | 有效电平 | 位置 |
|---|---|---|---|---|
| **Reset** | gpio0.0 | 512 | 低 | 机身侧面的孔内复位键（卡针/笔尖长按） |
| **WPS** | gpio1.14 | 542 | 低 | 面板 WPS 键 |

实现要点：

- `gpio_init()` 打开 LSP0 GPIO 时钟并把这两个脚设为输入；按键检测在 `bootweb_main`
  的 3 秒窗口内轮询，持续按约 500 ms 才判定有效（防抖）。
- `recovery_button_pressed()` 返回按下的 GPIO 编号，**没有按键返回 -1**——不能用
  0 表示"无按键"，因为 Reset 本身就是 gpio0.0 = 0，否则复位键永远读不到。
- 前面板 LED 是 16 位移位寄存器（gpio1.7/1.10/1.11，未实测），裸机不驱动，
  所以按键窗口没有 LED 闪烁提示，以串口输出为准。
- 这种方式**不改 U-Boot env / state**，一次有效、按一次进一次；冷启动若不按键
  完全走原来的 `bootcmd`（ping → bootweb → kernel），不影响 2.5G outerphy 初始化。

| 动作 | 命令 / 位置 |
|---|---|
| 进入恢复台 | 开机 3 秒内按住 Reset 或 WPS；或 `zte-boot bootweb && reboot` |
| 回到 OpenWrt | `zte-boot owrt && reboot`（恢复台里点「立即重启设备」也会自动复位 state） |
| 打开恢复台 | 通用版：浏览器 `http://192.168.1.1/`（电脑设 DHCP 自动获取，会得到 192.168.1.100）；bench 版：`http://192.168.0.250/`（本机 192.168.0.205 静态） |
| 刷固件 | 上传 `*-squashfs-sysupgrade.bin`；会拆出 `/kernel` 写 kernel 分区、`/root` 合成 UBI 写 ubi 分区 |
| 分区备份 | 恢复台「全部分区备份下载」mtd0..mtd4 |
| 升级 BootWeb | 恢复台「更新 BootWeb」上传新的 `bootweb.uImage`（8 项安全校验） |

## 已知限制

- 物理按键进入需要**在开机 3 秒内按住** Reset（孔内按键）或 WPS；错过窗口请用 `zte-boot bootweb && reboot`。
- 前面板 LED 是 16 位移位寄存器（未实测驱动），BootWeb 不点亮任何 LED，按键检测不依赖 LED。
- 通用版恢复台提供 DHCP（下发 192.168.1.100/24，网关 192.168.1.1）；bench 版不提供 DHCP，电脑需设 192.168.0.x 静态。这是编译期差异，见「两种编译档位」。
- 恢复台只在 1GbE 口可用；2.5G lan1 由 U-Boot 初始化，冷启动的 `ping` 不能删（见「关于 bootcmd 里的 ping」）。
- 「重建 UBI」在本板上无意义（本来就是 233 MiB 单一 UBI 分区），保留但一般无需点击。
- 改 `bootcmd` 属于引导级操作，务必先确认备份文件已生成，并保留 TTL 串口。
