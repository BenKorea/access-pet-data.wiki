<!-- wiki/Bootstrapping-Guide.md -->
<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

> Github의 특정프로젝트를 로컬로 클론하고, 프로젝트를 준비하는 과정을 안내합니다.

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

# Repository Cloning
- RStudio/RStudio-server/VS code 등의 IDE에서 Git을 사용하여 프로젝트를 클론할 수 있습니다.
- 클론으로 생성하고자 하는 폴더 위에 빈 프로젝트 상태에서 터미널에서 시작합니다.
## Cloning with Wiki
- Clone 대상 프로젝트가 submodule로 Wiki 문서를 포함하고 있고,
- 사용자가 Wiki 문서까지 한번에 clone하기를 원한다면,
- 아래의 clone 명령으로 한번에 clone 할 수 있습니다.
```
git clone --recurse-submodules https://github.com/RPythonStudy/rpy-quarto-template.git rpy-quarto-template
```
- wiki 문서를 수정하지 않는다면 추가 작업은 필요 없습니다.
- 하지만 추가작업을 원한다면 아래를 반드시 고려해야 합니다.
- submodule의 경우 clone 된 후 head가 detach 상태이므로 수정 작업을 하기전에 반드시 wiki 폴더로 이동하여 master branch로 checkout해야 합니다.
```bash
cd wiki
git checkout master
```

## Cloning without Wiki
- Wiki 문서 없이 clone 대상 프로젝트만만 clone하려면 아래의 clone 명령을 이용할 수 있습니다.
```
git clone https://github.com/RPythonStudy/rpy-quarto-template.git <프로젝트-폴더>
```

## Cloning 검증
- 원하는 <프로젝트-폴더>가 생성됨을 IDE로 확인하시면 됩니다.

# 프로젝트 준비
## 프로젝트 이름 변경
- RStudio에서는 *.Rproj 파일로 프로젝트를 관리합니다.
- VS code에서는 *.code-workspace 파일로 프로젝트를 관리합니다.
- R 프로젝트에서 <프로젝트-폴더>와 <프로젝트-폴더>.Rproj 이름이 일치하도록 수정한 후 프로젝트를 활성화하여 진행하시길 바랍니다.
- Python 프로젝트에서 <프로젝트-폴더>와 <프로젝트-폴더>.code-workspace 이름이 일치하도록 저장한 후 진행하시길 바랍니다.


## .env 생성
- 이 프로젝트는 R과 Python, 그리고 Quarto 에서도 로그함수를 통해 개발자와 원하는 출력을 화면과 파일로 출력하는 기능이 내장되어 있습니다.
- 이를 위해서는 .env에 적절한 내용을 설정해야만 오류 없이 진행됩니다.
- .env.example를 복사하여 .env를 생성하고 여기에 아래의 예시처럼 생성하고자 하는 프로젝트의 사항들을 설정합니다.
```bash
# 프로젝트 이름
PROJECT_NAME=ai4ref

# 로그 레벨 (DEBUG, INFO, WARNING, ERROR, CRITICAL)
LOG_LEVEL=INFO

# 로그 경로 (운영체제별 예시)
# Linux(WSL2)
SERVICE_LOG_PATH=/home/ben/projects/ai4ref/logs/service.log
AUDIT_LOG_PATH=/home/ben/projects/ai4ref/logs/audit.log

# macOS
# SERVICE_LOG_PATH=$HOME/ai4ref/logs/service.log
# AUDIT_LOG_PATH=$HOME/ai4ref/logs/audit.log

# Windows
# SERVICE_LOG_PATH=%USERPROFILE%/ai4ref/logs/service.log
# AUDIT_LOG_PATH=%USERPROFILE%/ai4ref/logs/audit.log

```
- PROJECT_NAME은 소문자 폴더명과 일치해야 합니다.
- LOG_LEVEL은 필요에 따라 조정할 수 있습니다.
- SERVICE_LOG_PATH와 AUDIT_LOG_PATH는 실제 로그 파일 경로에 맞게 수정해야 합니다.
- 이 프로젝트에서 사용하는 logging framework는 저자가 개발중인 개인정보보호 프로젝트에서 차용해 왔습니다. 따라서 정책상 `logs` 폴더가 필요하지만 자동으로 생성되지 않습니다. 없으면 오류가 발생하니 수동으로 생성하셔야 합니다.


## Python 프로젝트 준비

### Python 버전선택
- 이 프로젝트 개발에 사용된 Python 버전은 프로젝트폴더 .python-version 파일에 기록되어 있으며, 가급적 같은 버전을 사용하시기 바랍니다.
- 프로젝트에 해당 버전을 사용하는 것은 Python 버전 관리 도구인 pyenv를 사용하는 것을 권장합니다.
- 터미널에서 아래의 명령으로 프로젝트에 적용될 Python 버전을 설정합니다.
```bash
pyenv local 3.13.5
```

### Python 가상환경설치
-	터미널에서 아래의 명령으로 가상환경을 생성합니다.
```bash
python -m venv .venv
```
-	가상환경을 활성화합니다.
```bash
source .venv/bin/activate
```
- Windows에서는 아래의 명령으로 활성화합니다.
```cmd
.venv\Scripts\activate
```
- pip를 업그레이드 합니다.
```bash
pip install --upgrade pip
```
- 프로젝트에 필요한 패키지를 requirements.txt를 이용해서 설치합니다.
```bash
pip install -r requirements.txt
```
### Module Import Path
- 파이썬 프로젝트에서 모듈을 임포트 경로를 설정하는 방법은 여러가지 이니다.
- 이 프로젝트에서는 운영체제나 IDE에 관계없이 일관된 방식으로 모듈을 임포트할 수 있도록 설정하였습니다.
- 이는 가상환경의 `site-packages` 폴더에 `project_paths.pth` 파일을 생성하여 src 폴더의 절대경로를 추가하는 방식입니다.
- 아래의 자동화 스트립트를 실행하시면 됩니다.
```bash
python scripts/bootstrap.py
```

### Python 준비완료 검증
- logger framework와 module import path를 한번에 검증할 수 있도록 bootstrap.py를 작성하였으므로 로그가 정상적으로 출력되면 준비완료된 것입니다.

## R 프로젝트 준비

### R 버전선택
- 이 프로젝트 개발에 사용된 R 버전은 프로젝트폴더 .R-version 파일에 기록되어 있으며, 가급적 같은 버전을 사용하시기 바랍니다.
- RStudio에는 R 버전을 선택할 수 있으므로 이를 이용하시면 됩니다.
- RStudio server에서는 R 버전관리툴 rig를 사용하실 수 있습니다.

### renv 패키지 관리
- R 프로젝트에서는 `renv` 패키지를 사용하여 패키지 의존성을 관리합니다.
- 아래의 명령으로 `renv`를 초기화하고 필요한 패키지를 설치할 수 있습니다.
```R
renv::restore()
```
- 최초의 renv::restore()는 1.2.3 옵션이 있으며 1번을 선택하시면 됩니다.
- 그리고 1번에 의한 실행 후에는 renv::restore()를 다시 한번 실행해주시면 됩니다.

### R 프로젝트 준비 완료 검증
- posts/about.qmd 파일을 열어서 setup 청크를 실행하여 로그가 잘 출력되는지 확인합니다.

## Quarto 프로젝트 준비 완료 검증
- posts/about.qmd 파일을 열어서 Preview를 실행하고 터미널에서 quarto render가 오류없이 실행되면 준비가 완료된 것입니다.
