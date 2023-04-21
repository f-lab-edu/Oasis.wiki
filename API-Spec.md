## 기본 옵션

* prefix : /api
* data-type : json


## Account

### 중복 체크

  * method : GET
  * url : /account/duplicate/{email | nickname}
  * param : email, nickname
  * return : true, false

### 가입 요청

  * method : POST
  * url : /account/join/default
  * param : email, nickname, password(encryption), introduce, category_id_array
  * return : -

### 가입 요청(Social API)

  * method : POST
  * url : /account/join/social
  * param : email, nickname, introduce, category_id_array
  * return : -

### 정보 요청

  * method : POST
  * url : /account/info
  * cookie : access-token, refresh-token
  * param : email
  * return : nickname, introduce, category_id_array, access-token

### 정보 수정

  * method : PATCH
  * url : /account/modify
  * cookie : access-token, refresh-token
  * param : email, introduce, category_id_array, access-token
  * return : -

### 비밀번호 찾기

  * method : POST
  * url : /account/find
  * cookie : access-token, refresh-token
  * param : email
  * return : true, false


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
  * url : /feeds/{uid}
  * cookie : access-token, refresh-token
  * param : book_id, report
  * return : -

### 게시물 목록

  * method : GET
  * url : /feeds/{uid}
  * cookie : access-token, refresh-token
  * param : path variable
  * return : feed_array(title, author, publisher, translator, publish_date, image_url, description, category_name, report)

### 게시물 수정

  * method : PATCH
  * url : /feeds/{uid}/{feed_id}
  * cookie : access-token, refresh-token
  * param : report
  * return : -

### 게시물 삭제

  * method : DELETE
  * url : /feeds/{uid}/{feed_id}
  * cookie : access-token, refresh-token
  * param : -
  * return : -


## Comment

### 댓글 작성

  * method : POST
  * url : /comments/{uid}/{feed_id}
  * cookie : access-token, refresh-token
  * param : comment_uid, comment
  * return : -

### 답글 작성

  * method : POST
  * url : /comments/{uid}/{feed_id}/{comment_group}
  * cookie : access-token, refresh-token
  * param : comment
  * return : -

### 댓글 목록

  * method : GET
  * url : /comments/{uid}/{feed_id}
  * cookie : access-token, refresh-token
  * param : path variable
  * return : comment_array(comment_group, comment_type, comment_uid, write_date, comment, comment_like)

### 댓글 수정

  * method : PATCH
  * url : /comments/{uid}/{feed_id}/{comment_group}/{comment_type}
  * cookie : access-token, refresh-token
  * param : comment
  * return : -

### 댓글 삭제

  * method : DELETE
  * url : /comments/{uid}/{feed_id}/{comment_group}/{comment_type}
  * cookie : access-token, refresh-token
  * param : -
  * return : -


## Follow

### 추천

  * method : POST
  * url : /follow
  * cookie : access-token, refresh-token
  * param : email
  * return : user_array(email[hidden], nickname, avatar_url)

### 팔로잉

  * method : POST
  * url : /follow/add
  * cookie : access-token, refresh-token
  * param : uid, relation_user
  * return : -

### 팔로잉 취소

  * method : DELETE
  * url : /follow/remove
  * cookie : access-token, refresh-token
  * param : uid, relation_user
  * return : -


## Black List

### 차단 목록

  * method : POST
  * url : /black_list
  * cookie : access-token, refresh-token
  * param : email
  * return : user_array(uid, nickname, avatar_url)

### 차단 목록 추가

  * method : POST
  * url : /black_list/add
  * cookie : access-token, refresh-token
  * param : uid, relation_user
  * return : -

### 차단 목록 삭제

  * method : DELETE
  * url : /black_list/remove
  * cookie : access-token, refresh-token
  * param : uid, relation_user
  * return : -