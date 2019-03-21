### 1. JSON File를 DataFrame으로 로딩하기
peopleDF = spark.read.json("/example/data/people.json") <br>
peopleDF.show()

### 2. DataFrame으로 부터 임시 테이블 생성하기
peopleDF.registerTempTable("people")

### 3. 임시 테이블 조회하기
%%sql <br>
show tables

### 4. DataFrame으로 부터 영구 테이블 생성하기
peopleDF.registerTempTable("people") --> 수정하기

### 5. 영구 테이블 조회하기
%%sql <br>
show tables