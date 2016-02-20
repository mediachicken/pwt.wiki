## Ubuntu 12.04/14.04+
You can easily install encfs on ubuntu using apt-get

    sudo apt-get update
    sudo apt-get install encfs -y

## Mac OS X 10.10+
The preferred way to install command line tools like encfs is by using brew. If you do not already have brew, you can install it by running

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"


Before we can install encfs, we first need to install osxfuse.

    brew update
    brew install Caskroom/cask/osxfuse

Then we can install encfs.

    brew install homebrew/fuse/encfs