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

All of your video recordings will use the settings you have configured in OBS Studio, as the recordings are made by controlling OBS Studio. Therefore, you **must** set up OBS Studio before attempting to record your matches.

### Scene setup

At the bottom left of OBS Studio, click on the `+` button to add a new source to your scene. Select `Game Capture` -> `Create new` -> `OK`. It will automatically open the properties of the newly created game capture source. Use the following settings:

- `Mode`: `Capture specific window`
- `Window`: `[TekkenGame-Win64-Shipping.exe]: TEKKEN 7` (Tekken 7 needs to be running while setting this up)
- `Window Match Priority`: `Match title, otherwise find window of same executable`

Do not activate any of the checkboxes and hit `OK`. Left click `Game Capture` in the `Sources` list at the bottom left of OBS Studio. It should show a red rectangle in the preview pane. If the size of the red rectangle does not match the size of the preview, right click in the middle of the preview while the red rectangle is visible and choose `Transform` -> `Fit to screen`.

### Notation sync (Optional)

If you have enabled the `notation sync` functionality in TekkenLearningPlatform, additional scene setup in OBS Studio is required. You will have to add several `Text (GDI+)` source to your scene and adjust their position/size/color and so on. It is only important that each source is of type `Text (GDI+)` and the name of the source must match:

- "p1move": which move player 1 is using (I positioned it at the bottom left of my video)
- "p2move" which move player 2 is using (I positioned it at the bottom right of my video)

For example:

![image](https://user-images.githubusercontent.com/9662662/171997845-a40551b7-9f58-454e-b56f-d1ca3da6fcdf.png)

TekkenLearningPlatform's recorder will automatically update the text value of these sources as you play.

### Video output

I use the following settings for high quality recordings:

`File` -> `Settings` -> `Output`

- `Recording Path`: Choose a folder where your video recordings will be saved, the same path needs to be configured in TekkenLearningPlatform's web application
- `Recording Quality`: `High Quality, Medium File Size`
- `Recording Format`: `flv`
- `Encoder`: `Hardware (NVENC)` (Nvidia only I think)

`File` -> `Settings` -> `Video`

- `Base (Canvas) Resolution`: Highest available
- `Output (Scaled) Resolution`: Same as base resolution
- `Common FPS Values`: `60`

Please note that this will create very large files. If you want to save space, I recommend reducing FPS to 30 first.

**Highly recommended:** Start Tekken 7, go to OBS Studio, click on `Start Recording`, play around in Tekken 7, then click on `Stop Recording`. Check the recording path and ensure that the video was saved there and your gameplay is visible.