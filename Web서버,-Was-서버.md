## Web 서버란?
* 클라이언트가 요청하는 HTML 문서나 각종 리소스를 전달하는 소프트웨어.
* HTTP 프로토콜을 기반으로 하여 클라이언트(웹브라우저 또는 웹 크롤러)의 요청을 서비스 하는 기능
* 해당 소프트웨어를 실행시키는 하드웨어 또한 Web서버라고 한다.
* web서버로는 Apache HTTP서버, NGINX, IIS, WebtoB 등이 있다.

## was(Web Application Server) 서버란?
* 동적 컨텐츠를 제공하기 위해 만들어진 애플리케이션 서버. 웹프로그램을 실행할 수 있는 환경을 제공한다.
* DB조회나 다양한 로직처리를 요구하는 동적인 컨텐츠를 제공하기 위해 만들어진 Application Server.
* Web Container 혹은 Servlet Container 라고 불림
* Was서버로는 Tomcat, Jeus, WebLogic, WebSphere 등이 있음

## Web 서버, Was 서버 차이
* Web서버는 정적인 컨텐츠를 제공하는 서버, Was는 동적인 컨텐츠를 제공하는 서버이다.

## web서버와 was 서버를 분리하여 구성하는 이유
1. 자원이용의 효율성 및 장애 극복, 배포 및 유지보수의 편의성
1. 기능을 분리하여 서버부하를 방지
1. 물리적으로 분리하여 보안을 강화
1. web서버에 여러대의 was 서버를 연결하여 안정적인 서비스 운영 가능(로드밸런싱)
1. 여러 web Application을 서비스 할 수 있다. ex) Java서버, PHP 서버와 같이 다른서버를 하나의 web서버에 연결하여 서비스 할수 잇다.