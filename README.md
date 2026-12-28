# HRG Model for Windows

HRG Model runs the SAFIRE hemispherical resonator gyroscope (HRG) reduced-order model on your own PC. You don't need Python or anything else installed, and nothing is sent over the internet.

## Download

**[Get the latest version](https://github.com/derrishdev/hrg-model-windows/releases/latest)**: under **Assets**, click the file named `HRG-Model-<version>-windows.zip`. You don't need a GitHub account.

The "Source code" links that GitHub adds to each release hold only this page and the guide, not the app.

## Start it

1. Right-click the zip and choose **Extract All**. Keep the **HRG Model** folder together, because the program needs every file in it.
2. Open the **HRG Model** folder and double-click **HRG Model.exe**.
3. A black window opens, and then the model opens in your web browser. Keep the black window open while you work, and close it to stop.

The first time, Windows may say "Windows protected your PC", because the program isn't signed by a known publisher. Click **More info**, then **Run anyway**.

The **[user guide](docs/USER_GUIDE.md)** explains each tab and what to do if something goes wrong. The zip also holds a copy.

## Included software

The app includes [ngspice](https://ngspice.sourceforge.io), which has its own licence: see `HRG Model\_internal\ngspice\COPYING` in the download.
