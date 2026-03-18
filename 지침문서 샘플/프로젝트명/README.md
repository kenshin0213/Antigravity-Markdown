# NH_Bot

NH투자증권 API(Namuh/QV) 연동 하이브리드 시스템 트레이딩 봇 프로젝트입니다.
32비트 게이트웨이와 64비트 트레이딩 코어를 결합하여 초저지연 매매 환경을 구축하는 것을 목표로 합니다.

---

## 프로젝트 규칙

모든 개발 및 소통은 `GEMINI.md` 및 `.docs/rules/GEMINI_common.md`의 규칙을 엄격히 준수합니다.

- **언어 원칙**: 사용자와의 소통 및 문서는 한국어로 작성합니다. 코드 주석 및 로그는 영어로 유지합니다.
- **작업 프로세스**: 코드 수정 전 반드시 `.docs/templates/`의 템플릿을 참조하여 계획서를 작성합니다.
- **답변 스타일**: 이모티콘 사용 금지. 부연 설명 없이 간결하고 명확하게 핵심 위주로 전달합니다.

> [!CAUTION]
> **`wmca.ini` 수정 절대 금지** — `build/Debug/wmca.ini` 및 `bin/wmca.ini`는 NH투자증권 OpenAPI SDK가 관리하는 설정 파일입니다. AI 또는 자동화 스크립트에 의한 임의 수정을 금지합니다. 이 파일을 변경할 경우 서버 연결 장애가 발생할 수 있습니다.

---

## 목표 아키텍처

- **Broker Gateway (32-bit)**: wmca.dll 통신 전담, 윈도우 메시지 루프 관리, Multi-Window 파티셔닝 기반 실시간 시세 수신.
- **Trading Core (64-bit)**: 전략 엔진, OMS, 데이터 정규화 및 분석 수행. (Phase 4~5 구현 예정)
- **IPC Layer**: Shared Memory 기반 Lock-Free SPSC Ring Buffer를 통한 초저지연 틱 데이터 전송. (구현 완료)
- **Storage**: SQLite WAL 모드 장중 상태 관리 (구현 완료) / ClickHouse 장후 데이터 분석. (Phase 6 구현 예정)

---

## 기술 스택

| 항목 | 내용 |
|------|------|
| **Language** | Modern C++ (C++20) |
| **IDE** | Google Antigravity |
| **Build** | CMake (MSVC x86 32-bit 게이트웨이 + x64 64-bit 코어) |
| **Architecture** | Hybrid: 32-bit gateway (wmca.dll) + 64-bit trading core |
| **DB (Intraday)** | SQLite — WAL mode |
| **DB (Post-market)** | ClickHouse |
| **IPC** | Lock-Free SPSC Ring Buffer via Shared Memory |
| **Libraries** | spdlog v1.14.1, nlohmann/json v3.11.3, SQLite3 |
| **예정** | ClickHouse-cpp, Fast-float |

---

## 빌드

사전 요구 사항: Visual Studio (MSVC), CMake 3.10 이상.

```powershell
cmake -B build -A Win32
cmake --build build --config Debug
```

런타임 의존성: NH OpenAPI SDK DLL 파일이 `build/Debug/`에 있어야 합니다. CMake POST_BUILD 단계에서 자동 복사됩니다.

---

## 디렉토리 구조

```text
NH_Bot/
├── GEMINI.md               # 프로젝트 전용 AI 규칙
├── CLAUDE.md               # Claude 전용 AI 규칙 (GEMINI.md 참조)
├── AGENTS.md               # OpenAI 전용 AI 규칙 (GEMINI.md 참조)
├── README.md               # 프로젝트 개요 (Hub 문서)
├── DEV_LOG.md              # 개발 이력 기록
├── CMakeLists.txt          # 32비트 게이트웨이 빌드 설정
├── archive/                # AI 작업 산출물 (archive/YYYY/MM/)
├── .docs/                  # AI 규칙 및 템플릿
│   ├── rules/
│   │   ├── GEMINI_common.md        # 팀 공통 AI 규칙
│   │   └── save_document.md        # 문서 저장 규칙
│   └── templates/
│       ├── task.md
│       ├── architecture.md
│       ├── implementations.md
│       ├── implementation_plan.md
│       └── summary.md
├── build/                  # CMake 빌드 출력물 (32-bit NH_Bot.exe)
├── build_core/             # CMake 빌드 출력물 (64-bit NH_Core.exe)
├── bin/                    # wmca.dll 등 NH OpenAPI SDK 바이너리 (Read-only)
├── config/                 # 환경 설정 파일 (LogInfo.ini 등)
├── data/                   # 수집 데이터 저장소 (nhbot.db, stock_codes.json)
├── docs/                   # 프로젝트 설계 문서
│   ├── RULES.md
│   ├── MASTER_ROADMAP.md
│   ├── ARCHITECTURE_BLOCKS.md
│   ├── WMCA_API_REFERENCE.md
│   └── ASIS_PROJECT_ANALYSIS.md
├── include/                # 프로젝트 공용 헤더 파일
│   ├── WmcaIntf.h
│   ├── IpcDefs.h
│   ├── SpscRingBuffer.h
│   ├── SharedMemoryProducer.h
│   ├── SharedMemoryConsumer.h
│   ├── SiseWindowPool.h
│   ├── CliManager.h
│   ├── trio_inv.h
│   ├── trio_realtime.h
│   └── ...
├── src/                    # 32비트 게이트웨이 소스 코드
│   ├── main.cpp
│   ├── WmcaIntf.cpp
│   ├── SiseWindowPool.cpp
│   ├── CliManager.cpp
│   ├── SharedMemoryProducer.cpp
│   └── ...
├── core/                   # 64비트 트레이딩 코어
│   ├── CMakeLists.txt
│   ├── include/
│   └── src/
├── logs/                   # 실행 로그 (일자별)
└── reference/              # 레거시 코드 및 API 원본 문서 (Read-only)
```

---

## 주요 문서

| 문서 | 설명 |
|------|------|
| [GEMINI.md](GEMINI.md) | 프로젝트 AI 규칙 (필독) |
| [개발 규칙](docs/RULES.md) | 프로젝트 운영 및 소통 원칙 |
| [전체 로드맵](docs/MASTER_ROADMAP.md) | 단계별 개발 마일스톤 |
| [아키텍처 블록도](docs/ARCHITECTURE_BLOCKS.md) | 32/64비트 컴포넌트 구조도 |
| [WMCA API 레퍼런스](docs/WMCA_API_REFERENCE.md) | 함수/이벤트/TR코드/응답구조체 매핑 |
| [현황 분석](docs/ASIS_PROJECT_ANALYSIS.md) | 현재 구현 상태 및 알려진 이슈 |
| [개발 로그](DEV_LOG.md) | 수정 사항 및 기능 추가 기록 |

---

## 참조 문서 및 샘플

- **API 문서**: `.\reference\openapi.nm\` 하위 `*.doc`, `*.txt` 파일
- **샘플 코드**: `.\reference\openapi.nm\SAMPLES\VC++` (MFC 기반, 로직만 참고)
- **레거시 코드**: `.\reference\AOS\` (로직 이식 시 참고)

---

## 변경 이력

### 2026-03-17
- AI 규칙 파일 구조 개편
  - `GEMINI.md` 프로젝트 루트로 이동, 공통/전용 규칙 분리
  - `GEMINI_common.md` 신규 생성 (팀 공통 규칙)
  - `CLAUDE.md`, `AGENTS.md` 프로젝트 루트로 이동
  - `save_document.md` 신규 생성 (문서 저장 규칙, `archive/YYYY/MM/` 구조)
  - 템플릿 5종 정비 (`task.md`, `architecture.md`, `implementations.md`, `implementation_plan.md`, `summary.md`) — 타임스탬프 헤더 내재화
  - 산출물 저장 경로 `.docs/` → `archive/YYYY/MM/` 로 변경