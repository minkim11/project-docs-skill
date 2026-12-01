---
name: project-docs-setting
description: "Project Docs의 검증용 Python 실행 경로를 확인하고 개인 설정에 저장·변경한다. 사용자가 Project Docs Setting을 명시적으로 호출했을 때만 사용한다. 문서 작성이나 검증 명령 실행은 수행하지 않는다."
---

# Project Docs Setting

사용자가 이 스킬을 명시적으로 호출했을 때 Python 경로만 설정한다. 문서 작성이나 수동 검증 스킬을 자동으로 이어서 실행하지 않는다.

현재 `SKILL.md`가 있는 폴더에서 두 단계 위를 공유 설치 폴더 `<bundle-dir>`로 사용한다. 이 저장소는 세 스킬과 공유 자료를 함께 설치한다.

1. [Python 개인 설정 안내](../../references/python-settings.md)를 읽는다.
2. 사용자가 알려준 Python 실행 경로를 우선 확인한다. 경로가 없으면 안내된 실행 명령만 확인한다. Python 3.10 이상인지와 실제 실행 파일 경로를 이 설정 작업에서만 확인한다.
3. 확인된 경로를 `<bundle-dir>/runtime.local.json`에 저장한다. 실패하면 기존 설정을 보존하고 원인과 필요한 조치를 짧게 안내한다. 의존성 설치나 전역 환경 설정 변경은 하지 않는다.
4. 저장한 실행 경로와 설정 파일 위치만 보고한다. 검증기는 실행하지 않는다.
