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


## `GET`: /api/sites

Получение списка существующих сайтов.

#### Response 

Список сайтов.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID сайта|
|domain| Доменное имя сайта|



## `GET`: /api/sites/{id}

Получение детальной информации о сайте.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|

#### Response

Объект с информацией о сайте.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID сайта|
|domain|Доменное имя сайта|



## `GET`: /api/campaigns

Получение списка кампаний для сайтов.

#### Response 

Список кампаний.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID кампании|
|caption|Заголовок кампании|



## `GET`: /api/campaigns/{id}

Получение детальной информации о кампании.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID кампании|

#### Response

Объект с информацией о сайте.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID кампании|
|caption|Заголовок кампании|
|site_id|ID сайта, которому принадлежит кампания|
|type|Тип кампании|
|num|Номер кампании в системе статистики|


## `GET`: /api/campaigns/{id}/statistics/summary

Получение суммы всех статистик по отдельной кампании за указанный период.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID кампании|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Объект с суммой статистик по кампании.

#### Responsed item

| Parameter | Description |
|-|-|
|cost|Потраченная сумма(руб.)|
|views|Кол-во просмотров рекламных объявлений за период|
|clicks|Кол-во кликов по рекламе за период|



---

---

---

дальше еще не заполнил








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