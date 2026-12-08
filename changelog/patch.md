# Patch Kit

**English** | [한국어](../changelog-ko/patch.md)

Scripts and patch files that turn the original TI AM62x SDK into an SDK for the CRZ board.

### apply_change.sh

- It first checks that the given path is an actual TI AM62x SDK, to prevent applying the patch to wrong locations. It applies the patches, deletes the paths in `deleted_files.txt`, renames some directories, and copies the files in `overlay/`. It sets `TI_SDK_PATH` in `Rules.make` to the given SDK path.

### patches/

- There is one patch per component: `0001-Rules.make.patch`, `0002-u-boot.patch` and `0003-linux-kernel.patch`. They contain only changes to files that exist in the stock SDK.

### deleted_files.txt

- It lists the paths inside the stock SDK, that are not needed for the CRZ board and can be deleted.

### overlay/

- It contains files that are not included in the stock SDK. Its files are copied into the SDK.

### rt_change.sh

- It turns the given SDK (either stock or patch applied) to RT version. It first runs `apply_change.sh`, then applies its patch to `Rules.make` and `build.sh`. It writes `crz_rt.config` into Linux kernel configurations.
