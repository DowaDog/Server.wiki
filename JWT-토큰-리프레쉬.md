## JWT 토큰 리프레쉬

| 메소드 | 경로             | 짧은 설명         |
| ------ | ---------------- | ----------------- |
| POST   | api/auth/refresh | jwt 토큰 리프레쉬 |



### 요청헤더

```
Authorization: 토큰 값
```



### 응답바디

#### 리프레시 토큰값을 통해 AccessToken 갱신 성공

```
{
    "status": 201,
    "message": "인증 성공",
    "data": {
        "data": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoia29oZW4ua2FuZyIsImlzcyI6ImRvd2Fkb2ciLCJleHAiOjE1NDY0NDg4Mjd9.GDBaXnnxahPSQoOwZTfIh1dv4n16OahCALNbnrlo6Ao",
        "now": 1546447927,
        "expiredAt": 1546448827
    }
}
```

#### 리프레시 토큰값을 통해 AccessToken 갱신 실패

```
{
    "status": 401,
    "message": "인증 실패",
    "data": null
}
```

#### token이 없거나 유효한 토큰 값이 없을 경우

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```

