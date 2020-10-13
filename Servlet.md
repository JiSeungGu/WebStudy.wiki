# **Web**

### 1)Servlet이란?

***

- 서블릿(servlet)은 서블릿 컨테이너 위에서 작동하는 웹서비스용 자바 인터페이스(javax.servlet.Servlet)의 객체

- HTTP protocol 서비스를 지원하는 javax.servlet.http.HttpServlet 클래스를 상속하여 개발하며, Servlet은 컨테이너에 의해서 실행되고 관리된다.
HTML 변경 시 servlet을 재 컴파일 해야하는 단점.

- **새로고침, 화면이 이동 할때마다 Destroy를 호출 하여 메모리를 회수하며 새로운 서블릿,JSP를 생성한다**

### 1-1)Servlet 생명주기

1. 요청이 오면, Servlet 클래스가 로딩되어 **요청에 대한 Servlet 객체**가 생성

2. 서버는 init() 메소드를 호출해서 **Servlet을 초기화** 

3. service() 메소드를 호출해서 Servlet이 **브라우저 요청을 처리**

4. service() 메소드는 특정 **HTTP요청(GET,POST등)을 처리**하는 메소드 Request,Response 호출

5. 서버는 Destroy() 메소드를 호출하여 **Servlet을 제거**

### 1-2)Servlet Container
- 서블릿 생명주기를 관리하고 요청에 따른 스레드를 생성 
- Http를 요청 받아서 Servlet을 실행시키고 결과를 브라우저에게 전달해주는 기능을 가진 컴포넌트
- 

### 1-3)Web Server 
- 웹서버로 들어온 클라이언트의 요청을 받아 컨테이너로 전송하고 웹 컨테이너의 결과값을 받아 클라이언트로 전송한다.
- 
- 



***
### 2)Servlet 메소드 역할

**public void init()**<br>
- XML의 데이터를 읽어서 Map에 저장 (Controller가 기억하고 있다가 요청 하면 바로 모델 클래스를 찾을 수 있게 한다
- CallBack함수<br>
_callback함수란, 프로그래머가 호출하는 메소드가 아니라 시스템 위에서 자동으로 호출되는 메소드_


**public void Service**<br>
- 사용자 요청시에 처리가 되는 영역
- 사용자 요청을 받으면 *_Model 클래스를 찾아_ Model클래스를 통해서 요청 처리후에 결과값을 request,session에 담은 후에
해당 JSP를 찾아 Request를 전송한다. <br>
**MODEL 클래스를 찾기위해서** application.xml 에 등록된 beand을 Map으로 받아 클래스 할당후에 받는다

> Servlet Container는 Service에서는 HttpServletRequest, HttpServletResponse 두 객체를 생성한다.

***

### 3)SendRedirect , Forward 방식 
**SendRedirect**
- sendRedirect 방식에서는 모든 파라미터 정보를 제외하고 단순 페이지만 호출
- 웹 브라우저는 URL을 지시된 주소로 바꾸고 그 주소로 이동, 다른 웹 컨테이너에 있는 주소로 이동이 가능
- 새로운 페이지에서는 request와 response객체가 새롭게 생성된다.


**Forward**
- forward에서는 A.jsp -> Servlet -> B.jsp로 넘어감에 따라 A.jsp가 가지고 있는 파라미터 정보를 가지고 B.jsp로 넘겨준다.
- **RequestDispatcher** 없이 forward하게 되면 A.jsp -> Servlet -> B.jsp로 넘어가지만 그 다음 단계에서 A.jsp의 파라미터를 별도로 저장하지 않는다면 소실된다. 즉,**파라미터 정보 유지를 위해 RequestDispatcher를 사용한다**
- URL은 변경하지 않음
- 현재 실행중인 페이지와 Forwad에 의해 호출될 페이지는 request와 response 객체를 공유


***

### 4)web.xml
     
- Servlet, Error page, Listener, Fillter, 보안 설정 등 웹 애플리케이션의 설정 파일이다.
- URL과 실제 서블릿의 매핑 정보도 갖고 있다.
- 하나의 웹 애플리케이션에 하나만 존재
- 보통 Web Document Root 에 WEB-INF 디렉터리 아래에 있다.



***

## web.xml dtd 역할 

- **Servlet-name** : Servlet 과 Servlet-mapping 을 연결해줄 수 있게 연결고리 같은 역할을 하며 XML내부에서만 사용하는 이름 이므로 임의로 지정

- **Servlet-class** : 서블릿 클래스 파일을 호출할 수 있는 역할이며, 서블릿 클래스 파일의 위치와 클래스 파일명을 작성.

- **url-pattern** : 클라이언트가 요청한 URL의 주소형식이 명시된 URL 패턴과 동일한지 비교하는 역할. Ex) .do 가 맞는지.

### 1) 웹 컨테이너 인식 순서

1. Servlet-mapping에서 url-pattern을 통해 사용자가 요청한 URL과 비교

2. 동일할 경우 Servlet-mapping 의 servlet-name을 통해 servlet 내의 servlet_name과 일치하는 servlet-name을 찾는다.

3. 일치하는 Servlet-name이 있을 경우 해당 Servlet-name 의 Servlet-class를 호출한다 

**이 과정을 URL과 Servlet을 Mapping한다고한다.**

매핑방법 2가지 - XML , Annotation

