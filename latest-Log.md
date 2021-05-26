### This is the Logs Page

[100% 2/2] out/soong/.bootstrap/bin/soong_build out/soong/build.ninja

FAILED: out/soong/build.ninja

out/soong/.bootstrap/bin/soong_build -t -l out/.module_paths/Android.bp.list -b out/soong -n out -d out/soong/build.ninja.d -globFile 

out/soong/.bootstrap/build-globs.ninja -o out/soong/build.ninja Android.bp

error: build/make/tools/fs_config/Android.bp:38:1: module "target_fs_config_gen": source path "device/motorola/exynos9610-common/config.fs" does not exist

12:52:05 soong bootstrap failed with: exit status 1


#### failed to build some targets (31 seconds) ####
