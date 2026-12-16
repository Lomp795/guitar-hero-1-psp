# Guitar Hero 1 for PSP (Beta 2.0)

An unofficial PSP port of Guitar Hero (PlayStation 2, 2005), built from a
decompilation of the PS2 game. This repository has only the game's
program (`EBOOT.PBP`). The songs, art and other game data come from your own
copy of the PS2 disc.

## What's new in Beta 2.0

### The band comes alive

- **The band animates through the song.** The bassist, drummer and singer
  now switch between their idle, playing, tempo and big-finish animations
  as the song goes, instead of looping one idle animation the whole time.
  When you win a song, they finish with their win animations.
- **The guitarist walks the stage.** In the Big Club, Theatre, Arena and
  Festival, the guitarist turns, walks to a new spot and stops, as on the
  PS2, instead of standing in one place. (The Basement and Small Club stages
  have no spots to walk to.)

### Faster

- **Higher frame rate in songs.** The band members' low-detail models were
  being drawn on top of their full-detail ones. Now only one is drawn. On a
  PSP-3000 the average frame rate in a lap of six venues went from about
  43 fps to about 50 fps, and the slow moments improved by about the same.
  The extra animation and walking cost no measurable frame rate.
- **Cheaper stage lights.** The strings of lights in the venues (650 of them
  in the Basement) are drawn from a compact copy.
- **Cheaper star power sound.** Star power plays many sound effects at once;
  they're now mixed at half rate where they were recorded that way.

### Fixes

- **Menus are an even 4:3.** Some menus' backgrounds filled the right side
  of the screen while the left side stayed black. They're now centred with
  even bars on both sides.
- **Festival light panels follow the light show.** The glowing panels were
  always full white. They now light up and go dark with the stage lights.

### Upgrading from Beta 1.0

Replace `EBOOT.PBP` with the new one. Your `gen` folder and your saves
(`PSP/SAVEDATA/GH1PORT`) stay as they are. If you rename the game's folder
to `GH1-Beta-2.0`, move the `gen` folder along with it.

## What you need

- A **PSP-2000 or PSP-3000**. The game needs the 64 MB of memory these
  models have, so it won't run on a PSP-1000.
- **Custom firmware** that runs homebrew EBOOTs.
- A memory stick with about **2.2 GB free**.
- Your own copy of **Guitar Hero for PS2, NTSC-U (SLUS-21224)**.

## Setup

1. On the memory stick, make a folder for the game in `PSP/GAME`, for example
   `PSP/GAME/GH1-Beta-2.0`.
2. Put `EBOOT.PBP` from this repository in that folder.
3. Inside it, make a folder named `gen`.
4. From the `GEN` folder on the PS2 disc, copy `MAIN.HDR` and `MAIN_0.ARK`
   (about 2.2 GB) into `gen`.

The folder should look like this:

```
PSP/GAME/GH1-Beta-2.0/
    EBOOT.PBP
    gen/
        MAIN.HDR
        MAIN_0.ARK
```

5. Start **GH1 Beta 2.0** from the Game menu on the PSP.

Progress and settings save to `PSP/SAVEDATA/GH1PORT` on the memory stick.

## Controls

### In a song

| Action | PSP button |
|---|---|
| Green fret | D-pad Left |
| Red fret | D-pad Up |
| Yellow fret | Triangle |
| Blue fret | Circle |
| Orange fret | R |
| Star power | Select |
| Pause | Start |
| Show or hide the frame-rate readout | D-pad Down |

### In the menus

| Action | PSP button |
|---|---|
| Move | D-pad |
| Select | Cross |
| Back | Triangle |

## Notes

- This is a beta. Single-player Quickplay and Career are the focus;
  two-player modes aren't supported.
- The crowd isn't drawn, to keep the frame rate up.
- The game writes a log, `gh1_log.txt`, next to `EBOOT.PBP`. Include it if
  you report a problem.
- This project isn't affiliated with or endorsed by Activision, Harmonix or
  RedOctane.

## Credits

- landon: decompilation, port and hardware testing
- Claude (Anthropic): co-developed the PSP port
