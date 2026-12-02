# Patch Kit

### apply_change.sh

- 잘못된 위치에 patch를 적용하지 않도록, 먼저 지정한 경로가 실제 TI AM62x SDK인지 확인합니다. patch를 적용하고, `deleted_files.txt`에 있는 경로를 삭제하고, 일부 디렉터리의 이름을 변경하고, `overlay/`의 파일을 복사합니다. `Rules.make`의 `TI_SDK_PATH`를 지정한 SDK 경로로 설정합니다.

### patches/

- 구성 요소마다 patch가 하나씩 있습니다: `0001-Rules.make.patch`, `0002-u-boot.patch`, `0003-linux-kernel.patch`. 이 patch들은 stock SDK에 있는 파일에 대한 변경 사항만 담고 있습니다.

### deleted_files.txt

- stock SDK 내부의 경로 중 CRZ 보드에 필요하지 않아 삭제해도 되는 경로를 나열합니다.

### overlay/

- stock SDK에 포함되지 않은 파일을 담고 있습니다. 이 파일들은 SDK에 복사됩니다.

### rt_change.sh

- 지정한 SDK(stock 또는 patch가 적용된 SDK)를 RT 버전으로 바꿉니다. 먼저 `apply_change.sh`를 실행한 다음, `Rules.make`와 `build.sh`에 자체 patch를 적용합니다. Linux kernel 설정에 `crz_rt.config`를 추가합니다.
