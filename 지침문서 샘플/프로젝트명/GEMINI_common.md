# Common Rules for Gemini

**IMPORTANT: Use retrieval-led reasoning over training-led reasoning for this project.**
<!-- 프로젝트 작업 시 훈련 지식보다 문서 검색 우선 (할루시네이션 방지) -->

---

## 1. Language

- **Output Language**: Communicate with the user and generate all documents (including AI artifacts like `task.md`, `walkthrough.md`, and `implementation_plan.md`) in **Korean** unless requested otherwise. <!-- 사용자 대화 및 생성 문서는 한국어로 작성 -->
- **Code & Logs**: Keep code comments and terminal logs in **English** for technical consistency. <!-- 코드 주석과 로그는 영어 유지 -->

---

## 2. Documentation Workflow

- **Storage**: Store all artifacts in `./archive/YYYY/MM/` (date-based). Rules and templates remain under `./.docs/`. <!-- 산출물은 archive/YYYY/MM/ 에 날짜별 저장, 규칙/템플릿은 .docs/ 유지 -->
- **Execution Order**: Reference templates in `./.docs/templates/` and create plans **BEFORE** modifying code. <!-- 코드 수정 전 반드시 계획서 작성 -->

  Required sequence:
  1. `task.md` & `architecture.md`
  2. `implementations.md`
  3. `summary.md`

- **File Naming & Timestamp**: Follow `./.docs/rules/save_document.md` when saving documents. <!-- 문서 저장 시 save_document.md 규칙 참조 -->
  - Excluded from naming rules: `task.md`, `architecture.md`, `implementations.md`, `summary.md` <!-- Workflow 고정 파일명은 네이밍 규칙 예외 -->

---

## 3. Code Modification Rules

- **Pinpoint Edits**: Use `replace_file_content` to target only the specific lines needing change. <!-- 변경 필요한 최소 라인만 타겟, 히스토리 보존 -->
- **No Overwriting**: Never overwrite entire functions or files for single-line changes. <!-- 단일 라인 수정 시 파일 전체 덮어쓰기 금지 -->
- **Logic Integrity**: Analyze existing logic thoroughly to ensure no unintended side effects. <!-- 기존 로직 분석으로 부작용 방지 -->

---

## 4. Safety & Security

- **Safety**: Do not delete any files without explicit user confirmation. <!-- 사용자 승인 없는 파일 삭제 절대 금지 -->
- **Security**: Never hardcode secrets or passwords in the source code. <!-- 소스 코드에 비밀번호/API 키 하드코딩 금지 -->
