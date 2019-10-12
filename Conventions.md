## 1. 코딩 컨벤션이 필요한이유?
-   소프트웨어 개발 비용의 80 %가 유지 보수에 사용된다
-   원본 작성자가 전체 소프트웨어를 유지 관리하는 경우는 거의 없다.
-   코드 규칙은 소프트웨어의 가독성을 향상시켜 엔지니어가 새 코드를보다 빠르고 철저하게 이해할 수 있도록한다
-   소스 코드를 제품으로 제공하는 경우 소스 코드가 다른 제품과 마찬가지로 패키지화되고 깨끗해야한다

## 2. 소스파일 규칙
기본적으로 모든 상세한 규칙은 프로젝트 및 업체별로 다르나 아래 순서로 코드가 작성된다.
1. 주석(라이세스 or 저작권등 명시)
2. package 선언
   - 프로젝트의 도메인 or 업체 도메인을 거꾸로 하여 사용
   - 점(.)으로 구분 한다
   - 소문자를 사용 (단어가 달라지더라도)
   - 한 문장으로 작성  
   - ex) com.interpark.shopping
3. import 선언
   - \* 을 사용하지 않는다.
   - 패키지단위로 그룹핑하여 선언한다.
5. class, interface 등 선언

## 3. 들여쓰기, 중괄호
소스코드를 작성하는데 있어 가독성을 높이기 위해 반드시 지켜야된다.
여러가지 컨벤션들이 있지만 오라클에서 정리된 컨벤션과 구글스타일 가이드 등 기타 커뮤니티에서도 의견이 많이 갈리는 부분이다.

> 옛날 디스플레이에서 코딩을 할땐 몇줄 안되는 코드로 화면이 꽉찼기 때문에 가독성이 많이 떨어졌다고 한다. 

1. 들여쓰기 
  - 공백 4칸, 공백 2칸, 탭 등 프로젝트의 표준을 따르면 된다.
2. 중괄호
-  if,for,while,try~catch 등 문법에서 아래와같이 사용한다.
- 중괄호를 생략하지 말고 사용
- 띄어쓰기를 맞추어 사용
- 들여쓰기를 맞추어 사용
-  if 문 
~~~
if ("check".equals(shirt)) {
    System.out.println("패셔니스타");
} else {
    System.out.println("패알못");
}
~~~
-  for 문 & if문 중첩
~~~
List<String> valueList = getValueList();
if (valueList != null && valueList.size() > 0) {
    for (String value : valueList) {
        System.out.println(value);
    }
}
~~~
 - try ~ catch 문  
~~~
Stirng nullString = null;
try {
    nullString.toString();
} catch (Exception e) {
    e.printStackTrace();
}
~~~
3. 줄 나누기 (가독성이 좋은방향으로 작성)
 - 객체 체인형식 (build패턴)
~~~
StirngBuffer sb = new StringBuffer();
sb.append("a")
  .append("b")
  .append("c");
~~~

- String
~~~
String str = "str1"
           + "str2"
           + "str3"
           + "str4";
~~~
- 메서드 파라미터가 긴 경우(선언부)
~~~
public void test(String value1, 
					String value2,
					String value3,
					String value4) throw Exception{
}
~~~
- 메서드 파리미터가 긴 경우(호출부)
~~~
test("abcdefegadfeijpojp",
	 "test!!!!!!!!!!!!!",
	 "3"
	 "동해물과 백두산이 마르고 닳도록"
)
~~~
## 4. 명명 규칙
 좋은 코드는 이름만 봐도 대충 기능을 유추가 가능하다.  
 좋은 이름은 아래와 같은 조건을 가진다.
 
 - 의미, 의도, 행위에 대한 내용이 이름에 담겨있다.
 - 일관성이 있어 가독성에 좋다.
 - 관용적인 표현과 표준을 잘지키고 있어 유지보수에 좋다.
   
|구분 |설명|
|--|--|
|Pascalcase|Upper Camel Case라고도 하며 첫글자가 대문자고 단어별 구분시 대문자로 작성한다 ex)PascalCase|
|Camelcase|낙타법이라고 하는 표기법이다 첫글자가 소문자로 시작하고 단어별 구분시 대문자로 작성한다 ex)camelCase
|Snakecase|단어사이를 '_' 구분하는방법이다 ex)snake_case
|Hungarian notation|헝가리안 표기법이라고하는 방법이다 이름앞에 변수타입을 넣어서 사용한다 ex) String strDisplayName;


1. 클래스
  - 명사를 사용한다
  - 단어가 조합되는 경우 명사+명사 형식으로 파스칼 표기법을 사용한다.  
  ex) CodeHelper, DisplayController 
  - 추상클래스, 인터페이스의 경우 접두어를 간혹 붙이는 경우도 있다  
    ex) AbController, AbstractController, IfContoller
  - 자바 네이티브 코드중에 예외인 케이스도 있다  
    ex)Runnable

2. 메소드
- 동사를 사용한다.
- 복수의 경우 s(es), List, 등 으로 접미사를 붙인다.
- 단어가 조합되는 경우 동사+명사 형식으로 카멜 표기법을 사용한다.  
ex) getName(), getAge()

3. 변수
- 명사를 사용한다.
- 복수의 경우 s(es), List, 등 으로 접미사를 붙인다.
- 단어가 조합되는 경우 명사+명사 카멜 표기법을  사용한다.  
ex) versionName, versionCode

4. 상수
- 명사를 사용한다.
- 대문자를 사용한다.
- public static final 을 사용한다.
- 단어가 조합되는 경우 명사_명사 스테이크 표기법을 사용한다.
ex) DISPLAY_TYPE, PRODUCT_NO

> 네이밍을 참고하고 싶다면 
> 자바 내부 클래스 or 오픈소스의 네이밍을 참고하면 좋다!

## 참고
- 오라클 자바컨벤션
[https://www.oracle.com/technetwork/java/codeconvtoc-136057.html](https://www.oracle.com/technetwork/java/codeconvtoc-136057.html)
- 구글 코딩스타일 가이드
[https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)
