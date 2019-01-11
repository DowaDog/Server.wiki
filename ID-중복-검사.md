## ID 중복 검사

| 메소드 | 경로                           | 짧은 설명       |
| ------ | ------------------------------ | --------------- |
| GET    | api/signup/duplicateId?id={id} | 아이디 중복체크 |

### QueryString 설명

| Parameter | 설명            | 예시             | 값 범위/타입 |
| --------- | --------------- | ---------------- | ------------ |
| id        | 중복검사 하고싶은 Id | id=tae@naver.com | string       |



### 응답바디

#### ID 중복 검사 성공

```
{
    "status": 200,
    "message": "id 생성 가능",
    "data": false
}
```

#### ID 중복 검사 실패

```
{
    "status": 200,
    "message": "이미 존재하는 id",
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
