---
name: playwright-recording
description: Playwright를 사용한 웹사이트 녹화 가이드
metadata:
  tags: playwright, recording, video, browser, automation
---

# Playwright 녹화 가이드

## 핵심 원칙

1. **각 scene = 별도 BrowserContext** → 독립 클립 파일 생성
2. **녹화 해상도 = Remotion 출력 해상도와 일치** (기본 1920x1080)
3. **액션 간 충분한 딜레이** → 시청자가 따라올 수 있도록
4. **반드시 context.close()** → 녹화 파일이 디스크에 저장됨

## 녹화 스크립트 구조

```ts
// scripts/record-scenes.ts
import { chromium, type BrowserContext, type Page } from "playwright";
import { readFileSync, mkdirSync, existsSync, renameSync } from "fs";
import path from "path";

type ScenarioAction =
  | { type: "goto"; url: string }
  | { type: "click"; selector: string; description?: string }
  | { type: "fill"; selector: string; value: string; description?: string }
  | { type: "scroll"; direction: "up" | "down"; amount?: number }
  | { type: "hover"; selector: string; description?: string }
  | { type: "wait"; ms: number }
  | { type: "screenshot"; name: string };

type Scene = {
  id: string;
  title: string;
  actions: ScenarioAction[];
  delayBetweenActions?: number;
  captionText: string;
};

type Scenario = {
  video: { width: number; height: number; fps: number };
  scenes: Scene[];
};

const RECORDINGS_DIR = path.join(process.cwd(), "public", "recordings");

async function recordScene(
  browser: ReturnType<typeof chromium.launch> extends Promise<infer T> ? T : never,
  scene: Scene,
  videoSize: { width: number; height: number }
): Promise<string> {
  const sceneDir = path.join(RECORDINGS_DIR, scene.id);
  mkdirSync(sceneDir, { recursive: true });

  const context = await browser.newContext({
    viewport: { width: videoSize.width, height: videoSize.height },
    recordVideo: {
      dir: sceneDir,
      size: { width: videoSize.width, height: videoSize.height },
    },
  });

  const page = await context.newPage();
  const delay = scene.delayBetweenActions ?? 800;

  // 커서 좌표 추적용 (CursorHighlight에서 사용)
  const cursorPositions: Array<{ x: number; y: number; time: number; action: string }> = [];
  let startTime = Date.now();

  for (const action of scene.actions) {
    const elapsed = Date.now() - startTime;

    switch (action.type) {
      case "goto":
        await page.goto(action.url, { waitUntil: "networkidle" });
        break;

      case "click": {
        const element = page.locator(action.selector).first();
        const box = await element.boundingBox();
        if (box) {
          // 커서를 요소 중앙으로 이동 (시각적 효과)
          await page.mouse.move(box.x + box.width / 2, box.y + box.height / 2, { steps: 20 });
          cursorPositions.push({
            x: box.x + box.width / 2,
            y: box.y + box.height / 2,
            time: Date.now() - startTime,
            action: "click",
          });
          await page.waitForTimeout(200); // 클릭 전 잠시 대기
        }
        await element.click();
        break;
      }

      case "fill": {
        const input = page.locator(action.selector).first();
        const inputBox = await input.boundingBox();
        if (inputBox) {
          await page.mouse.move(
            inputBox.x + inputBox.width / 2,
            inputBox.y + inputBox.height / 2,
            { steps: 15 }
          );
          cursorPositions.push({
            x: inputBox.x + inputBox.width / 2,
            y: inputBox.y + inputBox.height / 2,
            time: Date.now() - startTime,
            action: "fill",
          });
        }
        await input.click();
        // 타이핑 효과: 한 글자씩 입력
        for (const char of action.value) {
          await page.keyboard.type(char, { delay: 50 });
        }
        break;
      }

      case "scroll":
        await page.mouse.wheel(
          0,
          action.direction === "down" ? (action.amount ?? 300) : -(action.amount ?? 300)
        );
        break;

      case "hover": {
        const hoverEl = page.locator(action.selector).first();
        const hoverBox = await hoverEl.boundingBox();
        if (hoverBox) {
          await page.mouse.move(
            hoverBox.x + hoverBox.width / 2,
            hoverBox.y + hoverBox.height / 2,
            { steps: 25 }
          );
          cursorPositions.push({
            x: hoverBox.x + hoverBox.width / 2,
            y: hoverBox.y + hoverBox.height / 2,
            time: Date.now() - startTime,
            action: "hover",
          });
        }
        break;
      }

      case "wait":
        await page.waitForTimeout(action.ms);
        break;

      case "screenshot":
        await page.screenshot({
          path: path.join(RECORDINGS_DIR, `${scene.id}-${action.name}.png`),
        });
        break;
    }

    // 액션 간 딜레이
    if (action.type !== "wait") {
      await page.waitForTimeout(delay);
    }
  }

  // 마지막에 잠시 대기 (영상 끝이 끊기지 않도록)
  await page.waitForTimeout(500);

  // 커서 데이터 저장
  const { writeFileSync } = await import("fs");
  writeFileSync(
    path.join(sceneDir, "cursor-data.json"),
    JSON.stringify(cursorPositions, null, 2)
  );

  // context.close() 호출해야 녹화 파일 저장됨
  await context.close();

  // 녹화 파일 이름을 scene id로 변경
  const files = require("fs").readdirSync(sceneDir).filter((f: string) => f.endsWith(".webm"));
  if (files.length > 0) {
    const srcPath = path.join(sceneDir, files[0]);
    const destPath = path.join(RECORDINGS_DIR, `${scene.id}.webm`);
    renameSync(srcPath, destPath);
    console.log(`✓ Recorded: ${scene.id} → ${destPath}`);
    return destPath;
  }

  throw new Error(`No video file found for scene ${scene.id}`);
}

async function main() {
  const scenario: Scenario = JSON.parse(
    readFileSync(path.join(process.cwd(), "public", "scenario.json"), "utf-8")
  );

  mkdirSync(RECORDINGS_DIR, { recursive: true });

  const browser = await chromium.launch({
    headless: true, // headless 모드에서도 녹화 가능
  });

  const videoSize = {
    width: scenario.video.width,
    height: scenario.video.height,
  };

  console.log(`🎬 Recording ${scenario.scenes.length} scenes...`);

  for (const scene of scenario.scenes) {
    console.log(`  📹 Scene: ${scene.id} - ${scene.title}`);
    await recordScene(browser, scene, videoSize);
  }

  await browser.close();
  console.log(`\n✅ All scenes recorded to ${RECORDINGS_DIR}`);

  // WebM → MP4 변환
  console.log(`\n🔄 Converting WebM to MP4...`);
  const { execSync } = require("child_process");
  for (const scene of scenario.scenes) {
    const webm = path.join(RECORDINGS_DIR, `${scene.id}.webm`);
    const mp4 = path.join(RECORDINGS_DIR, `${scene.id}.mp4`);
    try {
      execSync(
        `bunx remotion ffmpeg -y -i "${webm}" -c:v libx264 -preset fast -crf 23 -c:a aac "${mp4}"`,
        { stdio: "pipe" }
      );
      console.log(`  ✓ ${scene.id}.webm → ${scene.id}.mp4`);
    } catch (e) {
      console.error(`  ✗ Failed to convert ${scene.id}: ${e}`);
    }
  }

  console.log(`\n🎉 Done! Run 'npm run dev' to preview in Remotion.`);
}

main().catch(console.error);
```

## 중요 주의사항

### 녹화 해상도
- Remotion 출력과 동일한 해상도 사용 (기본 1920x1080)
- Playwright `viewport`와 `recordVideo.size`를 동일하게 설정
- 해상도가 다르면 Remotion에서 레터박스/크롭 발생

### Headless vs Headed
- `headless: true`에서도 녹화 정상 동작
- CI/CD 환경에서는 headless 필수
- 디버깅 시 `headless: false`로 전환 가능

### 로그인이 필요한 사이트
- `storageState` 사용하여 인증 상태 저장/복원:
  ```ts
  // 사전에 로그인 상태를 저장
  await context.storageState({ path: "auth-state.json" });
  
  // 녹화 시 복원
  const context = await browser.newContext({
    storageState: "auth-state.json",
    recordVideo: { dir: sceneDir, size: videoSize },
  });
  ```

### 커서 가시성
- Playwright 녹화에서 마우스 커서는 **보이지 않음**
- `page.mouse.move()`로 이동은 하지만 녹화에 표시 안 됨
- 대안: `cursor-data.json`에 좌표를 기록하고 Remotion에서 가상 커서 오버레이 추가
- 상세는 [cursor-highlight.md](./cursor-highlight.md) 참고

### 네트워크 의존성
- `waitUntil: "networkidle"` 사용하여 페이지 완전 로드 대기
- 느린 API 응답이 예상되면 `page.waitForResponse()` 추가
- 오프라인 녹화가 필요하면 `page.route()`로 API 모킹 가능
