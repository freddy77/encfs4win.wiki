# encfs4win

This is an experimental project of porting [encfs](http://www.arg0.net/encfs) to the Windows world.

[Here](http://gitorious.org/encfs4win) you can find the Gitorious project.

[Here](https://github.com/freddy77/encfs4win) you can find the new GitHub project. Please report issues here.

Currently based on
* encfs 1.7.4
* [openssl](http://www.openssl.org) 1.0.0e
* [Boost library](http://www.boost.org/) 1.46.0
* RLog 1.4
* [fuse4win](http://hg.sharesource.org/fuse4win)
* [Dokan library](http://dokan-dev.net/en/) 0.6. USE ONLY 0.6 version!

The project is cross compiled with MingW or Visual C++. There is a [ReadMe_Windows.txt](https://github.com/freddy77/encfs4win/blob/master/ReadMe_Windows.txt) file with information on how to compile with Visual C++.

I use it mostly with [Dropbox](http://www.dropbox.com/).

## Use

First time
* install required Dokan library;
* Extract executable (or compile by your own).

Every use
* open a windows command
* launch "`encfs <crypt_dir> <plain_dir>`" where `crypt_dir` is crypted directory while `plain_dir` is the directory where you can access not crypted files.
    **NOTE**: Windows 7 users should use a drive (like "X:") as `plain_dir` to avoid case sensitive problems which results in file/folder not found problems.

Using GUI instead of command line
* launch the gui program and use the tray icon menu

You can also use Ronald Moegel batch included.
Some people asked if is possible to change label of drive. This is actually possible using the volname FUSE option, specifying something like `encfs <crypt_dir> <plain_dir> -- -o volname=<label>`


## Debugging

Actually debugging is available only from command line. You can enable debugging passing the option `debug`, something like `encfs <crypt_dir> <plain_dir> -- -o debug`. Is better to redirect error stream to a file or prepare to see a lot of messages.

## Limits and TODO

* symbolic links are not supported
* use DLLs for OpenSSL
* more options for directory creation on gui
* installer
* BUG: using remote drive as crypted folder excel seems to have problem saving
* CHECK if mount point with no-ascii work (probably not)

## Thanks

Ronald Moegel for testing and hints.

## Links

/|\ EncFSPlus is an effin malware, try to d/load from that site -you can't- does not pass google's virus scan

[EncFsPlus](https://docs.google.com/folder/d/0B1bZKx3uhkruYmVadXBSNUZNS2c/edit?usp=sharing) Ruszlan (the author) ask me to post the link to its alternate GUI version. I don't know him and I didn't checked the code in any way (currently I even didn't run it) but if you want to try feel free. It's written in AutoHotKey. See the readme.