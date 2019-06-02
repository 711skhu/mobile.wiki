# Rent_Classroom



## 강의실 선택

| 메소드 | 경로           | 설명   |
| ------ | -------------- | ------ |
| Get   | classrooms/{classroomName} | 강의실 선택 |
### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "classroomName": "classroomName"
}
```

##### Parameters

| 필드     | 타입   | 필수여부 | 설명     |
| -------- | ------ | -------- | -------- |
| classroomName | String | Required | 강의실명   |



### 응답 바디 

#### 로그인 성공

```json
{
    "code": 201,
    "status": "CREATED",
    "message": "강의실 선택 성공",
    "data": {
        "token": "token_value"
     }
}

```


