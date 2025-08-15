<!-- wiki/Bootstrapping-Guide.md -->
<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

# Prerequisites (전제조건)
## 필수 전제조건
- **Git**: project 및 wiki submodule clone에 반드시 필요합니다.
	- WSL2/Linux: `sudo apt install git`
	- Windows: [Git for Windows](https://git-scm.com/download/win) 설치
	- macOS: `brew install git` 또는 Xcode Command Line Tools

## 권장 전제조건
- **Python 3.13.5** (venv, pip 사용)
- **pyenv** (버전 관리, 선택)
- **VS Code** (권장 에디터)
- **pip** (패키지 설치)
- **R 4.5.1** (renv 사용)

# R & Quarto 프로젝트
- RStudio를 열고 혹시 특정프르젝트가 열려있으면 닫고, 생성하고자 하는 프로젝트 폴더 상위로 이동 (즉 projects 폴더) 
- 클론
- 해당 프로젝트로 이동
- Rproj의 이름을 자신의 프로젝트 이름으로 변경
- RStudio에서 변경된 이름의 프로젝트를 열어주고
- R console에서 renv::restore() 실행
- 1번 Activate로 진행
- 다시한번 renv::restore() 실행
- .env.example에서 rpy-quarto-template로 된 것들을 자신의 project_name으로 변경
- .env.example 복사하여 .env 파일로 변경
- logs 폴더 생성
- index.qmd를 열어서 setup 청크 실행
- 로그가 잘 작동하면 성공
-

# Repository Cloning
## Cloning with Wiki
- 이 rpy-quarto-template는 버전관리관점에서는 submodule로 Wiki 문서를 포함하고 있습니다.
- Wiki 문서까지 한번에 clone할려면 아래의 clone 명령을 이용할 수 있습니다.
```
git clone --recurse-submodules https://github.com/RPythonStudy/rpy-quarto-template.git <프로젝트-폴더>
```
- wiki 문서를 수정할려면 clone/pull 이후에 master branch로 checkout해야 되며
- submodule 에서 push 한후에 프로젝트에서 wiki를 다시 커밋하고 push해야 원격저장소에 갱신됩니다.

## Cloning without Wiki
- Wiki 문서 없이 template만 clone하려면 아래의 clone 명령을 이용할 수 있습니다.
```
git clone https://github.com/RPythonStudy/rpy-quarto-template.git <프로젝트-폴더>
```

# 프로젝트 폴더 진입
```bash
cd <프로젝트-폴더>
```

# Python 가상환경설치
## 버전일치
- template를 만들 때 사용했던 Python version은 .python-version 파일에 기록되어 있으며 가급적 버전을 일치시켜 주십시오.

## Python Virtual Environment Setup (파이썬 가상환경 설정)
- 프로젝트 폴더에서 아래 명령을 실행하여 가상환경을 생성하고 활성화합니다.
- 이 과정은 Python 3.8 이상에서만 작동합니다.
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
- Windows에서는 활성화명령이 다릅니다.
```cmd
.venv\Scripts\activate
```
# Python Path Configuration (파이썬 경로 설정)
- 자동화 스크립트로 src 폴더의 절대경로를 추출하도록 하였습니다.
- 가상환경의 `site-packages` 폴더에 `project_paths.pth` 파일을 생성하여 src 폴더의 절대경로를 추가하도록 하였습니다.
- 이는 운영체제와 IDE에 무관하게 파이썬 import 경로에 적용됩니다.
- 아래와 같이 자동화스크립트를 시행하시면 됩니다.
```bash
python scripts/bootstrap.py
```


## 2. R 환경 격리 및 활성화
- R:  
	```R
	renv::restore()
	```


## 4. 환경변수 및 설정 파일
- `.env`, `config/config.yml` 등 환경설정 파일 생성 및 주요 옵션 설명

## 5. 로깅 및 디버깅 설정
- `logger.py`, `logger.R` 등 로깅 모듈 사용법 및 레벨 조정 방법

## 6. Quarto 프로젝트 설정
- `_quarto.yml`, `styles.css` 등 Quarto 관련 설정 및 커스텀 방법

## 7. 빌드 및 미리보기
- Quarto:  
	```bash
	quarto render
	quarto preview
	```
- R/Python 스크립트 실행 방법

## 8. 코딩 스타일 및 협업 가이드
- snake_case, 파일 구조, 문서화 규칙 등

## 9. 추가 팁 및 문제 해결
- 자주 발생하는 오류, FAQ, 참고 링크
