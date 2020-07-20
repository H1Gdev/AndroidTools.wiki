# [Ubuntu 16.04 LTS](https://releases.ubuntu.com/16.04/)

## Boot

boot loader is [GNU GRUB](https://www.gnu.org/software/grub/)

### Text mode

#### Temporarily

1. start GNU GRUB
1. press `e` to edit
1. change from `quiet splash` to `multi-user.target quiet nosplash`
	```diff
	-linux      /boot/vmlinuz-X.XX.X-XX-generic root=UUID=YYYY ro  quiet splash $vt_handoff
	+linux      /boot/vmlinuz-X.XX.X-XX-generic root=UUID=YYYY ro  multi-user.target quiet nosplash $vt_handoff
	```
1. press `Ctrl`-`x` or `F11` to boot
1. press `Alt`-`F1` to login

#### Permanently

1. change `/etc/default/grub`
	```diff
	-GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
	+GRUB_CMDLINE_LINUX_DEFAULT="systemd.unit=multi-user.target quiet nosplash"
	```
1. execute `sudo update-grub`

## Graphic

`nouveau`