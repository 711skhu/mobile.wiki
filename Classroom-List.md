# Classroom List



## 강의실 목록 조회

| 메소드 | 경로                                   | 설명                    |
| ------ | -------------------------------------- | ----------------------- |
| GET    | /buildings/{buildingNumber}/classrooms | 건물별 강의실 목록 조회 |

##### Parameters

| 필드           | 타입 | 필수여부 | 설명                                                         |
| -------------- | ---- | -------- | ------------------------------------------------------------ |
| buildingNumber | int  | Required | 건물 번호<br />- 1. 승연관<br />- 2. 일만관<br />- 3. 월당관<br />- 6. 이천환관<br />- 7. 새천년관<br />- 9. 성미가엘성당<br />- 11. 미가엘관 |



### 요청헤더

```http
Authorization: token
```



### 응답 바디 

#### 강의실 목록 조회 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "강의실 목록 조회 성공",
    "data": [
        {
            "classroomName": "B103",
            "people": 0,
            "detailType": "NULL",
            "roomType": "SPECIAL"
        },
        {
            "classroomName": "B104",
            "people": 0,
            "detailType": "NULL",
            "roomType": "SPECIAL"
        },
        {
            "classroomName": "B105",
            "people": 0,
            "detailType": "PROJECTOR",
            "roomType": "SPECIAL"
        },
        {
            "classroomName": "B2101",
            "people": 0,
            "detailType": "PROJECTOR",
            "roomType": "SPECIAL"
        },
        {
            "classroomName": "B2102",
            "people": 0,
            "detailType": "PROJECTOR",
            "roomType": "SPECIAL"
        },
        {
            "classroomName": "2401",
            "people": 100,
            "detailType": "PROJECTOR",
            "roomType": "BIG"
        },
        {
            "classroomName": "2402",
            "people": 100,
            "detailType": "PROJECTOR",
            "roomType": "BIG"
        }
    ]
}
```

##### Parameters

| 필드          | 타입   | 설명                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| classroomName | String | 강의실 코드                                                  |
| people        | int    | 인원 수                                                      |
| detailType    | String | 특이사항<br />- PROJECTOR: 빔프로젝터<br />- COMPUTER: 컴퓨터<br />- BOTH: 빔프로젝터, 컴퓨터<br />- NULL: 해당사항 없음 |
| roomType      | String | 비고<br />- SPECIAL: 특수 강의실<br />- SMALL: 소형 강의실<br />- MIDDLE: 중형 강의실<br />- BIG: 대형 강의실 |



#### 잘못된 접근

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "잘못된 접근 입니다.",
    "data": null
}
```

#### 존재하지 않는 건물

```json
{
    "code": 400,
    "status": "BAD_REQUEST",
    "message": "존재하지 않는 건물 입니다.",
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
    "path": "/buildings/{buildingNumber}/classrooms"
}
```

#### 만료된 토큰

```json
{
    "timestamp": "2019-06-23T09:20:46.653+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "EXPIRED",
    "path": "/buildings/{buildingNumber}/classrooms"
}
```