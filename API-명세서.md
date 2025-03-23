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
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
슬랙 등록 | POST | /api/slacks | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 | {  "order-id": "12345678-9e53-48c4-bbc7-2425ec691888",  "depart-hub-name":"수원 허브",  "transit-point":"천안 허브",  "arrive-hub-name":"대전 허브",  "delivery-address":"대전광역시 중구",  "recipient-name": "문고은",  "recipient-slack-id":"01012345678",  "company-delivery-manager":"김민경",  "product-name": "랍스터 3kg",  "product-quantity": 3,  "request-notes": "긴급! 빠른배송 부탁드립니다."} | 작성된 슬랙메시지 번호
슬랙 조회 | GET | /api/slacks/page={page}&size={size}&sort={sort}&orderby={orderby} | 마스터관리자 | {"page": "0", "size": "10", "sort": "CREATED", "orderby": "DESC" } | 슬랙(단건) 조회
슬랙 검색 | GET | /api/slacks/search?query={query}&page={page}&size={size}&sort={sort}&orderby={orderby} | 마스터관리자 | {"page": "0", "size": "10", "sort": "CREATED", "orderby": "DESC" "transit-point": "천안 허브","company-delivery-manager": "김민경"} | 슬랙메시지 검색 리스트
슬랙 상태 변경 | PUT | /api/slacks/status | 마스터관리자 | {   "order-id": "12345678-9e53-48c4-bbc7-2425ec691710",  "send-status": "SEND_FAILURE} | 수정된 슬랙메시지 정보
슬랙 삭제 | DELETE | /api/slacks/{id} | 마스터관리자 |   | 삭제된 슬랙메시지 번호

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