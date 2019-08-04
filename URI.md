# 711SKHU_MOBILE URI



## User

### SKHU BORROW_APP

| 메소드 | 경로                 | 설명          |
| ------ | -------------------- | ------------- |
| POST   | /student/auth/signUp | 회원가입      |
| POST   | /student/auth/login  | 로그인        |
| POST   | /student/auth/token  | 토큰 재발급   |
| GET    | /students/own        | 개인정보 조회 |

### SKHU BORROW_FOREST

| 메소드 | 경로               | 설명                          |
| ------ | ------------------ | ----------------------------- |
| POST   | /user/login        | 종합정보시스템(forest) 로그인 |
| GET    | /user/rentalList   | 사용자 대여 목록 조회         |
| DELETE | /user/rental/{idx} | 사용자 대여 목록 삭제         |



## Rental

| 메소드 | 경로                                                  | 설명                              |
| ------ | ----------------------------------------------------- | --------------------------------- |
| GET    | /buildings/{buildingNumber}/classrooms                | 건물별 강의실 목록 조회           |
| GET    | /classrooms/{classroomNumber}/{rentalDate}/rentalList | 강의실별 대여현황 <br />목록 조회 |
| POST   | /requestRental                                        | 대여 신청                         |

