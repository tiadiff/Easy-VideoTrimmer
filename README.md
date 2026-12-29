# Easy Video Trimmer: cut MP4 videos on Windows

[![Latest release](https://img.shields.io/github/v/release/tiadiff/Easy-VideoTrimmer)](https://github.com/tiadiff/Easy-VideoTrimmer/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A small Windows app to cut a clip out of an MP4 video. Open the file, play it, mark where the clip starts and ends, press one button. The clip is saved next to the original, which is never changed.

![Easy Video Trimmer on Windows: start and end times on the left, video preview with its timeline on the right](docs/images/easy-video-trimmer-windows.png)

**[Download](https://github.com/tiadiff/Easy-VideoTrimmer/releases/latest)** · [How to use it](#how-to-use-it) · [Good to know](#good-to-know) · [Build from source](#build-from-source)

## Features

- **Preview while you cut.** The video plays inside the window, with a timeline to jump to any point.
- **Start and end taken from the video.** One button copies the current position into the start or end field. You can also type the times.
- **Check the result at once.** The finished clip starts playing, and two buttons switch between the original and the trimmed video.
- **Nothing to learn.** One dark window, three steps.

## How to use it

1. Download the ZIP from the [latest release](https://github.com/tiadiff/Easy-VideoTrimmer/releases/latest), extract it and start `VideoTrimmer.exe`. It needs the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0).
2. Press *Sfoglia...* and choose the video.
3. Play it, and press *Prendi da Video* next to *Inizio* (start) and *Fine* (end) at the right moments.
4. Press *RITAGLIA*. The clip is saved in the same folder as `<name>_trimmed_<number>.mp4`.

The interface is in Italian.

## Good to know

- **The first cut needs an internet connection.** The app downloads FFmpeg once and keeps it in its folder.
- **The clip is encoded again** with the default settings of FFmpeg for MP4. It takes longer than copying the stream, and a little quality is lost.
- Start and end are whole seconds.
- The file dialog lists MP4 files first. Other formats that FFmpeg reads may work, but the clip is always an MP4.

## Build from source

You need Windows and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
git clone https://github.com/tiadiff/Easy-VideoTrimmer.git
cd Easy-VideoTrimmer
dotnet run -c Release
```

Written in C# with Windows Forms. [LibVLCSharp](https://github.com/videolan/libvlcsharp) plays the video, [Xabe.FFmpeg](https://ffmpeg.xabe.net) runs FFmpeg.

## Contributing

Bug reports and pull requests are welcome in the [issues](https://github.com/tiadiff/Easy-VideoTrimmer/issues).

## License

The code of this repository is under the [MIT License](LICENSE). The libraries keep their own terms. In particular, Xabe.FFmpeg is free only for [non-commercial use](https://ffmpeg.xabe.net/license.html).
