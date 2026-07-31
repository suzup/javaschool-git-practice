# Spring Boot Java 퀴즈 완성 프로그램

HTML·JavaScript 과정에서 사용한 퀴즈 API를 Java 17, Spring Boot 4.0.7과 MySQL 8.0.46으로 직접 구현한 강의 작업 원본입니다. Gradle은 Spring Initializr가 생성한 Wrapper 9.5.1을 사용하므로 따로 설치하지 않습니다.

처음 환경을 준비한다면 [Windows 11·VS Code·Java 17·MySQL 설치 읽을거리](../../../content/posts/readings/ko/spring-boot-windows-vscode-mysql-setup.md)를 먼저 확인합니다.

## 준비

MySQL Workbench에서 [`database/setup.sql`](database/setup.sql)의 `change_me`를 자신의 비밀번호로 바꾼 뒤 실행합니다. 애플리케이션은 root가 아니라 `quiz_app` 계정으로 접속합니다.

프로젝트 루트에 `.env` 파일을 만들고 실행용과 테스트용 DB 값을 함께 적습니다.

```properties
QUIZ_DB_URL=jdbc:mysql://localhost:3306/java_quiz
QUIZ_DB_USERNAME=quiz_app
QUIZ_DB_PASSWORD=내가 정한 비밀번호

QUIZ_TEST_DB_URL=jdbc:mysql://localhost:3306/java_quiz_test
QUIZ_TEST_DB_USERNAME=quiz_app
QUIZ_TEST_DB_PASSWORD=내가 정한 비밀번호
```

`.env`는 `.gitignore`에 포함되어 있으므로 Git에 올리지 않습니다. `application.properties`와 `application-test.properties`가 이 파일을 명시적으로 읽습니다.

## 실행

프로젝트 루트에서 실행합니다.

```powershell
.\gradlew.bat bootRun
```

브라우저에서 `http://localhost:8080`을 엽니다. 빈 DB로 처음 실행하면 `QuestionDataInitializer`가 Java 기초 문제 다섯 개를 한 번 넣습니다. 서버를 다시 실행해도 문제가 중복되지 않아야 합니다.

## 테스트

테스트도 H2가 아니라 별도의 MySQL DB를 사용합니다.

```powershell
.\gradlew.bat test
```

`@ActiveProfiles("test")`가 테스트 설정을 선택하고, `QUIZ_TEST_DB_*` 값으로 `java_quiz_test`에 접속합니다. 테스트 전후 `java_quiz.answer_attempt`의 행 수가 바뀌지 않아야 합니다.

## 파일을 읽는 순서

문제 조회 요청은 다음 순서로 읽습니다.

```text
QuestionController
→ QuestionService
→ QuestionRepository
→ MySQL
→ QuestionResponse
```

답 제출 요청은 다음 순서로 읽습니다.

```text
AnswerController
→ AnswerService
→ QuestionRepository에서 문제 조회
→ AnswerAttempt.record에서 서버 채점
→ AnswerAttemptRepository에 저장
→ AnswerResult 응답
```

## 확인할 동작

- 문제 목록과 한 문제 조회에서 정답이 노출되지 않음
- 정답 번호를 보내면 정답 여부·정답 번호·해설 응답
- 잘못된 선택 번호는 `422`, 없는 문제는 `404`
- 예상하지 못한 서버 오류를 모두 404나 422로 감추지 않음
- 정답과 오답 제출이 `answer_attempt` 테이블에 저장됨
- 새로고침하면 브라우저 점수는 0이지만 MySQL 누적 통계는 유지됨
- 서버를 재시작해도 문제와 풀이 기록이 유지됨
- 테스트 DB와 실행 DB가 분리됨

## 제작자용 Docker 검증

강의 수강생은 Windows에 설치한 MySQL을 사용합니다. 저장소에서 완성 프로그램을 검증할 때만 별도 Compose 파일을 사용합니다.

```bash
docker compose -f docker-compose.qa.yml run --rm test
docker compose -f docker-compose.qa.yml up -d app
```

두 번째 명령은 `http://localhost:8080`에 완성 화면을 실행합니다.

스터디 실습용 저장소입니다.

## 스터디에서 실행하는 순서

1. `database/setup.sql`을 실행해 계정과 표를 만든다.
2. 프로젝트 루트에 `.env`를 만들어 접속값을 적는다.
3. `./gradlew test`로 테스트를 먼저 확인한다.
4. `./gradlew bootRun`으로 서버를 띄운다.
