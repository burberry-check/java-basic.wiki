## 배열
* 배열의 초기화
<pre><code>// 선언만.
String[] strArr;

// 10개의 long type 배열 선언 및 초기화
long[] lnArr = [10]

// integer 타입 10, 4, 2의 집합
int[] arr = {10, 4, 2}

// 길이값이 없으므로 컴파일 오류가 발생한다.
String[] weeks = new String[];
<code></pre>
* 배열의 길이는 최초 생성 후 변동불가
<pre><code>// 생성과 초기화 값 설정을 한번에.
String[] weeks = {"월", "화", "수", "목", "금", "토", "일"};

// 생성 및 공간 세팅 완료
String[] weeks = new String[7];  
weeks[0] = '1'; 
weeks[1] = '2';

// 배열 복사
int[] arrOneTwoThree = {1,2,3};
int[] arrFourFiveSix = {4,5,6};
int[] arrSevenEightNine = {7,8,9};
int[] arrTen = {10};
// arrOneTwoThree + arrFourFiveSix = 1,2,3,4,5,6
System.arraycopy(arrOneTwoThree, 0, arrFourFiveSix, 0, 3);
// (arrOneTwoThree + arrFourFiveSix) + arrSevenEightNine = 1,2,3,4,5,6,10
System.arraycopy(arrOneTwoThree, 0, arrTen, 0, 1);
// (arrOneTwoThree + arrFourFiveSix) + arrSevenEightNine + arrSevenEightNine = 1,2,3,4,5,6,7,8,9,10
System.arraycopy(arrOneTwoThree, 0, arrTen, 5, 3);
</code></pre>

* 값 접근
<pre><code>// weeks 배열의 4번째 값을 가져온다.
String friday = weeks[4]</code></pre>

## String 객체