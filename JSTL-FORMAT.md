# JSTL-FORMAT

먼저 임포트를 해주자

## format
```
 <%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>

```
## core

```

    <%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
```

## 사용한 태그 

```
<fmt:formatDate /><fmt:formatNumber />
```

## 사용한 속성

value="어트리뷰트이름"

type="출력할 타입"

pattern="출력패턴"

dateStyle="long/short"

timeStyle="long/short"

​

# 화폐 타입 출력
 (ex)\1,000)

```
<fmt:formatNumber value="${a }" type="currency"></fmt:formatNumber>

```
## 화폐 타입 출력+심볼지정
 (ex)$1,000)

```
<fmt:formatNumber value="${a }" type="currency" currencySymbol="$" />

```

## 퍼센트 타입 출력(1 = 100%)

```
<fmt:formatNumber value="${b }" type="percent"  />

```
## 패턴 지정 출력(0으로 자릿수 제한 가능)

```
<fmt:formatNumber value="${b }" pattern="0.000"/>
<fmt:formatNumber value="${c }" pattern="#,###.00"  />

```

# 데이트객체 출력

(d는 Date d = new Date();)

​

## 날짜 정보 출력

```
        <fmt:formatDate value="${d }"  type="date" dateStyle="long" />
	<hr>
	<fmt:formatDate value="${d }"  type="date" dateStyle="short" />
```
## 시간정보 출력

```
	<fmt:formatDate value="${d }"  type="time" timeStyle="long" />
	<hr>
	<fmt:formatDate value="${d }"  type="time" timeStyle="short" />

```
## 날짜 + 시간 정보 출력

```
fmt:formatDate value="${d }"  type="both" dateStyle="long" timeStyle="long" />
	<hr>
<fmt:formatDate value="${d }"  type="both" dateStyle="short" timeStyle="short" />

```
## 날짜 + 시간 정보 출력 (pattern)

```
<fmt:formatDate value="${d }"  pattern="yyyy.MM.dd / hh:mm" />

```