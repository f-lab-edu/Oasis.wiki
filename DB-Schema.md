## ERD

<img width="1190" alt="스크린샷 2023-01-17 오후 10 24 22" src="https://user-images.githubusercontent.com/43961064/212910395-90d1922c-82f3-4ad0-ba4c-c7f96d7eaf0c.png">

### One to Many Relation ID

> "{Table Type}_" + Nickname + Sequence Number

* U : USER_INFO
* F : FEED
* FC : FEED_COMMENT

### Column Description

#### BOOK_LIST

* BOOK_ID : ISBN(국제표준도서번호 - 책에 부여되는 일종의 주민번호)

#### BOOK_SUGGESTION

* SUGGESTION_TYPE : NewBook/BestSeller/Recommend 중 Home 화면에 제공할 데이터 타입.

#### BOOK_CATEGORY

* CATEGORY_ID : 도서의 카테고리(소설, 시/에세이, 예술/대중문화 등)를 분류하는 코드

#### USER_INFO

* UID : User Email

#### USER_RELATION

* RELATION_USER : User와 Follower/Black List 중 하나의 관계를 가진 User의 UID
* RELATION_TYPE : Follower/BlackList/NotSuggest

#### FEED_COMMENT

* FEED_ID : 댓글 대상 FEED_ID.
* REPLY_FEED_COMMENT_ID : 답글 대상 FEED_COMMENT_ID

#### BATCH_PROGRESS

* BATCH_TYPE : Search/NewBook/BestSeller/Recommend
* BATCH_STATE : R(Ready)/P(Processing)/F(Finish)