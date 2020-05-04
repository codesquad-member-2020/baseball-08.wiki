# 커밋 컨벤션 가이드

### [**Header] Commit Type**

| 타입 | 설명 |
|--|--|
|Feat|새로운 기능 추가
|Fix|버그 수정
|Docs|문서 수정
|Refactor|코드 리팩토링
|Style|코드 포맷팅 (코드 변경이 없는 경우)
|Test|테스트 코드 작성
|Chore|소스 코드를 건들지 않는 작업(빌드 업무 수정)

### [**Header] [ClassName] Subject**

변경된 내용 요약

### [**Body]**

자유로운 커밋 메서지 작성

### [**Footer]**

- associate with #이슈번호
```
    [Class Name] Commit Type : Subject
    
    Body
    
    Footer
```
```
    [FE] Feat : index page 구현
    
    - 자유롭게 작성
    ex) index.java : returnIndex()
        - return 값으로 /resource/index.html 전달
    
    associated with #1
```

# 브랜치 관리규칙

- `master`: Code Freeze 때 릴리즈되는 브랜치
- `dev`: 각 클래스 별 기능 완료 시 PR보내는 브랜치, default 브랜치로 설정
- `feature/{class}/{contents}`: 기능 단위로 브랜치 클래스 분류해서 설정
    - Ex. feature/FE/Make-Skeleton-Code
    - 기능 단위 브랜치는 `dev` 로 머지 후에 삭제한다.
- `master`, `dev` 는 배포를 위해서 동작하는 상태의 산출물이 있어야합니다.

# 배포
- develop 브랜치에 deploy 브랜치를 만들어서 배포를 진행한다.

https://docs.google.com/viewer?url=https://drive.google.com/file/d/1RSX5PammtCHkRcA12Pcha5qFeoA_QC2I/view