## Авторизация

Для авторизации приложения используется механизм JWT токенов. При каждом запросе к API должен передаваться HTTP-заголовок `user_token`, содержащий JWT токен, процесс получения которого подробно описан ниже.


## Стандарты запросов

### Примеры запросов основных действий

* `GET`: /units - получить список элементов раздела `units`
* `POST`: /units - добавить элемент в раздел `units`
* `GET`: /units/1 - получить информацию элемента с `id=1` раздела `units`
* `POST` `PUT`: /units/1 - обновить информацию элемента с `id=1` раздела `units`
* `DELETE`: /units/1 - удалить элемент с `id=1` из раздела `units`

### URL и Request body

В GET запросах доступна передача параметров только в URL в виде Query String, в то время, как в других запросах  

### Пример успешного ответа
1. Для одного объекта
```
{
    data: {
        id: 1,
        caption: 'First item'
    }
}
```

2. Для группы объектов
```
{
    data: [
        {
            id: 1,
            caption: 'First item'
        }, {
            id: 2,
            caption: 'Second item'
        }
    ]
}
```

### Пример ошибки
```
{
    errors: [
        {
            message: 'Invalid token'
        }
    ]
}
```


## Доступные запросы

### `POST`: /api/users/auth

#### Request body

| Parameter | Description |
|-|-|
|identification*|Логин или email|
|password*|string|

#### Responsed item

| Parameter | Description |
|-|-|
|id| ID пользователя|
|token|JWT токен|

---
### `GET`: /api/projects

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID проекта|
|caption|Заголовок проекта|
|icon|Иконка проекта|

---
### `GET`: /api/projects/{id}

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID проекта|
|caption|Заголовок проекта|
|icon|Иконка проекта|
|campaigns|Список кампаний проекта|

---
### `GET`: /api/projects/{id}/stat

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Responsed item

| Parameter | Description |
|-|-|
|amount|Потраченная сумма(руб.)|
|views|Кол-во просмотров рекламных объявлений за период|
|clicks|Кол-во кликов по рекламе за период|
|calls|Кол-во звонков за период|
|orders|Кол-во заявок за период|

---
### `PUT`: /api/projects/{id}/stat

Обновление информации в статистике проекта.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|
|from*|Дата начала периода|
|to|Дата окончания периода(опционально для периода больше 1 дня)|

#### Request body

| Parameter | Description |
|-|-|
|orders|Количество заказов за период|