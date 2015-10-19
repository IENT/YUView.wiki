YUView is programmed in a way so one can easily extend the input sources. One example how this can be used is the de265File extension. This extension uses QLibrary to open the libde265 library into YUView. Using this library one can directly open h.265/HEVC encoded files in YUView. Just use file:Open. If the file extension is .hevc, YUView will try to use libde265 to open the file.

# Supported h.265/HEVC file format

The only supported file format is the h.265/HEVC Annex B raw file format. In this raw file format, each NAL unit starts with a predefined start code (0x00 0x00 0x00 0x01) followed by the NAL unit header and the NAL unit payload data. There is no header of the file and no support for multiple streams / audio etc. This is the file format that the HEVC reference test model software (HM software) uses.

## Extract h.264/HEVC Annex B stream from container

If you have an h.264/HEVC file in a container (mp4, mkv, etc.) you can extract it to the h.265/HEVC Annex B file format using ffmpeg:

    ffmpeg.exe -i input.mkv -c:v copy -bsf hevc_mp4toannexb -f rawvideo out.hevc

The bitstream filter (hevc_mp4toannexb) takes care of converting the NAL units to the correct Annex B file format. 