# 이루밍 순공 캠 LIVE

**인생은 속도보다 방향** — 이루밍스터디카페의 온디바이스 AI 순공 타이머 (Phase 2 · GitHub Pages 공개 HTTPS · v2 3중 판정 엔진)

- 라이브 URL: https://erooming-test.github.io/Erooming-soon-gong-cam/
- 저장소: https://github.com/erooming-test/Erooming-soon-gong-cam
  - 저장소 이름이 `Erooming-soon-gong-cam`(대문자 E)이라 Pages 경로도 대소문자를 구분합니다. 소문자 경로(`/erooming-soon-gong-cam/`)는 404입니다.
  - GitHub Pages 설정: `main` 브랜치 / `(root)` (Deploy from a branch)
- 구성: `index.html` (단일 파일 앱) + `assets/` (공식 로고) + `README.md`

## 핵심 원칙

- **영상 전송 0건 · 본인만 보기** — 카메라 영상은 폰 브라우저 안에서만 쓰이고 서버로 올라가지 않습니다. AI 판정은 MediaPipe `FaceLandmarker` + `HandLandmarker` + 64×48 프레임 움직임 비교(`motionScore`)가 기기 안에서 실행합니다(온디바이스). 학습 기록은 이 브라우저의 `localStorage`에만 남습니다.
- **3중 판정 엔진 (v2)** — 착석은 `얼굴 OR 손 OR 움직임` 중 하나라도 있으면 유지(턱 괴고 공부·손으로 얼굴 가림에도 자리 비움 오탐 없음). 자리 비움은 세 신호가 모두 `awayMs`(체험 5초 · 실전 180초) 넘게 없을 때만 후보가 됩니다.
- **졸음은 고개 숙임만으로 판단하지 않음** — (눈 감김 지속 + 필기 움직임 없음) 또는 (고개 깊게 숙임 + 움직임 거의 없음)일 때만 졸음 후보.
- **부드러운 확인(Soft Check) — 기록 전 1탭 확인** — 졸음·자리 비움·장시간 무움직임 후보가 기준을 넘으면 바로 벌점을 남기지 않고 앰버색 카드 `"집중 중이신가요?"` + 카운트다운(체험 8초 · 실전 30초)을 먼저 띄웁니다. 주황 버튼 `공부 중이에요`를 누르면 기록 없이(0벌점) 깔끔하게 초기화되고, 무시하면 카운트다운 0초에 졸음/자리 비움으로 기록됩니다.
- **무인 시스템** — 앱 안 관리자 채팅·호출 버튼은 없습니다. 매장 문의는 카카오톡 비즈채널 링크 연결 예정(현재는 안내 시트만 표시).
- **BYOD 전략** — `visibilitychange` 앱 이탈 감지 + `navigator.wakeLock` 화면 켜짐 유지.
- **AI 오탐 보정** — 이탈·방해 이벤트마다 `오탐 · 순공 유지` 토글로 집중도·합계·학부모 요약·PNG를 즉시 재계산하고 저장합니다.

## 기능

| 탭 | 내용 |
|---|---|
| `순공 캠` | 과목 선택, 오늘 순공 링(Ring)과 집중도, 공부 시작/휴식/마치기, 전면 카메라 미리보기(보임·어둡게·숨김), **공부 스타일 모드 3종**(`자동 (45° 추천)` = 얼굴+손+움직임, `책상·손 전용` = 얼굴 추론 생략·손+움직임만, `인강 모드` = 얼굴+움직임·느슨한 기준 / `localStorage` 저장), 온디바이스 AI 3중 판정(졸음·자리 비움·공부 중) + **부드러운 확인 카드**(`집중 중이신가요?` → `공부 중이에요`), 실시간 AI 센서 수치(얼굴 · 손 · 움직임 % · 눈 감김 % · 고개 각도 · 현재 판정 이유 · 추론 fps), 감지 민감도(체험 모드 5초·5초·확인 8초 / 실전 모드 60초·180초·확인 30초), 집중 잠금 설정, 수동 시뮬레이션(공부 중·졸음·폰 사용·자리 비움·휴식) |
| `오늘 결과지` | 집중도 %, 순공·휴식·이탈 합계, 이탈 내역 + `오탐 · 순공 유지` 토글, 오늘의 흐름 타임라인, 학부모님 전달용 요약(복사·PNG 저장), 이번 주 과목별 스택 차트(데모 샘플 데이터), 오늘 기록 초기화(2단계 확인) |
| `안내` | 개인정보 원칙, 사용 순서, BYOD 팁, 카카오톡 비즈채널 자리표시, 1단계 미니앱(`pickle://mini-app?id=865bd84f-7fd7-4f95-898f-3ec8eff00ace`) 링크 |

## 디자인 토큰

- 매트 다크: `--bg #0F1115` · `--surface #161A22` · `--surface-2 #1E2430` · `--border rgba(255,255,255,0.08)` · `--text #F3F4F6` · `--text-muted #9CA3AF`
- 이루밍 에너지틱 오렌지(매장 간판 실측 색 기준): `--accent #EE7F0B` · hover `#FF9F2E` · pressed `#C96806` · tint `rgba(238,127,11,0.16)`
- 상태 색: 공부 중 `#22C55E` · 졸음 `#F59E0B` · 폰 사용/앱 이탈 `#EF4444` · 자리 비움 `#38BDF8` · 휴식 `#94A3B8`
- 모바일 우선(390–430px, 데스크톱에서는 중앙 정렬), `env(safe-area-inset-bottom)`, Pretendard(CDN) + 시스템 한글 폴백, `tabular-nums`, 터치 타깃 44px 이상.

## 로고 에셋

- `assets/logo-on-dark.png` — 원본 공식 로고(다크 배경 `#0E1014`, 644×171). `tmp/logo_on_dark.png`에서 그대로 복사.
- `assets/logo-on-dark-amber.png` — 원본 로고의 형태·글자는 그대로 두고 배경을 투명으로, 전경 색만 매장 간판의 앰버 오렌지(`#F08418`)로 맞춘 표시용 버전(644×171 RGBA). 헤더·안내·PNG 결과지에 사용해 `#0F1115`/`#161A22` 다크 배경 위에 자연스럽게 얹힙니다.

## 기술

- 단일 `index.html` (빌드 없음). 외부 의존: Pretendard CDN, `@mediapipe/tasks-vision@0.10.18` (jsDelivr `vision_bundle.mjs` + `wasm`), `face_landmarker.task` (float16, 약 3.7MB), `hand_landmarker.task` (float16, 약 7.8MB — Google Storage, 200 확인).
- 카메라: `getUserMedia({ video: { facingMode: 'user', width: 640, height: 480 }, audio: false })`. 추론 루프는 목표 주기 기준 **380ms(약 2.6fps)**, 졸음/자리 비움/확인 후보가 있을 때만 220ms로 집중. 손 모델은 얼굴 모델 뒤에 백그라운드로 내려받아 앱을 막지 않고, 실패해도 얼굴·움직임으로 계속 판정(Face 실패는 기존처럼 재시도 안내).
- 움직임 센서: 영상을 64×48 오프스크린 캔버스로 줄여 연속 프레임 평균 밝기 차이(mean abs luma diff) → EMA → `motionScore` 0–100% (노이즈 바닥 0.8, 전체 스케일 8, 히스테리시스 8%↑ / 4%↓). 픽셀은 저장·전송하지 않음.
- 3중 판정: `presence = 얼굴 OR 손 OR 움직임`. 자리 비움 후보는 셋 다 없을 때만. 졸음 후보는 얼굴 모드(`자동`·`인강`)에서만: `eyeBlink ≥ 0.55 && 필기 움직임 없음` 또는 `고개 각도 > 25° && 움직임 < 8%`. `책상·손 전용`은 Face Landmarker 추론 자체를 생략.
- 모드별 기준 배율: `자동` ×1 / `책상·손 전용` = 졸음 없음(얼굴 미사용) / `인강` = 자리 비움 ×2, 졸음 ×1.5, 확인 카운트 ×2, 무움직임 확인 없음. `visibilitychange` 앱 이탈은 모드와 무관하게 즉시 기록.
- Soft Check: 후보가 기준(`drowsyMs` 5초/60초, `awayMs` 5초/180초, `stillMs` 10초/120초 — 자동 모드에서 얼굴/손은 있는데 움직임만 0인 경우)을 넘으면 `집중 중이신가요?` 카드(카운트다운 `softMs` 8초/30초). `공부 중이에요` 탭 → 후보 초기화 + 같은 기준만큼 유예(`confirmGraceUntil`) 후 0벌점. 무시 → 카운트다운 0초에 `졸음`/`자리 비움` 기록.
- HTTPS(GitHub Pages)에서만 카메라·wakeLock이 동작합니다. `localhost`도 보안 컨텍스트로 허용됩니다.

## 업데이트 방법

```bash
cd work/erooming-soon-gong-cam-live
# index.html / assets 수정 후
git add -A && git commit -m "..." && git push origin main
# GitHub Pages가 main 루트(/)에서 자동 배포 — 1~2분 뒤 반영
```

## 검증

`tmp/soon_gong_live/test_live_v2.py` — Playwright(mobile 390×844)로 라이브 URL에서 검증합니다: 다크 테마·앰버 로고·오렌지 버튼·3탭·수평 스크롤 없음·콘솔/페이지 에러 0건, 공부 스타일 모드 3종 전환·새로고침 유지, `HandLandmarker`+`FaceLandmarker`+움직임 센서 동시 실행, AI 센서 보기(얼굴·손·움직임·눈감김·고개·판정 이유·FPS), **부드러운 확인 카드**(`집중 중이신가요?` → `공부 중이에요` 무벌점 취소 / 무시 시 `자리 비움` 전환), 움직임만 있을 때 착석 유지(3중 OR), 기존 흐름(시작 → 졸음 시뮬레이션 → visibility 앱 이탈 → 복귀 배너 → 오탐 보정 → 결과지 → 카카오시트 → PNG 저장)을 확인합니다. 실행 시 Chromium에 `--use-fake-device-for-media-stream` + 정지 영상(`static_cam.y4m`)을 함께 넘겨 정지 상태를 재현합니다. (구 `test_live.py`는 v1 얼굴 단독 판정 기준이라 `ai-away-auto-trigger` 체크는 v2에서 의도적으로 바뀌었습니다.)
