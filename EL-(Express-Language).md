el.jsp
### EL 
     => Express Language = > 화면 출력
     

==> 실무 : 자바,HTML(Web) ==> 분리 해서 사용<p>

자바,HTML(Web ==> 자바에서 가지고 오는 데이터 출력 (HTML안에는 자바데이터를 출력할 수 있는 기능이 없다) 따라서, 출력할 수 있는 기능을 제공하는게 EL

제어문(HTML에는 존재하지 않는다) => 태그형식으로 제어문 제공 (JSTL)<p>
EL + JSTL ==> 스피링에서는 출력용으로 사용 
스프링 : 데이터베이스, 기타 자바 기능을 관리,  출력은 JSP로 출력을 한다 => EL, JSTL ( '<%=' 을 사용하지 않고 제공하는 기능을 사용한다)

** <% %> 형식이 아닌 태그형의 프로그램으로 전환! **

==> EL 사용 방법 [( <% %> )는 모든 내용이 사라진다] => 선언문 
  => ${}
  => ${자바의 일반변수(X)}
  => ${requestScope.변수} =>  1) request 2) application 3)session 에 저장할 수 있다.

  ${} 출력 방법<p>
       String name="홍길동";<br>
       String sex="남자";<br>
    **(일반 JSP)** <%=name %><br>
    **(EL  형식)** <br>
방법 1) <br>
request.setAttribute("name",name);<br>
request.setAttribute("sex",sex);<br>

방법 2)<br>
session.setAttribue("name",name);<br>
session.setAttribue("sex",sex);<br>

방법 3) <br>
application.setAttribute("name",name);<br>
application.setAttribute("sex",sex);<br>

출력 방법)
이름:${name}, 성별:${sex}<br>
<%= request.getAttribute("name")%>
`다른 변수명의 출력은  ${ 변수명} 으로 사용해도 상관없지만`
`같은 변수명의 출력은 session.name session.sex, applicationScope.name application.sex 표현으로 출력을 해줘야 한다.`<p>

적용 순서
 request => session => application 순으로 저장이 된다.<p>

Ex) <br>
request.setAttribute("id", " admin1");<br>
session.setAttribute("id", " admin2");<br>
application.setAttribute("id", " admin3");<br>

${id}의 출력은 ==> admin1값이 출력된다.