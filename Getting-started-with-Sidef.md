### What is Sidef?

Sidef is an interpreted programming language, written in Perl and influenced by Ruby, Go, and JavaScript.

### Installation

To install Sidef, download the [latest version](https://github.com/ioanaf/sidef/archive/Home.zip), unzip it and follow the installation steps:
> `perl Build.PL`<br/>
> `./Build test`<br/>
> `./Build install --install_path script=/usr/bin`
***

For packaging Sidef, run:<br/>
> `perl Build.PL --destdir "/my/package/path" --installdirs vendor`<br/>
> `./Build test`<br/>
> `./Build install --install_path script=/usr/bin`
***

If the installation succeeded, you should be able to run the <i>sidef</i> command:
> `sidef -h`
***