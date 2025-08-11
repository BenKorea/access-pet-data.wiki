> 프로젝트에 Wiki 문서를 만들고 github Wiki 문서와 버전관리를 하는 방법입니다.

1. 원격저장소에 Wiki 문서를 하나 만들어 wiki 원격저장소를 생성합니다. 

2. 기존 디렉토리에서 submodule로 wiki 생성
```bash
git submodule add https://github.com/<OWNER>/<REPO>.wiki.git wiki
```