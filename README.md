[![License](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://gitlab.xfce.org/apps/xfburn/-/blob/master/COPYING)

# xfburn

Xfburn is a simple CD/DVD/Blu-ray graphical burning tool based on
[libburnia](https://dev.lovelyhq.com/libburnia/web/wiki), which is a set of
libraries and CLI apps. It can blank or erase rewritable media (CD-RW/DVD-RW),
create and burn ISO images and audio CDs, as well as burn personal compositions
of data to either CD or DVD.

## Homepage

[Xfburn documentation](https://docs.xfce.org/apps/xfburn/start)

### Changelog

See [NEWS](https://gitlab.xfce.org/apps/xfburn/-/blob/master/NEWS) for details
on changes and fixes made in the current release.

### Source Code Repository

[Xfburn source code](https://gitlab.xfce.org/apps/xfburn)

### Download a Release Tarball

[Xfburn archive](https://archive.xfce.org/src/apps/xfburn)
    or
[Xfburn tags](https://gitlab.xfce.org/apps/xfburn/-/tags)

### Required Packages

For the required and optional packages, and their minimum versions, see the
[`meson.build`](./meson.build) file in the source code repository or in the
release tarball.

### Installation

From source code repository:

    % cd xfburn
    % meson setup build
    % meson compile -C build
    % meson install -C build

From release tarball:

    % tar xf xfburn-<version>.tar.bz2
    % cd xfburn-<version>
    % meson setup build
    % meson compile -C build
    % meson install -C build

### Uninstallation

    % ninja uninstall -C build

### Reporting Bugs

Visit the [reporting bugs](https://docs.xfce.org/apps/xfburn/bugs) page to view
currently open bug reports and instructions on reporting new bugs or submitting
bugfixes.
