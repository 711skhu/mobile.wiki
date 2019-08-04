# 스쿠바로_FOREST 기능



## 종합정보시스템(forest) 로그인

| 메소드 | 경로        | 설명                          |
| ------ | ----------- | ----------------------------- |
| POST   | /user/login | 종합정보시스템(forest) 로그인 |



### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 요청 바디 

```json
{
    "studentNumber": "id",
    "password": "pw"
}
```

##### Parameters

| 필드          | 타입   | 필수여부 | 설명     |
| ------------- | ------ | -------- | -------- |
| studentNumber | String | Required | 아이디   |
| password      | String | Required | 비밀번호 |



### 응답 바디 

#### 로그인 성공

```json
{
    "code": 201,
    "status": "CREATED",
    "message": "로그인 성공",
    "data": null
}
```

#### 아이디/비밀번호 미입력

```json
{
    "code": 400,
    "status": "BAD_REQUEST",
    "message": "아이디 혹은 비밀번호를 입력해주세요.",
    "data": null
}
```

#### 로그인 실패

```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "message": "로그인 실패. 계정 정보 확인 바랍니다.",
    "data": null
}
```

#### 대여 페이지 연결 실패

```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "message": "대여 페이지 연결 실패",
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
    "code": 400,
    "status": "Bad Request",
    "message": "INVALID",
    "data": null
}
```

#### 만료된 토큰

```json
{
    "code": 401,
    "status": "Unauthorized",
    "message": "EXPIRED",
    "data": null
}
```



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
    "code": 400,
    "status": "Bad Request",
    "message": "INVALID",
    "data": null
}
```

#### 만료된 토큰

```json
{
    "code": 401,
    "status": "Unauthorized",
    "message": "EXPIRED",
    "data": null
}
```



## 사용자 대여 목록 삭제

| 메소드 | 경로               | 설명                  |
| ------ | ------------------ | --------------------- |
| DELETE | /user/rental/{idx} | 사용자 대여 목록 삭제 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 삭제 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "사용자 대여 목록 삭제 성공",
    "data": null
}
```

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
    "code": 400,
    "status": "Bad Request",
    "message": "INVALID",
    "data": null
}
```

#### 만료된 토큰

```json
{
    "code": 401,
    "status": "Unauthorized",
    "message": "EXPIRED",
    "data": null
}
```

