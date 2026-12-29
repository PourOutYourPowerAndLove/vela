<div align="center">

<img src="docs/banner.png" alt="Vela: FSR 4, Frame Generation and AI Upscaling on your Snapdragon handheld's Hexagon NPU" width="100%">

<br>

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![Release](https://img.shields.io/github/v/release/zrprod9-cmyk/vela?color=2ea043)](../../releases/latest)

<a href="https://buymeacoffee.com/zrprod9"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-zrprod9-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>

[Image Quality](#games-with-built-in-upscalers) · [FrameGen](#npu-frame-generation) · [Games Without Upscalers](#games-without-built-in-upscalers) · [FPS & Battery](#performance-and-battery-life) · [Install](#install) · [Supported Devices](#supported-devices) · [FAQ](#faq)

</div>

**Vela** is an open-source set of Vulkan layers and a daemon that provides **Upscaling** and **Frame Generation** for **Qualcomm Snapdragon SoCs on Linux & Android** utilizing the Hexagon NPU.
Windows is not officially supported. This README.MD is very TODO.

---

## Supported SoCs
Below is a current list of Supported and Working SoCs as well as the current working state when using with Vela. Listed with them
is the recommended cDSP firmware versions, fastrpc shell, and hexagon DSP runtime libraries and binaries needed.
Assume unlisted SoCs are unsupported.

| SoC Name | Working? | fastrpc | cDSP version | Hexagon Version | NPU TOPS | GPU |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| **Snapdragon 7 Gen 4** | `Yes` | 'latest' | `?` | `Gen 3 v73` | `24TOPS' | Adreno 722 |
| **Snapdragon 8 Gen 1** | `Yes` | 'latest' | `?` | `Gen 1 v69` | `32TOPS' | Adreno 730 |
| **Snapdragon 8 Gen 2** | `Yes` | 'latest' | `?` | `Gen 2 v73` | `40TOPS' | Adreno 740 |
| **Snapdragon 8 Gen 3** | `Yes` | 'latest' | `?` | `Gen 3 v75` | `50TOPS' | Adreno 750 |
| **Snapdragon 8 Elite** | `Yes` | 'latest' | `?` | `Gen 4 v79` | `75TOPS' | Adreno 830 |
| **Snapdragon 8 Gen 5** | `Yes` | 'latest' | `?` | `Gen 5 v81` | `80TOPS' | Adreno 829 |
| **Snapdragon 8 Elite Gen 5** | `Yes` | 'latest' | `?` | `Gen 5 v81` | `80TOPS' | Adreno 840 |
| **Snapdragon 8 Elite Gen 6** | `Yes` | 'latest' | `?` | `Gen 6 v83?` | `120TOPS?' | Adreno 845 |
| **Snapdragon 8 Elite Extreme Gen 6** | `Yes` | 'latest' | `?` | `Gen 6 v83?` | `120TOPS?' | Adreno 850 |
| **Snapdragon X1 Elite** | `Yes` | 'latest' | `?` | `Gen 4 v79` | `45TOPS' | Adreno X1 series |
| **Snapdragon X2 Plus/Elite Platform** | `Yes` | 'latest' | `?` | `Gen 5 v81` | `80TOPS' | Adreno X2 series |

---

## Performance and Battery Life
Measured on an X2 Elite, the NPU will ever consume at most 5W when pushed hard running CuNNy8x32 using relatively high-resolution(1440x900->2880x1800) frames at uncapped framerates.
On average, with CuNNy4x32 and the same resolution at uncapped framerates, that drops to 2.2W. QuickSRNet alone might drop this even further since it runs faster.

On its own, the NPU being active will increase power consumption if the GPU and CPU is working as hard as it did with the NPU being inactive and the Vela layer off.
The first thing you can and should do to improve power consumption if you haven't already is cap the framerate at your refresh rate. The GPU does not have to work any harder than it should for frames
that won't be displayed.

The second thing you should do is further more cap the GPU clocks just to where it can maintain the framerate consistently and continue delivering stable frame-times, that way when the GPU does do work, it draws substantially less power
doing so and doesn't ramp up the voltage rails. 
This is important as Adreno GPUs on the MSM kernel driver, i.e. on Linux, use a simple on-demand power governor to regulate the GPU clocks. When the GPU gets pushed with 3D workloads, the kernel driver will ramp clocks up to the maximum and hold them there.
This is nice for consistent frametimes, but keeping them at max clocks reduces battery life. Force the clocks at just what you need, say on an Adreno 830(8 Elite) the clocks boost to 1.1GHz on load, but the game with the given framerate cap can run just as well when clocks are capped to 0.650Hz or 650MHz. 

Combine these two things on top of using Vela, and you get massive power-savings in return with very little drawback if configured properly. The image quality is very very close native if not indiscernible in best cases while games perform substantially better.

If input-lag ever becomes an issue for whatever reason, I suggest to try enabling Mesa's built-in anti-lag layer, or using https://github.com/Korthos-Software/low_latency_layer. The latter is a drop-in low-latency layer that provides extensions
as well as Nvidia GPU spoofing to allow you to use Nvidia Reflex/AMD Anti-Lag supplied by games, with the layer taking over and helping you out with an input latency reduction.

---

## Key Features
TODO

---

## Upscaling Models

| Model | Best For | Description | Notes |
| :--- | :--- | :--- | :--- |
| **Off** | Playing games at Native resolution, untouched by neural upscaling | Native Resolution | Run Vela without the layer |
| **QuickSRNet(qsr)** | For everything | QuickSRNet is an absolute demon at upscaling and retaining original details across the image. It provides the sharpest image yet and is the fastest NPU model on top of that. The downside is that unlike with CuNNy, it doesn't spend time reconstructing objects for the high-resolution output, pretty much focusing on replacing edging. 2x Upscaling for a lot of games looks very identical to Native, while 3x doesn't look half bad either while still retaining a lot of detail. | QuickSRNet-Medium are what most of the graphs use. QSR-small may be offered for smaller resolutions for use with weaker SoCs. |
| **CuNNy** |  Fighting Games, Handhelds, Cel-Shaded games | Model trained originally on upscaling anime and cartoons excels as reconstructing objects in the foreground. Really good at reconstructing objects in the foreground to very close to native-counterparts with smooth contours. Tends to blend and smear together smaller tinier details as they go off into the distance, though it is subtle and for smaller displays like on handhelds, this effect might not even be noticeable | Cunny4x32 by default, Cunny8x32 enables a substantially more expensive model that further enhances image reconstruction quality |
| **Super-Efficient Super Resolution(sesr)** | Un(der)explored alternative to QuickSRNet | I need to rebuild and tune the sesr graphs the same way I did to qsr to see how it stands out | Slightly heavier runtime cost than qsr, but SESR-xl should theoretically provide better quality if qsr-medium is not enough for even marginally higher runtime cost than sesr itself. |


---

## Install
EXTREMELY TODO HERE SON
> [!TIP]
> 
### 1. Install the Vela Plugin
- Install or update Vela from **DeckyHub / Armada Store** when available, or:
  1. Download `vela-<version>.zip` from the [latest release](../../releases/latest).
  2. In Decky: gear icon -> **Developer** (turn Developer Mode on) -> **Install Plugin from ZIP File** -> pick the zip.
  3. Open Quick Access -> **Vela**.

### 2. Use the install script for Vela
- **On latest armadaOS:** open Quick Access -> **Vela** -> **System** -> press **Install NPU** (one click, no sudo password required).
- **Or via Konsole** (Desktop mode, with no game running):

```sh
curl -fsSL https://github.com/zrprod9-cmyk/vela/releases/latest/download/install-vela-npu.sh | sh
```

*(On older armadaOS builds before rootless NPU support, run the same command with `| sudo sh`. Full details and uninstall steps are in [npu/README.md](npu/README.md).)*

<details>
<summary><b>How to use, update, and uninstall</b></summary>

- **Quick start:** select a game in Steam -> open Quick Access -> **Vela** -> pick **FSR 4** / **FSR 4 Fast** (or **Universal NPU** for games without DLSS/FSR/XeSS). Restart the game once after enabling Vela for the first time; after that, settings switch live while playing.
- **FrameGen tip:** turn off external FPS limiters (like MangoHud / Aparejo FPS lock) when using FrameGen, and use Vela's built-in **Base FPS Cap** or **Target FPS** instead.
- **Update:** Vela checks for updates in the **System** tab and installs both plugin and NPU updates in one click.
- **Remove cleanly:** set your games to **Off** in Vela (your game files are never modified on disk), then uninstall Vela from Decky.

</details>

---

## How It Works

TODO

---

## FAQ & Troubleshooting

<details>
<summary><b>Why run upscaling and frame generation on the NPU, and not on the GPU as before?</b></summary>

Running modern upscalers and frame-generation handheld GPU steals GPU time from the game itself. The GPU becomes occupied with having to run, typically a shader, or compute kernels to generate fake frames and supersampled frames while also having to render the game itself. Modern Snapdragon SoCs include a dedicated Hexagon™️ NPU designed to accelerate neural networks. So the solution is to delegate upscaling and frame generation to the NPU and run that in parallel with the GPU as it renders the game, giving you better performance and image quality as an end result.
</details>

<details>
<summary><b>Does Vela work with games that have anti-cheat?</b></summary>
  
Currently, Vela(as in this downstream fork right now) does not use any hooks into the game or tamper with the binaries. It interjects game frames via a Vulkan layer, like mangohud, VkBasalt, lsfg-vk, etc.
  
</details>

<details>
<summary><b>Why shouldn't I use an external FPS limiter with FrameGen?</b></summary>

External limiters like MangoHud or Aparejo cap the final framerate *after* FrameGen, which cuts the game's base framerate in half and disrupts frame pacing. Use Vela's built-in **Base FPS Cap** or **Target FPS** setting (or the game's own FPS cap) instead.

</details>

<details>
<summary><b>How do I report a bug?</b></summary>

TODO, this is changing as well

</details>

<details>
<summary><b>Privacy</b></summary>

Once a day Vela can check GitHub for a newer release (sending only its version number; you can disable this in Settings). Nothing else is ever sent automatically. Problem reports are only created and uploaded when you press **Send**, with personal details (usernames, device names, addresses, and passwords) stripped out and every file shown for review beforehand.
</details>

---

## Open Source, Credits & Support

Vela is open source under **GPL-3.0** (`plugin/`, `fork/`, `provider/`, `npu-layer/`, `npu/`). See [LICENSING.md](LICENSING.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for third-party licenses.

- **funnyplanter/CuNNy** (LGPL-3.0) and **RIFE** pretrained open-source models
- **Qualcomm** (Snapdragon,QuickSRNet, AI Engine Direct runtime)
- **ARM** (Super-Efficient Super Resolution)
- **armadaOS** developers and **Decky Loader**
- **Igalia Developers and Contractors** who worked to make the Freedreno and Turnip good
- **Mesa developers and Contributors**  who also worked daily to provide the entire Mesa driver suite
- **Valve** for their heavy investment and involvement of bringing gaming to Linux and funding various related ecosystems
- **FEX** for making gaming on ARM64 Linux a reality
- zrprod9/zabsik, the original creator of Vela. [buy him a coffee](https://buymeacoffee.com/zrprod9) ☕



<sub>Vela is an independent community project. FSR is a trademark of AMD, Snapdragon and Hexagon are trademarks of Qualcomm, and DLSS is a trademark of NVIDIA. Vela is not affiliated with or endorsed by them.</sub>
