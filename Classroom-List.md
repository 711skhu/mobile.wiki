# Classroom List



## 강의실 목록 조회

| 메소드 | 경로                                   | 설명                    |
| ------ | -------------------------------------- | ----------------------- |
| GET    | /buildings/{buildingNumber}/classrooms | 건물별 강의실 목록 조회 |

##### Parameters

| 필드           | 타입 | 필수여부 | 설명      |
| -------------- | ---- | -------- | --------- |
| buildingNumber | int  | Required | 건물 번호 |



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

#### 인증되지 않은 사용자

```json
{
    "code": 500,
    "status": "Internal Server Error",
    "message": "내부 오류",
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

#### 존재하지 않는 건물

```json
{
    "code": 400,
    "status": "BAD_REQUEST",
    "message": "존재하지 않는 건물 입니다.",
    "data": null
}
```

