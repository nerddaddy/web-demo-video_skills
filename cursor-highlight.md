---
name: cursor-highlight
description: 가상 커서 및 클릭 하이라이트 오버레이 컴포넌트 가이드
metadata:
  tags: cursor, highlight, click, overlay, remotion, animation
---

# 커서 하이라이트 (CursorHighlight)

Playwright 녹화에서는 마우스 커서가 보이지 않기 때문에, 녹화 시 기록한 `cursor-data.json` 좌표를 기반으로 Remotion에서 가상 커서와 클릭 리플 효과를 오버레이한다.

## 핵심 원칙

1. **cursor-data.json** 기반: Playwright 녹화 시 저장한 좌표/시간 데이터 활용
2. **부드러운 이동**: `interpolate()`로 커서 위치 간 보간하여 자연스러운 움직임
3. **클릭 리플**: 클릭 지점에서 원형 리플 효과로 사용자 주의 유도
4. **비침투적**: `pointerEvents: "none"`으로 영상 위에 오버레이만

## cursor-data.json 구조

Playwright 녹화 스크립트(`record-scenes.ts`)에서 자동 생성:

```json
[
  { "x": 960, "y": 540, "time": 0, "action": "move" },
  { "x": 450, "y": 120, "time": 1200, "action": "click" },
  { "x": 780, "y": 350, "time": 2500, "action": "hover" },
  { "x": 780, "y": 350, "time": 3000, "action": "click" }
]
```

- `x`, `y`: 픽셀 좌표 (viewport 기준)
- `time`: 녹화 시작 후 경과 시간 (ms)
- `action`: `"click"` | `"hover"` | `"fill"` | `"move"`

## CursorHighlight 컴포넌트

```tsx
// src/WebDemo/CursorHighlight.tsx
import {
  AbsoluteFill,
  useCurrentFrame,
  useVideoConfig,
  interpolate,
  staticFile,
} from "remotion";
import { useEffect, useState } from "react";

type CursorDataPoint = {
  x: number;
  y: number;
  time: number; // ms
  action: string;
};

type Props = {
  sceneId: string;
};

const CURSOR_SIZE = 24;

// 클릭 리플 효과 컴포넌트
const ClickRipple: React.FC<{
  x: number;
  y: number;
  frame: number;
  startFrame: number;
}> = ({ x, y, frame, startFrame }) => {
  const elapsed = frame - startFrame;
  const rippleDuration = 20; // 약 0.67초 (30fps 기준)

  if (elapsed < 0 || elapsed > rippleDuration) return null;

  const scale = interpolate(elapsed, [0, rippleDuration], [0.3, 2.5], {
    extrapolateRight: "clamp",
  });

  const opacity = interpolate(elapsed, [0, rippleDuration], [0.6, 0], {
    extrapolateRight: "clamp",
  });

  return (
    <div
      style={{
        position: "absolute",
        left: x - 20,
        top: y - 20,
        width: 40,
        height: 40,
        borderRadius: "50%",
        border: "3px solid rgba(59, 130, 246, 0.8)",
        backgroundColor: "rgba(59, 130, 246, 0.15)",
        transform: `scale(${scale})`,
        opacity,
        pointerEvents: "none",
      }}
    />
  );
};

export const CursorHighlight: React.FC<Props> = ({ sceneId }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const [cursorData, setCursorData] = useState<CursorDataPoint[]>([]);

  // cursor-data.json 로드
  useEffect(() => {
    fetch(staticFile(`recordings/${sceneId}/cursor-data.json`))
      .then((res) => res.json())
      .then((data: CursorDataPoint[]) => setCursorData(data))
      .catch(() => setCursorData([]));
  }, [sceneId]);

  if (cursorData.length === 0) return null;

  // 현재 프레임의 시간 (ms)
  const currentTimeMs = (frame / fps) * 1000;

  // 현재 시간에 가장 가까운 두 데이터 포인트 찾기
  let prevIndex = 0;
  for (let i = 0; i < cursorData.length; i++) {
    if (cursorData[i].time <= currentTimeMs) {
      prevIndex = i;
    } else {
      break;
    }
  }
  const nextIndex = Math.min(prevIndex + 1, cursorData.length - 1);

  const prev = cursorData[prevIndex];
  const next = cursorData[nextIndex];

  // 두 포인트 간 보간
  let cursorX: number;
  let cursorY: number;

  if (prevIndex === nextIndex || prev.time === next.time) {
    cursorX = prev.x;
    cursorY = prev.y;
  } else {
    const progress = interpolate(
      currentTimeMs,
      [prev.time, next.time],
      [0, 1],
      { extrapolateLeft: "clamp", extrapolateRight: "clamp" }
    );
    // ease-out 보간으로 자연스러운 움직임
    const eased = 1 - Math.pow(1 - progress, 3);
    cursorX = prev.x + (next.x - prev.x) * eased;
    cursorY = prev.y + (next.y - prev.y) * eased;
  }

  // 클릭 이벤트 수집
  const clickEvents = cursorData
    .filter((d) => d.action === "click")
    .map((d) => ({
      x: d.x,
      y: d.y,
      startFrame: Math.round((d.time / 1000) * fps),
    }));

  return (
    <AbsoluteFill style={{ pointerEvents: "none" }}>
      {/* 클릭 리플 효과 */}
      {clickEvents.map((click, index) => (
        <ClickRipple
          key={`ripple-${index}`}
          x={click.x}
          y={click.y}
          frame={frame}
          startFrame={click.startFrame}
        />
      ))}

      {/* 커서 아이콘 */}
      <div
        style={{
          position: "absolute",
          left: cursorX,
          top: cursorY,
          width: CURSOR_SIZE,
          height: CURSOR_SIZE,
          transform: "translate(-2px, -2px)", // 커서 팁 보정
          pointerEvents: "none",
          filter: "drop-shadow(0 2px 4px rgba(0,0,0,0.3))",
        }}
      >
        {/* SVG 커서 (macOS 스타일) */}
        <svg
          width={CURSOR_SIZE}
          height={CURSOR_SIZE}
          viewBox="0 0 24 24"
          fill="none"
        >
          <path
            d="M5 3L19 12L12 13L9 20L5 3Z"
            fill="#ffffff"
            stroke="#000000"
            strokeWidth="1.5"
            strokeLinejoin="round"
          />
        </svg>
      </div>
    </AbsoluteFill>
  );
};
```

## 동작 방식

### 1. 좌표 보간 (Interpolation)

cursor-data.json의 각 포인트 사이를 **ease-out cubic**으로 보간:

```
시간: ──────●──────────────●──────────●───>
         point A        point B    point C
커서:   [빠르게 출발]───[점점 감속]──>[도착]
```

사람이 마우스를 움직이는 것처럼 자연스러운 이동 곡선을 생성한다.

### 2. 클릭 리플 효과

클릭 이벤트 발생 시 해당 좌표에서 원형 리플이 확장되며 사라짐:

- 시작: 작은 원 (scale 0.3), 불투명 (opacity 0.6)
- 끝: 큰 원 (scale 2.5), 투명 (opacity 0)
- 지속시간: 약 0.67초 (20프레임 @ 30fps)
- 색상: 파란색 테두리 + 연한 파란색 채움

### 3. 커서 아이콘

SVG 기반 macOS 스타일 커서:
- 흰색 채움 + 검은 테두리로 어떤 배경에서도 보임
- `drop-shadow`로 입체감 추가
- 커서 팁(좌상단 꼭짓점)이 정확한 클릭 위치를 가리키도록 2px 보정

## cursor-data.json이 없는 경우

녹화 스크립트가 cursor-data.json을 생성하지 못한 경우(예: goto + wait만 있는 장면):
- `cursorData`가 빈 배열이 되어 컴포넌트가 아무것도 렌더링하지 않음
- SceneClip에서 `scene.highlightClicks !== false` 조건으로 비활성화 가능

## 커스터마이징

### 커서 색상/크기 변경

```tsx
const CURSOR_SIZE = 32; // 더 큰 커서

// SVG path의 fill/stroke 변경
<path fill="#FFD700" stroke="#333333" strokeWidth="2" />
```

### 리플 색상을 branding에 맞추기

시나리오의 `branding.primaryColor`를 props로 전달하여 리플 색상 변경:

```tsx
<ClickRipple color={branding.primaryColor} />
```

### 커서 트레일 (잔상 효과)

Scene에서 `cursorTrail: true`인 경우, 이전 N개 위치에 잔상을 표시:

```tsx
// 최근 5개 위치를 opacity 감소하며 표시
const trailPositions = getTrailPositions(cursorData, currentTimeMs, 5);
{trailPositions.map((pos, i) => (
  <div
    key={i}
    style={{
      position: "absolute",
      left: pos.x,
      top: pos.y,
      width: 8,
      height: 8,
      borderRadius: "50%",
      backgroundColor: `rgba(59, 130, 246, ${0.1 * (5 - i)})`,
    }}
  />
))}
```
