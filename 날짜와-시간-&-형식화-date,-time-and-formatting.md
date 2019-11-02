# 날짜와 시간

## history

- JDK 1.0 Date클래스 제공
- JDK 1.1 Calender
- JDK 1.8 java.time

## Calender

```java
Calendar today = Calendar.getInstance();
```

- Calender는 추상 클래스
- getInstance는 static 메소드로 다른 인스턴스 변수나 메서드를 사용하지 않고 Calender가 추상클래스 이기 때문에 메서드로 사용한다.
- 시스템 국가와 지역설정은 확인해서 태국은 buddhistCalender, 이외는 GregorianCalender를 반환

## Date와 Calendar간의 변환

- date는 잘 사용 되지 않지만 변환할 상황이 생길 때

```
Calendar cal = Calendar.getInstance();
Date d = new Date(cal.getTimeInMillis())

Date d = new Date();
Calendar cal = Calendar.getInstance();
cal.setTime(d);
```

```java
        // 기본적으로 현재날짜와 시간으로 설정된다.
		Calendar today = Calendar.getInstance();	
		System.out.println("이 해의 년도 : " + today.get(Calendar.YEAR));
		System.out.println("월(0~11, 0:1월): "	+ today.get(Calendar.MONTH));
		System.out.println("이 해의 몇 째 주: "		+ today.get(Calendar.WEEK_OF_YEAR));
		System.out.println("이 달의 몇 째 주: "		+ today.get(Calendar.WEEK_OF_MONTH));
		// DATE와 DAY_OF_MONTH는 같다.
		System.out.println("이 달의 몇 일: "		+ today.get(Calendar.DATE));
		System.out.println("이 달의 몇 일: "		+ today.get(Calendar.DAY_OF_MONTH));
		System.out.println("이 해의 몇 일: "		+ today.get(Calendar.DAY_OF_YEAR));
		System.out.println("요일(1~7, 1:일요일): " + today.get(Calendar.DAY_OF_WEEK)); // 1:일요일, 2:월요일, ... 7:토요일
		System.out.println("이 달의 몇 째 요일: "	+ today.get(Calendar.DAY_OF_WEEK_IN_MONTH));
		System.out.println("오전_오후(0:오전, 1:오후): " + today.get(Calendar.AM_PM));
		System.out.println("시간(0~11): "	+ today.get(Calendar.HOUR));
		System.out.println("시간(0~23): "	+ today.get(Calendar.HOUR_OF_DAY));
		System.out.println("분(0~59): "	+ today.get(Calendar.MINUTE));
		System.out.println("초(0~59): "	+ today.get(Calendar.SECOND));
		System.out.println("1000분의 1초(0~999): " + today.get(Calendar.MILLISECOND));
        
		// 천분의 1초를 시간으로 표시하기 위해 3600000으로 나누었다.(1시간 = 60 * 60초)
		System.out.println("TimeZone(-12~+12): " + (today.get(Calendar.ZONE_OFFSET)/(60*60*1000))); 
		System.out.println("이 달의 마지막 날: " + today.getActualMaximum(Calendar.DATE) ); // 이 달의 마지막 일을 찾는다
```

```java
		// 요일은 1부터 시작하기 때문에, DAY_OF_WEEK[0]은 비워두었다.
		final String[] DAY_OF_WEEK = {"", "일", "월", "화", "수", "목", "금", "토"};

		Calendar date1 = Calendar.getInstance();
		Calendar date2 = Calendar.getInstance();

		// month의 경우 0부터 시작하기 때문에 8월인 경우, 7로 지정해야한다.
		// date1.set(2015, Calendar.AUGUST, 15);와 같이 할 수도 있다.
		date1.set(2015, 7, 15); // 2015년 8월 15일로 날짜를 설정한다. 
		System.out.println("date1은 "+ toString(date1) + DAY_OF_WEEK[date1.get(Calendar.DAY_OF_WEEK)]+"요일이고,");
		System.out.println("오늘(date2)은 " + toString(date2) + DAY_OF_WEEK[date2.get(Calendar.DAY_OF_WEEK)]+"요일입니다.");

		// 두 날짜간의 차이를 얻으려면, getTimeInMillis() 천분의 일초 단위로 변환해야한다.
        long difference = (date2.getTimeInMillis() - date1.getTimeInMillis())/1000;
		System.out.println("그 날(date1)부터 지금(date2)까지 " + difference +"초가 지났습니다.");
		System.out.println("일(day)로 계산하면 " + difference/(24*60*60) +"일입니다.");	// 1일 = 24 * 60 * 60
```

- 전, 후를 알고 싶을때는 음수, 양수로 판단

## set

 - 일시 지정하고 싶을 때

```java
		final int[] TIME_UNIT = {3600, 60, 1}; // 큰 단위를 앞에 놓는다.
		final String[] TIME_UNIT_NAME = {"시간 ", "분 ", "초 "};

		Calendar time1 = Calendar.getInstance();
		Calendar time2 = Calendar.getInstance();

		time1.set(Calendar.HOUR_OF_DAY, 10); // time1을 10시 20분 30초로 설정
		time1.set(Calendar.MINUTE, 20);
		time1.set(Calendar.SECOND, 30);

		time2.set(Calendar.HOUR_OF_DAY, 20); // time2을 20시 30분 10초로 설정
		time2.set(Calendar.MINUTE, 30);
		time2.set(Calendar.SECOND, 10);

		System.out.println("time1 :"+time1.get(Calendar.HOUR_OF_DAY)+"시 "
		+time1.get(Calendar.MINUTE)+"분 "+time1.get(Calendar.SECOND)+"초");
		System.out.println("time2 :"+time2.get(Calendar.HOUR_OF_DAY)+"시 "
		+time2.get(Calendar.MINUTE)+"분 "+time2.get(Calendar.SECOND)+"초");

		long difference = 
		Math.abs(time2.getTimeInMillis() - time1.getTimeInMillis())/1000;
		System.out.println("time1과 time2의 차이는 "+ difference +"초 입니다.");

		String tmp = "";
		for(int i=0; i < TIME_UNIT.length;i++) { 
			  tmp += difference/TIME_UNIT[i] + TIME_UNIT_NAME[i]; 
			  difference %= TIME_UNIT[i];
		} 
		System.out.println("시분초로 변환하면 " + tmp + "입니다.");
```

## add, roll

```
         Calendar date = Calendar.getInstance();
		date.set(2019, 7, 31);	// 2019년 8월 31일

		System.out.println(toString(date));
		System.out.println("= 1일 후 =");
		date.add(Calendar.DATE, 1);
		System.out.println(toString(date));

		System.out.println("= 6달 전 =");
		date.add(Calendar.MONTH, -6);
		System.out.println(toString(date));

		System.out.println("= 31일 후(roll) =");
                // roll은 해당 필드만 증가시킨다.
		date.roll(Calendar.DATE, 31); // 3월 31일
		System.out.println(toString(date));

		System.out.println("= 31일 후(add) =");
		date.add(Calendar.DATE, 31); // 4월 31일
		System.out.println(toString(date));
```
- 1월 31일에서 월을 roll 1 한다면 2월 28일이 된다.



# 형식화 클래스

- 데이터를 정의된 패턴에 맞춰 형식화, 역으로 원래 데이터로 복구

## DecimalFormat

![](https://github.com/burberry-check/java-basic/blob/master/images/10/demical.png)

```java
DecimalFormat df = new DecimalFormat("#.#");
df.format(123456.789);
//문자열이 섞여 있을 때
Number num = df.parse("1,234,567.89");
```
![](https://github.com/burberry-check/java-basic/blob/master/images/10/format.png)

## SimpleDateFormat

- 원하는 형식으로 날짜 출력

![](https://github.com/burberry-check/java-basic/blob/master/images/10/simpledateformat.png)

```java
                Date today = new Date();
                SimpleDateFormat sdf1, sdf2, sdf3, sdf4;
		SimpleDateFormat sdf5, sdf6, sdf7, sdf8, sdf9;

		sdf1 = new SimpleDateFormat("yyyy-MM-dd");
		sdf2 = new SimpleDateFormat("''yy년 MMM dd일 E요일");
		sdf3 = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss.SSS");
		sdf4 = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss a");

		sdf5 = new SimpleDateFormat("오늘은 올 해의 D번째 날입니다.");
		sdf6 = new SimpleDateFormat("오늘은 이 달의 d번째 날입니다.");
		sdf7 = new SimpleDateFormat("오늘은 올 해의 w번째 주입니다.");
		sdf8 = new SimpleDateFormat("오늘은 이 달의 W번째 주입니다.");
		sdf9 = new SimpleDateFormat("오늘은 이 달의 F번째 E요일입니다.");

		System.out.println(sdf1.format(today));	// format(Date d)
		System.out.println(sdf2.format(today));
		System.out.println(sdf3.format(today));
		System.out.println(sdf4.format(today));
		System.out.println();
		System.out.println(sdf5.format(today));
		System.out.println(sdf6.format(today));
		System.out.println(sdf7.format(today));
		System.out.println(sdf8.format(today));
		System.out.println(sdf9.format(today));
```

- Date 인스턴스만 format 사용할 수 있기 때문에 Calender는 Date로 변환해서 써야 한다.
- parse 메서드는 문자열을 지정된 형식으로 변환해 주고 일치하지 않으면 예외가 발생한다.


```java
		String pattern = "yyyy/MM/dd"; 
		DateFormat df = new SimpleDateFormat(pattern);
		try {
			inDate = df.parse("2019/11/22");
			break;
		} catch(Exception e) {
			System.out.println("날짜를 " + pattern + "의 형태로 다시 입력해주세요.(입력예:2015/12/31)");
		}
```

## ChoiceFormat

- ChoiceFormat은 특정 범위에 속하는 값을 문자열로 변환해준다.

```java
		double[] limits = {60, 70, 80, 90};	// 낮은 값부터 큰 값의 순서로 적어야한다.
		// limits, grades간의 순서와 개수를 맞추어야 한다. 
		String[] grades = {"D", "C", "B", "A"};	
		
		int[] scores = { 100, 95, 88, 70, 52, 60, 70};

		ChoiceFormat form = new ChoiceFormat(limits, grades);

		for(int i=0;i<scores.length;i++) {
			System.out.println(scores[i]+":"+form.format(scores[i]));		
		}
```

- 오름차순, 개수 일치

## MessageFormat

  - 데이터를 정해진 양식에 맞춰 출력할 수 있도록 도와준다.
  - 특정 형식을 가진 문자열에서 데이터를 뽑아낼 때도 유용하다.

```java
		String msg = "Name: {0} \nTel: {1} \nAge:{2} \nBirthday:{3}";

		Object[] arguments = {
			"이자바","02-123-1234", "27", "07-09"
		};

		String result = MessageFormat.format(msg, arguments);
		System.out.println(result);
```

 - 데이터 뽑아내기

```java
		String[] data = {
		  "INSERT INTO CUST_INFO VALUES ('이자바','02-123-1234',27,'07-09');",
		  "INSERT INTO CUST_INFO VALUES ('김프로','032-333-1234',33,'10-07');" 
		};
		String pattern = "INSERT INTO CUST_INFO VALUES ({0},{1},{2},{3});";
		MessageFormat mf = new MessageFormat(pattern);

		for(int i=0; i < data.length;i++) {
			Object[] objs = mf.parse(data[i]);
		}
```

# java.time 패키지

  - Date, Calendar의 단점을 보완하기 위해 추가된 패키지(JDK1.8부터)
  - 이 패키지에 속한 클래스들은 모두‘불변(immutable)’이다. 항상 새로운 객체를 반환해서 Calender 클래스보다 멀티스레드 환경에 안전

![](https://github.com/burberry-check/java-basic/blob/master/images/10/time.png)

## java.time 핵심 클래스
 - 날짜를 표현할 때는 LocalDate
 - 시간을 표현할 때는 LocalTime을 사용
 - 날짜와 시간을 같이 표현할 때는 LocalDateTime을 사용
 - 시간대(time-zone)까지 다뤄야 할 때는 ZonedDateTime을 사용
 - Period는 날짜간의 차이
 - Duration은 시간의 차이를 표현할 때 사용

### 생성 방법

```java
        LocalDate date = LocalDate.now();
        LocalDate date = LocalDate.of(2019,11,22);
```

### LoacalDate, LocalTime에서 특정 필드 값 가져올 때

![](https://github.com/burberry-check/java-basic/blob/master/images/10/localdate.png)


### get, getLong
- int 타임 넘으면 getLong() 사용

- get 매개변수 필드

![](https://github.com/burberry-check/java-basic/blob/master/images/10/temporalfield1.png)
![](https://github.com/burberry-check/java-basic/blob/master/images/10/temporalfield2.png)


### with(), plus(), minus()

- 특정 필드의 값을 변경(새로운 객체가 반환됨)

```java
        with(tempralField fied, long value)
        plus(TemporalAmount amountToAdd)
        plus(long amountToAdd, TemporalUnit unit)
```

```java
		System.out.println(birthDate.withYear(2000)); // 2000-12-31
		System.out.println(birthDate.plusDays(1));    // 2001-01-01
	    System.out.println(birthDate.plus(1,ChronoUnit.DAYS)); //2001-01-02

```
- turncatedTo() : LocalTime에만 있는 메소드로 지정된 단위 밑으로 0으로 초기화

```java
        Localtime time = LocalTime.of(12, 34, 56);
        time.tuncatedTo(ChronoUnit.HOURS) //12:00
```

![](https://github.com/burberry-check/java-basic/blob/master/images/10/chrononuit.png)

### isAfter(), isBefore(), isEqual()

- 날짜와 시간 비교
- compareTo() // -1,0,1
- isEqual(), equals() //equals()는 연표까지 비교


## instant
  - 에포크 타임(1970-01-01 00:00:00 UTC)부터 경과된 시간을 표현
  - 날짜와 시간과 달리 단일 진법(10진법)이라 계산에 편리

```java
        Instant now = Instant.now()
        Instant now2 = Instant.ofEpochSecond(now.getEpochSecond())
        now.getEpochSecond()
        now.getNano()
        now.toEposhMilli()
```

  - Instant와 Date간의 변환에 사용하는 메서드

```java
        from(instant)
        toInstant()
```

## LocalDateTime과 ZonedDateTime

- LocalDateTime은 LocalDate와 LocalTime을 합쳐놓은 것
- ZonedDateTime은 LocalDateTime에 시간대(time zone)를 추가한 것
- now(), of()로 LocalDateTime 만들기.


- LocalDate와 LocalTime으로 LocalDateTime 만들기

```java
        LocalDateTime dt = LocalDateTime.of(date, time)
        LocalDateTime dt = date.atTime(time)
        LocalDateTime dt = date.atDate(time)
```

  - LocalDateTime으로 ZonedDateTime만들기

```java
        ZoneId zid = ZoneId.of("Asia/Seoul");
        ZonedDateTime = dateTime.atZone(zid);
```

-UIC로부터 얼마나 차이나는지

```java
		ZoneId zid = ZoneId.of("Asia/Seoul");
		ZonedDateTime zdt = dt.atZone(zid);
		OffsetDateTime odt = zdt.toOffsetDateTime();
```

## TemporalAdjusters
  - plus(), minus()로 계산하기에 복잡한 날짜계산을 도와준다.

![](https://github.com/burberry-check/java-basic/blob/master/images/10/temporaladjusters.png)


## Period,Duration
- Period는 날짜의 차이, Duration은 시간의 차이를 계산

```java
        Period pr = Period.between(date1, dat2)
        Duration du = Duration.between(time1, time2)
```

  - until()은 between()과 거의 같다.(between()은 static메서드)
  - Period는 년월일을 분리해서 저장하므로, D-day구할 때는 until()이 낫다.

```java
        log dday = today.unit(myBirthDay, ChrinoUnit.DAYS)
```

-  곱하기, 나누기

```java
        multipliedBy(2)
        dividedBy(60)
```
- 음수확인, 0인지아닌지

```java
        Duration.between(time1, time2).isNegative() 
        Duration.between(time1, time2).isZero() 
```
- 다른단위로 변환
![](https://github.com/burberry-check/java-basic/blob/master/images/10/to.png)

## 파싱과 포멧

  - java.time.format패키지 : 형식화와 관련된 클래스를 제공
  - DateTimeFormatter의 format()를 사용해서 날짜와 시간을 형식화

```java
        LocalDate date = localDate.of(2019,1,2)
        String yyyymmdd = DateTimeFormatter.ISO_LOCAL_DATE.format(date);
        String yyyymmdd = date.format(DateTimeFormatter.ISO_LOCAL_DATE)
```

![](https://github.com/burberry-check/java-basic/blob/master/images/10/formatter.png)


## 로케일(locale)에 종속된 형식화

  - ofLocalizedDate(), ofLocalizedTime(), ofLocalizedDateTime()

```java
        DateTimeFormatter formatter = DateTimeFormatter.ofLocalizedDate (FormatStyle.SHORT);
```

![](https://github.com/burberry-check/java-basic/blob/master/images/10/formatstyle.png)


## 출력형식 직접 정의

```java
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy/MM/dd")
```
![](https://github.com/burberry-check/java-basic/blob/master/images/10/patternchar.png)
![](https://github.com/burberry-check/java-basic/blob/master/images/10/patternchar2.png)


## 문자열을 날짜와 시간으로 파싱하기 

```java
		LocalDate     date     = LocalDate.parse("2001-01-01");
		LocalTime     time     = LocalTime.parse("23:59:59");
		LocalDateTime dateTime = LocalDateTime.parse("2001-01-01T23:59:59");

		DateTimeFormatter pattern = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
		LocalDateTime endOfYear   = LocalDateTime.parse("2015-12-31 23:59:59", pattern);
```

