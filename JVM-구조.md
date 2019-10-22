# JVM(Java Virtual Machine) 
Java Byte Code 를 실행할 수 있는 프로세스 가상 머신

1. CPU나 운영체제(플랫폼)의 종류와 무관하게 실행이 가능
2. Garbage collection을 수행하여 메모리관리를 해줌

Todo Img...

## **1. Class Loader** 

.java 소스를 자바컴파일러가 컴파일하면 .class파일(바이트코드)생성 

이렇게 생성된 클래스파일을 Class loader가 Runtime Data Area로 적재 
Class Loader 는 로드된 클래스를 보관하는 Namespace 를 갖는데, 이미 로드된 클래스 인지 확인하기 위하여 Namespace 에 보관된 FQCN 을 기준으로 클래스를 찾음

> FQCN (Fully Qualified Class Name) ?
>
> 클래스가 속한 패키지명을 모두 포함한 이름을 말한다. 
> 보통 java.lang.String s = new java.lang.String(); 과 같이 Alias Name (축약) 형이 아닌 패키지를 모두 포함한 경로

## **2. Execution Engine** 

Class Loader에 의해 메모리에 적재된 .class파일들을 기계어로 변경해 명령어 단위로 실행하는 역할 

인터프리터 방식과, JIT(Just-In-Time)컴파일러를 이용하는 방식이 있음 

## **3. Garbage Collector** 

Garbage Collector(GC)는 Heap 메모리 영역에 생성된 객체들 중에 참조되지 않은 객체들을 탐색 후 제거하는 역할 

Full Gc, Minor GC가 있음 

## **4. Runtime Data Area** 
애플리케이션을 실행할 때 사용되는 데이터들을 적재 하는 영역이 영역은 크게 Method Area, Heap Area, Stack Area, PC Register, Native Method Stack로 나눌 수 있다.


### **4.1 Method area(메소드 영역)**

모든 Thread 가 공유하는 메모리 영역 

class interface method field static valuable byte code 등을 보관 

임포트된 클래스가 로드되는 영역

### **4.2 heap Area**

동적으로 할당하여 사용하는 메모리 영역 
new 연산자를 사용하여 객체를 동적으로 생성 
> Method Area에 로드된 클래스만 생성 가능 
여러 Thread가 공유 
GC(Garbage Collector)를 통해서만 메모리 해제가 가능 
Method 영역의 클래스 정보를 참고하여 인스턴스를 생성하는 곳 

### **4.3 Stack Area**

Method 가 호출될 때마다 Stack Frame 이라는 데이터 영역이 생성하여 구성 
Method 의 정보, Local Valuable, Argument 등의 연산 중 발생되는 임시 데이터 등이 저장 

### **4.4 PC Register**
실행중인 각 Thread 는 별도의 PC Register 를 가지며, 명령이 실행되면 현재 실행중인 명령의 주소를 유지

### **4.5 Native Method Stack**
