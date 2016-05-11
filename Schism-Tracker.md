Schism Tracker is a free and open-source reimplementation of [Impulse
Tracker](Impulse%20Tracker), a program used to create high quality music
without the requirements of specialized, expensive equipment, and with a unique
"finger feel" that is difficult to replicate in part. The player is based on a
highly modified version of the [Modplug](https://openmpt.org/legacy_software)
engine, with a number of bugfixes and changes to [improve IT
playback](Player%20abuse%20tests).

Where Impulse Tracker was limited to i386-based systems running MS-DOS, Schism
Tracker runs on almost any platform that [SDL](http://www.libsdl.org/)
supports, and has been successfully built for Linux, Mac OS X, Windows,
FreeBSD, AmigaOS, BeOS, and even [the
Wii](http://www.wiibrew.org/wiki/Schism_Tracker). Most development is currently
done on 64-bit Linux. Schism will most likely build on *any* architecture
supported by GCC4 (e.g. alpha, m68k, arm, etc.) but it will probably not be as
well-optimized on many systems.

## Download

[Storlek](https://bitbucket.org/Storlek/)'s packages are built from the source
tar.bz2, so the date updated for the source applies for the other packages as
well.

- [Git snapshot](https://github.com/jangler/schismtracker/archive/master.zip)
  - Straight from the [repository](https://github.com/jangler/schismtracker)
- [Source tar.bz2](https://web.archive.org/web/20150222131851/http://schismtracker.org/dl/schismtracker-20120105.tar.bz2)
  - Updated **05 January 2012**
- [Windows build](http://psycle.free.fr/josepma/SchismTracker-win32-20141103-mingw481.zip) – 20141103
  - Contributed by JosepMa
- [Mac OS X universal build](https://web.archive.org/web/20150222131851/http://schismtracker.org/dl/schismtracker-20120105-macosx.zip)
  - Built by Storlek
- [Linux i686 build](https://web.archive.org/web/20150222131851/http://schismtracker.org/dl/schismtracker-20120105-linux-i686.tar.bz2)
  - Built by Storlek
- [FreeBSD port](http://www.freshports.org/audio/schism/)
  - Port by ehaupt
- [Gentoo ebuild](https://web.archive.org/web/20150222131851/http://schismtracker.org/wiki/Gentoo%20ebuild)
  - Based on Mercurial default branch
- [Raspberry Pi build (Pi Store)](http://store.raspberrypi.com/projects/schismtracker)
  - Built by [Davespice](http://davespice.indiecity.com/)
- Wii build – 20110101; *no longer supported*
	- Built by Storlek; see also the [Wiibrew
		page](http://www.wiibrew.org/wiki/Schism_Tracker)
- [Pandora build](http://apps.open-pandora.org/cgi-bin/viewapp.pl?/Application/schismtracker.inf)
	- Built by Stuckie from [18 June 2010 repository](https://web.archive.org/web/20150222131851/http://schismtracker.org/hg/rev/d03801319cb3)

## Development

The bleeding-edge current source can be downloaded with Git:

    git clone https://github.com/jangler/schismtracker.git

Those interested in development can also point a web browser at [the
repository](https://github.com/jangler/schismtracker) to browse the source
tree, change logs, etc.

You might also want to peruse the build notes for
[Linux](https://github.com/jangler/schismtracker/blob/master/docs/building_on_linux.md)
or [Mac OS X](https://github.com/jangler/schismtracker/blob/master/docs/building_on_osx.md).

## Requirements

For merely running the program, the above packages should be all you need. If
you are building from source, you will need the following:

- [GCC](http://gcc.gnu.org/) 4.x or [Clang](http://clang.llvm.org/). GCC 3.x
	might build, or not; it hasn't been tested in ages. Other compilers will
	likely not work since Schism Tracker uses many GCC extensions.
- [LibSDL](http://www.libsdl.org/). Development is done with the latest stable
	version, but Schism Tracker will *probably* build with versions as low as
	1.2.0. (No guarantees, though. If you have a really old version and it
	doesn't build, upgrade.)
- Recent versions of [autoconf](http://www.gnu.org/software/autoconf/) and
	[automake](http://www.gnu.org/software/automake/).

## See also

- [Frequently Asked Questions](Frequently%20Asked%20Questions)
- [What to do if it breaks](Reporting%20bugs)
- [Hidden config file tweaks](https://github.com/jangler/schismtracker/blob/master/docs/configuration.md)
- [TODO list](TODO)
- [Contributions](Contributions)
- [Links](Links)
