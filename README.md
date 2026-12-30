# Raffle Drawing

A Windows app that draws a list of names in random order. Paste the names, click **Draw**, and copy or print the results.

## Download

1. Go to the [latest release](https://github.com/duncan-mcclellan/raffle-drawing-release/releases/latest) and download the file named `RaffleDrawing-<version>-win-x64.zip`. You don't need the "Source code" files.
2. Extract the zip to a folder you want to keep.
3. Run `RaffleDrawing.exe` from that folder.

You need 64-bit Windows. There is nothing else to install.

The app isn't code-signed, so Windows may show an "unknown publisher" warning the first time you run it.

## Your draw log

Each draw is saved in `raffle-log.jsonl`, in the same folder as the app. If that folder isn't writable, it is saved in `%AppData%\RaffleApp` instead. The log contains the names you entered, so keep it private.
