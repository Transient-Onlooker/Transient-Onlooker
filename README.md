# <img src="assets/portfolio-icons/profile.svg" width="28" height="28" alt="" /> Transient-Onlooker

<div align="center">

<img width="100%" alt="Profile Banner" src="https://github.com/user-attachments/assets/e1341020-7916-41a0-bead-fe3ca6030ef8" />

**Software Development · Systems Engineering · Scientific Computing**

[![Projects](https://img.shields.io/badge/Projects-333333?style=for-the-badge&logo=github&logoColor=white)](#portfolio-projects) [![Open Source](https://img.shields.io/badge/Open%20Source-333333?style=for-the-badge&logo=github&logoColor=white)](#portfolio-contribute) [![Contact](https://img.shields.io/badge/Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](#portfolio-mail)

</div>

일상에서 발견한 문제를 실제로 사용할 수 있는 소프트웨어와 하드웨어로 해결하는 개인 개발자입니다.

웹 서비스 개발과 운영, 오픈소스 기여, 시스템 설계, 하드웨어 역공학 및 과학 모델링에 관심이 있습니다. Python을 중심으로 프로젝트의 목적에 맞는 언어와 기술을 활용합니다.

---

<a id="portfolio-projects"></a>

## <img src="assets/portfolio-icons/projects.svg" width="22" height="22" alt="" /> Featured Projects

### 1. <img src="assets/portfolio-icons/calendar.svg" width="20" height="20" alt="" /> [OpenCigan](https://github.com/Transient-Onlooker/opencigan)

**학교 시간표와 급식을 한곳에서 확인하는 오픈소스 웹 서비스**

학교생활에서 필요한 정보를 편리하게 확인하기 위해 개발한 서비스입니다. 프런트엔드와 백엔드를 분리하고 Raspberry Pi와 Cloudflare를 이용해 운영합니다.

- 시간표·급식 통합 조회 및 개인화
- OpenAPI 기반 개발자 API 및 캘린더 연동
- TTL 캐시, 요청 병합, 장애 발생 시 기존 데이터 활용
- 운영 안정성 및 실기기 QA 진행 중

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![AGPL-3.0](https://img.shields.io/badge/AGPL--3.0-2563EB?style=flat-square)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-238636?style=flat-square)](https://opencigan.mcv.kr/) · [![API Documentation](https://img.shields.io/badge/API%20Documentation-2563EB?style=flat-square&logo=openapiinitiative&logoColor=white)](https://github.com/Transient-Onlooker/opencigan/blob/main/docs/api-guide.md) · [![Roadmap](https://img.shields.io/badge/Roadmap-555555?style=flat-square&logo=github&logoColor=white)](https://github.com/Transient-Onlooker/opencigan/blob/main/docs/roadmap/README.md)

### 2. <img src="assets/portfolio-icons/timer.svg" width="20" height="20" alt="" /> [YPT Web](https://github.com/Transient-Onlooker/ypt-web)

**PC와 모바일에서 사용할 수 있는 비공식 열품타 웹 클라이언트**

모바일 중심의 학습 타이머를 웹에서도 이용하기 위해 개발했습니다. 타이머 상태 동기화, 요청 중복 방지, 오류 복구와 기록의 정확성을 고려했습니다.

- 학습 타이머 및 뽀모도로
- 학습 기록 분석 및 CSV 내보내기
- Cloudflare D1 기반 세션·상태 관리
- WCAG 2.2 AA 대비 회귀 검사

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![D1](https://img.shields.io/badge/D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-238636?style=flat-square)](https://ypt.mcv.kr/) · [![Source Code](https://img.shields.io/badge/Source%20Code-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Transient-Onlooker/ypt-web)

### 3. <img src="assets/portfolio-icons/notes.svg" width="20" height="20" alt="" /> [NoteRelay](https://github.com/Transient-Onlooker/tg-note-agent-web)

**Telegram과 Web을 연결하는 개인 기록 및 작업 관리 시스템**

빠르게 수집한 기록을 웹에서 체계적으로 정리하는 개인용 Workspace입니다. 입력 원문과 관리 데이터를 분리하여 기록을 보존하고, 실시간 동기화와 복원 기능을 구현했습니다.

- Telegram 기반 Quick Capture
- 프로젝트·할 일·메모·구매·3D 출력 대기열 관리
- Durable Object 및 WebSocket 기반 변경 알림
- Optimistic UI, Undo 및 삭제 복원

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white) ![Cloudflare D1](https://img.shields.io/badge/Cloudflare%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-555555?style=flat-square)

### 4. <img src="assets/portfolio-icons/plane.svg" width="20" height="20" alt="" /> [openflight4and](https://github.com/Transient-Onlooker/openflight4and)

**가상 비행 경험을 활용한 Android 집중 애플리케이션**

일반적인 집중 타이머에 공항 선택, 보딩패스, 지도 기반 비행 및 도착 기록을 결합한 Android 애플리케이션입니다.

- 대권 거리 기반 비행시간 계산
- 2D·2.5D·3D 지도 시각화
- 단계별 집중 잠금 및 보상 시스템

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

---

<a id="portfolio-contribute"></a>

## <img src="assets/portfolio-icons/contribute.svg" width="22" height="22" alt="" /> Open Source Contributions

외부 오픈소스 프로젝트의 기능 개선과 오류 수정에 참여하고 있습니다.

| Project | Contribution | Pull Request |
|---|---|---|
| [OpenCodex](https://github.com/lidge-jun/opencodex) | 지원 모델에 대한 Flex 서비스 티어 선택 기능 | [#7534](https://github.com/lidge-jun/opencodex/pull/7534) · ![Merged](https://img.shields.io/badge/Merged-8250DF?style=flat-square&logo=git&logoColor=white) |
| OpenCodex | Antigravity ACP 작업 위임 기능 | [#9522](https://github.com/lidge-jun/opencodex/pull/9522) · ![Open](https://img.shields.io/badge/Open-238636?style=flat-square&logo=github&logoColor=white) |
| [Tokscale](https://github.com/junhoyeo/tokscale) | OpenCodex 요청의 실제 모델별 사용량 귀속 | [#1400](https://github.com/junhoyeo/tokscale/pull/1400) · ![Merged](https://img.shields.io/badge/Merged-8250DF?style=flat-square&logo=git&logoColor=white) |
| [HoDoKu Revisited](https://github.com/ntropey/hodoku_revisited) | 단축키 및 384px 감열 프린터 출력 기능 | [#68](https://github.com/ntropey/hodoku_revisited/pull/68) · [#80](https://github.com/ntropey/hodoku_revisited/pull/80) · [#82](https://github.com/ntropey/hodoku_revisited/pull/82) · ![Merged](https://img.shields.io/badge/Merged-8250DF?style=flat-square&logo=git&logoColor=white) |
| [pycomcigan](https://github.com/hegelty/pycomcigan) | 프로토콜 변경 대응 및 학교 검색·시간표 조회 복구 | [#12](https://github.com/hegelty/pycomcigan/pull/12) · [#16](https://github.com/hegelty/pycomcigan/pull/16) · ![Merged](https://img.shields.io/badge/Merged-8250DF?style=flat-square&logo=git&logoColor=white) |

---

## <img src="assets/portfolio-icons/engineering.svg" width="22" height="22" alt="" /> Engineering & Research

소프트웨어뿐 아니라 물리적 시스템과 수학적 모델을 다루는 프로젝트도 진행합니다.

### 5. <img src="assets/portfolio-icons/remote.svg" width="20" height="20" alt="" /> [AppleRemoteWin](https://github.com/Transient-Onlooker/AppleRemoteWin)

**Bluetooth LE / HID Reverse Engineering**

Apple Siri Remote 3세대(A2854)를 Windows 마우스 입력 장치로 사용하기 위한 오픈소스 포팅 및 역공학 실험입니다.

Linux/BlueZ를 이용한 입력 데이터 분석, Windows BLE/GATT 연결 및 HID 입력 처리를 탐구하고 있습니다. 실제 Windows 환경에서 마우스 입력 동작을 확인했으며 연결 안정성은 추가 검증이 필요한 단계입니다.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![BLE](https://img.shields.io/badge/BLE-0082FC?style=flat-square&logo=bluetooth&logoColor=white) ![HID](https://img.shields.io/badge/HID-555555?style=flat-square)

### 6. <img src="assets/portfolio-icons/cube.svg" width="20" height="20" alt="" /> [BlocksTL](https://github.com/Transient-Onlooker/BlocksTL)

**Computational Geometry / 3D Printing**

STL 모델을 조립식 블록으로 분할하고 결합 핀과 소켓을 생성하는 브라우저 기반 도구입니다.

원본 Triangle Mesh를 유지하면서 WebAssembly 기반 Boolean 연산과 단면 검증을 수행합니다. 모든 연산은 사용자 기기에서 처리되며 STL 파일을 서버에 업로드하지 않습니다.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-333333?style=flat-square&logo=threedotjs&logoColor=white) ![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white) ![Web Worker](https://img.shields.io/badge/Web%20Worker-555555?style=flat-square)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-238636?style=flat-square)](https://transient-onlooker.github.io/BlocksTL/)

### 7. <img src="assets/portfolio-icons/chart.svg" width="20" height="20" alt="" /> SIR Model Series

**Mathematical Modeling / Numerical Simulation**

전염병 확산 현상을 서로 다른 수학적 모델과 수치해석 방법으로 구현한 탐구 프로젝트입니다.

| Implementation | Method |
|---|---|
| [SIR Classic](https://github.com/Transient-Onlooker/sir-model-classic) | 격자 기반 확률적 개체 모델 |
| [SIR Differential Equations](https://github.com/Transient-Onlooker/sir-model-differential-equations) | SciPy 기반 연립미분방정식 |
| [SIR Web](https://github.com/Transient-Onlooker/sir-model-diff-web) | TypeScript 및 Runge-Kutta 4차 적분 |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-238636?style=flat-square)](https://sir-model.mcv.kr/)

---

## <img src="assets/portfolio-icons/tools.svg" width="22" height="22" alt="" /> Languages & Technologies

| Category | Technologies |
|---|---|
| <img src="assets/portfolio-icons/code.svg" width="16" height="16" alt="" /> Primary Language | Python |
| <img src="assets/portfolio-icons/monitor.svg" width="16" height="16" alt="" /> Other Languages | TypeScript, Kotlin, C#, Rust, <img src="https://cdn.simpleicons.org/openjdk/808080" width="16" height="16" alt="Java" /> Java, <img src="https://cdn.simpleicons.org/go/808080" width="16" height="16" alt="Go" /> Go |
| <img src="assets/portfolio-icons/web.svg" width="16" height="16" alt="" /> Web & App | React, Svelte, <img src="https://cdn.simpleicons.org/vite/808080" width="16" height="16" alt="Vite" /> Vite, Jetpack Compose |
| <img src="assets/portfolio-icons/cloud.svg" width="16" height="16" alt="" /> Backend & Infrastructure | Cloudflare, Firebase, Hono, Raspberry Pi, <img src="https://cdn.simpleicons.org/linux/808080" width="16" height="16" alt="Linux" /> Linux |
| <img src="assets/portfolio-icons/math.svg" width="16" height="16" alt="" /> Scientific Computing | NumPy, SciPy, Matplotlib |
| <img src="assets/portfolio-icons/engineering.svg" width="16" height="16" alt="" /> Engineering | <img src="https://cdn.simpleicons.org/autodesk/808080" width="16" height="16" alt="Fusion 360" /> Fusion 360, BLE, HID, 3D Printing |
| <img src="assets/portfolio-icons/tools.svg" width="16" height="16" alt="" /> Development Tools | <img src="https://cdn.simpleicons.org/git/808080" width="16" height="16" alt="Git" /> Git, <img src="https://cdn.simpleicons.org/githubactions/808080" width="16" height="16" alt="GitHub Actions" /> GitHub Actions, Codex CLI, Antigravity, OpenCodex |

---

<details>
<summary><b><img src="assets/portfolio-icons/folder.svg" width="16" height="16" alt="" /> Other Projects</b></summary>

| Project | Description |
|---|---|
| <img src="assets/portfolio-icons/music.svg" width="16" height="16" alt="" /> [MinimalMP3](https://github.com/Transient-Onlooker/MinimalMP3) | LG V30을 음악 플레이어로 활용하기 위한 Android 런처 |
| <img src="assets/portfolio-icons/book.svg" width="16" height="16" alt="" /> [se3cdocs](https://github.com/SE3C/se3cdocs) | 항공우주 동아리 문서 포털 |
| <img src="assets/portfolio-icons/monitor.svg" width="16" height="16" alt="" /> [temp-nvidiasetup](https://github.com/Transient-Onlooker/temp-nvidiasetup) | NVIDIA GPU 환경 설치 및 검증 자동화 |
| <img src="assets/portfolio-icons/steps.svg" width="16" height="16" alt="" /> [step-only-android](https://github.com/Transient-Onlooker/step-only-android) | 오프라인 만보기 애플리케이션 |
| <img src="assets/portfolio-icons/robot.svg" width="16" height="16" alt="" /> [tg-note-agent](https://github.com/Transient-Onlooker/tg-note-agent) | NoteRelay의 초기 Telegram 에이전트 프로토타입 |
| <img src="assets/portfolio-icons/plug.svg" width="16" height="16" alt="" /> [ESP32 Ceiling Fan](projects/ceiling-fan/README.md) | IR/RF 기반 실링팬 제어 실험 |

</details>

<details>
<summary><b><img src="assets/portfolio-icons/flask.svg" width="16" height="16" alt="" /> Archived & Experimental Projects</b></summary>

과거의 프로젝트와 실험 기록을 보존하고 있습니다.

**<img src="assets/portfolio-icons/math.svg" width="16" height="16" alt="" /> Scientific Computing**

- [SIR Classic](https://github.com/Transient-Onlooker/sir-model-classic)
- [SIR Differential Equations](https://github.com/Transient-Onlooker/sir-model-differential-equations)
- [SIR Web](https://github.com/Transient-Onlooker/sir-model-diff-web)
- [Rocket 3D](https://github.com/Transient-Onlooker/rocket-3d-4all)
- [OpenJacks](https://github.com/Transient-Onlooker/openjacks)

**<img src="assets/portfolio-icons/bolt.svg" width="16" height="16" alt="" /> Automation & Productivity**

- [AutoOMR](https://github.com/Transient-Onlooker/autoomr)
- [NewOMR](https://github.com/Transient-Onlooker/newomr)
- [HWPXport](https://github.com/Transient-Onlooker/HWPXport)
- [Dapji Maker](https://github.com/Transient-Onlooker/dapji-maker)
- [Personnel Management](https://github.com/Transient-Onlooker/personnel-management-spreadsheet)
- [Inventory Management](https://github.com/Transient-Onlooker/inventory-management-spreadsheet)
- [Golf Schedule Generator](https://github.com/Transient-Onlooker/golf-schedule-generator)

**<img src="assets/portfolio-icons/robot.svg" width="16" height="16" alt="" /> AI & Language Tools**

- [ChatGPT Vocabulary Generator — Go](https://github.com/Transient-Onlooker/chatgpt-vocab-generator)
- [ChatGPT Vocabulary Generator — Wails](https://github.com/Transient-Onlooker/chatgpt-vocab-generator-wails)
- [ChatGPT Vocabulary Generator — Python](https://github.com/Transient-Onlooker/chatgpt-vocab-generator-python)
- [Gemini Vocabulary Generator](https://github.com/Transient-Onlooker/gemini-vocab-generator)
- [WorldWords](https://github.com/Transient-Onlooker/WorldWords)

**<img src="assets/portfolio-icons/search.svg" width="16" height="16" alt="" /> Other Experiments**

- [Seoul 3D Metro Map](https://github.com/Transient-Onlooker/seoul3dmetromap)
- [Siri Remote for Windows](https://github.com/Transient-Onlooker/siri-remote-for-windows)
- [Music Box Score Converter](https://github.com/Transient-Onlooker/music-box-score-converter)
- [Chat Application](https://github.com/Transient-Onlooker/chat-application)
- [Arcacon Downloader](https://github.com/Transient-Onlooker/arcacon-downloader)
- [Maps 3D Bug Reproduction](https://github.com/Transient-Onlooker/map3d-bug)
- [Kim Game](https://github.com/Transient-Onlooker/kim-game)
- [SAT](https://github.com/Transient-Onlooker/sat)

</details>

<details>
<summary><b><img src="assets/portfolio-icons/chart.svg" width="16" height="16" alt="" /> GitHub Activity & Stats</b></summary>

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Transient-Onlooker&theme=tokyo-night&hide_border=true&area=true)

[![Tokscale Stats](https://tokscale.ai/api/embed/Transient-Onlooker/svg?compact=1)](https://tokscale.ai/u/Transient-Onlooker)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Transient-Onlooker&layout=donut&theme=codeSTACKr)

</details>

---

## <img src="assets/portfolio-icons/idea.svg" width="22" height="22" alt="" /> Interests

항공우주공학 · 제어공학 · 시스템 설계 · AI Agents · Open Source · 하드웨어 역공학 · 수치 시뮬레이션

<a id="portfolio-mail"></a>

## <img src="assets/portfolio-icons/mail.svg" width="22" height="22" alt="" /> Contact

[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:junuh145858@gmail.com)

---

> **0.1%의 창의적 인간이 미래를 발명하고, 0.9%의 통찰력 있는 인간이 그것을 사업화하며, 99%의 잉여인간은 역사의 변화를 모른 채 따라갈 뿐이다. (제레미 리프킨)**
