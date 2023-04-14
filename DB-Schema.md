> * ***고정 데이터를 가진 Book Schema와 유동적인 데이터를 가진 User Schema 2가지로 분리하여 관리한다.***<br>
>   * 비용 상의 문제로 DB를 여러개 띄울 수 없어 호스트 내에서 DB를 분리하여 관리한다.
> * ***Book Category 정보는 변경될 여지가 없는 데이터이므로 Enum으로 관리한다.***
> * ***Book Schema에서 샤딩이 필요할 경우 BOOK_ID 단위로 나누고, Dictionary Base 샤딩 방식을 활용하여 책 데이터가 존재하는 DB를 추적할 수 있게 한다.***
> * ***User Schema에서 샤딩이 필요할 경우 USER 단위로 나누고, Dictionary Base 샤딩 방식을 활용하여 유저 데이터가 존재하는 DB를 추적할 수 있게 한다.***

## Book Schema ERD

<img width="1162" alt="스크린샷 2023-04-05 오후 9 25 02" src="https://user-images.githubusercontent.com/43961064/230079868-d9462c42-96db-4836-b815-f35acbbd4d04.png">

### BOOK_LIST

* BOOK_ID : ISBN(국제표준도서번호 - 책에 부여되는 일종의 주민번호)

### BOOK_SUGGESTION

* SUGGESTION_TYPE : NewBook/BestSeller/Recommend 중 Home 화면에 제공할 데이터 타입.
* BOOK_ID의 외래키 제약 조건에 Delete Cascade 설정

### BATCH_PROGRESS

* BATCH_TYPE : Search/NewBook/BestSeller/Recommend
* BATCH_STATE : R(Ready)/P(Processing)/F(Finish)

<br>

## User Schema ERD

<img width="1454" alt="스크린샷 2023-04-14 오후 4 46 36" src="https://user-images.githubusercontent.com/43961064/231979033-cd351f8c-7763-49b9-ba49-c3f8f13f6ed0.png">

### USER_INFO

* UID : User Email
* UID의 외래키 제약 조건에 Delete Cascade 설정

### USER_RELATION

* RELATION_USER : User와 Follower/Black List 중 하나의 관계를 가진 User의 UID
* RELATION_TYPE : Follower/BlackList
* UID의 외래키 제약 조건에 Delete Cascade 설정

### FEED

* FEED_ID : UID별로 sequencing한다.
* FEED 화면에서는 FEED_ID를 활용한 Range 조회
* 프로필 화면에서는 UID를 활용한 Range 조회
* BOOK_ID는 Book Schema와 물리적으로 독립되어 있으므로 외래키 제약 조건을 설정하지 않음
* UID의 외래키 제약 조건에 Delete Cascade 설정

### COMMENT

* COMMENT_TYPE : 0 - comment, 1 - reply
* COMMENT_GROUP : comment와 reply 1set가 group 1개
* COMMENT_UID의 INDEX는 특정 유저의 정보를 수정하거나 삭제해야할 때 사용
* COMMENT_UID는 샤딩이 되면 USER_INFO 테이블을 참조할 수 없는 케이스들이 발생하기 때문에 외래키 제약조건을 설정하지 않음
* (FEED_UID, FEED_ID)의 외래키 제약 조건에 Delete Cascade 설정