# Python 개인 설정

사용자가 `Project Docs Setting`을 명시적으로 호출했을 때만 Python 실행 경로를 확인·저장·변경한다. 문서 작성이나 수동 검증에서는 이 설정 절차를 수행하지 않는다.

## 저장 위치

`<bundle-dir>`는 현재 스킬 폴더(`skills/project-docs-setting`)에서 두 단계 위의 공유 설치 폴더다. 기본 사용자 설치에서는 `~/.agents/skills/project-docs`다. 개인 설정은 `<bundle-dir>/runtime.local.json`에 저장한다. 대상 프로젝트의 문서나 설정에는 개인 경로를 기록하지 않는다.

## 설정 절차

1. 사용자가 경로를 지정했으면 해당 실행 파일을 확인한다. 경로 없이 탐색을 요청했으면 `python`, `python3`, Windows의 `py -3`을 한 번의 도구 호출에서 확인하고, Python 3.10 이상으로 실행되는 첫 후보를 선택한다. 설치 디렉터리나 디스크를 추가 탐색하지 않는다.
2. 후보를 직접 실행해 버전과 `sys.executable`을 확인한다. 확인된 절대 경로를 UTF-8 JSON의 `python_executable`에 저장한다. 저장 파일은 반드시 `<bundle-dir>/runtime.local.json`으로 생성하고, 이미 있으면 해당 값을 갱신한다. 실행 가능한 경로를 확인하지 못하면 기존 설정을 보존하고 Python 3.10 이상 준비 또는 실행 경로 지정을 짧게 안내한다.
3. 저장에 실패하면 기존 설정을 보존하고 실패를 짧게 알린다. 저장한 실행 경로와 설정 파일 위치를 보고한다. 문서 검증으로 자동 진행하거나 도구를 설치하거나 전역 환경 설정을 변경하지 않는다.

## 설정 형식과 보존

`python_executable`은 Python 실행 파일의 절대 경로 문자열이며 명령 인수는 포함하지 않는다. 예시 경로는 실제 환경에서 확인한 경로로 바꾼다.

```json
{
  "python_executable": "C:/path/to/python.exe"
}
```

`runtime.local.json`은 배포 파일에 포함하지 않고 `.gitignore`로 제외한다. 설치본을 업데이트할 때 기존 설정을 보존한다. 설치 폴더를 삭제하거나 다른 PC·실행 환경을 사용하면 다시 설정해야 할 수 있다.
