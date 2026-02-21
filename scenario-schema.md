---
name: scenario-schema
description: 시연 영상 시나리오의 JSON 스키마 정의
metadata:
  tags: scenario, schema, json, planning
---

# 시나리오 스키마

시나리오는 영상의 전체 구조를 정의하는 JSON 파일이다.
`public/scenario.json`에 저장되며, Playwright 녹화와 Remotion 합성 모두에서 참조한다.

## TypeScript 타입 정의

```ts
// src/types.ts

type ScenarioAction =
  | { type: "goto"; url: string }
  | { type: "click"; selector: string; description?: string }
  | { type: "fill"; selector: string; value: string; description?: string }
  | { type: "scroll"; direction: "up" | "down"; amount?: number }
  | { type: "hover"; selector: string; description?: string }
  | { type: "wait"; ms: number }
  | { type: "screenshot"; name: string };

type CaptionPosition = "top" | "bottom" | "center";

type Scene = {
  id: string;                         // 고유 ID, 예: "scene-01"
  title: string;                      // 장면 제목 (내부 참조용)
  actions: ScenarioAction[];          // Playwright 실행할 액션 목록
  captionText: string;                // 장면 자막/설명 텍스트
  captionPosition?: CaptionPosition;  // 자막 위치 (기본: "bottom")
  captionStyle?: "subtitle" | "callout" | "annotation"; // 자막 스타일
  delayBetweenActions?: number;       // 액션 간 딜레이 ms (기본: 800)
  highlightClicks?: boolean;          // 클릭 시 하이라이트 표시 (기본: true)
  cursorTrail?: boolean;              // 커서 이동 궤적 표시 (기본: false)
};

type Branding = {
  title: string;                      // 영상 메인 타이틀
  subtitle?: string;                  // 서브타이틀
  logoPath?: string;                  // 로고 이미지 경로 (public/ 기준)
  primaryColor: string;               // 주 색상 (hex)
  secondaryColor?: string;            // 보조 색상
  fontFamily?: string;                // Google Font 이름
  companyName?: string;               // 회사명
};

type IntroConfig = {
  durationSeconds: number;            // 인트로 길이 (초)
  animation?: "fade" | "slide" | "scale"; // 등장 애니메이션
  showLogo?: boolean;
  backgroundStyle?: "solid" | "gradient" | "particles";
};

type OutroConfig = {
  durationSeconds: number;
  ctaText?: string;                   // Call-to-Action 텍스트
  ctaUrl?: string;                    // CTA 링크
  animation?: "fade" | "slide" | "scale";
};

type TransitionConfig = {
  type: "fade" | "slide" | "wipe" | "none";
  durationFrames: number;             // 트랜지션 길이 (프레임)
  direction?: "from-left" | "from-right" | "from-top" | "from-bottom";
};

type VideoConfig = {
  width: number;                      // 영상 너비 (기본: 1920)
  height: number;                     // 영상 높이 (기본: 1080)
  fps: number;                        // 프레임레이트 (기본: 30)
};

type Scenario = {
  version: "1.0";
  video: VideoConfig;
  branding: Branding;
  intro: IntroConfig;
  outro: OutroConfig;
  transition: TransitionConfig;       // 장면 간 기본 트랜지션
  scenes: Scene[];
};

// Remotion Composition에 전달되는 Props
type WebDemoProps = {
  scenarioPath: string;               // public/ 기준 시나리오 JSON 경로
  scenario?: Scenario;                // calculateMetadata에서 로드하여 주입
  sceneDurations?: number[];          // calculateMetadata에서 각 클립 길이 계산하여 주입
};
```

## 예시 시나리오

```json
{
  "version": "1.0",
  "video": {
    "width": 1920,
    "height": 1080,
    "fps": 30
  },
  "branding": {
    "title": "on-da Platform Demo",
    "subtitle": "On-Device AI Acceleration",
    "primaryColor": "#A50034",
    "secondaryColor": "#1A1A2E",
    "fontFamily": "Inter",
    "companyName": "LG CNS"
  },
  "intro": {
    "durationSeconds": 3,
    "animation": "fade",
    "showLogo": true,
    "backgroundStyle": "gradient"
  },
  "outro": {
    "durationSeconds": 3,
    "ctaText": "지금 바로 시작하세요",
    "ctaUrl": "https://on-da.lgcns.com",
    "animation": "fade"
  },
  "transition": {
    "type": "fade",
    "durationFrames": 15
  },
  "scenes": [
    {
      "id": "scene-01",
      "title": "대시보드 진입",
      "actions": [
        { "type": "goto", "url": "https://on-da.lgcns.com/dashboard" },
        { "type": "wait", "ms": 1500 }
      ],
      "captionText": "on-da 대시보드에서 모든 AI 프로젝트를 한눈에 관리할 수 있습니다.",
      "captionPosition": "bottom",
      "captionStyle": "subtitle"
    },
    {
      "id": "scene-02",
      "title": "모델 벤치마크",
      "actions": [
        { "type": "click", "selector": "[data-testid='benchmark-tab']", "description": "벤치마크 탭 클릭" },
        { "type": "wait", "ms": 1000 },
        { "type": "click", "selector": ".model-card:first-child", "description": "첫 번째 모델 선택" },
        { "type": "wait", "ms": 800 }
      ],
      "captionText": "Device Lab에서 다양한 디바이스 환경에서의 AI 모델 성능을 벤치마크합니다.",
      "captionPosition": "bottom",
      "highlightClicks": true
    },
    {
      "id": "scene-03",
      "title": "결과 확인",
      "actions": [
        { "type": "scroll", "direction": "down", "amount": 300 },
        { "type": "wait", "ms": 1000 }
      ],
      "captionText": "레이턴시, 처리량, 메모리 사용량 등 상세 벤치마크 결과를 확인하세요.",
      "captionPosition": "top",
      "captionStyle": "callout"
    }
  ]
}
```

## 시나리오 생성 가이드라인

1. **3~7개 scene**이 적절. 너무 많으면 영상이 길어지고, 너무 적으면 내용이 부족
2. **각 scene의 captionText**는 1~2문장으로 간결하게
3. **delayBetweenActions**은 800ms 기본. 복잡한 UI 전환 시 1500ms까지
4. **goto 후 wait**는 필수. 페이지 로딩 대기 (최소 1000ms)
5. **selector**는 가능하면 `data-testid` 사용. 없으면 안정적인 CSS 셀렉터 사용
6. **스크롤 amount**는 픽셀 단위. 300~500px이 일반적
