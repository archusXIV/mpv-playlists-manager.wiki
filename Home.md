# mpv-playlists-manager Wiki

Welcome to the mpm wiki! This tool helps you manage your mpv media playlists with advanced features and customization options.

## Table of Contents
- [Installation](#installation)
- [Configuration](#configuration)
- [Features](#features)
- [Themes](#themes)
- [Dependencies](#dependencies)
- [Usage](#usage)

## Installation

Clone the repository
```bash
git clone https://github.com/username/mpv-playlists-manager.git
```

Run the install.sh script or use the Makefile
```bash
sudo ./install.sh
# or
sudo make install && make config
```
## Usage

Without any option, mpm uses its configuration but it can be launch otherwise.
## # 
```bash
mpm -c|--config   # edit mpm config
mpm -e|--edit <?> # edit a playlist from a list; or with an argument:
                    mpm --edit <myPlaylistName> (no extension suffix).
mpm -h|--help     # launches less /usr/local/share/doc/mpm/help
mpm -l|--load <?> # launches the play/download function; or with an argument:
                    mpm --load <myPlaylistName> (no extension suffix).
mpm -f|--local    # load local files/folder(s)
mpm -u|--upgrade  : whatever checking updates is enabled or not,
                    you can upgrade mpm through this option now.
mpm -v|--version  # prints mpm version
```
You may also use:
```
man mpm
```

For more detailed usage instructions, please see the [Usage guide](https://github.com/archusXIV/mpv-playlists-manager/blob/main/doc/help).

## Configuration

The configuration file is located at `~/.config/mpm/mpmrc`. Key configuration options include:

### Directory Structure
- Main Directory: `~/.local/share/mpm`
- Playlists: `~/local/share/mpm/playlists`
- Schedules: `~/local/share/mpm/schedules`
- Temporary Files: `~/local/share/mpm/tmp`

### Media Directories
- Music: `~/Music`
- Videos: `~/Videos`
- Audio downloads: `~/Music/mpm_audios`
- Video downloads: `~/Videos/mpm_videos`

## Features

### Playlist Management
- Create and edit playlists
- Play local files or directories
- Schedule downloads
- Direct downloads from YouTube
- Video ID management
- Parallel processing support for downloads and audio conversion

### Media Controls
- Integration with mpv player
- mpvc support for playback control
- Native mpv TUI interface

### Format Support
- Audio formats: AAC, FLAC, MP3, OGG, WAV
- Video support through mpv
- YouTube integration via yt-dlp

## Themes

Edit your themes in `~/.config/mpm/themerc`:
- default (your terminal set of colors)
- dracula
- embers
- gotham
- gruvbox
- jellybeans
- monokai
- [and more](https://github.com/archusXIV/mpv-playlists-manager/blob/main/doc/themerc)...

## Dependencies

Essential dependencies:
- mpv
- yt-dlp
- ffmpeg
- socat
- a terminal text editor

Optionals but recommended:
- GNU parallel
- fzf
- mediainfo
- ytfzf
- xclip or wl-copy
- wmctrl (for terminals that do not support xterm protocols)
- ranger (default file manager)