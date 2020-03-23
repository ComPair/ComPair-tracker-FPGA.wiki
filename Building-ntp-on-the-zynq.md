# Building NTP with petalinux

*THIS EXPERIMENT FAILED!!!! Just suck it up and build ntp on the zynq. :(*

## 0. Building on the zynq:
scp the ntp source to the zynq. From the ntp source directory, run `./bootstrap`, then `./configure`.
Then, edit `Makefile.am` so that it does not use lynx to download anything (replace with `touch` to generate empty file).

them `make && make install`

### Running ntp
First, you have to get the time close to the real time using things like the following:
```bash
date --set 21:05:00
date --set 2020-03-23
```

Then, you can start ntpd


But, you can follow along and see if you can get things working. I think things breakdown in that the ntp build process requires running a boostrap script to build some files

## 1. Create the NTP user application
From the petalinux project root, run:
```bash
petalinux-create -t apps --template autoconf --name ntp
```
Now, cd into the ntp user application file path:
```bash
cd $PROJECT_ROOT/project-spec/meta-user/recipes-apps/ntp/files
```
And remove the automatically created `ntp` directory.
Then, without changing directory, clone the real ntp code:
```bash
git clone https://github.com/ntp-project/ntp.git
```

## 2. Activate the ntp user application
From the petalinux project root, run
```bash
petalinux-config -c rootfs
```
And select the ntp user application

## 3. Cross-compile and debug
I have no idea what's going on here, but run the following:
```bash
petalinux-build -c ntp -x compile
```
And you will get a bunch of errors.

### Edit m4 source
Go into the build source at:
`build/tmp/work/x86_64-linux/m4-native/1.4.18-r0/m4-1.4.18/lib`
And start editing files 

Rough notes on what was done:
* find replace instances of `_IO_ftrylockfile` with `_IO_EOF_SEEN`
* Add `#define _IO_IN_BACKUP 0x100` to freadahead.c

### Edit bison fource
Go into the build source at:
`build/tmp/work/x86_64-linux/bison-native/3.0.4-r0/bison-3.0.4/lib`
* find replace instances of `IO_ftrylockfile` with `_IO_EOF_SEEN`

*Next time I do this, I will actually put what I did instead of this vague instruction!*


# Building *on* the zynq
If the above is too involved, you can also build ntp on the zynq, which is slower compile-wise, but might be more do-able:

1. scp the ntp source to the zynq
2. Go into the ntp source directory, and run `./bootstrap`
3. Run the 