먼저 아래와 같이 DBManager.java라고 하는 일종의 라이브러리를 만들어두자(반복되는 데이터베이스 연결, 종료를 피하기위해)




```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

//db작업 시에는 연결해야됨
public class DBManager {
	public static Connection connection() throws SQLException {
		
			// 연결
			String url = "jdbc:oracle:thin:@localhost:1521:xe";
			
			return DriverManager.getConnection(url, "cmw", "cmw");
			
	}
	
	public static void close(Connection con, PreparedStatement pstmt, ResultSet rs) {
		try {
			if(rs != null) {
				
				rs.close();
			}
		} catch (Exception e) {
		}
		
		try {
			
			pstmt.close();
		} catch (Exception e) {
		}
		try {
			con.close();
			
		} catch (Exception e) {
		}
		
	}
}

```


흐름 : index > M1Controller > AccountDAO > Account > DBManager > login +loginOk + m1

​

​

## index.html(view)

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


	<table width='1000' height='300' border="1">
		<tr>
			<td align="right"><jsp:include page="${loginPage }"></jsp:include></td>
		</tr>
		<tr>
			<td>
			<a href="M1Controller">메뉴1</a>
			</td>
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

화면 중간에 메뉴가 고정되어있고 위에는 로그인여부, 아래는 컨텐츠내용이 나타날수 있게 레이아웃을 만듬

​

## M1Controller.java(Controller)



```
import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cmw.main.AccountDAO;

@WebServlet("/M1Controller")
public class M1Controller extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	//로그인했는지 안했는지
		
		
		AccountDAO.loginCheck(request);
	
		
	request.setAttribute("contentPage", "m1.jsp");
	request.getRequestDispatcher("index.jsp").forward(request, response);
	}
	

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```

a태그 링크를 타고 컨트롤러로 와서 모델을 수행 후 컨텐츠페이지 어트리뷰트에 m1이 담길 수 있도록 설정 +

인덱스로 넘어가게 하기

​

​

## AccountDAO.java(Model)



```
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpSession;

public class AccountDAO {
	
	public static void loginCheck(HttpServletRequest request) {
		//hs
		HttpSession hs = request.getSession();
		Account a = (Account) hs.getAttribute("accountInfo");
		
		if(a == null) {
			//로그인 실패
			request.setAttribute("loginPage", "login.jsp");
		}else {
			
			//로그인 성공
			request.setAttribute("loginPage", "loginOK.jsp");
		}
		
	}

	

}

```
로그인은 페이지가 바뀌어도 정보가 유지되어야 하기 때문에 클라이언트와 서버가 이어져 있으면 존재하는 세션을 사용 + 그런데 세션에 담겨야 될 정보가 복수이기 때문에 빈에 담음

​

세션이 null이면 로그인 할 수 있는 페이지가 고정되게 설정, 로그인 성공하면 로그인 성공화면으로 넘어가기

​

​

## Account.java(bean)

```
package com.cmw.main;

public class Account {

	
	public Account() {
		// TODO Auto-generated constructor stub
	}
	
	private String id;
	private String pw;
	private String name;
	public Account(String id, String pw, String name) {
		super();
		this.id = id;
		this.pw = pw;
		this.name = name;
	}
	public String getId() {
		return id;
	}
	public void setId(String id) {
		this.id = id;
	}
	public String getPw() {
		return pw;
	}
	public void setPw(String pw) {
		this.pw = pw;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	
	
}
​


```


## login.jsp(view)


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
${r }
<form action="LoginController" method="post">
	id <input name="id"><p>
	pw <input name="pw"><p>
	<button>로그인</button>
	</form>
</body>
</html>

```


로그인 할 수 있게 로그인 컨트롤러로 연결

​

```
package com.cmw.main;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/LoginController")
public class LoginController extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		//로그아웃하는 일
		AccountDAO.logOut(request);
		
		AccountDAO.loginCheck(request);
		request.setAttribute("contentPage", "home.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	
		AccountDAO.login(request);
		AccountDAO.loginCheck(request);
	request.setAttribute("contentPage", "home.jsp");
	request.getRequestDispatcher("index.jsp").forward(request, response);
	}

}

```

로그인 컨트롤러에서 로그인 + 로그인 체크를 작업 + 이 떄, 이후에 로그인 완료페이지에서 get요청으로 로그아웃요청을 받을 건데 그럴때와 구분하기 위해서 전에 post방식으로 작업

​

## AccountDAO.java(모듈)

```
	public static void login(HttpServletRequest request) {
		//1.값
				String userId = request.getParameter("id");
				String userPw = request.getParameter("pw");
				
				// 2. DB랑 비교(아직 개발 안됨.) - 가데이터 처리
				
				//c
				Connection con = null;
				PreparedStatement pstmt = null;
				ResultSet rs = null;
				
				try {
					con = DBManager.connection();
					String sql = "select * from login_test3 where l_id = ?";
					pstmt = con.prepareStatement(sql);
					pstmt.setString(1, userId);
					rs = pstmt.executeQuery();
					
					
					if(rs.next()) {
						//아이디가 맞으면 pw검사
						String dbPW = rs.getString("l_pw");
						
						if(userPw.equals(dbPW)) {
							//값 여러개 - 빈
							Account a = new Account();
							a.setId(rs.getString("l_id"));
							a.setPw(rs.getString("l_pw"));
							a.setName(rs.getString("l_name"));
							
							HttpSession hs = request.getSession();
							hs.setAttribute("accountInfo", a);
							hs.setMaxInactiveInterval(10);
							
							//request.setAttribute("a", a);
							request.setAttribute("r", "로그인성공");
						}else {
							request.setAttribute("r", "비밀번호 오류");
						}
					}else {
						request.setAttribute("r", "존재하지 않는 회원입니다.");
					}
					
				} catch (Exception e) {
					e.printStackTrace();
				}finally {
					DBManager.close(con, pstmt, rs);
				}
	}

```

이전에 작업해둔 모듈로 와서  로그인 메소드를 만들고 DBManager로 db에 연결 

​

그리고 pstmt로 sql문을 준비상태로 만들어두고

​

아이디를 세팅 + 실행

​

if문을 써서 다음이 있으면 (db에 있는 아이디가 맞으면) 비번검사

​

이때, 당연하게 로그인이상태가 되면 db데이터가 들어있는 상태가 되야되기 떄문에 빈을 사용하여

​

세션을 설정해주자

​

​

## loginOK.jsp(view, 결과)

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

${r }<br>
${sessionScope.accountInfo.name }님 안녕하세요<br>
<button onclick="location.href='LoginController'">로그아웃</button>

</body>
</html>

```

로그아웃을 하고 싶으면 세션을 지울 것을 생각해두고 a태그를 써서 컨트롤러로 넘어가자

​

```
protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		//로그아웃하는 일
		AccountDAO.logOut(request);
		
		AccountDAO.loginCheck(request);
		request.setAttribute("contentPage", "home.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

```

get요청이기 때문에 doGet메소드로 와서 모델들을 작업

이때, logOut메소드는 단순히 세션을 죽이고, Check에서 로그인했는지 안했는지 확인하자

​

## AccountDAO.java(모델)

```
public static void logOut(HttpServletRequest request) {

		
		
		HttpSession hs = request.getSession();
		hs.setAttribute("accountInfo", null);
		
		
	
		request.setAttribute("loginPage", "login.jsp");
		
	}

```
세션을 죽여주자, 어트리뷰트를 null로 설정하는 것 이외에도 초기화 메서드를 사용하거나 설정 시간을 0으로 만들어주자. 모델을 통과하고 request요청을 하면 로그아웃된상태로 index로 돌아간다.

​

​

## m1.jsp(view)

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
<h1>메뉴1</h1>
</body>
</html>

```

++남아있던 메뉴