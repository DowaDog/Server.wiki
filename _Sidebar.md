# 회원가입



## 회원가입

| 메소드 | 경로       | 짧은 설명 |
| ------ | ---------- | --------- |
| POST   | api/signup | 회원가입  |



### 요청 헤더

```json
Content-Type: multipart/form-data
```



### 요청 바디

```
{
	"id": "taekyung0402"
	"password": "1234"
	"name": "강태경"
	"birth": "1997-04-02" 
	"phone": "010-3068-1191" 
	"email": "perlyuy8@naver.com"
	"gender":"F"  
	"deviceToken":"alksdfjlaskdfosuadhASD&123"
	"type": "NORMAL" 
	"profileImgFile": 사진	
	"pushAllow":	true 
	"termsAllow": 	true 
}
```



### 응답바디

#### 회원 가입 성공

```
{
    "status": 200,
    "message": "회원 가입 성공",
    "data": null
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



## ID 중복 검사

| 메소드 | 경로                   | 짧은 설명       |
| ------ | ---------------------- | --------------- |
| GET    | api/signup/duplicateId | 아이디 중복체크 |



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



## Email 중복 검사

| 메소드 | 경로                      | 짧은 설명       |
| ------ | ------------------------- | --------------- |
| GET    | api/signup/duplicateEmail | 이메일 중복체크 |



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



# 