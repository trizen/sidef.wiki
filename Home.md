# Introduction

Sidef is a modern, high-level, general-purpose programming language, focusing on simplicity, readability and elegance, taking the best from languages like Ruby, Raku and Julia.

# BOOK

The Sidef Programming Language: https://trizen.gitbook.io/sidef-lang/ ([legacy](https://trizen.gitbooks.io/sidef-lang))

# Full documentation

The content of the wiki has been moved to: 

* https://notabug.org/trizen/sidef/wiki (main)
* https://codeberg.org/trizen/sidef/wiki (backup)
* https://github.com/trizen/sidef/blob/master/TUTORIAL.md

# Installation

Sidef can be installed automatically from the [CPAN](https://metacpan.org/pod/distribution/Sidef/lib/Sidef.pod), by invoking the following command:

```console
$ cpan Sidef
```

If the testing takes a long time, add the `-T` flag to build and install Sidef without testing:

```console
$ cpan -T Sidef
```

When the `cpan` command is not available, try:

```console
$ perl -MCPAN -e "CPAN::Shell->install(q{Sidef})"
```

**IMPORTANT**: Sidef needs the [GMP](https://gmplib.org/), [MPFR](http://www.mpfr.org/) and [MPC](http://www.multiprecision.org/) C libraries.

### Installing from git source

To install Sidef manually, download the [latest version](https://github.com/trizen/sidef/archive/master.zip), unzip it and follow the installation steps:

```console
$ perl Build.PL
# ./Build installdeps
# ./Build install
```

When [Module::Build](https://metacpan.org/pod/Module::Build) is not installed, try:

```console
$ perl Makefile.PL
$ make test
# make install
```

## Linux installation

### Arch Linux

Sidef is available on the [AUR](https://aur.archlinux.org/packages/sidef) and can be installed using an AUR helper, like [trizen](https://github.com/trizen/trizen):

```console
$ trizen -S sidef
```

### Debian / Ubuntu / Linux Mint

On Debian-based distributions, Sidef can be installed from the [CPAN](https://metacpan.org/dist/Sidef), by executing the following commands:

```console
$ sudo apt install libgmp-dev libmpfr-dev libmpc-dev libc-dev cpanminus
$ sudo cpanm -n Sidef
```

### Android installation

It's also possible to install Sidef on Android, by installing [Termux](https://f-droid.org/en/packages/com.termux/) and executing the following commands:

```console
$ pkg install perl make clang libgmp libmpfr libmpc
$ cpan -T Sidef
```

If the installation succeeded, the `sidef` command should be available:

```console
$ sidef -h
```

## Run Sidef without installing it

It is also possible to run Sidef without having to install it. In a Unix-like environment, the following commands can be executed:

```console
$ wget 'https://github.com/trizen/sidef/archive/master.zip' -O 'master.zip'
$ unzip 'master.zip'
$ cd 'sidef-master/bin/'
$ ./sidef -v
```

Those commands will download and unpack the latest version of Sidef and will execute the `bin/sidef` script which will print out the current version of the language.

To execute a Sidef script, run:
```console
$ ./sidef ../scripts/sierpinski_carpet.sf
```

It's also possible to add the following alias to `~/.bashrc` or `~/.zshrc`:

```bash
alias sidef="/path/to/bin/sidef"
```

## Packaging

For packaging Sidef, run:

```console
$ perl Build.PL --destdir "/my/package/path" --installdirs vendor
$ ./Build test
$ ./Build install --install_path script=/usr/bin
```


## Creating the first Sidef script

A Sidef script can be written in any text editor and, by convention, it has the **`.sf`** extension.

The content of a simple _Hello World_ program looks like this:

```ruby
#!/usr/bin/sidef

say "Hello, 世界";
```

If we save the content in a new file called **`hello.sf`**, we can execute the code by running:

```console
$ sidef hello.sf
```

# More examples

For more examples, see: https://github.com/trizen/sidef-scripts