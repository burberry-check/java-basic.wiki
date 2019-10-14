# Boxing & Unboxing (박싱 & 언박싱)

Java 의 데이터는 클래스나 객체와 같은 _**참조자료형**_ 과 기본적인 _**원시타입**_ 을 가질 수 있다.  
이는 다시 말해 각각의 기초 자료형을 포장되어 있는 `Wrapper Class` 로 변환이 가능하다.

## Boxing : 값 (기초 타입) 을 참조 형식으로 변환
 1. 원시값 타입을 힙에 생성하기 위해 메모리를 힙 영역에 생성
 2. 원시값(스택영역)을 힙 영역에 할당된 메모리로 복사
 3. 참조할 변수에 할당된 메모리 주소를 할당
* 스택영역 보다 힙영역이 훨씬 느림

## Unboxing : 참조 형식을 값 형식으로 변환
 1. Boxing 값인지 확인
 2. Boxing 된 값이면 값유형의 변수에 복사
 3. 박싱한 메모리와 언박싱한 메모리 2개 존재

|기본형 타입|참조 자료형|Wrapper Class|
|--|--|-|
|byte|Byte|java.lang.Byte|
|short|Short|java.lang.Short|
|int|Integer|java.lang.Integer|
|long|Long|java.lang.Long|
|float|Float|java.lang.Float|
|double|Double|java.lang.Double|
|char|Character|java.lang.Character|
|boolean|Boolean|java.lang.Boolean|

```java
// Boxing
Object a = 20;

// UnBoxing
int b = (int) a;
```

```java
// Number 클래스 : 숫자와 관련된 래퍼클래스들의 추상클래스
public final class Integer extends Number implements Comparable<Integer> {
     ...생략...
     private final int value;
     ...생략...
}
```

### 문제점

* 모든 객체가 값 형식으로 언박싱 될 수 없고, 이전에 박싱된 데이터에 한하여 언박싱이 가능하다.  
* 또한 박싱된 데이터의 타입을 따라야 한다.  
* 박싱 작업은 완전히 새로운 객체가 만들어져야 하며 이러한 작업은 할당 작업보다 _**최대 20배의 시간**_ 이 걸린다고 한다  
* 언박싱의 캐스팅 시간은 할당작업보다 _**4배이상**_ 의 시간이 걸린다고 한다.
* 같은 연산에서 기본타입과 박싱된 기본타입을 혼용하면 언박싱이 이뤄지며, 언박싱 과정에서 NullPointerException을 던질 수 있음

### Example - JAVA

```java
public class Sum {

    // 캐스팅 시간 4배, 박싱 작업 20배 느려짐 예제
    public static void main (String[] args) {
      // long sum = 0L;
      Long sum = 0L;

      for (long i = 0; i < Integer.MAX_VALUE; i++) {
        sum += i;
      }

      System.out.println(sum);
    }
}
```


# autoBoxing & autoUnboxing (박싱 & 언박싱)

JDK 1.5 이상 오토박싱 오토 언박싱 기능 사용
```java
// Auto Boxing
Integer a = 3; // 내부적으로는 Integer a = new Integer(3); 으로 변환하여 동작
Object o = 3; //마찬가지로 Object o = new Integer(3); 으로 동작하여 다형성 적용

// Auto unBoxing
Integer a = new Integer(3);
int i = a; //내부적으로 int i = a.intValue(); 로 바뀌어 동작

```


참조 : https://dololak.tistory.com/43 
이펙티브 자바