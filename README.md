# SLIPLINE

A street drifting and racing game for Linux, Windows and Mac: ten original rear-drive cars, ten maps at any time of day, with live traffic.

## Starting it
Unpack the whole archive first; the files belong together.

- **Linux:** run `./Play.sh`. Needs a Vulkan graphics driver.
- **Windows 10 or 11 (64 bit):** run `Slipline.exe`. Windows does not know the maker and may warn: choose "More info", then "Run anyway". Needs a current graphics driver.
- **Mac (macOS 11 or later):** take the archive for Apple Silicon (M1 and later) or for Intel. Open `SLIPLINE`; the Mac refuses the first time, because the game is not registered with Apple.
  Then go to System Settings > Privacy & Security, scroll down and choose "Open Anyway". If it says the app is damaged, run `xattr -dr com.apple.quarantine` followed by the path of the app in the Terminal.

The first start, and the first visit to each map, can stand still for up to a minute while graphics are prepared. If the game runs slowly, choose Settings > Graphics > Preset > Medium or Low.
**Settings > Graphics > Benchmark** measures half a minute and says whether the graphics or the processor hold your computer back.

**Steam Deck:** use the Linux version. The game recognises a Deck and starts with *Handheld 60 fps*, which draws a little coarser when it has to, to hold the rate; *Handheld 40 fps* saves battery.

The Mac versions have not been started by their maker, who has no Mac. If you try one, a note under Issues is welcome, above all whether the triggers of a DualSense resist.

## Updates
The main menu tells you when there is a newer version. Most updates are small and are fetched inside the game when you say so; they start with the next start of the game. Nothing is sent but the request for the list of versions,
and Settings > Look for updates switches it off. Updates are signed; one that does not start is put aside by itself. When an update replaces the whole game, the menu leads you to the download page instead.

New to drifting? Start with **Drift School**; otherwise take **Free Drive** on Halden Proving Ground. Balanced handling is the default; if the car
feels loose, choose Settings > Driving > Handling > Accessible.

If it does not start on Linux, check that a Vulkan driver is installed (`vulkaninfo` shows it); after a driver update, restart the computer first.

## Controls

| Action | DualSense | Keyboard |
|---|---|---|
| Throttle / brake (hold brake at rest to reverse) | R2 / L2, analog | W / S |
| Steer | Left stick | A / D |
| Handbrake | Cross | Space |
| Shift down / up (manual gearbox) | Square / Circle | Q / E |
| Clutch | L1 | Left Shift |
| Reset to road (also repairs damage) | Triangle | R |
| Look around / behind | Right stick / R1 | Mouse / B |
| Headlights / camera | D-pad up / down | H / C |
| HUD mode / next track | D-pad left / right | [ / ] |
| Start an event (standing in a ring) | R3 | F |
| Telemetry | Touchpad | Tab |
| Pause | Options | Esc |

Everything can be remapped in Settings > Controls. Prompts follow the device in use.

## How to drift

Build to 50-60 km/h, turn in, tap the handbrake, then steer toward where the car is travelling and
hold the slide with the throttle: more gas widens the angle, less closes it. To link corners, ease
off, let the car swing across, and catch it on the other side. Links, clipping points and near
walls raise the multiplier; touching a wall loses the chain.

## Modes
**Drift School** on the practice map teaches one skill at a time in nine short lessons: it shows the useful range live, says what went
wrong and lets you try again at once. Nothing is locked behind it.

**Traffic Run** sends you through live traffic on an expressway, a freeway, downtown avenues or a desert road. Slide past the others as closely as
you dare: passes keep your chain alive, checkpoints give time, and crashes cost it.

**Pursuit** puts the police behind you. A bounty and its multiplier grow with time and style, but count only if you get away. Break their line of sight and they start to search the area: find a side street,
switch the lights off (D-pad up or H), stand still, or slip out. With rising heat they box you in, close roads, lay spikes, send a heavy car head on and a helicopter that sees everything except through roofs and tunnels. In Free Drive patrol
cars take an interest too, unless you switch them off on the map page.

Six maps have **side roads**: back streets in Meridian City, lanes in Costa Vela, tracks at Red Mesa and more. They are open whenever no race or lap time depends on the main road.

**Today** has three new events every day, with extra driver points for all three and for days in a row.

**Racing** has a quick race with your own rules, on four roads also through traffic, five cups over several rounds, and ten rivals to beat one against one.
Races come as circuit races and knockouts, where the last car of each lap drops out.

**Free Drive** has goals of its own: drift zones pay stars, two speed cameras per map measure you, ten slip lights hang over every road and are only taken sideways,
and rings by the roadside start duels, races and challenges on the spot (R3 or F). The Map page in the pause menu shows them all and takes you there. Settings > Display switches them off.

Drift Attack (two minutes), Drift Zones (three stars), Time Trial (races your best lap
as a ghost), Tandem (follow a drifting partner closely) and 34 Challenges. Weather, time of day, and how much traffic there is in Free Drive, are set on the map
screen. The pause menu has a replay of the last 40 seconds and a photo mode with lens, light, filters
and picture formats, which also opens from the replay; pictures are saved in the folder `photos`
beside your saves.

## Engine sound

Your car's engine is simulated while you drive, cylinder by cylinder, so each of the ten cars sounds like its own engine and reacts to its tuning. Garage > Tuning has a
choice of exhausts, which changes the sound only, and lets you rev the engine. Settings > Audio > Engine sound: Loops needs less processor time.

## Your car

The garage has three **body kits** for each of the ten cars, drawn for that car: *Street*, *Wide* and *Missile*, a battered practice car. Fit a whole kit or mix front, skirts, arches, rear and wing. There are twelve wheel designs
(other ones at the rear if you like), decals, starting numbers, a second colour for single panels, exhaust tips and roll cages. All of it is for looks: how a car drives is set under Tuning. Some paints, wheels and decals come with your driver level.

## Damage

Settings > Driving has two choices: whether damage is off, for looks, or affects the car, and whether it is simple or realistic.
Realistic bends and folds metal and tears off bumpers. Sliding along a wall creases the side and wears the paint down to the metal; mirrors, skirts and doors come off. Resetting the car repairs it.

## If something goes wrong

If the game freezes or closes by itself, `diary.txt` beside your saves says what it was doing. It stays on your computer.

Settings, saves, photos and custom music (`music/`, ogg, mp3 or wav) are in

- Linux: `~/.local/share/Slipline`
- Windows: `%APPDATA%\Slipline`
- Mac: `~/Library/Application Support/Slipline`

To take your progress to another computer, copy `save.json`.

## Licences
The game is free to play. Its engine is Godot (MIT licence); `THIRD_PARTY_LICENSES.txt` and `ASSET_LICENSES.md` name everything that comes from others. All cars, makers, places and shops are made up.
