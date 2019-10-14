## 배열
* 배열의 초기화
<pre><code>// 선언만.
String[] strArr;

// 10개의 long type 배열 선언 및 초기화
long[] lnArr = new long[10];

// integer 타입 10, 4, 2의 집합
int[] arr = {10, 4, 2};

// 길이값이 없으므로 컴파일 오류가 발생한다.
// String[] weeks = new String[];
<code></pre>

* 배열의 길이는 최초 생성 후 변동불가
<pre><code>// 생성과 초기화 값 설정을 한번에.
String[] weeks = {"월", "화", "수", "목", "금", "토", "일"};

// 생성 및 공간 세팅 완료
String[] weeks2 = new String[7];  
weeks[0] = "월"; 
weeks[1] = "화";

// 배열 복사
int[] arrOneTwoThree = {1,2,3};
int[] arrFourFiveSix = {4,5,6};
int[] arrSevenEightNine = {7,8,9};
int[] arrTen = {10};
int[] arrOneToTen = new int[10];

System.arraycopy(arrOneTwoThree, 0, arrOneToTen, 0, arrOneTwoThree.length);
for (int i  : arrOneToTen) {
	System.out.printf("%d, ", i);
}

System.arraycopy(arrFourFiveSix, 0, arrOneToTen, 3, arrFourFiveSix.length);
for (int i  : arrOneToTen) {
	System.out.printf("%d, ", i);
}

System.arraycopy(arrTen, 0, arrOneToTen, 9, arrTen.length);
for (int i  : arrOneToTen) {
	System.out.printf("%d, ", i);
}

System.arraycopy(arrSevenEightNine, 0, arrOneToTen, 6, arrSevenEightNine.length);
for (int i  : arrOneToTen) {
	System.out.printf("%d, ", i);
}
</code></pre>

* 값 접근
<pre><code>// weeks 배열의 4번째 값을 가져온다.
String friday = weeks[4]</code></pre>

## String 객체
`String 클래스는 char 배열에 기능(메서드)를 추가한 것`

  + String Class 의 메서드 들.
    - int.toString(), 문자열.parseInt(), 문자열.subString(), 문자열.equals(), 등등등