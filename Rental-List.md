# Rental List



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

#### 인증되지 않은 사용자

```json
{
    "code": 401,
    "status": "Unauthorized",
    "message": "인증되지 않은 사용자입니다.",
    "data": null
}
```

#### 잘못된 접근

```json
{
    "code": 403,
    "status": "FORBIDDEN",
    "message": "잘못된 접근 입니다.",
    "data": null
}
```

#### 