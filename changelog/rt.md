# RT Kernel Support

**English** | [한국어](../changelog-ko/rt.md)

Changes that allow building a Linux-RT kernel for real-time workloads.

### Rules.make

- It sets `RT_FRAGMENT=ti_rt.config crz_rt.config`. They are fragments of the kernel configuration. They are applied at kernel compilation to build the Linux-RT kernel. `ti_rt.config` is provided by TI for RT build.

### board-support/ti-linux-kernel/kernel/configs/crz_rt.config

- This fragment sets `CONFIG_LOCALVERSION="-rt"`, so `uname -r` shows `6.18.38-rt` and modules go to `/lib/modules/6.18.38-rt`. This makes it easy to tell RT version apart on the board.
- Stock RT configuration (`ti_rt.config`) turns off cpuset controller for cgroup. This disallows setting allowed CPUs for cgroups. To support CPU isolation, it is turned on again.

### build.sh

- The non-RT `build.sh` builds the kernel with `./build.sh kernel`. In the RT tree, that target is renamed to `kernel-rt`, and `kernel` exits with a message pointing at it.
