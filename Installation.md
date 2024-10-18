# Installation

## Pre-Installation:
Make sure to have all these Applications pre-installed:
* [TPF-JAM-TOOL](https://github.com/jschuett/tpf-jam-tool)
* [TPF-Client_v2.0+](https://github.com/zhdk/tpf-client) (latest)
* [ICST Ambisonics Plugins](https://github.com/schweizerweb/icst-ambisonics-plugins/releases)

NOTE: The LV2 version of the ICST AmbiPlugins is experimental and not jet-ready!!

### 3rd-party tools:
* [IEM-Plugin-Suite](https://plugins.iem.at/)
* [Reaper.fm](https://www.reaper.fm/) (DAW)-> Donate
* [SWS/S&M](https://www.sws-extension.org/) (A Reaper Plugin Extention) -> Donate
* [ReaPack](https://reapack.com/) (ReaPack is a package manager)-> Donate
* [BlackHole](https://existential.audio/blackhole/) is a modern macOS virtual audio loopback driver that allows applications to pass audio to other applications with zero additional latency. -> Donate
* [FacePoseHeadTracker.app](https://www.patreon.com/posts/free-webcam-head-66124976)

**Note:**
REAPER: [Reaper](https://www.reaper.fm/) 
Download REAPER below for a free, fully functional 60-day evaluation. 

You don't need to register or personal details.
[Distribution](https://www.reaper.fm/dist-agreement.php)

----

# Install 'TPF-JAM-TOOL':

**Important:**
- You have already installed all third-party tools and plugins.
- You have already created an audio aggregate called ‘TPF-JAM-TOOL’.

1. Then download the latest [TPF-Client.app](https://github.com/zhdk/tpf-client/releases/tag/v2.0-beta19), open the .dmg and move the 'TPF-Client.app' to your Applications folder.  
2. Download the latest [TPF-JAM-TOOL.dmg](https://github.com/jschuett/tpf-jam-tool/releases), move to the desktop, and open the DMG. When it opens, move only the Folder 'TPF-JAM-TOOL' to your Applications folder.
3. Now download the newest [Reaper.app](http://reaper.fm/download.php) version and copy it into the folder: /Applications/TPF-JAM-TOOL
4. In the 'Audio-MIDI-Setup.app' create an '[Aggregate](https://support.apple.com/en-us/102171)' with the name '**TPF-JAM-TOOL**', as shown in the figure below.
![TPF-AGGREGATE](https://github.com/jschuett/tpf-jam-tool/blob/main/Pictures/tpf-jam-tool_aggregate.png)
5. Ensure the 'TPF-JAM-TOOL' is activated as your 'Aggregate'!
6. Before opening Reaper, Mac Security authentication has to be solved. Open these two files once with right-click:
* /Applications/TPF-JAM-TOOL/UserPlugins/reaper_imgui-arm64.dylib 
* /Applications/TPF-JAM-TOOL/UserPlugins/reaper_sws-arm64.dylib
7. Open Reaper -> /Applications/TPF-JAM-TOOL/REAPER.app
8. Go to Reaper Settings, and choose 'TPF-JAM-TOOL' as Audio Devices.



Thats all!

---

### Manual installation:

1. Install all plugins and third-party tools as described in ‘Before installation’.
`Note: that a restart is required to install the ‘BlackHole Audiobridge’.`
`Attention: The installations require additional Mac security authentication.`
`TPF-JAM-TOOL has not been tested on [macOS Sequoia](https://www.apple.com/chde/macos/macos-sequoia/).`

2. unzip the 'TPF-JAM-TOOL.zip' and move the Folder to your /Applications Folder.
3. TPF-JAM-TOOL --> /Applications
4. [TPF-Client.app](https://github.com/zhdk/tpf-client/blob/main/README.md) --> /Applications
5. FacePoseHeadTraker.app --> /Applications
6. Install [Google Chrome.app](https://support.google.com/chrome/answer/95346?hl=de&co=GENIE.Platform%3DDesktop)


### Please preinstall:
* [BlackHole](https://existential.audio/blackhole/)
  * BlackHole2ch
  * BlackHole16ch
  * BlackHole64ch
* [ICST Ambisonics Plugins](https://github.com/schweizerweb/icst-ambisonics-plugins/releases/tag/3.0.0.3)
* [IEM Plugin-Suite](https://plugins.iem.at/download/)

### Note:
REAPER: [Reaper](https://www.reaper.fm/)
Download REAPER below for a free, fully functional 60-day trial.
No need to register or provide any personal information.

[Distribution](https://www.reaper.fm/dist-agreement.php)



