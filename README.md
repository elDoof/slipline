# SLIPLINE

A street drifting and racing game: ten original rear-drive cars, ten maps at any time of day, live traffic, police chases, races and daily events.

Free to play. Made with Godot. Works with DualSense (with trigger effects on Linux and Windows), Xbox and other controllers, and the keyboard.

**Download:** see [Releases](../../releases/latest).

| Your computer | File |
|---|---|
| Windows 10 or 11, 64 bit | `Slipline-…-windows-x86_64.zip` |
| Mac with Apple Silicon (M1 and later) | `Slipline-…-macos-apple-silicon.zip` |
| Mac with an Intel processor | `Slipline-…-macos-intel.zip` |
| Linux, 64 bit, and Steam Deck | `Slipline-…-linux-x86_64.tar.gz` |

Unpack the whole archive before starting; the files belong together.

## First start

**Windows:** run `Slipline.exe`. Windows does not know the maker and may warn: choose "More info", then "Run anyway".

**Mac:** open `SLIPLINE`. The Mac refuses the first time, because the game is not registered with Apple. Go to System Settings > Privacy & Security, scroll down and choose "Open Anyway".
If it says the app is damaged, run this in the Terminal and drag the app onto the window for the path:

    xattr -dr com.apple.quarantine <path of SLIPLINE.app>

**Linux:** run `./Play.sh`.

**Steam Deck:** in desktop mode unpack the Linux archive, add `Play.sh` to Steam as a non-Steam game, then start it from gaming mode. The game recognises the Deck and picks its 60 fps preset.

The first start, and the first visit to each map, can stand still for up to a minute while graphics are prepared.

## Updates

From version 1.12.0 on the main menu tells you about new versions and fetches them when you say so; most are small. Settings > Look for updates switches it off. Earlier versions have to be replaced by hand once. Your progress stays.

## If something goes wrong

Please open an [issue](../../issues) and say what happened. `diary.txt` and the folder `logs` help; `diary.txt` names your graphics card, your system and what the game was doing, so have a look before you attach it. They are here:

- Windows: `%APPDATA%\Slipline`
- Mac: `~/Library/Application Support/Slipline`
- Linux: `~/.local/share/Slipline`

This repository holds the finished versions only, not the source code. The Mac versions have not been started by their maker, who has no Mac; reports are welcome.
