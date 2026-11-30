# openKylin 3.0 空间智能 Alpha R3.2 · VR700

本版适用于联想拯救者 VR700（奇遇 DREAM Pro，原厂 Android 型号 `iQIYI-A7-LP`）。系统盘是 24 GiB 的可写 ARM64 ext4 镜像，存放在头显现有 ext4 `osstore` 分区的 `/systems/vr700-alpha/rootfs.img`。启动镜像使用 VR700 内核、设备树和 `recovery_b`。开发系统可以继续放在自己的目录里。

## 安装前

电脑准备 Python 3、Android Platform Tools（adb）和 OpenSSL。解开镜像包与配套文档脚本包到同一目录，预留至少 25 GiB 解压空间。头显需已进入原厂 Android B，允许这台电脑 USB 调试，并能授权 Magisk root。头显的 ext4 `osstore` 需要至少 24 GiB 加 64 MiB 可用空间。没有该分区时请先完成 VR700 专用存储准备，并备份个人资料。

## 安装

在解压目录执行以下命令。多台设备同时连接时，为每条安装器命令附加 `--serial 设备序列号`。

```sh
sha256sum -c SHA256SUMS
python3 install-vr700.py check
python3 install-vr700.py install
adb install -r openkylin.apk
```

安装器将原 recovery 保存到电脑的 `vr700-device-backup` 目录。请保管此目录。输入 `INSTALL` 后设置本机账号 `xr` 的密码。安装器先读回系统镜像，从本机原厂 Android 导入四摄像头标定和 SEE 传感器注册表，最后写入并完整读回 `recovery_b`。

在 Android 中打开 **openKylin**，授予 root 权限并确认重启，或运行 `adb reboot recovery`。进入空间桌面后，唤醒左右手柄，将灯环朝向摄像头。分别移动两只手柄，用射线指向界面项并扣扳机。镜像使用 VR700 原厂系统应用中的左右手柄模型。

## 可选手势资源

持有 R3.2 的可选手势资源包时，在头显的 openKylin 系统中安装，并将 VR700 手势配置指向包内资源。已有手工导入的同名目录时保留原目录。

```sh
sudo apt install ./xr-hand-assets-quest_1.0_arm64.deb
sudo mkdir -p /var/lib/xr-hand-tracking/vr700
if ! test -e /var/lib/xr-hand-tracking/vr700/quest && ! test -L /var/lib/xr-hand-tracking/vr700/quest; then
    sudo ln -s /usr/lib/xr-hand-assets-quest /var/lib/xr-hand-tracking/vr700/quest
fi
```

保存工作后正常重启，从 Android 重新进入 openKylin，在系统输入设置中启用手势。

## 返回与还原

正常重启进入原厂 Android B。需要恢复安装前的 recovery 时，在同一台电脑从原备份目录旁运行以下命令，并按提示输入 `RESTORE`。

```sh
python3 install-vr700.py restore --backup vr700-device-backup
```

还原操作校验原始备份并读回整块 recovery。系统盘和个人数据保留在 osstore。
