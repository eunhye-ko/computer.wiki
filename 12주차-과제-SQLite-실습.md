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