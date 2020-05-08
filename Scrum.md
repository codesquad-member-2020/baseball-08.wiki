# Scrum
![image](https://user-images.githubusercontent.com/58318174/80940434-c2664e80-8e1a-11ea-821f-8da66cd0495c.png)

# 데일리 스크럼
* 데일리 스크럼 시간 : 오전 11시
* 스크럼 Agenda: 1. 전날 진행한 부분에 대한 공유 및 회고, 2. 현재 진행 상황 공유, 3. 오늘 할 일을 주로 이야기

---
# 일일 스크럼 기록

<details markdown="1">
<summary>20.05.06 일일 스크럼</summary>

### GangWoon
- 어제 한 일
    
- 오늘 할 일
    promise, future 코드 분석,
    네트워크 연동하기(combine),
    
- 컨디션
    보통
### Zello
- 어제 한 일
    - 개발 환경 구축 (React + TypeScript + React-Route)
    - 화면 단위로 컴포넌트 분류하여 이슈로 작성

- 오늘 할 일
    - canvas 사용해서 녹색 배경에 야구장 구현
    - 스켈레톤 코드 작성

- 컨디션
    - Very Good.

### Alex 
- 어제 한 일
    - 어제 헨리와 함께 만나서 DB설계에 대해서 논의
    - DB 설계를 바탕으로 sql 쿼리문 작성해서 schema 작성 완료
    - schema를 바탕으로 자바 Entity 클래스 생성하고 데이터 주입되는것 확인 완료
    
- 오늘 할 일
    - 오늘은 DAO를 만들어서 데이터베이스에 데이터 넣고 빼는거 구현해볼 예정입니다.
    - 저희가 야구게임에 사용할 데이터 수집? 할 예정입니다.
    
- 컨디션
    - 보통입니다.


### Henry
- 어제 한 일
    - 어제 알렉스와 함께 만나서 DB설계에 대해서 논의
    - DB 설계를 바탕으로 sql 쿼리문 작성해서 schema 작성 완료
    - schema를 바탕으로 자바 Entity 클래스 생성하고 데이터 주입되는것 확인 완료
    
- 오늘 할 일
    - 오늘은 DAO를 만들어서 데이터베이스에 데이터 넣고 빼는거 구현해볼 예정입니다.
    - 저희가 야구게임에 사용할 데이터 수집? 할 예정입니다. 

- 컨디션
    - 늦게잤습니다
</details>

<details markdown="1">
<summary>20.05.07 일일 스크럼</summary>

### GangWoon
- 어제 한 일
    - 프로미스, 퓨처 구현 완료
    - 콤바인 중간정도 완성
- 오늘 할 일
    - 네트워크 모델 구조 이해하고 말씀드리기
    - 네트워크 연동 맞치고 pr보내기
    - 콤바인 완성하기 
    - 주기적으로 요청하는 부분 찾아보기
- 컨디션
    - 좋습니다!! 불 꽃 코 딩 oN
    
### Zello
- 어제 한 일
    - React Router 적용.
        - Team Select 화면과 In Game 화면은 겹치지 않도록.
        - In Game 화면에서 ScoreBoard/PlayerList 는 Dim 처리 되도록.
    - Routing 을 고려하여 각 페이지마다 큰 틀에 대한 css 적용.
    - Alex, Henry 와 바뀐 요구사항 (실시간 PvP 매치) 에 대해 의논.

- 오늘 할 일
    - 게임 Play 에 대한 API Call Sequence 의논 (Important!).
    - Postman 의 JSON 형식을 토대로 ScoreBoard 및 PlayerList 화면 개발.

- 컨디션
    - Good.


### Alex 
- 어제 한 일
    - 팀, 선수 데이터 입력
    - DB 테이블 수정
    - Mock Api 설계 및 배포

- 오늘 할 일
    - RDS, EC2 생성 및 연동(AWS 인프라 구축)
    - 호눅스 상담
    - DAO 만들기, JDBC template 공부

- 컨디션
    - Not Bad

### Henry
- 어제 한 일
    - 팀, 선수 데이터 입력
    - DB 테이블 수정
    - Mock Api 배포 및 문서작성
    - 지난 프로젝트 리뷰
    
- 오늘 할 일
    - AWS RDS 인프라 구축
    - 호눅스 상담
    - DAO, Jdbc Template

- 컨디션
    - 그냥 저냥
    
</details>


<details markdown="1">
<summary>20.05.08 일일 스크럼</summary>

### GangWoon
- 어제 한 일

- 오늘 할 일

- 컨디션
- 
    
### Zello
- 어제 한 일
    - 팀 선택, 점수, 선수 화면 개발 완료 (개발된 화면에 Mock Data 적용하여 확인)
    - 게임 화면 개발중.
    - 각 컴포넌트의 props 가 'any' 타입이었는데 인터페이스를 만들어서 적용.
    - Sequence 다이어그램 작성.

- 오늘 할 일
    - 환경 파일 작성하여 개발 환경에서는 Mock API,
      빌드 산출물에서는 Service API 가 적용되도록 수정
    - 게임 화면 개발 완료 (Mock Data 적용하여 확인).
    - 모든 화면에 Mock API 를 적용하여 UI 테스트.

- 다음주 할 일
    - OAuth 적용
    - Sequence 다이어그램에 작성되어있는 시나리오와 같이 동작하도록
      각 View 의 event 개발.

- 컨디션
    - 좋습니다!


### Alex 
- 어제 한 일
    - AWS 인프라 설정
    - DB 관련 프레임워크 공부
    - 우아한 형제들 온라인 세미나 수강
- 오늘 할 일
    - 인프라 설정 마무리(한글 입력 안되는 부분 파라미터 수정중)
    - JDBC template , SQL query 공부
    - DAO 구현

- 컨디션
    - 보통

### Henry
- 어제 한 일
    - AWS 인프라 구축
    - VPC 설정
    - EC2 - RDS 연결
    - 우아한 CRUD 세미나 수강
    - JdbdTemplate 활용 CRUD 연습
    
- 오늘 할 일
    - DAO, DTO 작성

- 컨디션
    - 보통

    
</details>