## 팀 개발 환경 가이드

- JDK : Corretto 17
- IntelliJ 설정
    - Code Formatter 설정
        - ./.idea 에 위치한 `naver-intellij-formatter.xml` 파일을 이용하여 설정
        - Settings -> CodeStyle -> Java -> Import Scheme
        - Settings -> Tools -> Actions on save -> reformat code, Optimize imports 활성화
    - CheckStyle 설정
        - Plugin CheckStyle 설치
        - ./.idea 에 위치한 `naver-checkstyle-rules.xml` 파일을 이용하여 설정
        - suppression file 의 경우 `./.idea/naver-checkstyle-suppresssions.xml` 지정
    - EnvFile 설정
        - `.env.sample` 토대로 `.env` 파일 생성
        - Plugin 설치 (EnvFile)
        - Run -> Edit Configurations -> EnvFile 활성화 / `.env` 파일 지정