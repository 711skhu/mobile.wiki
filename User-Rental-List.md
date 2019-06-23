# User Rental List



## 사용자 대여 목록 조회

| 메소드 | 경로             | 설명                  |
| ------ | ---------------- | --------------------- |
| GET    | /user/rentalList | 사용자 대여 목록 조회 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 조회 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "사용자 대여 목록 조회 성공",
    "data": [
        {
            "idx": 1,
            "rentalDate": {
                "startTime": 9,
                "endTime": 10,
                "rentalDate": "2019-05-30"
            },
            "rentalState": "신청",
            "lectureCode": "3504",
            "cancel": true
        },
        {
            "idx": 2,
            "rentalDate": {
                "startTime": 20,
                "endTime": 21,
                "rentalDate": "2019-05-30"
            },
            "rentalState": "승인",
            "lectureCode": "3504",
            "cancel": false
        }
    ]
}

```

##### Parameters

| 필드        | 타입      | 설명                                                  |
| ----------- | --------- | ----------------------------------------------------- |
| idx         | int       | 인덱스                                                |
| startTime   | int       | 대여 시작 시각                                        |
| endTime     | int       | 대여 종료 시각                                        |
| rentalDate  | LocalDate | 대여 일자                                             |
| rentalState | String    | 대여 현황                                             |
| lectureCode | String    | 강의실 번호                                           |
| cancel      | Boolean   | 취소 가능 여부<br />- true: 가능<br />- false: 불가능 |



#### 잘못된 접근

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "잘못된 접근 입니다.",
    "data": null
}
```

#### 토큰 정보 미입력

```json
{
    "code": 401,
    "status": "Unauthorized",
    "message": "Access is denied",
    "data": null
}
```

#### 잘못된 토큰

```json
{
    "timestamp": "2019-06-23T09:19:58.493+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "INVALID",
    "path": "/user/rentalList"
}
```

#### 만료된 토큰

```json
{
    "timestamp": "2019-06-23T09:20:46.653+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "EXPIRED",
    "path": "/user/rentalList"
}
```