# PEQM00 GKI 6.6 内核

PEQM00（MT6877 / oplus6877）的 GKI 6.6 内核 boot 镜像发布，基线 stock 6.6.143。

## 环境

- 机器：PEQM00（M79PAU7XTG6HJN49），Android 13 GSI（LineageOS 20 / TrebleDroid arm64_bvN）
- 内核：6.6.143-oplus6877-peqm00+
- 只刷 boot 分区，dtb 和 ramdisk 沿用 stock 的

## 镜像

| 文件 | 内核版本 | sha256 | 说明 |
| --- | --- | --- | --- |
| images/boot-peqm00-gki66-rebuild-pure-20261222.img | #15 | 8d87fd209e24c65c6362f4ea8a3b96a6a88a8c6675da505b418f0ec627c899cc | 纯净版 |
| images/boot-peqm00-gki66-rebuild-lkm-20261222.img | #18 | 1af0e159a65b780035d1457df02d4df41994c1fe6964f1fa0f7bb596f785b5d7 | 纯净版 + KernelSU v3.3.2（LKM） |

刷入：

```bash
adb root
adb push images/boot-peqm00-gki66-rebuild-pure-20261222.img /data/local/tmp/boot.img
adb shell "dd if=/data/local/tmp/boot.img of=/dev/block/by-name/boot bs=4096; sync"
adb reboot
```

刷之前最好留一份原厂 boot，万一不开机可以 `fastboot flash boot` 刷回去。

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

## 说明

- 这个内核只针对 PEQM00，别刷别的机器
- dtb 必须用 stock 衍生的，自己编译 DTS 刷入会 lk_crash
