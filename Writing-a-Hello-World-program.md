# Preparations
So, you've decided to write your amazing program using TGBL. It requires [NASM](http://www.nasm.us/), and it is also desirable to have any build automation tool (e.g. [GNU Make](https://www.gnu.org/software/make/)), [QEMU](https://www.qemu.org/) to run and test program and [Bochs](http://bochs.sourceforge.net/) to debug program.

Assuming that you have these tools, you should create a source file for your program. Let's call it `hello.asm`. To use TGBL, you have to copy [lib/](https://github.com/trexxet/tgbl/tree/master/lib) folder to your program's one.

I assume that you are familiar with x86 assembly language, NASM syntax and preprocessor, BIOS interrupts etc. TGBL uses real mode, so you should know about segmentation and addressing in this mode.

Now you are ready to create your first program being runned without any operating system.


# Program structure

### Including TGBL
At first, BIOS searches for a bootable device which has bootloader. Bootloader loads specified number of sectors to RAM and runs them. TGBL has its own bootloader and uses 2 sectors: 1 for bootloader and 1 for library. So, you have to specify the number of sectors your code will use. A Hello World will use only one sector, so you write

```
%define NUM_OF_USER_SECTORS 1
```

Now you must set TGBL modules you're going to use:

```
%define INCLUDE_COMMON
%define INCLUDE_TEXT
%define INCLUDE_KEYBOARD
```
At the moment of writing this guide there are 6 modules:
* Common - common definitions, such as screen size, colors, shutdown function etc.
* Graphics - routines for drawing lines and borders
* Text - routines for adding, printing and converting strings
* Time - timer realization & sleep macro
* Keyboard - keyboard handling routines
* Pictures - macros for drawing ASCII pictures created with [APET](https://github.com/trexxet/tgbl/tree/master/apet)

After that you include main TGBL module:
```
%include "tgbl_main.asm"
```
And then you start your program:
```
tgblm_start main
```
Note that TGBL functions have prefix `tgbl_` and TGBL macros have prefix `tgblm_`. `tgblm_start main` includes bootloader and modules and transfers control to label `main` in your code.

### Time to do something

Now you 