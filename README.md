# web-demo-video

**Auto-generate polished website demo videos with AI.**

A Claude Code skill that records website interactions via Playwright, then composites them into professional demo videos with intros, captions, transitions, and cursor effects using Remotion.

[Korean / 한국어](./README.ko.md)

---

## What It Does

```
Your Request ──> Scenario JSON ──> Playwright Recording ──> Remotion Composition ──> MP4

 "Create a demo     3-7 scenes       Browser automation      Intro / Outro            Final
  video of our      with actions,    records each scene       Captions overlay         polished
  dashboard"        captions,        as video clips           Cursor highlights        video
                    branding                                  Transitions
```

Tell Claude to make a demo video. The skill handles the rest:

1. **Scenario Generation** - Analyzes your request and creates a structured JSON scenario with scenes, actions, and captions
2. **Playwright Recording** - Automates the website and records each scene as an individual video clip
3. **Remotion Composition** - Assembles clips with branded intro/outro, animated captions, virtual cursor, and smooth transitions
4. **MP4 Output** - Renders a production-ready video file

## Features

- **Branded Intro/Outro** - Custom title, logo, colors, gradient backgrounds
- **3 Caption Styles** - Subtitle (bottom bar), Callout (blue emphasis box), Annotation (speech bubble)
- **Virtual Cursor** - macOS-style cursor with smooth interpolation and click ripple effects
- **Scene Transitions** - Fade, slide, and wipe transitions between scenes
- **Dynamic Duration** - Automatically calculates video length from recorded clips
- **Auth Support** - Handle login-required sites via Playwright's `storageState`
- **Post-Processing** - Background music, GIF previews, thumbnails via FFmpeg

## Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [Bun](https://bun.sh/) (recommended) or npm
- [Claude Code](https://claude.ai/claude-code) CLI

## Installation

### As a Claude Code Skill

Copy the skill folder to your Claude Code skills directory:

```bash
# Global installation
cp -r web-demo-video ~/.claude/skills/

# Project-level installation
cp -r web-demo-video .claude/skills/
```

### Manual Setup (for development)

```bash
git clone https://github.com/anthropics/web-demo-video.git
cd web-demo-video
```

## Usage

### With Claude Code

Simply ask Claude:

```
/web-demo-video https://your-website.com
```

Or describe what you want:

```
Create a demo video of GitHub's trending page showing how to browse
trending repositories and filter by language.
```

Claude will:
1. Generate a scenario JSON from your request
2. Set up a Remotion project
3. Record the website with Playwright
4. Compose and render the final video

### Manual Pipeline

```bash
# 1. Initialize a Remotion project
npx create-video@latest my-demo
cd my-demo && npm install playwright
npx playwright install chromium

# 2. Create your scenario at public/scenario.json
# (see examples/example-scenario.json)

# 3. Record scenes
npx tsx scripts/record-scenes.ts

# 4. Convert WebM to MP4
bunx remotion ffmpeg -i public/recordings/scene-01.webm \
  -c:v libx264 -c:a aac public/recordings/scene-01.mp4

# 5. Preview
npm run dev

# 6. Render
npx remotion render WebDemo --output=out/demo.mp4
```

## Scenario Structure

The scenario JSON defines your entire video. See [examples/example-scenario.json](./examples/example-scenario.json) for a complete example.

```json
{
  "version": "1.0",
  "video": { "width": 1920, "height": 1080, "fps": 30 },
  "branding": {
    "title": "Product Demo",
    "primaryColor": "#3B82F6",
    "fontFamily": "Inter"
  },
  "intro": { "durationSeconds": 3, "animation": "fade" },
  "outro": { "durationSeconds": 3, "ctaText": "Try it now" },
  "transition": { "type": "fade", "durationFrames": 15 },
  "scenes": [
    {
      "id": "scene-01",
      "title": "Landing Page",
      "actions": [
        { "type": "goto", "url": "https://example.com" },
        { "type": "wait", "ms": 1500 },
        { "type": "click", "selector": ".cta-button" }
      ],
      "captionText": "Welcome to our platform.",
      "captionStyle": "subtitle"
    }
  ]
}
```

### Available Actions

| Action | Description | Example |
|--------|-------------|---------|
| `goto` | Navigate to URL | `{ "type": "goto", "url": "https://..." }` |
| `click` | Click an element | `{ "type": "click", "selector": ".btn" }` |
| `fill` | Type into an input | `{ "type": "fill", "selector": "input", "value": "hello" }` |
| `scroll` | Scroll the page | `{ "type": "scroll", "direction": "down", "amount": 300 }` |
| `hover` | Hover over element | `{ "type": "hover", "selector": ".menu" }` |
| `wait` | Pause recording | `{ "type": "wait", "ms": 1000 }` |
| `screenshot` | Take a screenshot | `{ "type": "screenshot", "name": "result" }` |

### Caption Styles

| Style | Look | Best For |
|-------|------|----------|
| `subtitle` | Black semi-transparent bar | General narration |
| `callout` | Blue emphasis box with slide animation | Key features |
| `annotation` | White bubble with border | Detailed explanations |

## Architecture

```
web-demo-video/
├── SKILL.md                    # Skill definition (entry point)
├── scenario-schema.md          # JSON schema & type definitions
├── playwright-recording.md     # Recording implementation guide
├── remotion-composition.md     # Video composition components
├── captions-overlay.md         # Caption system (3 styles)
├── cursor-highlight.md         # Virtual cursor & click effects
├── rendering.md                # Render options & post-processing
├── examples/
│   └── example-scenario.json   # Ready-to-use example
├── LICENSE
└── README.md
```

### Generated Project Structure

When the skill runs, it creates a Remotion project:

```
project/
├── src/
│   ├── Root.tsx                # Composition definition
│   ├── WebDemo/
│   │   ├── index.tsx           # Main composition (TransitionSeries)
│   │   ├── Intro.tsx           # Branded intro scene
│   │   ├── SceneClip.tsx       # Video + caption + cursor layers
│   │   ├── Outro.tsx           # CTA outro scene
│   │   ├── CaptionOverlay.tsx  # Animated captions
│   │   └── CursorHighlight.tsx # Virtual cursor with ripple
│   └── types.ts                # TypeScript definitions
├── scripts/
│   └── record-scenes.ts        # Playwright recording script
├── public/
│   ├── recordings/             # Recorded clips (generated)
│   └── scenario.json           # Video scenario
└── out/
    └── demo.mp4                # Final output
```

## Customization

### Branding

Control intro/outro appearance through the scenario:

```json
{
  "branding": {
    "title": "Your Product",
    "subtitle": "Tagline here",
    "logoPath": "assets/logo.png",
    "primaryColor": "#FF6B00",
    "secondaryColor": "#1A1A2E",
    "fontFamily": "Poppins",
    "companyName": "Your Company"
  }
}
```

### Transitions

```json
{ "type": "fade", "durationFrames": 15 }
{ "type": "slide", "durationFrames": 20, "direction": "from-right" }
{ "type": "wipe", "durationFrames": 20, "direction": "from-left" }
```

### Post-Processing

After rendering, use FFmpeg for additional processing:

```bash
# Add background music
bunx remotion ffmpeg -i out/demo.mp4 -i bgm.mp3 \
  -filter_complex "[1:a]volume=0.15[bg];[0:a][bg]amix=inputs=2:duration=first[out]" \
  -map 0:v -map "[out]" -c:v copy -c:a aac out/demo-with-bgm.mp4

# Create GIF preview
bunx remotion ffmpeg -i out/demo.mp4 \
  -vf "fps=10,scale=480:-1" -t 5 out/preview.gif

# Extract thumbnail
bunx remotion ffmpeg -i out/demo.mp4 -ss 3 -vframes 1 out/thumbnail.png
```

## Technical Notes

- All animations use `useCurrentFrame()` + `interpolate()` — CSS animations are **not** used (Remotion best practice)
- Each scene records in a separate Playwright BrowserContext for clip isolation
- Cursor positions are tracked during recording and saved as `cursor-data.json` for overlay rendering
- Video duration is dynamically calculated via `calculateMetadata` from actual clip lengths

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## License

[MIT](./LICENSE)
