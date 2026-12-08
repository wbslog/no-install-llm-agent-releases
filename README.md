<div align="center">

# nila (니라)

### No Install LLM Agent — 설치 없이 실행하는 로컬 AI 에이전트

**One file. Any LLM. Your whole PC.**
**파일 하나로, 원하는 LLM으로, 내 PC의 실제 작업까지.**

`v1.9.3` · 2026-12-08 · Windows x64 / ARM64 · macOS Apple Silicon / Intel

</div>

---

## ⬇ Download & Run · 다운로드 및 실행

> [!IMPORTANT]
> **설치 과정이 없습니다. 파일 하나를 받아 실행하면 끝입니다.**
> **No installer. Download one file and run it.**

### 🪟 Windows

| 내 PC · Your PC | 받을 파일 · Download |
|---|---|
| **일반 PC (Intel / AMD) — 대부분 여기** · Most PCs | **[⬇ nila-windows-x64.exe](https://raw.githubusercontent.com/wbslog/no-install-llm-agent-releases/main/releases/v1.9.3/nila-windows-x64.exe)** |
| ARM PC (Snapdragon 등) | [⬇ nila-windows-arm64.exe](https://raw.githubusercontent.com/wbslog/no-install-llm-agent-releases/main/releases/v1.9.3/nila-windows-arm64.exe) |

1. **다운로드** — 위 링크를 눌러 exe를 받습니다. · Download the exe.
2. **원하는 폴더에 저장** — 바탕 화면, 문서, USB 어디든 됩니다. 설정·대화는 exe 옆 `nila_data` 폴더에 저장됩니다. · Put it in any folder; data is kept in `nila_data` next to it.
3. **더블클릭으로 실행** — 끝입니다. · Double-click to run.

> [!WARNING]
> **"Windows의 PC 보호" (SmartScreen) 창이 뜨면 → `추가 정보` → `실행`** 을 누르세요. 처음 한 번만 필요합니다.
> If SmartScreen appears: **More info → Run anyway** (first run only).

### 🍎 macOS

| 내 Mac · Your Mac | 받을 파일 · Download |
|---|---|
| **Apple Silicon (M1 ~ M4) — 2020년 말 이후 Mac 대부분** | **[⬇ nila-1.9.3-macos-arm64.zip](https://raw.githubusercontent.com/wbslog/no-install-llm-agent-releases/main/releases/v1.9.3/nila-1.9.3-macos-arm64.zip)** |
| Intel Mac | [⬇ nila-1.9.3-macos-x64.zip](https://raw.githubusercontent.com/wbslog/no-install-llm-agent-releases/main/releases/v1.9.3/nila-1.9.3-macos-x64.zip) |

> 내 Mac 확인 ·  메뉴 → **이 Mac에 관하여** → `칩: Apple M…` 이면 Apple Silicon, `프로세서: Intel…` 이면 Intel
> Check:  menu → **About This Mac** — `Chip: Apple M…` = Apple Silicon, `Processor: Intel…` = Intel

1. **다운로드** — 내 Mac에 맞는 zip을 받습니다. · Download the zip for your Mac.
2. **압축 풀기** — zip을 더블클릭하면 `nila.app` 이 나옵니다. 원하는 폴더로 옮기세요. · Unzip to get `nila.app`.
3. **보안 차단 해제 (처음 한 번)** — 터미널을 열고 `nila.app` 이 있는 폴더에서 아래 명령을 실행합니다. · Clear the download quarantine once, in Terminal:

   ```sh
   xattr -cr nila.app
   ```

4. **`nila.app` 더블클릭으로 실행** — 끝입니다. · Double-click `nila.app`.

> [!WARNING]
> **3번을 건너뛰면 "확인되지 않은 개발자" 경고로 열리지 않습니다.** 터미널 대신 **시스템 설정 → 개인정보 보호 및 보안 → `그래도 열기`** 로도 풀 수 있습니다.
> Without step 3 macOS blocks the app ("unidentified developer"). Alternative: **System Settings → Privacy & Security → Open Anyway**.

### 🔄 실행한 뒤 · After the first run

- **자동 업데이트** — 시작할 때마다 이 저장소를 확인해 스스로 최신 버전으로 바뀝니다. 다시 받을 필요가 없습니다.
  **Auto update** — nila checks this repository on every start and updates itself.
- **처음 할 일** — 좌측 하단 **설정 → LLM 설정 → + 추가** 에서 사용할 LLM을 등록한 뒤, 입력창 위에서 작업 폴더를 고르고 대화를 시작합니다.
  **First step** — add an LLM connection in **Settings → LLM**, pick a work folder, then start chatting.
- **삭제** — exe(또는 `nila.app`)와 `nila_data` 폴더를 지우면 됩니다. 다른 곳에 남는 것이 없습니다.
  **Uninstall** — delete the exe (or `nila.app`) and the `nila_data` folder.

---

## English

**nila** is a portable AI agent that runs from a single executable — no installer, no runtime, no admin rights.
Connect the model you prefer and nila works directly on your computer: it reads and edits files, organizes folders,
analyzes documents and images, browses the web, and runs commands — with you in control of every change.

### Why nila
- **Truly portable** — one ~10 MB file. Settings, chats, memory and backups live in a `nila_data` folder next to it. Copy the folder to a USB stick and your agent comes with you.
- **Bring your own model** — your own server through an OpenAI-compatible API (Ollama, LM Studio, vLLM, …), Claude Code, Codex, GitHub Copilot, Kiro, Cursor (Grok Build), Warp and Antigravity through the CLI installed on your PC, or Gemini. Register several connections and switch with `/model` in the middle of a conversation — the context carries over.
- **Use your subscription, not an API key** — Claude Code and Codex connect only through the official CLI installed on your PC and your subscription account. nila finds an installed CLI automatically (and keeps its login), or installs one for you; the CLI holds the token and nila never sees your password. Plan prices are shown next to each service (checked live against the official pricing page), and the remaining subscription allowance is shown when the CLI reports it.
- **Real work on your PC** — list, read, write, patch, move, copy and delete files anywhere (relative to a work folder or by absolute path), run PowerShell / shell commands, open files in their default app.
- **Built-in document & image tools** — read Excel / Word / PowerPoint, view and analyze images through your model, crop / resize / rotate / overlay images — without Python, Office or Photoshop.
- **Web & news** — fetch any page like a real browser, extract exactly what you need with CSS selectors or table extraction, and search five major Korean business outlets through Google News RSS for any time window.
- **Safe by design** — *Manual* approval mode shows a diff before any file change or command; *Auto* mode runs freely. Originals are backed up before edits and deletions; system folders are protected.
- **Never loses the thread** — work keeps running through page reloads and chat switches, messages queue up while the agent is busy, long conversations are summarized automatically near the context limit, and long-term memory persists across sessions.

### Highlights
| | |
|---|---|
| 🧠 Thinking level | Normal / High / Ultra — mapped to each provider's reasoning effort |
| 📊 Context gauge | Live context usage with automatic compaction (`/compact`) |
| ⌨️ Slash commands | `/help` `/clear` `/model` `/folder` `/mode` `/memory` `/history` `/compact` `/think` `/export` `/stop` `/settings` `/update` `/version` |
| 🧾 Answer footer | Tokens, elapsed time, finish time and one-click copy on every answer |
| 🌗 Themes | Light / Dark, custom window title, font size |
| 🔄 Updates | Signed-hash verified self-update from this repository |

### Privacy & security
- Local server bound to `127.0.0.1` only, with a fresh random token on every launch.
- API keys stay in `nila_data/config.json` on your machine. Account-login tokens are kept by the official CLIs.
- Web-chat scraping is deliberately **not** used: it violates the services' terms and puts accounts at risk.

### Requirements
Windows 10/11 or macOS 11+, and Microsoft Edge or Google Chrome (used as the app window; falls back to the default browser).
Account login for Gemini downloads a portable Node.js automatically if none is installed.

---

## 한국어

**nila(니라)** 는 실행 파일 하나로 동작하는 **무설치 AI 에이전트**입니다. 설치 프로그램도, 런타임도, 관리자 권한도 필요 없습니다.
원하는 LLM을 연결하면 nila가 **내 PC에서 직접** 파일을 읽고 고치고, 폴더를 정리하고, 문서와 이미지를 분석하고, 웹을 조사하고,
명령을 실행합니다. 모든 변경은 사용자가 통제합니다.

### 이런 점이 다릅니다
- **진짜 포터블** — 약 10MB 파일 하나. 설정·대화·기억·백업은 옆의 `nila_data` 폴더에 저장되어, 폴더째 USB로 옮기면 그대로 이어서 씁니다.
- **원하는 LLM 연결** — 사내·자체 LLM(Ollama, LM Studio, vLLM 등)은 OpenAI 호환 API로, Claude Code·Codex·GitHub Copilot·Kiro·Cursor(Grok Build)·Warp·Antigravity는 PC에 설치된 CLI로, 그리고 Gemini. 여러 연결을 등록해 두고 대화 도중 `/model`로 바꿔도 **맥락이 그대로 이어집니다**.
- **API 키 없이 구독 계정으로** — Claude Code·Codex는 **PC에 설치된 공식 CLI와 구독 계정으로만** 연결합니다. 이미 설치·로그인된 CLI는 자동으로 찾아 그대로 쓰고, 없으면 nila가 대신 설치합니다. 인증 토큰은 공식 CLI가 보관하며, **nila는 비밀번호를 보지도 저장하지도 않습니다.** 서비스를 고르면 요금제 표(공식 요금 페이지에서 실시간 확인)가 함께 나오고, CLI가 알려 주는 서비스는 남은 구독 한도도 표시합니다.
- **PC에서 실제로 일하는 에이전트** — 작업 폴더 기준 또는 절대 경로로 PC 어디든 파일 조회·작성·부분 수정·이동·복사·삭제, PowerShell/셸 명령 실행, 기본 프로그램으로 열기.
- **문서·이미지 도구 내장** — 엑셀·워드·파워포인트 읽기, 이미지 분석(연결한 모델로 전송), 자르기·크기·회전·투명도·여러 장 오버레이 합성까지 **Python·Office·포토샵 없이** 처리합니다.
- **웹·뉴스 조사** — 실제 브라우저처럼 페이지를 가져와 본문·링크·CSS 선택자로 특정 태그·표만 추출. 매일경제·머니투데이·이데일리·파이낸셜뉴스·한국경제를 Google News RSS로 언론사별 검색해 "최근 N일" 기사를 요약·보고합니다.
- **안전한 기본값** — **수동** 모드는 파일 변경·명령 실행 전 변경 내용(diff)을 보여주고 승인을 받습니다. **자동** 모드는 즉시 실행합니다. 수정·삭제 전 원본은 자동 백업되고, 시스템 폴더는 보호됩니다.
- **맥락을 잃지 않음** — 새로고침·채팅 이동에도 작업은 계속되고, 작업 중 보낸 메시지는 대기열로 순서대로 처리됩니다. 컨텍스트 한도에 가까워지면 이전 내용을 자동 요약하고, 장기 기억은 세션을 넘어 유지됩니다.

### 주요 기능
| | |
|---|---|
| 🧠 사고력 수준 | 보통 / 높음 / 울트라 — 각 LLM의 추론 강도로 자동 변환 |
| 📊 컨텍스트 게이지 | 실시간 사용량 표시, 한도 근접 시 자동 요약(`/compact`) |
| ⌨️ 명령어 | `/help` `/clear` `/model` `/folder` `/mode` `/memory` `/history` `/compact` `/think` `/export` `/stop` `/settings` `/update` `/version` |
| 🧾 답변 정보 | 답변마다 소모 토큰·소요 시간·완료 시간·복사 버튼 |
| 🌗 테마 | NORMAL / DARK, 프로그램 타이틀·글자 크기 설정 |
| 🔄 자동 업데이트 | 이 저장소에서 SHA-256 검증 후 스스로 업데이트 |

### 개인정보 · 보안
- 로컬 서버는 `127.0.0.1`에만 열리며, 실행할 때마다 새 보안 토큰을 발급합니다.
- API 키는 내 PC의 `nila_data/config.json`에만 저장됩니다. 계정 로그인 토큰은 각사 공식 CLI가 보관합니다.
- 웹 채팅 화면을 긁어오는 방식은 서비스 약관 위반·계정 정지 위험 때문에 **사용하지 않습니다**.

### 실행 환경
Windows 10/11 또는 macOS 11 이상, Microsoft Edge 또는 Google Chrome(앱 창으로 사용 — 없으면 기본 브라우저).
Gemini 계정 로그인은 Node.js가 없으면 휴대용 Node.js를 자동으로 받아 사용합니다.

---

## License · 라이선스

> [!CAUTION]
> **역공학(리버스 엔지니어링) · 역컴파일 · 역어셈블(역분해) 금지**
> nila는 무료로 사용할 수 있지만, 어떤 도구나 방법으로든 실행 파일을 역공학·역컴파일·역어셈블하거나 소스 코드·내부 구조를 추출하는 행위, 수정·변조하는 행위를 금지합니다.
> **No reverse engineering, decompiling or disassembling.** nila is free to use, but you may not reverse engineer, decompile, disassemble, extract the source or internals of, or modify the executables by any tool or method.

전문 · Full text: **[LICENSE.md](LICENSE.md)** — Copyright © 2026 Shin Do Yeon (신도연). All rights reserved.

---

## Version history · 버전 기록

### v1.9.3 (2026-12-08)

- 버그 수정: 모델이 다른 도구 이름(Bash·WebFetch 등)을 불러 실패하던 문제 수정
- 기능 추가: 현재 날짜·시각·요일을 알려 주는 도구 추가

### v1.9.2 (2026-12-08)

- 버그 수정: LLM 설정 창의 크기·위치와 화면이 흔들리던 문제 수정
- 기능 개선: 서비스를 고르면 그 서비스의 모델을 수집해 버튼 목록으로 표시
- 버그 수정: Claude Code 모델 목록에 Fable 추가

### v1.9.1 (2026-12-08)

- 기능 개선: 토큰 사용량 기본 접힘·'사용량 00%' 표시, 컨텍스트 옆 5시간 사용량 막대
- 기능 개선: LLM 설정에서 서비스별 입력·모델 목록 표시, 안내는 맨 아래로 이동
- 기능 추가: 설정을 저장하지 않고 닫을 때 저장 안내와 확인 창 표시

### v1.9.0 (2026-12-08)

- 기능 추가: GitHub Copilot·Kiro·Cursor(Grok Build)·Warp·Antigravity CLI 연결 (실험적)
- 기능 추가: 서비스 선택 시 요금제 표시 (공식 요금 페이지에서 실시간 확인)
- 기능 추가: CLI 연결의 구독 한도·남은 사용량 표시 (Claude Code·Codex 등)

### v1.8.0 (2026-12-08)

- 기능 개선: Claude Code·Codex는 PC에 설치된 CLI와 구독 계정으로만 연결 (API 키 방식 제거)
- 기능 추가: PC에 설치된 CLI 자동 감지와 한 번에 연결 추가
- 기능 개선: 기존 Claude·ChatGPT API 키 연결은 CLI 연결로 자동 전환

### v1.7.16 (2026-12-01)

- 기능 개선: 버전 기록을 기능 추가·기능 개선·버그 수정으로 요약해 표시

### v1.7.14 (2026-10-21)

- 기능 개선: 반복되는 명령 출력 압축, 긴 출력은 앞·끝을 함께 표시
- 버그 수정: 같은 명령·요약이 끝없이 반복되던 문제 (감지 후 경고·중단)

### v1.7.13 (2026-10-21)

- 기능 개선: 채팅창 위 이전 대화 목록 제거, 실행 중인 대화에 펜 아이콘 표시

### v1.7.12 (2026-10-14)

- 기능 개선: 토큰 할당량의 '이번 달' 표기 축약

### v1.7.11 (2026-10-14)

- 버그 수정: 시작·새로고침 때 이전 토큰 사용량 화면이 잠깐 보이던 문제

### v1.7.10 (2026-10-14)

- 기능 개선: 토큰 할당량 K/M 단위 표시, 답변 생성 중 실시간 반영

### v1.7.9 (2026-10-14)

- 기능 추가: 좌측 메뉴 너비 드래그 조절
- 기능 개선: 토큰 할당량의 큰 숫자 B 단위 표시

### v1.7.8 (2026-10-14)

- 기능 추가: 서버 토큰 할당량 표시 (남은 토큰·사용률·만료일, 부족하면 경고·중단)
- 기능 개선: 서버 오류 메시지를 그대로 표시

### v1.7.7 (2026-10-13)

- 버그 수정: 자체 LLM 컨텍스트 한도 초과 복구 실패, 요약 알림의 메시지 수 '0개' 표시
- 기능 개선: 자체 LLM 최대 출력 토큰 기본값을 서버 자동으로 변경

### v1.7.6 (2026-10-13)

- 기능 개선: 메일 템플릿 폭 100%, 메일 발송이 승인 모드를 따름

### v1.7.5 (2026-10-13)

- 버그 수정: 메일 설정을 입력해도 '등록되지 않음'으로 나오던 문제
- 기능 개선: 메일 설정 누락 항목 안내, 실행 속도 향상

### v1.7.4 (2026-10-13)

- 기능 개선: 메일 요청 인식, 보낼 수 없을 때 이유 안내, 받는 사람 생략 시 기본 주소 사용

### v1.7.3 (2026-10-08)

- 기능 추가: Windows 트레이 상주, 메일 보내기(설정 > 메일)
- 기능 개선: 채팅 목록 완료 표시, LLM 연결 추가 화면을 빈 값으로 시작

### v1.7.2 (2026-10-08)

- 기능 추가: /model 모델 선택 드롭다운
- 기능 개선: 첫 설치 시 LLM 연결 목록 비움, 프로그램 설명에 개발자 정보

### v1.7.1 (2026-10-08)

- 기능 추가: /image 직접 이미지 생성, PDF 내용 읽기 내장, 첨부 문서 내용 자동 전달
- 기능 개선: 이미지 생성 설정 확장 (미성년자 성적 묘사는 항상 차단), 프로그램 설명에 버전 정보

### v1.7.0 (2026-10-08)

- 기능 추가: 이미지 생성 (채팅 미리보기, 설정 > 에이전트 > 이미지 생성)

### v1.6.1 (2026-10-06)

- 기능 추가: 사용량 한도로 멈춘 작업 [이어서 진행] / [새로 시작]
- 기능 개선: 서버가 알려준 컨텍스트 크기 자동 저장
- 버그 수정: 업데이트 후 창을 오래 두면 종료되던 문제, 컨텍스트 한도 초과로 멈추던 문제

### v1.6.0 (2026-10-06)

- 기능 추가: 프로젝트 지침 파일(NILA.md), 검증 명령, 경로별 규칙, 작업 기록, /init·/harness

### v1.5.4 (2026-10-06)

- 기능 개선: 재연결 실패 시 원인 진단 안내
- 버그 수정: 창을 오래 두면 nila가 스스로 종료되던 문제

### v1.5.3 (2026-10-02)

- 기능 개선: 연결 끊김 상단 안내, 자동 재연결, 화면 복원
- 버그 수정: 절전에서 깨어나면 nila가 스스로 종료되던 문제

### v1.5.2 (2026-10-01)

- 기능 개선: 창 제목에 버전 표시

### v1.5.1 (2026-10-01)

- 기능 개선: 서비스별 연결 방식 제한 (Gemini는 API 키만), 계정 로그인 요금 안내

### v1.5.0 (2026-10-01)

- 기능 추가: 작업 폴더 이어서 작업 (최근 대화 자동 열기, 중단된 작업 [이어서 진행])
- 기능 개선: 채팅 목록 캐시로 목록·검색 속도 향상

### v1.4.2 (2026-10-01)

- 기능 개선: Gemini CLI 계정 오류의 원인·해결 방법 안내

### v1.4.1 (2026-09-30)

- 버그 수정: Gemini CLI 설치 성공을 실패로 표시하던 문제

### v1.4.0 (2026-09-30)

- 기능 추가: 로컬 뉴스 인덱스(RAG), 되돌리기, 하위 에이전트, 자체 LLM 사고 모드 제어

### v1.3.3 (2026-09-30)

- 버그 수정: 업데이트가 작업을 기다릴 때 계속 '설치 중'으로 보이던 문제, 업데이트 중복 적용

### v1.3.2 (2026-09-30)

- 기능 개선: 답변 작성 중 소요 시간·토큰·생성량 실시간 표시

### v1.3.1 (2026-09-30)

- 기능 개선: 업데이트 단계별 진행 화면, 기본 지침 제공, 대기열 메시지 취소 표시
- 버그 수정: 업데이트 진행 표시가 멈추던 문제, 설치 전에 로그인 버튼이 켜지던 문제

### v1.3.0 (2026-09-30)

- 기능 추가: 계정 로그인 (공식 CLI 자동 설치), LLM 연결을 바꿔도 맥락 유지
- 기능 개선: 설정 메뉴 순서·도움말, 프로그램 위치 표시
- 버그 수정: 명령어가 Enter로 바로 실행되지 않던 문제

### v1.2.1 (2026-09-30)

- 기능 개선: 승인 모드·사고력 드롭다운, 질문·답변 정보 표시, 소형 컨텍스트 모델 대응

### v1.2.0 (2026-09-30)

- 기능 추가: 새로고침에도 계속되는 작업·대기열, 슬래시 명령어, LLM 연결 목록, 기억
- 기능 추가: 웹 페이지 분석·뉴스 검색, 이미지 편집, 사고력 수준, 컨텍스트 자동 요약
- 버그 수정: 작성 중 스피너가 회전하지 않던 문제

### v1.1.0 (2026-09-30)

- 기능 추가: 자동 업데이트, 이미지 분석, 엑셀·워드·파워포인트 읽기
- 기능 개선: 채팅을 이동해도 이어서 출력, 전용 아이콘

### v1.0.0 (2026-09-30)

- 최초 릴리스: 무설치 단일 실행 파일, 채팅 UI, LLM 4종 연결, 로컬 파일 도구, 승인 모드


---

<div align="center">

nila (니라) — No Install LLM Agent · This repository hosts release builds only · 빌드 배포 전용 저장소

</div>
