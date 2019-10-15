# String.intern

String은 두가지 생성 방식 존재
1. new 연산자를 이용한 방식 -> Heap 영역에 존재
2. 리터럴을 이용한 방식 -> String.intern() -> Heap 영역 내부 String constant pool 영역에 존재

```java
String test = "test";

System.out.println(test == "test"); // true
System.out.println(test == new String("test")); // false
```
new 연산자를 통해 String을 생성하게 되면 heap영역에 존재하게 되고 리터럴을 이용할 경우에는 String Constant Pool에 존재
리터럴로 선언할 경우 내부적으로 String의 intern() 메서드 호출

String Constant Pool 에 존재하는지 검색하며 만약 있다면 그 주소값을 반환하고 없다면 String Constrant Pool 에 넣고 새로운 주소값을 반환

참조 : https://hoit89.tistory.com/entry/String-Stringintern-String-poolequals

# StringBuilder
String은 불변객체(immutable)  
문자열 연결연산자(+)로 n개를 잇는 시간은 n 제곱에 비례 함

```java

String a = "a";
String b = "b";

// 문자열 연결 연산자 - String은 새로운 값을 할당할 때마다 새로 생성
String c = a + b;

// StringBuilder - 메모리에 append 하는 방식으로 인스턴스를 직접 생성하지 않음
StringBuilder d = new StringBuilder();
d.append(a);
d.append(b);

```

시간측정 : http://egloos.zum.com/deblan2/v/419830

# 자매품 StringBuffer
 StringBuilder는 동기화를 지원하지 않아 single thread에서만 사용 가능, StringBuffer는 동기화를 지원하기 때문에 multi-thread에서도 사용 가능