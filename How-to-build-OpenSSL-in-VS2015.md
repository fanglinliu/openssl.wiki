Welcome to the openssl wiki! This forked repository just add a way to build openssl with Visual Studio 2015 on Windows 10. 
The following is the link I found. 
http://stackoverflow.com/questions/34410711/how-to-build-openssl-in-vs2015-x86cpuid-asm-is-an-empty-file

Copy the key steps: 
Build OpenSSL 1.0.2g static library

Download OpenSSL 1.0.2g with its signature into C:\build\src\ directory and verify signature of the downloaded archive:

cd C:\build\src\
gpg --keyserver pgp.mit.edu --recv-keys 0E604491
gpg --verify openssl-1.0.2g.tar.gz.asc openssl-1.0.2g.tar.gz
32-bit

Extract archive openssl-1.0.2g.tar.gz into C:\build\src\openssl-1.0.2g-x86 directory:

cd C:\build\src\
"C:\Program Files\7-Zip\7z" x openssl-1.0.2g.tar.gz
"C:\Program Files\7-Zip\7z" x openssl-1.0.2g.tar
rename openssl-1.0.2g openssl-1.0.2g-x86
del openssl-1.0.2g.tar
In a new command line window build OpenSSL and install it into C:\build\bin\openssl-1.0.2g-x86 directory:

cd C:\build\src\openssl-1.0.2g-x86
set PATH=%PATH%;C:\nasm
"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat"
perl Configure VC-WIN32 --prefix=C:\build\bin\openssl-1.0.2g-x86 enable-static-engine
ms\do_nasm
nmake /f ms\nt.mak
nmake /f ms\nt.mak test
nmake /f ms\nt.mak install
64-bit

Extract archive openssl-1.0.2g.tar.gz into C:\build\src\openssl-1.0.2g-x64 directory:

cd C:\build\src\
"C:\Program Files\7-Zip\7z" x openssl-1.0.2g.tar.gz
"C:\Program Files\7-Zip\7z" x openssl-1.0.2g.tar
rename openssl-1.0.2g openssl-1.0.2g-x64
del openssl-1.0.2g.tar
In a new command line window build OpenSSL and install it into C:\build\bin\openssl-1.0.2g-x64 directory:

cd C:\build\src\openssl-1.0.2g-x64
set PATH=%PATH%;C:\nasm
"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" amd64
perl Configure VC-WIN64A --prefix=C:\build\bin\openssl-1.0.2g-x64 enable-static-engine
ms\do_win64a
nmake /f ms\nt.mak
nmake /f ms\nt.mak test
nmake /f ms\nt.mak install

