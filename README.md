# Project Docs

**기획 대화를 제품 PRD와 MVP·기술 명세로 정리하고, 설정과 검증을 별도로 호출하는 Codex 스킬 모음입니다.**

기획을 이야기하는 동안에는 제품의 장기 방향, 이번 버전의 기능, 기술 선택지, 아직 결정하지 않은 내용이 한 대화에 함께 쌓입니다. 이 중 무엇이 확정됐고 이번 범위가 어디까지인지를 문서로 옮겨야 합니다.

Project Docs는 그 내용을 전체 제품 PRD와 현재 MVP·기술 명세로 작성하고, 기획 변경에 따라 문서를 갱신·검토합니다. 문서의 경로·역할·작성 기준은 스킬에 두고, 제품 동작과 기술 결정은 프로젝트 문서에 기록합니다.

## 다루는 문제

| 기획 내용을 문서로 정리할 때 다루는 항목 | 스킬의 작성 기준 |
|---|---|
| 장기 계획과 현재 버전의 범위 | 전체 PRD에 제품 맥락을, MVP에 현재 동작·제외 범위·완료 기준을 기록 |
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

Project Docs는 문서 작성 중 Python 설정을 읽거나 경로·버전을 확인하거나 검증 명령을 실행하지 않습니다. 문서 검증은 자동으로 실행되지 않으며, 필요할 때 Project Docs Validate를 직접 호출합니다. Project Docs Setting도 설정 후 검증을 자동 실행하지 않습니다.

문서 작성에서는 해당 스킬의 `SKILL.md`에 따라 필요한 참고 지침과 템플릿만 선택합니다. 요청한 문서와 그 변경에 직접 영향을 받는 문서를 작성 대상으로 삼습니다.

1. **요청과 입력 확인** — 대상 프로젝트와 작성·수정·검토 범위를 확인합니다. 기획·MVP 작업은 대화와 전체 PRD를, 기술 명세 작업은 현재 MVP와 관련 계약을 참고합니다.
2. **범위와 결정 정리** — 사용자 흐름, 업무 규칙, 제외 범위, 완료 기준을 명시합니다. 동작·권한·데이터 처리를 바꾸는 미정은 임의로 채우지 않고 질문하거나 차단 범위를 기록합니다.
3. **담당 문서에 명세 작성** — 요청에 맞춰 PRD·MVP와 기술 문서를 작성합니다. 기술 문서에는 경로와 계약을 기록하고, 아키텍처 선택의 이유는 프로젝트 요구와 연결합니다. HTTP API가 있다면 `openapi.yaml`에 계약을 작성합니다.
4. **참조와 상태 검토** — 문서 간 계약의 의미·완결성을 검토하고, 변경 문서·현재 상태·남은 미정을 보고합니다.

## 사전 준비

문서 작성에는 Python이 필요하지 않습니다. 아래 도구는 경로 설정이나 수동 검증을 사용할 때 준비합니다.

| 도구 | 필요한 경우 |
|---|---|
| Python 3.10 이상 | 번들 문서 검증 스크립트 실행 |
| PyYAML | 번들 스크립트의 OpenAPI YAML·기본 항목 검사 |
| Node.js 22.12 이상·npm, Redocly CLI 2.x | OpenAPI 전용 규격 검사. HTTP API 명세를 작성할 때 권장 |

검증 도구는 자동 설치하지 않으며, 실행할 수 없는 검사는 미검증으로 보고합니다.

### Python과 YAML 검사

[Python](https://www.python.org/downloads/) 3.10 이상을 준비한 뒤 `$project-docs-setting Python 실행 파일 경로는 …이니 저장해줘` 또는 `$project-docs-setting 사용 가능한 Python을 찾아서 설정해줘`라고 요청합니다.

확인된 경로는 공유 설치 폴더의 `runtime.local.json`에 저장하고 이후 대화에서도 재사용합니다. 사용자 설치 위치는 `~/.agents/skills/project-docs/runtime.local.json`입니다. Project Docs Validate는 저장된 Python으로만 검증하며, 설정이 없거나 Python을 실행할 수 없으면 짧게 안내하고 검증을 생략합니다. 이때 다른 경로를 자동 탐색하거나 같은 대화에서 반복 확인하지 않습니다. 경로를 바꾸려면 Project Docs Setting을 다시 호출합니다. 설정 파일은 Git에서 제외되며 설치 폴더를 삭제하면 함께 삭제됩니다.

Python 버전·실행 경로 확인은 Project Docs Setting에서만 수행하며, Project Docs Validate에서는 저장된 실행 파일로 검증 명령을 바로 실행합니다. 설정 절차는 [Python 개인 설정 안내](references/validation.md#python-실행-환경과-개인-설정)를 따릅니다. 아래 사전 준비 예시의 `python`은 확인한 실행 파일 경로로 바꾸고, PowerShell에서는 따옴표로 감싼 경로 앞에 `&`를 붙입니다.

```powershell
python --version
```

OpenAPI 검증에 사용할 Python 환경에 PyYAML을 설치하고 확인합니다.

```powershell
python -m pip install PyYAML
python -c "import yaml; print(yaml.__version__)"
```

### OpenAPI 전용 검증

[Node.js](https://nodejs.org/en/download)를 설치한 뒤 [Redocly CLI](https://redocly.com/redocly-cli)를 전역 설치합니다. Node.js 지원 조건은 [CLI 공식 문서](https://redocly.com/docs/cli)를 따릅니다.

```powershell
node --version
npm --version
npm install --global @redocly/cli@2
redocly --version
```

OpenAPI 초안 작성·수정 후 프로젝트 루트에서 [lint 명령](https://redocly.com/docs/cli/commands/lint)의 `spec` 규칙 집합으로 검사합니다.

```powershell
redocly lint docs/implementation/openapi.yaml --extends spec
```

Redocly 검사는 번들 Python 스크립트와 별도로 실행합니다.

## 설치

### Git으로 설치

Windows PowerShell에서 실행합니다. Git이 설치되어 있어야 하며, 비공개 저장소에 접근할 수 있는 GitHub 계정으로 Git 인증이 되어 있어야 합니다.

```powershell
$skillInstallRoot = Join-Path $env:USERPROFILE '.agents\skills'
New-Item -ItemType Directory -Path $skillInstallRoot -Force | Out-Null
git clone https://github.com/minkim11/project-docs-skill.git (Join-Path $skillInstallRoot 'project-docs')
```

공유 설치 위치는 `%USERPROFILE%\.agents\skills\project-docs`입니다. Codex는 그 안의 `skills/` 아래에 있는 세 스킬을 읽습니다. 저장소 구조를 유지해 전체를 설치하고, 각 스킬 폴더만 따로 복사하지 않습니다. 이미 해당 위치에 Git으로 설치했다면 다시 복제하는 대신 아래 명령으로 업데이트합니다. 기존 `runtime.local.json`은 유지합니다.

```powershell
git -C "$env:USERPROFILE\.agents\skills\project-docs" pull --ff-only
```

### Git 없이 수동 설치

1. GitHub 저장소의 **Code → Download ZIP**으로 파일을 받거나, 이미 받은 스킬 폴더를 준비합니다.
2. `%USERPROFILE%\.agents\skills\project-docs` 폴더를 만듭니다.
3. 저장소의 `skills/`, `references/`, `assets/`, `scripts/`, `.gitignore`를 그 폴더 바로 아래에 복사합니다. ZIP에서 풀린 상위 폴더가 한 겹 더 들어가지 않도록 합니다. 업데이트할 때 개인 설정 파일은 덮어쓰지 않습니다.

```text
%USERPROFILE%\.agents\skills\project-docs\
├─ skills\
│  ├─ project-docs\
│  │  ├─ SKILL.md
│  │  └─ agents\openai.yaml
│  ├─ project-docs-setting\
│  │  ├─ SKILL.md
│  │  └─ agents\openai.yaml
│  └─ project-docs-validate\
│     ├─ SKILL.md
│     └─ agents\openai.yaml
├─ references\
├─ assets\
├─ scripts\
└─ .gitignore
```

특정 프로젝트에서만 사용하려면 위 구조 전체를 **해당 프로젝트 루트의 `.agents/skills/project-docs/`**에 복사합니다.

### Codex에게 설치 요청

직접 설치하는 대신 Codex에 전체 묶음 설치를 요청할 수도 있습니다.

```text
minkim11/project-docs-skill 저장소 전체를 ~/.agents/skills/project-docs에 설치해줘.
skills/ 아래 세 스킬과 공유 자료의 구조를 유지하고, 기존 runtime.local.json은 보존해줘.
```

설치 후 Codex에서 Project Docs, Project Docs Setting, Project Docs Validate를 각각 선택해 사용합니다. 목록에 나타나지 않으면 Codex를 재시작하고 다시 확인합니다. 경로 기준은 [Codex 공식 스킬 문서](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)를 따릅니다.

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
| Python 경로 설정 | `$project-docs-setting 사용할 Python 실행 경로를 설정해줘.` |
| 문서 수동 검증 | `$project-docs-validate C:\projects\my-app의 문서를 검증해줘.` |

## 만들어지는 문서

| 문서 | 담는 내용 |
|---|---|
| `docs/product/PRD.md` | 제품 목적, 사용자, 전체 경험, 장기 방향 |
| `docs/v<version>/MVP.md` | 해당 버전의 동작, 제외 범위, 검증 가능한 완료 기준 |
| `docs/implementation/ARCHITECTURE.md` | 전체 구성, 기술스택, 패키지 구조·의존 방향, 통신·실행 구조, 필요한 배포 설계와 초기화 선택값 |
| `docs/implementation/CONVENTIONS.md` | 코드·테스트 규칙, 포매터·린터 설정 기준, 검사 명령 |
| `docs/implementation/DATA_MODEL.md` | 저장 구조, ERD, 필드·관계·제약조건 |
| `docs/implementation/openapi.yaml` | HTTP API 요청·응답·인증·오류 계약을 단일 파일로 관리 |
| `docs/decisions/` | 여러 대안 중 선택한 기술 결정의 이유·트레이드오프·재검토 조건과 인덱스. 초기화·빌드 설정도 포함 |
| `AGENTS.md` | 읽기 경계, 작업별 참고 문서와 검증 지침 |

요청한 산출물과 프로젝트에 필요한 문서만 작성합니다. 데이터 모델은 저장 요구가 있을 때, OpenAPI는 HTTP API가 있을 때, ADR은 기록할 결정이 있을 때 추가합니다.

MVP만 `docs/v0.1/MVP.md`, `docs/v0.2/MVP.md`처럼 버전별로 보관합니다. 기술 문서는 공통 `docs/implementation/`에서 현행 기준 한 벌로 관리합니다. AGENTS의 현재 MVP 링크로 대상을 지정하며, 높은 버전 폴더가 생겨도 자동 전환하지 않습니다. 과거 MVP에서 연결한 공통 기술 문서는 최신 내용이므로, 당시 기술 명세가 필요하면 Git 이력을 확인합니다.

## 문서 검증

문서 작성·수정 후 명령 기반 검증은 **Project Docs Validate를 명시적으로 호출했을 때만** 수행합니다. Project Docs는 문서 내용 검토만 수행하며, 검증 미실행 상태를 매번 별도로 보고하지 않습니다.

| 구분 | 역할 |
|---|---|
| `scripts/validate_docs.py` | 링크·REQ/AC ID·MVP 버전, 지원하는 OpenAPI 항목의 형식과 참조 확인 |
| `references/review-checklist.md` | 의미상 중복·모순, 빠진 동작, 문서 완결성과 Ready 조건 검토 |

검증기는 생성된 프로젝트 문서를 읽으며 파일을 수정하지 않습니다. 전체 PRD는 기본 검사에서 제외하고, 사용자가 요청한 PRD·제품 기획 문서를 검증할 때만 명시적으로 포함합니다. 검사 통과가 내용의 타당성 검토를 대신하지는 않습니다.

필요한 도구와 OpenAPI 전용 검사 예시는 [사전 준비](#사전-준비), 번들 스크립트의 실행 명령·검사 범위·한계는 [수동 검증 안내](references/validation.md)에 있습니다.

## 제작 의도

프로젝트마다 기획 대화를 다시 정리하고 문서 구조를 새로 정하는 반복을 줄이기 위해 만들었습니다.

- 제품의 장기 맥락을 보존하면서 현재 구현 범위를 명확히 구분합니다.
- 문서별 정보의 담당 위치를 정해 중복과 불일치를 줄입니다.
- 구현 에이전트가 과거 대화 대신 현재 명세에서 필요한 정보를 찾도록 합니다.

## 참고 자료

- [BMAD bmad-spec](https://github.com/bmad-code-org/bmad-plugins/blob/main/plugins/method/skills/bmad-spec/SKILL.md)
- [Spec-Driven Development Skills and Templates](https://github.com/alabenkhlifa/Specs-Driven-Development-Skills-Templates)
- [Project Architect](https://github.com/ersinkoc/project-architect/blob/main/SKILL.md)
- [OpenAPI](https://spec.openapis.org/oas/v3.1.0.html)
- [Google Style Guides](https://google.github.io/styleguide/)
