### 프로젝트 개요 및 목적


### 주요기능 설명

### S.A Links

<details>
  <summary>에그리거트 구조도</summary>
 <img src="https://private-user-images.githubusercontent.com/64643668/421727086-2b4fdf55-9e9d-47b1-b451-aa34385cd57f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzMTQ5OTgsIm5iZiI6MTc0MjMxNDY5OCwicGF0aCI6Ii82NDY0MzY2OC80MjE3MjcwODYtMmI0ZmRmNTUtOWU5ZC00N2IxLWI0NTEtYWEzNDM4NWNkNTdmLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE4VDE2MTgxOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE2ZGIyODhlMTI3MGI3ZmY4ZTQ3Mjg2ZjExN2RkYTFhZTgyM2I4NGNjNTgwNTc3ZDAzMDEwNzk5NTFjZTExODUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.xHij-G-_QJnKZ-V1s9FPaDJ9eJQF6eUNbgL0EJJUSYw" alt="에그리거트 구조도">
</details>

<details>
  <summary>도메인 다이어그램 & 역할분담</summary>
  <img src="https://private-user-images.githubusercontent.com/64643668/421720526-93009060-1634-43ec-9857-a08bab984121.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzMTUwNTIsIm5iZiI6MTc0MjMxNDc1MiwicGF0aCI6Ii82NDY0MzY2OC80MjE3MjA1MjYtOTMwMDkwNjAtMTYzNC00M2VjLTk4NTctYTA4YmFiOTg0MTIxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE4VDE2MTkxMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWUxYzVkYzVlOWMzZWU5MDIyYzhhMTdiNmU2ZDFiOGYzYzU3NzE5ZjJhNTkxNWM0YTcxZTdjYzRiZmNmYmU3MDAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Ne5eQBFXgw3Rka3f-pyF7l3n5DXCZCYS7rynXvHYyv0" alt="도메인 다이어그램">

업체 및 상품: 신예나

배송관리: 문고은

허브, 주문: 김민경

사용자 및 담당자 관리: 이태훈

슬랙, AI: 양수영

</details>

<details>
  <summary>ERD 명세서</summary>
  <img src="https://private-user-images.githubusercontent.com/148797341/424060958-24732e6d-e450-4dd7-bf74-fb984871e4ca.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzMTU0OTYsIm5iZiI6MTc0MjMxNTE5NiwicGF0aCI6Ii8xNDg3OTczNDEvNDI0MDYwOTU4LTI0NzMyZTZkLWU0NTAtNGRkNy1iZjc0LWZiOTg0ODcxZTRjYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMzE4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDMxOFQxNjI2MzZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kNTQ4MjdlY2RkMzdlYzI1YTMwYTMyNGVmMzM3NDIxMGNmODQ4MTYzZTYxOTY5MGM5NGE5ZjYwNWEwNGNkOWZmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.MNLjVhQ5zZJIKVW6RfIoaDy7OqncfIs2w8jjoGXcxm4" alt="ERD 명세서">
</details>

<details>
  <summary>테이블 명세서</summary>
  테이블 구조 및 상세 내용을 정리합니다.
</details>

<details>
  <summary>API 명세서</summary>
---

### 사용자 API
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
회원가입 | POST | /api/users/signup | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 |{ "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "role": "ROLE_MASTER""hub_id":{id} } | 회원가입내역
로그인 | POST | /api/users/login | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 |{ "username": "test0311", "password": "Test0311@" } | jwt
로그아웃 | POST | /api/users/logout | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | "로그아웃 완료 내용"
회원정보 수정 | PATCH | /api/users/{id} | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 |{ "username": "test0311", "name": "tester", "slack_id": "" } | "수정 완료 내용"
회원 탈퇴 | DELETE | /api/users/resign/{id} | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 |{ "slack_id": "" } | "회원 탈퇴 내용"
회원정보 조회 | GET | /api/users/{id} | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | jwt |{ "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "createdAt": "" }
회원정보 정렬 조회 | GET | /api/users?page=1&size=1&sortBy=createAt&isAsc=true | 마스터관리자 | 없음 | 조회된 회원 정보 목록

### 배송담당자 API
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
배송담당자 지정 | POST | /api/deliverys/{delivery_id} | 허브관리자, 배송담당자 |{ "delivery_id":"", "user_id":"" } |{ "is_working": "0", "user_id": "배송담당자 ID", "product_name": "상품명", "hub_id":"" }
배송담당자 조회 | GET | /api/deliverys/{user_id} | 허브관리자,업체관리자,배송담당자 |{ "user_id":""} | json { "hub_id"=,"managers_type"=,"sequence":"","is_working": }
배송담당자 상태 수정 | PATCH | /api/deliverys/{delivery_id} | 허브관리자,업체관리자,배송담당자 |{"is_working": "1", "user_id":"", } |{"is_working": "0", "sequence":"",}
배송담당자 전체조회 | GET | /api/deliverys/page=1&size=8&sortBy=createAt&isAsc=true | 허브관리자,업체관리자,배송담당자 | json { "hub_id"=,"managers_type"=,"sequence":"","is_working": } | json { "hub_id"=,"managers_type"=,"sequence":"","is_working": }
배송담당자 삭제 | DELETE | /api/deliverys/{hub_id}/{user_id} | 허브관리자,업체담당자, |{"hub_id":" ", "user_id":" ", } | 삭제 내용


### 슬랙 API
기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
슬랙 등록 | POST | /api/slacks | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 | {"user-id": "1","receive-id": "receive-id","order-id": "order-id","message": "test1","delivery-time": "2025-06-03T01:06:44"} | 작성된 슬랙메시지 번호
슬랙 검색 | GET | /api/slacks/search?query={query}&page={page}&size={size}&sort={sort}&orderby={orderby} | 마스터관리자 | {"query": "검색키워드", "page": "0", "size": "10", "sort": "CREATED", "orderby": "DESC" } | 슬랙메시지 검색 리스트
슬랙 조회 | GET | /api/slacks/page={page}&size={size}&sort={sort}&orderby={orderby} | 마스터관리자 | {"page": "0", "size": "10", "sort": "CREATED", "orderby": "DESC" } | 슬랙(단건) 조회
슬랙 삭제 | DELETE | /api/slacks/{id} | 마스터관리자 | { "id": "slack-id" } | 삭제된 슬랙메시지 번호
슬랙 상태 변경 | PUT | /api/slacks/status | 마스터관리자 | { "send_status": "발송완료" } | 수정된 슬랙메시지 정보

### 허브 API
기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
허브 등록 | POST | /api/hubs | 마스터관리자 | {“hub_name”:“화성시 센터“,”address”:“경기도 화성시 21”,“latitude”:“37.0895”,“longitude”:“37.9102”} | 작성된 허브 정보
허브 단 건 조회 | GET | /api/hubs | 마스터관리자,허브관리자, 업체담당자, 배송담당자 | {"hub_id": 1} | 허브 단 건 내용
허브 수정 | PATCH | /api/hubs/{id} | 마스터관리자 | {“hub_name”:“화성물류 센터“} | 수정된 허브 내용
허브 전체 조회 | GET | /api/hubs/search | 마스터관리자,허브관리자, 업체담당자, 배송담당자 | {“searchText”:“화성”,“sort”:“createdAt,updatedAt”,“page”:1,“size”:10} | 허브 리스트
허브 삭제 | DELETE | /api/hubs/{id} | 마스터관리자 | {"hub_id": 1} | 허브 삭제 결과

### 이동정보 API
기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
이동정보 생성 | POST | /api/routes | 마스터관리자 | {“depart_id”:2,“taken_time”:600000,“distance”:10} | 작성된 이동정보 내용
이동정보 단 건 조회 | GET | /api/routes/{id} | 마스터관리자, 업체중앙담당자, 배송팀장 | {“location_id”:3} | 수령인 이동정보 내용
이동정보 수정 | PATCH | /api/routes/{id} | 마스터관리자, 업체중앙담당자 | {“taken_time”:900000} | 수정된 이동정보 내용
이동정보 삭제 | DELETE | /api/routes/{id} | 마스터관리자 | {} | 이동정보 삭제 결과
이동정보 전체 조회 | GET | /api/routes/search | 마스터관리자, 업체중앙담당자, 배송팀장 | {“depart_id”:2,“page”:1,“size”:10} | 이동정보 전체 내용


### 주문 API
기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
주문 등록 | POST | /api/orders | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“requester_company_id”:2,“receiver_company_id”:5,“product_id”:88,“quantity”:100,“request_notes”:“긴급“} | 작성된 주문 정보
주문 단 건 조회 | GET | /api/orders/{id} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {"order_id":2} | 주문 단 건 정보
주문 수정 | PATCH | /api/orders/{id} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“quantity”:10} | 수정된 주문 내용
주문 삭제 | DELETE | /api/orders/{id} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {"order_id":2} | 주문 삭제 결과
주문 전체 조회(검색) | GET | /api/orders | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“requester_company_id”:요청업체ID,“receiver_company_id”:수령업체ID,"product_id":상품ID} | 주문 전체 정보

### 배송 API
기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
배송 등록 | POST |   | 마스터관리자 | {"order_id”:주문ID,”depart_hub_id”:목적지허브ID,“arrive_hub_id”:도착허브ID,"delivery_address":배송지,"recipient_name":수령인이름,"recipient_slack_id":전화번호} | 작성된 배송 정보
배송 단건 조회 | GET | /api/deliveries/{id} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {} | 배송 리스트
배송 전체 조회(검색) | GET | /api/deliveries?deliveryStatus=&page=1&size=8&sortBy=createAt&isAsc=true | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“delivery_status”:현재상태,“depart_hub_id”:출발허브ID,“arrive_hub_id”:목적지허브ID,“delivery_address”:배송지주소,“recipient_name”:수령인ID,“recipient_slack_id”:전화번호,“company_delivery_manager”:업체배송담당자ID,“order_id”:주문ID} | 배송 상세 정보
배송 수정 | PATCH | /api/deliveries/{deliveryId} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {”recipient_slack_id”:전화번호,”recipient_name”:수령인이름,“company_delivery_manager”:업체배송담당자} | 수정된 배송 정보
배송 삭제 | DELETE | /api/deliveries/{deliveryId} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {} | 배송 삭제 결과
배송 상태 변경 | PATCH | /api/deliveries/{deliveryId}/status | 마스터관리자, 허브관리자, 배송팀장 | {“delivery_status”:현재상태} |  

### 배송 경로 API
기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
배송 경로 조회(검색) | GET | /api/delivery-routes/{deliveryId}?page=1&size=8&sortBy=createAt&isAsc=true | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“delivery-status”: 현재상태,“delivery-manager”: 배송담당자ID} | 배송 경로 관련 경로 리스트
배송 경로 상세 | GET | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {} | 배송 경로 상세 내용
배송 경로 생성 | POST |   | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“deliveryStatus”:“배송시작“,”arrivalDate”:“2023-03-10”,“desc”:“설명“} | 작성된 배송 경로 내용
배송 경로 수정 | PATCH | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“actual_distance_km”: 실제거리,“actual_duration_min”: 실제소요시간,“delivery-manager”: 배송담당자 ID} | 수정된 배송 경로 정보
배송 경로 삭제 | DELETE | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {} | 배송 경로 삭제 결과
배송 경로 상태 변경 | PATCH | /api/delivery-routes/{deliveryRouteId}/status | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | {“delivery_status”: 현재상태} |  

### AI API
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
AI 등록 | POST | /api/ai | 배송담당자 | { "order-id": "order-id","depart-id":"출발허브 ID","transitPoint":"경유지","arrive-id":"도착허브 ID","delivery_status":"배송시작","delivery_address":"배송주소","recipient-id": "수령인 ID","recipient_slack_id":"수령인 slack ID","company_delivery_manager":"배송 담당자","product-name": "소고기 3kg","product-quantity": "수량","request-notes": "요청사항" } | 작성된 AI ID
AI 저장 | POST | /api/ai/save | 배송담당자 | {"ai-id": "ai-id"} | 저장된 AI ID


### 업체 API
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
업체등록 | POST | /api/companys | 마스터관리자, 허브관리자 |{ "company_name": "업체명", "company_type": "업체타입", "hub_id": "허브id", "company_adress": "업체주소" } | 작성된 업체 번호
업체 검색 | GET | /api/companys/search | 마스터관리자, 허브관리자, 배송담당자 |{ "query": "검색키워드", "page": "페이지번호", "size": "데이터수", "sortBy": "정렬기준", "isAsc": "정렬순서" } | 업체검색 리스트
업체 단건 조회 | GET | /api/companys/{companyId} | 마스터관리자, 허브관리자, 배송담당자 | {} | 업체(단건) 조회
업체 수정 | PATCH | /api/companys/{companyId} | 마스터관리자, 허브관리자 |{ "companyId": "업체id"company_type": "업체타입"... } | 수정된 업체 내용
업체 삭제 | DELETE | /api/companys/{companyId} | 마스터관리자, 허브관리자 | {} | {”status”: “200”,”data” : null}

### 상품 API
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
상품등록 | POST | /api/products | 마스터관리자, 허브관리자, 업체담당자 |{ "hub_id": "허브ID", "product_name": "상품명", "product_detail": "상품내용", "company_id": "업체ID" } | 작성된 상품 번호
상품 검색 | GET | /api/products/search | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 |{ "query": "검색키워드", "page": "페이지번호", "size": "데이터수", "sortBy": "정렬기준", "isAsc": "정렬순서" } | 상품검색 리스트
상품 단건 조회 | GET | /api/products/{productId} | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 | {} | 상품(단건) 조회
상품 수정 | PATCH | /api/products/{productId} | 마스터관리자, 허브관리자, 업체담당자 |{ "productId": "상품ID","product_name": "상품명", ... } | 수정된 상품 내용
상품 삭제 | DELETE | /api/products/{productId} | 마스터관리자, 허브관리자 | {} | {”status”: “200”,”data” : null}

### 재고 API
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
재고 등록 | POST | /api/stocks | 마스터관리자, 허브관리자, 업체담당자 |{ "product_id": 3, "quantity": 100 } | 작성된 재고 내용
재고 조회 | GET | /api/stocks/{stokId} | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 |{ "product_id": 3 } | 재고 단 건 내용
재고 수정 | PUT | /api/stocks/{stokId} | 마스터관리자, 허브관리자, 업체담당자 |{ "quantity": 50 } | 수정된 재고 내용
재고 삭제 | DELETE | /api/stocks/{stokId} | 마스터관리자, 허브관리자 | {} | {”status”: “200”,”data” : null}
재고 전체 조회 | GET | /api/stocks | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 | {} | 재고 전체 내용
</details>

<details>
  <summary>인프라 설계서</summary>
<h3>초안</h3>
<img src="https://private-user-images.githubusercontent.com/64643668/424005066-a008b41b-db9d-405f-99cc-d575059e5a9c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzMTUxNjQsIm5iZiI6MTc0MjMxNDg2NCwicGF0aCI6Ii82NDY0MzY2OC80MjQwMDUwNjYtYTAwOGI0MWItZGI5ZC00MDVmLTk5Y2MtZDU3NTA1OWU1YTljLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE4VDE2MjEwNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU4ZDRmOWQ2NmM3MDQyOGM4Y2YyNjIzNTRkODViODE3NzJkMTAzMmU0NmY3ZmMwODI4ZTNmYjE5MzE1ZjFmZmUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.-CJoT9zi1mjrF1JHPkbh6uAqyxCrtlJXUktE7F1SZ_0" alt="인프라 설계서 초안">
<h3>리팩토링</h3>
<img src="https://private-user-images.githubusercontent.com/64643668/424270833-bc400c0e-9dfb-49ef-83db-98f947b2574c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzNTI0NTUsIm5iZiI6MTc0MjM1MjE1NSwicGF0aCI6Ii82NDY0MzY2OC80MjQyNzA4MzMtYmM0MDBjMGUtOWRmYi00OWVmLTgzZGItOThmOTQ3YjI1NzRjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE5VDAyNDIzNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTUyZWM5MTNjMzI4MGIyN2IzZTRmYTM2ZDgzNGE4M2ExMzYyNjFlMzYxMDUwNjEzNDIwY2IwMDk0NDI0ZmIzZWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ODWvV51q-f_EI2TOTbZIazspie7UuVNelIAx3ADSHSE" alt="인프라 설계서 리팩토링">

</details>

<details>
  <summary>컨벤션</summary>
 <html>
<body>
<h2>GIT 컨벤션</h2>

<h3>Commit 작성</h3>
<p>[feat #3] 간단한 설명</p>
<pre><code>
1. release : 배포용 (main)
2. develop: develop 브랜치 (개발)
3. feature: 기능 개발 브랜치 (feat/도메인명-기능) 
</code></pre>
1. release : 배포용 (main)
2. develop: develop 브랜치 (개발)
3. feature: 기능 개발 브랜치 (feat/도메인명-기능) 

구분 | JAVA
-- | --
PascalCase | 클래스,Exception
camelCase | 변수,함수,메소드
UPPER_CASE | 상수변수

<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: var(--base-size-24) 0; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; background-color: var(--borderColor-default, var(--color-border-default)); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="markdown-heading" style="box-sizing: border-box; position: relative; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 class="heading-element" style="box-sizing: border-box; margin-top: var(--base-size-24); margin-bottom: var(--base-size-16); font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted));">ERD &amp; 데이터베이스</h2><a id="user-content-erd--데이터베이스" class="anchor" aria-label="Permalink: ERD &amp; 데이터베이스" href="https://github.com/five-io/logistics/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98#erd--%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: underline; float: left; padding-right: var(--base-size-4); margin: auto; line-height: 1; position: absolute; top: 19.0483px; left: -28px; display: flex; width: 28px; height: 28px; border-radius: var(--borderRadius-medium); opacity: 0; justify-content: center; align-items: center; transform: translateY(calc(-50% - 0.3rem)); text-underline-offset: 0.2rem;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: var(--base-size-16); color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Spring Boot Entity 생성 시 @Table(name = "명명된 테이블명") @Column(name = "명명된 칼럼명") @Table(name = "명명된 테이블명") @Column(name = "명명된 칼럼명") 반드시 설정</p><!--EndFragment-->
</body>
</html>

</details>

<details>
  <summary>Flow Chart</summary>
<h3>통합 Flow Chart</h3>
  <img src="https://private-user-images.githubusercontent.com/64643668/424325546-14516ea0-d65f-4a80-b852-20ecfb0e6daa.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzNjUwODUsIm5iZiI6MTc0MjM2NDc4NSwicGF0aCI6Ii82NDY0MzY2OC80MjQzMjU1NDYtMTQ1MTZlYTAtZDY1Zi00YTgwLWI4NTItMjBlY2ZiMGU2ZGFhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE5VDA2MTMwNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTczZDUzNWY1ZDc1MWE1YjcyZjUxYTg4YTU1MmM2YWQ3MDZkNjU5ZTZmYTBlNGEwMDk5OTc2ZTlmNjRiMmJkYTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.vfHmrM7EZNUa0I1ZydtH5LPhSD5QgdCg6q501ZlR2gQ" alt="Flow Chart">
<h3>업체, 배송담당자, 주문 Flow Chart</h3>
  <img src="https://private-user-images.githubusercontent.com/64643668/423756791-2823eb87-3125-4181-b401-ab4c36d13a63.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzMTU0MDYsIm5iZiI6MTc0MjMxNTEwNiwicGF0aCI6Ii82NDY0MzY2OC80MjM3NTY3OTEtMjgyM2ViODctMzEyNS00MTgxLWI0MDEtYWI0YzM2ZDEzYTYzLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE4VDE2MjUwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWI2NWNhZmQxMjEwM2NiZjk0YmM0ZDBmNjk2ZDA3NGY5YTVlZDg3NDg2NTRkZDliODNlZGFkNzRmN2QyZWIwNzQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.-8YN74zVq8i5jkyJmKxUjWqmOGwb713khJ9j_MWGi-g" alt="Flow Chart">
<h3>AI, Slack Flow Chart</h3>
 <img src="https://private-user-images.githubusercontent.com/64643668/424320511-8274571f-3787-48fe-b3f0-e9f316857144.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDIzNjUyMDAsIm5iZiI6MTc0MjM2NDkwMCwicGF0aCI6Ii82NDY0MzY2OC80MjQzMjA1MTEtODI3NDU3MWYtMzc4Ny00OGZlLWIzZjAtZTlmMzE2ODU3MTQ0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzE5VDA2MTUwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTA5ODdiZjY1NjgwMzllZmFlYWQ5ZGY2NWYzYmQ5N2FkMmM2OTdiZDZkMjNlZGYyMjdhNTgwYjY4ZDU3M2M3ZjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.v_4Bj1xvdimD_IazyikN41LLz-oF2LpMR6Dd6ntehCI" alt="Flow Chart">


</details>

