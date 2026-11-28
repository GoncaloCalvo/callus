# Callus

A desktop app for daily practice **on your own**: code without AI, drawing and painting without reference or AI
tools, 3D modelling without a tutorial side by side. Log what you practise, earn XP, keep a streak, review the cards
in your notes, and see which topics are weakest. Everything stays on your computer.

This repo holds the installers and update files only. The source code is not public.

## Download

Get the latest version from [Releases](https://github.com/GoncaloCalvo/callus/releases/latest).

- **Windows 11**: run `Callus-Setup-<version>.exe`. Until the installer is signed, Windows SmartScreen may warn the
  first time: choose "More info", then "Run anyway".
- **Debian**: `sudo apt install ./callus_<version>_amd64.deb`. Uninstall with `sudo apt remove callus`.

Callus updates itself: when a new version has downloaded, a line at the top of the app says so, and it installs the
next time you close Callus. Uninstalling never deletes your data.

## Running the checks

Code starters come with checks you can run in the app. SQL, TypeScript and Python run with nothing else installed.
C# runs only if the [.NET SDK](https://dotnet.microsoft.com/download) is installed; without it, the checks are shown
for you to go through by hand.

## Free and Pro

Callus is free to use in full: every track, the game, notes, review cards, the skill tree, the checks and backups.
Callus Pro is a one-time purchase that adds more to practise with: all 9 starters in every topic instead of the first
3, and the starter packs added in later releases. The key is checked on your computer, with no account and no
internet.

## Privacy

Callus collects nothing about you. The only thing it asks the internet for is whether a newer version exists. See
[PRIVACY.md](PRIVACY.md).

## Licence

Copyright GoncaloCalvo, all rights reserved. The licence comes with the app and is shown by the Windows installer.
