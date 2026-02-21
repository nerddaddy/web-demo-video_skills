---
name: remotion-composition
description: Remotion 합성 구조 및 컴포넌트 설계 가이드
metadata:
  tags: remotion, composition, video, react, component
---

# Remotion 합성 구조

## Root.tsx - Composition 정의

```tsx
// src/Root.tsx
import { Composition } from "remotion";
import { WebDemo } from "./WebDemo";
import { calculateWebDemoMetadata } from "./WebDemo/metadata";
import type { WebDemoProps } from "./types";

export const RemotionRoot = () => {
  return (
    <Composition
      id="WebDemo"
      component={WebDemo}
      durationInFrames={300} // calculateMetadata가 덮어씀
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{
        scenarioPath: "scenario.json",
      } satisfies WebDemoProps}
      calculateMetadata={calculateWebDemoMetadata}
    />
  );
};
```

## 메인 합성 컴포넌트

```tsx
// src/WebDemo/index.tsx
import { AbsoluteFill, staticFile, useVideoConfig } from "remotion";
import { TransitionSeries, linearTiming } from "@remotion/transitions";
import { fade } from "@remotion/transitions/fade";
import { slide } from "@remotion/transitions/slide";
import { Intro } from "./Intro";
import { SceneClip } from "./SceneClip";
import { Outro } from "./Outro";
import type { Scenario, TransitionConfig } from "../types";

type Props = {
  scenario: Scenario;
  sceneDurations: number[]; // calculateMetadata에서 계산
};

const getTransitionPresentation = (config: TransitionConfig) => {
  switch (config.type) {
    case "slide":
      return slide({ direction: config.direction ?? "from-right" });
    case "wipe":
      return slide({ direction: config.direction ?? "from-left" });
    case "fade":
    default:
      return fade();
  }
};

export const WebDemo: React.FC<Props> = ({ scenario, sceneDurations }) => {
  const { fps } = useVideoConfig();
  const { branding, intro, outro, transition, scenes } = scenario;

  const introDuration = intro.durationSeconds * fps;
  const outroDuration = outro.durationSeconds * fps;
  const transitionDuration = transition.durationFrames;

  const presentation = getTransitionPresentation(transition);
  const timing = linearTiming({ durationInFrames: transitionDuration });

  return (
    <AbsoluteFill style={{ backgroundColor: branding.secondaryColor ?? "#000" }}>
      <TransitionSeries>
        {/* 인트로 */}
        <TransitionSeries.Sequence durationInFrames={introDuration}>
          <Intro branding={branding} config={intro} />
        </TransitionSeries.Sequence>

        <TransitionSeries.Transition presentation={presentation} timing={timing} />

        {/* 각 Scene 클립 */}
        {scenes.map((scene, index) => (
          <>
            <TransitionSeries.Sequence
              key={scene.id}
              durationInFrames={Math.ceil(sceneDurations[index])}
            >
              <SceneClip
                scene={scene}
                videoSrc={staticFile(`recordings/${scene.id}.mp4`)}
              />
            </TransitionSeries.Sequence>

            {/* 마지막 scene 이후에도 트랜지션 추가 (아웃트로로 연결) */}
            <TransitionSeries.Transition
              presentation={presentation}
              timing={timing}
            />
          </>
        ))}

        {/* 아웃트로 */}
        <TransitionSeries.Sequence durationInFrames={outroDuration}>
          <Outro branding={branding} config={outro} />
        </TransitionSeries.Sequence>
      </TransitionSeries>
    </AbsoluteFill>
  );
};
```

## calculateMetadata - 동적 길이 계산

```tsx
// src/WebDemo/metadata.ts
import { CalculateMetadataFunction, staticFile } from "remotion";
import { getVideoMetadata } from "@remotion/media/video-metadata";
import type { WebDemoProps, Scenario } from "../types";

const FPS = 30;

export const calculateWebDemoMetadata: CalculateMetadataFunction<
  WebDemoProps
> = async ({ props }) => {
  // 시나리오 로드
  const response = await fetch(staticFile(props.scenarioPath));
  const scenario: Scenario = await response.json();

  // 각 녹화 클립의 길이 측정
  const sceneDurations: number[] = [];
  for (const scene of scenario.scenes) {
    try {
      const metadata = await getVideoMetadata(
        staticFile(`recordings/${scene.id}.mp4`)
      );
      sceneDurations.push(metadata.durationInSeconds * FPS);
    } catch {
      // 녹화 파일이 없으면 기본 3초
      sceneDurations.push(3 * FPS);
    }
  }

  const introDuration = scenario.intro.durationSeconds * FPS;
  const outroDuration = scenario.outro.durationSeconds * FPS;
  const transitionsTotal =
    scenario.transition.durationFrames * (scenario.scenes.length + 1);

  const totalDuration = Math.ceil(
    introDuration +
    sceneDurations.reduce((sum, d) => sum + d, 0) +
    outroDuration -
    transitionsTotal
  );

  return {
    durationInFrames: totalDuration,
    fps: scenario.video.fps,
    width: scenario.video.width,
    height: scenario.video.height,
    props: {
      ...props,
      scenario,
      sceneDurations,
    },
  };
};
```

## Intro 컴포넌트

```tsx
// src/WebDemo/Intro.tsx
import {
  AbsoluteFill,
  useCurrentFrame,
  useVideoConfig,
  interpolate,
  staticFile,
  Img,
} from "remotion";
import type { Branding, IntroConfig } from "../types";

type Props = {
  branding: Branding;
  config: IntroConfig;
};

export const Intro: React.FC<Props> = ({ branding, config }) => {
  const frame = useCurrentFrame();
  const { fps, width, height } = useVideoConfig();

  const fadeIn = interpolate(frame, [0, fps * 0.5], [0, 1], {
    extrapolateRight: "clamp",
  });

  const slideUp = interpolate(frame, [fps * 0.3, fps * 0.8], [30, 0], {
    extrapolateRight: "clamp",
    extrapolateLeft: "clamp",
  });

  const bgGradient =
    config.backgroundStyle === "gradient"
      ? `linear-gradient(135deg, ${branding.primaryColor}, ${branding.secondaryColor ?? "#1a1a2e"})`
      : branding.primaryColor;

  return (
    <AbsoluteFill
      style={{
        background: bgGradient,
        justifyContent: "center",
        alignItems: "center",
        fontFamily: branding.fontFamily ?? "Inter, sans-serif",
      }}
    >
      {config.showLogo && branding.logoPath && (
        <Img
          src={staticFile(branding.logoPath)}
          style={{
            width: 120,
            height: 120,
            marginBottom: 30,
            opacity: fadeIn,
          }}
        />
      )}

      <div
        style={{
          opacity: fadeIn,
          transform: `translateY(${slideUp}px)`,
          textAlign: "center",
        }}
      >
        <h1
          style={{
            fontSize: 72,
            fontWeight: 800,
            color: "#ffffff",
            margin: 0,
            letterSpacing: -1,
          }}
        >
          {branding.title}
        </h1>

        {branding.subtitle && (
          <p
            style={{
              fontSize: 32,
              color: "rgba(255, 255, 255, 0.8)",
              marginTop: 16,
            }}
          >
            {branding.subtitle}
          </p>
        )}
      </div>

      {branding.companyName && (
        <p
          style={{
            position: "absolute",
            bottom: 40,
            fontSize: 18,
            color: "rgba(255, 255, 255, 0.5)",
            opacity: fadeIn,
          }}
        >
          {branding.companyName}
        </p>
      )}
    </AbsoluteFill>
  );
};
```

## SceneClip 컴포넌트

```tsx
// src/WebDemo/SceneClip.tsx
import { AbsoluteFill } from "remotion";
import { Video } from "@remotion/media";
import { CaptionOverlay } from "./CaptionOverlay";
import { CursorHighlight } from "./CursorHighlight";
import type { Scene } from "../types";

type Props = {
  scene: Scene;
  videoSrc: string;
};

export const SceneClip: React.FC<Props> = ({ scene, videoSrc }) => {
  return (
    <AbsoluteFill>
      {/* 녹화 영상 */}
      <Video src={videoSrc} muted style={{ width: "100%", height: "100%" }} />

      {/* 커서 하이라이트 오버레이 */}
      {scene.highlightClicks !== false && (
        <CursorHighlight sceneId={scene.id} />
      )}

      {/* 자막 오버레이 */}
      <CaptionOverlay
        text={scene.captionText}
        position={scene.captionPosition ?? "bottom"}
        style={scene.captionStyle ?? "subtitle"}
      />
    </AbsoluteFill>
  );
};
```

## Outro 컴포넌트

```tsx
// src/WebDemo/Outro.tsx
import {
  AbsoluteFill,
  useCurrentFrame,
  useVideoConfig,
  interpolate,
} from "remotion";
import type { Branding, OutroConfig } from "../types";

type Props = {
  branding: Branding;
  config: OutroConfig;
};

export const Outro: React.FC<Props> = ({ branding, config }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const fadeIn = interpolate(frame, [0, fps * 0.5], [0, 1], {
    extrapolateRight: "clamp",
  });

  return (
    <AbsoluteFill
      style={{
        background: `linear-gradient(135deg, ${branding.primaryColor}, ${branding.secondaryColor ?? "#1a1a2e"})`,
        justifyContent: "center",
        alignItems: "center",
        fontFamily: branding.fontFamily ?? "Inter, sans-serif",
      }}
    >
      <div style={{ opacity: fadeIn, textAlign: "center" }}>
        {config.ctaText && (
          <h2
            style={{
              fontSize: 56,
              fontWeight: 700,
              color: "#ffffff",
              margin: 0,
            }}
          >
            {config.ctaText}
          </h2>
        )}

        {config.ctaUrl && (
          <p
            style={{
              fontSize: 28,
              color: "rgba(255, 255, 255, 0.7)",
              marginTop: 20,
            }}
          >
            {config.ctaUrl}
          </p>
        )}

        <p
          style={{
            position: "absolute",
            bottom: 40,
            left: 0,
            right: 0,
            fontSize: 18,
            color: "rgba(255, 255, 255, 0.4)",
            textAlign: "center",
          }}
        >
          {branding.companyName}
        </p>
      </div>
    </AbsoluteFill>
  );
};
```

## 핵심 패턴 요약

1. **TransitionSeries**로 전체 시퀀스 구성 (인트로 → scenes → 아웃트로)
2. **calculateMetadata**로 녹화 영상 실제 길이를 측정하여 동적 duration
3. **각 SceneClip은 Video + CaptionOverlay + CursorHighlight 레이어 구조**
4. **모든 애니메이션은 `useCurrentFrame()` + `interpolate()` 기반**
5. **CSS transition/animation 절대 금지**
