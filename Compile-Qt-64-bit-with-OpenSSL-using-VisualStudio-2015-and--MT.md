# OpenSSL
Additionally to visual studio, Perl and Nasm are required. They should be installed and in the PATH so they can be called from the command line. Next, open the visual studio command line for x64 (VS2015 x64 Native Tools Command Prompt). First, we configure opensSSL for windows 64.

    perl Configure VC-WIN64A --prefix=..\openssl-release
    ms\do_win64a.bat

Now we can compile openSSL in two configurations:
  - As a dynamically linked exe with two dlls. All compiled with /MD
  - As a statically linked exe with no dlls. All compiled with /MT

What we want, however, is a dynamically linked exe with two dlls compiled with /MT. For this, we edit the ms\ntdll.mak file and replace the /MD C Flag by /MT. Then we compile openSSL:

    nmake -f ms\ntdll.mak
    nmake -f ms\ntdll.mak install

The install command will copy all the includes and libraries into the given prefix folder (..\openssl-release)
