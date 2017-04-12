# OpenSSL
Additionally to visual studio, Perl and Nasm are required. They should be installed and in the PATH so they can be called from the command line. Next, open the visual studio command line for x64 (VS2015 x64 Native Tools Command Prompt). The command for compilation the are:

    perl Configure VC-WIN64A
    ms\do_win64a
    nmake -f ms\ntdll.mak
    nmake -f ms\ntdll.mak install

