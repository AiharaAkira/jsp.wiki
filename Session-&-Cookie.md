사용하는 값(총4개)

param, attr

위는 특징상 jsp 컨트롤러가 바뀌면에선 못씀(여러 jsp페이지에서 계속 못씀) 

​

Session, Cookie

​

​

# parameter

 = V에서 만든 값

String or String[] 어쨌든 String

 그게 request에 실려 넘어오는거

​

## 값을 읽을 때

```
java = req.getParameter("파라미터명");

EL = ${param.파라미터명}

```

attribute = M(자바에서)

Object(자료형 제한x)

request에 실려서

​
# Attribute
## 값 읽을때

```

java = req.getAttribute("어트리뷰트명")

EL=${어트리뷰트명}

```

​

​

​

# Session

​

서버와 클라이언트의 연결상태

서버와 클라이언트의 연결만 살아있으면 

이사이트 어디에서든 사용 가능

​

연결이 끊어지면 못씀(접속 종료/브라우저 닫은거)

세션 유지시간(기본 30분)

시간내에 '요청'이 일어나지 않으면 죽음

시간 내에 '요청'등의 작업을 하면 갱신(유지시간 초기화)

​

​

​

session.attr(session의 attr)

M에서 만든 값

서버 -------------- 클라이언트 연결 상태에 담김

시간 제한 

Object

​

## 값 읽을 때

```
java = request.getSession().getAttribute("어트리뷰트명");

EL = ${sessionScope.어트리뷰트}

```

​

<세션설정>

```
		String ccc = "세션!!!";
		
		HttpSession hs = request.getSession();
		hs.setMaxInactiveInterval(5); //세션 유지시간 5초
		hs.setAttribute("c", ccc);

```

<값 읽을때>

```
String ccc = (String) request.getSession().getAttribute("c");


EL: <h2>세션 : ${sessionScope.c}</h2>
```





#  cookie

사용자 컴퓨터 파일 저장

쿠키도 시간 제한 걸 수 있음

M에서 만든 값

클라이언트 컴터에 파일로 저장

접속을 끊어도 재부팅을 해도 살아 있음

​

## 값 읽을 떄

```
java: 현재 만들어져 있는 쿠키들

EL : ${cookie.쿠키이름.value}
```



```
		String ddd = "쿠키";
		Cookie coo = new Cookie("d", ddd);
		coo.setMaxAge(5*60); //5분
		
		response.addCookie(coo);

EL:


<h2>쿠키 : ${cookie.d.value}</h2>

```

***쿠키는 response 사용 해야 됨




​