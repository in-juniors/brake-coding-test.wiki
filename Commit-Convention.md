### 커밋 메시지의 형식
    <type>: <short summary>
    <blank line>
    <body>

### \<type\>
- build : 빌드 관련 파일 수정
- ci : CI 설정 파일 수정
- docs : 문서 관련
- feat : 새로운 기능 추가
- fix : 버그 수정
- perf : 성능 개선
- refactor : 코드 리팩토링
- test : 테스트 관련 코드
- style : 스타일 변경 (포매팅 수정, 들여쓰기 추가, etc...)

### \<short summary\>
- 명령문, 현재 시제로 작성
  - "비지니스 로직 중 어떠한 사항을 변경"
- 문단 마지막에 마침표 붙이지 않기

### \<body\>
- 명령문, 현재 시제로 작성 권장
- 각 내용별로 넘버링
- 변경한 이유와 변경 전과의 차이 설명

### Example
    feat: 로그인 기능 완료

    1. LoginService 작성 완료
    2. LoginDTO 작성 완료
        - 엔티티 명세 수정사항 반영
    3. 단위 및 통합 테스트 Pass 확인

[Refference Page](https://gist.github.com/stephenparish/9941e89d80e2bc58a153#generating-changelogmd)