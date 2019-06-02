# **Rent_ClassroomRent**

## 건물 선택 후 강의실 리스트 출력

| 메소드 | 경로           | 설명   |
| ------ | -------------- | ------ |
| GET   | buildings/{buildingNumber}/classrooms| 건물 선택 |


### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "buildingNumber": "buildingNumber"
}
```

##### Parameters

| 필드     | 타입   | 필수여부 | 설명     |
| -------- | ------ | -------- | -------- |
| buildingNumber | int | Required | 건물 번호   |

### 응답 바디 

#### 건물 선택 성공

```json
{
    "code": 201,
    "status": "CREATED",
    "message": "빌딩 클릭 성공",
    "data": {
        "token": "token_value"
     }
}

```