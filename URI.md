# 711SKHU_MOBILE URI



## Login

| 메소드 | 경로           | 설명                          |
| ------ | -------------- | ----------------------------- |
| POST   | /student/login | 어플 내 로그인                |
| POST   | /user/login    | 종합정보시스템(forest) 로그인 |



## User_Rental

| 메소드 | 경로             | 설명                  |
| ------ | ---------------- | --------------------- |
| GET    | /user/rentalList | 사용자 대여 목록 조회 |



## Rental

| 메소드 | 경로                                                  | 설명                        |
| ------ | ----------------------------------------------------- | --------------------------- |
| GET    | /buildings/{buildingNumber}/classrooms                | 건물별 강의실 목록 조회     |
| GET    | /classrooms/{classroomNumber}/{rentalDate}/rentalList | 강의실별 대여현황 목록 조회 |
| POST   | /requestRental                                        | 대여 신청                   |

