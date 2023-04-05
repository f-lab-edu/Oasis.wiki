> * ***추후 샤딩이 될 경우를 고려하여 Book, User, Feed Schema 3가지로 분리하여 관리한다.***<br>
> * ***Book Category 정보는 변경될 여지가 없는 데이터이므로 Enum으로 관리한다.***

## Book Schema ERD

<img width="1162" alt="스크린샷 2023-04-05 오후 9 25 02" src="https://user-images.githubusercontent.com/43961064/230079868-d9462c42-96db-4836-b815-f35acbbd4d04.png">

### BOOK_LIST

* BOOK_ID : ISBN(국제표준도서번호 - 책에 부여되는 일종의 주민번호)

### BOOK_SUGGESTION

* SUGGESTION_TYPE : NewBook/BestSeller/Recommend 중 Home 화면에 제공할 데이터 타입.

### BOOK_CATEGORY

* BOOK_CATEGORY_ID : 도서의 카테고리(소설, 시/에세이, 예술/대중문화 등)를 분류하는 코드

### BATCH_PROGRESS

* BATCH_TYPE : Search/NewBook/BestSeller/Recommend
* BATCH_STATE : R(Ready)/P(Processing)/F(Finish)

<br>

## User Schema ERD

<img width="1148" alt="스크린샷 2023-04-05 오후 9 25 20" src="https://user-images.githubusercontent.com/43961064/230079909-8c90f657-c842-4d27-9ee0-8720205fd40e.png">

### USER_INFO

* UID : User Email

### USER_RELATION

* RELATION_USER : User와 Follower/Black List 중 하나의 관계를 가진 User의 UID
* RELATION_TYPE : Follower/BlackList

<br>

## Feed Schema ERD

<img width="444" alt="스크린샷 2023-04-05 오후 9 25 37" src="https://user-images.githubusercontent.com/43961064/230079933-d2273810-ef75-4ae3-aebd-33660bc5a247.png">

### FEED

* FEED_ID : auto_increment로 관리
* FEED 화면에서는 FEED_ID를 활용한 Range 조회
* 프로필 화면에서는 UID를 활용한 Range 조회

### COMMENT

* COMMENT_ID : auto_increment로 관리
* COMMENT_TYPE : 0 - comment, 1 - reply
* COMMENT_GROUP : comment와 reply 1set가 group 1개
* UID의 INDEX는 특정 유저의 정보를 수정하거나 삭제해야할 때 사용