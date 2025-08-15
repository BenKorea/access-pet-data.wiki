<!-- wiki/R-Logging-Reference.md -->
<!-- AI Agent Reference -->

# 문서목적
개발자가 AI 에이전트에게 R 스크립트 자동생성을 요청할 때, `logger.R`를 활용하는 참조입니다.
프로젝트와 관련하여 개발자가 AI agent에게 스크립트 자동생성을 요청할 때 AI agent가 참고해야 할 Logging Framework 관련 지침에 대한 참조를 제공함을 목적으로 합니다.

# 소스코드
- `src/R/logger.R` 사용

# 환경변수참조
- .env파일로부터 PROJECT_NAME, LOG_LEVEL, SERVICE_LOG_PATH 로딩

# 사용가능함수
- 함수: log_debug, log_info, log_warn, log_error
- log_fatal은 파이썬과 함수명을 통일하기 위해 log_critical로 래핑

# 정책
- 정책상 logs 폴더 직접생성해야 하고, 권한 오류 발생가능


# 예시
```r
# logger.R 로드
source("src/R/logger.R")

# 환경변수 설정 (렌더링/실행 전)
Sys.setenv(
  PROJECT_NAME = "Template",
  LOG_LEVEL = "DEBUG",
  SERVICE_LOG_PATH = "logs/service.log",
  AUDIT_LOG_PATH = "logs/audit.log"
)

# 로그 작성
log_info("정보 메시지")
log_error("에러 메시지")
log_debug("디버그 메시지")

# 감사 로그
audit_log("사용자_행동", detail = list(action = "login", status = "성공"))

```

# 주의사항
- 로그 경로(`logs/`)는 직접 생성해야 하며, 자동 생성되지 않습니다. 권한 오류 발생 시 예외 처리 필요
- 환경변수 미설정 시 Quarto 렌더링 등에서 오류 발생 가능
- R의 경우 파이썬과 달리 로그 포맷, 핸들러 등은 `config/logging.yml`에서 관리하지 않습니다.
