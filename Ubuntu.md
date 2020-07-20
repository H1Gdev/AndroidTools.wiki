# [Ubuntu 16.04 LTS](https://releases.ubuntu.com/16.04/)

## [GNU GRUB](https://www.gnu.org/software/grub/)

### Boot with text mode

#### Temporarily

#### Permanently

1. `/etc/default/grub`

```diff
--- grub	2020-07-20 19:42:39.387079210 +0900
+++ grub	2020-07-20 19:42:49.211079248 +0900
@@ -8,7 +8,7 @@
 GRUB_HIDDEN_TIMEOUT_QUIET=true
 GRUB_TIMEOUT=10
 GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
-GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
+GRUB_CMDLINE_LINUX_DEFAULT="systemd.unit=multi-user.target quiet nosplash"
 GRUB_CMDLINE_LINUX=""
 
 # Uncomment to enable BadRAM filtering, modify to suit your needs
```