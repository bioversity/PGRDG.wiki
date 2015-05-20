# Linux users
Just run the following command as super user (sudo):
```bash
$ apt-get install gpg
```

----
# Mac users
If you have a Mac machine and you've access to the interface, simply install [Mac GPG](https://gpgtools.org/), otherwise follow commands below.

Move to `/tmp` folder and download the official package:
```bash
$ cd /tmp
$ curl -O ftp://ftp.gnupg.org/gcrypt/gnupg/gnupg-1.4.19.tar.gz
```
Untar the package and move in the new extracted folder:
```bash
$ tar -xzf gnupg-1.4.19.tar.gz
$ cd gnupg-1.4.19
```
Now you need to set up GnuPG to build on your system.  You do this by
running configure:
```bash
$ ./configure
```
Once you have everything configured, it's time to compile GnuPG by running:
```bash
$ make
```
Optionally, you can run make check before you install to make sure that your
system will be safe to run GnuPG on.
```bash
$ make check
```
If all tests pass, the only thing left to do is type:
```bash
$ sudo make install
```

Et voilà!<br />
GnuPG should be installed on your computer!