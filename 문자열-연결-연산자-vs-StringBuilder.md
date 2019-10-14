# StringBuilder
String은 불변객체(immutable)
문자열 연결연산자(+)로 n개를 잇는 시간은 n 제곱에 비례 함

```java

String a = 'a';
String b = 'b';

// a,b 내용을 모두 복사
String c = a + b;

```

시간측정 : http://egloos.zum.com/deblan2/v/419830

# 자매품 StringBuffer
 StringBuilder는 동기화를 지원하지 않아 single thread에서만 사용 가능, StringBuffer는 동기화를 지원하기 때문에 multi-thread에서도 사용 가능