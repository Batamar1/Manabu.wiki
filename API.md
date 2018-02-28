# Manabu API.
## API для работы с пользователем.
### Авторизация
#### _POST_ `/api/v1/auth/login`

Отправляет токен или что-нибудь, как я с этим разберусь.

### Выход из аккаунта
#### _POST_ `/api/v1/auth/logout`

Что-то будет так же позже, как запилим авторизацию.

## API для работы с колодами.
### Получение всех колод
#### _GET_`/api/v1/decks/get`

Опять же, в процессе.


### Получение уроков из определённой колоды
#### _GET_`/api/v1/deck/**{id}**/lessons`

`{
  "_id":1,
  "deck_name":"Название колоды",
  "levels":{
    "1":{
      "items":{
        "id1":{
          "item_name":"ООП",
          "description":"Описание",
          "mnemonic":"Мнемоника"
        }
      }
    }
  }
}`

/api/v1/auth/login - авторизация POST 
/api/v1/decks/get - все деки GET
/api/v1/deck/$id/lessons - доступные уроки GET

/api/v1/auth/logout - выход POST [Не уверен]
/api/v1/deck/$id/reviews - доступные повторы GET