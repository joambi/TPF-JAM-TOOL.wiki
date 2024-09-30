3D-Panning for Headphone

![Fig.04 3D-panning for Headphone](https://github.com/jschuett/tpf-jam-tool/blob/main/Pictures/3D-Panner.png)
The TPF-JAM-TOOL communicate with the TPF-Client.app over OSC (OpenSoundControl).

* The TPF-Client sending the 'Peer-names' to the Reaper Tracks and reflected also in the ICST_AmbiEnc plugin.
  (part of the [tpf-jam-tool](https://github.com/jschuett/tpf-jam-tool) package). 

* For it to work, the OSC receive port in the AmbiEnc must be enabled and port set to 50001.
    
* Work-around visual artefacts in settings panel after loading settings with load from.
  Settings from load from are immediately applied (no need to load settings twice)
  Menu About shows tpf-client's README, not Pd's.

* For more informations about the ICST AmbiEncoder go to [https://ambisonics.ch/page/icst-ambisonics-plugins](ambisonics.ch)