# android_device_alcatel_5017O

Minimal device tree for building TWRP using Omni-twrp sources.

# Build

Initializing repo

        repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-7.1
    
        repo sync

Or download source code zip from here: https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni

Cloning device tree
    
        git clone https://github.com/telemoveisvelhos1714-lgtm/android_device_alcatel_5017O -b master
    
Make a folder in /devices called alcatel. Copy the 5017O device tree in that /alcatel folder.

Open the terminal and type sh cm12b to run the build script. 

Enjoy.

If you have your twrp folder named diferently you can fork it and rename cm12b line to your folder's name.
Thanks kirito96 and other contributor for this device tree, and thanks for me to modify it.
