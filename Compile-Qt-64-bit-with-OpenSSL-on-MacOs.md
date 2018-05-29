This is how we compile Qt and OpenSSL from source.

# Version Compability.
In it's jump to OpenSSL 1.1.0, there were a lot of changes to OpenSSL which are not compatible to Qt below 5.9 (at time of writing this, support for OpenSSL 1.1.0 was discussed for the future version Qt 5.9). So if you compile Qt 5.8 or lower, get an OpenSSL version 1.0.x.

# OpenSSL
First, we compile openSSL. Get the latest (not pre-) version from https://www.openssl.org/source/ (or install git and check out the lastest version). Next we will untar the sources, and build openSSL.

    tar xvfz openSSL-sources.xxxx.tar.gz
    cd openSSL-xxxx
    mkdir dist
    ./Configure --prefix=$PWD/dist no-idea no-mdc2 no-rc5 shared darwin64-x86_64-cc
    make depend && make && make install

OpenSSL is now compiled and installed in the previously created dist/ folder. We will now use this to compile Qt.

# Build Qt
You can obtain the Qt sources from the Qt homepage using the quick installer.