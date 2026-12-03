# omarchy-zfs（中文说明）

[English README](README.md)

给 Omarchy Quattro 使用的 root-on-ZFS 与 ZFSBootMenu 支持包。

## 这是什么

`omarchy-zfs` 让 Omarchy 以 ZFS 作为根文件系统启动，并提供快照、回滚、启动环境管理和 ZFSBootMenu 支持。它以 Arch 软件包形式安装，并通过 pacman hooks 保证 ZFS 相关组件在 Omarchy 更新后仍然可用。

## 安装

```sh
curl -fsSL https://omarchy-zfs.com/repo/omarchy-zfs.gpg | sudo pacman-key --add -
sudo pacman-key --lsign-key A38BB6838242C1A193FF7D481360E72C018F296D
sudo tee -a /etc/pacman.conf >/dev/null <<'EOF'

[omarchy-zfs]
Server = https://omarchy-zfs.com/repo/any
EOF
sudo pacman -Sy omarchy-zfs
```

## 常用功能

- 系统更新前自动快照
- 手动创建和恢复系统快照
- ZFSBootMenu 启动环境管理
- 内核与 ZFS 版本兼容性检查
- 定期 `zpool scrub`

## ISO 镜像

ISO 用于全新安装。项目提供 GitHub Actions 自动构建，构建完成后会发布到 GitHub Releases。

由于 GitHub Release 单个附件不能超过 2 GiB，ISO 使用多卷 zip 发布。请把同一个 release 里的所有 `.zip`、`.z01`、`.z02` ... 文件下载到同一个目录，然后执行：

```sh
unzip <iso文件名>.zip
sha256sum -c <iso文件名>.sha256
```

解压后得到完整 ISO，不需要手动合并脚本。

Release 页面同时提供英文和中文说明，中文 README 也会作为附件上传。

## 从源码构建

```sh
makepkg -f
```

## 更多信息

完整技术设计、迁移计划、验证清单和分发说明见英文 README 与 `PLAN-quattro-zfs.md`。
