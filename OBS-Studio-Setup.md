OBS Studio is used to create video recordings of matches. If you want to create recordings of your matches, OBS Studio needs to be started up prior to running the recorder application. TekkenLearningPlatform also includes a `notation sync` functionality, which can be used to show both player's moves in OBS Studio as overlay for streaming or video recordings.

# Prerequisites

The recorder application needs to connect to OBS Studio via the obs-websocket plugin to have it record your matches:

- OBS Studio 27.2.0 or above with the [obs-websocket](https://github.com/obsproject/obs-websocket/releases/tag/5.0.0-beta1) plugin installed
  - Installation instructions for the plugin can be found on the same page
- OBS Studio 28.0.0 or above which includes this plugin by default

# Configuration

After installing the plugin, open OBS Studio and click on `Tools` -> `obs-websocket Settings`. Click on `Show Connect Info` and note down the `Server Port` and `Server Password`. These values have to be entered in TekkenLearningPlatform's settings under `OBS Websocket Port` and `OBS Websocket Password` respectively:

![image](https://user-images.githubusercontent.com/9662662/171995262-4881937b-7beb-456f-9fbb-d6cba47d04fe.png)

**Careful:** Do not share your password with anyone!

Next, open up OBS Studio and click on `File` -> `Settings`. Navigate to the `Output` tab and note down your `Recording Path`. Paste this value under `Recording path` in TekkenLearningPlatform's settings. I recommend leaving the setting `Matches per recording` on `1` **unless** you're going to upload your recordings automatically. All of your recordings will be renamed automatically to be more descriptive if this setting is left on `1`.

Click `Update Settings` in the web application to apply the changes.

## Recording settings

All of your video recordings will use the settings you have configured in OBS Studio, as the recordings are made by controlling OBS Studio. I use the following settings for high quality recordings:

`File` -> `Settings` -> `Output`

- `Recording Quality`: `High Quality, Medium File Size`
- `Recording Format`: `flv`
- `Encoder`: `Hardware (NVENC)` (Nvidia only I think)

`File` -> `Settings` -> `Video`

- `Base (Canvas) Resolution`: Highest available
- `Output (Scaled) Resolution`: Same as base resolution
- `Common FPS Values`: `60`

Please note that this will create very large files. If you want to save space, I recommend reducing FPS to 30 first.

## Notation sync

TODO