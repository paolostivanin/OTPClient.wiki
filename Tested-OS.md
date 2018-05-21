|OS|Version|Branch|DE|
|:-:|:----:|:----:|:-:|
|Archlinux|-|stable|GNOME|
|Ubuntu|16.04[1], 18.04|-|GNOME|
|Debian|9|stable|GNOME|
|Solus|-|stable|Budgie|
|Fedora|27, 28|-|GNOME|
|openSUSE|-|Tumbleweed|GNOME|
|macOS|10.13[2]|High Sierra|-|

[1] OTPClient can be run on Ubuntu 16.04 only with [Flatpak](https://github.com/paolostivanin/OTPClient/wiki/Flatpak).

[2] For MacOS you need to install:
- with brew: `cmake`, `gkt+3`, `gnome-icon-theme`, `zbar`, `libzip`, `libgcrypt`
  - create the missing symlink: `ln -s /usr/local/Cellar/libzip/<VERSION>/lib/libzip/include/zipconf.h /usr/local/include/`
- compile and install manually: `libcotp` and`jansson`