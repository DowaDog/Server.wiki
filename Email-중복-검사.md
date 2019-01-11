## Email 중복 검사

| 메소드 | 경로                                    | 짧은 설명       |
| ------ | --------------------------------------- | --------------- |
| GET    | api/signup/duplicateEmail?email={email} | 이메일 중복체크 |

### QueryString 설명

| Parameter | 설명                     | 예시                | 값 범위/타입 |
| --------- | ------------------------ | ------------------- | ------------ |
| email     | 중복 검사 하고싶은 Email | email=tae@naver.com | string       |



### 응답바디

#### Email 중복검사 성공

```
{
    "status": 200,
    "message": "email 사용 가능",
    "data": false
}
```

#### Email 중복검사 실패

```
{
    "status": 200,
    "message": "이미 존재하는 email",
    "data": true
}
```

#### INTERNAL SERVER ERROR

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```
