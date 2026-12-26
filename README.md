# Twitter & X GIF Frame Budget Guide

When you upload an animated GIF to X (formerly Twitter), the platform re-encodes it into a looping, muted MP4 video stream. Converting that MP4 back into a portable `.gif` for WhatsApp, Slack, Notion, or slide decks involves trade-offs across **width**, **frame rate (FPS)**, and **256-color palette quantization**.

## Interactive Estimator & Live Tool

- **Interactive Frame Budget Calculator (GitHub Pages):** [Open interactive guide](https://rudy2steiner.github.io/twitter-gif-frame-budget-guide/)
- **Save X / Twitter GIFs in your browser:** [X GIF Downloader](https://www.xgifdownloader.org/) — free online tool to preview public X/Twitter post animations, convert them into real `.gif` files client-side, or download the original high-quality MP4 without an account.

## Quick Rules of Thumb

| Target Use Case | Recommended Width | Recommended FPS | Palette Colors |
| --- | --- | --- | --- |
| Chat apps (WhatsApp / Slack / Discord) | 400–480 px | 12–15 fps | 128 colors |
| Blog embeds & docs | 480–600 px | 12–15 fps | 128–256 colors |
| High-detail UI demos | Original MP4 | Native | Full 24-bit (MP4) |

## Why Real `.gif` Files Are Larger Than X's MP4

1. **No inter-frame motion compensation:** GIF relies on LZW compression per frame rather than modern video codecs (H.264/HEVC).
2. **256-color palette cap:** Dithering smooth gradients adds high-frequency pixel noise that reduces LZW compression ratios.
3. **Practical fix:** Keep reaction loops under 480 px wide and 12–15 fps, or keep the original MP4 directly via [X GIF Downloader](https://www.xgifdownloader.org/).
