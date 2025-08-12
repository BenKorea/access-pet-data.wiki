<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

# 프로젝트 부트스트랩 가이드

## 사전설치
pyenv
pyenv-win (Windows only)

## 1. 템플릿 클론
- 이 template github 버전관리는 submodule로 wiki를 포함하고 있습니다.
-  따라서 아래의 명령으로 한번에 clone하는 것이 편리합니다.
```
git clone --recurse-submodules https://github.com/RPythonStudy/rpy-quarto-template.git <프로젝트-폴더>
```
- 하지만 head가 detached 상태가 되어 특정 커밋을 가리키지 않게 됩니다.
- master branch로 checkout하여 사용하시면 됩니다.

## 0. 파이썬 버전확인 및 pyenv로 설치
- 사용자 환경이 pyenv(pyenv-win)으로 버전관리가 되고 있다고 가정합니다.
- .python-version 파일의 버전을 확인하고 없다면 pyenv(pyenv-win)으로 설치합니다.
```bash
pyenv install 3.13.5
```

## 파이썬 가상환경 설정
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
## 파이썬 경로 설정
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
