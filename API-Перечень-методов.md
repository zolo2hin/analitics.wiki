## `POST`: /api/users/auth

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
## `GET`: /api/projects

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID проекта|
|caption|Заголовок проекта|
|icon|Иконка проекта|

---
## `GET`: /api/projects/{id}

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
## `GET`: /api/projects/{id}/stat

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