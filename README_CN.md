# 编译sepolicy-analyze arm64版本

## 说明

sepolicy-analyze为aosp下的工具,默认只支持linux,可以通过修改部分代码编译出arm64版本,可以直接在android下运行.

当前代码基于android16-qpr2-release(2025-12-05)

out目录下为编译好的可执行文件,可直接使用

test_policy为样例二进制policy,可用来测试

## 编译

### 下载aosp源码

https://source.android.com/docs/setup/download

建议下载android16-qpr2-release/android-16.0.0_r4 或以后的分支

### 目录

system/sepolicy/tools/sepolicy-analyze

### 修改文件

修改了Android.bp,sepolicy-analyze.c,attribute.c 可以通过对比直接合入差异新版本对应的代码

### 编译

假设aosp的根目录为~/aosp_16(代码基线android16-qpr2-release)

设置变量

```
export AOSP_BASE=~/aosp_16
```

编译

```
cd $AOSP_BASE
source build/envsetup.sh
lunch aosp_arm64-bp4a-userdebug
cd system/sepolicy/tools/sepolicy-analyze
mm
```

## 输出路径
out/target/product/generic_arm64/system/bin/sepolicy-analyze_arm64

## 使用

```
cd out
adb push sepolicy-analyze_arm64 /data/local/tmp
adb push test_policy /data/local/tmp
adb shell chmod +x /data/local/tmp/sepolicy-analyze_arm64
adb shell /data/local/tmp/sepolicy-analyze_arm64 /data/local/tmp/test_policy attribute untrusted_app -r
domain
appdomain
untrusted_app_all
netdomain
bluetoothdomain
coredomain

```



## linux版本

```
cd $AOSP_BASE
make sepolicy-analyze
```

### 输出目录

out/host/linux-x86/bin
