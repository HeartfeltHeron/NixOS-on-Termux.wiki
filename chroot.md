I'll write up proper steps later, but so far, I've used `nixos-generate` to make a basic lxc tarball using s6init to avoid systemd incompatibility, unpacked the tarball, and `chroot`ed into the environment calling `/sbin/init`. 

- You can find the exact config I used [here](https://github.com/HeartfeltHeron/NixOS-on-Termux/blob/main/chroot/configuration.nix).
- You can find the pre-built tarball [here](https://drive.google.com/file/d/1C-0UPaOJyxxZTOUR8qtiRFNuG0IxAvx9/view?usp=sharing). (Due it's file size, I had to upload it to Google Drive)
- You can find the init file [here](https://github.com/HeartfeltHeron/NixOS-on-Termux/blob/main/chroot/init).

<details>

<summary>The following is the output from the `init` script on my rooted Cubot P80 (AOSP 13):</summary>

```sh
<<< NixOS Stage 2 >>>

mount: /: mount point not mounted or bad option.
       dmesg(1) may have more information after failed mount system call.
running activation script...
setting up /etc...
starting systemd...
+ echo Starting s6-init ...
Starting s6-init ...
+ PATH=/nix/store/la0awckkpmv0nygfjii9zsvhrgsn5i53-coreutils-9.5/bin
+ mkdir -p /run/s6/services
+ mkdir -p /run/s6/scan
+ mkdir -p /var/log/s6/syslog
+ mkfifo /run/s6/logger-fifo
+ mkdir -p /run/s6/services/logger-service
+ cat
+ chmod +x /run/s6/services/logger-service/run
+ echo longrun
+ mkdir -p /run/s6/services/log-tailer
+ cat
+ chmod +x /run/s6/services/log-tailer/run
+ echo longrun
+ cat
+ mkdir -p /run/s6/services/getty-service
+ cat
+ chmod +x /run/s6/services/getty-service/run
+ echo longrun
+ mkdir -p /run/s6/services/nix-daemon
+ cat
+ chmod +x /run/s6/services/nix-daemon/run
+ echo longrun
+ cat
+ mkdir -p /run/s6/services/audit.service
+ cat
+ chmod +x /run/s6/services/audit.service/up
+ echo oneshot
+ mkdir -p /run/s6/services/autovt@.service
+ cat
+ chmod +x /run/s6/services/autovt@.service/run
+ echo longrun
+ mkdir -p /run/s6/services/console-getty.service
+ cat
+ chmod +x /run/s6/services/console-getty.service/run
+ echo longrun
+ mkdir -p /run/s6/services/dhcpcd.service
+ cat
+ chmod +x /run/s6/services/dhcpcd.service/run
+ echo longrun
+ cat
+ mkdir -p /run/s6/services/generate-shutdown-ramfs.service
+ cat
+ chmod +x /run/s6/services/generate-shutdown-ramfs.service/up
+ echo oneshot
+ mkdir -p /run/s6/services/logrotate.service
+ cat
+ chmod +x /run/s6/services/logrotate.service/run
+ echo longrun
+ mkdir -p /run/s6/services/logrotate-checkconf.service
+ cat
+ chmod +x /run/s6/services/logrotate-checkconf.service/up
+ echo oneshot
+ mkdir -p /run/s6/services/mount-pstore.service
+ cat
+ chmod +x /run/s6/services/mount-pstore.service/up
+ echo oneshot
+ mkdir -p /run/s6/services/network-local-commands.service
+ cat
+ chmod +x /run/s6/services/network-local-commands.service/up
+ echo oneshot
+ cat
+ mkdir -p /run/s6/services/network-setup.service
+ cat
+ chmod +x /run/s6/services/network-setup.service/up
+ echo oneshot
+ cat
+ mkdir -p /run/s6/services/resolvconf.service
+ cat
+ chmod +x /run/s6/services/resolvconf.service/up
+ echo oneshot
+ cat
+ mkdir -p /run/s6/services/sshd@.service
+ cat
+ chmod +x /run/s6/services/sshd@.service/run
+ echo longrun
+ cat
+ mkdir -p /run/s6/services/suid-sgid-wrappers.service
+ cat
+ chmod +x /run/s6/services/suid-sgid-wrappers.service/up
+ echo oneshot
+ cat
+ mkdir -p /run/s6/services/network-pre.target
+ cat
+ chmod +x /run/s6/services/network-pre.target/up
+ echo oneshot
+ cat
+ chmod +x /run/s6/services/network-pre.target/down
+ mkdir -p /run/s6/services/network.target
+ cat
+ chmod +x /run/s6/services/network.target/up
+ echo oneshot
+ cat
+ chmod +x /run/s6/services/network.target/down
+ mkdir -p /run/s6/services/systemd-sysctl.service
+ cat
+ chmod +x /run/s6/services/systemd-sysctl.service/up
+ echo oneshot
+ cat
+ chmod +x /run/s6/services/systemd-sysctl.service/down
+ mkdir -p /run/s6/services/systemd-sysusers.service
+ cat
+ chmod +x /run/s6/services/systemd-sysusers.service/up
+ echo oneshot
+ cat
+ chmod +x /run/s6/services/systemd-sysusers.service/down
+ mkdir -p /run/s6/services/systemd-udevd.service
+ cat
+ chmod +x /run/s6/services/systemd-udevd.service/up
+ echo oneshot
+ cat
+ chmod +x /run/s6/services/systemd-udevd.service/down
++ mktemp -d -u /tmp/rc6-compiled-XXXXXX
+ CompiledDir=/tmp/rc6-compiled-l8gweF
+ /nix/store/w96554712slxp0w3jjv9fn0xd0jq9fgh-s6-rc-0.5.4.2-bin/bin/s6-rc-compile -v 2 /tmp/rc6-compiled-l8gweF /run/s6/services
s6-rc-compile: info: parsing /run/s6/services/audit.service
s6-rc-compile: info: parsing /run/s6/services/autovt@.service
s6-rc-compile: info: parsing /run/s6/services/console-getty.service
s6-rc-compile: info: parsing /run/s6/services/dhcpcd.service
s6-rc-compile: info: parsing /run/s6/services/generate-shutdown-ramfs.service
s6-rc-compile: info: parsing /run/s6/services/getty-service
s6-rc-compile: info: parsing /run/s6/services/log-tailer
s6-rc-compile: info: parsing /run/s6/services/logger-service
s6-rc-compile: info: parsing /run/s6/services/logrotate-checkconf.service
s6-rc-compile: info: parsing /run/s6/services/logrotate.service
s6-rc-compile: info: parsing /run/s6/services/mount-pstore.service
s6-rc-compile: info: parsing /run/s6/services/network-local-commands.service
s6-rc-compile: info: parsing /run/s6/services/network-pre.target
s6-rc-compile: info: parsing /run/s6/services/network-setup.service
s6-rc-compile: info: parsing /run/s6/services/network.target
s6-rc-compile: info: parsing /run/s6/services/nix-daemon
s6-rc-compile: info: parsing /run/s6/services/resolvconf.service
s6-rc-compile: info: parsing /run/s6/services/sshd@.service
s6-rc-compile: info: parsing /run/s6/services/suid-sgid-wrappers.service
s6-rc-compile: info: parsing /run/s6/services/systemd-sysctl.service
s6-rc-compile: info: parsing /run/s6/services/systemd-sysusers.service
s6-rc-compile: info: parsing /run/s6/services/systemd-udevd.service
s6-rc-compile: info: making bundles for pipelines
s6-rc-compile: info: resolving bundle names
s6-rc-compile: info: resolving service names
s6-rc-compile: info: writing compiled information to /tmp/rc6-compiled-l8gweF
+ echo Starting s6-svscan on /run/s6/scan
Starting s6-svscan on /run/s6/scan
+ exec /nix/store/fwfrzif6mg7vyjxr4mwi932n005caiix-system-svscan
+ sleep 2
+ /nix/store/w96554712slxp0w3jjv9fn0xd0jq9fgh-s6-rc-0.5.4.2-bin/bin/s6-rc-init -c /tmp/rc6-compiled-l8gweF -l /run/s6-rc /run/s6/scan
+ /nix/store/w96554712slxp0w3jjv9fn0xd0jq9fgh-s6-rc-0.5.4.2-bin/bin/s6-rc -v 2 -l /run/s6-rc change logger-service log-tailer getty-service nix-daemon audit.service autovt@.service console-getty.service dhcpcd.service generate-shutdown-ramfs.service logrotate.service logrotate-checkconf.service mount-pstore.service network-local-commands.service network-setup.service resolvconf.service sshd@.service suid-sgid-wrappers.service
s6-rc: info: service logrotate.service: starting
s6-rc: info: service logger-service: starting
s6-rc: info: service getty-service: starting
s6-rc: info: service console-getty.service: starting
s6-rc: info: service autovt@.service: starting
s6-rc: info: service s6rc-oneshot-runner: starting
s6-rc: info: service autovt@.service successfully started
s6-rc: info: service logrotate.service successfully started
s6-rc: info: service logger-service successfully started
s6-rc: info: service nix-daemon: starting
s6-rc: info: service log-tailer: starting
s6-rc: info: service getty-service successfully started
s6-rc: info: service console-getty.service successfully started
s6-rc: info: service s6rc-oneshot-runner successfully started
s6-rc: info: service systemd-udevd.service: starting
s6-rc: info: service systemd-sysusers.service: starting
s6-rc: info: service systemd-sysctl.service: starting
s6-rc: info: service network.target: starting
s6-rc: info: service network-pre.target: starting
s6-rc: info: service mount-pstore.service: starting
s6-rc: info: service logrotate-checkconf.service: starting
s6-rc: info: service generate-shutdown-ramfs.service: starting
s6-rc: info: service audit.service: starting
s6-rc: info: service log-tailer successfully started
s6-rc: info: service nix-daemon successfully started
s6-rc: info: service systemd-sysusers.service successfully started
s6-rc: info: service suid-sgid-wrappers.service: starting
s6-rc: info: service systemd-udevd.service successfully started
s6-rc: info: service systemd-sysctl.service successfully started
s6-rc: info: service network.target successfully started
s6-rc: info: service sshd@.service: starting
s6-rc: info: service dhcpcd.service: starting
warning: logrotate in debug mode does nothing except printing debug messages!  Consider using verbose mode (-v) instead if this is not what you want.

reading config file /nix/store/dmra3bk934fs626wkrzrfa3hlbkmygff-logrotate.conf
note: 'monthly' overrides previously specified 'weekly'
Reading state from file: /var/lib/logrotate.status
Allocating hash table for state file, size 64 entries
Creating new state
Creating new state

Handling 2 logs

rotating pattern: "/var/log/btmp"  monthly (1 rotations)
empty log files are not rotated, only log files >= 1048576 bytes are rotated, old logs are removed
considering log /var/log/btmp
  log /var/log/btmp does not exist -- skipping

rotating pattern: "/var/log/wtmp"  monthly (1 rotations)
empty log files are not rotated, only log files >= 1048576 bytes are rotated, old logs are removed
considering log /var/log/wtmp
  log /var/log/wtmp does not exist -- skipping
s6-rc: info: service network-pre.target successfully started
s6-rc: info: service resolvconf.service: starting
s6-rc: info: service network-setup.service: starting
s6-rc: info: service logrotate-checkconf.service successfully started
s6-rc: info: service sshd@.service successfully started
s6-rc: info: service dhcpcd.service successfully started
/etc/initrd-release -> /nix/store/bknn96vx463z1zbw76dif0303r3l331w-etc-os-release
/etc/os-release -> /nix/store/bknn96vx463z1zbw76dif0303r3l331w-etc-os-release
/shutdown -> /nix/store/3z92sygrppbacsj05x9gwhpaxkivrzc8-systemd-255.6/lib/systemd/systemd-shutdown
/nix/store/5zll6m7pss099ih37fki47q6ks2xbr0b-unit-script-suid-sgid-wrappers-start/bin/suid-sgid-wrappers-start: line 3: chmod: command not found
s6-rc: warning: unable to start service suid-sgid-wrappers.service: command exited 127
/nix/store/ybqvq3m6kxh1lp55gggh0i0k1vmf7mp2-mount-pstore.sh: line 7: cat: command not found
s6-rc: info: service mount-pstore.service successfully started
Warning: Couldn't satisfy dependency libc.so.6 for "/nix/store/8sz64jcd47ihhd2y3yd40jya9v7lzjjy-glibc-2.39-52/lib/libdl.so.2"
No rules
Warning: Couldn't satisfy dependency ld-linux-aarch64.so.1 for "/nix/store/8sz64jcd47ihhd2y3yd40jya9v7lzjjy-glibc-2.39-52/lib/libc.so.6"
s6-rc: info: service audit.service successfully started
Warning: Couldn't satisfy dependency libc.so.6 for "/nix/store/8sz64jcd47ihhd2y3yd40jya9v7lzjjy-glibc-2.39-52/lib/libm.so.6"
Warning: Couldn't satisfy dependency ld-linux-aarch64.so.1 for "/nix/store/8sz64jcd47ihhd2y3yd40jya9v7lzjjy-glibc-2.39-52/lib/libm.so.6"
Warning: Couldn't satisfy dependency libc.so.6 for "/nix/store/8sz64jcd47ihhd2y3yd40jya9v7lzjjy-glibc-2.39-52/lib/libpthread.so.0"
s6-rc: info: service resolvconf.service successfully started
s6-rc: info: service generate-shutdown-ramfs.service successfully started
s6-rc: info: service network-setup.service successfully started
s6-rc: info: service network-local-commands.service: starting
s6-rc: info: service network-local-commands.service successfully started
```

</details>

From the output, I assume I'll need to edit the `init` script to get this to work, so I've uploaded that and will keep it up to date with my experiments. 