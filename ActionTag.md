# 액션태그

> ​액션태그란 JSP 페이지 내에서 어떤 동작을 하도록 지시하는 태그 입니다. 예를 들어 페이지 이동, 페이지 include, 자바 빈 생성 등이 있습니다.

```
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="EUC-KR">
<title>Insert title here</title>
</head>
<body>
	
	<jsp:forward page="fo02.jsp">
	<jsp:param value="abcdef" name="id"/>
	<jsp:param value="12345" name="pw"/>
	</jsp:forward>

</body>
</html>
```

```
<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="EUC-KR">
<title>Insert title here</title>
</head>
<body>
	
	<%!
	String id, pw;
	%>
	
	<%
		id = request.getParameter("id");
		pw = request.getParameter("pw");
	%>
	
	id : <%= id %><br>
	pw : <%= pw %>

</body>
</html>
```

## 1) forward

>  - forward는 현재 페이지를 다른 페이지로 전환할 때 사용합니다.

## 2) param

> - forward 액션태그와 param을 이용해서 다른 페이지에 데이터를 전달할 수 있습니다.

## 3) include

> - JSP 페이지 내에 다른 페이지를 삽입하는 액션태그 입니다.

source:https://m.blog.naver.com/pjok1122/221728810379