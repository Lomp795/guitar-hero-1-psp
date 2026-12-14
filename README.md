# Guitar Hero 1 for PSP (beta 1.0)

An unofficial PSP port of Guitar Hero (PlayStation 2, 2005), built from a
decompilation of the PS2 game. This repository has only the game's
program (`EBOOT.PBP`). The songs, art and other game data come from your own
copy of the PS2 disc.

## What you need

- A **PSP-2000 or PSP-3000**. The game needs the 64 MB of memory these
  models have, so it won't run on a PSP-1000.
- **Custom firmware** that runs homebrew EBOOTs.
- A memory stick with about **2.2 GB free**.
- Your own copy of **Guitar Hero for PS2, NTSC-U (SLUS-21224)**.

## Setup

1. On the memory stick, make a folder for the game in `PSP/GAME`, for example
   `PSP/GAME/GH1-beta-1.0`.
2. Put `EBOOT.PBP` from this repository in that folder.
3. Inside it, make a folder named `gen`.
4. From the `GEN` folder on the PS2 disc, copy `MAIN.HDR` and `MAIN_0.ARK`
   (about 2.2 GB) into `gen`.

The folder should look like this:

```
PSP/GAME/GH1-beta-1.0/
    EBOOT.PBP
    gen/
        MAIN.HDR
        MAIN_0.ARK
```

5. Start **GH1 beta 1.0** from the Game menu on the PSP.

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
