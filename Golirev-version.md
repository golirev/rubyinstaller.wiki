I'd like to share my recent works updating RubyInstaller and its Devkit
to expedite its development.

# WARNING!

Don't mixture binaries created from differnt toolchain, aka devkit,
or you'll get weird segfault errors.

Binaries created from this document procedure are for
developing next RubyInstaller use only, possibly
for Ruby 2.4 or later.

Don't report this version's errors to the official
RubyInstaller team.

# Create msys2-base and devkit

    git clone https://github.com/golirev/rubyinstaller.git
    cd rubyinstaller
    rake devkit 7z=1 DKVER=mingw64-64-6.2.0 MSYS_ADD=1

 The MSYS_ADD option is for adding packages for knap-build 
 environment to the devkit.

 You'll get below file.

    pkg\DevKit-mingw64-64-6.2.0-20160912-1528.7z

 Unpack this where you want to. ->  DEVKIT_ROOT

# Compile dependency libraries using knap-build

 Execute the devkit's mingw64.exe by double-clicking on Windows Expolorer.

    DEVKIT_ROOT\mingw64.exe

 A package libyaml needs to be accessed using msys pathfile.

    DEVKIT_ROOT\msys2.exe

## On mingw64 terminal

    cd ~
    git clone https://github.com/golirev/knap-build.git
    cd knap-build

 You need to prepare contents of the 'recieps' directory  separately.
 See https://github.com/golirev/knapsack-recipes.

 Let's build new packages.

    ./bin/knap-build.sh zlib    --platform x86_64-w64-mingw32 --package -v 1.2.8  -V
    ./bin/knap-build.sh openssl --platform x86_64-w64-mingw32 --package -v 1.0.2h -V
    ./bin/knap-build.sh tcl     --platform x86_64-w64-mingw32 --package -v 8.5.19 -V
    ./bin/knap-build.sh tk      --platform x86_64-w64-mingw32 --package -v 8.5.19 -V
    ./bin/knap-build.sh libffi  --platform x86_64-w64-mingw32 --package -v 3.2.1  -V
    ./bin/knap-build.sh gdbm    --platform x86_64-w64-mingw32 --package -v 1.10   -V

## On msys2 terminal

    cd ~/knap-build
    ./bin/knap-build.sh libyaml --platform x86_64-w64-mingw32 --package -v 0.1.6 -V

 Without using msys2 terminal, you'll get following error.

    aclocal-1.11: aclocal: file `/DevKit-mingw64-64-620/usr/share/aclocal/lt~obsolete.m4' does not exist
    autoreconf: aclocal failed with exit status: 1

## Copy packages to the 'downloads' subfolder

 Up to this point, you'll get below package files.

    var/knapsack/packages/zlib/zlib-1.2.8-x64-windows.tar.lzma
    var/knapsack/packages/openssl/openssl-1.0.2h-x64-windows.tar.lzma
    var/knapsack/packages/tcl/tcl-8.5.19-x64-windows.tar.lzma
    var/knapsack/packages/tk/tk-8.5.19-x64-windows.tar.lzma
    var/knapsack/packages/libffi/libffi-3.2.1-x64-windows.tar.lzma
    var/knapsack/packages/gdbm/gdbm-1.10-x64-windows.tar.lzma
    var/knapsack/packages/libyaml/libyaml-0.1.6-x64-windows.tar.lzma

 Copy them to the 'downloads' subfolder appropreate for the toolchain.
 For example, if the options to the RubyInstaller build rake command are following,

     DOWNLOADS=C:/msys64/home/tsuyoshi/downloads
     DKVER=mingw64-64-6.2.0

 then copy package files to 'C:/msys64/home/tsuyoshi/downloads/620-win32-seh'.

 Else if you don't specify DOWNLOADS option, then copy them to
 'rubyinstaller/downloads/620-win32-seh'.

 See 'knap_path' parameter in rubyinstaller/config/compilers/mingw64.rb.

# Build Ruby interpreter using RubyInstaller

On Windows Command Prompt:

    rake clean
    rake ruby24 DKVER=mingw64-64-6.2.0 TMP=c:\temp DOWNLOADS=C:/msys64/home/tsuyoshi/downloads MAKE_OPT=-j8 NOTK=1
    rake check24 DKVER=mingw64-64-6.2.0 TMP=c:\temp DOWNLOADS=C:/msys64/home/tsuyoshi/downloads NOTK=1

Currently, you need to add an option 'NOTK=1' to build Ruby 2.4.