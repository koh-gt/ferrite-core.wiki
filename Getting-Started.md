# Download links

### To download Ferrite Core wallet (with GUI, or Graphical User Interface), you can download from the links below.
Version 1.2.2 (latest as of 27 Dec 2022)

## Quick installer (Qt wallet only)
Windows [64bit](https://github.com/koh-gt/ferrite-core/releases/download/v1.2.2/ferrite-qt.exe) [32-bit](https://github.com/koh-gt/ferrite-core/releases/download/v1.2.2/ferrite-qt-x86.exe), Linux/OSX [64-bit](https://github.com/koh-gt/ferrite-core/releases/download/v1.2.2/ferrite-qt-linux-osx.7z)
## Full installer
Windows [64bit](https://github.com/koh-gt/ferrite-core/releases/download/v1.2.2/ferrite-1.2.2-win64-setup.exe) [32-bit](https://github.com/koh-gt/ferrite-core/releases/download/v1.2.2/ferrite-1.2.2-win32-setup.exe)

# Installation
This is a quick overview on how to setup and install Ferrite Core on your Windows machine.

## Full installation
Quick install -> skip to Step 3

### Step 1 - installation path
Open the installer and you will be greeted by the setup prompt. Ensure that you have chosen the correct version.

![setup pg 1](https://user-images.githubusercontent.com/101822992/209576552-735b5441-20dc-49e9-afe0-c167da6ee8f4.PNG)

Click next to continue.
In this page you can configure where you would like to install Ferrite Core.  

![setup pg 2](https://user-images.githubusercontent.com/101822992/209577008-0bd97414-f34f-41c9-9355-a2433cc114c8.PNG)  

The default path where ferrite-qt (the GUI wallet) will be stored is C:\Program Files\Ferrite
You can change this destination folder to another location or another drive.
On the next page you can choose whether to create a Start Menu shortcut. Proceed with installation.

### Step 2 - shortcut
Go to C:\Program Files\Ferrite or your custom destination folder and create a shortcut for ferrite-qt.exe. You can put this shortcut on your desktop for convenient access or pin ferrite-qt to your taskbar.

## Quick installation

### Step 3 - blockchain store path
Run ferrite-qt.exe
If this is the first time you have ran Ferrite on your computer, you might encounter this prompt.

![1](https://user-images.githubusercontent.com/101822992/209577647-bc9437c9-5b2b-472f-8376-5398298319ff.PNG)

Ferrite Core is a full node, and downloading the entire blockchain is necessary. As of 27 Dec 2022, the Ferrite blockchain is about 100 MB. The blockchain records every single transaction that has occured. It is recommended that you have at least 2-4 GB of free storage space.
You can use the default data directory at %appdata%/Ferrite or you can specify a custom data directory. 

### Step 4 - synchronising blocks
Click the OK button to start the synchronisation process
You will notice this window.

![2](https://user-images.githubusercontent.com/101822992/209578133-5583ff90-d882-4e0f-9940-a13009311abf.PNG) 

Allow access for data transfer through port 9574 to download blocks from other nodes. Unless you run as a full node, outbound data transfer will be only for broadcasting transactions.
You will also see that Ferrite Core is synchronising headers. Please be patient and wait for peers to connect. If headers do not appear to be synchronising, do join the Ferrite Core [Telegram group](t.me/ferrite_core) for help.

![3 syncing](https://user-images.githubusercontent.com/101822992/209578559-117e6906-61c3-4a63-a568-a9a542b4b1c3.PNG)

When headers are fully synchronised, the blocks will be downloaded. Depending on the speed of your internet connection, this can take anywhere from 5 minutes to 1 hour as of 27 Dec 2022 (block height 27804). In the meanwhile, you can hide the prompt by clicking the hide button near the bottom-right corner. To make the prompt reappear you can click on the progress bar.

### Step 5 - wait for synchronisation

![3b syncing](https://user-images.githubusercontent.com/101822992/209578554-9e439f3d-da40-49d9-b7fa-34daa77f0951.PNG)

When the blockchain is fully synchronised the bottom right of the Ferrite Core GUI will show a checkmark.

![4 sync](https://user-images.githubusercontent.com/101822992/209578920-d785b932-45d0-46e0-883e-40f4d0ce728f.PNG)

## Conclusion
Congratulations, you have successfully installed Ferrite Core and synchronised your nodes, which means you are now ready to:
### [Receiving coins](https://github.com/koh-gt/ferrite-core/wiki/Transaction-operations#receiving-coins)
### [Sending coins](https://github.com/koh-gt/ferrite-core/wiki/Transaction-operations#sending-coins)
### [Mining coins](https://github.com/koh-gt/ferrite-core/wiki/Transaction-operations#mining-coins) 











