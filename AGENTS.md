# 저장소 가이드라인

## 프로젝트 구조 및 모듈 구성
이 저장소는 현재 bootstrap 단계입니다. 지금은 `.claude/`(local agent 설정)와 `.git/`만 있습니다. 코드가 추가되면 아래처럼 예측 가능한 구조를 사용합니다.
- `src/`: application 또는 library 코드
- `tests/`: `src/` 경로를 미러링하는 자동화 테스트
- `assets/`: 정적 리소스
- `docs/`: 아키텍처 노트와 설계 의사결정

모듈은 한 가지 책임에 집중합니다. 예: `src/auth/token_service.py`, `tests/auth/test_token_service.py`.

## Build, Test, 개발 명령
아직 프로젝트 전역의 build/test script는 없습니다. bootstrap 단계에서는 아래 기본 명령을 사용합니다.
- `git status`: 로컬 변경 사항 확인
- `rg --files`: 저장소 파일 빠르게 조회
- `find . -maxdepth 2 -type f`: 현재 구조 확인

언어/툴링이 도입되면 루트 명령(예: `make test`, `npm test`, `pytest`)을 추가하고 같은 PR에서 이 문서를 함께 갱신합니다.

## 코딩 스타일 및 네이밍 규칙
UTF-8 텍스트와 일관된 포맷을 사용합니다. 언어 생태계에 별도 관례가 없으면 4-space indentation을 기본으로 사용합니다(예: YAML/JSON은 2 spaces).
코드는 간결하게 유지합니다.
docstring은 한글로, 존댓말 없이, 최대한 짧게 작성합니다.
문서는 기본적으로 한글로 작성하고, technical term은 English로 표기합니다.

네이밍 규칙:
- 파일/디렉터리: lowercase (`snake_case` for Python, `kebab-case` for JS/TS 파일)
- 클래스/타입: `PascalCase`
- 함수/변수: 언어 관례 준수(`snake_case` in Python, `camelCase` in JS/TS)

파일은 작게 유지하고 함수 경계를 명확히 합니다. formatter/linter 도구가 도입되면 PR 전에 실행합니다.

## 테스트 가이드라인
테스트는 `tests/` 아래에 두고 source 경로를 미러링합니다. 테스트 파일명은 `test_<unit>.py` 또는 `<unit>.test.ts` 형식을 사용합니다.

각 변경의 최소 기대치:
- happy-path 테스트 1개
- edge/failure-path 테스트 1개
- 버그 수정 시 regression 테스트 1개

## Commit 및 Pull Request 가이드라인
현재 저장소에는 commit 이력이 거의 없으므로 Conventional Commits를 사용합니다.
- `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

PR에는 아래 내용을 포함합니다.
- 변경 요약
- 변경이 필요한 이유
- 테스트 근거(실행 명령과 결과)
- 관련 이슈/참고 링크(있다면)
