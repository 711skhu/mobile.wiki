# Rental List



## 대여현황 목록 조회

| 메소드 | 경로                                                  | 설명                              |
| ------ | ----------------------------------------------------- | --------------------------------- |
| GET    | /classrooms/{classroomNumber}/{rentalDate}/rentalList | 강의실별 대여현황 <br />목록 조회 |

##### Parameters

| 필드            | 타입   | 필수여부 | 설명                              |
| --------------- | ------ | -------- | --------------------------------- |
| classroomNumber | String | Required | 강의실 코드                       |
| rentalDate      | String | Required | 대여 날짜<br />- 형식: yyyy-dd-mm |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 대여현황 목록 조회 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "대여현황 목록 조회 성공",
    "data": [
        {
            "idx": 1,
            "rentalState": "승인",
            "rentalDate": {
                "startTime": 10,
                "endTime": 12,
                "rentalDate": "2019-06-10"
            }
        },
        {
            "idx": 2,
            "rentalState": "승인",
            "rentalDate": {
                "startTime": 13,
                "endTime": 15,
                "rentalDate": "2019-06-10"
            }
        },
        {
            "idx": 3,
            "rentalState": "승인",
            "rentalDate": {
                "startTime": 15,
                "endTime": 17,
                "rentalDate": "2019-06-10"
            }
        },
        {
            "idx": 4,
            "rentalState": "승인",
            "rentalDate": {
                "startTime": 16,
                "endTime": 18,
                "rentalDate": "2019-06-10"
            }
        },
        {
            "idx": 5,
            "rentalState": "승인",
            "rentalDate": {
                "startTime": 18,
                "endTime": 19,
                "rentalDate": "2019-06-10"
            }
        }
    ]
}
```

##### Parameters

| 필드        | 타입   | 설명                                    |
| ----------- | ------ | --------------------------------------- |
| idx         | int    | 인덱스                                  |
| rentalState | String | 대여 상태                               |
| startTime   | int    | 대여 시작 시각<br />- 18:00~의 경우: 18 |
| endTime     | int    | 대여 종료 시각<br />- ~18:59의 경우: 19 |
| rentalDate  | String | 대여 날짜                               |



#### 잘못된 접근

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "잘못된 접근 입니다.",
    "data": null
}
```

#### 잘못된 날짜 형식

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "잘못된 날짜 형식 입니다.",
    "data": null
}
```

#### 존재하지 않는 강의실

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "존재하지 않는 강의실 입니다.",
    "data": null
}
```

#### 건물 불일치

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "건물이 일치하지 않는 강의실 입니다.",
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
    "path": "/classrooms/{classroomNumber}/{rentalDate}/rentalList"
}
```

#### 만료된 토큰

```json
{
    "timestamp": "2019-06-23T09:20:46.653+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "EXPIRED",
    "path": "/classrooms/{classroomNumber}/{rentalDate}/rentalList"
}
```