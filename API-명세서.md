# 사용자 API
<html>
<body>
<!--StartFragment-->
기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
회원가입 | POST | /api/users/signup | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "role": "ROLE_CUSTOMER" } | 없음
회원정보 조회 | GET | /api/users | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | jwt | json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "createdAt": "" }
로그인 | POST | /api/users/login | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | json { "username": "test0311", "password": "Test0311@" } | jwt
로그아웃 | POST | /api/users/logout | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | "로그아웃 완료 내용"
회원정보 수정 | PATCH | /api/users/update | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | json { "username": "test0311", "name": "tester", "slack_id": "" } | "수정 완료 내용"
회원 탈퇴 | PATCH | /api/users/resign | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | json { "slack_id": "" } | "회원 탈퇴 내용"
회원정보 정렬 조회 | GET | /api/users?page=1&size=1&sortBy=createAt&isAsc=true | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | 조회된 회원 정보 목록

<!--EndFragment-->
</body>
</html>



| 기능               | Method | URL                               | 접근권한                                              | Request | Response |
|------------------|--------|-------------------------------------|-------------------------------------------------------|----------|----------|
| **회원가입**      | POST   | `/api/users/signup`| 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "role": "ROLE_CUSTOMER" } ``` | 없음 |
| **회원정보 조회**  | GET    | `/api/users`| 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | `jwt` | ```json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "createdAt": "" } ``` |
| **로그인**        | POST   | `/api/users/login` | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "password": "Test0311@" } ``` | `jwt` |
| **로그아웃**      | POST   | `/api/users/logout` | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | "로그아웃 완료 내용" |
| **회원정보 수정**  | PATCH  | `/api/users/update`| 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "name": "tester", "slack_id": "" } ``` | "수정 완료 내용" |
| **회원 탈퇴**     | PATCH  | `/api/users/resign`| 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "slack_id": "" } ``` | "회원 탈퇴 내용" |
| **회원정보 정렬 조회** | GET    | `/api/users?page=1&size=1&sortBy=createAt&isAsc=true` | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | 조회된 회원 정보 목록 |


# 배송담당자 API
## 허브배송 담당자
| 기능           | Method | URL                                     | 접근권한      | Request | Response |
|--------------|--------|----------------------------------------|------------|----------|----------|
| **배송상태 조회** | GET    | `/api/deliverys/status/{delivery_id}` | 허브관리자, 배송담당자 | ```json { "delivery_id": "" } ``` | ```json { "delivery_status": "현재상태", "estimated_distance_km": "예상거리", "estimated_distance_min": "예상소요시간", "actual_distance_km": "실제거리", "actual_distance_min": "실제소요시간", "delivery_manager": "배송담당자ID", "product_name": "상품명" } ``` |
| **허브배송시작** | POST   | `/api/deliverys/hub/start`            | 허브관리자 | ```json { "deliveryStatus": "현재상태", "depart_id": "출발허브ID", "arrive_id": "목적지허브ID", "delivery_manager": "배송담당자ID" } ``` | ```json { "deliveryStatus": "배송시작", "estimated_distance_km": "예상거리", "estimated_distance_min": "예상소요시간", "delivery_manager": "배송담당자ID", "product_name": "상품명" } ``` |
| **허브배송완료** | PATCH  | `/api/deliverys/hub/complete`        | 허브관리자 | ```json { "deliveryStatus": "배송완료", "depart_id": "출발허브ID", "arrive_id": "목적지허브ID", "delivery_manager": "배송담당자ID" } ``` | ```json { "deliveryStatus": "배송완료", "actual_distance_km": "실제거리", "actual_distance_min": "실제소요시간", "delivery_manager": "배송담당자ID", "product_name": "상품명" } ``` |
---
## 업체배송 담당자
| 기능           | Method | URL                                     | 접근권한      | Request | Response |
|--------------|--------|----------------------------------------|------------|----------|----------|
| **배송상태 조회** | GET    | `/api/deliverys/status/{delivery_id}` | 배송담당자, 업체관리자 | ```json { "delivery_id": "" } ``` | ```json { "delivery_status": "현재상태", "estimated_distance_km": "예상거리", "estimated_distance_min": "예상소요시간", "actual_distance_km": "실제거리", "actual_distance_min": "실제소요시간", "delivery_manager": "배송담당자ID", "product_name": "상품명" } ``` |
| **업체배송시작** | POST   | `/api/deliverys/company/start`        | 업체관리자 | ```json { "deliveryStatus": "현재상태", "hub_id": "허브ID", "company_id": "업체ID", "delivery_manager": "배송담당자ID" } ``` | ```json { "deliveryStatus": "배송시작", "estimated_distance_km": "예상거리", "estimated_distance_min": "예상소요시간", "delivery_manager": "배송담당자ID", "product_name": "상품명" } ``` |
| **업체배송완료** | PATCH  | `/api/deliverys/company/complete`     | 업체관리자 | ```json { "deliveryStatus": "배송완료", "hub_id": "허브ID", "company_id": "업체ID", "delivery_manager": "배송담당자ID" } ``` | ```json { "deliveryStatus": "배송완료", "actual_distance_km": "실제거리", "actual_distance_min": "실제소요시간", "delivery_manager": "배송담당자ID", "product_name": "상품명" } ``` |

# 슬랙 메시지 API
| 기능               | Method | URL                                           | 접근권한                                   | Request | Response |
|------------------|--------|----------------------------------------------|-----------------------------------------|----------|----------|
| **슬랙메시지 등록** | POST   | `/api/slack-messages`                      | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 | ```json { "slack_message_id": "슬랙 메시지 id" } ``` | 작성된 슬랙메시지 번호 |
| **슬랙메시지 검색** | GET    | `/api/slack-messages/search`               | 마스터관리자 | ```json { "query": "검색키워드", "page": "페이지번호", "size": "데이터수", "sortBy": "정렬기준", "isAsc": "정렬순서" } ``` | 슬랙메시지 검색 리스트 |
| **슬랙메시지 조회** | GET    | `/api/slack-messages/{slackMessageId}`     | 마스터관리자 | ```json { "slack_message_id": "슬랙 메시지 id" } ``` | 슬랙(단건) 조회 |
| **슬랙메시지 수정** | PATCH  | `/api/slack-messages/{slackMessageId}`     | 마스터관리자 | ```json { "slack_message_id": "슬랙 메시지 id" } ``` | 수정된 슬랙메시지 내용 |
| **슬랙메시지 삭제** | DELETE | `/api/slack-messages/{slackMessageId}`     | 마스터관리자 | ```json { "slack_message_id": "슬랙 메시지 id" } ``` | 삭제된 슬랙메시지 번호 |

# 허브 API
| 기능         | Method | URL                       | 접근권한                               | request                                                                                                                      | response         |
|--------------|--------|---------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------|------------------|
| 허브 등록     | POST   | /api/hubs/create          | 마스터관리자                             | `{“hub_name”:“화성시 센터“,”address”:“경기도 화성시 21”,“latitude”:“37.0895”,“longitude”:“37.9102”}`                           | 작성된 허브 정보 |
| 허브 단 건 조회 | GET    | /api/hubs/read           | 마스터관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                                                         | 허브 단 건 내용  |
| 허브 수정     | PATCH  | /api/hubs/update/{id}     | 마스터관리자, 업체중앙담당자           | `{“hub_name”:“화성물류 센터“}`                                                                                               | 수정된 허브 내용 |
| 허브 전체 조회 | GET    | /api/hubs/search         | 마스터관리자, 업체중앙담당자, 배송팀장 | `{“searchText”:“”,“sort”:“createdAt,updatedAt”,“page”:1,“size”:10}`                                                          | 허브 전체 정보   |

# 이동정보 API
| 기능            | Method | URL                           | 접근권한                               | request                                                                                              | response                |
|----------------|--------|-------------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------|-------------------------|
| 이동정보 생성    | POST   | /api/locations/create          | 마스터관리자                             | `{“depart_id”:2,“taken_time”:600000,“distance”:10}`                                                  | 작성된 이동정보 내용     |
| 이동정보 단 건 조회 | GET    | /api/locations/read            | 마스터관리자, 업체중앙담당자, 배송팀장 | `{“location_id”:3}`                                                                                  | 수령인 이동정보 내용     |
| 이동정보 수정    | PATCH  | /api/locations/update/{id}   | 마스터관리자, 업체중앙담당자           | `{“taken_time”:900000}`                                                                              | 수정된 이동정보 내용     |
| 이동정보 삭제    | DELETE | /api/locations/remove/{id}   | 마스터관리자                            | `{}`                                                                                                  | 이동정보 삭제 결과       |
| 이동정보 전체 조회 | GET    | /api/locations/search         | 마스터관리자, 업체중앙담당자, 배송팀장 | `{“depart_id”:2,“sort”:“createdAt,updatedAt,asc”,“page”:1,“size”:10}`                                 | 이동정보 전체 내용       |

# 주문 API
| 기능        | Method | URL                          | 접근권한                                           | request                                                                                 | response         |
|------------|--------|------------------------------|---------------------------------------------------|-----------------------------------------------------------------------------------------|------------------|
| 주문 등록    | POST   | /api/orders/create           | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{“requester_company_id”:2,“receiver_company_id”:5,“product_id”:88,“quantity”:100,“request_notes”:“긴급“}` | 작성된 주문 정보 |
| 주문 단 건 조회 | GET    | /api/orders/read/{id}        | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                   | 주문 단 건 정보  |
| 주문 수정    | PATCH  | /api/orders/update/{id}      | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{“quantity”:10}`                                                                      | 수정된 주문 내용 |
| 주문 삭제    | DELETE | /api/orders/delete/{id}      | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                   | 주문 삭제 결과   |
| 주문 전체 조회 | GET    | /api/orders/search           | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{“order_id”:22,“sort”:“createdAt,updatedAt,asc”,“page”:1,“size”:10}`                   | 주문 전체 정보   |

# 배송 API
| 기능        | Method | URL                                                                   | 접근권한                                           | request                                                                                                                                           | response         |
|------------|--------|-----------------------------------------------------------------------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| 배송 등록    | POST   | /api/deliveries/{orderId}                                             | 마스터관리자                                       | `{“deliveryAddress”:“서울시 송파구“,”recipientId”:3,“recipientSlackId”:“test”}`                                                                   | 작성된 배송 정보 |
| 배송 단건 조회 | GET    | /api/deliveries/{id}?page=1&size=8&sortBy=createAt&isAsc=true        | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                                                                              | 배송 리스트       |
| 배송 전체 조회 | GET    | /api/search/deliveries?deliveryStatus=&page=1&size=8&sortBy=createAt&isAsc=true | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                                                                              | 배송 상세 정보    |
| 배송 수정    | PATCH  | /api/deliveries/{deliveryId}                                         | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{“deliveryStatus”:“배송시작“,”recipientSlackId”:“test2”,“companyDeliveryManager”:“홍길동“,”companyDeliveryManagerSlackId”:“홍길동SlackId”}`       | 수정된 배송 정보 |
| 배송 삭제    | DELETE | /api/deliveries/{deliveryId}                                         | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                                                                              | 배송 삭제 결과   |

# 배송 경로 API
| 기능         | Method | URL                                                                                             | 접근권한                                           | request                                                                                             | response             |
|-------------|--------|-------------------------------------------------------------------------------------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------|----------------------|
| 배송 경로 조회  | GET    | /api/delivery-routes/{deliveryId}?page=1&size=8&sortBy=createAt&isAsc=true| 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}` | 배송 경로 관련 경로 리스트 |
| 배송 경로 상세  | GET    | /api/delivery-routes/{deliveryRouteId}| 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                                  | 배송 경로 상세 내용   |
| 배송 경로 생성  | POST   | /api/delivery-routes/{deliveryId}?page=1&size=8&sortBy=createAt&isAsc=true | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{“deliveryStatus”:“배송시작“,”arrivalDate”:“2023-03-10”,“desc”:“설명“}`| 작성된 배송 경로 내용 |
| 배송 경로 수정  | PATCH  | /api/delivery-routes/{deliveryRouteId} | 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{“deliveryStatus”:“배송시작“}` | 수정된 배송 경로 정보 |
| 배송 경로 삭제  | DELETE | /api/delivery-routes/{deliveryRouteId}| 마스터관리자, 허브관리자, 업체중앙담당자, 배송팀장 | `{}`                                                                                                  | 배송 경로 삭제 결과   |

# AI 연동 API
| 기능         | Method | URL                                      | 접근권한    | Request | Response |
|------------|--------|-----------------------------------------|-----------|----------|----------|
| **AI 연동 등록** | POST   | `/api/ai-interlocks`                   | 배송담당자 | ```json { "ai_interlock_id": "ai 연동 id" } ``` | 작성된 ai 연동 번호 |
| **AI 연동 수정** | PATCH  | `/api/ai-interlocks/{aiInterlockId}`  | 배송담당자 | ```json { "ai_interlock_id": "ai 연동 id" } ``` | 수정된 슬랙메시지 내용 |

# 업체 API
| 기능         | Method | URL                                | 접근권한                          | Request | Response |
|------------|--------|-----------------------------------|---------------------------------|----------|----------|
| **업체등록** | POST   | `/api/companys`                 | 마스터관리자, 허브관리자         | ```json { "company_name": "업체명", "company_type": "업체타입", "hub_id": "허브id", "company_adress": "업체주소" } ``` | 작성된 업체 번호 |
| **업체 검색** | GET    | `/api/companys/search`          | 마스터관리자, 허브관리자, 배송담당자 | ```json { "query": "검색키워드", "page": "페이지번호", "size": "데이터수", "sortBy": "정렬기준", "isAsc": "정렬순서" } ``` | 업체검색 리스트 |
| **업체 단건 조회** | GET    | `/api/companys/{companyId}`   | 마스터관리자, 허브관리자, 배송담당자 | ```json { "companyId": "업체id" } ``` | 업체(단건) 조회 |
| **업체 수정** | PATCH  | `/api/companys/{companyId}`   | 마스터관리자, 허브관리자         | ```json { "companyId": "업체id" } ``` | 수정된 업체 내용 |
| **업체 삭제** | DELETE | `/api/companys/{companyId}`   | 마스터관리자, 허브관리자         | ```json { "companyId": "업체id" } ``` | 삭제된 업체 번호 |

# 상품 API
| 기능         | Method | URL                                | 접근권한                                 | Request | Response |
|------------|--------|-----------------------------------|-------------------------------------|----------|----------|
| **상품등록** | POST   | `/api/products`                 | 마스터관리자, 허브관리자, 업체담당자     | ```json { "hub_id": "허브ID", "product_name": "상품명", "product_detail": "상품내용", "company_id": "업체ID" } ``` | 작성된 상품 번호 |
| **상품 검색** | GET    | `/api/products/search`          | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 | ```json { "query": "검색키워드", "page": "페이지번호", "size": "데이터수", "sortBy": "정렬기준", "isAsc": "정렬순서" } ``` | 상품검색 리스트 |
| **상품 단건 조회** | GET    | `/api/products/{productId}`   | 마스터관리자, 허브관리자, 배송담당자, 업체담당자 | ```json { "productId": "상품ID" } ``` | 상품(단건) 조회 |
| **상품 수정** | PATCH  | `/api/products/{productId}`   | 마스터관리자, 허브관리자, 업체담당자     | ```json { "productId": "상품ID" } ``` | 수정된 상품 내용 |
| **상품 삭제** | DELETE | `/api/products/{productId}`   | 마스터관리자, 허브관리자              | ```json { "productId": "상품ID" } ``` | 삭제된 상품 번호 |

# 재고 API
| 기능         | Method | URL                        | 접근권한                            | Request | Response |
|------------|--------|---------------------------|--------------------------------|----------|----------|
| **재고 등록** | POST   | `/api/stocks/create`      | 마스터관리자, 허브관리자, 업체담당자 | ```json { "product_id": 3, "quantity": 100 } ``` | 작성된 재고 내용 |
| **재고 조회** | GET    | `/api/stocks/read/{id}`  | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 | ```json { "product_id": 3 } ``` | 재고 단 건 내용 |
| **재고 수정** | PATCH  | `/api/stocks/update/{id}` | 마스터관리자, 허브관리자, 업체담당자 | ```json { "quantity": 50 } ``` | 수정된 재고 내용 |
| **재고 삭제** | DELETE | `/api/stocks/remove/{id}` | 마스터관리자, 허브관리자 | 없음 | 삭제된 재고 번호 |
| **재고 전체 조회** | GET    | `/api/stocks`         | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 | 없음 | 재고 전체 내용 |
