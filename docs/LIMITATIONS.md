# Limitations

These are the things we've noticed while testing v1.0.

## Hardware

- We've only tested both workflows on an NVIDIA RTX 5090 with 32 GB of VRAM, on Linux, with ComfyUI 0.49.2.
- We haven't tested smaller GPUs, Windows or macOS, so we can't say what the minimum requirements are.
- Close other GPU apps before running. If something else is using the GPU, the render can slow down or fail.

## Voice and transcript

- Use a clean reference with one person speaking. Music, noise or other voices in the reference can affect the clone.
- Whisper small is set to English by default and sometimes mishears words. Check the transcript and switch to **Transcript source** 2 if you need to type it yourself.
- The three takes use fixed seeds (503, 501 and 502). You can change the seed on each VoxCPM2 node to get different takes.

## Video

- The start frame is cropped from the center and scaled to 1344 x 768 or 768 x 1344. If your picture has a different shape, the edges get cut off.
- If the character's mouth is wide open in the start frame, for example during a laugh, the first words can be less accurate. A short silence before the first word helps the mouth settle.
- The video is 24 fps. LTX makes frames in counts of 1 plus a multiple of 8, so the final length can be slightly different from the voice length plus 0.3 seconds.
- We've rendered clips of up to about 16 seconds. We haven't tested much longer clips.
- The workflow is for one person speaking. It doesn't handle conversations between several characters.
- The saved default scene prompt describes the woman in the example picture. Change it when you use a different character.

## Setup

- Seven community node packs are required. If any are missing, ComfyUI shows missing-node warnings when you open the workflow.
- The LTX 2.5 download requires a Hugging Face account and accepting the model's terms.
- ComfyUI-Whisper is licensed for non-commercial use only (CC BY-NC-SA 4.0).
