# 1. Servlet에서 세션 사용하는 방법
<br>

doGet(), doPost() 메서드의 HttpServletRequest 파라미터에 대해 getSession() 메서드를 호출

getSession() 메서드는 javax.servlet.http.HttpSession 타입의 객체를 리턴 하므로 세션 객체를 생성해야 사용 가능

<br>

### 세션 객체 생성 및 값 저장

> HttpSession session = request.getSession();

> session.setAttribute("ID", "abcd");

- setAttribute 메서드는 같은 이름의 데이터가 이미 존재하면 새로운 값으로 저장하므로 수정도 같은 방법으로 처리

<br>

### 세션 값 불러오기

> HttpSession session = request.getSession();

> String str = (String) session.getAttribute("ID");

 - 리턴 타입은 java.lang.Object이므로 데이터 본래의 타입으로 형변환을 해야 사용 가능

<br>

### 세션 무효화

> session.invalidate();
> session.setMaxInactiveInterval(0);



<br>
<br>
<br>


# 2. JSP에서 세션 사용하는 방법

JSP 에서는 session 내장 변수를 사용

setAttribute, getAttribute, removeAttribute 메서드를 호출

<br>

### 세션 값 저장

> session.setAttribute("ID", "abcd");

<br>

### 세션 값 불러오기

> session.getAttribute("ID");

> String str =  (String) session.getAttribute("ID");

* 리턴 타입은 java.lang.Object이므로 데이터 본래의 타입으로 캐스트 연산을 해야 한다.

<br>

### 세션 삭제

> session.removeAttribute("ID");

<br>

### 세션 무효화

> session.invalidate();
> session.setMaxInactiveInterval(0);
