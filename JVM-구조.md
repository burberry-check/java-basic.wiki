# JVM(Java Virtual Machine) 
Java Byte Code 를 실행할 수 있는 프로세스 가상 머신

1. CPU나 운영체제(플랫폼)의 종류와 무관하게 실행이 가능
2. Garbage collection을 수행하여 메모리관리를 해줌

![JVM](https://user-images.githubusercontent.com/40424153/67309593-196b9c80-f537-11e9-981d-7721c1c910cf.png)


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

![heap Area](https://user-images.githubusercontent.com/40424153/67309482-e923fe00-f536-11e9-98f3-5afd9fe1f848.png)

동적으로 할당하여 사용하는 메모리 영역 
new 연산자를 사용하여 객체를 동적으로 생성  
> Method Area에 로드된 클래스만 생성 가능  
여러 Thread가 공유  
GC(Garbage Collector)를 통해서만 메모리 해제가 가능  
Method 영역의 클래스 정보를 참고하여 인스턴스를 생성하는 곳 . 


* 효율적으로 GC가 일어나기 위해 5개의 영역(eden, survivor1, survivor2, old, permanent)으로 나뉨 

### **4.3 Stack Area**

Method 가 호출될 때마다 Stack Frame 이라는 데이터 영역이 생성하여 구성 
Method 의 정보, Local Valuable, Argument 등의 연산 중 발생되는 임시 데이터 등이 저장 

ex) 클래스 Ori o = new Ori(); 라는 소스를 작성했다면 인스턴스 변수 Ori o는 스택영역에, Ori 인스턴스는 힙 영역에 생성된다.  
스택영역에 생성된 o의값으로 힙영역의 주소값을 가지고 있다. 다시말하자면 스택 영역에 생성된 p가 힙 영역에 생성된 객체를 참조하고 있는 것  
 

### **4.4 PC Register**
실행중인 각 Thread 는 별도의 PC Register 를 가지며, 명령이 실행되면 현재 실행중인 명령의 주소를 유지

### **4.5 Native Method Stack**

자바 외 언어로 작성된 네이티브 코드를 위한 메모리 영역이다. 

보통 C/C++등의 코드를 수행하기 위한 스택이다. (JNI) 



***


## GC(Garbage Collector)가 일어나는 과정 

GC는 Minor GC, Major GC 로 나뉜다. 

![heap Area](https://user-images.githubusercontent.com/40424153/67309482-e923fe00-f536-11e9-98f3-5afd9fe1f848.png)

- Minor Gc: New 영역에서 일어나는 GC

1. 최초 객체 생성 -> Eden 영역에 생성
2. Eden 영역에 객체가 가득차면 첫번째 GC 발생
3. survivor1 영역에 Eden 영역의 메모리 복사 후 survivor1 영역을 제외한 다른영역의 객체 제거
4. Eden, survivor1 영역에 가득차면 객체중에 참조되고 있는 객체가 있는지 검사
5. 참조되고 있는 객체만 survivor2에 영역에 복사
6. survivor2 영역을 제외한 다른 영역 객체 제거
7. 위 과정중 일정 횟수이상 참조되고 있는 객체들을 survivor2에서 Old영역으로 이동

> 위 과정을 계속 반복, survivor2영역까지 꽉차기 전에 계속해서 Old영역으로 비움




- Major GC(Full GC) : Old 영역에서 일어나는 GC
1. Old 영역에 있는 모든 객체들을 검사하며 참조되고 있는지 확인한다.
2. 참조되지 않은 객체들을 모아 한 번에 제거한다.
- Minor GC보다 시간이 훨씬 많이 걸리고 실행중에 GC를 제외한 모든 쓰레드가 중지한다.

Heap 메모리 영역에 중간중간 구멍(제거되고 빈 메모리 공간)이 생기는데 이 부분을 없애기 위해 재구성을 하게 된다. (디스크 조각모음처럼 조각난 메모리를 정리함)
따라서 메모리를 옮기고 있는데 다른 쓰레드가 메모리를 사용해버리면 안되기 때문에 모든 쓰레드가 정지



참고 
https://jeong-pro.tistory.com/148