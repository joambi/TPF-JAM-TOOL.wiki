# Installation

## Pre-Installation:
Make sure to have all these Applications pre-installed:
* [TPF-JAM-TOOL](https://github.com/joambi/tpf-jam-tool)
* [TPF-Client_v2.0+](https://github.com/zhdk/tpf-client) (latest)
* [ICST Ambisonics Plugins](https://github.com/schweizerweb/icst-ambisonics-plugins/releases) (latest)

NOTE: The LV2 version of the ICST AmbiPlugins is experimental and not yet ready!!

### 3rd-party tools:
* [IEM-Plugin-Suite](https://plugins.iem.at/)
* [Reaper.fm](https://www.reaper.fm/) (DAW)-> Donate
* [SWS/S&M](https://www.sws-extension.org/)(Reaper Plugin Extention) -> Donate
* [ReaPack](https://reapack.com/)(ReaPack is a package manager)-> Donate
* [BlackHole](https://existential.audio/blackhole/) is a modern macOS virtual audio loopback driver that allows applications to pass audio to other applications with zero additional latency. -> Donate
* [FacePoseHeadTracker.app](https://www.patreon.com/posts/free-webcam-head-66124976)

**Note:**
REAPER: [Reaper](https://www.reaper.fm/) 
Download a free, fully functional 60-day evaluation. 

You don't need to register or share personal details.
[Distribution](https://www.reaper.fm/dist-agreement.php)

----

# Install 'TPF-JAM-TOOL':

**Important:**
- You have already installed all third-party tools and plugins.
- You have already created an audio aggregate called ‘TPF-JAM-TOOL. ’

1. Download the latest [TPF-Client.app](https://github.com/zhdk/tpf-client/releases/tag/v2.0-beta19), open the .dmg, and move the 'TPF-Client.app' to your Applications folder.  
2. Download the latest [TPF-JAM-TOOL.zip](https://github.com/joambi/tpf-jam-tool/releases), unzip it, move it to the desktop. 
   When it opens, move only the Folder 'TPF-JAM-TOOL' to your Applications folder.
![unzip](https://github.com/joambi/TPF-JAM-TOOL/blob/main/Pictures/unzip_tpf-jam-tool.png)
![tpf-jam-tool](https://github.com/joambi/TPF-JAM-TOOL/blob/main/Pictures/install%20tpf-jam-tool.png)
3. Now download the newest [Reaper.app](http://reaper.fm/download.php) version and copy it into the folder: /Applications/TPF-JAM-TOOL
![tpf-jam-tool](https://github.com/joambi/TPF-JAM-TOOL/blob/main/Pictures/install%20tpf-jam-tool.png)

4. In the 'Audio-MIDI-Setup' create an '[Aggregate](https://support.apple.com/en-us/102171)' with the name '**TPF-JAM-TOOL**', as shown in the figure below.  
 ![TPF-AGGREGATE](https://github.com/joambi/tpf-jam-tool/blob/main/Pictures/tpf-jam-tool_aggregate.png)
Ensure the 'TPF-JAM-TOOL' is activated as your 'Aggregate'!

Before opening Reaper, Mac Security authentication has to be solved. 
Open these two files once by right-clicking:
   * /Applications/TPF-JAM-TOOL/UserPlugins/reaper_imgui-arm64.dylib 
   * /Applications/TPF-JAM-TOOL/UserPlugins/reaper_sws-arm64.dylib

Tip: For the first time, open all .dylib in the Terminal.app (Fig.below)

  ![Fig.03](https://github.com/joambi/tpf-jam-tool/blob/main/Pictures/Apple.png)

5. Open Reaper -> /Applications/TPF-JAM-TOOL/REAPER.app
6. Go to Reaper Settings and choose 'TPF-JAM-TOOL' as the Audio Device.


**That's all!**

---


### Note:
[Reaper](https://www.reaper.fm/)
Download a free, fully functional 60-day trial.
You don't need to register or provide any personal information.

[Distribution](https://www.reaper.fm/dist-agreement.php)



