# RT kernel 지원

[English](../changelog/rt.md) | **한국어**

real-time 작업을 위한 Linux-RT kernel을 빌드할 수 있도록 하는 변경 사항입니다.

### Rules.make

- `RT_FRAGMENT=ti_rt.config crz_rt.config`로 설정합니다. 두 파일은 kernel 설정의 fragment로, Linux-RT kernel이 컴파일될 때 적용됩니다. `ti_rt.config`는 TI가 RT 빌드용으로 제공하는 파일입니다.

### board-support/ti-linux-kernel/kernel/configs/crz_rt.config

- 이 fragment는 `CONFIG_LOCALVERSION="-rt"`를 설정하므로, `uname -r`이 `6.18.38-rt`를 표시하고 module은 `/lib/modules/6.18.38-rt`에 설치됩니다. 이를 통해 보드에서 RT 버전인지 쉽게 구분할 수 있습니다.
- 원본 SDK의 RT 설정(`ti_rt.config`)은 cgroup의 cpuset controller를 끕니다. 이 경우 cgroup에 허용 CPU를 설정할 수 없습니다. CPU isolation을 지원하기 위해 이를 다시 켭니다.

### build.sh

- RT가 아닌 일반 SDK에서 `build.sh`는 `./build.sh kernel`로 kernel을 빌드합니다. RT SDK에서는 이 target의 이름이 `kernel-rt`로 바뀌며, `kernel`은 `kernel-rt`를 사용하라는 메시지를 출력하고 종료합니다.
