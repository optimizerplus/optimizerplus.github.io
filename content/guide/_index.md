+++
title = "Best Boosteroid Settings: Browser, 4K Resolution and 120 FPS"
description = "Which browser to use for Boosteroid, how to change the resolution or get 4K, and the settings that give the sharpest image and the lowest input lag."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid runs in your browser, so your browser and a few settings decide how sharp the image is and how fast the game reacts. This guide shows the best browser, how to change the resolution, and the settings we recommend. For the settings that Boosteroid does not show, it uses [Boosteroid Optimizer Plus](/), a free and open-source script.

## Best browser for Boosteroid

**Use Google Chrome or Microsoft Edge.** Both decode AV1 and HEVC video on the graphics card. Both also support WebGPU: Optimizer Plus uses it to draw the image in a separate thread, so mouse input never stalls the video. Brave and Opera use the same engine and work too.

Firefox works, but it has no WebGPU, so the script uses WebGL2 instead. On a Mac, use Chrome or Edge too.

In every browser, keep hardware acceleration on. In the browser's System settings, turn on **Use graphics acceleration when available**.

## How to change the resolution on Boosteroid

Without a script, the Boosteroid web player picks the resolution from your screen. A 1080p screen gets 1080p at most, and ultrawide screens often get black bars.

With Optimizer Plus:

1. Install [Tampermonkey](https://www.tampermonkey.net/), then [install the script](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. On the Boosteroid dashboard, open the floating Optimizer Plus widget, pick a resolution and reload the page. In a game, you can also open the in-game menu, choose a resolution in the Optimizer Plus panel and click **Apply**.
3. A message shows the resolution you really get. If it says the stream is still at the old resolution, reload the page.

The list only shows resolutions that the Boosteroid server accepts: 16:9 and 16:10 up to 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) and 32:9 (3840×1080). **Auto** uses the native resolution of your screen.

### How to get 4K on Boosteroid

Pick **3840×2160 (4K)**. You do not need a 4K screen: on a 1080p or 1440p screen, the browser scales the 4K stream down, and the image is sharper than a 1080p stream. 4K needs a fast, stable connection and a graphics card that decodes 4K video in hardware. If the message "Video decoder overloaded" appears, choose a lower resolution or 60 FPS.

## Best settings for Boosteroid

- **120 FPS, even on a 60 Hz screen.** Choose it in the Boosteroid stream settings; the script makes it available on every screen. In our tests at 35 Mbps, 120 FPS cut the time a frame waits in the receive buffer from 12–14 ms to 4–5 ms, and a new frame arrived every 8 ms instead of every 17 ms. On a 60 Hz screen, the browser skips the frames that the screen cannot show. This is normal.
- **Codec: automatic.** The script picks AV1 when your graphics card decodes it in hardware (for example NVIDIA RTX 30 series and newer, or Intel Arc), and HEVC or H.264 otherwise. AV1 gives a sharper image at the same bitrate.
- **Bitrate: leave it to Boosteroid.** The script never forces it. If the image breaks into blocks, your connection is the limit.
- **Preset:** Competitive for shooters (the least processing), Cinematic for story games, Comfort for long sessions, Perfect Quality on a strong graphics card. The advanced filters stay off until you turn them on.
- **Performance Mode** on laptops and weak graphics cards: lighter filters and more FPS.

## How to lower input lag

- Use an Ethernet cable. On Wi-Fi, use 5 GHz and stay close to the router.
- Stop downloads, video streams and other heavy tabs while you play.
- Optimizer Plus already tunes the receive buffer, and in shooters it sends mouse moves as soon as the mouse reports them.

## Quick checklist

1. Chrome or Edge, with hardware acceleration on.
2. Boosteroid Optimizer Plus installed.
3. Resolution on Auto, or 4K for a sharper image.
4. 120 FPS.
5. Codec on automatic, bitrate left to Boosteroid.
6. An Ethernet cable.

> Boosteroid Optimizer Plus is a free fan project. It is not made by Boosteroid.
