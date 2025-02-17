# YaPX API

## Auth
`[POST] /api/auth/signup [email, nickname, name, password]`

`[POST] /api/auth/signin/credentials - вход по email, password`

`[GET] /api/auth/signin/[provider] - oAuth init`

`[POST] /api/auth/signin/[provider]/callback - oAuth callback`

`[GET] /api/auth/me - получить свой профиль`

## Users
`[GET] /api/users?limit=25&offset=0 получить публичный список пользователей (без мыла и пароля)`

`[GET] /api/users/[uuid] получить публичный профиль`

`[GET] /api/users/[uuid]/liked?limit=25&offset=0 получить лайкнутые посты`

`[GET] /api/users/[uuid]/saved?limit=25&offset=0 получить сохраненные посты пользователя (только свои)`

`[GET] /api/users/[uuid]/followers?limit=25&offset=0 подписчики`

`[GET] /api/users/[uuid]/followed?limit=25&offset=0 подписки`

`[PUT] /api/users/[uuid]/follow - подписаться.`

`[DELETE] /api/users/[uuid]/follow - отписаться.`

`[DELETE] /api/users/[uuid]/removefollow - удалить из подписчиков.`

## Posts
`[GET] /api/posts?limit=25&offset=0 - получить список постов`

`[GET] /api/posts/[uuid] - получит пост по UUID`

`[POST] /api/posts - создать новый пост или ответ на пост {text, reply_to_post_id?, [attachmet_id]}`

`[PATCH] /api/posts/[uuid] - (требуется авторство) {text}`

`[DELETE] /api/posts/[uuid] - удалить пост (требуется авторство)`

`[PUT] /api/posts/[uuid]/like - поставить лайк`

`[DELETE] /api/posts/[uuid]/like - снять лайк`

`[PUT] /api/posts/[uuid]/save - сохранить в избранное`

`[DELETE] /api/posts/[uuid]/save - удалить из избранного`


## Attachments
`[POST] /api/attachmets - загрузить файл, возвращает file_id который нужно присоединить к посту или аватару. НЕ РЕАЛИЗОВАНО.`