## `POST`: /api/users/auth

Аутентификация пользователя.

#### Request body

| Parameter | Description |
|-|-|
|username*|Логин пользователя|
|password*|Пароль пользователя|

#### Response

Объект, содержащий JWT токен, который должен использоваться в каждом запросе к серверу (в качестве http-заголовка `User-Token`).

#### Responsed item

| Parameter | Description |
|-|-|
|id| ID пользователя|
|token|JWT токен|

## `GET`: /api/projects

Получение существующих проектов.

#### Response 

Список проектов.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID проекта|
|caption|Заголовок проекта|
|icon|Иконка проекта|


## `GET`: /api/projects/{id}

Получение детальной информации о проекте.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|

#### Response

Объект с информацией о проекте.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID проекта|
|caption|Заголовок проекта|
|icon|Иконка проекта|
|campaigns|Список кампаний проекта|


## `GET`: /api/projects/{id}/stat

Получение статистики о проекте

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Объект с информацией о статистике за указанный период.

#### Responsed item

| Parameter | Description |
|-|-|
|amount|Потраченная сумма(руб.)|
|views|Кол-во просмотров рекламных объявлений за период|
|clicks|Кол-во кликов по рекламе за период|
|orders|Кол-во обращений за период|
|leads|Кол-во заявок за период|


## `PUT`: /api/projects/{id}/stat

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

#### Response

Null