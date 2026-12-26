# DXVK-Sarek for Terakan

This branch adds 8 changes to DXVK-Sarek for [Terakan](https://github.com/zhzh2001/mesa-terakan-ai-remake), an experimental Vulkan driver for AMD TeraScale 2 cards.
It starts at `f5e8c7a`, which is `ac58f8d` of DXVK-Sarek and one change of the Terakan remake by Shipa Snake. All results come from one Radeon HD 5850.

To use it, follow the [quickstart](https://github.com/zhzh2001/mesa-terakan-ai-remake/blob/hd5850/docs/terakan/QUICKSTART.md) of the driver.

For any other card or driver, use the original [DXVK-Sarek](https://github.com/pythonlover02/dxvk-sarek). Do not send reports about this branch to its developers.

## Changes

The numbers are the same as in the [list of the driver changes](https://github.com/zhzh2001/mesa-terakan-ai-remake/blob/hd5850/docs/terakan/CHANGES.md).

| No. | Commit | Change | Effect | Written by |
|---|---|---|---|---|
| 0010 | `e27c9e16aa` | Find the second blend output correctly | The fog of Heaven and Valley is correct | Gemini 4 Neon |
| 0011 | `6a08785b8b` | Do internal copies without a geometry shader | Unity games start | Gemini 4 Neon |
| 0012 | `c4f44d332d` | Ignore an impossible window size | A Plague Tale starts | Gemini 4 Neon |
| 0018 | `344bcd104d` | Remove clip distance code if no clip plane is on | Heaven D3D9, `0015` to `0018` together: 23.9 to 67.1 fps | Gemini 4 Neon |
| 0033 | `5055632bae` | Keep render targets in VRAM above the 80% limit | WolfQuest AE at a high preset: 2.7 to 13.7 fps | Gemini 4 Neon |
| 0055 | `2764e4552f` | Keep buffers in VRAM, and use 4 MB chunks on cards with 1 GB or less | Palworld: moved data 8000 to 400 MB per run, p99 frame time 132 to 110 ms | Claude Opus 5.6 |
| 0077 | `49219132b9` | Do not limit textures in VRAM on cards with 1 GB or less | WolfQuest AE, together with `0076` and `0078`: 36.1 to 41.1 fps on the meadow route, about 31 to 37 fps on the road route | Claude Opus 5.6 |
| 0078 | `d548074be7` | Do not check pixel shader outputs for NaN on Terakan | Pixel shaders of Epistory 3% and of Heaven 2% faster, no changed pixels | Claude Opus 5.6 |
| 0089 | `d0c5f3e445` | Limit the heap of the VRAM that the CPU can reach | Shadow of the Tomb Raider: 13.7 to 20.0 fps. `0077` had removed this limit | Claude Opus 5.6 |

Some effects come from several changes together, also from changes of the driver.

## AI usage

AI coding agents wrote all of these changes and this page. The last column names the model. The owner has not reviewed the code in detail and does not plan to do so.
The commits up to 0018 have no mark in their message, because they were public before this page existed.
