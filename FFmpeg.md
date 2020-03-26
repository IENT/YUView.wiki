YUView now has support for FFmpeg to open virtually any container format and decode any video bitstream. Just open a supported container or raw coded bitstream and YUView will try to open it using FFmpeg.

## Specify the location of the FFmpeg libraries

YUView will load the following libraries: avcodec, avformat, avutil and swresample. YUView will look for them in the following directories in this order:
1. The directory that was set in "File" -> "Settings"
2. The subdirectory "ffmpeg" in the place where the YUView executable is located.
3. The system directories

## Specify custom ffmpeg libraries to use

 - Go to "File" -> "Settings" -> "Decoders"
 - In the "Specific FFmpeg Libraries" section click on the open button
 - Navigate to the path that the ffmpeg libraries are located in and select the four files `avcodec`, `avformat`, `avutil`, `swresample`. Depending on you platform these might have the extension `dll`, `dylib` or `so`
 - YUView will check if the libraries are compatible and are working as expected. If everything is good, the foud libraries should be shown in the the settings dialog and they should be ready to use.

## Install FFmpeg
If you don't already have FFmpeg installed, don't panic, thats easy.

### Windows
On windows, go to [FFmpeg Downloads](http://ffmpeg.org/download.html) and select windows. This should bring you to the zeranoe windows builds of FFmpeg. Select the version you want and select _Shared_ for linking. This assures that the aforementioned libraries are in seperate dll files that YUView can open. Unzip the archive and place the libraries in one of the paths that YUView will check (see above). Alternatively, unzip them into a folder somewhere else and set the folder in "File" -> "Settings" -> "Decoders".

### Linux
On linux it depends on the distribution that you use but all major distributions should come with precompiled packages that you can just install. Here are some examples:

    # On Ubuntu:
    sudo apt-get install ffmpeg
    # On archlinux
    sudo pacman -S ffmpeg  

### Mac
On MacOS, it is easiest to install FFmpeg using homebrew:

    # Install homebrew (only required if homebrew is not yet installed)
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    # Install ffmpeg
    brew install ffmpeg
   