# 사용자 API
| 기능               | Method | URL                               | 접근권한                                              | Request | Response |
|------------------|--------|-------------------------------------|-------------------------------------------------------|----------|----------|
| **회원가입**      | POST   | `/api/users/signup`                            | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "role": "ROLE_CUSTOMER" } ``` | 없음 |
| **회원정보 조회**  | GET    | `/api/users`                                  | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | `jwt` | ```json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "createdAt": "" } ``` |
| **로그인**        | POST   | `/api/users/login`                            | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "password": "Test0311@" } ``` | `jwt` |
| **로그아웃**      | POST   | `/api/users/logout`                           | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | "로그아웃 완료 내용" |
| **회원정보 수정**  | PATCH  | `/api/users/update`                           | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "name": "tester", "slack_id": "" } ``` | "수정 완료 내용" |
| **회원 탈퇴**     | PATCH  | `/api/users/resign`                           | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "slack_id": "" } ``` | "회원 탈퇴 내용" |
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