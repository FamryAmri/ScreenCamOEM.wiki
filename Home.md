How to install it

All you need is root if not skip it.

# Installation
## Android
1. Download Termux
2. Open Termux and run this commands step by step
```sh
pkg update && pkg upgrade
pkg i git
git clone https://github.com/FamryAmri/ScreenCamOEM
cd ScreenCamOEM
chmod 755 *.sh
su -c ./install.sh
```

# Installation via ADB
## Linux (Ubuntu 20.10)
Run this commands step by step
```bash
sudo apt install adb git
adb start-server
git clone https://github.com/FamryAmri/ScreenCamOEM
adb push ScreenCamOEM /data/local/tmp
adb shell
cd data/local/tmp/ScreenCamOEM
su
chmod 755 *.sh
./install.sh
```

## Windows
1. Download ADB [here](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) and install
2. Download Repo [here](https://github.com/FamryAmri/ScreenCamOEM/archive/refs/tags/main.zip)
3. Extract the main.zip
4. Open Command Prompt (click right mouse and open command prompt). if not use cd command to extracted file main.zip
5. run this commands step by step
```
adb start-server
adb shell mkdir -p /data/local/tmp/screencam
adb push items /data/local/tmp/screencam
adb push install.sh /data/local/tmp/screencam
adb push uninstall.sh /data/local/tmp/screencam
adb shell su -c chmod 755 /data/local/tmp/screencam/*.sh
adb shell
cd data/local/tmp/screencam
su -c ./install.sh
exit
adb reboot 
```