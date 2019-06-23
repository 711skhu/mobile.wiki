# Login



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
    "timestamp": "2019-06-23T09:19:58.493+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "INVALID",
    "path": "/user/login"
}
```

#### 만료된 토큰

```json
{
    "timestamp": "2019-06-23T09:20:46.653+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "EXPIRED",
    "path": "/user/login"
}
```

#### 