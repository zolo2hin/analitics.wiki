#### Projects:
* [GET: /api/projects](#get-apiprojects) 
* [GET: /api/projects/{id}](#get-apiprojectsid) 
* [GET: /api/projects/{id}/sites](#get-apiprojectsidsites) 
* [GET: /api/projects/{id}/statistics/summary](#get-apiprojectsidstatisticssummary)
* [GET: /api/projects/{id}/statistics/details](#get-apiprojectsidstatisticsdetails)
#### Sites:
* [GET: /api/sites](#get-apisites)
* [GET: /api/sites/{id}](#get-apisitesid) 
* [GET: /api/sites/{id}/campaigns](#get-apisitesidcampaigns) 
* [GET: /api/sites/{id}/statistics/summary](#get-apisitesidstatisticssummary)
* [GET: /api/sites/{id}/statistics/details](#get-apisitesidstatisticsdetails) 
* [PUT: /api/sites/{id}/statistics](#put-apisitesidstatistics) 
#### Campaigns:
* [GET: /api/campaigns](#get-apicampaigns)
* [GET: /api/campaigns/{id}](#get-apicampaignsid)
* [GET: /api/campaigns/{id}/statistics/summary](#get-apicampaignsidstatisticssummary)
* [GET: /api/campaigns/{id}/statistics/details](#get-apicampaignsidstatisticsdetails)

---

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

## `GET`: /api/projects/{id}/sites

Получение списка сайтов в проекте.

#### Response 

Список сайтов проекта.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID сайта|
|caption|Доменное имя сайта|

## `GET`: /api/projects/{id}/statistics/summary

Получение суммы всех статистик по всем кампаниям проекта за указанный период.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Объект с суммой статистик по кампаниям проекта.

#### Responsed item

| Parameter | Description |
|-|-|
|cost|Потраченная сумма(руб.)|
|views|Кол-во просмотров рекламных объявлений за период|
|clicks|Кол-во кликов по рекламе за период|


## `GET`: /api/projects/{id}/statistics/details

Получение почасовой статистики по всем кампаниям проекта за указанный период.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID проекта|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Массив объектов с суммой статистик по кампаниям проекта.

#### Responsed item

| Parameter | Description |
|-|-|
|time|Время, за которое предоставляется стастистика (UTC)|
|statistics[cost]|Потраченная сумма(руб.)|
|statistics[views]|Кол-во просмотров рекламных объявлений за период|
|statistics[clicks]|Кол-во кликов по рекламе за период|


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

## `GET`: /api/sites/{id}/campaigns

Получение списка кампаний отдельного сайта.

#### Response 

Список кампаний сайта.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID кампании|
|caption|Заголовок кампании|

## `GET`: /api/sites/{id}/statistics/summary

Получение суммы всех статистик по всем кампаниям, принадлежащим сайту, за указанный период.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Объект с суммой статистик по кампаниям сайта.

#### Responsed item

| Parameter | Description |
|-|-|
|cost|Потраченная сумма(руб.)|
|views|Кол-во просмотров рекламных объявлений за период|
|clicks|Кол-во кликов по рекламе за период|

## `GET`: /api/sites/{id}/statistics/details

Получение почасовой статистики по всем кампаниям, принадлежащим сайту, за указанный период.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Массив объектов с суммой статистик по кампаниям сайта.

#### Responsed item

| Parameter | Description |
|-|-|
|time|Время, за которое предоставляется стастистика (UTC)|
|statistics[cost]|Потраченная сумма(руб.)|
|statistics[views]|Кол-во просмотров рекламных объявлений за период|
|statistics[clicks]|Кол-во кликов по рекламе за период|


## `PUT`: /api/sites/{id}/statistics

Обновление информации о заказах на сайте.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|
|date*|Дата для обновления информации|

#### Request body

| Parameter | Description |
|-|-|
|calls|Количество звонков за день|
|mails|Количество писем за день|
|orders|Количество заказов за день|

#### Response

Null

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



## `GET`: /api/campaigns/{id}/statistics/details

Получение почасовой статистики по кампании за указанный период.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID кампании|
|from*|Дата начала периода в формате 'YYYY-mm-dd'|
|to|Дата окончания периода (опционально для периода больше 1 дня)|

#### Response

Массив объектов с суммой статистик по кампании.

#### Responsed item

| Parameter | Description |
|-|-|
|time|Время, за которое предоставляется стастистика (UTC)|
|statistics[cost]|Потраченная сумма(руб.)|
|statistics[views]|Кол-во просмотров рекламных объявлений за период|
|statistics[clicks]|Кол-во кликов по рекламе за период|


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