## 공공API 긴급 유기동물 리스트 조회

| 메소드 | 경로                                                | 짧은 설명                         |
| ------ | --------------------------------------------------- | --------------------------------- |
| GET    | openapi/animals/emergency?page={page}&limit={limit} | 공공API 긴급 유기동물 리스트 조회 |



### QueryString 설명

| Parameter | 설명                            | 예시     | 값 범위     |
| --------- | ------------------------------- | -------- | ----------- |
| page      | 가져올 페이지 시작 (기본값 = 0) | page =0  | 0 이상 정수 |
| limit     | 가져올 데이터 갯수(기본값 = 10) | limit=10 | 1 이상 정수 |



### 요청헤더

```
Authorization: 토큰 값
```



### 응답바디

#### 공공API 긴급 유기동물 리스트 조회 성공

```
{
    "status": 200,
    "message": "동물 조회 성공",
    "data": {
        "content": [
            {
                "id": 19204,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901031701644.jpg"
            },
            {
                "id": 19460,
                "type": "개",
                "sexCd": "F",
                "kindCd": "믹스견",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901021601131.jpg"
            },
            {
                "id": 18949,
                "type": "고양이",
                "sexCd": "M",
                "kindCd": "한국 고양이",
                "region": "경기",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901041601956.jpg"
            },
            {
                "id": 19205,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901031701834.jpg"
            },
            {
                "id": 19461,
                "type": "개",
                "sexCd": "M",
                "kindCd": "말티즈",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/20190102170133.jpg"
            },
            {
                "id": 19206,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901031701373.jpg"
            },
            {
                "id": 19462,
                "type": "개",
                "sexCd": "M",
                "kindCd": "요크셔 테리어",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901022001790.jpg"
            },
            {
                "id": 19207,
                "type": "고양이",
                "sexCd": "M",
                "kindCd": "한국 고양이",
                "region": "인천",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901031401821.jpg"
            },
            {
                "id": 19463,
                "type": "개",
                "sexCd": "F",
                "kindCd": "믹스견",
                "region": "전라",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901021501229.jpg"
            },
            {
                "id": 19208,
                "type": "고양이",
                "sexCd": "M",
                "kindCd": "스코티시폴드",
                "region": "경상",
                "noticeEddt": "2019-01-14",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901031101972.jpg"
            }
        ],
        "pageable": {
            "sort": {
                "sorted": false,
                "unsorted": true,
                "empty": true
            },
            "pageSize": 10,
            "pageNumber": 2,
            "offset": 20,
            "paged": true,
            "unpaged": false
        }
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

