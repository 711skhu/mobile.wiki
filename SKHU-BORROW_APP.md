# 스쿠바로_APP 내 기능



## 회원가입

| 메소드 | 경로                 | 설명     |
| ------ | -------------------- | -------- |
| POST   | /student/auth/signUp | 회원가입 |



### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "name": "송지은",
    "username": "201532020",
    "password": "s201532020",
    "email": "201532020@skhu.ac.kr"
}
```

##### Parameters

| 필드     | 타입   | 필수여부 | 설명     |
| -------- | ------ | -------- | -------- |
| name     | String | Required | 이름     |
| username | String | Required | 아이디   |
| password | String | Required | 비밀번호 |
| email    | String | Required | 이메일   |



### 응답 바디 

#### 회원가입 성공

```json
{
    "code": 201,
    "status": "CREATED",
    "message": "학생 생성 성공",
    "data": null
}
```

#### 비밀번호 강도 부적합

```json
{
    "code": 412,
    "status": "PRECONDITION_FAILED",
    "message": "비밀번호 강도가 약합니다.",
    "data": null
}
```



## 로그인

| 메소드 | 경로                | 설명   |
| ------ | ------------------- | ------ |
| POST   | /student/auth/login | 로그인 |



### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
	"username": "201532020",
    "password": "s201532020"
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
    "status": "Created",
    "message": "로그인 성공",
    "data": {
        "token": "token_value",
        "refreshToken": "refreshToken_value"
    }
}
```

##### Parameters

| 필드         | 타입   | 설명            |
| ------------ | ------ | --------------- |
| token        | String | 토큰값          |
| refreshToken | String | 리프레시 토큰값 |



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
    "code": 401,
    "status": "UNAUTHORIZED",
    "message": "비밀번호가 다릅니다.",
    "data": null
}
```



## 토큰 재발급

| 메소드 | 경로                | 설명        |
| ------ | ------------------- | ----------- |
| POST   | /student/auth/token | 토큰 재발급 |



### 요청헤더

```http
Content-Type : application/json
```

### 요청 바디 

```json
{
    "refreshToken": "refreshToken_value"
}
```

##### Parameters

| 필드         | 타입   | 필수여부 | 설명            |
| ------------ | ------ | -------- | --------------- |
| refreshToken | String | Required | 리프레시 토큰값 |



### 응답 바디 

#### 토큰 재발급 성공

```json
{
    "code": 201,
    "status": "Created",
    "message": "토큰 재발급 완료",
    "data": {
        "token": "token_value"
    }
}
```

##### Parameters

| 필드  | 타입   | 설명   |
| ----- | ------ | ------ |
| token | String | 토큰값 |



#### 리프레시 토큰이 아닌 경우

```json
{
    "timestamp": "2019-06-23T08:50:26.865+0000",
    "status": 400,
    "error": "Bad Request",
    "message": "리프레시 토큰이 아닙니다.",
    "path": "/student/auth/token"
}
```

#### 잘못된 토큰

```json
{
    "timestamp": "2019-06-23T09:19:58.493+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "INVALID",
    "path": "/student/auth/token"
}
```



## 개인정보 조회

| 메소드 | 경로          | 설명          |
| ------ | ------------- | ------------- |
| GET    | /students/own | 개인정보 조회 |



### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 응답 바디 

#### 개인정보 조회 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "개인정보 조회 성공",
    "data": {
        "name": "송지은",
        "username": "201532020",
        "email": "201532020@skhu.ac.kr"
    }
}
```

##### Parameters

| 필드     | 타입   | 설명   |
| -------- | ------ | ------ |
| name     | String | 이름   |
| username | String | 아이디 |
| email    | String | 이메일 |



#### 존재하지 않는 아이디

```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "message": "id 에 해당하는 유저가 없습니다.",
    "data": null
}
```

