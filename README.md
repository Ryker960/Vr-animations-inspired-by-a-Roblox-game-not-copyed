# VR Animation Studio

A browser-based 3D animation playground designed for Android and Meta Quest Browser.

## Run it
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. Open the published GitHub Pages URL in a modern browser. For VR, use Meta Quest Browser and allow WebXR.

## Included in this starter
- Two preview character slots
- GLB/glTF model import from the device
- Idle, walk, run, jump, dance, wave, sit, celebrate, scared and point presets
- Playback speed, duration, loop and mirror controls
- Green-screen background and director camera
- JSON scene-settings export

## Custom models
Use **Import character 1** and **Import character 2** to load the two GLB files. The model files are not bundled in this initial commit; upload them to the repository or import them from your device in the app.

## Current limitations
This is a first playable prototype. The preset animations drive the built-in preview rigs. Imported GLB models are displayed, but their own skeletons are not yet retargeted to the presets. Timeline keyframe editing, animation clip export, and multi-character scene choreography are future work.
