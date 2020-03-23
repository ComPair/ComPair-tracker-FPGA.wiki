# Building NTP with petalinux

Here are some notes on hacking ntp to get built as a user application through petalinux:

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