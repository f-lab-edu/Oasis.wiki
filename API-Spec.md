## 기본 옵션

* prefix : /api
* data-type : json


## Profile

### 닉네임 중복 체크

  * method : GET
  * url : /users/profiles/duplicate/{nickname}
  * cookie : access-token, refresh-token
  * param : -
  * return : boolean

### 프로필 생성

  * method : POST
  * url : /users/profile
  * cookie : access-token, refresh-token
  * param : nickname, introduce, category_id_array
  * return : result, message

### 프로필 요청

  * method : GET
  * url : /users/profile
  * cookie : access-token, refresh-token
  * param : -
  * return : nickname, introduce, category_id_array, access-token

### 프로필 수정

  * method : PATCH
  * url : /users/profile
  * cookie : access-token, refresh-token
  * param : introduce, category_id_array
  * return : -

### 비밀번호 찾기

  * method : POST
  * url : /users/profile/password
  * cookie : access-token, refresh-token
  * param : -
  * return : boolean


## Auth

### 기본 로그인

  * method : POST
  * url : /auth/login/default
  * param : uid(email), password
  * return : access-token, refresh-token

### 구글 로그인

  * method : POST
  * url : /auth/login/google
  * return : google login url

### 가입 요청

  * method : POST
  * url : /auth/join
  * cookie : access-token, refresh-token
  * param : password, socialYn
  * return : -


## Book

### Insert

  * method : POST
  * url : /books/insert
  * cookie : access-token, refresh-token
  * param : title, author, publisher, translator, publish_date, image_url, description, category_id
  * return : -

### Book Search

  * method : GET
  * url : /books/{keyword}
  * cookie : access-token, refresh-token
  * param : path variable
  * return : book_array(title, author, publisher, image_url)


## Home

### Suggestion

  * method : POST
  * url : /home/suggestion
  * cookie : access-token, refresh-token
  * param : suggestion_type[new_book | best_seller | recommend]
  * return : book_array(title, author, publisher, translator, publish_date, image_url, description, category_name)


## Feed

### 게시물 작성

  * method : POST
  * url : /users/feed
  * cookie : access-token, refresh-token
  * param : uid, book_id, report
  * return : true

### 게시물 목록

  * method : GET
  * url : /users/feeds
  * cookie : access-token, refresh-token
  * param : -
  * return : feed_array(title, author, publisher, translator, publish_date, image_url, description, category_name, report)

### 게시물 수정

  * method : PATCH
  * url : /users/feed
  * cookie : access-token, refresh-token
  * param : feed_id, report
  * return : true

### 게시물 삭제

  * method : DELETE
  * url : /users/feed
  * cookie : access-token, refresh-token
  * param : feed_id
  * return : true


## Comment

### 댓글 작성

  * method : POST
  * url : /users/comments
  * cookie : access-token, refresh-token
  * param : feed_uid, feed_id, comment
  * return : true

### 답글 작성

  * method : POST
  * url : /users/comments
  * cookie : access-token, refresh-token
  * param : feed_uid, feed_id, comment_group, comment
  * return : true

### 댓글 목록

  * method : GET
  * url : /users/comments
  * cookie : access-token, refresh-token
  * param : feed_uid, feed_id
  * return : comment_array(comment_group, comment_type, comment_uid, write_date, comment, comment_like)

### 댓글 수정

  * method : PATCH
  * url : /users/comments
  * cookie : access-token, refresh-token
  * param : feed_uid, feed_id, comment_group, comment_type, comment
  * return : true

### 댓글 삭제

  * method : DELETE
  * url : /users/comments
  * cookie : access-token, refresh-token
  * param : feed_uid, feed_id, comment_group, comment_type
  * return : boolean


## User Relation

### 추천

  * method : POST
  * url : /users/relation/recommend
  * cookie : access-token, refresh-token
  * param : -
  * return : array(uid)

### 목록 보기
  * method : GET
  * url : /users/relation
  * cookie : access-token, refresh-token
  * param : relationType(FOLLOW/BLACK_LIST)
  * return : array(uid)

### 생성
  * method : POST
  * url : /users/relation
  * cookie : access-token, refresh-token
  * param : relationUser, relationType(FOLLOW/BLACK_LIST)
  * return : -

### 삭제

  * method : DELETE
  * url : /users/relation
  * cookie : access-token, refresh-token
  * param : relation_user
  * return : -