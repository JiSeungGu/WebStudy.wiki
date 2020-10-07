### EL <br>
     => Express Language = > 화면 출력<br>
     

==> 실무 : 자바,HTML(Web) ==> 분리 해서 사용<p>

자바,HTML(Web ==> 자바에서 가지고 오는 데이터 출력 (HTML안에는 자바데이터를 출력할 수 있는 기능이 없다) 따라서, 출력할 수 있는 기능을 제공하는게 EL<br>

제어문(HTML에는 존재하지 않는다) => 태그형식으로 제어문 제공 (JSTL)<p>
EL + JSTL ==> 스피링에서는 출력용으로 사용 <br>
스프링 : 데이터베이스, 기타 자바 기능을 관리,  출력은 JSP로 출력을 한다 => EL, JSTL ( '<%=' 을 사용하지 않고 제공하는 기능을 사용한다)<br>

** <% %> 형식이 아닌 태그형의 프로그램으로 전환! **<br>
- 따라서  html위에서 변수를 전달받는 부분도 <% 으로 설정하면 안된다.<br>

==> EL 사용 방법 [( <% %> )는 모든 내용이 사라진다] => 선언문 <br>
  => ${}<br>
  => ${자바의 일반변수(X)}<br>
  => ${requestScope.변수} =>  1) request 2) application 3)session 에 저장할 수 있다.<br>

## EL<br>
    *1)Scope => 어디에 저장된 데이터
    = requestScope.키명
    = sessionScope.키명
## ${} 출력 방법 <p>
    String name="홍길동";
    String sex="남자";
    **(일반 JSP)** <%=name %>
    **(EL  형식)**

    방법 1) 
    request.setAttribute("name",name);
    request.setAttribute("sex",sex);

    방법 2)
    session.setAttribue("name",name);
    session.setAttribue("sex",sex);

    방법 3)
    application.setAttribute("name",name);
    application.setAttribute("sex",sex);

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
application.setAttribute("id", "admin3");<br>

${id}의 출력은 ==> admin1값이 출력된다.<br>
한페이지에서 저장하고 사용하려면 request 모든 페이지에서 사용하려면 application, session을 사용하다.<br>


## EL 에서 사용하는 연산자<br>

### 산술연산자<br>
    > = + : 순수하게 숫자만 계산<br>
    =   $(10+"10") = 20<br>
    =   $(10+10) = 20<br>
    =   $(10+null) = 10  (산술연산자에서 null값을 0으로 처리<br>
    =   $(10+"10 ") => 오류 <br>
    / : 0으로 나눌 수 없다, 정수/정수 =  실수(5/2=2.5)

### 비교연산자
    =비교 연산자 :결과값 (true/false) =>조건문
    == : 문자열도 ==으로 비교한다 ${id='admin'}

    $(id eq 'admin'}
    ==equals
    != : 문자열도 !=으로 비교한다 &{id != 'admin'}

    $(id ne 'admin')
    !=not equals

    비교
    < 표현식 lg
    > 표현식 gt
    <=표현식 le
    > 표현식 ge


***

## **Core**<br>
    **1. 변수 선언** <br>
    <c:set var="id" value="admin"> c가 나오면 변수를 선언할 수 있음<br>
    ==> REQUEST.setAttribute("id",admin) 와 똑같은 말<br>
    id = var(키명)<br>
    admin = value<br>

		
### **2. 제어문**<br>

### 2-1) for 문 <br>
    *<c:if test="조건문"> <br>
    *<c:for var="i" begin="1" end="10" step="1">  == for(int i=1;i<=10;i++) <br>
    * end는 포함된 숫자 이다.<br>
    * step은 '증가'는 가능하지만 '감소'는 **불가능** 하다 <br>
    * step="1"은 생략이 가능하다 (default 자동 1씩 증가) <br>

### 2-2) for each 문 <br>

    <c:forEach var="vo" items="list">
    * items ==> 배열,컬렉션에 사용이 가능하다

    Ex) <br>
    String color="red,green,blue,black,yellow";
    StringTokenizer st=new StringTokenizer(color,",")
    <c:forTokens var="s" value="red,green,blue,black,yellow" delims=",">
    delims = 구분 문자

### 2-3) Switch문장 <br> 

    <c:choose> (조건이 2개 이상일때)

    <c:when test=="조건">처리문장</c:when>
    <c:when test=="조건">처리문장</c:when>
    <c:when test=="조건">처리문장</c:when>

    <c:otherwise>디폴트(조건이 없는 경우)</c:otherwise>
    </c:choose>

    *문자열 자르기
    <c:forTokens var="" value="id|sex|name|pwd" delims="|">
 

###  2-4)URL 화면이동 

    <c:redirect url="이동할 주소"> response.sendRefirect("");


## 3.fmt : 변환 

### 3-1)날짜 변환
    
    <fmt:formatData value="변경된 날짜 데이터" pattern="">
        년도 : yyyy  (2자리는 yy)
        월   : M, MM (대문자) M => (1,2,3,....,10,11,12) . MM => (01,02,03...10,11,12)
        일   : dd
       시간  : HH
        분   : mm (소문자)
        초   : ss 
       ==========================> SimpleDataFormat(pattern에 지정된 형식)

### 3-2) 숫자 변환
    
    <fmt:formatNumber value="변경할 숫자" pattern="00,000">
        오라클 :9 , 자바 :0 으로 표현 
    예)<fmt : formatNumber value="900000" pattern="00.000"> => 90,000
       <fmt : ~> ==> out.println()

### 3-3) function(fn) : Strin메소드 호출

    length(), subString(), split(), trim(), toUpperCase()
    tolowerCase(), replace(), indexOf(),  startwith(), endwith()
    =====================================JavaScript
    ${fn:length("abcdefg")}
    ${fn:substring(문자열,1,5)}

### 번외

    <c: out value=""> => System.out.println()과 동일하다

**JSTL (Java Standard Tag Library)** 
*자바의 문법을 태그형으로 제공 

**JSTL 속성)**
- core : 변수 설정, 제어문, URL, 파일 이동
- fomat: 문자 변환, 날짜 변환, 숫자 변환
- fn : 문자열 함수, 컬렉션 함수를 제어
- xml: xml  파싱
- sql: 오라클 연결<br>

2-4) if 문<br>
<c:if> ==============<c:else>가 없다<br>
