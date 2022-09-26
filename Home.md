# Welcome to the VScompiler-on-macOS-Linux wiki!

If you are here, it is probably because you have decided to take the right path and therefore to use GNU/Linux or Mac Os, congratulations. 
However, most of the courses at Henallux are adapted to Windows and therefore the C courses are not always easy to understand because there are subtleties between the Windows compiler and GCC (Linux and Mac Os compiler).

So with the help of Steven Sermus, we've put together a little tutorial to help you install the Windows compiler on Linux/Mac OS.

You can either run the installation.sh and everything will be install. Or you can install everything yourself.

## Installation of the windows compiler : 

### On Linux :

First of all, for linux we use the APT manager package so this tutorial may not work on Arch distro for example.

sudo apt install mingw-w64

Now to compile we can do this: 

`x86_64-w64-mingw32-gcc <file_name.c>`


### On Mac Os (also works with M1 chips)

On Mac Os, we will use Homebrew. If you don't have Homebrew yet, install it. 
Copy this in the terminal :

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Once Homebrew is installed do :
`brew install mingw-w64`

Now to compile we can do this: 

`x86_64-w64-mingw32-gcc <file_name.c>`

## Installation of Wine : 

That's not all, this compilation will give you an .exe, which is not compatible with Linux or Mac Os. So we need Wine.

Wine allows you to launch .exe on Linux or Mac Os. 

### On Linux: 

`sudo dpkg --add-architecture i386`

`sudo apt update`
`sudo apt install wine32 wine64`
`sudo apt install --install-recommends winehq-stable`

To run the .exe you have, do :

`wine <file_name.exe>`

More info on how to install it here: https://wiki.winehq.org/Download

### For Mac Os (also works with M1 chips): 

`brew install --cask wine-stable`

Now to run the .exe, you have to do :

`wine64 <file_name.exe>`

