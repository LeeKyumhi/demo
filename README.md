# demo

코드잇 부트캠프에서 스프링 MVC와 Thymeleaf 응답 처리를 연습한 코드입니다.

## 학습 내용
- 스프링 MVC 웹 애플리케이션: `spring-boot-starter-webmvc`로 내장 Tomcat 서버를 띄웁니다.
- Thymeleaf 템플릿: `src/main/resources/templates` 아래에 HTML 뷰 파일을 둡니다.
- 컨트롤러 클래스: `TestController`를 응답값 실습용으로 둡니다.
- 설정: `application.yaml`에 애플리케이션 이름을 지정합니다.

## 파일
| 파일 | 내용 |
|---|---|
| `src/main/java/com/example/demo/DemoApplication.java` | 스프링 부트 시작 클래스 |
| `src/main/java/com/example/demo/TestController.java` | 응답값 실습용 컨트롤러 |
| `src/main/resources/templates/응답값.html` | Thymeleaf 템플릿 위치의 HTML 파일 |
| `src/main/resources/application.yaml` | 애플리케이션 이름 설정 |

## 실행
IntelliJ에서 `DemoApplication`을 실행하거나 `./gradlew bootRun`을 사용합니다. 서버는 8080 포트에서 시작합니다.
