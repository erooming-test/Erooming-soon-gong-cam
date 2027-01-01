# 이루밍 순공 캠 LIVE

**인생은 속도보다 방향** — 이루밍스터디카페의 온디바이스 AI 순공 타이머 (Phase 2 · GitHub Pages 공개 HTTPS · v2.6 기울어진 폰 정방향 감지 · 점수 표시 · 90° 회전 보정 · 책 보기 보호 · 다른 폰 감지 · 1탭 확인 · 5분 유예 · 자동 카메라 · 가로모드 2단 · 진동 세기)

- 라이브 URL: https://erooming-test.github.io/Erooming-soon-gong-cam/
- 저장소: https://github.com/erooming-test/Erooming-soon-gong-cam
  - 저장소 이름이 `Erooming-soon-gong-cam`(대문자 E)이라 Pages 경로도 대소문자를 구분합니다. 소문자 경로(`/erooming-soon-gong-cam/`)는 404입니다.
  - GitHub Pages 설정: `main` 브랜치 / `(root)` (Deploy from a branch)
- 구성: `index.html` (단일 파일 앱) + `assets/` (공식 로고) + `README.md`

## 핵심 원칙

- **영상 전송 0건 · 본인만 보기** — 카메라 영상은 폰 브라우저 안에서만 쓰이고 서버로 올라가지 않습니다. AI 판정은 MediaPipe `FaceLandmarker` + `HandLandmarker` + 64×48 프레임 움직임 비교(`motionScore`)가 기기 안에서 실행합니다(온디바이스). 학습 기록은 이 브라우저의 `localStorage`에만 남습니다.
- **3중 판정 엔진 (v2)** — 착석은 `얼굴 OR 손 OR 움직임` 중 하나라도 있으면 유지(턱 괴고 공부·손으로 얼굴 가림에도 자리 비움 오탐 없음). 자리 비움은 세 신호가 모두 `awayMs`(체험 5초 · 실전 180초) 넘게 없을 때만 후보가 됩니다.
- **졸음은 고개 숙임만으로 판단하지 않음** — (눈 감김 지속 + 강한 필기 움직임 없음) 또는 (고개 깊게 숙임 + 움직임 거의 없음)일 때만 졸음 후보. 눈 감김은 blendshape(어느 한쪽 ≥ 0.42 또는 평균 ≥ 0.38)와 눈꺼풀 랜드마크 EAR(평균 < 0.21 또는 최소 < 0.19) 이중으로 판정해 45° 위 대각선 구도에서도 잡고, 손이 화면에 걸쳐 있기만 해서는(움직임 0%) 눈 감김 판정을 지우지 않습니다(v2.1).
- **부드러운 확인(Soft Check) — 기록 전 1탭 확인** — 졸음·자리 비움·장시간 무움직임 후보가 기준을 넘으면 바로 벌점을 남기지 않고 앰버색 카드 `"집중 중이신가요?"` + 카운트다운(체험 8초 · 실전 30초)을 먼저 띄웁니다. 주황 버튼 `공부 중이에요`를 누르면 기록 없이(0벌점) 깔끔하게 초기화되고, 무시하면 카운트다운 0초에 졸음/자리 비움으로 기록됩니다.
- **무인 시스템** — 앱 안 관리자 채팅·호출 버튼은 없습니다. 매장 문의는 **지점별 카카오톡 비즈채널**로 바로 연결됩니다(v2.2). 등록 지점은 3곳뿐입니다.
  - `고양화정역점` — 채팅 `https://pf.kakao.com/_UwxjzX/chat` · 채널 `https://pf.kakao.com/_UwxjzX` · `@이루밍스터디카페_고양화정역점`
  - `인천호구포역점` — 채팅 `https://pf.kakao.com/_KTJXX/chat` · 채널 `https://pf.kakao.com/_KTJXX` · `@이루밍스터디카페_인천호구포역`
  - `인천용현점(워크라운지)` — 채팅 `https://pf.kakao.com/_BahNX/chat` · 채널 `https://pf.kakao.com/_BahNX` · `@이루밍스터디라운지_인천용현점`
  - 진입: `?store=hwajeong|hogupo|yonghyeon`(대소문자 무시, `branch` 별칭 허용) → 자동 선택 후 `localStorage` 유지. 드롭다운에서 직접 고르거나 `지점 선택 안 함`으로 해제할 수 있고, **미선택 상태에서는 문의 버튼이 카톡으로 나가지 않고 지점 선택 시트만 엽니다.** 안내 탭 `📍 지점별 QR 접속 링크`(접힘)에서 지점별 QR용 주소를 복사할 수 있습니다.
- **BYOD 전략** — `visibilitychange` 앱 이탈 감지 + `navigator.wakeLock` 화면 켜짐 유지.
- **공부 시작 시 카메라 자동 켜기 (v2.3)** — `공부 시작` 버튼 바로 아래 빠른 설정 카드의 토글(기본 ON, `settings.autoCam`, `localStorage` 유지). 토글이 ON이고 카메라가 꺼져 있을 때 `공부 시작`을 누르면 `startCamera()`를 자동 호출하고, 이미 켜져 있거나 준비 중이면 중복 호출하지 않습니다. 카메라 권한 거부·장치 없음 등으로 실패해도 공부 타이머는 정상 진행되고 친절한 안내만 띄웁니다. 토글이 OFF면 자동 실행하지 않습니다. `종료` 시 카메라 동작은 기존과 동일.
- **가로모드 2단 레이아웃 (v2.3)** — `@media (orientation: landscape) and (max-height: 640px)`(모바일 844×390 · 태블릿 1024×600). 왼쪽 컬럼(약 40%)에 콤팩트 헤더·과목·순공 타이머·`공부 시작/휴식하기/오늘 마치기` 버튼·자동 카메라 토글·진동 세기가 들어가고, 오른쪽 컬럼(약 60%, `position: fixed`)에 라이브 카메라 카드가 가용 세로 높이를 꽉 채워 고정됩니다(`#camDiagPill` · 카메라 켜기/끄기 버튼 포함). 세로모드는 v2.2 디자인 그대로.
- **진동 알림 세기 (v2.3)** — 웹 표준 `navigator.vibrate`는 모터 세기(진폭)를 조절할 수 없어 패턴·길이로 체감을 조절합니다. 빠른 설정에서 `끔`/`약`/`보통`/`강` 4버튼 + `테스트` 버튼, 기본값은 스터디카페 에티켓을 위해 조용한 **`약`**. `'off'` 진동 없음 · `'weak'` `[150]` · `'normal'` `[200, 100, 200]` · `'strong'` `[320, 120, 320]`(2회). 기존 알림 호출(졸음·자리 비움·앱 이탈 기록, 부드러운 확인 카드, 복귀, 확인 탭)은 모두 `triggerVibration()` 공용 함수를 거치며, 안내 문구 `조용한 매장에서는 '약' 또는 '끔'을 추천해요.` 를 표시합니다. 미지원 브라우저/iOS에서는 “이 기기·브라우저는 진동을 지원하지 않아 화면 알림으로 대신 알려드려요” 한 줄 안내.
- **다른 폰 감지 (v2.4)** — MediaPipe `ObjectDetector`(`efficientdet_lite0`, `categoryAllowlist: ['cell phone']`, 모델 문턱 `detectFloor 0.05`, 앱 판정 문턱 `scoreThreshold 0.35` — v2.6에서 0.45 → 0.35로 낮춤)를 기존 `@mediapipe/tasks-vision@0.10.18` 번들에 추가해 **손에 든 다른 스마트폰**을 기기 안에서 판정합니다. 추론은 **약 1초(1Hz, `inferMs 1000`)** 주기로만 돌려 발열·배터리를 아끼고, 모델(약 7.25MB)은 카메라를 켜면 백그라운드로 내려받으며 **실패해도 얼굴·손·움직임 판정은 그대로** 이어집니다(안내 토스트 `다른 폰 감지 모델을 불러오지 못해 기존 감지 모드로 진행해요`). `빠른 설정` 카드의 `다른 폰 감지` 토글(기본 ON, `settings.phoneDetect`, `localStorage`)로 끌 수 있고, 끄면 추론을 멈추고 후보·확인 카드를 정리합니다.
  - 유지 기준: `cell phone` 연속 감지 **체험 5초 · 실전 20초** → 1탭 확인 카드 `스마트폰이 감지됐어요` + `공부용(사전·인강)이면 탭해 주세요` + 버튼 2개(`공부용이에요` / `잠시 쉬기`) + `triggerVibration()`(진동 세기 설정 적용). 카운트다운 **체험 8초 · 실전 30초**(`MODES.*.softMs`), 응답이 없으면 **`폰 사용` 상태로 기록**(순공 일시정지 + 이벤트 로그 + `phoneUnanswered` +1).
  - `공부용이에요` 1탭 → **유예(쿨다운)만 부여: 체험 30초 · 실전 300초(5분)**, 기록·벌점 없음, 유예 중 재알림 없음, 유예가 끝나고도 계속 잡히면 다시 확인 카드. `잠시 쉬기`는 `휴식`으로 전환(벌점 아님).
  - 폰을 내려놓아 **2.5초 이상 미감지**(`missResetMs 2500`)면 후보·유예를 초기화(다시 들면 처음부터). 카드 표시 중 내려놓아도 미응답으로 세지 않고 카드만 닫힘.
  - 표시: 센서 패널 `다른 폰 감지` 행(`감지 없음 (최고 12%)` / `감지됨 82% · 3.2/5.0초` / `감지됨 71% · 2.5/5.0초 · 회전 90°` / `유예 중 294초 · 최고 71%` / `OFF` / `모델 오류 · 기존 감지로 진행`), 1초 진단 배지 접미(`정면 OK · 폰 감지` / `폰 유예`), 카메라 미리보기 위 얇은 경고 뱃지(`📱 다른 폰 감지 · 확인 필요`), 오늘 결과지 `폰 감지 확인 N회 (공부용 X / 미응답 Y)` 요약 카드(`S.phoneStats`, `localStorage` 유지).
  - 검증 훅: `__SG.phoneDetect()`, `setPhoneDetect(on)`, `phoneState()`(누적: `stats.checks/studyConfirmed/unanswered` = `phoneChecks/phoneStudyConfirmed/phoneUnanswered`, 추가: `lastScore/lastScorePct/rotated/rotDeg`), `injectPhoneSample(detected, score, dt)`, `phoneConfig()`, `phoneCanvasRot()`, `phoneUprightFrame(v, deg)`, `phoneSensorText()`, `phoneReset()`.
- **기울어진 폰 정방향 감지 + 점수 표시 (v2.6, 2027-01-01 제보)** — `이정도로 핸드폰이 나오는데도 폰 감지가 안되는데` 제보(자동 화면 회전 OFF + 가로 거치 네이비 갤럭시 폴드, 화면 상단 `측면 모드(가까운 눈) · 회전 보정`, 프리뷰 크롭 781×586)로 실측한 결과, `efficientdet_lite0`은 **눕은 폰을 잘 못 잡았습니다**. 같은 프레임을 VIDEO 모드 640×480으로 넣은 `cell phone` 최고 점수:
  - 원본 그대로(roll −78°) **0.56** → 화면을 정방향으로 되돌린 캔버스(시계 +90°) **0.71**
  - 다만 눈 선(33→263)에서 잰 `-roll` 그대로인 78°로 돌리면 얼굴 기울기만큼 덜 돌아 **0.49**에 그침. 각도 스윕(0→180°)에서 90°가 봉우리(86° 0.68 · 90° 0.71 · 94° 0.53 · 100° 0.13)
  - 따라서 `phoneRotCandidates()`가 ① 가장 가까운 **90° 배수(스냅)** 후보를 먼저, ② 각도 차가 8° 넘고 문턱 미만으로 끝났을 때만 `-roll` 원각도 후보를 추가(1Hz당 최대 2회, 찾으면 조기 종료). `|rollDeg| ≥ 25°`(=`ROLL.tilt`)일 때만 회전, `phone.rollMemDeg/rollMemAt`으로 얼굴이 잠깐 사라져도 4초(`rotKeepMs`)는 마지막 기울기를 기억합니다. 기울기를 모르면(책상·손 전용 모드 등) raw 프레임만 사용 — 근거 없이 90° 회전만 해 보면 폰 없는 매장 장면(`fp_3796`, 모니터·태블릿)도 **0.72 오탐**이 나서, 기울기 근거 없는 회전 스캔은 하지 않습니다.
  - `phoneUprightFrame(v, rotDeg)`: 오프스크린 캔버스(긴 변 480px, 검은 배경, 회전 후 바운딩 박스 크기)에 `ctx.rotate(rotDeg)` 후 `drawImage(video)` → `ObjectDetector.detectForVideo(canvas, ts)`. 1Hz 추론 때만 그립니다.
  - 문턱·표시: 모델은 `detectFloor 0.05`부터 돌려주고 앱이 `scoreThreshold 0.35` 이상만 '감지'로 채택. 문턱 미만이어도 `phone.lastScore`를 매 추론마다 갱신해 센서 행에 `감지 없음 (최고 12%)`처럼 항상 최고 점수가 보입니다. 오탐 실측(폰 없는 매장 사진 8장, 정방향·±90° 회전): 정방향 최고 **0.20**(모니터 장면), 나머지 0.14 이하. 대조군 정방향 폰 0.74.
- **얼굴 기울기(roll) 자동 보정 + 책 보기 보호 (v2.5)** — 안드로이드 자동 화면 회전을 끈 채 **세로모드 앱에서 폰을 가로(90° 회전)로 거치**해도 얼굴이 기울어진 채 오판하지 않습니다. 두 눈 외측(`lm[33]`·`lm[263]`) 벡터의 각도로 `rollDeg`를 구해(미러링으로 `dx<0`이면 (-90°, 90°]로 접어 `mirrored` 처리) 모든 랜드마크를 눈 중심 기준으로 역회전(`rotateLm`)한 정렬 좌표계에서 `yawGeometry` · `eyeAsym` · `eyeSpanRatio` · `EAR`(2D 유클리드 거리 비라 회전 불변) · `pitch`를 계산합니다. 정렬 좌표에서는 두 눈이 항상 수평·좌(33)→우(263) +x입니다. `|rollDeg| ≥ 25°`이면 센서 `구도`에 `· 기울기 62°`, 1초 진단 배지에 `· 회전 보정`이 붙습니다.
  - **아래 응시 vs 진짜 눈 감김** — MediaPipe `eyeLookDownLeft/Right` blendshape 평균(측면 모드면 가까운 눈)이 `0.35` 이상이면 책·노트를 내려다보는 **독서 보호**로 보고, 윗눈꺼풀이 내려와 올라간 `eyeBlink(0.40~0.55)`·`EAR(0.19)`로는 졸음으로 판정하지 않습니다. 독서 보호 중에는 **완전히 감았을 때만**(`blink ≥ 0.72 AND EAR < 0.14`, 측면은 가까운 눈 기준 AND) 눈 감김으로 인정합니다. `lookDown < 0.35`(수평 응시)에서는 기존 v2.1~v2.4 FRONT/SIDE 이중 판정 그대로입니다. 센서 패널 `눈 감김`에는 `· 독서 보호`(미터는 0.72 기준), 별도 `아래 시선 50% (L50/R50) · 독서 보호 (완전 감김만 졸음)` / `수평 응시` 줄, EAR 닫힘 기준 `< 0.14` 표시.
  - 거치 팁: `💡 자동 화면 회전을 끄고 폰을 옆으로 거치해도 각도를 자동 보정해요. 좌·우 모서리에 두면 조명 역광도 피할 수 있어요.`
  - 검증 훅: `__SG.rollGeometry(lm)`, `rotateLm(lm)`, `faceRoll(lm)`, `lookDown()`, `eyeDecision(o)`, `processFace(res)`, `resetFace()`.
- **AI 오탐 보정** — 이탈·방해 이벤트마다 `오탐 · 순공 유지` 토글로 집중도·합계·학부모 요약·PNG를 즉시 재계산하고 저장합니다.

## 기능

| 탭 | 내용 |
|---|---|
| `순공 캠` | 과목 선택, 오늘 순공 링(Ring)과 집중도, 공부 시작/휴식/마치기, **빠른 설정(공부 시작 시 카메라 자동 켜기 토글·진동 알림 세기 끔/약/보통/강 + 테스트·다른 폰 감지 토글 기본 ON)**, 전면 카메라 미리보기(보임·어둡게·숨김 + 다른 폰 감지 경고 뱃지), **공부 스타일 모드 3종**(`자동 (45° 추천)` = 얼굴+손+움직임, `책상·손 전용` = 얼굴 추론 생략·손+움직임만, `인강 모드` = 얼굴+움직임·느슨한 기준 / `localStorage` 저장), 온디바이스 AI 3중 판정(졸음·자리 비움·공부 중) + **부드러운 확인 카드**(`집중 중이신가요?` → `공부 중이에요`) + **다른 폰 감지 확인 카드**(`스마트폰이 감지됐어요` → `공부용이에요`/`잠시 쉬기`), **실시간 1초 진단 배지**(`정면 OK` · `측면 모드(가까운 눈)` · `얼굴 미감지` · `조명 어두움` · `역광 주의` · `조명 너무 밝음` + `· 회전 보정`(v2.5) + `· 폰 감지` / `· 폰 유예`), 거치 팁 1줄(자동 화면 회전 OFF + 가로 거치 안내), 실시간 AI 센서 수치(얼굴 · 손 · 움직임 % · 눈 감김 % 좌/우(+ 독서 보호) · EAR(+아래 시선) · 고개 각도 · **구도(정면/측면 + yaw° + 기울기°)** · **밝기(평균/얼굴)** · **다른 폰 감지** · 판정 이유 · 추론 fps), 감지 민감도(체험 5초·5초·확인 8초 / 실전 60초·180초·확인 30초), 집중 잠금 설정, 수동 시뮬레이션, **내 지점 드롭다운 + 지점별 카톡 문의 버튼** |
| `오늘 결과지` | 집중도 %, 순공·휴식·이탈 합계, **다른 폰 감지 확인 요약(`폰 감지 확인 N회 (공부용 X / 미응답 Y)`)**, 이탈 내역 + `오탐 · 순공 유지` 토글, 오늘의 흐름 타임라인, 학부모님 전달용 요약(복사·PNG 저장), 이번 주 과목별 스택 차트(데모 샘플 데이터), 오늘 기록 초기화(2단계 확인) |
| `안내` | 개인정보 원칙, 사용 순서(다른 폰 감지 포함), BYOD 팁, 지점별 카카오톡 문의 · 지점 정보/변경 시트, **지점별 QR 접속 링크**(접힘, 링크 복사), 1단계 미니앱(`pickle://mini-app?id=865bd84f-7fd7-4f95-898f-3ec8eff00ace`) 링크 |

## 디자인 토큰

- 매트 다크: `--bg #0F1115` · `--surface #161A22` · `--surface-2 #1E2430` · `--border rgba(255,255,255,0.08)` · `--text #F3F4F6` · `--text-muted #9CA3AF`
- 이루밍 에너지틱 오렌지(매장 간판 실측 색 기준): `--accent #EE7F0B` · hover `#FF9F2E` · pressed `#C96806` · tint `rgba(238,127,11,0.16)`
- 상태 색: 공부 중 `#22C55E` · 졸음 `#F59E0B` · 폰 사용/앱 이탈 `#EF4444` · 자리 비움 `#38BDF8` · 휴식 `#94A3B8`
- 모바일 우선(390–430px, 데스크톱에서는 중앙 정렬), `env(safe-area-inset-bottom)`, Pretendard(CDN) + 시스템 한글 폴백, `tabular-nums`, 터치 타깃 44px 이상.

## 로고 에셋

- `assets/logo-on-dark.png` — 원본 공식 로고(다크 배경 `#0E1014`, 644×171). `tmp/logo_on_dark.png`에서 그대로 복사.
- `assets/logo-on-dark-amber.png` — 원본 로고의 형태·글자는 그대로 두고 배경을 투명으로, 전경 색만 매장 간판의 앰버 오렌지(`#F08418`)로 맞춘 표시용 버전(644×171 RGBA). 헤더·안내·PNG 결과지에 사용해 `#0F1115`/`#161A22` 다크 배경 위에 자연스럽게 얹힙니다.

## 기술

- 단일 `index.html` (빌드 없음). 외부 의존: Pretendard CDN, `@mediapipe/tasks-vision@0.10.18` (jsDelivr `vision_bundle.mjs` + `wasm`), `face_landmarker.task` (float16, 약 3.7MB), `hand_landmarker.task` (float16, 약 7.8MB), `efficientdet_lite0.tflite`(object_detector/float16/1, 약 7.25MB — v2.4 다른 폰 감지, 모두 Google Storage, 200·CORS 확인).
- **다른 폰 감지(v2.4, v2.6 보정)**: `ObjectDetector.createFromOptions(fileset, { baseOptions:{ modelAssetBuffer, delegate:'GPU'→CPU 폴백 }, runningMode:'VIDEO', categoryAllowlist:['cell phone'], scoreThreshold:0.05(= detectFloor), maxResults:3 })` — 모델은 0.05부터 돌려주고 앱이 0.35 이상을 '감지'로 채택. 추론 루프(`inferTick`)에서 `phone.lastInferAt` 기준 **1000ms 간격으로만** `phoneDetectTick(video)` 호출(약 1Hz). `phoneRotCandidates()`가 돌릴 각도 후보(스냅 90° → 필요 시 `-roll` 원각도)를 주면 `phoneUprightFrame(v, deg)`가 오프스크린 캔버스(긴 변 480px)에 돌려 그린 프레임을 넘기고, 없으면 raw `<video>`를 그대로 넘김. `categoryName === 'cell phone'` 최고 점수 `score`를 `phoneApplySample(score >= 0.35, score, stepMs)`로 넘겨 `phone.lastScore`에 항상 남김. 판정·후보·유예는 전용 시계 `phoneNow() = Date.now() + phone.offset`으로 관리해 `injectPhoneSample(det, score, dt)` 검증을 빠르게 돌릴 수 있음. 모델 로딩에 실패했을 때·`settings.phoneDetect === false`일 때는 `detectForVideo`를 호출하지 않음.
- **v2.6 기울어진 프레임 정방향 보정**: `faceRoll(lm).rawDeg`(접기 전 `atan2` 각도, −180°~180°)를 `ai.rollRawDeg`로 보존. `phoneRotCandidates()`는 `|rollDeg| ≥ ROLL.tilt(25°)`일 때 ① `-round(roll/90)*90`(스냅) ② 각도 차 > 8°이고 ①이 문턱 미만이면 `-rawDeg`(연속)를 후보로 돌려준다. `phoneUprightFrame(v, deg)`는 회전 후 바운딩 박스×`min(1, 480/긴변)` 크기의 캔버스에 검은 배경 → `translate(중심)·rotate(rad)·scale·drawImage(video)` → `ctx.setTransform(1,0,0,1,0,0)` 복원. 각 후보는 `phoneInferScore(input)`로 추론하고 `score ≥ 0.35`면 조기 종료. `phone.lastRotated/lastRotDeg`가 회전 사용 여부, `phone.rollMemDeg/rollMemAt`이 4초(`rotKeepMs`) 기울기 기억.
- 카메라: `getUserMedia({ video: { facingMode: 'user', width: 640, height: 480 }, audio: false })`. 추론 루프는 목표 주기 기준 **380ms(약 2.6fps)**, 졸음/자리 비움/확인 후보가 있을 때만 220ms로 집중. 손 모델은 얼굴 모델 뒤에 백그라운드로 내려받아 앱을 막지 않고, 실패해도 얼굴·움직임으로 계속 판정(Face 실패는 기존처럼 재시도 안내).
- 움직임 센서: 영상을 64×48 오프스크린 캔버스로 줄여 연속 프레임 평균 밝기 차이(mean abs luma diff) → EMA → `motionScore` 0–100% (노이즈 바닥 0.8, 전체 스케일 8, 히스테리시스 8%↑ / 4%↓). 픽셀은 저장·전송하지 않음.
- 3중 판정: `presence = 얼굴 OR 손 OR 움직임`. 자리 비움 후보는 셋 다 없을 때만. 졸음 후보는 얼굴 모드(`자동`·`인강`)에서만: `눈 감김(eyeBlink 최대 ≥ 0.42 || 평균 ≥ 0.38 || EAR 평균 < 0.21 || 최소 < 0.19) && 움직임 < 30%(강한 필기)` 또는 `고개 각도 > 25° && 움직임 < 8%`. 손이 보이기만 하고 움직임이 없으면 눈 감김을 덮지 않음(v2.1). `책상·손 전용`은 Face Landmarker 추론 자체를 생략.
- **v2.5 회전 보정·독서 보호**: `faceRoll(lm)`이 `lm[33]`→`lm[263]` 벡터의 `atan2`로 `rollDeg`(-90°~90°, `dx<0` 미러링은 180° 접기+`mirrored`)를 구하고, `rotateLm(lm)`이 눈 중심 기준 역회전(+미러 x 반전)으로 두 눈을 수평·+x로 정렬. 정렬 좌표로 `yawGeometry`(코끝·볼·눈 비)·`eyeEar`(2D 거리 비)·`pitchRatioFromLandmarks`를 모두 계산. `eyeLookDownLeft/Right` 평균(측면은 가까운 눈) `≥ 0.35`이면 `reading`으로 보고 `eyeDecision`이 FRONT는 `blinkMax ≥ 0.72 && avgEar < 0.14`, SIDE는 `nearBlend ≥ 0.72 && nearEar < 0.14`일 때만 눈 감김(그 외에는 v2.1~v2.4 기준 그대로). 0°·30°·60°·90°·-60°·-90° 회전에서 FRONT/SIDE 판정과 EAR(오차 < 0.01)가 유지됨을 합성 3D 랜드마크로 검증.
- **v2.2 구도 자동 전환(FRONT ↔ SIDE)** — 실제 1인 부스(선반 아래 LED 바, 책상 좌·우 모서리에 비스듬히 거치) 대응. 랜드마크만으로 `yawRatio = (코끝 x − 양 볼 234·454 중앙 x) ÷ 볼 너비 절반`, `eyeAsym = 코끝~좌/우 눈 외측(33·263) 수평거리 비(작은/큰)`, `eyeSpanRatio = 좌/우 눈 너비 비(작은/큰)`를 계산(EAR·고개와 같은 3프레임 EMA 0.55).
  - **SIDE 진입**: `|yawRatio| ≥ 0.30`(약 30°↑) **또는** `eyeAsym ≤ 0.60`(약 20°↑) **또는** `eyeSpanRatio ≤ 0.62`(먼 쪽 눈 가림). **FRONT 복귀(히스테리시스)**: `|yawRatio| < 0.22 && eyeAsym > 0.68 && eyeSpanRatio > 0.72`를 모두 만족할 때만.
  - **SIDE 판정**: 먼 쪽 눈은 원근·가림으로 찌그러져 오탐이 나므로 **카메라 쪽 가까운 눈 1개**만 사용 (코끝이 쏠린 반대쪽 = 가까운 눈; `yawRatio > 0 → L(33/133)`). 가까운 눈 blendshape ≥ 0.42 또는 EAR < 0.21이면 눈 감김. 강한 필기 움직임(`motionScore ≥ 30`)만 예외, 정지한 손은 예외 아님. FRONT 모드는 v2.1 이중 판정 그대로.
  - **조명 진단**: 64×48 휘도 프레임에서 전체 평균 `meanLuma`와 얼굴 바운딩 박스 평균 `faceLuma`를 계산. `mean < 45` → `조명 어두움`, `mean > 225` 또는 `faceLuma > 235` → `조명 너무 밝음`, `faceLuma < 62 && faceLuma < mean × 0.62` → `역광 주의`.
  - **1초 진단 배지**: 미리보기 위 `#camDiagPill` — `정면 OK` / `측면 모드(가까운 눈)` / `얼굴 미감지` / `책상·손 전용 모드`에 조명 경고를 덧붙임(예: `측면 모드(가까운 눈) · 역광 주의`). 문구가 바뀌면 즉시, 같으면 1초에 한 번만 갱신.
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

`tmp/soon_gong_live/test_v21_edge.py` — v2.1 45° 눈 감김 보강(blendshape+EAR 이중 판정) 단위·클린 검증(회귀 38/38 유지).
`tmp/soon_gong_live/test_v22.py` — v2.2 검증(106항목): 합성 3D 얼굴(yaw −45°~+45°)으로 FRONT↔SIDE 전환·근접 눈 선택·히스테리시스·조명 임계값·실제 64×48 휘도 샘플·진단 배지/센서 DOM, 그리고 지점 선택(쿼리 `?store=`/`?branch=`, 대소문자, localStorage 유지, 미선택 시 오연결 0, 미등록 지점 코드 미포함, 카톡 `/chat` 새 창 열림, QR 링크)을 확인. `--live`로 라이브 sha256 일치·클린 로드 확인.

`tmp/soon_gong_live/test_v23.py` — v2.3 검증(70항목): autoCam 토글 기본 ON·안내문·`localStorage` 영속성, ON일 때 `공부 시작` → `getUserMedia` 1회 자동 호출·중복 호출 방지·권한 거부 시에도 타이머 진행 + 친절 안내, OFF일 때 미호출, 진동 4단계 패턴(`off` 미호출 · `weak` `[150]` · `normal` `[200,100,200]` · `strong` `[320,120,320]`)·`localStorage`·`triggerVibration()` 공용 함수·미지원 안내, 가로모드 844×390·1024×600에서 `공부 시작`/`휴식하기`·카메라 프리뷰가 첫 뷰포트에 동시 노출(좌표 검증)·수평 스크롤 0, 세로 390×844 회귀, v2.2 지점 3곳·카톡 링크·미등록 지점 미포함·테마·기능 보존.

`tmp/soon_gong_live/test_v24.py` — v2.4 검증(145항목): 다른 폰 감지 토글 기본 ON·안내문·`localStorage` 영속성·OFF 시 후보/카드 정리, 체험 5초 유지 → 확인 카드(문구·버튼 2개·8초 카운트다운·`triggerVibration()` 호출), `공부용이에요` 1탭 → 30초 유예(재알림 0)·만료 후 지속 감지 시 재팝업, 실전 20초 유지·30초 카운트다운·300초(5분) 유예, 미감지 2.5초↑ 시 후보·유예 초기화(카드 취소·유예 해제·재감지), 무응답 만료 → `폰 사용` 전환·`phoneUnanswered`·이벤트 로그, `잠시 쉬기` → `휴식`, 결과지 `폰 감지 확인 N회 (공부용 X / 미응답 Y)` 정확 표시·영속, 모델 CDN 200, **허위 카메라(스마트폰 사진 y4m)로 실제 `ObjectDetector` 실추론 E2E**(모델 로딩·`cell phone` 검출·자동 카드·진단 배지·경고 뱃지·8초 무응답 전환), 모델 로딩 차단 시 폴백(얼굴·손·움직임 판정 지속), 가로모드 844×390 콤팩트 확인, v2.3 회귀(가로 2단·autoCam·진동 패턴·3지점 카톡·본사/용인 미포함) 포함.

`tmp/soon_gong_live/test_v25.py` — v2.5 검증(47항목, `--live`로 라이브 sha256·클린 로드 포함): 합성 3D 얼굴을 0°·30°·60°·90°·-60°·-90° 회전·좌우 미러해도 정면 `FRONT`·30° 측면 `SIDE` 유지, `rotateLm` 두 눈 수평 정렬, EAR 최대-최소 오차 < 0.01, `rollGeometry`·`tilted`, `eyeDecision` 독서 보호 경계(`lookDown 0.35`: blink 0.48·EAR 0.19 → 눈 감김 아님 / blink 0.80·EAR 0.11 → 감지 / 수평 0.10은 기존처럼 감지 / SIDE 가까운 눈 기준 / AND 조건), 센서 패널(`눈 감김 48% (L48/R48) · 독서 보호`, `아래 시선 50% (L50/R50) · 독서 보호 (완전 감김만 졸음)`, `정면 · +0° · 기울기 62°`, `닫힘 기준 < 0.14`), 진단 배지 `정면 OK · 회전 보정`, `isDrowsyCandidate`, 새 거치 팁 문구. v2.4 회귀(`test_v24.py` 145항목)는 버전 문자열 4개를 제외한 141항목 통과.

`tmp/soon_gong_live/test_v26.py` — v2.6 검증: 실제 제보 스크린샷의 프리뷰 크롭(기울어진 폴드, 로컬 픽스처 `tmp/soon_gong_live/v26_fold_cam.y4m` — 저장소에 넣지 않음)을 허위 카메라로 넣어 **정방향 캔버스 보정으로 `cell phone` 실제 검출(0.707, 회전 90°)**·확인 카드·센서 행 점수 표시 E2E, `phoneRotCandidates()`/`phoneUprightFrame()` 단위 검증(0° → 보정 없음, −78° → [90, 78.3], 얼굴 사라짐 4초 기억, 정방향 복귀 시 해제), 문턱·`lastScore`·센서 문구(`감지 없음 (최고 12%)` / `감지됨 71% · 2.5/5.0초 · 회전 90°`), v2.5 회전 불변·독서 보호 회귀, 클린 로드 콘솔 오류 0건, `--live` sha256·라이브 클린 로드.

> v2.6 실측 기록(로컬, 2027-01-01): 제보 사진 프리뷰 크롭 781×586(`efficientdet_lite0 float16`, `categoryAllowlist ['cell phone']`) — 원본 0.539 / 640×480 VIDEO 원본 0.558 / 시계 +90° 정방향 0.707 / −78°(roll 그대로) 0.488 / +90° 반대방향 0.00. `lite2 float16`은 정방향 0.666·원본 0.514(용량 12MB)로 lite0보다 우수하지 않아 유지하지 않음. `lite0 int8`은 GPU 위임에서 비정상(0.06 이하)이라 제외. 폰 없는 매장 사진 오탐: 정방향 최고 0.195(모니터 장면), ±90° 회전 0.72(오탐) → 기울기 근거 없는 회전 스캔 금지.

`tmp/soon_gong_live/test_live_v2.py` — Playwright(mobile 390×844)로 라이브 URL에서 검증합니다: 다크 테마·앰버 로고·오렌지 버튼·3탭·수평 스크롤 없음·콘솔/페이지 에러 0건, 공부 스타일 모드 3종 전환·새로고침 유지, `HandLandmarker`+`FaceLandmarker`+움직임 센서 동시 실행, AI 센서 보기(얼굴·손·움직임·눈감김·고개·판정 이유·FPS), **부드러운 확인 카드**(`집중 중이신가요?` → `공부 중이에요` 무벌점 취소 / 무시 시 `자리 비움` 전환), 움직임만 있을 때 착석 유지(3중 OR), 기존 흐름(시작 → 졸음 시뮬레이션 → visibility 앱 이탈 → 복귀 배너 → 오탐 보정 → 결과지 → 카카오시트 → PNG 저장)을 확인합니다. 실행 시 Chromium에 `--use-fake-device-for-media-stream` + 정지 영상(`static_cam.y4m`)을 함께 넘겨 정지 상태를 재현합니다. (구 `test_live.py`는 v1 얼굴 단독 판정 기준이라 `ai-away-auto-trigger` 체크는 v2에서 의도적으로 바뀌었습니다.)
