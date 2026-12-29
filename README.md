# PEQM00 GKI 6.6 内核

PEQM00（MT6877 / oplus6877）的 GKI 6.6 内核 boot 镜像发布，基线 stock 6.6.143。

## 环境

- 机器：PEQM00（M79PAU7XTG6HJN49）
- 系统：Android 13 GSI（LineageOS 20 / TrebleDroid arm64_bvN）；ColorOS 11（PEQM00_11_A.20）也能用，需先刷禁用 AVB 的 vbmeta，见「ColorOS 11 启动」
- 内核：6.6.143-oplus6877-peqm00+
- dtb 和 ramdisk 沿用 stock 的

## 镜像

| 文件 | 内核版本 | sha256 | 说明 |
| --- | --- | --- | --- |
| images/boot-peqm00-gki66-rebuild-pure-20261222.img | #15 | 8d87fd209e24c65c6362f4ea8a3b96a6a88a8c6675da505b418f0ec627c899cc | 纯净版 |
| images/boot-peqm00-gki66-rebuild-lkm-20261222.img | #18 | 1af0e159a65b780035d1457df02d4df41994c1fe6964f1fa0f7bb596f785b5d7 | 纯净版 + KernelSU v3.3.2（LKM） |
| images/boot-peqm00-gki66-pure-20261229.img | #31 | 7a30461f10d9d42269f23ce320c3b765b0b25cf7ef540024e558231ac1006906 | 纯净版（最新：CS247–CS249 vcu/venc 修复，scrcpy h264 可用） |
| images/boot-peqm00-gki66-bakasu-20261229.img | #32 | 38a05ceb0ff9fc06b1562dbec6a77e6469989e8fc50ec9b93dcbe9bde5dbdc23 | 纯净版 + BakaSU（原 ReSukiSU）内核 root，配 stock ramdisk |

刷入：

```bash
adb root
adb push images/boot-peqm00-gki66-rebuild-pure-20261222.img /data/local/tmp/boot.img
adb shell "dd if=/data/local/tmp/boot.img of=/dev/block/by-name/boot bs=4096; sync"
adb reboot
```

刷之前最好留一份原厂 boot，万一不开机可以 `fastboot flash boot` 刷回去。

## ColorOS 11 启动（Android 11 / PEQM00_11_A.20）

同一份 boot 镜像可以直接在 ColorOS 11 上用，但 **ColorOS 11 原厂 vbmeta 是开启 AVB 校验的**（flags = `0x00`）。刷入非原厂 boot 后，LK 会顺着 vbmeta 里指向 `boot` 的 CHAIN 去校验 boot 分区内嵌的 vbmeta（原厂 boot 镜像后面 0xfc8000 处），校验失败就触发 `ASSERT at platform/common/boot/boot_info.c:554: g_boot_info.hdr_loaded`，表现为 `lk_crash` 无限重启。

所以要先关掉 vbmeta 的校验，再刷 boot 镜像。

### 需要的文件

| 文件 | 说明 | sha256 |
| --- | --- | --- |
| `vbmeta/vbmeta-cos11-disable.img` | ColorOS 11 原厂 vbmeta，只改 1 字节：offset `0x7b` 的 flags `0x00` → `0x03`（HASHTREE_DISABLED \| VERIFICATION_DISABLED） | 5cda8b150ae8227416d3104aec252401e6a3331d54e7b44f9361042b89cc4e4b |
| `images/boot-peqm00-gki66-rebuild-pure-20261222.img` | 6.6.143 内核 boot 镜像（与 GSI 用的是同一份） | 8d87fd209e24c65c6362f4ea8a3b96a6a88a8c6675da505b418f0ec627c899cc |

### 刷入（fastboot）

设备已解锁（`verifiedbootstate=orange`、`flash.locked=0`）时：

```bash
fastboot flash vbmeta vbmeta/vbmeta-cos11-disable.img
fastboot flash boot images/boot-peqm00-gki66-rebuild-pure-20261222.img
fastboot reboot
```

也可以让 fastboot 直接改原厂 vbmeta（等价）：

```bash
fastboot --disable-verity --disable-verification flash vbmeta stock_vbmeta.img
```

> 原厂 lk 下 `adb reboot bootloader` 可能直接回系统、进不了 fastboot（`fastboot_unlock_verify fail`）。遇到这种情况用下面的 TWRP / recovery root shell dd 写入。

### 刷入（TWRP / recovery 的 adb shell，root）

```bash
adb push vbmeta/vbmeta-cos11-disable.img /tmp/vbmeta.img
adb push images/boot-peqm00-gki66-rebuild-pure-20261222.img /tmp/boot.img
adb shell "dd if=/tmp/vbmeta.img of=/dev/block/by-name/vbmeta bs=4096; sync"
adb shell "dd if=/tmp/boot.img of=/dev/block/by-name/boot bs=4096; sync"
adb reboot
```

### 说明

- 只需要写 `vbmeta` 和 `boot` 两个分区，其它分区不动。
- ColorOS 11 原厂 cmdline 是 `bootopt=64S3,32N2,64N2 buildvariant=user`；上面这份镜像 cmdline 里是 `buildvariant=userdebug`，实测在 ColorOS 11 上同样正常启动，不用重新打包。
- 重刷 ColorOS 11 原厂固件（或 OTA）后 vbmeta 会恢复成校验开启，需要再刷一次 `vbmeta/vbmeta-cos11-disable.img`。
- 想回退：刷回 ColorOS 11 原厂 vbmeta 和原厂 boot（请提前从设备 `dd` 读回备份）。

## 能用的

- 开机、adb、root
- 显示和触摸（FT3518）
- 相机（四摄，闪光灯拍照没问题）
- 音频：播放、录音、TFA9873
- 通话语音：VoLTE 能打通，听筒和送话器都有声
- WiFi
- 蓝牙：开关、扫描、配对、OPP 文件收发
- 指纹（屏下）：内核驱动和 TA 已通，HAL 正常
- 90Hz：内核已支持
- 充电状态上报

## 内核侧还没搞定的

- 快充/充电电流：charger_manager 没 probe，现在电流走固件默认，插电脑 USB 只有 100mA 左右，原装充电器的快充没实测

## 没测过的

- GPU DVFS：负载和频率能联动，游戏这种重载场景没系统测
- 蓝牙 A2DP/HFP 音频、WiFi 热点

## GSI 侧说明（非内核）

- 90Hz 默认值：GSI 默认峰值 60Hz，要手动设：

  ```bash
  adb shell settings put system peak_refresh_rate 90
  adb shell settings put system min_refresh_rate 90
  ```

- 屏下指纹：GSI 的 config_udfps_sensor_props 是空的，系统把它当后置指纹，要改 GSI overlay
- IMS：重启后 TrebleApp 会把属性改回 floss；com.mediatek.ims 第一次启动会因为 SELinux 写属性失败崩一次
- 蓝牙地址是 GSI 默认的 5E:54:46:54:00:45，不是 NVRAM 里的

## KernelSU

LKM 版带 KernelSU v3.3.2（32767），管理器在 `KernelSU/KernelSU_v3.3.2_32767-release.apk`，装上打开会显示 LKM / 工作中，不会弹 GKI 测试环境提示。

## BakaSU（原 ReSukiSU）

`images/boot-peqm00-gki66-bakasu-20261229.img`（#32）集成 BakaSU（仓库 `Baka-SU/BakaSU`，原 ReSukiSU，源自 SukiSU-Ultra）内核级 root：

- 内核配置 `CONFIG_KSU=y`，默认 Tracepoint Syscall Redirect hook（GKI2，5.10+，arm64）
- 管理端：`BakaSU/BakaSU_v1.0.0_35341-arm64-v8a-release.apk`（包名 `com.resukisu.resukisu`）
- 内核级 root，ramdisk 用原厂（非 Magisk 补丁版），刷入即带 root，不需要 Magisk
- 内核基线 = 纯净版 #31 的全部改动（含 CS247–CS249 vcu/venc 修复）

## 说明

- 这个内核只针对 PEQM00，别刷别的机器
- dtb 必须用 stock 衍生的，自己编译 DTS 刷入会 lk_crash
