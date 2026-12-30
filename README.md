# Local Talking Character Kit

Two ComfyUI workflows that turn a picture and a short voice sample into a video of that character talking. The first is landscape (1344 x 768), the second is vertical 9:16 (768 x 1344). Everything runs on your own GPU. We built this because we kept moving files between separate voice and video workflows and wanted to do it all in one place.

The example face and voice were AI-generated with Grok Imagine; they are not a real person.

https://github.com/user-attachments/assets/69c9a789-2042-4d64-884f-11aa3a0b2c6b

[Demo video](media/demo_vertical.mp4) (15 seconds, vertical)

**Walkthrough**

https://github.com/user-attachments/assets/dbdcd30e-4b90-42b0-b1cc-9d17c76f1614

[Walkthrough video](media/walkthrough.mp4) (67 seconds, goes through each group in the workflow)

![Landscape workflow](media/workflow_landscape.png)

![Vertical workflow](media/workflow_vertical.png)

## What it does

1. Takes a voice reference from an audio file or from the sound in a video. You can trim it to the part you want.
2. Whisper transcribes the trimmed reference. If it gets something wrong, you can type the transcript yourself.
3. VoxCPM2 clones the voice and reads your script three times with different seeds. Each take has its own audio player and is saved as a FLAC file.
4. You can turn the video part off while you listen to the takes, then pick one.
5. The video length is set automatically to the length of the chosen voice plus 0.3 seconds.
6. LTX 2.5 animates your start frame to match the voice. The first pass renders at half size in 8 steps, then the second pass upscales it 2x and runs 3 more steps. The saved MP4 has the audio in it.

## Requirements

We tested this with ComfyUI 0.49.2 on an RTX 5090 (32 GB) running Linux. The LTX 2.5 nodes are built into ComfyUI, so you need a recent version.

Install these seven node packs through ComfyUI Manager, or clone them into `ComfyUI/custom_nodes/` and restart ComfyUI. Each pack has its own license, separate from this repo.

| Node pack | What it's for | License |
|---|---|---|
| [ComfyUI-VoxCPM](https://github.com/wildminder/ComfyUI-VoxCPM) | Voice cloning | [Apache-2.0](https://github.com/wildminder/ComfyUI-VoxCPM/blob/main/LICENSE) |
| [ComfyUI-Whisper](https://github.com/yuvraj108c/ComfyUI-Whisper) | Automatic transcript | [CC BY-NC-SA 4.0](https://github.com/yuvraj108c/ComfyUI-Whisper/blob/master/LICENSE) (non-commercial) |
| [ComfyUI Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) | Switching between inputs, transcripts and takes | [GPL-3.0](https://github.com/ltdrdata/ComfyUI-Impact-Pack/blob/Main/LICENSE.txt) |
| [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | Turning the video groups on and off | [MIT](https://github.com/rgthree/rgthree-comfy/blob/main/LICENSE) |
| [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) | Loading a reference video | [GPL-3.0](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite/blob/main/LICENSE) |
| [ComfyUI-Unload-Model](https://github.com/SeanScripts/ComfyUI-Unload-Model) | Freeing GPU memory between stages | No license file in the repo |
| [Comfyui-audioLength](https://github.com/princepainter/Comfyui-audioLength) (formerly Comfyui-PainterAudioLength) | Measuring the voice length | No license file in the repo |

**Whisper license note:** ComfyUI-Whisper is under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), so it only allows non-commercial use. Read that license before using it for commercial work. You can skip the automatic transcription by setting **Transcript source** to **2** and typing the exact words of your trimmed reference into **Manual reference transcript**. Switching to a manual transcript doesn't remove the Whisper node from the workflow. If you want to avoid the Whisper pack entirely because of its license, remove that node and its preview from your copy and connect the manual transcript in its place.

To install by hand:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/wildminder/ComfyUI-VoxCPM
git clone https://github.com/yuvraj108c/ComfyUI-Whisper
git clone https://github.com/ltdrdata/ComfyUI-Impact-Pack
git clone https://github.com/rgthree/rgthree-comfy
git clone https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite
git clone https://github.com/SeanScripts/ComfyUI-Unload-Model
git clone https://github.com/princepainter/Comfyui-audioLength
```

If you clone by hand, also install each pack's Python requirements as described in its README.

## Models

The workflows use the int8 convrot versions of LTX 2.5 and its text encoder. Download the LTX files from [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5). You need a Hugging Face account for that repo: log in and click **Agree and Access** the first time. The files below are about 40 GB together.

| File | Put it in |
|---|---|
| [ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors) | `ComfyUI/models/diffusion_models/` |
| [gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors) | `ComfyUI/models/text_encoders/` |
| [ltx-2.5-audio-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-audio-vae-bf16.safetensors) | `ComfyUI/models/vae/` |
| [ltx-2.5-video-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-video-vae-bf16.safetensors) | `ComfyUI/models/vae/` |
| [ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) | `ComfyUI/models/latent_upscale_models/` |

If you want a video decoder that uses less memory and runs faster, there's also [ltx-2.5-video-vae-conv-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors). Put it in the same `vae` folder and select it in the **Load Models** group.

[VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) downloads itself on first use to `ComfyUI/models/tts/VoxCPM/`. Whisper small also downloads itself on first use, usually to `ComfyUI/models/stt/whisper/`.

## Speed

Times from our RTX 5090 (32 GB), making about 15.7 seconds of video at 24 fps:

| Run | Time |
|---|---|
| Audition only: generate 3 voice takes | 13 to 22 seconds |
| Landscape video render, 1344 x 768 | 93 to 96 seconds |
| Vertical video render, 768 x 1344 | 88 to 123 seconds (123 seconds was the first vertical run) |

The first run after a fresh install takes longer because the voice and Whisper models have to download.

## How to use

First, drag `workflows/Talking_character_VoxCPM2_to_LTX25_kit.json` (landscape) or `workflows/Talking_character_VoxCPM2_to_LTX25_vertical_kit.json` (vertical) onto the ComfyUI canvas.

To try the examples, make a folder `ComfyUI/input/kit_demo/` and copy `kit_demo_start_frame.jpg`, `kit_demo_start_frame_9x16.png` and `kit_demo_voice_reference.wav` into it from `example_inputs/`. Copy `kit_demo_voice_ref_clip.mp4` straight into `ComfyUI/input/`. You can also just load your own files.

1. **Free up the GPU.** Stop other apps that use the GPU, such as local chat models, before you start.
2. **Load the voice reference.** For audio, set **Reference source** to **1** and load the file in **1a. Reference voice - audio file**. For video, set **Reference source** to **2** and load the clip in **1b. Reference voice - video file**. If you use a video, leave its frame skip and frame cap at 0.
3. **Trim the reference.** In **Trim reference: start (seconds) + duration (seconds)**, enter where to start and how long to take. Five to fifteen seconds of clean speech, with no music or other people talking, works best. The default is 0 and 60 seconds.
4. **Type your script.** Write what the character should say in **Script - lines to say (voice + video prompt)**. When you switch to a different character, also change **Scene prompt (positive)** so it describes their picture.
5. **Turn the video off and audition.** Use the group bypasser labeled "Pass 1: bypass Video render. Pass 2: enable it." to bypass every group whose title starts with **Video render**, then press **Run**. You'll get three voice takes: take 1 uses seed 503, take 2 uses seed 501 and take 3 uses seed 502.
6. **Check the transcript.** Look at **Automatic reference transcript - check here**. If any words are wrong, type the exact words of the trimmed reference into **Manual reference transcript**, set **Transcript source** to **2**, and run the audition again.
7. **Pick a take.** Listen to the three players and set **Pick voice take** to 1, 2 or 3.
8. **Turn the video back on.** Enable the **Video render** groups again with the same bypasser.
9. **Load the start frame.** Put your picture in **4. Start frame - character in the scene**. Use a 16:9 picture for the landscape workflow and a 9:16 picture for the vertical one.
10. **Run.** Press **Run**. The finished video goes to `ComfyUI/output/talking_character/`, and the voice takes go to `ComfyUI/output/audio/talking_character/`.

Leave the LTX API key empty and prompt enhancement off if you want everything to stay local.

## Limitations

- We've only tested it on an RTX 5090 with 32 GB.
- The start frame is cropped from the center to fit the output size.
- If the start frame shows a big laugh or an open mouth, the first words can look less accurate.
- Whisper small sometimes mishears words.
- It's made for one speaker per clip.

The full list is in [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Using it responsibly

Only use faces and voices you have the right to use, and get permission before cloning a real person. Make it clear when a video is AI-generated.

## License

The workflows in this repo are under the [MIT License](LICENSE). The models and node packs have their own licenses:

- VoxCPM2: Apache-2.0.
- LTX 2.5: [LTX-2.x Community License](https://ltx.io/model/license). It's free for entities under $10 million in annual revenue; larger ones need a commercial license.

## Credits

Thanks to the people who made the pieces this is built from:

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI)
- LTX 2.5 by Lightricks ([LTX-2](https://github.com/Lightricks/LTX-2))
- VoxCPM2 by OpenBMB ([VoxCPM](https://github.com/OpenBMB/VoxCPM))
- Whisper by OpenAI ([whisper](https://github.com/openai/whisper))
- The authors of the node packs: wildminder, yuvraj108c, ltdrdata, rgthree, Kosinkadink, SeanScripts and princepainter

## Contact

X: [@StudioAIAtelier](https://x.com/StudioAIAtelier)

Email: studioaiatelier@gmail.com
