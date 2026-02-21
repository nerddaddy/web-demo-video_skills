---
name: captions-overlay
description: 자막/설명 텍스트 오버레이 컴포넌트 가이드
metadata:
  tags: caption, subtitle, overlay, text, remotion
---

# 자막 오버레이 (CaptionOverlay)

녹화 영상 위에 자막/설명 텍스트를 표시하는 Remotion 컴포넌트.

## 핵심 원칙

1. **3가지 스타일**: subtitle(하단 자막), callout(강조 박스), annotation(주석 말풍선)
2. **3가지 위치**: top, center, bottom
3. **애니메이션**: `useCurrentFrame()` + `interpolate()` 기반 fade-in/out
4. **가독성**: 반투명 배경으로 어떤 영상 위에서도 텍스트가 보이도록

## CaptionOverlay 컴포넌트

```tsx
// src/WebDemo/CaptionOverlay.tsx
import {
  AbsoluteFill,
  useCurrentFrame,
  useVideoConfig,
  interpolate,
} from "remotion";

type CaptionPosition = "top" | "bottom" | "center";
type CaptionStyle = "subtitle" | "callout" | "annotation";

type Props = {
  text: string;
  position: CaptionPosition;
  style: CaptionStyle;
};

const getPositionStyle = (position: CaptionPosition): React.CSSProperties => {
  const base: React.CSSProperties = {
    position: "absolute",
    left: 0,
    right: 0,
    display: "flex",
    justifyContent: "center",
    padding: "0 60px",
  };

  switch (position) {
    case "top":
      return { ...base, top: 60 };
    case "center":
      return {
        ...base,
        top: "50%",
        transform: "translateY(-50%)",
      };
    case "bottom":
    default:
      return { ...base, bottom: 60 };
  }
};

const SubtitleCaption: React.FC<{ text: string; opacity: number }> = ({
  text,
  opacity,
}) => (
  <div
    style={{
      opacity,
      backgroundColor: "rgba(0, 0, 0, 0.75)",
      borderRadius: 8,
      padding: "16px 32px",
      maxWidth: "80%",
    }}
  >
    <p
      style={{
        fontSize: 32,
        fontWeight: 500,
        color: "#ffffff",
        margin: 0,
        lineHeight: 1.5,
        textAlign: "center",
        fontFamily: "Inter, sans-serif",
      }}
    >
      {text}
    </p>
  </div>
);

const CalloutCaption: React.FC<{
  text: string;
  opacity: number;
  slideY: number;
}> = ({ text, opacity, slideY }) => (
  <div
    style={{
      opacity,
      transform: `translateY(${slideY}px)`,
      backgroundColor: "rgba(37, 99, 235, 0.9)",
      borderRadius: 12,
      padding: "20px 36px",
      maxWidth: "70%",
      boxShadow: "0 8px 32px rgba(0, 0, 0, 0.3)",
    }}
  >
    <p
      style={{
        fontSize: 30,
        fontWeight: 600,
        color: "#ffffff",
        margin: 0,
        lineHeight: 1.5,
        textAlign: "center",
        fontFamily: "Inter, sans-serif",
      }}
    >
      {text}
    </p>
  </div>
);

const AnnotationCaption: React.FC<{
  text: string;
  opacity: number;
  scale: number;
}> = ({ text, opacity, scale }) => (
  <div
    style={{
      opacity,
      transform: `scale(${scale})`,
      backgroundColor: "rgba(255, 255, 255, 0.95)",
      borderRadius: 12,
      padding: "16px 28px",
      maxWidth: "60%",
      border: "2px solid rgba(0, 0, 0, 0.1)",
      boxShadow: "0 4px 16px rgba(0, 0, 0, 0.15)",
    }}
  >
    <p
      style={{
        fontSize: 26,
        fontWeight: 500,
        color: "#1a1a2e",
        margin: 0,
        lineHeight: 1.5,
        textAlign: "center",
        fontFamily: "Inter, sans-serif",
      }}
    >
      {text}
    </p>
    {/* 말풍선 꼬리 (bottom 위치일 때만) */}
    <div
      style={{
        position: "absolute",
        bottom: -10,
        left: "50%",
        transform: "translateX(-50%) rotate(45deg)",
        width: 20,
        height: 20,
        backgroundColor: "rgba(255, 255, 255, 0.95)",
        border: "2px solid rgba(0, 0, 0, 0.1)",
        borderTop: "none",
        borderLeft: "none",
      }}
    />
  </div>
);

export const CaptionOverlay: React.FC<Props> = ({ text, position, style }) => {
  const frame = useCurrentFrame();
  const { fps, durationInFrames } = useVideoConfig();

  if (!text) return null;

  // Fade in: 0 ~ 0.5초
  const fadeIn = interpolate(frame, [0, Math.floor(fps * 0.5)], [0, 1], {
    extrapolateRight: "clamp",
    extrapolateLeft: "clamp",
  });

  // Fade out: 마지막 0.5초
  const fadeOut = interpolate(
    frame,
    [durationInFrames - Math.floor(fps * 0.5), durationInFrames],
    [1, 0],
    {
      extrapolateRight: "clamp",
      extrapolateLeft: "clamp",
    }
  );

  const opacity = Math.min(fadeIn, fadeOut);

  // Callout용 slide 애니메이션
  const slideY = interpolate(frame, [0, Math.floor(fps * 0.4)], [20, 0], {
    extrapolateRight: "clamp",
    extrapolateLeft: "clamp",
  });

  // Annotation용 scale 애니메이션
  const scale = interpolate(frame, [0, Math.floor(fps * 0.3)], [0.9, 1], {
    extrapolateRight: "clamp",
    extrapolateLeft: "clamp",
  });

  const positionStyle = getPositionStyle(position);

  return (
    <AbsoluteFill style={{ pointerEvents: "none" }}>
      <div style={positionStyle}>
        {style === "subtitle" && (
          <SubtitleCaption text={text} opacity={opacity} />
        )}
        {style === "callout" && (
          <CalloutCaption text={text} opacity={opacity} slideY={slideY} />
        )}
        {style === "annotation" && (
          <AnnotationCaption text={text} opacity={opacity} scale={scale} />
        )}
      </div>
    </AbsoluteFill>
  );
};
```

## 스타일별 특징

| 스타일 | 배경 | 용도 | 애니메이션 |
|--------|------|------|------------|
| `subtitle` | 반투명 검정 | 일반 자막/설명 | fade |
| `callout` | 반투명 파랑 | 강조/핵심 기능 | fade + slide up |
| `annotation` | 흰색 + 테두리 | 주석/부가 설명 | fade + scale |

## 위치별 동작

- **`bottom`** (기본): 하단 60px 여백, 전통적 자막 위치
- **`top`**: 상단 60px 여백, 헤더/네비게이션 설명 시
- **`center`**: 화면 중앙, 전체 화면 전환/로딩 대기 시

## 커스터마이징 포인트

1. **폰트 크기**: 시나리오의 `video.width`에 비례하여 조절 가능
2. **배경 색상**: `branding.primaryColor`를 callout 배경에 적용 가능
3. **최대 너비**: `maxWidth`로 텍스트가 너무 길 때 줄바꿈 제어
4. **여백 간격**: `padding` 값으로 텍스트 주변 공간 조절

## 다국어 자막 지원

자막 텍스트가 길어질 경우 자동 줄바꿈이 적용된다. `maxWidth`를 `"80%"`로 설정하여 화면 양쪽에 여백을 확보한다.

한국어/일본어/중국어 등 CJK 문자는 `word-break: "keep-all"` 추가를 권장:

```tsx
<p style={{
  // ...기존 스타일
  wordBreak: "keep-all",  // CJK 단어 단위 줄바꿈
}}>
```
