Every pull request and every commit to master is tested (= check that OTPClient can be compiled) on the following systems:
- Ubuntu 24.04
- Ubuntu rolling
- Fedora latest stable
- OpenSUSE Leap (my current distro)
- OpenSUSE Tumbleweed (my current distro)
- Arch Linux
- Debian latest stable

### Packages
Personally, I prefer to spend time on development rather than packaging for the myriads of systems out there. If you want to maintain the package for your favourite/daily driver distro(s), feel free to drop me an email or [open an issue](https://github.com/paolostivanin/OTPClient/issues), so that I can update this page accordingly :)

|Distro|Link|
|:-:|:---:|
|Archlinux|https://aur.archlinux.org/packages/otpclient|
|Gentoo linux|https://github.com/mPolr/overlay|
|Debian stable, testing and unstable| part of the official repo :tada:  |
|Ubuntu LTS (>= 22.04) |[OTPClient PPA](https://launchpad.net/~polslinux/+archive/ubuntu/otpclient)|
|Ubuntu >= 20.10 | part of the official repo :tada:|
|OpenSUSE Leap <= 15.6 | https://build.opensuse.org/project/show/home:polslinux:otpclient |
|OpenSUSE Leap 16.0 and Tumbleweed | part of the official repo :tada:  |
|NixOS >= 21.11 and unstable | part of the official repo :tada: |
| Fedora >= 37 | https://build.opensuse.org/project/show/home:polslinux:otpclient |
| Void | part of the official repo :tada: |

:spiral_notepad: Note for Fedora users: even though the repo is hosted on opensuse.org, the packages are built on Fedora. You can add the repo with, for example:

```
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:/polslinux:/otpclient/Fedora_41/home:polslinux:otpclient.repo
sudo rpm --import https://download.opensuse.org/repositories/home:/polslinux:/otpclient/Fedora_41/repodata/repomd.xml.key
```

Pay attention at **the version number at the end of the URL** though.


:spiral_notepad: Note for Ubuntu users: if you are using an LTS release, I suggest you use the above PPA, so you'll get every update that comes out. For non-LTS users, you can find OTPClient in the official repo, but you won't get any update.