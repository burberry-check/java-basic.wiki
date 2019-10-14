## 배열
* 자료형의 집합
<pre><code>int[] arr = {10, 4, 2} // integer 타입 10, 4, 2의 집합<code></pre>
* 배열의 길이는 고정
<pre><code>// 생성과 초기화 값 설정을 한번에.
String[] weeks = {"월", "화", "수", "목", "금", "토", "일"};  
// 생성 및 공간 세팅 완료
String[] weeks = new String[7];  
weeks[0] = '1'; 
weeks[1] = '2';
// 길이값이 없으므로 컴파일 오류가 발생한다.
String[] weeks = new String[];
</code></pre>
* 값 접근
<pre><code>// weeks 배열의 4번째 값을 가져온다.
String friday = weeks[4]</code></pre>

## String 객체