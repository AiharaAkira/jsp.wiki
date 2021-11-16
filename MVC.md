# MVC패턴

​

MVC 는 Model, View, Controller의 약자 입니다. 하나의 애플리케이션, 프로젝트를 구성할 때 그 구성요소를 세가지의 역할로 구분한 패턴입니다. 

​

# View

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<form action="HomeController" method="post">
	<table>
		<tr>
			<td>상품가격 : <input name="p"> </td>
		</tr>
		<tr>
			<td>지불한 돈 : <input name="m"></td>
		</tr>
		<tr>
			<td> <button>잔돈 계산</button> </td>
		</tr>
	</table>
	</form>
</body>
</html>
```

# Controller

```
package com.cmw.main;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/HomeController")
public class HomeController extends HttpServlet {

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.getRequestDispatcher("index.html").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		Exchange.calc(request);
		request.getRequestDispatcher("output2.jsp").forward(request, response);
	}

}
```

# Model

```
package com.cmw.main;

import javax.servlet.http.HttpServletRequest;

public class Exchange {

	public static void calc(HttpServletRequest request) {
		//값 받기
		int p = Integer.parseInt(request.getParameter("p"));
		int m = Integer.parseInt(request.getParameter("m"));
		int ex = 0;
		String say = null;
		if(p < m) {
			ex = m - p;
			say = "잔돈 여기 있습니다 ~";
		}else if(p > m) {
			say = "돈이 모자른데요?";
			
		}else {
			say = "감사합니다.";
		}
//		request.setAttribute("p", p);
//		request.setAttribute("m", m);
//		request.setAttribute("say", say);
//		request.setAttribute("ex", ex);
		
		// 위에 처럼 필요한 것들을 따로 실어서 보내도 되는데 
		// 한데 뭉쳐서 보내는거.(객체)
		
		Result r = new Result(p, m, ex, say);
		request.setAttribute("rr", r);
		
		
	}
}
```

# bean

```
package com.cmw.main;
//자바 빈
public class Result {
	private int price;
	private int money;
	private int exchange;
	private String say;
	
	public Result() {
		// TODO Auto-generated constructor stub
	}
	
	

	public Result(int price, int money, int exchange, String say) {
		super();
		this.price = price;
		this.money = money;
		this.exchange = exchange;
		this.say = say;
	}



	public int getPrice() {
		return price;
	}



	public void setPrice(int price) {
		this.price = price;
	}



	public int getMoney() {
		return money;
	}

	public void setMoney(int money) {
		this.money = money;
	}

	public int getExchange() {
		return exchange;
	}

	public void setExchange(int exchange) {
		this.exchange = exchange;
	}

	public String getSay() {
		return say;
	}

	public void setSay(String say) {
		this.say = say;
	}
	
     
}
```

# view(output)

```
<%@page import="com.cmw.main.Result"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
<%
	Result r = (Result) request.getAttribute("rr");
%>
	<h1>잔돈 계산</h1>
	<table>
		<tr>
			<td>상품가격 : <%=r.getPrice()%> </td>
		</tr>
		<tr>
			<td>지불한 돈 : <%=r.getMoney()%></td>
		</tr>
		<tr>
			<td> 잔돈 : <%=r.getExchange()%> </td>
		</tr>
		<tr>
			<td> <%=r.getSay()%>  </td>
		</tr>
	</table>
</body>
</html>
```