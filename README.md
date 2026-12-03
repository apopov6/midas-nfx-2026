<h1 align="center">Midas Nfx 2026 - Nonlinear Video Editing and Compositing on Windows 10/11</h1>

<p align="center"><i>Midas Nfx 2026 is a professional post-production suite that combines a multi-track timeline, node-based compositing, and HDR color grading in one application. It is built for editors, colorists, and finishing artists who need to take a project from rough cut to broadcast-ready master without leaving a single workspace.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Midas Nfx 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://apopov6.github.io/midas-nfx-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Midas Nfx 2026

Midas Nfx 2026 is a nonlinear video editing suite for Windows published by Midas. Unlike NLEs that bolt compositing on as an afterthought, it treats node graphs and timeline editing as two views of the same project, so a clip cut on the timeline and a composite built in the node editor stay wired to the same media. That single-project model is the main thing that separates it from the usual editor-plus-separate-compositor pairing.

The program was built for film and broadcast post-production, which means it handles footage most editors choke on: high bit-depth camera files, HDR deliveries, ProRes and DNx intermediates, and image sequences. On a working Windows machine it usually sits between a camera card offload tool and a dedicated audio or encoding application, handling the picture edit, the effects work, and the grade in one pass before handing off a finished master.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 21H2) | Windows 11 (64-bit, current release) |
| CPU | Quad-core Intel or AMD, 2.5 GHz | 8-core or higher, 3.5 GHz+ |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 12 capable, 4 GB VRAM | Discrete GPU with 8 GB+ VRAM for GPU effects |
| Storage | 20 GB free for install and cache | NVMe SSD with 100 GB+ free for media and cache |
| Display | 1920x1080 | 2560x1440 or larger, HDR-capable panel for grading |

## What It Does

* Edits multi-track video and audio on a timeline with ripple, roll, and slip trimming tools.
* Builds node-based composites where each effect, mask, and merge is a node wired into a graph.
* Grades footage in HDR with scopes, lift/gamma/gain wheels, and curve controls that read true luminance.
* Renders GPU-accelerated effects in real time on the timeline so you see the result while you edit.
* Imports and exports common post-production formats including ProRes, DNxHR, and image sequences.
* Manages media with a project bin that tracks links, relinks offline files, and proxies heavy footage.
* Exports finished sequences to broadcast masters or compressed delivery formats with configurable encoding.

## Why It's Useful

If you have ever cut a sequence in one application and then reopened it in a second program to add a title or a key, you know the pain of round-tripping. Midas Nfx 2026 removes that step by putting the node graph and the timeline in the same project, so a composite you build for one shot can be dropped onto any other clip without exporting anything.

HDR work is another place this matters. Grading HDR footage in a tool that was designed for SDR means fighting the scopes and guessing at highlights. Here the scopes and the viewer are built around high dynamic range from the start, so what you see on an HDR panel is what the broadcaster will receive.

And when a project gets large, the proxy workflow keeps the timeline responsive. You can edit against lightweight proxies and switch back to full-resolution media for the final render, which means a laptop can cut footage shot on a cinema camera without dropping frames. It is the kind of thing you notice most on a deadline.

## Getting Started

1. Download the installer from the Midas website and run it, accepting the default install path unless you have a reason to change it.
2. Launch Midas Nfx 2026 and, when the first-run dialog appears, choose your primary scratch disk under Preferences > Media Cache.
3. Create a new project with File > New Project, pick a resolution and frame rate that match your footage, and save it to a fast drive.
4. Import media with File > Import Media, select your clips, and drag the first one onto the timeline to confirm playback works.
5. Open the Color workspace, apply a basic grade to one clip, and switch to the Node workspace to verify the composite view updates. If both respond, you are ready to edit.

## Common Tasks

**Build a simple title composite.** Open the Node workspace, add a Text node and a Merge node, and wire your background clip into the merge's lower input. The title appears over the clip in the viewer as you type.

**Grade a clip for HDR delivery.** Select the clip on the timeline, open the Color workspace, and set the project color space to your delivery standard under Project Settings > Color Management. Use the HDR scopes to check highlight rolloff before exporting.

**Swap heavy footage for proxies.** Right-click the bin, choose Generate Proxies, and pick a resolution that matches your editing machine. Toggle Proxy Mode in the viewer to edit against the lighter files and switch back before the final render.

**Export a broadcast master.** Go to File > Export > Master, choose your codec and wrapper from the preset list, and set the destination folder. Confirm the frame rate and color space match the delivery spec, then press Export.

## FAQ

### Does Midas Nfx 2026 support HDR grading on an SDR monitor?
Yes, but with caveats. The viewer can tone-map HDR to an SDR display so you can still judge the image, though final approval should happen on an HDR-capable panel.

### Can I open a project made in an older version of Midas Nfx?
Projects from recent prior versions open directly. Very old project files may need to be re-saved through an intermediate version, and the import dialog will warn you if that is the case.

### What happens if my media goes offline mid-project?
The bin flags offline clips and offers a relink dialog. Point it at the new folder or drive and Midas Nfx 2026 matches files by name and checksum rather than by path.

### Does Midas Nfx 2026 use the GPU for rendering or just for preview?
Both. GPU-accelerated effects render on the timeline for preview and are also used during final export when the selected codec supports it, which shortens delivery times on supported hardware.

## Notes

Midas Nfx 2026 is a product of Midas. Windows is a trademark of Microsoft Corporation. Other product and company names mentioned here are the property of their respective owners.