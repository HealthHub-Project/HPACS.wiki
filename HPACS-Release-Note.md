## Release Date: 2020.07.15
### New Feature 
   - Prefetch on/off 기능 추가 
   - Date Filter: Week, 1month 필터 추가
![](https://github.com/HealthHub-Project/HPACS/blob/master/aaa/14439_qa_%ED%8C%90%EB%8F%85%EB%AC%B8%EC%9E%98%EB%A6%BC.png)
### Changes
   - Filmbox > WWL 설정기능 추가
   - Filmbox 메뉴, Worklist 메뉴의 Tooltip 바로 보이도록 변경
***
## Release Date: 2020.07.22
### New Feature 
   - 필름박스에서 Stack view일 때, 마우스 왼쪽 드래그로 image up/down 기능 추가 
   - 필름박스에 Home / End 기능 추가
   - 날짜컬럼 필터에 In Relative Range 기능 추가
![](https://github.com/HealthHub-Project/HPACS/blob/master/aaa/%EC%B9%98%EC%95%84.jpg)
### Changes
   - Technician tab에서 match시, study에 accession no.가 공백일 경우 order의 accession no.로 업데이트하도록 변경
   - Setting > Hanging Protocols의 MG의 경우 레이아웃 설정이 가능하도록 변경
   - Report 창의 크기를 더 줄일 수 있도록 변경 (UI가 깨지지 않는 범위 내에서)
   - 필터창에서 apply filter 클릭 후 필터 창이 자동으로 닫히도록 변경

### Bug fixed
   - Cross Reference: 정상동작 및 New/Related 각각 동작하도록 변경
   - 좌측 하단 메타태그 정보 표시되도록 변경

***
## Release Date: 2020.08.14
### New Feature 
   - Radiology Tab에 Verify/Unverify 기능 추가
   - Date Filter에서 달력에 Today 버튼 추가
   - Related exam list 우측 상단에 필름박스 이미지 자동변경 여부 버튼 추가
   - 사용자 필터에 My Unread 디폴트 필터 생성 (다만, 일반 필터와 같이 삭제가 가능함)
   - 사용자 필터 삭제 시 안내 메시지 추가
   - 필름박스에서 Line, Arrow, Ruler 그릴 때 수평/수직 기능 적용 추가 (Shift 키와 마우스 드래그 이용하여 사용 가능)
 

### Changes
   - Technician Tab에서 두 개의 검사를 Merge할 때, 기준이 되는 검사의 상태가 Matched인 경우 해당 Match가 그대로 유지되도록 변경
   - Related Exam List의 상위 목록에 있는 케이스가 초록색 박스에 이미지 열리도록 변경
   - 판독문의 크기가 입력된 판독문의 길이만큼 자동조정 되도록 변경 & Finding, Conclusion, Recommendation에 대해서 각각 스크롤이 아닌 전체 스크롤로 변경
   - Prefetch off 색 변경 (주황색 -> 회색)
   - 워크리스트의 VerifyTo 컬럼 내용 변경 (이름 -> 이름(email))
   - 필름박스의 Stack/Tile 버튼 위치 이동

### Bug fixed
   - Swap 기능 수정: 필름박스의 상단 제목바 부분을 드래그&드롭하여 시리즈 및 이미지를 이동할 수 있으며 그 값은 저장됨
   - Stack View에서 WWL이 시리즈 단위로 적용되도록 수정
   - 워크리스트의 Header 순서 변경 저장되도록 수정
   - 판독문 인쇄 시 Image Report도 같이 출력되도록 수정
   - 단축키 관련 기능 수정 (Shortcut, Macro 등 기능 수정)
   - HPACS -> CV3 판독문 업데이트 적용 완료