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

##### Parameters

| 필드          | 타입   | 설명                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| classroomName | String | 강의실 코드                                                  |
| people        | int    | 인원 수                                                      |
| detailType    | String | 특이사항<br />- PROJECTOR: 빔프로젝터<br />- COMPUTER: 컴퓨터<br />- BOTH: 빔프로젝터, 컴퓨터<br />- NULL: 해당사항 없음 |
| roomType      | String | 비고<br />- SPECIAL: 특수 강의실<br />- SMALL: 소형 강의실<br />- MIDDLE: 중형 강의실<br />- BIG: 대형 강의실 |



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

