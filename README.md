# 이루밍 순공 캠 LIVE

**인생은 속도보다 방향** — 이루밍스터디카페의 온디바이스 AI 순공 타이머 (Phase 2 · GitHub Pages 공개 HTTPS)

- 라이브 URL: https://erooming-test.github.io/Erooming-soon-gong-cam/
- 저장소: https://github.com/erooming-test/Erooming-soon-gong-cam
  - 저장소 이름이 `Erooming-soon-gong-cam`(대문자 E)이라 Pages 경로도 대소문자를 구분합니다. 소문자 경로(`/erooming-soon-gong-cam/`)는 404입니다.
  - GitHub Pages 설정: `main` 브랜치 / `(root)` (Deploy from a branch)
- 구성: `index.html` (단일 파일 앱) + `assets/` (공식 로고) + `README.md`

## 핵심 원칙

- **영상 전송 0건 · 본인만 보기** — 카메라 영상은 폰 브라우저 안에서만 쓰이고 서버로 올라가지 않습니다. AI 판정은 MediaPipe `FaceLandmarker`가 기기 안에서 실행합니다(온디바이스). 학습 기록은 이 브라우저의 `localStorage`에만 남습니다.
- **무인 시스템** — 앱 안 관리자 채팅·호출 버튼은 없습니다. 매장 문의는 카카오톡 비즈채널 링크 연결 예정(현재는 안내 시트만 표시).
- **BYOD 전략** — `visibilitychange` 앱 이탈 감지 + `navigator.wakeLock` 화면 켜짐 유지.
- **AI 오탐 보정** — 이탈·방해 이벤트마다 `오탐 · 순공 유지` 토글로 집중도·합계·학부모 요약·PNG를 즉시 재계산하고 저장합니다.

## 기능

| 탭 | 내용 |
|---|---|
| `순공 캠` | 과목 선택, 오늘 순공 링(Ring)과 집중도, 공부 시작/휴식/마치기, 전면 카메라 미리보기(보임·어둡게·숨김), 온디바이스 AI 판정(졸음·자리 비움·공부 중), 실시간 AI 센서 수치(얼굴 감지·눈 감김 %·고개 각도·추론 fps·후보 경과), 감지 민감도(체험 모드 5초·5초 / 실전 모드 60초·180초), 집중 잠금 설정, 수동 시뮬레이션(공부 중·졸음·폰 사용·자리 비움·휴식) |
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

- 단일 `index.html` (빌드 없음). 외부 의존: Pretendard CDN, `@mediapipe/tasks-vision@0.10.18` (jsDelivr `vision_bundle.mjs` + `wasm`), `face_landmarker.task` (float16, Google Storage).
- 카메라: `getUserMedia({ video: { facingMode: 'user', width: 640, height: 480 }, audio: false })`. 추론은 250ms 간격(약 4fps).
- 졸음: blendshapes `eyeBlinkLeft/Right` 평균 > 0.55 또는 랜드마크 기반 고개 각도(눈선–코끝/턱 비율, 기준선 적응형) > 25°. 자리 비움: 얼굴 미검출 지속 시간 초과.
- HTTPS(GitHub Pages)에서만 카메라·wakeLock이 동작합니다. `localhost`도 보안 컨텍스트로 허용됩니다.

## 업데이트 방법

```bash
cd work/erooming-soon-gong-cam-live
# index.html / assets 수정 후
git add -A && git commit -m "..." && git push origin main
# GitHub Pages가 main 루트(/)에서 자동 배포 — 1~2분 뒤 반영
```

## 검증

`tmp/soon_gong_live/test_live.py` — Playwright(mobile 390×844)로 라이브 URL에서 다크 테마·로고·오렌지 버튼·3탭·수평 스크롤 없음·콘솔 에러 0건, 시뮬레이션 흐름(시작 → 졸음 → visibility 앱 이탈 → 복귀 배너 → 오탐 보정 → 결과지 → 카카오시트 → PNG 저장)과 가짜 카메라를 이용한 온디바이스 MediaPipe 추론(얼굴 없음 → 자리 비움 자동 전환)을 확인합니다.
