# Request Rental



## 대여 신청

| 메소드 | 경로           | 설명      |
| ------ | -------------- | --------- |
| POST   | /requestRental | 대여 신청 |



### 요청헤더

```http
Content-Type : application/json
Authorization: token
```

### 요청 바디 

```json
{
	"startTime": "09",
	"endTime": "10",
	"reason": "프로젝트팀 회의",
	"peopleList": "송지은 외 3명",
	"phoneNumber": "010-0000-0000"
}
```

##### Parameters

| 필드        | 타입   | 필수여부 | 설명                                                         |
| ----------- | ------ | -------- | ------------------------------------------------------------ |
| startTime   | String | Required | 대여 시작 시각<br />- 형식: 00 ~ 24<br />- 9:00~의 경우: 09  |
| endTime     | String | Required | 대여 종료 시각<br />- 형식: 00 ~ 24<br />- ~10:59의 경우: 10 |
| reason      | String | Required | 대여 사유<br />- 6글자 이상                                  |
| peopleList  | String | Required | 대여 인원 목록                                               |
| phoneNumber | String | Required | 신청자 연락처                                                |



### 응답 바디 

#### 대여 신청 성공

```json
{
    "code": 200,
    "status": "OK",
    "message": "대여 신청 성공",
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

#### 잘못된 신청 시간

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "시작시각은 종료시각 보다 이전일 수 없습니다.",
    "data": null
}
```

#### 이미 대여중인 시간

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "이미 대여중인 시간 입니다.",
    "data": null
}
```

#### 대여 사유 6글자 미만

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "대여사유를 6글자 이상 입력해 주세요.",
    "data": null
}
```

#### 신청자 연락처 미입력

```json
{
    "code": 400,
    "status": "Bad Request",
    "message": "신청자 연락처를 입력 하세요.",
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
    "path": "/requestRental"
}
```

#### 만료된 토큰

```json
{
    "timestamp": "2019-06-23T09:20:46.653+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "EXPIRED",
    "path": "/requestRental"
}
```