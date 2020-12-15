## [GET] 인기 검색어 조회
| METHOD  | PATH |
| :------ | :--: | 
|  GET   | /search/popular/keyword | 

### 📌RESPONSE BODY

200 Success
```
{
    "status": 200,
    "success": true,
    "message": "인기 검색어 가져오기 성공",
    "data": [
        {
            "search_idx": 1,
            "search_keyword": "광고천재 이재석"
        },
        {
            "search_idx": 2,
            "search_keyword": "베스트셀러"
        },
        {
            "search_idx": 3,
            "search_keyword": "백설공주에게 죽음을"
        },
        {
            "search_idx": 4,
            "search_keyword": "유하다요 기초일본어"
        },
        {
            "search_idx": 5,
            "search_keyword": "정의란 무엇인가"
        },
        {
            "search_idx": 6,
            "search_keyword": "희망의 밥상"
        }
    ]
}
```

200 이지만 빈 스트링인 경우
```
해당 조건에 만족하는 데이터가 없을 경우
```

404 Not Found
```
경로가 잘못되었을 경우
```

500 INTERNAL_SERVER_ERROR
```
서버 내부 에러
```