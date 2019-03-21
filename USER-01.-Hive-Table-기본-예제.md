### 1. sql 관련 패키지 import
from pyspark.sql import * <br>
from pyspark.sql.types import *

### 2. Hive 테이블 조회
%%sql <br>
show tables

### 3. Hive 테이블 스키마 조회
%%sql <br>
describe hivesampletable
