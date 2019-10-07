This information applies to SikuliX 1.1.4+ (builds #???+, snapshots from 2019-??-??+)

If you got here automatically, then you have tried to use one of the SikuliX image search features and got an error telling you, that the library `libopencv` is missing or has problems with dependencies.

In the IDE it looks something like this:
```
```

The reason behind: The native libraries of the OpenCV package are no longer bundled with SikuliX, but have to be installed on macOS and Linux by the SikuliX user himself.

***

**OpenCV for macOS**

***
The recommendation is to install [Homebrew](https://brew.sh) as package manager, which should not make any problems on recent macOS versions (tested with success on macOS 10.14).

Get the OpenCV installation by just running this in a Terminal window:

`brew install opencv`

After successful installation of opencv, try again with SikuliX.

This might work as well with other package managers like MacPorts, Finch, ..., but is not tested.

***

**OpenCV for Linux**

***

You have to check, wether for your Linux flavour a package OpenCV is available, that installs the version 4.1.1 libraries, which are needed with the current latest SikuliX 1.1.4.

**The following applies to and is tested with Ubuntu 18.04**
