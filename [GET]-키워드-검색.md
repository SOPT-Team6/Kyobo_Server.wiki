## [GET] 책 제목/저자 검색
| METHOD  | PATH |
| :------ | :--: | 
|  GET   | /search/:keyword | 

### 📌REQUEST PARAMS
```
{
    "keyword" : "해"
}
```
예시 : /search/해

### 📌RESPONSE BODY

200 Success
```
{
    "status": 200,
    "success": true,
    "message": "책 검색 성공",
    "data": [
        {
            "book_idx": 1,
            "book_img": "https://outsopt26.s3.ap-northeast-2.amazonaws.com/l4801781106303.jpg",
            "book_kind": "e-book",
            "book_name": "해리 포터와 마법사의 돌: Harry Potter and the Philosopher's Stone",
            "book_author": "J. K. 롤링",
            "book_info": "이 전자책은 2019년 번역본입니다.\"떨리는 손으로 봉투를 뒤집은 해리는 거대한 문자 H가 사자와 독수리와 오소리와 뱀에 둘러싸여 있는 모양의 보랏빛 밀랍 봉인을 보았다.\"편지들이 프리벳 가 4번지의 현관 앞에 배달되기 시작할 무렵에도 해리 포터는 호그와트에 대해 들어본 적도 없었다. 보랏빛 밀랍이 찍힌 노르스름한 양피지에 초록색 잉크로 주소를 써넣은 편지들은 왠지 기분 나쁜 느낌의 그의 이모와 이모부가 받는 족족 재빨리 낚아채가기 때문이다. 그러다 해리의 11번째 생일날, 거대한 딱정벌레 눈을 가진 거인, 루베우스 해그리드가 놀라운 소식을 안고 그를 불쑥 찾아온다. 그 소식은 바로 해리 포터가 마법사이며 호그와트 마법학교에 입학하게 되었다는 것. 믿기지 않는 모험이 곧 시작되는 순간인 것이다!이 책은 1999년에 한국에서 처음 출간된 '해리 포터' 시리즈의 《해리 포터와 마법사의 돌》을 새로 번역한 것으로, 2014년 Bloomsbury Publishing Plc.에서 출간된 J.K. Rowling의 Harry Potter and the Philosopher's Stone을 저본으로 삼았다.인명 등 고유명사의 표기는 국립국어원 외래어표기법과 오디오북의 발음을 따랐으나, 이미 널리 굳어진 몇몇 명칭('호그와트', '헤르미온느', '래번클로', '후플푸프' 등등)은 기존 한국어판 번역을 그대로 따랐다.역주는 본문 중에 '-옮긴이'로 표시했다."
        },
        {
            "book_idx": 2,
            "book_img": "jpg2",
            "book_kind": "e-book",
            "book_name": "해리포터",
            "book_author": "누구더라",
            "book_info": "잼"
        },
        {
            "book_idx": 4,
            "book_img": "https://outsopt26.s3.ap-northeast-2.amazonaws.com/l4801781106341.jpg",
            "book_kind": "e-book",
            "book_name": "\n해리 포터와 비밀의 방: Harry Potter and the Chamber of Secrets",
            "book_author": "J. K. 롤링",
            "book_info": "이 전자책은 2019년 번역본입니다.\"'음모가 있어요, 해리 포터. 올해에 호그와트에선 굉장히 끔찍한 일이 일어날 거예요.'\"해리 포터는 올 여름 최악의 생일을 보내게 되었다. 도비라는 집 요정이 한 불길한 경고들과 그의 친구, 론 위즐리의 도움으로 하늘을 나는 마법의 차를 타고 더즐리 이모네를 탈출하는 것까지! 2학년 수업을 위해 호그와트 마법학교로 돌아온 해리는 텅빈 복도에서 이상한 속삭임이 울려오는 걸 듣는다. 그리고 그 때 공격이 시작된다. 학생들이 마치 돌로 변한 듯한 모습으로 발견되다니… 이건 도비의 불길한 예언들이 현실이 되는 것 아닌가.이 책은 1999년에 한국에서 처음 출간된 '해리 포터' 시리즈의 《해리 포터와 비밀의 방》을 새로 번역한 것으로, 2014년 Bloomsbury Publishing Plc.에서 출간된 J.K. Rowling의 Harry Potter and the Chanber of Secrets를 저본으로 삼았다.인명 등 고유명사의 표기는 국립국어원 외래어표기법과 오디오북의 발음을 따랐으나, 이미 널리 굳어진 몇몇 명칭('호그와트', '헤르미온느', '래번클로', '후플푸프' 등등)은 기존 한국어판 번역을 그대로 따랐다.역주는 본문 중에 '-옮긴이'로 표시했다."
        }
    ]
}
```

200 이지만 빈 스트링인 경우
```
해당 조건에 만족하는 데이터가 없을 경우
```

400 Bad Request
```
params가 null인 경우
```

404 Not Found
```
경로가 잘못되었을 경우
```

500 INTERNAL_SERVER_ERROR
```
서버 내부 에러
```