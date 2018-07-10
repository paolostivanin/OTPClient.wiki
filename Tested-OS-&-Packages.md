|OS|Version|Branch|DE|
|:-:|:----:|:----:|:-:|
|Archlinux|-|stable|GNOME|
|Ubuntu|16.04, 18.04|-|GNOME|
|Debian|9|stable|GNOME|
|Solus|-|stable|Budgie|
|Fedora|28|-|GNOME|
|openSUSE|-|Leap, Tumbleweed|GNOME|
|macOS|10.13[1]|High Sierra|-|

[1] For MacOS you need to install:
- with brew: `cmake`, `gkt+3`, `gnome-icon-theme`, `zbar`, `libzip`, `libgcrypt`
  - create the missing symlink: `ln -s /usr/local/Cellar/libzip/<VERSION>/lib/libzip/include/zipconf.h /usr/local/include/`
- compile and install manually: `libcotp` and`jansson`

### Packages
Personally, I prefer to spend time on development rather than packaging for the myriads of systems out there. If you want to maintain the package for your favourite/daily driver distro(s), feel free to drop me an email or [open an issue](https://github.com/paolostivanin/OTPClient/issues), so that I can update this page accordingly :)

|Distro|Link|
|:-:|:---:|
|Archlinux|https://aur.archlinux.org/packages/otpclient|
|Gentoo linux|https://github.com/mPolr/overlay|
|Ubuntu|https://launchpad.net/~dawidd0811/+archive/ubuntu/otpclient|