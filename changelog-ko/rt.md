# RT 지원

### Rules.make

- `RT_FRAGMENT=ti_rt.config crz_rt.config`로 설정합니다. 이들은 kernel 설정의 fragment입니다. kernel 컴파일 시 적용되어 Linux-RT kernel을 빌드합니다. `ti_rt.config`는 TI가 RT 빌드용으로 제공하는 파일입니다.

### board-support/ti-linux-kernel/kernel/configs/crz_rt.config

- 이 fragment는 `CONFIG_LOCALVERSION="-rt"`를 설정하므로, `uname -r`이 `6.18.38-rt`를 표시하고 module은 `/lib/modules/6.18.38-rt`에 설치됩니다. 이를 통해 보드에서 RT 버전인지 쉽게 구분할 수 있습니다.
- stock RT 설정(`ti_rt.config`)은 cgroup의 cpuset controller를 끕니다. 이 경우 cgroup에 허용 CPU를 설정할 수 없습니다. CPU isolation을 지원하기 위해 이를 다시 켭니다.

### build.sh

- RT가 아닌 일반 SDK에서 `build.sh`는 `./build.sh kernel`로 kernel을 빌드합니다. RT SDK에서는 이 target의 이름이 `kernel-rt`로 바뀌며, `kernel`은 `kernel-rt`를 안내하는 메시지를 출력하고 종료합니다.
