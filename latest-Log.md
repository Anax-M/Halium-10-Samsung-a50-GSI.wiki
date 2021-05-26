### This is the Logs Page
***
`============================================
PLATFORM_VERSION_CODENAME=REL
PLATFORM_VERSION=10
TARGET_PRODUCT=aosp_arm
TARGET_BUILD_VARIANT=eng
TARGET_BUILD_TYPE=release
TARGET_ARCH=arm
TARGET_ARCH_VARIANT=armv7-a-neon
TARGET_CPU_VARIANT=generic
HOST_ARCH=x86_64
HOST_2ND_ARCH=x86
HOST_OS=linux
HOST_OS_EXTRA=Linux-5.12.5-arch1-1-x86_64-Arch-Linux
HOST_CROSS_OS=windows
HOST_CROSS_ARCH=x86
HOST_CROSS_2ND_ARCH=x86_64
HOST_BUILD_TYPE=release
BUILD_ID=QQ3A.200805.001
OUT_DIR=out
============================================
[100% 1/1] out/soong/.bootstrap/bin/soong_build out/soong/build.ninja
FAILED: out/soong/build.ninja
out/soong/.bootstrap/bin/soong_build -t -l out/.module_paths/Android.bp.list -b out/soong -n out -d out/soong/build.ninja.d -globFile out/soong/.bootstrap/build-globs.ninja -o out/soong/build.ninja Android.bp
error: device/samsung/universal9610-common/hidl/boot/Android.bp:15:1: module "android.hardware.boot@1.0-impl.exynos9610" already defined
       device/motorola/exynos9610-common/hidl/boot/Android.bp:15:1 <-- previous definition here
error: device/motorola/exynos9610-common/hidl/usb/Android.bp:15:1: module "android.hardware.usb@1.1-service.exynos9610" already defined
       device/samsung/universal9610-common/hidl/usb/Android.bp:15:1 <-- previous definition here
error: device/samsung/universal9610-common/hidl/vibrator/Android.bp:15:1: module "android.hardware.vibrator@1.0-service.exynos9610" already defined
       device/motorola/exynos9610-common/hidl/vibrator/Android.bp:15:1 <-- previous definition here
error: device/motorola/exynos9610-common/hidl/light/Android.bp:15:1: module "android.hardware.light@2.0-service.exynos9610" already defined
       device/samsung/universal9610-common/hidl/light/Android.bp:15:1 <-- previous definition here
11:30:21 soong bootstrap failed with: exit status 1
make: *** [build/make/core/main.mk:21: run_soong_ui] Fehler 1
`