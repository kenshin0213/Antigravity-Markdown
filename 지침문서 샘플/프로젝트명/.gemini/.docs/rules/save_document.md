# Rule: Save Document
<!-- 문서 저장 규칙 -->

---

## 1. File Naming Convention

All saved documents must follow this format:
<!-- 저장되는 모든 문서는 아래 형식을 따름 -->

```
yyyymmdd_<description>_ver99.md
```

**Examples:**
<!-- 예시 -->
- `20250316_trading_core_design_ver01.md`
- `20250316_ipc_refactor_ver02.md`

**Rules:**
- `yyyymmdd` — Date the document was created. <!-- 문서 최초 작성일 기준 -->
- `<description>` — Short snake_case summary of the content. <!-- 내용을 간결하게 표현하는 snake_case 설명 -->
- `ver99` — Two-digit version number, starting from `ver01`. Increment on every meaningful revision. <!-- 버전은 ver01부터 시작, 유의미한 수정마다 증가 -->

---

## 2. Timestamp Header

Every document must include a timestamp block at the top, immediately after the title.
<!-- 모든 문서의 제목 바로 아래에 타임스탬프 블록 삽입 -->

```markdown
# <Document Title>

- **Created**: YYYY-MM-DD HH:MM
- **Updated**: YYYY-MM-DD HH:MM
- **Version**: ver01
```

---

## 3. Version Increment Rules

| Condition | Action |
|-----------|--------|
| Minor edits (typo, formatting) | Keep version, update `Updated` timestamp only <!-- 오탈자/포맷 수정은 버전 유지, 타임스탬프만 갱신 --> |
| Content change or addition | Increment version + update `Updated` timestamp <!-- 내용 변경/추가 시 버전 증가 + 타임스탬프 갱신 --> |
| Structural overhaul | Increment version + note reason in document <!-- 구조 전면 개편 시 버전 증가 + 변경 사유 기록 --> |

---

## 4. Exceptions
<!-- 예외 항목 -->

The following Workflow files are **exempt** from this naming rule and must retain their fixed names:
<!-- 아래 Workflow 고정 파일은 네이밍 규칙 예외이며 고정 파일명 유지 -->

- `task.md`
- `architecture.md`
- `implementations.md`
- `summary.md`

---

## 5. Storage Path

Save all documents under `./.docs/`, organized by date or feature as needed.
<!-- 모든 문서는 .docs/ 하위에 저장, 날짜 또는 기능별 하위 디렉토리 활용 가능 -->

```
.docs/
├── rules/
│   └── save_document.md       ← this file
├── templates/
│   ├── task.md
│   ├── architecture.md
│   ├── implementations.md
│   └── summary.md
└── 20250316_ipc_design_ver01.md
```

---

## 6. Prompt Examples
<!-- 사용법이 기억나지 않을 때 참고하는 프롬프트 예시 -->

**Basic usage** — Write and save in one request:
<!-- 문서 작성과 저장을 한 번에 요청 -->
```
[topic] 설계 문서 작성하고, save_document.md 규칙으로 저장까지 해줘.
```

**Real examples:**
<!-- 실제 사용 예시 -->
```
SPSC Ring Buffer 설계 문서 작성하고, save_document.md 규칙으로 저장까지 해줘.
```
```
오늘 작업한 32비트 게이트웨이 리팩토링 내용을 save_document.md 규칙으로 문서화하고 저장해줘.
```
```
ClickHouse 스키마 설계 문서 작성하고, save_document.md 규칙으로 저장까지 해줘.
```

**With version increment:**
<!-- 버전 올려서 저장할 때 -->
```
[filename]_ver01.md 내용 수정했어. save_document.md 규칙에 따라 ver02로 저장해줘.
```
