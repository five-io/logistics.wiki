<h1>사용자 API - 수정 완료</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
회원가입 | POST | /api/users/signUp | 마스터관리자, 허브관리자, |   |  
배송담당자, |   |   |   |   |  
업체관리자 | `{ |   |   |   |  
"username": "test0311", |   |   |   |   |  
"password": "Test0311@", |   |   |   |   |  
"name": "tester", |   |   |   |   |  
"slackId": "123445", |   |   |   |   |  
"role": "ROLE_MASTER", |   |   |   |   |  
"hubId":"3fa85f64-5717-4562-b3fc-2c963f66afa6" |   |   |   |   |  
}` | 회원가입완료 |   |   |   |  
로그인 | POST | /api/users/signIn | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | `{ |  
”username”:”test4”, |   |   |   |   |  
”password”:”Abcd1234@” |   |   |   |   |  
}` | jwt |   |   |   |  
로그아웃 | POST | /api/users/logout | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | 없음 | "로그아웃 완료 내용"
회원정보 수정 | PATCH | /api/users/{user_id} | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | `json { |  
"username":"test0311", |   |   |   |   |  
"password":" "  "slack_id":" " |   |   |   |   |  
"hub_id":" " |   |   |   |   |  
}` | "수정 완료 내용" |   |   |   |  
회원 탈퇴 | DELETE | /api/users/resign/{user_id} | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | json { "slack_id": "" } | "회원 탈퇴 내용"
회원정보 조회 | GET | /api/users/{user_id} | 마스터관리자, 허브관리자, 배송담당자, 업체관리자 | jwt | `{
"username": "test4", |   |   |   |   |  
"userId": 1, |   |   |   |   |  
"slackId": "010-4234-5678", |   |   |   |   |  
"hubId": "d0913844-3fe3-4527-bde1-c4d588b946f4", |   |   |   |   |  
"role": "ROLE_DELIVERY_MANAGER", |   |   |   |   |  
"createDate": "2025-03-24T11:34:43.432353" |   |   |   |   |  
}` |   |   |   |   |  
회원정보 정렬 조회 | GET | /api/users?page=1&size=1&sortBy=createAt&isAsc=true | 마스터관리자 | 없음 | 조회된 회원 정보 목록
  |   |   |   |   |  


<h1>재고 API_완료</h1>

기능 | Method | URL | 접근권한 | Request | Response
-- | -- | -- | -- | -- | --
재고 등록 | POST | 상품등록과 합침 | 마스터관리자, 허브관리자, 업체담당자 |   |  
재고 조회 | GET | /api/stocks/{stokId} | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 | json { "product_id": 3 } | 재고 단 건 내용
재고 수정 | PUT | /api/stocks/{stokId} | 마스터관리자, 허브관리자, 업체담당자 | json { "quantity": 50 } | 수정된 재고 내용
재고 삭제 | DELETE | /api/stocks/{stokId} | 마스터관리자, 허브관리자 |   |  
재고 전체 조회 | GET | /api/stocks | 마스터관리자, 허브관리자, 업체담당자, 배송담당자 |   | 재고 전체 내용
