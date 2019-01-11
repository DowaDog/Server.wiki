## 공공API 유기동물 상세 조회

| 메소드 | 경로                       | 짧은 설명                  |
| ------ | -------------------------- | -------------------------- |
| GET    | openapi/animals/{animalId} | 공공API 유기동물 상세 조회 |



### 요청헤더

```
Authorization: 토큰값
```



### 응답바디

#### 공공API 유기동물 상세 조회 성공

```
{
    "status": 200,
    "message": "동물 조회 성공",
    "data": {
        "id": 17471,
        "noticeNo": "경북-경주-2019-00017",
        "type": "개",
        "processState": "notice",
        "sexCd": "M",
        "noticeStdt": "2019-01-11",
        "noticeEddt": "2019-01-21",
        "region": "경상",
        "specialMark": " ",
        "remainDateState": true,
        "kindCd": "진도견",
        "age": "2018년생",
        "weight": "20kg",
        "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901102201223.jpg",
        "happenPlace": "강동면 산업로 5570-1",
        "careName": "공원옆동물병원",
        "careTel": "054-771-0055",
        "educationState": false
    }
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
