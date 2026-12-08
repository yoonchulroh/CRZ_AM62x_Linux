# 패치 키트

[English](../changelog/patch.md) | **한국어**

원본 TI AM62x SDK를 CRZ 보드용 SDK로 바꾸는 스크립트와 패치 파일입니다.

### apply_change.sh

- 잘못된 위치에 패치를 적용하지 않도록, 먼저 지정한 경로가 실제 TI AM62x SDK가 맞는지 확인합니다.
- 패치 파일들을 적용합니다.
- `deleted_files.txt`에 있는 경로를 삭제합니다.
- 일부 디렉터리의 이름을 변경합니다.
- `overlay/`의 파일들을 복사합니다.
- `Rules.make`의 `TI_SDK_PATH`를 사용자가 지정한 SDK 경로로 설정합니다.

### patches/

- `Rules.make`, U-Boot, Linux kernel에 적용되는 패치 파일들을 담고 있습니다. 이 패치들은 원본 SDK에 있는 파일에 대한 변경 사항입니다. `apply_change.sh`가 이 패치들을 원본 SDK에 적용하여 CRZ 보드에 맞는 SDK를 생성합니다.

### deleted_files.txt

- CRZ 보드에 필요 없는, 삭제할 원본 SDK 내부 경로 목록입니다.

### overlay/

- 원본 SDK에 포함되지 않은 파일들을 담고 있습니다. `apply_change.sh`가 해당 파일들을 SDK에 복사합니다.

### rt_change.sh

- 사용자가 지정한 SDK를 RT 버전으로 바꿉니다.
    - 먼저 `apply_change.sh`를 실행하여 non-RT 버전 CRZ SDK를 만듭니다.
    - `Rules.make`와 `build.sh`에 RT를 위한 패치를 적용합니다.
    - Linux kernel 설정에 `crz_rt.config`를 추가합니다.
