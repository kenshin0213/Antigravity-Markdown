# Project Rules for Gemini

## Common Rules
See `./.docs/rules/GEMINI_common.md` for shared rules (Language, Workflow, Code Modification, Safety).
<!-- 공통 규칙은 GEMINI_common.md 참조 -->

---

## 1. Config Files (Do Not Modify)

`build/Debug/wmca.ini` and `bin/wmca.ini` must never be modified. Doing so may cause server connection failures.
<!-- ini 파일 수정 시 서버 연결 장애 발생 가능 -->

---

## 2. Tech Stack

| Item | Details |
|------|---------|
| **Language** | Modern C++ (C++20) |
| **IDE** | Google Antigravity |
| **Architecture** | Hybrid: 32-bit gateway (wmca.dll) + 64-bit trading core <!-- 32비트 게이트웨이와 64비트 트레이딩 코어의 하이브리드 구조 --> |
| **DB (Intraday)** | SQLite — WAL mode <!-- 장중 상태 관리 --> |
| **DB (Post-market)** | ClickHouse <!-- 장후 분석 --> |
| **IPC** | Lock-Free SPSC Ring Buffer via Shared Memory <!-- Shared Memory 기반 SPSC Ring Buffer 지향 --> |

---

## 3. Reference Documents

Use `README.md` (project root) and documents under `docs/` as the primary knowledge source for directory structure and milestones.
<!-- 상세 디렉토리 구조 및 마일스톤은 README.md 및 docs/ 문서를 최우선 참조 -->
