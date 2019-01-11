## 공공API 유기동물 조건별 검색

| 메소드 | 경로                                                         | 짧은 설명                    |
| ------ | ------------------------------------------------------------ | ---------------------------- |
| GET    | openapi/animals?type={type}&region={region}&remainNoticeDate={remainNoticeDate}&story={story}&searchWord={searchWord}&page={page}}&limit={limit} | 공공API 유기동물 리스트 조회 |

### QueryString 설명

| Parameter        | 설명                            | 예시                | 값 범위                 |
| ---------------- | ------------------------------- | ------------------- | ----------------------- |
| type             | 동물의 종류를 필터              | type=개             | string (개,고양이,기타) |
| remainNoticeDate | D-day날 기준 유기동물 조회 필터 | remainNoticeDate=15 | 1이상 정수              |
| story            | 스토리가유무에 따른 동물 필터   | story=true          | true,false의 boolean값  |
| searchWord       | 찾고싶은 단어 조회 필터         | searchword=말티즈   | string 값               |
| page             | 가져올 페이지 시작 (기본값 = 0) | page =0             | 0 이상 정수             |
| limit            | 가져올 데이터 갯수(기본값 = 10) | limit=10            | 1 이상 정수             |



### 요청헤더

```
Authorization: 토큰값
```



### 응답바디

#### 공공API 유기동물 리스트 조회 성공

```
{
    "status": 200,
    "message": "동물 조회 성공",
    "data": {
        "content": [
            {
                "id": 17568,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101401313.jpg"
            },
            {
                "id": 17569,
                "type": "개",
                "sexCd": "F",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101401413.jpg"
            },
            {
                "id": 17570,
                "type": "개",
                "sexCd": "F",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101401379.jpg"
            },
            {
                "id": 17571,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101401640.jpg"
            },
            {
                "id": 17572,
                "type": "개",
                "sexCd": "F",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101401742.jpg"
            },
            {
                "id": 17573,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101401115.jpg"
            },
            {
                "id": 17574,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101601176.jpg"
            },
            {
                "id": 17575,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101601885.jpg"
            },
            {
                "id": 17576,
                "type": "개",
                "sexCd": "M",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101601950.jpg"
            },
            {
                "id": 17577,
                "type": "개",
                "sexCd": "F",
                "kindCd": "믹스견",
                "region": "경기",
                "noticeEddt": "2019-01-21",
                "remainDateState": true,
                "thumbnailImg": "http://www.animal.go.kr/files/shelter/2018/10/201901101601611.jpg"
            }
        ],
        "pageable": {
            "sort": {
                "sorted": false,
                "unsorted": true,
                "empty": true
            },
            "pageSize": 10,
            "pageNumber": 0,
            "offset": 0,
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
