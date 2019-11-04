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

## 예외처리 방법

1. 예외 복구<br/>
//네트워크가 불안정할때 
int maxretry = MAX_RETRY;  
//maxretry-- 해서 0될때까지
while(maxretry -- > 0) {  
    try {
        // 예외가 발생할 가능성이 있는 시도
        return; // 작업성공시 리턴
    }
    catch (SomeException e) {
        // 로그 출력. 일정시간 대기
    } 
    finally {
        // 리소스 반납 및 정리 작업
    }
}
throw new RetryFailedException(); // 최대 재시도 횟수를 넘기면 직접 예외 발생  

2.예외처리 회피<br/>
public void add() throws SQLException {  
    ... // 구현 로직
}
* 예외처리를 담당하지 않고, 호출한 쪽으로 예외를 던져버림

* 간단해보이지만 신중하게 처리 요함

* 무책임한 회피는 금지

3. 예외 전환<br/>
catch(SQLException e) {  
   ...
   throw DuplicateUserIdException();
}
* 예외를 잡아서 다른 예외를 던지는 것
* 호출한 쪽에서 예외를 받아서 처리할 때 좀 더 명확하게 인지
* Checked Exception 중 복구가 불가능한 예외가 잡혔다면 이를 Unchecked Exception으로 전환


## 따라서 어떤 처리를 해야 하는지 모르더라도 무작정 catch하고 무시하거나, throw해버리는 행위를 할 때는 더욱 신중해야 할 것이다.

# 예외처리 전략에대한 고민 
## 1. 에러인가 예외인가?
## 2. 죽일 것 인가? 살릴 것 인가? 
## 3. 가까운 곳에서 즉시 처리할 것인가? 상위로 위임할 것인가?
## 4. 강제적으로 처리 시킬 것인가? 아닌가?  (Checked / Unchecked) 
## 5. 모두 되돌릴 것인가? 이미 벌어진 일은 무시,포기할 것인가? 