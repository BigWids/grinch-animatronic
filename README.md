# Animatronic Grinch: Controller Retrofit

A store-bought animatronic Grinch that plays the trombone, rebuilt with a new microcontroller brain. It now plays a rotation of 16 ska Christmas clips, with the trombone and legs moving to the music, and it still looks and works like it came from the factory.

![The Grinch](grinch-front.jpg)

<img width="1200" height="1600" alt="grinch-back" src="https://github.com/user-attachments/assets/cff094a2-6706-4e2a-be1f-de0500403690" />



https://github.com/user-attachments/assets/e4b442f6-08c1-4d37-bf42-54dadb94f3d0




<!-- Video: drag the .mp4 into this README in GitHub's web editor and it will embed here -->

## Goals

- **Keep it factory.** No new holes, switches or cables on the outside. The original foot button is the only control.
- **Long battery life.** It runs on the original 3×AA holder and draws zero power when idle, so there's no charging and no frequent battery swaps.
- **Better show.** Each press plays the next song in the rotation, and the movement is synced to the music instead of the stock single tune.

## Hardware

| Part | Role |
| --- | --- |
| Adafruit QT Py ESP32-S2 | Main controller |
| DRV8833 dual motor driver (×2) | One drives the trombone arm, one drives the legs |
| DFPlayer Mini | MP3 playback from microSD to the original speaker |
| Pololu power switch | Foot button turns the board on; the firmware turns it off when the song ends |
| Original motors, speaker, foot button, 3×AA holder | Reused as is |

## How it works

```mermaid
flowchart LR
    B[Foot button] --> P[Pololu power switch]
    BAT[3x AA] --> P
    P --> MCU[QT Py ESP32-S2]
    MCU --> DF[DFPlayer Mini] --> SPK[Speaker]
    MCU --> M1[DRV8833 #1] --> T[Trombone motor]
    MCU --> M2[DRV8833 #2] --> L[Leg motor]
    MCU -. power-off signal .-> P
```

1. A press of the foot button closes the Pololu switch, which powers up the controller.
2. The controller picks the next song in the rotation and starts it on the DFPlayer.
3. It drives the trombone and leg motors in time with that song.
4. When the song ends, it signals the Pololu switch to cut power, so the idle draw is zero.

## Build log

**v1: XIAO ESP32-S3.** First build used a Seeed XIAO ESP32-S3 wired module by module. Rework on the crowded board overheated parts, and the XIAO ended up damaged.

**v2: clean rebuild.** I planned the full layout on paper first, then built the board in one pass with every module soldered directly, to avoid the rework that caused trouble in v1. I switched to an Adafruit QT Py ESP32-S2, and I tested continuity after every connection.

**Second motor driver.** The leg channel on the first DRV8833 failed, so I added a second DRV8833 dedicated to the legs. That also spreads the motor load across two chips.

**Firmware.** The controller remembers its place in the rotation across power cycles, runs per-song motion timing for the trombone and legs, and cuts its own power when each song ends.

**Status:** Complete. It's back together, looks factory, and plays all 16 songs.

## What's done

- [x] Original electronics removed; motors, speaker, button and battery holder kept
- [x] Power-on with the foot button through a Pololu switch
- [x] v2 board built and installed
- [x] Song rotation that survives power-off
- [x] Trombone and leg motion synced to each song
- [x] Auto power-off at the end of each song
<img width="768" height="1024" alt="IMG_7160" src="https://github.com/user-attachments/assets/cb7d4bb3-02c5-4c33-a5fa-e6cd33a7b594" />




## Notes

The song files aren't in this repo. Load your own MP3s onto the microSD card as `0001.mp3`, `0002.mp3`, and so on.

---

Built by Michael Widdoes · [LinkedIn](https://linkedin.com/in/michael-widdoes-b4b2b6149)
