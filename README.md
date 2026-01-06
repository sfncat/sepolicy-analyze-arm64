# Compile sepolicy-analyze arm64 version
[README CN version](README_CN.md)
## Notes

sepolicy-analyze is a tool under AOSP, which defaults to supporting only Linux. It can be compiled into an arm64 version by modifying some code, and it can run directly on Android.

The current code is based on android16-qpr2-release (2025-12-05)

The out directory contains the compiled executable files, which can be used directly

test\_policy is a sample binary policy that can be used for testing

## Compiling

### Download AOSP source code

[https://source.android.com/docs/setup/download](https://source.android.com/docs/setup/download)

It is recommended to download the android16-qpr2-release/android-16.0.0\_r4 or later branch

### Directory

system/sepolicy/tools/sepolicy-analyze

### Modified files

The Android.bp, sepolicy-analyze.c, and attribute.c files have been modified. Differences can be directly merged into the new version's corresponding code through comparison.

### Compiling

Assume the root directory of AOSP is ~/aosp\_16 (code baseline android16-qpr2-release)

Setting variables

```
export AOSP_BASE=~/aosp_16
```

Compiling

```
cd $AOSP_BASE
source build/envsetup.sh
lunch aosp_arm64-bp4a-userdebug
cd system/sepolicy/tools/sepolicy-analyze
mm
```

## Output path

out/target/product/generic\_arm64/system/bin/sepolicy-analyze\_arm64

## Usage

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

## Linux version

```
cd $AOSP_BASE
make sepolicy-analyze
```

### Output directory

out/host/linux-x86/bin