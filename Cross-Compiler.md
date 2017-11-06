<!--  
  Tested versions:
    - Binutils: 2.29 GCC: 5.4.0
-->

# Cross-Compiler

To compile most of the kernel work, you need a **cross-compiler**. A cross
compiler is a compiler that runs into a system *A* and compiles an executable
for a different system *B*. In this case, the system *A* will be our
**Operative System** and system B will be our new *Kernel*, *Bootloader*, etc.

On this tutorial we will build a **cross-compiler** with
[GCC](https://gcc.gnu.org/), all this work is based on the
[OSDev Wiki](http://wiki.osdev.org) in specific the chapter:
[GCC Cross-Compiler](http://wiki.osdev.org/GCC_Cross-Compiler).

To build a new compiler we need the source of *GCC* and *Binutils*. Version
of the sources it's important, you can check build tests on
[Cross-Compiler Successful Builds](http://wiki.osdev.org/Cross-Compiler_Successful_Builds).

You will compile *GCC* with your local version of *GCC*, it is supposed that
you have an equal or higher version of local *GCC* to build the *GCC* source.
To check your *GCC* version you can run:

```bash
[user@localhost:~] gcc --version
```

## Obtaining the resources

You can get *Binutils* and *GCC* directly from the *GNU* FTP database. In this
case I will save the source code on *$HOME/src* and extract all the *gzip*
files:

```bash
[user@localhost:~]$ mkdir $HOME/src
[user@localhost:~]$ cd $HOME/src
[user@localhost:~/src]$ wget ftp://ftp.gnu.org/gnu/binutils/binutils-x.y.tar.gz
[user@localhost:~/src]$ wget ftp://ftp.gnu.org/gnu/gcc/gcc-x.y.z/gcc-x.y.z.tar.gz
[user@localhost:~/src]$ tar xvzf binutils*
[user@localhost:~/src]$ tar xvzf gcc*
```

To compile *GCC* you require *GMP*, *MPFR*, *Mpc* and *ISL*. You can download
all of them via the *GNU* FTP. Also on the GCC folder you have a script to
download all this resources:

```bash
[user@localhost:~/src]$ cd gcc-x.y.z/
[user@localhost:~/src/gcc-x.y.z]$ contrib/download_prerequisites
```

## Compiling

With all the resources now you can compile the new *GCC* **cross-compiler**.
We will build this compiler on the folder *$HOME/opt/cross* first let's set
the variables to build the **cross-compiler**:

```bash
[user@localhost:~]$ mkdir -p $HOME/opt/cross/bin
[user@localhost:~]$ export PREFIX="$HOME/opt/cross"
[user@localhost:~]$ export PATH="$PREFIX/bin:$PATH"
[user@localhost:~]$ export TARGET=i686-elf
```

Also we exported the **cross-compiler** folder to the path. The variable
*TARGET* contains the target of the compiler, the *B* system. On this case we
will build a compiler for the *i686-elf* system. Also you could build one for
a *x86_64-elf* system.

First we will compile the *Binutils*:

```bash
[user@localhost:~]$ cd $HOME/src
[user@localhost:~/src]$ mkdir build-binutils
[user@localhost:~/src]$ cd build-binutils
[user@localhost:~/src/build-binutils]$ ../binutils-x.y.z/configure --target=$TARGET --prefix="$PREFIX" --with-sysroot --disable-nls --disable-werror
[user@localhost:~/src/build-binutils]$ make -j9
[user@localhost:~/src/build-binutils]$ make install
```

Once *Binutils* is completly installed, it's time to *GCC* to be compiled:

```bash
[user@localhost:~]$ cd $HOME/src
[user@localhost:~/src]$ mkdir build-gcc
[user@localhost:~/src/build-gcc]$ ../gcc-x.y.z/configure --target=$TARGET --prefix="$PREFIX" --disable-nls --enable-languages=c,c++ --without-headers
[user@localhost:~/src/build-gcc]$ make -j9 all-gcc
[user@localhost:~/src/build-gcc]$ make -j9 all-target-libgcc
[user@localhost:~/src/build-gcc]$ make install-gcc
[user@localhost:~/src/build-gcc]$ make install-target-libgcc
```

This step can take a **loooooong** time, it's time to take a tea break and wait
for *GCC* to be compiled.

## Using the cross-compiler

Once the *GCC* is installed, you now have a **cross-compiler** at
*$HOME/opt/cross*, or what you specified in *$PREFIX* variable. You can now add
the *$PREFIX/bin* to the *PATH* or simply use:

```bash
[user@localhost:~]$ $HOME/opt/cross/bin/$TARGET-gcc --version
$TARGET-gcc (GCC) 5.4.0
Copyright (C) 2015 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

```

Now you can have your new compiler to your *Kernel* projects! :D
