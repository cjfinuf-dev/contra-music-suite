# Plainsong (beta)

Plainsong for Windows 10 and 11 (64-bit), published by Contra Holdings LLC. It was called Contra Music Suite until version 1.111.0;
installed copies update to the new name by themselves. The beta is free: no account, no
trial, nothing locks.

## What it does

- **EQ Studio:** an equalizer for your headphones with a live view of the music. Corrections for about 100 headphones
  from the SBAF Headphone Database (CC BY 4.0), Find my sound (twelve rounds of A or B by ear), Check the EQ, presets that
  switch by app, and a mic level meter.
- **Player:** plays the songs in your own folders with the EQ inside it, nothing to set up, and shows the whole song's
  chords by bar. Loop a part, slow it down, change the key.
- **Chords:** guitar chords worked out as songs play, kept as charts you can sort and filter.
- **Stems:** split a song you have as a file into vocals, drums, bass and the rest, on your own PC. Mix the parts, or mute
  one in the Player and play it yourself. About a minute a song with a graphics card, a few minutes without.
- **Multitrack:** open an audio file and edit it, or record and mix a project.
- **Hear another headphone:** shape yours toward a pair you don't have, and switch between them.
- **The live chart anywhere:** an overlay for OBS, a pop-out window, or your desktop's wallpaper.
- **To share:** a preset as a link, and your month of music as one picture.
- **Headphone models:** 3D models and specs for the headphones it knows.

## The equalizer underneath

Plainsong plays its EQ through Equalizer APO (free; the installer links to it) or through its own Plainsong Equalizer
(Settings, Audio, Use Plainsong Equalizer). Switching an output to Plainsong Equalizer asks Windows' permission once, then
plays a faint test sound through it: the switch stays only if the test comes back shaped by the equalizer, and otherwise
the output goes back to what it had, by itself. **Put my sound back**, in the clock icon menu, takes Plainsong Equalizer off
every output, and uninstalling Plainsong does the same.

## Install and update

Open the latest release under Releases, download **Plainsong.Setup.exe** and run it. Windows may warn that the
publisher is unknown while the installer is new: choose More info, then Run anyway.

Plainsong updates itself from this page, and installs an update only after checking it against a list signed with the
publisher's key. This repository holds the installers only; the terms and privacy policy are in the app, under
Settings, About.
