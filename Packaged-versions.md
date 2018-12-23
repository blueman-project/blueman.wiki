## Arch Linux

[Official blueman package](https://www.archlinux.org/packages/?q=blueman)

Official git snapshot package: [blueman-git](https://aur.archlinux.org/packages/blueman-git/)

## Debian GNU/Linux

[Official blueman package](http://packages.debian.org/search?keywords=blueman)

Third-party APT repository with git snapshot versions.

First install curl and apt-transport-https: ``apt-get install apt-transport-https curl``.

Then add the public key to apt: ``curl https://cschramm.eu/blueman/debian/blueman.gpg.key | sudo apt-key add -``

Next you need to add the sources to ``/etc/apt/sources.list``. Pick the right Python version depending on your distribution.

Python 3.5 (Debian 9 stretch, Ubuntu 14.04, Ubuntu 16.04, Linux Mint 17, Linux Mint 18):

    deb https://cschramm.eu/blueman/debian/ python3.5 main
    deb-src https://cschramm.eu/blueman/debian/ python3.5 main

Python 3.6 (Ubuntu 18.04, Ubuntu 18.10, Linux Mint 19):

    deb https://cschramm.eu/blueman/debian/ python3.6 main
    deb-src https://cschramm.eu/blueman/debian/ python3.6 main

Python 3.7 (Debian 10 buster, Ubuntu 19.04):

    deb https://cschramm.eu/blueman/debian/ python3.6 main
    deb-src https://cschramm.eu/blueman/debian/ python3.6 main

## Fedora

[Official blueman package](https://apps.fedoraproject.org/packages/blueman)

## Gentoo Linux

[Official net-wireless/blueman package](http://packages.gentoo.org/package/net-wireless/blueman)

`blueman-9999.ebuild` builds git snapshots.

## Linux Mint

[Official blueman package](http://community.linuxmint.com/software/view/blueman) (from Ubuntu)

See Debian for git snapshots.

## Mageia

[Official blueman package](http://mageia.madb.org/package/show/name/blueman)

## openSUSE

[Official blueman package](http://software.opensuse.org/package/blueman)

## ROSA

[Official blueman package](https://abf.rosalinux.ru/import/blueman)

## Slackware

[Official blueman package](http://packages.slackware.com/?search=blueman)

## Ubuntu

[Official blueman package](http://packages.ubuntu.com/search?keywords=blueman)

See Debian for git snapshots.