### This is the Logs Page
***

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
