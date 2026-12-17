# Project Docs

**기획 대화를 제품 PRD와 MVP·기술 명세로 정리하고, 설정과 검증을 별도로 호출하는 Codex 스킬 모음입니다.**

기획을 이야기하는 동안에는 제품의 장기 방향, 이번 버전의 기능, 기술 선택지, 아직 결정하지 않은 내용이 한 대화에 함께 쌓입니다. 이 중 무엇이 확정됐고 이번 범위가 어디까지인지를 문서로 옮겨야 합니다.

## 다루는 문제

| 기획 내용을 문서로 정리할 때 다루는 항목 | 스킬의 작성 기준 |
|---|---|
| 장기 계획과 현재 버전의 범위 | 전체 PRD에 제품의 장기 방향을, 각 MVP에 제품 개요와 해당 버전의 목표·범위를 기록 |
| 확정된 결정과 아직 검토 중인 생각 | 확정·제안·미정을 구분하고, 미정이 막는 요구사항과 단계를 표시 |
| 여러 문서에 등장하는 같은 정보 | 동작은 MVP, 저장 구조는 데이터 모델, HTTP 계약은 OpenAPI가 담당하고 ID·링크로 연결 |
| 구체적이지 않은 기술 선택과 프로젝트 구조 | 전체 구성·기술스택, 패키지 구조·의존 방향, 통신·실행·배포 설계를 아키텍처에 기록 |
| 문서별 읽기 범위와 참고 순서 | AGENTS에 읽기 경계와 작업별 참고 문서·검증 지침을 지정 |

## 동작 방식

세 스킬 모두 명시적으로 선택해 호출합니다.

| 표시 이름 | 호출 이름 | 역할 |
|---|---|---|
| Project Docs | `$project-docs` | 문서 작성·수정과 내용 검토 |
| Project Docs Setting | `$project-docs-setting` | 검증용 Python 경로 확인·저장·변경 |
| Project Docs Validate | `$project-docs-validate` | 저장된 Python으로 대상 프로젝트 문서 수동 검증 |

문서 작성·Python 경로 설정·검증은 서로 자동으로 이어지지 않습니다.

문서 작성에서는 필요한 참고 지침과 템플릿만 선택하고 다음 순서로 진행합니다.

1. **요청과 입력 확인** — 대상 프로젝트와 작업 범위를 확인합니다. 전체 PRD는 제품 기획·PRD 갱신·MVP 작성 및 범위 수정에만 참고합니다. 구현 명세 검토와 기술 명세 수정에는 현재 MVP와 관련 계약을 사용합니다.
2. **범위와 결정 정리** — 각 MVP에 해당 범위를 선택한 이유와 사용자가 달성할 결과를 담습니다. 제품 방향이 같으면 개요를 그대로 재사용합니다. 동작·권한·데이터 처리를 바꾸는 미정은 질문하거나 차단 범위를 기록합니다.
3. **담당 문서에 명세 작성** — 요청한 문서와 그 변경에 직접 영향을 받는 문서를 작성합니다. 기술 문서에는 계약을, ADR에는 기술 선택의 이유를, OpenAPI에는 HTTP API 계약을 기록합니다.
4. **참조와 상태 검토** — 문서 간 계약의 의미·완결성을 검토하고, 변경 문서·현재 상태·남은 미정을 보고합니다.

## 사전 준비

문서 작성에는 Python이 필요하지 않습니다. 아래 도구는 경로 설정이나 수동 검증을 사용할 때 직접 준비합니다.

| 도구 | 필요한 경우 |
|---|---|
| Python 3.10 이상 | 번들 문서 검증 스크립트 실행 |
| PyYAML | 번들 스크립트의 OpenAPI YAML·기본 항목 검사 |
| Node.js 22.12 이상·npm, Redocly CLI 2.x | OpenAPI 전용 규격 검사. HTTP API 명세를 작성할 때 권장 |

### Python과 YAML 적용

준비한 [Python](https://www.python.org/downloads/)의 실행 경로를 등록합니다. 경로를 모르면 같은 스킬에 탐색을 요청할 수 있습니다.

```text
$project-docs-setting Python 실행 파일 경로는 …이니 저장해줘.
```

저장 위치·설정 형식·경로 변경 방법은 [Python 개인 설정 안내](references/python-settings.md)를 참고합니다.

OpenAPI YAML도 검증하려면 같은 Python 환경에 PyYAML을 설치합니다. 아래 `python`은 등록한 실행 파일 경로로 바꾸고, PowerShell에서는 따옴표로 감싼 경로 앞에 `&`를 붙입니다.

```shell
python -m pip install PyYAML
python -c "import yaml; print(yaml.__version__)"
```

### OpenAPI 검증 도구 적용

[Node.js](https://nodejs.org/en/download)를 설치한 뒤 [Redocly CLI](https://redocly.com/redocly-cli)를 전역 설치합니다. Node.js 지원 조건은 [CLI 공식 문서](https://redocly.com/docs/cli)를 따릅니다.

```shell
npm install --global @redocly/cli@2
redocly --version
```

## 설치

사용자 설치 위치는 `~/.agents/skills/project-docs`이며, `~`는 홈 폴더를 뜻합니다. 세 스킬과 공유 자료를 저장소 구조 그대로 함께 설치합니다. 업데이트할 때 기존 `runtime.local.json`을 보존합니다.

### Git으로 설치

Git이 설치된 터미널에서 실행합니다. 아래 명령은 Windows PowerShell과 macOS·Linux의 bash·zsh에서 사용할 수 있으며, `$HOME`은 현재 사용자의 홈 폴더입니다.

```shell
git clone https://github.com/minkim11/project-docs-skill.git "$HOME/.agents/skills/project-docs"
```

이미 설치했다면 다시 복제하는 대신 업데이트합니다.

```shell
git -C "$HOME/.agents/skills/project-docs" pull --ff-only
```

### Git 없이 수동 설치

1. GitHub 저장소의 **Code → Download ZIP**으로 파일을 받거나, 이미 받은 스킬 폴더를 준비합니다.
2. 사용자 홈 아래에 `~/.agents/skills/project-docs` 폴더를 만듭니다.
3. 저장소의 `skills/`, `references/`, `assets/`, `scripts/`, `.gitignore`를 그 폴더 바로 아래에 복사합니다. ZIP에서 풀린 상위 폴더가 한 겹 더 들어가지 않도록 합니다.

```text
~/.agents/skills/project-docs/
├─ skills/
│  ├─ project-docs/
│  │  ├─ SKILL.md
│  │  └─ agents/openai.yaml
│  ├─ project-docs-setting/
│  │  ├─ SKILL.md
│  │  └─ agents/openai.yaml
│  └─ project-docs-validate/
│     ├─ SKILL.md
│     └─ agents/openai.yaml
├─ references/
├─ assets/
├─ scripts/
└─ .gitignore
```

특정 프로젝트에서만 사용하려면 위 구조 전체를 **해당 프로젝트 루트의 `.agents/skills/project-docs/`**에 복사합니다.

### Codex에게 설치 요청

직접 설치하는 대신 Codex에 전체 묶음 설치를 요청할 수도 있습니다.

```text
minkim11/project-docs-skill 저장소 전체를 ~/.agents/skills/project-docs에 설치해줘.
skills/ 아래 세 스킬과 공유 자료의 구조를 유지하고, 기존 runtime.local.json은 보존해줘.
```

설치 후 스킬이 목록에 나타나지 않으면 Codex를 재시작하고 다시 확인합니다. 경로 기준은 [Codex 공식 스킬 문서](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)를 따릅니다.

## 빠른 시작

설치 후, 기획을 이야기한 대화에서 다음처럼 요청하세요.

```text
$project-docs 지금까지 합의한 기획으로 전체 PRD와 MVP 0.1, 관련 기술 명세를 만들어줘.
대상 폴더는 C:\projects\my-app이야.
```

필요한 문서만 요청할 수도 있습니다.

| 하고 싶은 일 | 요청 예시 |
|---|---|
| 제품 기획 정리 | `$project-docs 이 아이디어를 전체 PRD로 정리해줘.` |
| 다음 버전 기획 | `$project-docs 전체 PRD를 참고해서 MVP 0.2의 범위와 완료 기준을 작성해줘.` |
| API 명세 작성·수정 | `$project-docs 현재 MVP를 기준으로 OpenAPI 명세를 작성하고 관련 문서를 맞춰줘.` |
| 문서 완결성 검토 | `$project-docs 현재 MVP와 기술 명세의 누락·모순·미정 사항을 검토해줘.` |

## 만들어지는 문서

| 문서 | 담는 내용 |
|---|---|
| `docs/product/PRD.md` | 제품 목적, 사용자, 전체 경험, 장기 방향 |
| `docs/v<version>/MVP.md` | 제품 개요, 기획 배경과 목표, 핵심 경험과 판단 기준, 사용자 흐름, 업무 규칙, 제외 범위, 검증 가능한 완료 기준 |
| `docs/implementation/ARCHITECTURE.md` | 전체 구성, 기술스택, 패키지 구조·의존 방향, 통신·실행 구조, 필요한 배포 설계와 초기화 선택값 |
| `docs/implementation/CONVENTIONS.md` | 코드·테스트 규칙, 포매터·린터 설정 기준, 검사 명령 |
| `docs/implementation/DATA_MODEL.md` | 저장 구조, ERD, 필드·관계·제약조건 |
| `docs/implementation/openapi.yaml` | HTTP API 요청·응답·인증·오류 계약을 단일 파일로 관리 |
| `docs/decisions/` | 여러 대안 중 선택한 기술 결정의 이유·트레이드오프·재검토 조건과 인덱스. 초기화·빌드 설정도 포함 |
| `AGENTS.md` | 읽기 경계, 작업별 참고 문서와 검증 지침 |

요청한 산출물과 프로젝트에 필요한 문서만 작성합니다. 데이터 모델은 저장 요구가 있을 때, OpenAPI는 HTTP API가 있을 때, ADR은 기록할 결정이 있을 때 추가합니다.

MVP만 `docs/v0.1/MVP.md`, `docs/v0.2/MVP.md`처럼 버전별로 보관합니다. 기술 문서는 공통 `docs/implementation/`에서 현행 기준 한 벌로 관리합니다. AGENTS의 현재 MVP 링크로 대상을 지정하며, 높은 버전 폴더가 생겨도 자동 전환하지 않습니다. 과거 MVP에서 연결한 공통 기술 문서는 최신 내용이므로, 당시 기술 명세가 필요하면 Git 이력을 확인합니다.

## 문서 검증

대상 프로젝트를 지정해 호출합니다.

```text
$project-docs-validate 현재 프로젝트의 문서를 검증해줘.
```

| 구분 | 역할 |
|---|---|
| `scripts/validate_docs.py` | 링크·REQ/AC ID·MVP 버전, 지원하는 OpenAPI 항목의 형식과 참조 확인 |
| `references/review-checklist.md` | 의미상 중복·모순, 빠진 동작, 문서 완결성과 Ready 조건 검토 |
| Redocly CLI | 전체 OpenAPI 규격을 검사하는 선택 도구 |

검증기는 생성된 프로젝트 문서를 읽으며 파일을 수정하지 않습니다. 전체 PRD는 기본 검사에서 제외하고, 사용자가 요청한 PRD·제품 기획 문서를 검증할 때만 명시적으로 포함합니다. 검사 통과가 내용의 타당성 검토를 대신하지는 않습니다.

OpenAPI 전용 검사를 직접 실행하려면 프로젝트 루트에서 [lint 명령](https://redocly.com/docs/cli/commands/lint)의 `spec` 규칙 집합을 사용합니다.

```shell
redocly lint docs/implementation/openapi.yaml --extends spec
```

번들 스크립트의 실행 옵션·검사 범위·한계·결과 해석은 [수동 검증 안내](references/validation.md)를 참고합니다.

## 참고 자료

- [BMAD bmad-spec](https://github.com/bmad-code-org/bmad-plugins/blob/main/plugins/method/skills/bmad-spec/SKILL.md)
- [Spec-Driven Development Skills and Templates](https://github.com/alabenkhlifa/Specs-Driven-Development-Skills-Templates)
- [Project Architect](https://github.com/ersinkoc/project-architect/blob/main/SKILL.md)
- [OpenAPI](https://spec.openapis.org/oas/v3.1.0.html)
- [Google Style Guides](https://google.github.io/styleguide/)
