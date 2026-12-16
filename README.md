# Guitar Hero 1 for PSP (Beta 2.0)

An unofficial PSP port of Guitar Hero (PlayStation 2, 2005), built from a
decompilation of the PS2 game. This repository has only the game's
program (`EBOOT.PBP`). The songs, art and other game data come from your own
copy of the PS2 disc.

## What's new in Beta 2.0

### Fixed menus

Some menus filled the right side of the screen while the left side stayed
black. All menus are now centred at 4:3, with even bars on both sides.

### Better frame rate

The band members' low-detail models were being drawn on top of their
full-detail ones; now only one is drawn. On a PSP-3000, the average frame
rate across a lap of all six venues went from about 43 fps to about 50 fps,
and the slowest moments improved by about as much.

### Band members now animate

The bassist, drummer and singer used to loop one idle animation for the
whole song. They now switch between idle, playing, tempo and finale
animations as the song goes, and finish with their win animations when you
win. The guitarist also walks between spots on stage in the Big Club,
Theatre, Arena and Festival, as on the PS2. None of this costs a measurable
frame rate.

### Star power frame rate fixed

Turning on star power used to cost a lot of frame rate. Star power plays
many sound effects at once, and each was mixed at full rate; they're now
mixed at the half rate they were recorded at. The venues' strings of stage
lights are also drawn more cheaply. In our test laps the frame rate with
star power on went from about 43 fps to about 47 fps.

### Lighting fixed on all stages

Stage pieces with their own baked-in colours ignored the venue's lighting:
their colours replaced it instead of being lit by it. They now take the
venue's light as on the PS2, on every stage, so they brighten and darken
with the light show. It shows most at the Festival, where the glowing light
panels were stuck at full white and now flash on and off with the show.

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
