# 1_ 파일 업로드 흐름

form에 입력한 데이터를 실어 보내야 됨 

톰켓이 알아서 인코딩(글자만)

톰켓이 알아서 디코딩(글자만)

​

기존의 톰캣 방식(비닐 포장) 인코딩으로는 파일처리가 안 됨.

그래서 다른방식(박스 포장) 인코딩 필요.(.jar 필요함)

남이 만들어 놓은거 갖다 쓰자

​

http://www.servlets.com

공식사이트는 아니고 oreilly라는 출판사가 운영하는 사이트

​

자바 .jar 

web-inf에 넣어서 사용 (다이나믹 웹 프로젝트에서는)

​

form내용

action = 전송 목적지(url)

method = get, post

enctype = 

​

application/.. : 기본값으로, 모든 문자들은 서버로 보내기 전에 인코딩됨을 명시함.

multipart/form-data : 모든 문자를 인코딩하지 않음을 명시함.이 방식은 <form> 요소가 파일이나 이미지를 서버로 전송할 때 주로 사용함.

cf)text/plain : 공백 문자(space)는 "+" 기호로 변환하지만, 나머지 문자는 모두 인코딩되지 않음을 명시함.

​

파일 업로드 하는 경우 html에서 신경쓸거 단 2개

1. post (파일을 get방식으로 보낼 수 없음. 주소에 실어 보낼 수 없으니까)

2. enctype을 multipart/form-data으로

​

​

​

# 2_예제

```

 	<form action="FileUpload" method="post" enctype="multipart/form-data">
 		이름<input name="n">
 		사진<input type="file" name="f">
 		기타<input type="file" name="e">
 		<button>확인</button>
 	</form>
```

```
import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.oreilly.servlet.MultipartRequest;
import com.oreilly.servlet.multipart.DefaultFileRenamePolicy;


@WebServlet("/FileUpload")
public class FileUpload extends HttpServlet {
	
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
	}

	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		
		//1. 사용자가 보냊준 파일을 저장할 폴더 경로(절대경로로 써야함)
		//개발자 컴퓨터 말고 서버상의 경로
		String path = request.getSession().getServletContext().getRealPath("img");
		System.out.println(path);
		
		//파일 업로드 -> cos.jar
		MultipartRequest mr = new MultipartRequest(request, path, 
							30 * 1024 * 1024   //30mb 
							//파일 최대 허용용량(넘으면 예외) 단위는 바이트
				, "utf-8", 
				new DefaultFileRenamePolicy()); 
			// 서버는 나만쓰는게 아닌데, 파일명 중복되면 어쩔건지
			//a.jpg, a1.jpg, a2.jpg
		
		String name = mr.getParameter("n");
		System.out.println(name);
		
		//파일 읽을 때
		// 중복 안되게 처리한 것 때문에 올릴때의 파일 이름이 중요한게 아님 
		// 서버상에 실제로 올라간 파일명이 중요
		String file = mr.getFilesystemName("f");
		System.out.println(file);
		String etc = mr.getFilesystemName("e");
		System.out.println(etc);
		
		request.setCharacterEncoding("utf-8");
		response.setCharacterEncoding("utf-8");
		PrintWriter out = response.getWriter();
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"utf-8\">");
		out.print("</head>");
		out.print("<body>");

		out.print("<h1>"+name+"</h1>");
		out.printf("<img src='img/%s' width=200px>", file);
		out.printf("<a href='img/%s'>사진보기</a>", file);
		out.printf("<a href='img/%s'>다운로드</a>", etc);
		
		
		
		out.print("</body>");
		out.print("</html>");
	}
	}
```

http://tcpschool.com/html-tag-attrs/form-enctype

