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

#### Debugging

If xfburn crashes, freezes, or somehow makes no progress for you, then you can
help greatly in debugging the problem. It does require you to build xfburn from
the sources, and to install gdb. If you can handle that, here are the exact
instructions:

1. Rebuild xfburn with debugging support - grab the sources, and run:
   ```
   $ meson setup build
   $ meson compile -C build
   ```
2. Enable core dumps, then run xfburn until it hangs, or crashes:
   ```
   $ ulimit -c unlimited; xfburn/xfburn 2>&1 | tee xfburn.output
   ```
3. From another terminal, kill xfburn (only if it hasn't crashed already, of course):
   ```
   $ kill -SEGV `pidof xfburn`
   ```
4. Get a backtrace from the coredump:
   ```
   $ gdb xfburn/xfburn core.32270 --batch -ex 'thread apply all bt' > xfburn.backtrace
   ```
   (Note that sometimes the core.xxxxxx file is just called core, and that 32270
   is just an arbitrary number which was the process id - yours will be different.)
5. When opening a bug report, and add both the xfburn.output and the
   xfburn.backtrace files to it. Done! There is no need to attach the core
   dump, as it is heavily system dependent.

### Reporting Bugs

Visit the [reporting bugs](https://docs.xfce.org/apps/xfburn/bugs) page to view
currently open bug reports and instructions on reporting new bugs or submitting
bugfixes.

### License

This program is released under the GNU GPL version 2 or newer. See
[COPYING](https://gitlab.xfce.org/apps/xfburn/-/blob/master/COPYING) for the
full text of the license.
