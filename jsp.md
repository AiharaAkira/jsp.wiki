# 1) 웹기본

​

html : 웹사이트 제작 가능

---------------------디자인, 기능적 한계

​

HTML : 뼈대

CSS : 디자인

JS : 기능, 이벤트

-------------------- 프로그래밍 언어 JAVA

​

servlet(server + Applet(application))

자바 프로그램

​

사용자 요청을 하면 HTML + CSS + JS 를 만들어내는 프로그램

단순 Web Server 에서는 실행이 안됨

WAS에서 실행 (infinity free)

​

​

내컴퓨터를 WAS로 

node.js

django

..

tomcat

​

# 2)WAS

​

Web Application Server

프로그램 실행 기능 추가된 웹서버

​

톰캣 WAS : 8080

IT바닥의 약속

웹서비스 : 80

​

localhost : 80

port 번호 : 용도에 맞는 문 

​

​

# 3)예제

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<!-- idpw입력 받아서 로그인성공!, 비번 오류!, 존재하지 않은 회원입니다. -->
	<form action="LogIn" method="post">
	아이디<input type="text" name="uid"><p>
	비번<input type="password" name="upw"><p>
	<button>로그인</button>
	</form>
</body>
</html>

```

```
package com.cmw.main;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

//post 메소드 : iso8859-1 인코딩을함
//get 방식 : UTf-8

@WebServlet("/LogIn")
public class LogIn extends HttpServlet {

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		response.setCharacterEncoding("euc-kr");
		PrintWriter out = response.getWriter();
		
		String id = "cmw";
		String pw = "3939";
		String uid = request.getParameter("uid");
		String upw = request.getParameter("upw");
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"euc-kr\">");
		out.print("</head>");
		out.print("<body>");
		
		if(uid.equals(id) && upw.equals(pw)) {
			out.print("<h1 style=\"color: red;\">로그인 성공!</h1><br>");
			out.print("<h1>id:"+uid+"<br>  pw:"+upw+"</h1>");
		}else if(uid.equals(id) && !upw.equals(pw)) {
			out.print("<h1 style=\"color: red;\">비밀번호 오류</h1>");
		}else if(!uid.equals(id) && upw.equals(pw)) {
			out.print("<h1 style=\"color: red;\">아이디 오류</h1>");
		}else {
			out.print("<h1 style=\"color: red;\">회원정보가 존재하지 않습니다.</h1>");
		}
		
		out.print("</body>");
		out.print("</html>");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		//포스트방식 한글 처리할때 
		request.setCharacterEncoding("utf-8");
		
		
		response.setCharacterEncoding("euc-kr");
		PrintWriter out = response.getWriter();
		
		String id = "cmw";
		String pw = "3939";
		String uid = request.getParameter("uid");
		String upw = request.getParameter("upw");
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"euc-kr\">");
		out.print("</head>");
		out.print("<body>");
		
		if(uid.equals(id) && upw.equals(pw)) {
			out.print("<h1 style=\"color: red;\">로그인 성공!</h1><br>");
			out.print("<h1>id:"+uid+"<br>  pw:"+upw+"</h1>");
		}else if(uid.equals(id) && !upw.equals(pw)) {
			out.print("<h1 style=\"color: red;\">비밀번호 오류</h1>");
		}else if(!uid.equals(id) && upw.equals(pw)) {
			out.print("<h1 style=\"color: red;\">아이디 오류</h1>");
		}else {
			out.print("<h1 style=\"color: red;\">회원정보가 존재하지 않습니다.</h1>");
		}
		
		out.print("</body>");
		out.print("</html>");
		
		
	}

}

```

**servlet : 대략적으로 자바코드안에 html코드를 쓰는 느낌**

​

​

## 1.Encording "utf" 로 변경

window > web > html files or css files or  jsp files + 아래 코드 확인

```
<meta charset="UTF-8">

response.setCharacterEncoding("euc-kr");// get방식


		//포스트방식 한글 처리할때 
        response.setCharacterEncoding("euc-kr");
		request.setCharacterEncoding("euc-kr");

```

## 2. get & post

​

 get 방식 : url에 파라미터 직접노출, 데이터 조회 시 자주 사용

​

post방식: url에 파라미터 직접 노출 x, 데이터 수정 시 자주 사용

​

```
<form action="LogIn" method="post">

```
​

## 3.파라미터  얻어오기

```
request.getParameter("파라미터 네임");

```
​

## 4. 출력(out)

```
PrintWriter out = response.getWriter();
out.print("<html>");
​

```

​

# cf)문제 발생시 

​

처음 한번만 실행 (서버 실행)

소스 수정 - 저장 - 브라우저에서 새로고침

------------------------------

톰캣이 버그가 있을때(안될때)

1. 실행 다시

2. 브라우저의 캐시 비우고 새로고침 ->ctrl + shift + r

3. 서버 우클릭 Clean 한 다음 실행 다시

4. Tomcat에 실려있는 프로젝트 지우고 실행 다시

5. 톰캣 다시 잡기

6.재부팅

---------------------

6.파일명 바꿔보기

7.프로젝트 설정 확인

8. 프로젝트 새로 생성

9. 워크스페이스 바꾸기

-----------------------------

already using port

​

​

```
cmd

netstat -o -a -n -p tcp

taskkill -f /pid 그pid

```