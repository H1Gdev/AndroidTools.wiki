setenv.sh

#! /usr/bin/bash

# execute with 'source' command.
ANDROID_ROOT_PATH=~/Android

# Android SDK
#ANDROID_SDK_PATH=$ANDROID_ROOT_PATH/adt-bundle-linux-x86-20140702/sdk
ANDROID_SDK_PATH=$ANDROID_ROOT_PATH/AndroidStudio/android-sdk-linux
ANDROID_SDK_TOOLS_PATH=$ANDROID_SDK_PATH/tools:$ANDROID_SDK_PATH/platform-tools
PATH=$PATH:$ANDROID_SDK_PATH:$ANDROID_SDK_TOOLS_PATH

# Android NDK
#ANDROID_NDK_PATH=$ANDROID_ROOT_PATH/android-ndk-r10
#ANDROID_NDK_PATH=$ANDROID_ROOT_PATH/AndroidStudio/android-ndk
ANDROID_NDK_PATH=$ANDROID_SDK_PATH/ndk-bundle
PATH=$PATH:$ANDROID_NDK_PATH

# add local tools path.
# http://ibotpeaches.github.io/Apktool/
ANDROID_LOCAL_TOOLS=$ANDROID_ROOT_PATH/Tools
PATH=$PATH:$ANDROID_LOCAL_TOOLS

# for Fedora
ANDROID_STUDIO_TMP=$ANDROID_ROOT_PATH/AndroidStudio/tmp
mkdir -p $ANDROID_STUDIO_TMP
export _JAVA_OPTIONS=-Djava.io.tmpdir=$ANDROID_STUDIO_TMP

#echo $PATH
cd $HOME
clear



51-android.rules

# SHARP AQUOS PHONE SERIE mini SHL24
SUBSYSTEM=="usb",ATTR{idVendor}=="04dd",ATTR{idProduct}=="978c",MODE="0666"
# SONY XPERIA A2 SO-04F
SUBSYSTEM=="usb",ATTR{idVendor}=="0fce",ATTR{idProduct}=="51a5",MODE="0666"








udev_rules="/etc/udev/rules.d/"
file="51-android.rules"
sudo cp $file $udev_rules
sudo systemctl restart systemd-udevd.service
sudo systemctl restart systemd-udev-trigger.service



