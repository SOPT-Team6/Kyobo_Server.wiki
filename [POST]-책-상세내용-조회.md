## [POST] ReadingBook 상세내용 조회
| METHOD  | PATH |
| :------ | :--: | 
|  POST   | /detail/readingbook | 

### 📌REQUEST BODY
```
{
    "book_idx" : 숫자입력
}
```
예) "book_idx" : 2

### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "책 조회 성공",
    "data": [
        {
            "book_idx": 2,
            "book_img": "https://outsopt26.s3.ap-northeast-2.amazonaws.com/l4801781106341.jpg",
            "book_kind": "e-book",
            "book_name": "인생은 소설이다",
            "book_author": "기욤 뮈소",
            "book_info": "캐리는 어디로 사라졌을까? 그 의문을 풀어줄 비밀의 방문이 열린다!"
        }
    ]
}
```
------------------------------------
## [POST] NewBook 상세내용 조회
| METHOD  | PATH |
| :------ | :--: | 
|  POST   | /detail/newbook | 

### 📌REQUEST BODY
```
{
    "book_idx" : 숫자입력
}
```
예) "book_idx" : 2

### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "책 조회 성공",
    "data": [
        {
            "book_idx": 2,
            "book_img": "https://outsopt26.s3.ap-northeast-2.amazonaws.com/l4808991239685.jpg",
            "book_kind": "e-book",
            "book_name": "해리 포터와 마법사의 돌: Harry Potter and the Philosopher's Stone",
            "book_author": "J. K. 롤링",
            "book_info": "이 전자책은 2019년 번역본입니다.\"떨리는 손으로 봉투를 뒤집은 해리는 거대한 문자 H가 사자와 독수리와 오소리와 뱀에 둘러싸여 있는 모양의 보랏빛 밀랍 봉인을 보았다.\"편지들이 프리벳 가 4번지의 현관 앞에 배달되기 시작할 무렵에도 해리 포터는 호그와트에 대해 들어본 적도 없었다. 보랏빛 밀랍이 찍힌 노르스름한 양피지에 초록색 잉크로 주소를 써넣은 편지들은 왠지 기분 나쁜 느낌의 그의 이모와 이모부가 받는 족족 재빨리 낚아채가기 때문이다. 그러다 해리의 11번째 생일날, 거대한 딱정벌레 눈을 가진 거인, 루베우스 해그리드가 놀라운 소식을 안고 그를 불쑥 찾아온다. 그 소식은 바로 해리 포터가 마법사이며 호그와트 마법학교에 입학하게 되었다는 것. 믿기지 않는 모험이 곧 시작되는 순간인 것이다!이 책은 1999년에 한국에서 처음 출간된 '해리 포터' 시리즈의 《해리 포터와 마법사의 돌》을 새로 번역한 것으로, 2014년 Bloomsbury Publishing Plc.에서 출간된 J.K. Rowling의 Harry Potter and the Philosopher's Stone을 저본으로 삼았다.인명 등 고유명사의 표기는 국립국어원 외래어표기법과 오디오북의 발음을 따랐으나, 이미 널리 굳어진 몇몇 명칭('호그와트', '헤르미온느', '래번클로', '후플푸프' 등등)은 기존 한국어판 번역을 그대로 따랐다.역주는 본문 중에 '-옮긴이'로 표시했다."
        }
    ]
}
```
