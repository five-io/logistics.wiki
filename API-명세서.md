# 사용자 API
| 기능               | Method | URL                                             | 접근권한                                   | Request | Response |
|------------------|--------|------------------------------------------------|-----------------------------------------|----------|----------|
| **회원가입**      | POST   | `/api/users/signup`                            | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "role": "ROLE_CUSTOMER" } ``` | 없음 |
| **회원정보 조회**  | GET    | `/api/users`                                  | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | `jwt` | ```json { "username": "test0311", "password": "Test0311@", "name": "tester", "slack_id": "", "createdAt": "" } ``` |
| **로그인**        | POST   | `/api/users/login`                            | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "password": "Test0311@" } ``` | `jwt` |
| **로그아웃**      | POST   | `/api/users/logout`                           | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | "로그아웃 완료 내용" |
| **회원정보 수정**  | PATCH  | `/api/users/update`                           | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "username": "test0311", "name": "tester", "slack_id": "" } ``` | "수정 완료 내용" |
| **회원 탈퇴**     | PATCH  | `/api/users/resign`                           | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | ```json { "slack_id": "" } ``` | "회원 탈퇴 내용" |
| **회원정보 정렬 조회** | GET    | `/api/users?page=1&size=1&sortBy=createAt&isAsc=true` | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | 조회된 회원 정보 목록 |
