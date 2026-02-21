---
name: rendering
description: Rendering the final demo video with Remotion CLI and FFmpeg post-processing
metadata:
  tags: render, output, mp4, ffmpeg, export
---

# Rendering

Render the composed Remotion video to a final MP4 file.

## Basic Render

```bash
npx remotion render WebDemo --output=out/demo.mp4
```

## Render with Options

```bash
npx remotion render WebDemo \
  --output=out/demo.mp4 \
  --codec=h264 \
  --crf=18 \
  --pixel-format=yuv420p \
  --audio-codec=aac \
  --audio-bitrate=192k
```

### Common Options

| Option | Default | Recommended | Description |
|--------|---------|-------------|-------------|
| `--codec` | h264 | h264 | Video codec |
| `--crf` | 18 | 16-20 | Quality (lower = better, bigger file) |
| `--pixel-format` | yuv420p | yuv420p | Compatibility with all players |
| `--audio-codec` | aac | aac | Audio codec |
| `--audio-bitrate` | 128k | 192k | Audio quality |
| `--concurrency` | 50% | 75% | CPU cores for rendering |
| `--log` | info | verbose | Log level for debugging |

## Resolution Presets

For different output targets:

```bash
# Full HD (YouTube, general purpose)
# Use 1920x1080 composition
npx remotion render WebDemo --output=out/demo-1080p.mp4

# HD (faster render, smaller file)
# Use 1280x720 composition
npx remotion render WebDemo --output=out/demo-720p.mp4 --scale=0.667

# Square (Instagram, social media)
# Requires a separate composition with 1080x1080
npx remotion render WebDemoSquare --output=out/demo-square.mp4
```

## Rendering with Props

Pass custom props at render time:

```bash
npx remotion render WebDemo \
  --output=out/demo.mp4 \
  --props='{"scenario": "path/to/scenario.json"}'
```

## FFmpeg Post-Processing

For operations after Remotion rendering:

### Add background music

```bash
bunx remotion ffmpeg \
  -i out/demo.mp4 \
  -i public/assets/bgm.mp3 \
  -filter_complex "[1:a]volume=0.15[bg];[0:a][bg]amix=inputs=2:duration=first[out]" \
  -map 0:v -map "[out]" \
  -c:v copy -c:a aac \
  out/demo-with-bgm.mp4
```

### Create GIF preview (for social sharing)

```bash
bunx remotion ffmpeg \
  -i out/demo.mp4 \
  -vf "fps=10,scale=480:-1:flags=lanczos" \
  -t 5 \
  out/preview.gif
```

### Extract thumbnail

```bash
bunx remotion ffmpeg \
  -i out/demo.mp4 \
  -ss 00:00:03 \
  -vframes 1 \
  out/thumbnail.png
```

### Compress for web

```bash
bunx remotion ffmpeg \
  -i out/demo.mp4 \
  -c:v libx264 -crf 28 -preset fast \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  out/demo-web.mp4
```

## Render Script

For automated rendering as part of the pipeline:

```typescript
// scripts/render.ts
import { bundle } from "@remotion/bundler";
import { renderMedia, selectComposition } from "@remotion/renderer";
import { join } from "path";

async function render() {
  const bundled = await bundle({
    entryPoint: join(process.cwd(), "src/index.ts"),
  });

  const composition = await selectComposition({
    serveUrl: bundled,
    id: "WebDemo",
  });

  await renderMedia({
    composition,
    serveUrl: bundled,
    codec: "h264",
    outputLocation: join(process.cwd(), "out/demo.mp4"),
    chromiumOptions: {
      enableMultiProcessOnLinux: true,
    },
  });

  console.log("Render complete: out/demo.mp4");
}

render();
```

## Full Pipeline Script

One-command script that runs the entire pipeline:

```bash
#!/bin/bash
set -e

echo "=== Web Demo Video Pipeline ==="

echo "[1/4] Recording website interactions..."
npx tsx scripts/record.ts

echo "[2/4] Copying recordings to Remotion public folder..."
cp -r recordings/* public/recordings/

echo "[3/4] Rendering video with Remotion..."
npx remotion render WebDemo --output=out/demo.mp4

echo "[4/4] Post-processing..."
# Add background music if available
if [ -f "public/assets/bgm.mp3" ]; then
  bunx remotion ffmpeg \
    -i out/demo.mp4 \
    -i public/assets/bgm.mp3 \
    -filter_complex "[1:a]volume=0.12[bg];[0:a][bg]amix=inputs=2:duration=first[out]" \
    -map 0:v -map "[out]" \
    -c:v copy -c:a aac \
    out/demo-final.mp4
  echo "Final video: out/demo-final.mp4"
else
  echo "Final video: out/demo.mp4"
fi

echo "=== Done ==="
```

## Troubleshooting

### Video not showing in Remotion preview

- Ensure `.webm` files are in the `public/` directory
- Use `staticFile("recordings/scene-01.webm")` not relative paths
- Check that the video was fully written (browser context was closed)

### Render fails with codec errors

- Use `--pixel-format=yuv420p` for maximum compatibility
- Ensure no alpha channel in the recorded videos (`.webm` can have alpha)

### Long render times

- Reduce `--concurrency` if RAM is limited
- Use `--scale=0.5` for test renders
- Pre-trim recorded clips with FFmpeg before importing

### Audio sync issues

- Ensure Playwright recording FPS matches Remotion composition FPS
- Both should typically be 30fps
- Verify action-logs.json timestamps are in milliseconds
