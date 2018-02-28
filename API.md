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

/api/v1/auth/login - авторизация POST 
/api/v1/decks/get - все деки GET
/api/v1/deck/$id/lessons - доступные уроки GET

/api/v1/auth/logout - выход POST [Не уверен]
/api/v1/deck/$id/reviews - доступные повторы GET(edited)


## Работа с гардеробом
### Получение гардероба
#### _GET_ `/api/user/:uId/wardrobe`

Возвращает `[]` если пользователь не найден либо гардероб пустой. В противном случае информацию о гардеробе в JSON виде.

Например:
`/api/user/596cade9dccd6f1034ea4ca6/wardrobe` - Вернёт гардероб пользователя с id 596cade9dccd6f1034ea4ca6

### Добавление вещи в гардероб
#### _PUT_ `/api/user/:uId/wardrobe`

Добавляет пользователю в гардероб вещь, Id которой пришёл в теле(Body\raw) запроса.

### Удаление вещи из гардероба
#### _DELETE_ `/api/user/:uId/wardrobe`

Удаляет пользователю вещь из гардероба, если она есть, Id которой пришёл в теле(Body\raw) запроса.

## Пол
#### _PUT_ `/api/user/:uId/gender`

Устанавливает пользователю с заданным id пол, буква которого пришла в теле(Body\raw) запроса.

Пол - `gender` - char. Принимает **f**emale, **m**ale _(Пользователю нельзя выставить пол **u**nisex)_. Если не один из полов не задан - подставляет стандартный UNDEFINED пол.

## Предпочитаемая погода
#### _PUT_ `/api/user/:uId/weather`

Устанавливает пользователю с заданным id пол, буква которого пришла в теле(Body\raw) запроса.

Принимает **h**ot, **n**eutral, **c**old. Если не один из полов не задан - подставляет стандартную UNDEFINED погоду.

## Имя
#### _PUT_ `/api/user/:uId/name`

Устанавливает пользователю с заданным id имя, которое пришло в теле(Body\raw) запроса.

## Авторизация
#### _POST_ `/api/user/auth`

На данный момент принимает JSON вида:
```json
{ "googleToken": "tokenExampleTokenExample" }
```
Возвращает новый либо уже существующий класс User.
```json
{
 "id": "59676a66528604000400b956",
 "name": "sadsadsadads",
 "googleUid": "107337466418942739999",
 "googleAvatarURL": "https://lh6.googleusercontent.com/-fA6HCSv27Co/AAAAAAAAAAI/AAAAAAAAFSs/EbejcoA73KU/photo.jpg",
 "facebookUid": "",
 "gender": "m",
 "preferredWeather": "h",
 "token": "1075286157"
}
```    