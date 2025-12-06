## 실습환경 
> 
<img width="650" height="420" alt="image" src="https://github.com/user-attachments/assets/5e884bc5-8aeb-4939-b775-669a71e4ca05" />

***
# SQL 실행 결과 캡처> 
## A-1 구조 확인
> <img width="899" height="444" alt="image" src="https://github.com/user-attachments/assets/7ef1fdae-02fd-47a5-9531-e7098a4d9181" />
<img width="881" height="385" alt="image" src="https://github.com/user-attachments/assets/62a674ae-064d-456f-80c0-1573fb10e731" />

***

## A-2 전체 조회
> 
<img width="932" height="857" alt="image" src="https://github.com/user-attachments/assets/6dbce866-dbef-4a8b-9634-1caa77e44c6d" />

***
## B-1 데이터 입력
> 
<img width="939" height="272" alt="image" src="https://github.com/user-attachments/assets/5d62f863-ccb6-4e10-b371-b595676c93db" />

***

## B-2 데이터 수정
> 
<img width="882" height="228" alt="image" src="https://github.com/user-attachments/assets/6009a07d-14e2-4554-890f-266e72968e27" />

***

## B-3  데이터 조회
>
<img width="891" height="870" alt="image" src="https://github.com/user-attachments/assets/dd2ed26c-23c7-4e20-9c2a-238722d0acb0" />
 
***

## B-4  데이터 삭제 
> 
<img width="910" height="825" alt="image" src="https://github.com/user-attachments/assets/53f5a71a-241b-4487-9daa-ddd348d4f1b3" />
***

# 개념정리> 
## 관계 스키마 VS 속성
> 관계 스키마는 데이터베이스에서 테이블이 어떤 구조로 되어 있는지 정의한 것이다. 예를 들어 어떤 정보를 저장할지, 어떤 속성들이 들어갈지, 그리고 그 속성들이 어떤 자료형을 가지는지를 미리 정해놓은 설계도 같은 역할을 한다.
따라서 관계 스키마는 테이블이라는 큰 틀을 의미하고, 속성은 그 틀을 구성하는 세부 정보라고 보면 된다.
## DROP vs DELETE
> DELETE는 테이블 안에 있는 데이터(튜플)만 삭제하는 명령이다. 테이블 구조는 그대로 남아 있기 때문에 다시 데이터를 넣을 수 있다. 하지만 DROP은 테이블 자체를 없애버리는 명령어로 테이블 구조도 함께 완전히 삭제된다. 이 때문에 테이블에 있던 데이터는 물론이고, 테이블 자체를 다시 사용하지 못하게 된다. 그래서 DELETE는 테이블 안을 “비우는 것”이라면, DROP은 테이블을 “통째로 없애는 것”이라고 볼 수 있다.

