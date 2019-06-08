# Login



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

##### Parameters

| 필드  | 타입   | 설명 |
| ----- | ------ | ---- |
| token | String | 토큰 |



#### 아이디/비밀번호 미입력

```json
{
    "code": 400,
    "status": "BAD_REQUEST",
    "message": "아이디 혹은 비밀번호를 입력해주세요.",
    "data": null
}
```

#### 존재하지 않는 아이디

```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "message": "id 에 해당하는 유저가 없습니다.",
    "data": null
}
```

#### 비밀번호 불일치

```json
{
    "code": 403,
    "status": "FORBIDDEN",
    "message": "패스워드가 맞지 않습니다.",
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
    "code": 500,
    "status": "Internal Server Error",
    "message": "내부 오류",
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

