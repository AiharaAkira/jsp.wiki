# DB-WEB(DAO)

흐름:1)index.html > HC.java > DAO_Member.java > DBManager.java >  M.java>index.jsp

​

2)index.html >DBC > DAO_Member.java > DBManager.java> Member.java >  show.jsp



# 1) 웹에서 db에 데이터 추가

​

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

	<form action="HC">
	<input name="n">이름<p>
	<input name="a">나이<p>
	<button>등록</button>
	</form>
	<button onclick="location.href='DBC'">목록 확인</button>

</body>
</html>

```
form태그에서 HC(컨트롤러)로 이동

​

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
		if(!request.getParameterNames().hasMoreElements()) {
		
			request.getRequestDispatcher("index.html").forward(request, response);
		}
		//등록하는 일 insert
		request.setAttribute("r", DAO_Member.reMember(M.getVal(request))); 
		request.getRequestDispatcher("index.jsp").forward(request, response);
	
		}
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```

if문을 사용하여 파라미터가 없으면 index.html 있으면 index.jsp

​

## DAO_Member.java

```
public static String reMember(Member m) {
		
		//값 - 모델에서 이미 작업 해놓음
		
		Connection con = null;
		PreparedStatement pstmt = null;
		
		try {
			
			con = DBManager.connection();
			String sql = "insert into member values(member_seq.nextval, ?, ?)";
			
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, m.getName());
			pstmt.setInt(2, m.getAge());
			
			if(pstmt.executeUpdate() == 1) {
				System.out.println("등록성공");
				return "등록성공";
			}
			return "등록실패";
		} catch (Exception e) {
			e.printStackTrace();
			return "DB서버 문제";
		}finally {
			DBManager.close(con, pstmt, null);
		}
	}
	

```

미리 만들어둔 DBManager을 통해서 연결 & 종료 처리

​

​

```
String sql = "insert into member values(member_seq.nextval, ?, ?)";
			
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, m.getName());
			pstmt.setInt(2, m.getAge());

```

이후에 실행할 sql문을 작성하고 sql변수로 초기화

pstmt로 sql 문을 실행 & 값을 설정

​

​

```
if(pstmt.executeUpdate() == 1) {
				System.out.println("등록성공");
				return "등록성공";
			}return "등록실패";

```

pstmt.executeUpdate는 int이기 때문에 ==1이면 등록 성공 아니면 등록 실패

​

​

+++ 현재 remember 메서드에서 파라미터로 Member빈을 사용, db에 저렇게 담길거기 때문에 ++

## <Member.java>

```
package com.cmw.main;


//bean, POJO
//DTO(Data Transfer Object)
public class Member {
	private int no;
	private String name;
	private int age;
	
	public Member() {
		// TODO Auto-generated constructor stub
	}

	public Member(int no, String name, int age) {
		super();
		this.no = no;
		this.name = name;
		this.age = age;
	}

	public int getNo() {
		return no;
	}

	public void setNo(int no) {
		this.no = no;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public int getAge() {
		return age;
	}

	public void setAge(int age) {
		this.age = age;
	}

	
	
}

```


## <M.java>

```

package com.cmw.main;

import javax.servlet.http.HttpServletRequest;

public class M {
	
	public static Member getVal(HttpServletRequest request) {
		String name = request.getParameter("n");
		int age = Integer.parseInt( request.getParameter("a"));
		
		//bean
		Member m = new Member(0, name, age);
		return m;
	}
	
}

```


HC로 돌아와서 DAO_Member.reMember(xxx)를 쓸 건데, xxx에 담길 타입이 Member이기 때문에 

M클래스를 만들어서 사용자가 입력한 파라미터값을 Member타입으로 리턴하는 메서드를 만듬

```
request.setAttribute("r", DAO_Member.reMember(M.getVal(request)));

```


## <결과>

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
</body>
</html>

```

# 2) 조회

​

index.html 에서 location.href로 DBC(컨트롤러)로 이동

​

```
package com.cmw.main;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/DBC")
public class DBC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		//조회 R, select
		//일시키기(M.무슨일)
		request.setAttribute("members", DAO_Member.showAll());
		request.getRequestDispatcher("show.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```

DB에 담겨져 있는 데이터들은 가변 배열의 형식을 띄고 있기 때문에 다음 모델에서 ArrayList만들 생각(ex.. (이름, 나이), (이름, 나이))

​

```

public class DAO_Member {

	public static ArrayList<Member> showAll() {
		
		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			con = DBManager.connection();
			System.out.println("연결성공");
			
			String sql = "select*from member";
			pstmt = con.prepareStatement(sql);
			rs = pstmt.executeQuery();
			
			ArrayList<Member> members = new ArrayList<Member>();
			Member m = null;
			
			while(rs.next()) {
				m = new Member();
				m.setNo(1);
				m.setName(rs.getString("m_name"));
				m.setAge(rs.getInt("m_age"));
				members.add(m);
				
			}
			return members;
		} catch (Exception e) {
			e.printStackTrace();
			return null;
		}finally {
			DBManager.close(con, pstmt, rs);
		}
		
	}

```

이전에 만들어둔 Member빈을 재활용하여 리턴타입은 ArrayList<Member>로 한다(예외 있으면 null로 리턴)

pstmt로 실행도구(sql있는) 생성 + rs로 실행

while문을 사용하여 다음에 뭔가 있으면(rs.next()) 새로운  Member생성 + 값설정(No는 결과에 안볼거기 때문에 1로 설정 보고싶다면 (setNo(rs.getNo("m_no"))) 그리고, members에 추가 

## <결과>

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
 <c:forEach var="m" items="${members }">
 ${m.name }<br>
 ${m.age }<hr>
 </c:forEach>

```