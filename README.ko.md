# web-demo-video

**AI로 웹사이트 데모 영상을 자동 생성합니다.**

Playwright로 웹사이트 인터랙션을 녹화하고, Remotion으로 인트로/자막/트랜지션/커서 효과를 합성하여 완성된 MP4 영상을 출력하는 Claude Code 스킬입니다.

[English](./README.md)

---

## 동작 방식

```
요청 ──────> 시나리오 JSON ──> Playwright 녹화 ──> Remotion 합성 ──────> MP4

 "대시보드        3~7개 장면       브라우저 자동화로    인트로 / 아웃트로      최종
  데모 영상       + 액션, 자막,    각 장면을 영상       자막 오버레이          완성
  만들어줘"       브랜딩 정의      클립으로 녹화        커서 하이라이트         영상
                                                    장면 전환 효과
```

Claude에게 데모 영상을 만들라고 하면 나머지는 스킬이 처리합니다:

1. **시나리오 생성** - 요청을 분석하여 장면, 액션, 자막이 포함된 JSON 시나리오 생성
2. **Playwright 녹화** - 웹사이트를 자동 조작하며 장면별 영상 클립 녹화
3. **Remotion 합성** - 브랜딩 인트로/아웃트로, 애니메이션 자막, 가상 커서, 장면 전환 효과 합성
4. **MP4 출력** - 프로덕션 수준의 영상 파일 렌더링

## 주요 기능

- **브랜딩 인트로/아웃트로** - 타이틀, 로고, 색상, 그라데이션 배경 커스텀
- **3가지 자막 스타일** - Subtitle(하단 바), Callout(파란 강조 박스), Annotation(말풍선)
- **가상 커서** - macOS 스타일 커서 + 부드러운 보간 + 클릭 리플 효과
- **장면 전환** - Fade, Slide, Wipe 트랜지션
- **동적 길이** - 녹화 클립 길이를 기반으로 영상 길이 자동 계산
- **인증 지원** - Playwright `storageState`로 로그인이 필요한 사이트 대응
- **후처리** - BGM 추가, GIF 프리뷰, 썸네일 추출 (FFmpeg)

## 사전 요구사항

- [Node.js](https://nodejs.org/) >= 18
- [Bun](https://bun.sh/) (권장) 또는 npm
- [Claude Code](https://claude.ai/claude-code) CLI

## 설치

### Claude Code 스킬로 설치

스킬 폴더를 Claude Code 스킬 디렉토리에 복사:

```bash
# 글로벌 설치
cp -r web-demo-video ~/.claude/skills/

# 프로젝트 레벨 설치
cp -r web-demo-video .claude/skills/
```

## 사용법

### Claude Code에서

간단히 요청하세요:

```
/web-demo-video https://your-website.com
```

또는 자연어로 설명:

```
GitHub 트렌딩 페이지에서 인기 저장소를 탐색하고 언어별 필터링하는
데모 영상을 만들어줘.
```

Claude가 자동으로:
1. 요청에서 시나리오 JSON 생성
2. Remotion 프로젝트 세팅
3. Playwright로 웹사이트 녹화
4. 합성 및 최종 영상 렌더링

### 수동 파이프라인

```bash
# 1. Remotion 프로젝트 초기화
npx create-video@latest my-demo
cd my-demo && npm install playwright
npx playwright install chromium

# 2. public/scenario.json에 시나리오 생성
# (examples/example-scenario.json 참고)

# 3. 장면 녹화
npx tsx scripts/record-scenes.ts

# 4. WebM → MP4 변환
bunx remotion ffmpeg -i public/recordings/scene-01.webm \
  -c:v libx264 -c:a aac public/recordings/scene-01.mp4

# 5. 프리뷰
npm run dev

# 6. 최종 렌더링
npx remotion render WebDemo --output=out/demo.mp4
```

## 시나리오 구조

시나리오 JSON이 영상 전체를 정의합니다. 전체 예제는 [examples/example-scenario.json](./examples/example-scenario.json)을 참고하세요.

```json
{
  "version": "1.0",
  "video": { "width": 1920, "height": 1080, "fps": 30 },
  "branding": {
    "title": "제품 데모",
    "primaryColor": "#3B82F6",
    "fontFamily": "Inter"
  },
  "intro": { "durationSeconds": 3, "animation": "fade" },
  "outro": { "durationSeconds": 3, "ctaText": "지금 시작하세요" },
  "transition": { "type": "fade", "durationFrames": 15 },
  "scenes": [
    {
      "id": "scene-01",
      "title": "랜딩 페이지",
      "actions": [
        { "type": "goto", "url": "https://example.com" },
        { "type": "wait", "ms": 1500 },
        { "type": "click", "selector": ".cta-button" }
      ],
      "captionText": "플랫폼에 오신 것을 환영합니다.",
      "captionStyle": "subtitle"
    }
  ]
}
```

### 사용 가능한 액션

| 액션 | 설명 | 예시 |
|------|------|------|
| `goto` | URL 이동 | `{ "type": "goto", "url": "https://..." }` |
| `click` | 요소 클릭 | `{ "type": "click", "selector": ".btn" }` |
| `fill` | 입력 필드에 타이핑 | `{ "type": "fill", "selector": "input", "value": "hello" }` |
| `scroll` | 페이지 스크롤 | `{ "type": "scroll", "direction": "down", "amount": 300 }` |
| `hover` | 요소에 마우스 오버 | `{ "type": "hover", "selector": ".menu" }` |
| `wait` | 녹화 일시 중지 | `{ "type": "wait", "ms": 1000 }` |
| `screenshot` | 스크린샷 촬영 | `{ "type": "screenshot", "name": "result" }` |

### 자막 스타일

| 스타일 | 모양 | 적합한 용도 |
|--------|------|-------------|
| `subtitle` | 반투명 검정 바 | 일반 설명/나레이션 |
| `callout` | 파란색 강조 박스 + 슬라이드 애니메이션 | 핵심 기능 강조 |
| `annotation` | 흰색 말풍선 + 테두리 | 상세 부가 설명 |

## 프로젝트 구조

```
web-demo-video/
├── SKILL.md                    # 스킬 정의 (진입점)
├── scenario-schema.md          # JSON 스키마 및 타입 정의
├── playwright-recording.md     # 녹화 구현 가이드
├── remotion-composition.md     # 영상 합성 컴포넌트
├── captions-overlay.md         # 자막 시스템 (3가지 스타일)
├── cursor-highlight.md         # 가상 커서 및 클릭 효과
├── rendering.md                # 렌더링 옵션 및 후처리
├── examples/
│   └── example-scenario.json   # 바로 사용 가능한 예제
├── LICENSE
└── README.md
```

## 기술 참고

- 모든 애니메이션은 `useCurrentFrame()` + `interpolate()` 사용 — CSS 애니메이션 **미사용** (Remotion 베스트 프랙티스)
- 각 장면은 별도의 Playwright BrowserContext에서 녹화하여 클립 격리
- 녹화 중 커서 좌표를 `cursor-data.json`에 저장하여 오버레이 렌더링에 활용
- `calculateMetadata`로 실제 클립 길이를 측정하여 영상 길이 동적 계산

## 기여

기여를 환영합니다!

1. 저장소를 Fork
2. Feature 브랜치 생성 (`git checkout -b feature/my-feature`)
3. 변경사항 커밋
4. 브랜치에 Push (`git push origin feature/my-feature`)
5. Pull Request 생성

## 라이선스

[MIT](./LICENSE)
