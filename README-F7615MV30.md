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
| 恢复台 IP | 192.168.1.1 + DHCP 下发 192.168.1.100 | **192.168.0.250，DHCP 关闭** |
| 进入方式 | 物理按键 / zte-boot | **zte-boot**（无已测量按键 GPIO） |
| 2.5G lan1 | — | 由 **U-Boot `ping`** 初始化 RTL8226，内核用 fixed-link |

## 硬约束（务必遵守）

- **本机 IP 固定 192.168.0.205，绝不能改**；设备侧固定 192.168.0.250。
- 恢复台因此改为 192.168.0.250，**不运行 DHCP**，不会污染局域网 DNS/网关。
- 设备 dnsmasq / DHCP / DNS 保持关闭。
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
make -C bootweb clean all BOARD=f7615mv30 CROSS_COMPILE=aarch64-linux-gnu-
```

校验：`bootweb.uImage` 为 Legacy uImage，load/entry = 0x8f000000，
ARM64 Standalone，镜像名 `F7615MV30 BootWeb`，头/数据 CRC32 均有效。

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
nand read 0x8e000000 0x200000 0x40000; bootm 0x8e000000;
mtd read kernel 0x88000000; bootm 0x88000000#config-1
```

**回滚**：`python3 tools/install_f7615mv30.py --restore backups/mtd0_u-boot_xxx.bin --apply`
或用 TTL 串口打断到 U-Boot 后 `setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'; saveenv`。

## 使用

| 动作 | 命令 / 位置 |
|---|---|
| 进入恢复台 | `zte-boot bootweb && reboot` |
| 回到 OpenWrt | `zte-boot owrt && reboot`（恢复台里点「立即重启设备」也会自动复位 state） |
| 打开恢复台 | 浏览器 `http://192.168.0.250/`（本机 192.168.0.205 静态，无需改网络） |
| 刷固件 | 上传 `*-squashfs-sysupgrade.bin`；会拆出 `/kernel` 写 kernel 分区、`/root` 合成 UBI 写 ubi 分区 |
| 分区备份 | 恢复台「全部分区备份下载」mtd0..mtd4 |
| 升级 BootWeb | 恢复台「更新 BootWeb」上传新的 `bootweb.uImage`（8 项安全校验） |

## 已知限制

- 无物理按键进入方式（F7615MV30 的 OEM DTB 没有可测量的按键 GPIO），用 `zte-boot`。
- 恢复台不提供 DHCP，电脑请保持/设置 192.168.0.x 静态地址。
- 恢复台只在 1GbE 口可用；2.5G lan1 由 U-Boot 初始化，冷启动的 `ping` 不能删。
- 「重建 UBI」在本板上无意义（本来就是 233 MiB 单一 UBI 分区），保留但一般无需点击。
- 改 `bootcmd` 属于引导级操作，务必先确认备份文件已生成，并保留 TTL 串口。
