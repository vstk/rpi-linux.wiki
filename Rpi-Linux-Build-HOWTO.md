## Howto get kernel git commit from running Raspbian:

https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=57401

```
FIRMWARE_HASH=$(zgrep "* firmware as of" /usr/share/doc/raspberrypi-bootloader/changelog.Debian.gz | head -1 | awk '{ print $5 }')

KERNEL_HASH=$(wget https://raw.github.com/raspberrypi/firmware/$FIRMWARE_HASH/extra/git_hash -O -)
```
```
3.18.11-v7+
FIRMWARE_HASH: 6cc27e02dde4f1e02cfddb3d0f23d54be87680cb
KERNEL_HASH: bb6b4b6b331680bed807605685572d727638bb51
```

## Howto get sources and build it:

```
git remote add origin git@github.com:vstk/rpi-linux.git

git fetch origin vs-3.18.11-v7+ --depth=1

git checkout -b vs-3.18.11-v7+ FETCH_HEAD
```
```
cp ../kconfig/kconfig-3.18.11-v7+ .config
```
```
export CROSS_COMPILE=~/rpi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-
```
```
make ARCH=arm prepare
cat include/config/kernel.release
wget https://raw.githubusercontent.com/karlp/linux/ch341-3.18.6/drivers/usb/serial/ch341.c -O drivers/usb/serial/ch341.c
```
```
make ARCH=arm zImage modules
VER=$(cat include/config/kernel.release)
mkdir ../$VER
cp arch/arm/boot/zImage ../$VER
make ARCH=arm INSTALL_MOD_PATH="../$VER/modules/" modules_install
```

## Serial odd parity test:

```
stty -F /dev/ttyUSB0 9600 parenb parodd
printf 7 > /dev/ttyUSB0
```
