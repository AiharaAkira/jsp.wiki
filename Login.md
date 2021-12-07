흐름: index > HC > M > DBManager > loginOutput

​

​

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<form action="HC" method="post">
	id <input name="id">
	pw <input name="pw">
	<button>로그인</button>
	</form>
</body>
</html>

```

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
		request.getRequestDispatcher("NewFile.html").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		//로그인 관련 일
		M.login(request);
		
		request.getRequestDispatcher("loginOutput.jsp").forward(request, response);
		
	}

}

```


```
package com.cmw.main;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import javax.servlet.http.HttpServletRequest;

public class M {

	//로그인
	public static void login(HttpServletRequest request) {
			
		//로그인 하기 위해선 
		//사용자가 입력한 id, pw
		//그걸 db에 들어가 있는 값 비교
		// 다 맞으면 ok, 
		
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
			String sql = "select * from login_test2 where l_id = ?";
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, userId);
			rs = pstmt.executeQuery();
			
			
			if(rs.next()) {
				//아이디가 맞으면 pw검사
				String dbPW = rs.getString("l_pw");
				
				if(userPw.equals(dbPW)) {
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

}

```
​

db연결후에 select문을 써서 아이디가 맞으면 검사하게 해주자 

​

그리고 sql문을 포함하는 실행도구(preparedStatement)를 만들고 인풋에서 받은 값을 set해주자

​

다음으로 executeQuery를 rs에 담고

​

비밀번호 맞으면 성공으로 나오게 함

```
package com.cmw.main;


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
${r}
</body>
</html>

```

​