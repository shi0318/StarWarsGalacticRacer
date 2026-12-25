---
title: "Galactic Racer Console Performance: 60 FPS on Every Platform, and What Series S Gives Up"
description: "Digital Foundry found a stable 60 FPS on PS5, PS5 Pro, Xbox Series X and Series S. Compare internal resolutions, TSR, Lumen and pre-baked lighting."
category: "tips"
status: "official"
order: 1
datePublished: "2026-12-25"
updatedAt: "2026-12-25"
cover: "/images/guide/night-stadium.webp"
preRelease: false
sources:
  - status: official
    sourceUrl: "https://zh.vgtimes.com/news/170263-star-wars-galactic-racer-holds-60-fps-across-consoles-digital-foundry-finds.html"
    sourceDate: "2026-10"
    lastChecked: "2026-12-25"
    note: "Digital Foundry console performance analysis: 60 FPS across PS5, PS5 Pro, Xbox Series X and Series S; ~1296p on PS5/XSX, ~1728p on PS5 Pro with TSR, ~864p on Series S."
  - status: official
    sourceUrl: "https://www.163.com/dy/article/LD39CFHQ052681DU.html"
    sourceDate: "2026-10"
    lastChecked: "2026-12-25"
    note: "Fuse Games developer interview on Unreal Engine 5 optimisations: Nanite, selective hardware Lumen, TSR, pre-baked GI on Series S, physics decoupled from frame rate."
  - status: official
    sourceUrl: "https://www.gamersky.com/news/202612/2278434.shtml"
    sourceDate: "2026-12-23"
    lastChecked: "2026-12-25"
    note: "Digital Foundry 2026 visuals awards: Galactic Racer received an honorable mention and was noted for stable 60 FPS across platforms."
---

**Star Wars: Galactic Racer holds a stable 60 FPS on all four consoles, including Xbox Series S.** Digital Foundry's technical analysis reports a single graphics mode on each machine, with resolution and lighting scaled to keep the frame rate locked rather than offering a quality-versus-performance toggle. On December 23, 2026, Digital Foundry also named the game an honorable mention in its 2026 visual awards, again citing stable 60 FPS and Unreal Engine 5 work. This page owns one question: which console gives you which image, and what does Series S actually lose? It is a performance comparison, not a PC settings guide — see [keyboard preset driving practice](/keyboard-preset-driving-practice/) and [camera comfort settings](/tips/camera-comfort-settings/) for input and comfort.

<figure><img src="/images/guide/night-stadium.webp" alt="Night stadium race in Star Wars: Galactic Racer" width="1600" height="900" loading="lazy" decoding="async" /></figure>

Official Steam screenshot used as visual context for the console comparison. It is not a console performance capture or a settings screen.

## Console-by-console breakdown

| Console | Internal resolution | Upscaling | Global illumination | Frame-rate result |
| --- | --- | --- | --- | --- |
| PS5 | ~1296p | Unreal TSR | Hardware-accelerated Lumen on larger objects | Stable 60 FPS |
| PS5 Pro | ~1728p | TSR (not PSSR) | Hardware-accelerated Lumen on larger objects | Stable 60 FPS, sharper in motion |
| Xbox Series X | ~1296p | Unreal TSR | Hardware-accelerated Lumen on larger objects | Matches base PS5, stable 60 FPS |
| Xbox Series S | ~864–865p | Unreal TSR | Pre-baked lighting instead of hardware Lumen | Stable 60 FPS, reduced foliage and detail |

Those numbers come from Digital Foundry's console analysis (P-class hands-on technical reporting), not from a publisher spec sheet. Minor differences between ~864p and ~865p in different reports are rounding, not a meaningful visual change.

## What Fuse did to keep 60 FPS

In a developer interview, Fuse explained the trade-offs behind that result. The team used Unreal Engine 5's Nanite virtualised geometry while limiting translucent materials on vehicles to keep Nanite efficient. Hardware-accelerated Lumen was applied selectively to larger objects rather than every element in the scene, because lighting everything kept the consoles below 60 FPS. Upscaling uses Unreal's TSR rather than FSR, chosen for high-speed motion clarity.

For Xbox Series S, Fuse dropped hardware Lumen in favour of pre-baked global illumination and reduced foliage density. The developers also state that the physics simulation is decoupled from frame rate, so a PC below 60 FPS does not corrupt physics behaviour — though that is a PC-side statement, not a console mode.

## Which console should you choose?

This is editorial guidance (E) based on the documented technical differences.

- **PS5 Pro** gives the sharpest console image in Digital Foundry's reporting (~1728p with TSR), with the same 60 FPS target.
- **PS5 and Xbox Series X** are effectively tied on performance and image quality (~1296p, 60 FPS). Pick by your existing library, friends list and price rather than by a frame-rate claim.
- **Xbox Series S** keeps the 60 FPS target at a lower internal resolution with pre-baked GI and sparser foliage. The difference is most visible in some environmental lighting and vegetation scenes; it is a deliberate trade to protect responsiveness in a fast racer.
- **Do not expect a quality/performance mode switch** from the cited analysis: it describes a single graphics mode on the consoles. Check the live console settings if a later patch changes that.

## Boundaries and FAQ

No source here publishes a PC frame-rate target for specific hardware, a patch that changes console modes, or input-latency measurements in milliseconds. The December 23 Digital Foundry visual honourable mention is an editorial award, not a performance guarantee for every track or a promise about future updates.

- **Does Series S drop below 60 FPS?** Digital Foundry found a stable 60 FPS across all four consoles, with reduced resolution and lighting on Series S.
- **Does PS5 Pro use PSSR?** No — the cited analysis says PS5 Pro uses TSR at around 1728p.
- **What does Series S lose?** Resolution (~864–865p), hardware Lumen global illumination (replaced with pre-baked lighting) and some environment detail such as foliage density.
- **Does a lower frame rate break physics on PC?** Fuse says physics is decoupled from frame rate. That is a PC design statement, not a console setting.
- **Where do I find input and camera help?** Use [keyboard preset driving practice](/keyboard-preset-driving-practice/) and [camera comfort settings](/tips/camera-comfort-settings/).
