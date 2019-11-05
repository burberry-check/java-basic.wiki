# Checked Exceptions VS Unchecked Exceptions 

![익셉션](https://user-images.githubusercontent.com/26224180/68125549-32bc1200-ff55-11e9-9129-7e7d1db51cb6.jpeg)

## RuntimeException

 * Exception의 수 많은 자식 클래스 중 하나
 * CheckedException과 UncheckedException을 구분하는 기준
 * Exception의 자식 클래스 중 RuntimeException을 제외한 모든 클래스는 CheckedException
 * RuntimeException과 그의 자식 클래스들을 Unchecked Exception

|| Checked Exception | Unchecked Exception | 
| ---------- | ---------- | --------- | 
| 처리여부 | 반드시 예외 처리  | 명시적인 처리 강제안함 | 
| 확인시점 | 컴파일 단계 | 실행 단계 | 
| 예외발생시 트랜잭션 처리 | 롤백 안함 | 롤백 함 | 
| 대표 예외  |  RuntimeException 외 모든 예외 \\IOException \\SQLException\\ | RuntimeException 하위 예외\\NullPointerException\\ IllegalArgumentException\\ IndexOutOfBoundException\\ SystemException | 

## 왜 Checked Exception은 Rollback되지 않는 것일까?
기본적으로 Checked Exception는 복구가 가능하다는 메커니즘을 가지고 있다. 예를 들어서 특정 이미지 파일을 찾아서 전송해주는 함수에서 이미지를 찾지 못했을 경우 기본 이미지를 전송한다. 복구 전략을 가질 수 있게 된다.
<figure class="highlight java"><table><tr><td class="gutter"><pre><span class="line">1</span><br><span class="line">2</span><br><span class="line">3</span><br><span class="line">4</span><br><span class="line">5</span><br><span class="line">6</span><br><span class="line">7</span><br><span class="line">8</span><br><span class="line">9</span><br><span class="line">10</span><br><span class="line">11</span><br><span class="line">12</span><br></pre></td><td class="code"><pre><span class="line"><span class="function"><span class="keyword">public</span> <span class="keyword">void</span> <span class="title">sendFile</span><span class="params">(String fileName)</span></span>&#123;</span><br><span class="line"></span><br><span class="line">    File file;</span><br><span class="line">    <span class="keyword">try</span> &#123;</span><br><span class="line">        file = FileFindService.find(fileName);</span><br><span class="line">    &#125; <span class="keyword">catch</span> (FileNotFoundException e)&#123; <span class="comment">// FileNotFoundException은 IOException으로 checked exception이다.</span></span><br><span class="line">        <span class="comment">// 파일을 못찾았으니 기본 파일을 찾아서 전송 한다</span></span><br><span class="line">        file = FileFindService.find(<span class="string">"default.png"</span>);</span><br><span class="line">    &#125;</span><br><span class="line"></span><br><span class="line">    send(file);</span><br><span class="line">&#125;</span><br></pre></td></tr></table></figure>

하지만 현실은…
하지만 우리가 일반적으로 Checked Exception 예외가 발생했을 경우 복구 전략을 갖고 그것을 복구할 수 있는 경우는 그렇게 많지 않다.

유니크해야 하는 이메일 값이 중복돼서 SQLException이 발생하는 경우 어떻게 복구 전략을 가질 수 있을까요? 유저가 압력을 가했던 이메일 + 난수를 입력해서 insert 시키면 가능은 하겠지만 현실에서는 그냥 RuntimeException을 발생시키고 입력을 다시 유도하는 것이 현실.

여기서 중요한 것은 해당 Exception을 발생시킬 때 명확하게 어떤 예외가 발생해서 Exception이 발생했는지 정보를 전달해주는 것입니다. 위 같은 경우에는 DuplicateEmailException (Unchecked Exception)을 발생 시는 것이 바람직하다.

## 예외처리 방법

1. 예외 복구<br/>
![ex1](https://user-images.githubusercontent.com/26224180/68131552-9861cb80-ff60-11e9-82ae-e6d08dc0e942.jpeg)


2. 예외처리 회피<br/>
![ex2](https://user-images.githubusercontent.com/26224180/68131522-8e3fcd00-ff60-11e9-9701-ce5dd9c1eae9.jpeg)
* 예외처리를 담당하지 않고, 호출한 쪽으로 예외를 던져버림
* 간단해보이지만 신중하게 처리 요함
* 무책임한 회피는 금지
* 무작정 catch하고 무시하거나, throw해버리는 행위를 할 때는 더욱 신중

3. 예외 전환<br/>
![ex3](https://user-images.githubusercontent.com/26224180/68131523-8e3fcd00-ff60-11e9-86a4-0da067ed6801.jpeg)

* 예외를 잡아서 다른 예외를 던지는 것
* 호출한 쪽에서 예외를 받아서 처리할 때 좀 더 명확하게 인지
* Checked Exception 중 복구가 불가능한 예외가 잡혔다면 이를 Unchecked Exception으로 전환

### 추상화 Layer에 맞는 Exception 던지기
* DAO에서 ServletException 발생하거나, Servlet에서 SQLException을 처리하는것은 Layer별 역할에 맞지 않다.
* 적절한 수준으로 추상화된 Exception을 정의하거나 IllegalArgumentException 같은 Java의 표준 Exception을 활용
* Service layer에서는 Business 로직의 수준에 맞는 custom exception을 정의하는 것도 고려

### 신뢰를 줄 수 있는 개발자로 성장하기 위해서는 예외처리를 이해하고 효율적으로 적용할 수 있는 능력 필요

# 예외처리 전략에대한 고민 
## 1. 에러인가 예외인가?
## 2. 죽일 것 인가? 살릴 것 인가? 
* JSON 변환을 하는 부분  
* 소켓 처리부분, 대부분의 io 부분. (외부의 파일이 어떻게 될지 모름)
* 널포인터가 없을거라고 확신하지 못하는 부분 모두 (이건 좀 너무 광범위한데 C++ 로 개발할때  ASSERT 로 일단 도배한다.) 
* 여러 쓰레드가 접근되는 부분   
* 사용자가 주는 값에 대해 신뢰해선 안되는 부분 
* 컬렉션 처리중 먼가 냄새가 나는 부분
## 3. 가까운 곳에서 즉시 처리할 것인가? 상위로 위임할 것인가?
무책임하게 상위 메서드로 throw를 던지는 행위는 ㄴㄴ 
## 4. 강제적으로 처리 시킬 것인가? 아닌가?  (Checked / Unchecked) 
* 예외 복구 전략이 명확하고 그것이 가능하다면 Checked Exceptio을 try catch로 잡고 해당 복구

* 하지만 그러한 경우는 흔하지 않으며 Checked Exception이 발생하면 더 구체적인 Unchecked Exception을 발생시키고 예외에 대한 메시지를 명확하게 전달

* Checked Exception은 기본 트랜잭션에 속성에서는 rollback을 진행하지 않는 점도 알고 있어야 실수 안함
## 5. 모두 되돌릴 것인가? 이미 벌어진 일은 무시,포기할 것인가? 