# **Web**

### 1)Servlet이란?

***

- 서블릿(servlet)은 서블릿 컨테이너 위에서 작동하는 웹서비스용 자바 인터페이스(javax.servlet.Servlet)의 객체

- HTTP protocol 서비스를 지원하는 javax.servlet.http.HttpServlet 클래스를 상속하여 개발하며, Servlet은 컨테이너에 의해서 실행되고 관리된다.
HTML 변경 시 servlet을 재 컴파일 해야하는 단점.

- **새로고침, 화면이 이동 할때마다 Destroy를 호출 하여 메모리를 회수하며 새로운 서블릿,JSP를 생성한다**


### 2)Servlet 메소드 역할

***

**public void init()**<br>
- XML의 데이터를 읽어서 Map에 저장 (Controller가 기억하고 있다가 요청 하면 바로 모델 클래스를 찾을 수 있게 한다
- CallBack함수<br>
_callback함수란, 프로그래머가 호출하는 메소드가 아니라 시스템 위에서 자동으로 호출되는 메소드_


**public void Service**<br>
- 사용자 요청시에 처리가 되는 영역
- 사용자 요청을 받으면 *_Model 클래스를 찾아_ Model클래스를 통해서 요청 처리후에 결과값을 request,session에 담은 후에
해당 JSP를 찾아 Request를 전송한다. <br>
**MODEL 클래스를 찾기위해서** application.xml 에 등록된 beand을 Map으로 받아 클래스 할당후에 받는다

> Servlet Container는 Service에서는 HttpServletRequest, HttpServletRespo1nse 두 객체를 생성한다.

## 3)web.xml
     
- Servlet, Error page, Listener, Fillter, 보안 설정 등 웹 애플리케이션의 설정 파일이다.
- URL과 실제 서블릿의 매핑 정보도 갖고 있다.
- 하나의 웹 애플리케이션에 하나만 존재
- 보통 Web Document Root 에 WEB-INF 디렉터리 아래에 있다.

### web.xml dtd 역할 
