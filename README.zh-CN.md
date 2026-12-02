# omarchy-zfs（中文说明）

[English README](README.md)

面向 [Omarchy](https://omarchy.org) Quattro 的 **root-on-ZFS + [ZFSBootMenu](https://zfsbootmenu.org/) 支持层**，按 Arch 原生方式打包。

Omarchy Quattro 完全由 Arch 软件包提供。`omarchy-zfs` 是一个依赖原生 Omarchy 的软件包，它把 ZFS 相关文件都放进由包管理的真实路径，并配套 pacman hooks。这样不会留下“悬空文件”，`omarchy update` 也不会悄悄把 ZFS 层拆掉。

## 它安装了什么

| 路径 | 用途 |
|---|---|
| `/usr/bin/omarchy-fs-{type,zfs,btrfs}` | 检测根文件系统类型 |
| `/usr/bin/omarchy-cmdline-add` | 与引导器无关的内核命令行修改（ZFS 上写 ZBM 属性） |
| `/usr/bin/omarchy-refresh-zbm` | 重建 ZBM 启动镜像，并检查 ESP 上是否泄漏池密钥 |
| `/usr/bin/omarchy-zfs-boot-images` | 为所有带 ZFS 模块的内核准备 `/boot/vmlinuz-*` 和内嵌密钥的 initramfs |
| `/usr/bin/omarchy-zfs-snapshot` | 手动创建/恢复系统快照 |
| `/usr/bin/omarchy-zfs-autosnap` | 升级前自动快照与保留策略 |
| `/usr/bin/omarchy-zfs-scrub` | 对池执行 `zpool scrub`（月度 timer） |
| `/usr/bin/omarchy-zfs-kernel-compat-check` | 阻止安装 zfs-dkms 无法构建的 kernel 升级 |
| `/usr/bin/omarchy-zfs-ensure-mkinitcpio` | **自愈**：恢复 mkinitcpio 里的 `zfs` hook |
| `/usr/bin/omarchy-zfs-snapper-guard` | **自愈**：清除非 btrfs 的陈旧 snapper 配置 |
| `/usr/bin/omarchy-zfs-bootorder-guard` | **自愈**：保持 ZFSBootMenu 在 EFI BootOrder 第一位 |
| `/usr/bin/omarchy-zfs-boot-mounts-setup` | 让 opt-in 池在启动时通过 `zfs-mount-generator` 挂载数据集并加载密钥 |
| `/usr/bin/omarchy-zfs-module-check` | 检查已安装内核是否缺少 `zfs.ko` |
| `/usr/bin/omarchy-zfs-pacman-repo` | **自愈**：Omarchy 重写 pacman.conf 后恢复 `[omarchy-zfs]` 仓库 |
| `/usr/bin/omarchy-zfs-hibernation-{setup,remove,available}` | zvol swap 休眠支持（实验性） |
| `/usr/bin/omarchy-bootstrap-zfs` | 池/数据集/ZBM bootstrap（安装与恢复用） |

完整的 pacman hooks、systemd units、ZBM 配置和 mkinitcpio drop-in 列表见英文 README。

## 启动安全保证

`omarchy update` 每次都会执行 `pacman -Syu --overwrite '*/omarchy_hooks.conf'`，把 Omarchy 的 mkinitcpio `HOOKS` 配置覆盖回不带 `zfs` 的版本。随后 kernel 的 mkinitcpio hook 会重新生成 initramfs —— 如果 `zfs` hook 丢失，下次启动就会坏。

`zz-omarchy-zfs-ensure-mkinitcpio.hook` 会在事务最后运行。它重新计算有效的 `HOOKS`，在 `filesystems` 前插入 `zfs`，写入我们自己的 `zz-omarchy-zfs.conf`，并重建 initramfs 与 ZBM。上游新增的 hook 会被继承，我们只保证 `zfs` 的位置正确。

## 内核保证

ZFSBootMenu 从加密池里的 `/boot` 启动 kernel + initramfs 组合。Omarchy 4.5 里，`limine-mkinitcpio-hook` 遮蔽了 mkinitcpio 的安装 hook，因此只有 `omarchy-zfs-boot-images` 会把这些文件放进 `/boot`。

它会为每个拥有 ZFS 模块的内核准备：

- `/boot/vmlinuz-<pkgbase>`
- `/boot/initramfs-<pkgbase>.img`，其中内嵌并验证池密钥

没有 ZFS 模块的内核会被跳过，避免 ZBM 提供一个无法导入池的内核。

Omarchy 4.5 默认安装 `linux-omarchy`。这是 7.2 内核，需要 OpenZFS 2.4.4 或更新版本。升级前请先单独升级 ZFS：

```sh
yay -S aur/zfs-dkms aur/zfs-utils
```

保留 `aur/` 前缀，因为 `[archzfs]` 里的 zfs-dkms 版本较旧。

## 池密钥不能出现在 ESP

池密钥只能放在加密池内部的 initramfs 中。`omarchy-zfs-ensure-mkinitcpio` 会移除会把密钥写进所有 initramfs 的旧 drop-in。`omarchy-refresh-zbm` 会检查 ESP，确认没有任何 UKI 或文件携带池密钥。如果密钥曾经出现在 ESP 上，应视为已泄漏，并更换池 passphrase。

## hostid 保证

ZFS 会把创建主机的 hostid 记录进池标签，hostid 不匹配时会拒绝导入池。因此 `/etc/hostid` 必须进入每个 initramfs。我们用静态的 `/etc/mkinitcpio.conf.d/zz-omarchy-zfs-hostid.conf` 保证这一点，不依赖其他 hook。

## 安装

从项目 pacman 仓库安装：

```sh
curl -fsSL https://omarchy-zfs.com/repo/omarchy-zfs.gpg | sudo pacman-key --add -
sudo pacman-key --lsign-key A38BB6838242C1A193FF7D481360E72C018F296D
sudo tee -a /etc/pacman.conf >/dev/null <<'EOF'

[omarchy-zfs]
Server = https://omarchy-zfs.com/repo/any
EOF
sudo pacman -Sy omarchy-zfs
```

## 从源码构建

```sh
makepkg -f            # 或：makepkg -f --nodeps
```

## ISO

完整 ISO 构建说明见 [`iso/README.md`](iso/README.md)。

本 fork 的 GitHub Actions 会直接在 Arch Linux container 中构建 ISO，不需要嵌套 Docker。构建完成后会：

1. 校验 ISO、`zfs.ko`、`initramfs-linux-omarchy.img` 和 `mount.zfs` 依赖
2. 生成 SHA256
3. 使用多卷 zip 拆成小于 2GiB 的分卷
4. 创建 GitHub Release 并上传：
   - `*.zip` / `*.z01` / `*.z02` ... 多卷 zip
   - `*.sha256`
   - `zip-parts.sha256sum`
   - `build-issues.log`
   - `README.zh-CN.md`

### 下载与解压 ISO

GitHub Release 单个附件不能超过 2GiB，所以 ISO 以多卷 zip 发布。请把同一个 release 里的所有 `.zip`、`.z01`、`.z02` ... 文件下载到同一个目录，然后执行：

```sh
unzip <iso文件名>.zip
sha256sum -c <iso文件名>.sha256
```

解压后得到完整 ISO。无需手动合并脚本。

## Release 说明

Release 页面会提供中英文对照说明：英文在前，中文在后。中文版也会作为 `README.zh-CN.md` 单独上传到 release assets。

## 状态

Phase 1（软件包）。完整迁移/分发计划、验证清单和竞争定位见 `PLAN-quattro-zfs.md`。
