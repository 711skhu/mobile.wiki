# User_Login



## 어플 내 로그인

| 메소드 | 경로           | 설명   |
| ------ | -------------- | ------ |
| POST   | /student/login | 로그인 |



### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "username": "id",
    "password": "pw"
}
```

##### Parameters

| 필드     | 타입   | 필수여부 | 설명     |
| -------- | ------ | -------- | -------- |
| username | String | Required | 아이디   |
| password | String | Required | 비밀번호 |



### 응답 바디 

#### 로그인 성공

```json
{
    "code": 201,
    "status": "CREATED",
    "message": "로그인 성공",
    "data": {
        "token": "token_value"
     }
}

```

#### 아이디/비밀번호 미입력

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "아이디 혹은 비밀번호를 입력해주세요.",
    "data": null
}
```

#### 존재하지 않는 아이디

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "id 에 해당하는 사용자 아이디가 없습니다.",
    "data": null
}
```

#### 비밀번호 불일치

```json
{
    "code": 403,
    "status": "FORBIDDEN",
    "message": "비밀번호가 다릅니다.",
    "data": null
}
```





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

#### 인증되지 않은 사용자

```json
{
    "code": 401,
    "status": "Unauthorized",
    "message": "인증되지 않은 사용자입니다.",
    "data": null
}
```

#### 아이디/비밀번호 미입력

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "아이디 혹은 비밀번호를 입력해주세요.",
    "data": null
}
```

#### 로그인 실패

```json
{
    "code": 403,
    "status": "FORBIDDEN",
    "message": "로그인 실패. 계정 정보 확인 바랍니다.",
    "data": null
}
```