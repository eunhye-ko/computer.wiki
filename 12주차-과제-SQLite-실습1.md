```SQL
CREATE TABLE department (
    departid INT NOT NULL,
    name VARCHAR(32) NOT NULL,
    numstudent INT NULL,
    PRIMARY KEY (departid)
);

INSERT INTO department VALUES (1, '경영학과 ', 50);
SELECT * FROM department;

INSERT INTO department VALUES (1, '콤퓨터시스템공학과' 80);
INSERT INTO department VALUES (2, '컴퓨터시스템공학과', 80);
INSERT INTO department VALUES (3, '컴퓨터정보통신공학과', 120);
SELECT * FROM department;

.save univ
.save univ
.open univ
.tables
.open univ.db
```

***

(u<img width="755" height="591" alt="과제" src="https://github.com/user-attachments/assets/8d1c5011-d092-481a-bcf1-42f16e85e202" />l)

***
# 실습소감
> 처음으로 SQL를 접하여 작동방법, 다운로드 등에서 해맸다. 하지만 잘 모르는 상태로 여러번 시도를 하며 SQL의 작동 방법을 알게 되었고 데이터 베이스의 기본 동작을 경험하였다.  CREATE TABLE 명령어를 통해 department라는 테이블을 입력한 뒤 생성하였으며, 실행 결과 데이터베이스의 구조가 정의됐다는 점을 이해하였다. INSERT INTO 명령어를 사용하여 학과 정보 데이터를 입력하였고, 기본 키(primary key) 제약 조건에 따라 동일한 departid가 중복될 경우 오류가 발생할 수 있다는 것을 확인하였다. SELECT 명령어로 저장된 데이터를 조회하면서 데이터베이스가 테이블 형태로 데이터를 저장하고 필요할 때 이를 불러올 수 있다는 점을 경험하였다. 또한 .save와 .open 명령을 사용하여 데이터베이스를 파일로 저장하고 다시 불러오려 했으나, 실행 환경의 권한 문제로 인해 파일 저장이 실패하며 메모리 기반 데이터베이스가 재구동되는 상황을 겪었다. 이를 통해 SQLite는 별도의 서버가 없이도 파일 형태의 데이터베이스를 운영할 수 있으며, 파일이 정상적으로 저장되지 않으면 임시 메모리 DB로 동작한다는 원리를 이해할 수 있었다. 추후에는 파일 저장 하는 법을 교수님께 따로 물어보며 해결해 나갈 생각이다.
추가로 SQL의 sqlite-tools-win32-x86-xxxxxxx.zip와 sqlite-tools-win32-x64-xxxxxxx.zip 의 차이로 인해 오류가 났는지 궁금증이 생겼다.