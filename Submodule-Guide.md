<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

# 문서목적
이 문서는 사용자가 rpy-quarto-template 등에서 submodule로서 wiki가 포함된 경우 사용자가 이를 clone 시 포함시키는 것과 이후 프로젝트 내에서 submodule로서 wiki를 사용하는 데 필요한 절차를 정리한 것입니다.

# Cloning with Wiki
- Wiki 문서까지 한번에 clone할려면 아래의 clone 명령을 이용할 수 있습니다.
```
git clone --recurse-submodules https://github.com/RPythonStudy/rpy-quarto-template.git <프로젝트-폴더>
```
- wiki 문서를 수정할려면 clone/pull 이후에 master branch로 checkout해야 되며


---

## 1. 프로젝트 클론 직후 1회 실행

프로젝트와 wiki 서브모듈을 함께 초기화합니다.

```bash
# 프로젝트와 wiki를 함께 클론
git clone --recurse-submodules https://github.com/<OWNER>/<REPO>.git

# 또는 이미 프로젝트를 클론한 경우
cd <REPO>
git submodule update --init --recursive
```

---

## 2. 매번 **작업 시작 전** 점검

원격 wiki 브랜치와 로컬 wiki 브랜치를 동기화합니다.

```bash
# 메인 프로젝트 최신화
git pull

# wiki 최신화 (원격 변경 사항 반영)
cd wiki
git pull origin master    # 또는 main
cd ..
```

> ⚠️ wiki 디렉토리에서 pull할 때 충돌이 나면,
> 로컬 변경을 먼저 커밋/스태시한 후 진행하세요.

---

## 3. wiki 변경 후 **푸시 전** 점검

작업한 wiki 내용이 브랜치 위에 있고, 원격과 차이가 없는지 확인합니다.

```bash
git submodule status wiki
```

출력 예시:
```
 61dc9f4c8e3e8c2b2c2b2c2b2c2b2c2b2c2b2c2b wiki (heads/master)
```
- 커밋 해시와 브랜치가 최신 상태인지 확인

---

## 4. wiki 변경사항 푸시

```bash
# wiki 디렉토리에서 변경사항 커밋
git add .
git commit -m "Update wiki"
git push origin master    # 또는 main

# 상위 프로젝트로 돌아와서 submodule 커밋 반영
cd ..
git add wiki
git commit -m "Bump wiki submodule"
git push
```

---

## 5. 전체 동기화(협업 시 권장)

협업 중에는 프로젝트와 wiki를 한 번에 최신화합니다.

```bash
git pull --recurse-submodules
git submodule update --init --recursive
```

---

## 6. 상태 점검 한 줄 명령 모음

```bash
# wiki 최신 커밋이 브랜치와 원격에 있는지 확인
cd wiki && git fetch origin && git status && cd ..
```

---

📌 **Tip**
- `.gitmodules`에 wiki 브랜치를 지정해 두면, `git submodule update --remote wiki`로 최신 브랜치를 추적할 수 있습니다.
- 매번 wiki를 갱신해야 하는 프로젝트라면, 스크립트로 자동화하는 것도 좋습니다.
