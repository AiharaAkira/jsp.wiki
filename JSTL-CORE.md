# jstl
 (JavaServer Pages Standard Tag Library)

core - if, for등등

​

jstl을 쓰기위해서는 라이브러리가 필요 JAR 파일을  먼저 lib 폴더에 넣자.

​

흐름 : index.html(location연결)>HC.java(controller)>index.jsp + home.jsp(view)>JSTLC.java(controller)>input.jsp(view)> JSTLC.java(controller)>BirthCal.java(model)>Menu.java(bean)>output.jsp(view)

​

​

##  index.html(location연결)

​

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<script>location.href='HC'</script>
</head>
<body>

</body>
</html>

```

자바스크립트로 컨트롤러에 연결

+index류 파일 들은 이후에 패키지를 생성하면 경로가 복잡해지니 webapp최상단에 두자

​

​

## HC.java(controller)

```
package com.cmw.hc;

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

자바스크립트로 받게 되면 Get방식으로 받으니, doGet메소드 사용 + jsp:include 쓸거기 때문에 미리 어트리뷰트값을 만들어 두자.

​

+컨트롤러에서 바로 index.jsp로 넘어 갈수 있게 forward 사용

​

## index.jsp + home.jsp(view)

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<link rel="stylesheet" href="css/index.css">
</head>
<body>
	<table id="siteTitle">
		<tr>
			<td align="center"><a href="index.jsp">Akira's Home</a></td>
		</tr>
	</table>
	<table id="siteContent">
		<tr>
			<td align="center"><jsp:include page="${contentPage}"></jsp:include></td>
		</tr>
	</table>
	<table id="siteMenu">
		<tr>
			<td><a href="JSTLC"> JSTL-Core</a> </td>
			
		</tr>
	</table>
</body>
</html>

```

include써서 미리 설정 해둔 어트리뷰트 받을 수 있게 하고

+a태그로 컨트롤러 서블릿으로 넘어갈수 있게 해주자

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
	<img id="homeImg" src="1.jpg">
</body>
</html>

```
<어트리뷰트에 해당되는 jsp파일>

​

​

## JSTLC.java(controller)

```
package com.cmw.jstl;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/JSTLC")
public class JSTLC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	
		if (!request.getParameterNames().hasMoreElements()) {
			
			request.setAttribute("contentPage", "jstl/input.jsp");
		}else {
			BirthCal.cal(request);
			request.setAttribute("contentPage", "jstl/output.jsp");
		}
		request.getRequestDispatcher("index.jsp").forward(request, response);

	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}

```

if문을 써서 값을 입력받기 위한 폼을 출력해주자 (파라미터 없음, 인풋페이지)

 파라미터가 있는 뜻인데 앞에 !NOT로 뒤집었기 때문에

 현재상태는 파라미터가 없다는 뜻

​

## input.jsp(view)

​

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
	<form action="JSTLC">
		 출생년도: <input name="birth"><p>
		<button>확인</button>
	</form>
</body>
</html>

```

당연히 파라미터가 없기 때문에 인풋페이지로 넘어오고 잊제 파라미터를 받아주자

​

파라미터를 받으면 JSTLC.java(controller)로 돌아와서 Model로 넘어감

## BirthCal.java(model)

```
package com.cmw.jstl;

import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;

import javax.servlet.http.HttpServletRequest;

public class BirthCal {

	

	public static void cal(HttpServletRequest request) {
		int birth = Integer.parseInt(request.getParameter("birth"));
		Date d = new Date();
		SimpleDateFormat sdf = new SimpleDateFormat("yyyy");
		int curYear = Integer.parseInt(sdf.format(d));
		int birthR = (curYear-birth+1);
		
		int ar[] = {1,3, 5,7,9};
		
		ArrayList<Menu> menus = new ArrayList<Menu>();
		menus.add(new Menu("김치찌개", 6000));
		menus.add(new Menu("볶음밥", 7000));
		menus.add(new Menu("똠양쌀국수", 10000));
		menus.add(new Menu("팟타이", 13000));
		
		request.setAttribute("menus", menus);
		request.setAttribute("ar", ar);
		request.setAttribute("birth", birthR);
	}

}

```

모델에서 파라미터 값들 작업 후 + ArrayList를 만들어준다. 

이때 제네릭에 들어갈 클래스가 필요하기 때문에 자바 빈 생성

​

## Menu.java(bean)

```
package com.cmw.jstl;

public class Menu {
	private String name;
	private int price;
	
	public Menu() {
		// TODO Auto-generated constructor stub
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public int getPrice() {
		return price;
	}

	public void setPrice(int price) {
		this.price = price;
	}

	public Menu(String name, int price) {
		super();
		this.name = name;
		this.price = price;
	}
	
	
}

```


필드+기본  생성자 +getter&setter+오버로딩 생성자를 만든다

​

##  output.jsp(view)

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<h1>당신의 나이: ${birth}살</h1>
	

	<%-- 	<c:if test="${birth > 19}">
	<h1>Hello Hutao!</h1>
	</c:if> --%>

	<!-- if, else if -->

	<c:choose>
		<c:when test="${birth > 19}">
			<h1>Hello Hutao!</h1>
		</c:when>
		<c:when test="${birth > 10}">
			<h1>Hello Raiden!</h1>
		</c:when>
		<c:otherwise>
			<h1>Hello Eura!</h1>
		</c:otherwise>
	</c:choose>

	<hr>

	<c:forEach var="a" begin="1" end="${birth}" step="2">
		${a}
	</c:forEach>
	<hr>
	<c:forEach var="c" items="${ar }">
		${c}
	</c:forEach>
	<hr>

	
	<c:forEach var="m" items="${menus}">
	${m.name}
	${m.price}원
	</c:forEach>



	<table>
		<tr>
			<td>메뉴</td>
			<td>가격</td>
		</tr>
		<c:forEach var="m" items="${menus}">
		<tr>
		<td>
		${m.name}
		</td>
		<td>
		${m.price}원
		</td>
		</tr>
		</c:forEach>
	</table>
</body>
</html>

```
이번엔 파라미터가 있기 때문에 else에 있는 아웃풋페이지로 연결

라이브 러리 넣어둔 대로 jstl로 작업

# 사용했던 jstl관련 코드

​

jstl임포트

<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
​

​

## 조건문(if)

<c:if test="${birth > 19}">
	<h1>Hello Hutao!</h1>
	</c:if>
조건문(if+else if+else)

	<c:choose>
		<c:when test="${birth > 19}">
			<h1>Hello Hutao!</h1>
		</c:when>
		<c:when test="${birth > 10}">
			<h1>Hello Raiden!</h1>
		</c:when>
		<c:otherwise>
			<h1>Hello Eura!</h1>
		</c:otherwise>
	</c:choose>
## 반복문(for) 

단점 : 역순이 안됨 (step에 음수 x)

	<c:forEach var="a" begin="1" end="${birth}" step="2">
		${a}
	</c:forEach>
## 반복문(for인데 배열사용)

<c:forEach var="c" items="${ar }">
		${c}
	</c:forEach>