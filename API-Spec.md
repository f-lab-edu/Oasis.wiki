## 기본 옵션

* prefix : /api/{version}/
* data-type : json

## Account

### 중복 체크

  * method : GET
  * url : /account/duplicate/{email | nickname}
  * param : email, nickname
  * return : true, false

### 가입 요청

  * method : POST
  * url : /account/join
  * param : email, nickname, password(encryption), introduce, category_id_array
  * return : access-token, refreh-token

### 가입 요청(Social API)

  * method : POST
  * url : /account/join/social
  * param : email, nickname, introduce, category_id_array
  * return : access-token, refreh-token

### 정보 요청

  * method : POST
  * url : /account/info
  * param : email, access-token
  * return : nickname, introduce, category_id_array, access-token

### 정보 수정

  * method : PATCH
  * url : /account/modify
  * param : email, introduce, category_id_array, access-token
  * return : -

### 비밀번호 찾기

  * method : POST
  * url : /account/find
  * param : access-token, email
  * return : true, false


## Auth

### 기본 로그인

  * method : POST
  * url : /auth/login
  * param : email, password(encryption)
  * return : access-token, refresh-token

### token 인증

  * method : POST
  * url : /auth/token
  * param : access-token
  * return : true, false

### token 재발급

  * method : POST
  * url : /auth/token/refresh
  * param : access-token, refresh-token
  * return : access-token, refresh-token


## Book

### Insert

  * method : POST
  * url : /book/insert
  * param : access-token, title, author, publisher, translator, publish_date, image_url, description, category_id
  * return : -

### Book Search

  * method : POST
  * url : /book/search
  * param : access-token, title
  * return : book_array(title, author, publisher, image_url)


## Home

### Suggestion

  * method : POST
  * url : /home/suggestion
  * param : access-token, suggestion_type[new_book | best_seller | recommend]
  * return : book_array(title, author, publisher, translator, publish_date, image_url, description, category_name)


## Feed

### 게시물 목록

  * method : POST
  * url : /feed/{all | interest | user}
  * param : access-token, email
  * return : feed_array(title, author, publisher, translator, publish_date, image_url, description, category_id, report)

### 게시물 수정

  * method : PATCH
  * url : /feed/update
  * param : access-token, post_id, report
  * return : -

## Follow

### 추천

  * method : POST
  * url : /follow
  * param : access-token, email
  * return : user_array(email[hidden], nickname, avatar_url)

### 팔로잉

  * method : POST
  * url : /follow/add
  * param : access-token, my_email, following_email
  * return : -

### 팔로잉 취소

  * method : POST
  * url : /follow/remove
  * param : access-token, my_email, following_email
  * return : -

### 추천 제외 목록

  * method : POST
  * url : /follow/no_suggest
  * param : access-token, email
  * return : user_array(email[hidden], nickname, avatar_url)

### 추천 제외 추가

  * method : POST
  * url : /follow/no_suggest/add
  * param : access-token, my_email, suggested_user_email
  * return : -

### 추천 제외 삭제

  * method : POST
  * url : /follow/no_suggest/remove
  * param : access-token, my_email, suggested_user_email
  * return : -


## Black List

### 차단 목록

  * method : POST
  * url : /black_list
  * param : access-token, email
  * return : user_array(email[hidden], nickname, avatar_url)

### 차단 목록 추가

  * method : POST
  * url : /black_list/add
  * param : access-token, my_email, black_list_email
  * return : -

### 차단 목록 삭제

  * method : DELETE
  * url : /black_list/remove
  * param : access-token, my_email, black_list_email
  * return : -