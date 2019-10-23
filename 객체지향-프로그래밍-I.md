# 객체 지향 프로그래밍

## 시초

1960년 : 시뮬라67
- 클래스의 도입

1970년 : 스몰토크
- 가장 순수한 객체지향 언어

1980년 : 에이다
- 미 국방성 개발
- 코발, 코트란 --> 에이다로 개발 언어 전환
- 예외처리 기능

After...
- 스몰토크, 에이다를 기반으로 문제를 해결하가며 발전
- 스몰토크, 비주얼 베이직 닷넷, 오브젝티브-C, C++, C#, `JAVA`, 객체지향 파스칼, 델파이, 파이썬, 펄, 루비, 액션스크립트, ASP, 스위프트

---
## 장점
코드간의 관계를 맺어, 유기적으로 프로그래밍을 구성
1. 코드의 재사용성
2. 코드의 관리 용이
3. 신뢰성 높은 프로그래밍을 도움

> 프로그램의 기능적 완성을 중요시한 후, 객체지향적으로 코드 개선을 하도록 하는것을 추천

## 특징
- 추상 자료형 == 클래스 == 장난감 틀
- 추상 자료형의 인스턴스 == 객체 == 장난감
- 추상 자료형에서 정의된 속성 == 변수 == 장난감 크기, 소재 등
- 추상 자료형에서 정의된 연산 == 메소드(함수) == 장난감 기능

```java
class FighterToy{
    //속성---------
    //인스턴스 변수
    int Hp;
    //클래스 변수
    static int attackPoint = 20;
    //생성자--------
    FighterToy(int hp){
        this.hp = hp;
    }
    //기능---------- 
    void Attack(){
        String strAttackAction="어택당!";//지역변수
        
        System.out.println(strAttackAction);
    }
}
class Main{
    public static void main(String args[]){
        //인스턴스 생성
        FighterToy toy1 = new FighterToy(50);
        //인스턴스 생성 한번 더
        FighterToy toy2 = new FighterToy(100);
        //객체를 담을 공간 생선
        FighterToy toy3;
        //인스턴스 생성
        toy3 = new FighterToy(120);
    }
}

```

---

## 변수와 메서드

### 변수의 종류
- 클래스 변수
  - 클래스가 메모리에 올라갔을 때 생성
  - 인스턴스들이 공통적으로 유지되는 값
  - 클래스 영역에 선언
- 인스턴스 변수
  - 인스턴스가 생성되었을 때 생성됨
  - 인스턴스 고유의 값
  - 클래스 영역에 선언
- 지역 변수
  - 변수 선언문이 수행되었을 때
  - 클래스 영역 이외의 영역에 선언됨

### 메서드
1. 높은 재사용성
2. 중복 코드의 제거
3. 프로그램의 구조화
```java
//반환타입[int] 메서드이름[Sum](매개변수[x] 선언, 매개변수[y] 선언)
int Sum(int x, int y){
    //지역변수
    int result = x+y;
    //결과 반환, 반환타입(int)에 해당
    return result
}
```
- 반환타입
  - 메서드에서 반환될 값의 타입, 반환이 없는경우 void
- 메서드이름
  - 메서드의 이름
- 메서드의 구현부
  - 실질적인 기능 구현부
- 결과 반환
  - 선언한 반환타입에 맞는 결과 값을 반환
- 매개변수 선언
  - 메서드에서 사용하게 될 값에 대한 타입과 변수 명 선언
- 지역변수
  - 메서드 내에서만 사용가능한 선언된 변수


---

### JVM의 메모리 구조
- method area
  - 클래스가 사용될 경우, 클래스파일을 읽어 분석 및 정보 저장 장소. 클래스 변수도 함께 생성됨
- call stack(호출 스택)
  - 메서드 작업에 필요한 메모리 공간 제공
  - 지역변수, 중간 결과값 등에 대한 모든 작업
  - 메서드 실행이 끝나면 메모리 공간 반환
- heap
  - 인스턴스가 생성되는 공간


```java
class Main{
        static A_Method(){
            B_Method();
        }
        static B_Method(){
            System.out.println("Masung's Day");
        }
        public static void main(String[] args){
            A_Method();
    }
}

```
> 1. 
> 2. main
> 3. main | A_Method
> 4. main | A_Method | B_Method
> 5. main | A_Method | B_Method | System.out.println
> 6. main | A_Mehtod | B_Method
> 5. main | A_Method
> 6. main
> 7. 

### 참조형 매개변수, 기본형 매개변수

```java
    class DataStore{
        String data;
        DataStore(String data){
            this.data = data;
        }
    }
    classMain{
        public static main(String[] args){
            DataStore ds = new DataStore("나는 기본");
            System.out.println(ds.data);
            // [나는 기본] 출력됨
            기본형매개변수메서드(ds.data);
            // [나는 기본형매개변수] 출력됨
            System.out.println(ds.data);
            // [나는 기본] 출력됨(인스턴스 ds의 data 변경안됨)
            참조형매개변수메서드(ds);
            // [나는 참조형 매개변수] 출력됨
            System.out.println(ds.data);
            // [나는 참조형 매개변수] 출력됨
        }
        static void 기본형매개변수메서드(int data){
            data = "나는 기본형매개변수";
            System.out.println(data);
        }
        static void 참조형매개변수메서드(DataStore d){
            d.data = "나는 참조형 매개변수";
            System.out.println(d.data);
        }
        //활용하면 아래 두개의 메서드는 같은 효과를 낼수 있음
        int add(int a, int b){
            return a+b;
        }
        void add2(int a, int b, int[] result){
            result[0] = a+b;
        }
    }
```

### 재귀호출(재귀 메서드)
> 재귀호출이 주는 논리적 간결함은 우리들이 눈에 보기 쉽게 해줄 수 있다.

> 재귀호출은 비효율적, 간결함이 주는 이득과 항상 비교해 볼 것

매개변수를 무한적으로 호출하게 된다면, 메모리에 계속적으로 쌓이게 되므로 언젠가 Stack over flow 가 생길 수 있으니 유의해야한다.

```java
void minusToZeore(int a){
    System.out.println("minusToZeore : "+a)
    if(a > 0){
        minusToZeore(a-1);
    }
}
```
### 클래스(static), 인스턴스(instance)
클래스 변수 혹은 메서드, 인스턴스 변수 혹은 메서드가 존재한다.

> 클래스 메서드는 인스턴스 변수, 메서드를 호출할 수 없다.


> 인스턴스 메서드는 클래스, 인스턴스 변수와 메서드를 모두 호출할 수 있다.


## 오버로딩
1. 메서드 이름이 같다
2. 매개변수의 개수 또는 타입은 달라야만 한다.(반환 타입만 다르면 안댐!)

```java
//오버로딩의 예, println
void mymethod(int x);
void mymethod(String x);
```

### 가변인자 오버로딩

> 가변인자는 매개변수의 개수를 가변적으로 들 수 있다는 뜻, 대신 매개변수 선언부의 마지막에 선언되어야 함.
```java
//가변인자 선언은 [타입...]
void mymethod(int x, String... args){

}

main(String[] args){
    mymethod(1, "A","B","C","D","E");
    mymethod(1, "A");
    mymethod(1, new String[]{"A","B","C"})
}
```
---
## 생성자
> 생성자는 인스턴스가 생성될 때 호출되는 인스턴스의 초기화 메서드

1. 생성자는 클래스의 이름과 같은 이름을 가지고있어야함
2. 생성자는 리턴값을 쓰지 않음

```java
class toy{
    int hp;
    String name;
    int attackPoint = 10;
    //만약 생성자가 없으면 기본 생성자를 갖는다.
    //기본 생성자, 물론 생성자를 아래처럼 매개변수 없이 작성해도댐
    // toy(){

    // }
    toy(){
        this.hp = 10;
        this.name = "토룡이";
    }
    //
    toy(int hp, String name, int attackPoint){
        this.hp = hp;
        this.name = name;
        this.attackPoint = attackPoint;
    }
    //this() 방식으로 타 생성자를 재활용 가능하다
    toy(int hp, String name){
        this(hp, name, 100);
    }
    //인스턴스 복사를 위한 생성자도 만들 수 있다.
    toy(toy t){
        //hp = t.hp;
        //name = t.name;
        //attackPoint = t.attackPoint;
        // 위처럼 작성할 수도 있지만, 기존 생성자를 활용해서 작성할 수있다.
        this(t.hp, t.name, t.attackPoint);
    }
}

```
---
## 변수의 초기화
> 멤버변수는 초기화를 하지않아도 자동으로 기본값으로 초기화가 되지만
> `지역변수는 사용전에 반드시 초기화를 해야만한다.`

### 멤버변수 초기화 방법
1. 명시적 초기화
   - 선언과 동시에 초기화하는 방법
2. 생성자
3. 초기화 블럭
   - 인스턴스 초기화 블럭 : 인스턴스 변수를 초기화 하는데 사용
   - 클래스 초기화 블럭 : 클래스 변수를 초기화 하는데 사용

```java
class toy{
    static int createCount = 0;
    int serialNumber;
    int hp;
    String name;
    static String modelName;
    //클래스 초기화 영역
    static{
        modelName = "this is model name";
    }
    //인스턴스 초기화 블럭
    {
        ++createCount;
        serialNumber = createCount;
        hp = 10;
        name = "defualtName";
    }
}
```


참조
- https://ko.wikipedia.org/wiki/객체_지향_프로그래밍
- JAVA의 정석