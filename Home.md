
## Build

First, you'll need to install the dependencies. In addition to the normal requirements for building a C project, Ag requires [PCRE](http://www.pcre.org/). 

Once you've got the dependencies, run `./build.sh` to build Ag.

## Install

    sudo make install

## Use

`cd` to the directory you want to search and run `ag blah` to find instances of "blah".

Run `ag --help` for usage or `man ag` for more help.

## Contribute

If you have 

### Other stuff you might be interested in

* [Ack](https://github.com/petdance/ack) - Better than grep
* [AckMate](https://github.com/protocool/AckMate) - An ack-powered replacement for TextMate's slow built-in search.
* [ack.vim](https://github.com/mileszs/ack.vim)
* [Exuberant Ctags](http://ctags.sourceforge.net/) - Faster than Ag, but it builds an index beforehand. Good for *really* big codebases.
* [Git-grep](http://book.git-scm.com/4_finding_with_git_grep.html) - As fast as Ag but only works on git repos.
