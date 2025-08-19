<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

# 문서 목적

이 문서는 submodule이 포함된 원격 저장소(프로젝트)의 Git 버전 관리 및 submodule 운용 방법을 안내합니다.

# Submodule 포함 저장소 클론

- submodule을 포함한 저장소를 최초로 복제(clone)할 때는 아래 예시 명령을 사용할 수 있습니다.

```bash
git clone --recurse-submodules <원격저장소 URL> <로컬폴더명>
```
- RPythonStudy/platform-services 저장소 예시
```bash
git clone --recurse-submodules https://github.com/RPythonStudy/platform-services.git platform-services
```
- RPythonStudy/ai4ref 저장소 예시
```bash
git clone --recurse-submodules https://github.com/RPythonStudy/ai4ref.git ai4ref
```
- RPythonStudy/ai4rm 저장소 예시
```bash
git clone --recurse-submodules https://github.com/RPythonStudy/ai4rm.git ai4rm
```

- 클론 후 `git submodule status`로 확인하면, submodule의 HEAD가 브랜치가 아닌 특정 커밋(detached HEAD)을 가리키는 경우가 있습니다.  
- 이 상태에서 submodule(wiki 등)을 수정하면 버전 관리가 꼬일 수 있으므로, 반드시 submodule 디렉토리로 이동하여 브랜치(master/main 등)를 checkout한 후 작업해야 합니다.

```bash
cd wiki
git checkout master
```

# Submodule 원격 저장소 변경

- submodule의 원격 저장소 URL을 변경하려면 아래 예시 명령을 사용할 수 있습니다.  
- 프로젝트 루트에서 실행하세요.

```bash
git submodule set-url <submodule명> <새 원격저장소 URL>
```

- 예시 (SSH 사용):
```bash
git submodule set-url wiki git@github.com:BenKorea/access-pet-data.wiki.git
```

- 위 명령은 `.gitmodules` 파일을 자동으로 업데이트합니다.  
- SSH 연결은 인증이 간편하며, HTTPS는 사용자 인증을 추가로 요구할 수 있습니다.

# Submodule 변경사항 반영(Push)

- submodule에서 변경 후에는 반드시 아래 순서로 커밋 및 푸시해야 합니다.
1. submodule 디렉토리에서 변경사항 커밋 및 푸시
2. 상위(super) 프로젝트로 이동하여 submodule의 커밋 변경을 반영(스테이징, 커밋, 푸시)

# Submodule update
- 루트에서 실행 예시
```bash
git submodule foreach 'git checkout master && git pull origin master'
```

- 위 명령은 submodule의 변경사항을 가져오지만, 상위 프로젝트의 커밋에는 반영되지 않습니다.  
- 따라서 아래 단계를 추가로 수행해야 합니다.
```bash
git add wiki
git commit -m "Update wiki submodule"
git push
```
- submodule의 HEAD가 브랜치 또는 커밋을 가리키는지에 따라 동작이 다를 수 있으니, 항상 브랜치 상태를 확인하고 작업하세요.
