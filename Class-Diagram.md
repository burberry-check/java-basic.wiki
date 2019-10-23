


# 모델링 이란?
모델링이란 모델을 만드는 작업으로서 현실 세계를 단순화시켜 표현하는 기법이다
일반적으로 소프트웨어 개발시 아래와 같은 프로세스로 진행 하게 되는데 분석과 설계단계에서 나오는 산출물로 모델들이 나오게되고 이모델들의 형태는 다이어그램, 명세서, 프로토타입등 기법에 따라 다양하게 나올 수 있다

> **기획 -> 분석 -> 설계 -> 구현 -> 테스트 -> 유지보수**

모델링을 함으로써 얻을 수 있는 기대효과는 다음과 같다.
1. 개발대상 시스템을 가시화시킬 수 있다.
2. 개발대상 시스템에 대해 명세화시킬 수 있다. 
3. 개발대상 시스템에 구축에대한 틀을 마련할수 있다.

# UML 이란? 
Unified Modeling Laguage 약자로 소프웨어를 설계 할때 다이어그램 형태로 표현하고 객체지향 모델링의 대한 표준언어로 시스템 개발시 시각화된 설계 산출물로 남길 수 있다.

## UML 다이어그램의 종류
### 구조 다이어그램(Structure Diagram)
 - Profile Diagram
 - Class Diagram
 - Object Diagram
 - Composite Structure Diagram
 - Deployment Diagram
 - Component Diagram
 - Package Diagram
### 행위 다이어그램(Behavior Diagram)
 - Activity Diagram
 - State Machine Diagram
 - Use Case Diagram
 - Intergration Diagram
# 클래스 다이어그램
객체지향 모델링의 클래스간 관계를 표현 하는 다이어그램이다.
## 1. 클래스 표기법  
![uml1](https://user-images.githubusercontent.com/7065267/67160352-c359f600-f38a-11e9-9ddc-a06bd8f23206.PNG)  

그림과 같이 클래스명, 속성, 행위로 구성되어 있고 이와같이 상세하게 표현하여 설계할 수도 있고 클래스의 관계의 집중하여 클래스명만을 이용해 설계도 가능하다.  


**접근제어자**  

|표기|설명  |
|--|--|
|  +|public  |
|  -|private  |
|  #|protected  |
|  ~|package(default)  |



### 속성
클래스의 속성은 아래와 같은 순서로 표기하며 초기값은 선택적으로 지정 가능하다.  

   **`접근제어자 속성명: 데이터 타입`**

   **`접근제어자 속성명: 데이터 타입 = 초기값`**

### 행위 
 클래스의 행위는 아래와 같은 순서로 표기한다  
**`접근제어자 행위명(매개변수): 데이터 타입`**
 
위 그림을 코드로 작성한다면 다음과 같다.
~~~
public class Shirt {
    public String name;
    protected String color;
    private int size;
    private boolean check = false;
    private String material = "cotton";

    public void putOn(){}

    public void takeOff(){}

    public String getName() {
        return name;
    }

    public String getMaterial() {
        return material;
    }

    public String getColor() {
        return color;
    }

    public void setColor(String color) {
        this.color = color;
    }

    public int getSize() {
        return size;
    }

    public void setSize(int size) {
        this.size = size;
    }
}
~~~
### 스테레오 타입 
클래스요소에 동일하게 작성을 하면서 본래의미가 아니고 추가로 확장하고자 할때 아래와 같이 사용 할수 있다.

   **`<<스테레오명>>`**

![stereotype](https://user-images.githubusercontent.com/7065267/67286883-195aa500-f515-11e9-8aeb-a60262118dff.jpg)


*interface,추상클래스의 사용 예*   

### 추상클래스 와 추상메서드
**`<<abstarct>>`** 스테레오타입 표기와 이텔릭체로 클래스명,메서드명에 표기한다  
![abstarct](https://user-images.githubusercontent.com/7065267/67291309-50808480-f51c-11e9-8a74-f3f31c68b532.jpg)




  

## 2. 관계   
**2-1. 일반화(Generalization)**  
자식클래스가 부모클래스를 상속받은 구조경우 아래와 같은 일반화 관계가 된다.
자바에서의 상속은 다중상속을 지원하지 않기때문에 필요시 인터페이스를 같이 구현해한다.
추상클래스의 경우 클래스상속과 동일하게 표시한다.   
![extends](https://user-images.githubusercontent.com/7065267/67290299-e1566080-f51a-11e9-8261-7dac35ff41ef.jpg)

**2-2. 실체화(Realization)**  
인터페이스는 기본적으로 기능이 미구현 되어있다 인터페이스를 implements 하는 클래스는 해당 명세를 실체화 하는 관계가된다.  
![Realization](https://user-images.githubusercontent.com/7065267/67292433-f4b6fb00-f51d-11e9-9733-1bf21d9b3193.jpg)  
**2-3. 의존(Dependecy)**  
클래스의 참조가 메서드 인자, 멤버변수, 생성 등 메소드 안에서 잠시 참조하고 유지기간이 짧은 관계  
![dependency](https://user-images.githubusercontent.com/7065267/67302467-e2dc5480-f52b-11e9-88d6-b5afa6dd43c9.jpg) 
~~~
     /**
     * 방으로 이동
     * */
    @Override
    public void moveRoom(Room room) throws Exception {
        clothesList = room.getObjects();
        System.out.println("방에가서 옷을 가지고 나옴");
        Thread.sleep(1000);
    }
~~~
**2-4. 연관(Association)**  
연관관계는 클래스들 간에 요구하는 행위를 사용하는 관계를 의미
의존관계와는 객체의 전역변수에서 선언되어 오랫동안 참조될 수 있다는 차이점이 있다.
연관관계에서 표기는 실선으로 하고 참조를 하고있는 방향으로 화살표로 표기를 하기도 한다.
연관은 양방향 연관이 있을 수 있고 단방향 연관이 있을 수 있다.  
![Association](https://user-images.githubusercontent.com/7065267/67345275-72f2bc00-f575-11e9-84ca-f43e4c37ad2a.jpg)  
~~~
public class Order {
   private Cart cart;

}
~~~  
  
참조 개수에 대한 일대다, 다대다 표현이 가능하다   

|표기(Multiplicity)|설명  |
|--|--|
|  1|1개 인스턴스|
|  * or 0...*|0 또는 그이상  |
|  1..*|1 또는 그이상  |
|  0..1|0 또는 1 |
|  1,2,6|1 또는 2또는 6  |
  
![Association2](https://user-images.githubusercontent.com/7065267/67346148-b7cc2200-f578-11e9-9982-9134fa023979.jpg)  
_Order 클래스 Cart클래스 객체를 0이상 연관_

**2-5. 집약(Aggregation)**  
연관관계를 좀더 상세하게 표현하면 집약연관과 합성연관 표기가 가능하다.
집약 연관의 경우 전역변수를 선언하고 메서드나 생성자를 통한 객체를 주입받아 객체를 공유할 수 있다.
집약관계는 전체'와 '부분'의 관계이며, '전체'에 해당하는 클래스를 빈 마름모 화살표로 가리켜서 표시한다
전체와 부분은 메모리에 별도로 관리되므로 전체가 사라져도 부분객체는 사라지지않는다.  
![aggreagation](https://user-images.githubusercontent.com/7065267/67344371-dcbd9680-f572-11e9-944a-87a8928ebf90.jpg)  
~~~
public class DressRoom implements Room<Clothes> {
    private Shirt checkShirt;
    private Jean blackJean;

    public DressRoom(Shirt checkShirt, Jean blackJean) {
        this.checkShirt = checkShirt;
        this.blackJean = blackJea
    }
   ...
}
~~~


**2-6. 합성(Composition)**  
합성 연관관계의 경우 전역변수를 선언하고 메서드나 생성자안에서 객체를 생성하는 하는 경우 이다.
집약관계와 마찬가지로 전체'와 '부분'의 관계이며, 전체'에 해당하는 클래스를 마름모 화살표로 가리켜서 표시한다
전체 객체가 메모리에서 사라지면 부분객체도 같이 사라진다.  
![composition](https://user-images.githubusercontent.com/7065267/67344822-e3004280-f573-11e9-957f-89da72fb3df5.jpg)  
~~~
public class DressRoom implements Room<Clothes> {
    private Shirt checkShirt;
    private Jean blackJean;

    public DressRoom() {
        checkShirt = new Shirt("체크셔츠");
        checkShirt.setCheck(true);
        checkShirt.setColor("빨강색 + 파랑색");
        checkShirt.setSize(100);
        checkShirt.setMaterial("코튼");
        blackJean = new Jean("블랙진");
        blackJean.setColor("검은색");
        blackJean.setSize(30);
        blackJean.setMaterial("데님");
    }
    ...
}
~~~
## 3. 최종 샘플  
패션피플이 드레스룸에 가서, 옷을입고, 거울보고 일련의 과정을 담았다.
![Sample](https://user-images.githubusercontent.com/7065267/67305312-19b46980-f530-11e9-97be-003e4835a0bc.jpg)  
  
## 4. 참고문헌 & 블로그 & tool  
UML과 JAVA로 배우는 객체지향설계 및 구현(인피니티북스)  

https://gmlwjd9405.github.io/2018/07/04/class-diagram.html  
https://m.blog.naver.com/PostView.nhn?blogId=ljh0326s&logNo=221002118528&proxyReferer=https%3A%2F%2Fwww.google.com%2F  
http://www.nextree.co.kr/p6753/  
https://stcit.tistory.com/10

staruml2