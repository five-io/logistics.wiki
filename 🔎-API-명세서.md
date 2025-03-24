# 사용자 API


| 기능 | Method | URL | 접근권한 | Request | Response  |
|--|--|--|--|--|---|
| 회원가입       | POST   | /api/users/signUp        | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체관리자     | `{` <br/>`"username": "test0311",` <br/>`"password": "Test0311@", `<br/>`"name": "tester", `<br/>`"slackId": "123445", `<br/>`"role": "ROLE_MASTER", `<br/>`"hubId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"`<br/>`}` | `"회원가입 완료"` |
| 로그인        | POST   | /api/users/signIn           | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체관리자     | `{`<br/>` "username": "test4", `<br/>`"password": "Abcd1234@" `<br/>`}` | `jwt`     |
| 로그아웃      | POST   | /api/users/logout          | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체관리자     | 없음                                                                                                                                                                                                                   | `"로그아웃 완료"` |
| 회원정보 수정  | PATCH  | /api/users/{user_id}       | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체관리자     | `json`<br/>`{`<br/>` "username": "test0311", `<br/>`"password": "", `<br/>`"slackId": "", `<br/>`"hubId": "" `<br/>`}`                                                                                                          | `"수정 완료"` |
| 회원 탈퇴     | DELETE | /api/users/resign/{user_id}       | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체관리자     | `json`<br/>`{ `<br/>`"slackId": "" `<br/>`}`                                                                                                                                                                                | `"회원 탈퇴 완료"` |
| 회원정보 조회  | GET    | /api/users/{user_id}       | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체관리자     | `jwt`                                                                                                                                                                                                                | `{ `<br/>`"username": "test4", `<br/>`"userId": 1, `<br/>`"slackId": "010-4234-5678", `<br/>`"hubId": "d0913844-3fe3-4527-bde1-c4d588b946f4", `<br/>`"role": "ROLE_DELIVERY_MANAGER", `<br/>`"createDate": "2025-03-24T11:34:43.432353" `<br/>`}` |
| 회원정보 정렬 조회  | GET    | /api/users?page=1<br>&size=1<br>&sortBy=createAt<br>&isAsc=true            | 마스터관리자                                         | 없음                                                                                                                                                                                                                   | 조회된 회원 정보 목록 |

---

<h1>배송담당자 API</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
배송담당자 지정 | POST | /api/users/delivery-managers | 허브관리자, <br/>배송담당자 | {<br/>"managersType":"Hub" <br/>} | json {<br/>"is_working": "0",  <br/>"user_id": "배송담당자 ID", <br/>"sequence":"",<br/>"is_working": },<br/>"hub_id":""}
배송담당자 조회 | GET | /api/users/delivery-managers | 허브관리자,<br/>업체관리자,<br/>배송담당자 | jwt | json {  <br/>"hubId": "d0913844-3fe3-4527-bde1-c4d588b946f4",  <br/>"sequence": null,  <br/>"isWorking": false,  <br/>"managerType": "Company"<br/>}
배송담당자 수정 | PATCH | /api/users/delivery-managers | 허브관리자,<br/>업체관리자,<br/>배송담당자 | {<br/>"managersType":"Hub" <br/>} | 수정된내용
배송담당자 전체조회 | GET | /api/users/page=1<br/>&size=8<br/>&sortBy=createAt<br/>&isAsc=true | 허브관리자,<br/>업체관리자,<br/>배송담당자 | { <br/>"hub_id"=,"managers_<br/>type"=,"sequence":"",<br/>"is_working": <br/>} | json { <br/>"hub_id"=,<br/>"managers_type"=,<br/>"sequence":"",<br/>"is_working": <br/>}
배송담당자 삭제 | DELETE | /api/users/delivery-managers | 허브관리자,<br/>업체담당자 | {<br/>"hub_id":" ", <br/>"user_id":" ", <br/>} | 삭제 내용

<h1>슬랙 API</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
슬랙 등록 | POST | /api/slacks | 마스터관리자, <br/>허브관리자, <br/>배송담당자, <br/>업체담당자 | {  <br/>"order-id": "12345678-9e53-48c4-bbc7-2425ec691888",  <br/>"depart-hub-name":"수원 허브",  <br/>"transit-point":"천안 허브",  <br/>"arrive-hub-name":"대전 허브",  <br/>"delivery-address":"대전광역시 중구",  <br/>"recipient-name": "문고은",  <br/>"recipient-slack-id":"01012345678",  <br/>"company-delivery-manager":"김민경",  <br/>"product-name": "랍스터 3kg",  <br/>"product-quantity": 3,  <br/>"request-notes": "긴급! 빠른배송 부탁드립니다."<br/>} | 작성된 슬랙메시지 번호
슬랙 조회 | GET | /api/slacks/page={page}<br/>&size={size}<br/>&sort={sort}<br/>&orderby={orderby} | 마스터관리자 | {<br/>"page": "0", <br/>"size": "10", <br/>"sort": "CREATED", <br/>"orderby": "DESC" <br/>} | 슬랙(단건) 조회
슬랙 검색 | GET | /api/slacks/search?<br/>query={query}<br/>&page={page}<br/>&size={size}<br/>&sort={sort}<br/>&orderby={orderby} | 마스터관리자 | {<br/>"page": "0",<br/> "size": "10", <br/>"sort": "CREATED", <br/>"orderby": "DESC" <br/>"transit-point": "천안 허브",<br/>"company-delivery-manager": "김민경"<br/>} | 슬랙메시지 검색 리스트
슬랙 상태 변경 | PUT | /api/slacks/status | 마스터관리자 | {  <br/> "order-id": "12345678-9e53-48c4-bbc7-2425ec691710",  <br/>"send-status": "SEND_FAILURE<br/>} | 수정된 슬랙메시지 정보
슬랙 삭제 | DELETE | /api/slacks/{id} | 마스터관리자 |   | 삭제된 슬랙메시지 번호


<h1>허브 API</h1>

기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
허브 등록 | POST | /api/hubs | 마스터관리자 | {<br/>"hub_name":"화성시 센터",<br/>"address":"경기도 화성시 21",<br/>"latitude”:"37.0895",<br/>"longitude":"37.9102"<br/>} | 작성된 허브 정보
허브 단 건 조회 | GET | /api/hubs | 마스터관리자,<br/>허브관리자, <br/>업체담당자, <br/>배송담당자 | {<br/>"hub_id": 1<br/>} | 허브 단 건 내용
허브 수정 | PATCH | /api/hubs/{id} | 마스터관리자 | {<br/>“hub_name”:“화성물류 센터“<br/>} | 수정된 허브 내용
허브 전체 조회 | GET | /api/hubs/search | 마스터관리자,<br/>허브관리자, <br/>업체담당자, <br/>배송담당자 | {<br/>“searchText”:“화성”,<br/>“sort”:“createdAt,updatedAt”,<br/>“page”:1,<br/>“size”:10<br/>} | 허브 리스트
허브 삭제 | DELETE | /api/hubs/{id} | 마스터관리자 | {<br/>"hub_id": 1<br/>} | 허브 삭제 결과

<h1>이동정보관리 API</h1>

기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
이동정보 생성 | POST | /api/routes | 마스터관리자 | {<br/>“depart_id”:2,<br/>“taken_time”:600000,<br/>“distance”:10<br/>} | 작성된 이동정보 내용
이동정보 단 건 조회 | GET | /api/routes/{id} | 마스터관리자, <br/>업체중앙담당자, <br/>배송팀장 | {<br/>“location_id”:3<br/>} | 수령인 이동정보 내용
이동정보 수정 | PATCH | /api/routes/{id} | 마스터관리자, <br/>업체중앙담당자 | {<br/>“taken_time”:900000<br/>} | 수정된 이동정보 내용
이동정보 삭제 | DELETE | /api/routes/{id} | 마스터관리자 | {} | 이동정보 삭제 결과
이동정보 전체 조회 | GET | /api/routes/search | 마스터관리자, <br/>업체중앙담당자, <br/>배송팀장 | {<br/>“depart_id”:2,<br/>“page”:1,<br/>“size”:10<br/>} | 이동정보 전체 내용

<h1>주문 API</h1>

기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
주문 등록 | POST | /api/orders | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {  <br/>"receiver-company-id": "수령 업체 ID",  <br/>"product-id": "상품 ID",  <br/>"quantity": 개수,  <br/>"request-notes": "요청 사항",  <br/>"recipient-name": "수령인 이름",  <br/>"recipient-slack-id": "수령인 슬랙 ID"<br/>} | {<br/>"orderId": "생성된 주문 ID"<br/>}
주문 단 건 조회 | GET | /api/orders/{id} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | id": “주문ID” | {<br/>"order-id": "주문 ID",  <br/>"requester-company-id": "공급 업체 ID",  <br/>"receiver-company-id": "수령 업체 ID",  <br/>"product-id": "상품 ID",  <br/>"quantity": 개수,  <br/>"request-notes": "요청 사항"<br/>}
주문 수정 | PATCH | /api/orders/{id} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {  <br/>"quantity": 개수,  <br/>"request-notes": "요청사항"<br>} | {<br/>"order-id": "주문 ID",  <br/>"requester-company-id": "공급 업체 ID",  <br/>"receiver-company-id": "수령 업체 ID",  <br/>"product-id": "상품 ID",  <br/>"quantity": 개수,  <br/>"request-notes": "요청 사항"<br/>}
주문 삭제 | DELETE | /api/orders/{id} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | "id": “주문ID” |  
주문 전체 조회(검색) | GET | /api/orders?<br/>page=1&size=10<br/>&sortBy=createdAt<br/>&isAsc=true | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {  <br/>"requester-company-id": "공급 업체 ID",  <br/>"receiver-company-id": "수령 업체 ID",  <br/>"product-id": "상품 ID"<br/>} | {<br/>"content": [    <br/>{      <br/>"order-id": "주문 ID",      <br/>"requester-company-id": "공급 업체 ID",      <br/>"receiver-company-id": "수령 업체 ID",      <br/>"product-id": "상품 ID",      <br/>"quantity": 개수,      <br/>"request-notes": "요청 사항"    <br/>}  <br/>],<br/>  ...<br/>}
주문 취소 | DELETE | /api/orders/{id}/cancel | 마스터관리자, 허브관리자 | "id": “주문ID” |  

<h1>배송 API</h1>

기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
배송 생성 | POST | /api/deliveries | 마스터관리자 | {  <br/>"order-id": "주문ID",  <br/>"depart-hub-id": "출발허브ID",  <br/>"arrive-hub-id": "도착허브ID",  <br/>"delivery-address": "배송지",  <br/>"recipient-name": "수령인이름",  <br/>"recipient-slack-id": "수령인슬랙ID",  <br/>"quantity": 개수,  <br/>"request-notes": "요청사항",  <br/>"product-name": "상품명"<br/>} |  
배송 단건 조회 | GET | /api/deliveries/{id} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | "id": “배송ID” | {<br/>"deliveryId": "배송ID",  <br/>"orderId": "주문ID",  <br/>"deliveryStatus": "배송상태",  <br/>"departHubId": "출발허브ID",  <br/>"arriveHubId": "도착허브ID",  <br/>"deliveryAddress": "배송지",  <br/>"companyDeliveryManagerId": "업체배송담당자ID",  <br/>"recipient": "수령인"<br/>}
배송 전체 조회(검색) | GET | /api/deliveries?<br/>page=1&size=10<br/>&sortBy=createdAt<br/>&isAsc=true | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {  <br/>“delivery-status”: "배송상태",  <br/>“depart-hub-id”: "출발허브ID",  <br/>“arrive-hub-id”: "목적지허브ID",  <br/>“delivery-address”: 배송지주소,  <br/>“recipient-name”: "수령인이름",  <br/>“recipient-slack-id”: "수령인슬랙ID",  <br/>“company-delivery-manager”: "업체배송담당자ID",  <br/>“order-id”: "주문ID"<br/>} | {<br/>  ...  <br/>"content": [   <br/> {      <br/>"deliveryId": "배송ID",      <br/>"orderId": "주문ID",      <br/>"deliveryStatus": "배송상태",      <br/>"departHubId": "출발허브ID",      <br/>"arriveHubId": "도착허브ID",      <br/>"deliveryAddress": "배송지",      <br/>"companyDeliveryManagerId": "업체배송담당자ID",      <br/>"recipient": "수령인"    <br/>}  ],<br/>  ...<br/>}
배송 삭제 | DELETE | /api/deliveries/{id} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | "id": “배송ID” |  
배송 상태 변경 | PATCH | /api/deliveries/{id}/status?<br/>deliveryStatus= | 마스터관리자,<br/> 허브관리자,<br/> 배송팀장 | "id": “배송ID”“delivery_status”:배송상태 |  
배송 상태 조회 | GET | /api/deliveries/{id}/status | 마스터관리자, <br/>허브관리자, <br/>배송팀장 | "id": “배송ID” | 배송상태
배송 취소 | DELETE | /api/deliveries/{id}/cancel | 마스터관리자, <br/>허브관리자 | "id": “배송ID”<br/>”user-id”: “사용자ID” |  

<h1>배송 경로 API</h1>

기능 | Method | URL | 접근권한 | request | response
-- | -- | -- | -- | -- | --
배송 경로 조회(검색) | GET | /api/delivery-routes/{deliveryId}?<br/>page=1<br/>&size=8<br/>&sortBy=createAt<br/>&isAsc=true | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {<br/>“delivery-status”: 현재상태,<br/>“delivery-manager”: 배송담당자ID<br/>} | 배송 경로 관련 경로 리스트
배송 경로 상세 | GET | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {} | 배송 경로 상세 내용
배송 경로 생성 | POST | /api/delivery-routes | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {<br/>“deliveryResoponseDto”:“배송정보“,<br/>”deliveryManager”:“11”,<br/>“routeResponseDto”:“허브이동정보경로“<br/>} | 작성된 배송 경로 내용
배송 경로 수정 | PATCH | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {<br/>“actual_distance_km”: 실제거리,<br/>“actual_duration_min”: 실제소요시간,<br/>“delivery-manager”: 배송담당자 ID<br/>} | 수정된 배송 경로 정보
배송 경로 삭제 | DELETE | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {} | 배송 경로 삭제 결과
배송 경로 상태 변경 | PUT | /api/delivery-routes/ | 마스터관리자, <br/>허브관리자, <br/>업체중앙담당자, <br/>배송팀장 | {<br/>“deliveryId": "1d2edfdssdfd",<br/>"arrivedHubId":"sdfhubId"<br/>} |  

<h1>AI API</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
AI 등록 | POST | /api/ais | 배송담당자 | { <br/>"order-id": "order-id",<br/>"depart-id":"출발허브 ID",<br/>"transitPoint":"경유지",<br/>"arrive-id":"도착허브 ID",<br/>"delivery_status":"배송시작",<br/>"delivery_address":"배송주소",<br/>"recipient-id": "수령인 ID",<br/>"recipient_slack_id":"수령인 slack ID",<br/>"company_delivery_manager":"배송 담당자",<br/>"product-name": "소고기 3kg",<br/>"product-quantity": "수량",<br/>"request-notes": "요청사항" <br/>} | 생성된 AI 메세지와 AI ID


<h1>업체 API</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
업체등록 | POST | /api/companys | 마스터관리자,<br/> 허브관리자 | {<br/> "company_name": "업체명",<br/> "company_type": "업체타입",<br/> "hub_id": "허브id", <br/>"company_adress": "업체주소"<br/> } | 작성된 업체 정보
업체 검색 | GET | /api/companys/search | 마스터관리자,<br/> 허브관리자,<br/> 배송담당자 |{<br/> "query": "검색키워드",<br/> "page": "페이지번호",<br/> "size": "데이터수",<br/> "sortBy": "정렬기준",<br/> "isAsc": "정렬순서"<br/> } | 업체검색 리스트
업체 단건 조회 | GET | /api/companys/{companyId} | 마스터관리자,<br/> 허브관리자,<br/> 배송담당자 |   | 업체(단건) 조회
업체 수정 | PATCH | /api/companys/{companyId} | 마스터관리자,<br/> 허브관리자 | {<br/> "companyId": "업체id",<br/>company_type": "업체타입"<br/> } | 수정된 업체 내용
업체 삭제 | DELETE | /api/companys/{companyId} | 마스터관리자,<br/> 허브관리자 |   |
주문상품업체조회 | GET | /api/companys/{companyId}/products | 마스터관리자,<br/> 허브관리자,<br/> 업체담당자 |   | {<br/>”arriveHubId”: “허브ID”,<br/>"deliveryAddress": "배송주소"<br/>}
상품ID조회 | GET | /api/companys/{companyId}/products/hub-id | 마스터관리자,<br/> 허브관리자,<br/> 업체담당자 |   | “hubID”

<h1>상품 API</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
상품등록 | POST | /api/products | 마스터관리자,<br/> 허브관리자,<br/> 업체담당자 | { <br/>"hub_id": "허브ID",<br/> "product_name": "상품명",<br/> "product_detail": "상품내용",<br/> "company_id": "업체ID" "product_price": 3000 <br/>} | 작성된 상품 정보
상품 검색 | GET | /api/products/search | 마스터관리자,<br/> 허브관리자,<br/> 배송담당자,<br/> 업체담당자 | {<br/> "query": "검색키워드",<br/> "page": "페이지번호",<br/> "size": "데이터수",<br/> "sortBy": "정렬기준",<br/> "isAsc": "정렬순서"<br/> } | 상품검색 리스트
상품 단건 조회 | GET | /api/products/{productId} | 마스터관리자,<br/> 허브관리자,<br/> 배송담당자,<br/> 업체담당자 |   | 상품(단건) 조회
상품 수정 | PATCH | /api/products/{productId} | 마스터관리자,<br/> 허브관리자,<br/> 업체담당자 | {<br/> "productId": "상품ID",<br/>"product_name": "상품명",<br/> } | 수정된 상품 내용
상품 삭제 | DELETE | /api/products/{productId} | 마스터관리자,<br/> 허브관리자 |   |
주문상품조회 및 재고변경 | get | /api/products/order?<br/>productId={상품id}<br/>&receiverCompanyId={업체id}<br/>&quantity=100 | 마스터관리자,<br/> 허브관리자,<br/> 업체담당자 |   | {<br/>"deliveryAddress": "배송주소",<br/>"requesterCompanyId": "상품업체ID",<br/> "departHubId": "출발허브ID",<br/>"arriveHubId": "도착허브ID","productName": "상품명",<br/>"productPrice": 3000,"productType": ON_SALE,<br/>"isOrderable": true<br/>}
주문취소시 재고 수량 롤백 | put | /api/products/{producId}/rollback?quantity=300 | 마스터관리자,<br/> 허브관리자,<br/> 업체담당자 |   |

<h1>재고 API</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
재고 등록 | POST | 상품등록과 합침 | 마스터관리자, 허브관리자, 업체담당자 |   |  
재고 조회 | GET | /api/stocks/{stokId} | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 | json { "product_id": 3 } | 재고 단 건 내용
재고 수정 | PUT | /api/stocks/{stokId} | 마스터관리자, 허브관리자, 업체담당자 | json { "quantity": 50 } | 수정된 재고 내용
재고 삭제 | DELETE | /api/stocks/{stokId} | 마스터관리자, 허브관리자 |   |  
재고 전체 조회 | GET | /api/stocks | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 |   | 재고 전체 내용

