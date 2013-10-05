Building <b>libssc</b> is easy. You just need a *make* and *gcc* on your platform, and if you don't the source code is fully C99 compliant so should be easily handled by most compilers.

Once you have downloaded the source code, cd into the src/ directory :
``` cd src/ ```

Windows
-------
MinGW-builds is the ideal platform for compiling <b>libssc</b> on Windows !
This basically sets up a GNU environment with *make* and *gcc*.
As <b>libssc</b> looks by default for a *cc* program, it is necessary to use "make PREFIX=g" to specify *gcc* as the compiler.

``` make PREFIX=g ```

Linux
-----
On Linux things are simple as *make* and *gcc* are (or can simply be made) part of every distribution.

``` make ```

Mac OSX
-------
Usually Mac OSX is provided with a wrapper for clang so typing *cc* or *make* in a console should work. If not, the MacPorts project is recommended as it will enable you to benefit from the latest version of *gcc* ported for Mac. ``` sudo port install gcc ```

``` make ```

FreeBSD
-------
On FreeBSD the default make is not GNU make, it will be necessary to download gmake to build <b>libssc</b>.
This is quite straithforward with the following command : ```pkg_add -r gmake```

``` gmake ```