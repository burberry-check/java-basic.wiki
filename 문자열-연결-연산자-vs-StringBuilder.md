# StringBuilder
String은 불변객체(immutable)
문자열 연결연산자(+)로 n개를 잇는 시간은 n 제곱에 비례 함

```java

String a = 'a';
String b = 'b';

// a,b 내용을 모두 복사
String c = a + b;

```