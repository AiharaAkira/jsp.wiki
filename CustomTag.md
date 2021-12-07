.jsp에 자바를 쓰는 경우

1. 값을 읽으려고 - EL로 해결

--------------------CustomTag로 해결

2.출력형식 때문에 

3.조건문 반복문

4.이동하려고

​

# CustomTag

-DOM객체 모양 (html) - 실행 떄 자바코드로 바뀌어서 실행

- .jsp 여기서만 

​

<접두어:XXX></접두어:XXX>

CustomTag는 2종류

1. JSP 표준 액션 태그(정품) 

.jsp에서 기본적으로 쓸수있음.

2.JSTL(라이브러리 사용)

​

# 1.forward

<jsp:forward page="second.jsp"></jsp:forward>
cf)redirect는 표준 액션태그에 없음 : forward로 처리

​

흐름 :  index.html(location.href) > HC.java(controller)>index.jsp+home.jsp(view)

>Acontroller.java(controller)>a.jsp(view)

>Bcontroller.java(controller)>b.jsp(view)

​

​

## index.html(location.href)

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<script type="text/javascript" src="js/validCheck.js"></script>
<script type="text/javascript" src="js/check.js"></script>
<script type="text/javascript">
location.href='HC'
</script>
</head>
<body>
	
</body>
</html>
```

index.html에서 실행시 컨트롤러로 바로 연결 시키기(사용자가 url에 주소치고 들어오는 경우예상)

```
<script type="text/javascript">
location.href='HC'
</script>

```

## HC.java(controller)

```
package com.cmw.main;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/HC")
public class HC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	request.setAttribute("contentPage", "home.jsp");
	request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```

연결된index.jsp에서 <jsp:include page="${contentPage}"></jsp:include>를 사용했기 때문에

컨트롤러에서 default로 쓸 어트리뷰트를 아래와 같이 세팅(+home.jsp파일 만들기)

```
request.setAttribute("contentPage", "home.jsp");

```

## home.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
<h1>HOME!!</h1>
</body>
</html>

```

## index.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<link rel=stylesheet href="css/index.css">
<link rel=stylesheet href="css/style.css">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link
	href="https://fonts.googleapis.com/css2?family=Ma+Shan+Zheng&family=Nanum+Pen+Script&display=swap"
	rel="stylesheet">
</head>
</head>
<body>

	<table id="site">
		<tr>
			<td id="title"><a href="HC">AKIRA SITE</a></td>
		</tr>
		<tr>
			<td id="menu">
			<a href="AController">A</a> 
			<a href="BController">b</a> 
			
		</tr>
		<tr>
			<td>
				<jsp:include page="${contentPage}"></jsp:include>
			</td>
		</tr>
	</table>

</body>
</html>

```
A와 b링크 클릭시 Acontroller 와 Bcontroller로 연결

```
<a href="AController">A</a> 
<a href="BController">b</a> 

```

## Acontroller.java

```
package com.cmw.main;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/AController")
public class AController extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setAttribute("contentPage", "a.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```

<a href="">태그는 get방식 요청이기 때문에 doGet메소드 사용 + include될 어트리뷰트 세팅 + a.jsp생성

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
<h1> AAAAAAAAAAAAAAA</h1>
</body>
</html>

```

## Bcontroller.java

```
package com.cmw.main;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/BController")
public class BController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setAttribute("contentPage", "b.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```
## b.jsp

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
<h1> BBBBBBBBBBBBBB</h1>
</body>
</html>
```
A때와 동일하게 작업