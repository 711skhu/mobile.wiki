# Rent


## 시설물 대여 페이지 연결

| 메소드 | 경로   | 설명   |
| ------ | ------ | ------ |
| GET| /rent/connect | 시설물 대여 페이지 연결|



### 요청헤더

```http
Authorization: token
```


### 응답 바디 

#### 연결 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "연결 성공",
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

#### 잘못된 접근

```json
{
    "code": 403,
    "status": "FORBIDDEN",
    "message": "잘못된 접근 입니다.",
    "data": null
}
```

#### 연결 실패

```json
{
    "code": 403,
    "status": "FORBIDDEN",
    "message": "연결 실패",
    "data": null
}
```
