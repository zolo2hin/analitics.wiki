#### Projects:
* [GET: /api/projects](#get-apiprojects) 
* [GET: /api/projects/{id}](#get-apiprojectsid) 
* [GET: /api/projects/{id}/sites](#get-apiprojectsidsites) 
* [GET: /api/projects/{id}/statistics/summary](#get-apiprojectsidstatisticssummary)
* [GET: /api/projects/{id}/statistics/details](#get-apiprojectsidstatisticsdetails)
#### Sites:
* [GET: /api/sites](#get-apisites)
* [POST: /api/sites](#post-apisites)
* [GET: /api/sites/{id}](#get-apisitesid) 
* [DELETE: /api/sites/{id}](#delete-apisitesid)
* [GET: /api/sites/{id}/campaigns](#get-apisitesidcampaigns) 
* [POST: /api/sites/{id}/orders](#post-apisitesidorders)
* [POST: /api/sites/{id}/costs](#post-apisitesidcosts)
* [GET: /api/sites/{id}/statistics/summary](#get-apisitesidstatisticssummary)
* [GET: /api/sites/{id}/statistics/details](#get-apisitesidstatisticsdetails)
* [PUT: /api/sites/{id}/statistics](#put-apisitesidstatistics)
#### Campaigns:
* [GET: /api/campaigns](#get-apicampaigns)
* [POST: /api/campaigns](#post-apicampaigns)
* [GET: /api/campaigns/{id}](#get-apicampaignsid)
* [DELETE: /api/campaigns/{id}](#delete-apicampaignsid)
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
|calls|Кол-во звонков с сайтов проекта|
|emails|Кол-во писем с сайтов проекта|
|orders|Кол-во заказов с сайтов проекта|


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
|statistics[calls]|Кол-во звонков с сайтов проекта|
|statistics[emails]|Кол-во писем с сайтов проекта|
|statistics[orders]|Кол-во заказов с сайтов проекта|

## `GET`: /api/sites

Получение списка существующих сайтов.

#### Response 

Список сайтов.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID сайта|
|project_id|ID проекта, которому принадлежит сайт|
|domain| Доменное имя сайта|

## `POST`: /api/sites/

Добавление нового сайта.

#### Request body

| Parameter | Description |
|-|-|
|project_id|ID проекта, к которому относится сайт|
|domain|Доменное имя сайта|

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID созданного сайта|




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
|project_id|ID проекта, которому принадлежит сайт|
|domain|Доменное имя сайта|

## `DELETE`: /api/sites/{id}

Удаление сайта

## `GET`: /api/sites/{id}/campaigns

Получение списка кампаний отдельного сайта.

#### Response 

Список кампаний сайта.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID кампании|
|caption|Заголовок кампании|




## `POST`: /api/sites/{id}/orders

Добавление нового заказа(ов) к сайту.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|

#### Request body

| Parameter | Description |
|-|-|
|count|Количество заказов (опционально; позволяет создать заказ с количеством более 1) |
|comment|Комментарий к заказу (опционально)|
|time|Время заказа в формате `Y-m-d H:i:s` (опционально; по умолчанию будет установлено текущее время)|

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID добавленного заказа|



## `POST`: /api/sites/{id}/costs

Добавление новой записи о произвольном расходе по сайту.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|

#### Request body

| Parameter | Description |
|-|-|
|cost|Сумма расхода |
|comment|Комментарий к записи|
|time|Время расхода в формате `Y-m-d H:i:s` (опционально; по умолчанию будет установлено текущее время)|

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID добавленной записи о расходе|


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
|emails|Кол-во писем с сайта за период|
|calls|Кол-во звонков с сайта за период|
|orders|Кол-во заказов с сайта за период|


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
|statistics[emails]|Кол-во писем с сайта за период|
|statistics[calls]|Кол-во звонков с сайта за период|
|statistics[orders]|Кол-во заказов с сайта за период|



## `PUT`: /api/sites/{id}/statistics

Редактирование информации о статистике сайта за указанный день.

#### Query parameters

| Parameter | Description |
|-|-|
|id*|ID сайта|
|date*|Дата для изменения статистики |

#### Request body

| Parameter | Description |
|-|-|
|orders|Количество заказов за указанный в date день |

#### Responsed item





## `GET`: /api/campaigns

Получение списка кампаний для сайтов.

#### Response 

Список кампаний.

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID кампании|
|site_id|ID сайта, которому принадлежит кампания|
|caption|Заголовок кампании|


## `POST`: /api/campaigns/

Добавление новой кампании.

#### Request body

| Parameter | Description |
|-|-|
|site_id|ID сайта, к которому относится кампания|
|caption|Название кампании|
|type|Тип кампании (direct,adwords) |
|key|Идентификатор кампании в соответствующей типу системе|

#### Responsed item

| Parameter | Description |
|-|-|
|id|ID созданной кампании|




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

## `DELETE`: /api/campaigns/{id}

Удаление кампании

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
