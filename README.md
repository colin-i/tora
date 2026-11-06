# Torrent client

## Install
On Ubuntu(jammy noble resolute) from PPA.
```sh
sudo add-apt-repository ppa:colin-i/ppa
```
Or the *manual installation step* from this [link](https://gist.github.com/colin-i/e324e85e0438ed71219673fbcc661da6#manual-installation-step).\
Install:
```sh
sudo apt-get install torra
```
Will also install libgtk-4-1 if is not already installed.\
\
\
On openSUSE, run the following as __root__:\
For openSUSE Tumbleweed(x86_64/i586 aarch64)(313 314):
```sh
zypper addrepo https://download.opensuse.org/repositories/home:costin/openSUSE_Tumbleweed/home:costin.repo
```
For openSUSE Leap:
```sh
zypper addrepo https://download.opensuse.org/repositories/home:costin/openSUSE_Leap_16.1/home:costin.repo
```
Replace *16.1*(x86_64 aarch64)(313) with *16.0*(x86_64 aarch64)(313) or *15.6*(x86_64/i586 aarch64)(3) if needed.\
And(regarding the above-mentioned versions, replace *313* with *314* or *3* if needed):
```sh
zypper refresh
zypper install python313-torra
```
Will also install libgtk-4-1 if is not already installed.\
\
\
On Fedora 43/44/45(x86_64 aarch64), run the following as __root__:
```sh
dnf copr enable colin/project
dnf install python3-torra
```
And having gtk4.\
\
\
On Arch Linux, <i>.zst</i> file from [releases](https://github.com/colin-i/tora/releases). Or:
```sh
yay -Sy python-torra
```
<!--Or:
```sh
git clone --filter=blob:none --sparse https://github.com/colin-i/pkgbuilds.git
cd pkgbuilds
git sparse-checkout set python-torra
cd python-torra
makepkg -si
```-->
Will also install gtk4 if is not already installed.\
\
\
From [PyPI](https://pypi.org/project/torra):
```sh
pip3 install torra
```
And having gtk4 and, if is not at PyPI, libtorrent with python bindings. Also working on Windows MinGW64 MSys2.\
\
\
On linux distributions(x86_64) with gtk4, <i>.AppImage</i> file from [releases](https://github.com/colin-i/tora/releases).

## From source
Using libtorrent (arvidn) with python bindings.\
More info at setup.pre.py.

## [Info](https://github.com/colin-i/tora/blob/master/info.md)

## Donations
The *donations* section is [here](https://gist.github.com/colin-i/e324e85e0438ed71219673fbcc661da6#donations).
