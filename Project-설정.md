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
        - `.env.sample` 토대로 `.env` 파일 생성, .env 파일 commit 에 포함되지 않도록 주의!
        - Plugin 설치 (EnvFile)
        - Run -> Edit Configurations -> EnvFile 활성화 / `.env` 파일 지정
          - Project Structure 에 해당 모듈이 감지되지 않을 경우 아무것도 뜨지 않습니다.
          - New -> Module from existing sources 에서 해당되는 source 를 지정하고 `import module from existing ...` 을 클릭, `Gradle` 을 선택 후 추가합니다.
    - Docker container 로 올라가있는 DB 와 IntelliJ 의 Datasource 기능을 연결하면 개발에 더 용이합니다. (Optional)
