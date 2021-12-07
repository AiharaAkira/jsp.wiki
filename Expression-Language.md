MVC패턴+EL

​

# EL(Expresstion Language)

1.값 읽을때

2.연산자 사용 가능

3.import 없어도 됨

4.값이 없으면 넘어감

​

# EL로 여러 종류의 값들 읽기

 - Parameter 읽기 : ${param.이름}

-attribute읽기 : ${어트리뷰트 이름}

-객체 읽기 : ${이름.멤버변수}

​

기본형[] or ArrayList<기본형> : ${이름[번호]}

객체[] : ${이름[번호].멤버변수} 

​

# cf)

​

.jsp에 자바를 쓰는 경우 

1.값을 읽을 경우

2.출력형식 때문에

3.조건문, 반복문

​

# project

흐름: 

 index.html(view) > HC.java(controller) > CalM.java(model) > Result.java(bean)> output.jsp(view)

​

## index.html(view)
```


<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<form action="HC" method="post">
	
	이름 : <input name="name"> <p>
	중간 : <input name="middle"> <p>
	기말 : <input name="last"> <p>
	<button>확인</button>
	</form>
</body>
</html>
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
		request.getRequestDispatcher("index.html").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		CalM.cal(request);
		request.getRequestDispatcher("output.jsp").forward(request, response);
	}

}

```




겟방식으로 요청 받을때 index.html으로 열리게 하기 (or url에 직접 치고 들어올때)


```
 request.getRequestDispatcher("index.html").forward(request, response);


```
​

포스트방식으로 요청 받을때 모델로 연결 + 결과페이지 연결

﻿
 ```

CalM.cal(request);

request.getRequestDispatcher("output.jsp").forward(request, response);


 ```
﻿
​

## CalM.java(model)

```
package com.cmw.main;

import java.io.UnsupportedEncodingException;
import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;

public class CalM {

	public static void cal(HttpServletRequest request) throws UnsupportedEncodingException {
		request.setCharacterEncoding("utf-8");
		String name = request.getParameter("name");
		double middle = Double.parseDouble(request.getParameter("middle")) ;
		double last = Double.parseDouble(request.getParameter("last"));
		double avg = (last + middle)/2;
		String grade = "";
		
		if(avg >= 90) {
			grade = "a";
		}else if(avg >= 80) {
			grade = "b";
		}else if(avg >= 80) {
			grade = "c";
		}else if(avg >= 80) {
			grade = "d";
		}else  {
			grade = "f";
		}
		
		String avg2 = String .format("%.2f", avg);
		
		Result r = new Result(name, middle, last, avg2, grade);
		request.setAttribute("r", r);
		//
		request.setAttribute("a", "akira");
		request.setAttribute("b", "hutao");
		
		int[] ar = {3, 6, 9};
		request.setAttribute("c", ar);
		
		Result[] ar2 = new Result[2];
		ar2[0] = new Result("hutao", 80, 90, "90", "A");
		ar2[1] = new Result("hutao", 80, 90, "100", "A");
		request.setAttribute("d", ar2);
		
		ArrayList<Result> al = new ArrayList<>();
		al.add(new Result("raiden", 80, 90, "100", "S"));
		al.add(new Result("hutao", 80, 90, "100", "S"));
		al.add(new Result("EULA", 80, 90, "100", "S"));
		request.setAttribute("e", al);
	}

}

```

## Result.java(bean)

```
package com.cmw.main;

public class Result {
	String name;
	private double middle;
	private double last;
	private String avg2;
	private String grade;
	
	public Result(String name, double middle, double last, String avg2, String grade) {
		super();
		this.name = name;
		this.middle = middle;
		this.last = last;
		this.avg2 = avg2;
		this.grade = grade;
	}
	public double getMiddle() {
		return middle;
	}
	public void setMiddle(double middle) {
		this.middle = middle;
	}
	public double getLast() {
		return last;
	}
	public void setLast(double last) {
		this.last = last;
	}
	public String getAvg2() {
		return avg2;
	}
	public void setAvg2(String avg2) {
		this.avg2 = avg2;
	}
	public String getGrade() {
		return grade;
	}
	public void setGrade(String grade) {
		this.grade = grade;
	}
	
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public Result() {
		// TODO Auto-generated constructor stub
	}
}

```

## output.jsp(view)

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
	

	<form action="HC" method="post">
	
	이름 : ${param.name}  <p>
	중간 : ${param.middle}  <p>
	기말 : ${param.last} <p>
	평균 : ${r.avg2} <p>
	등급 : ${r.grade} <p>
	</form>
	<hr>
	a : ${a} <p></p>
	b : ${b}<p></p>
	c : ${c[2]} <p>
	d1 : ${d[0].name}<br>
	d2 : ${d[1].grade}<hr>
	e : ${e[0].name} <br>
	e : ${e[1].name} <br>
	e : ${e[2].name} <br>
	<hr>
	
</body>
</html>

```


index.html입력 파라미터 그대로 받기(자바빈x)

${param.파라미터 이름} 