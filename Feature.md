* 그라운드
   - 카드 배틀의 투기장 
   - 카드 배틀의 전투 방식을 결정한다.
   - 몇전 몇승 (5전 3승)
   - Count 제도 (한쪽의 Victory Token 수가 3이상이면 승리)

* Player
   - 아직은 기능 없는 걍 유저 타입 구분
   - 고유 유저에 따른 스킬 배분 예정 
   - 지금은 걍 함수 덩어리...

* Storage
   - 카드 목록 및 카드 규칙 정보 
   - 유저가 선택할 수 있는 카드 목록 보관
 
* match
   - 카드 배틀 진행 
   - 카드 배틀의 진행 상황 및 결과 알 수 있음.

- Feature List

   -> File I/O 카드 정보 (csv) 읽어 Collection 저장 (Initialize) 
   -> File I/O 유저 정보 (csv) 읽어 Collection 저장 (Initialize)
   -> Ground 정보는 function 내에 Local Data 로 들고 있고 Actor Model 처럼 실행? 되냐?
   -> Storage 에서 랜덤으로 카드 선택 -> 유저에 할당
   -> Ground 규칙에 맞춰 Match 진행 (자동으로 진행 결과 출력)
   -> 결과 console 확인.