# "Timeout and Repeat" (Таймаут и Повторение)

## Описание
Шаблон "Timeout and Repeat" используется в распределенных системах для обработки ситуаций, когда сервисы не отвечают или отвечают слишком медленно. Если сервис не получает ответа в течение установленного времени, он может автоматически повторить запрос. Этот шаблон повышает надежность системы, особенно при разработке архитектуры микросервисов, где временные задержки или недоступность сервиса являются обычным делом.

## Диаграмма с RabbitMQ
Ниже приведен код PlantUML, отражающей интеграцию RabbitMQ в [систему](https://plantuml.github.io/plantuml-core/raw.html?XLNBRXD95DtNLrprXfNv01OZZHC4qYGYGyA2PSSkx5QQRazrcp0Q8Tb40IH0R92OLMRc3uoXYPtOoIzK_T6SMrNkXsDWqPRhrhclSnzrY_IPlZOZNUYl-2xnBVLC5sJ6vYN-N9eFf6UaB_ILNkXh_2xnJN6UYUmeIWQX2f-IafqyJ7gnfBy4KJli7FLKEaowMscSAjeBOtbFIPdmNQgwKZdv_a15IMzrywjIwR6xQCUm85w8ceTkc8U7ORRPmKxKw-UFPHodnsikVkk7Hz5FZVynbCCVM6x7GxbcruiscRtrFKOX7ECmXVZAYXRC9E7899lt5hfWE9Z7ZQXOtOeZcUGrGTABakUrSx2R9caSvNtQb-fPr941XHcjX7NW0quYQy2Sg0xQbd7qJAe_6x2Li0vy6EOeOGFcH8tOTcXFoMxKoRdezVXsIdaTlv_3H9P7dGQub3RyGptpz3IZu0jFcoYR9zWDeuIs_T750CbskmQvfy91lucneWQe32Ph8bcU0IbSIu6VmyCet_sTsYezaieJv6G_Q1KqojHyqESGp8NFhjNwnPMTxb1m_-1WZt0_iUfNPXm8TyUeiXS0rF_QbYlCo8nR3gmlO7uMY19cTImDhB7ryD4s0NNDIdfYNY6Y1hgR7YVGA5DZB_-O4_qP2Som6AmAT_GOLZwRjtQFp0CXVEkr50_LkeN_03u73HEzT8d1a3uFHDcAhLW-kQ5r1gzk8NdoU5rzPKBWTUBsL21ybsvsV0Oayp9P6I5RaBaDUwc_8F0ItneEeExpSCglBKqee7bNYvj32jRrobGsQDPZHeLkwFeKRcesWztejvgd3UhMAQlxXUy9QnYepUccs7q7ezukzudjOgvuNP6xp0-IDVAfQbvoTSVYUsjE0r75s_BHPru7JM9ERQsMpOVgPWRL_A_rj_xeg4R7NkDTuwUjC6_CIM3dyIFtRDKBgyKzikkwGDu-EP6akIJRK9G-gMQQgkQoCpstGKtXh30loH9qGHWGk-Lj9fVc7IUkvuHXiUF9tCBGwc4OML9h2yBD5XTWoacxLmHlz8Jd6hPEhPcb7Omv6tAFzm91BAi9rRFRfF-62Z_g78HjMfzVGGVf00Mu-xpJnwgLLJZeiHaOOfE8U05R8x0tCYUM-_ELROAP2J7JVZuB1lFVRuZSSiBt5ymi3eLb69lgjf19bvZS_m40):

```plantuml
@startuml
' Определение стиля и компоновки
skinparam rectangle {
  BackgroundColor PaleGreen
  BorderColor SpringGreen
  ArrowColor Black
}

skinparam database {
  BackgroundColor LightYellow
  BorderColor Khaki
  ArrowColor Black
}

skinparam queue {
  BackgroundColor LightBlue
  BorderColor Blue
  ArrowColor Black
}

' Определение псевдонимов для элементов
rectangle Client
rectangle nginx
rectangle "Monolith Service" as Monolith
rectangle "Orders Service" as Orders
rectangle "Delivery Service" as Delivery
rectangle "Rating Service" as Rating
rectangle "ML Predictor Service" as MLPredictor
rectangle "Statistic Service" as Statistic
rectangle "Redis Client Service" as RedisClient

database "Main Database" as MainDB
database "Graph Database" as GraphDB
database "Statistics Database" as StatsDB

queue "RabbitMQ Broker" as RabbitMQ

' Определение связей
Client --> nginx : "HTTP запрос"
nginx --> Monolith : "Реверс-прокси"
Monolith --> MainDB : "CRUD операции"
Monolith -down-> RabbitMQ : "Публикация событий"

Orders -right-> RabbitMQ : "Создан заказ"
Delivery -left-> RabbitMQ : "Обновления доставки"
Rating -right-> RabbitMQ : "Отправлен рейтинг"

RabbitMQ -up-> Orders : "Очередь заказов"
RabbitMQ -up-> Delivery : "Очередь доставок"
RabbitMQ -up-> Rating : "Очередь рейтингов"
RabbitMQ -up-> Statistic : "Очередь статистики"
RabbitMQ -up-> MLPredictor : "Очередь предсказаний"

MLPredictor --> GraphDB : "Запрос данных"
Statistic --> StatsDB : "Сохранение статистики"
RedisClient --> MainDB : "Доступ к кешу"

' Добавление примечаний
note right of RabbitMQ
  RabbitMQ действует как центральный брокер
  для разделения сервисов и асинхронной
  коммуникации. Использование Topic Exchange
  для гибкой маршрутизации на основе множества критериев.
end note
@enduml
```

## Сервисы, Связанные Через Очереди
Сервисы, которые обрабатывают операции, которые могут быть выполнены асинхронно и не требуют мгновенного выполнения других сервисов, должны быть связаны через очереди. Например, сервисы Orders, Delivery и Rating будут функционировать более эффективно, если будут использовать декуплирование и смогут обрабатывать запросы без ожидания синхронного ответа.

## Тип Используемого Exchange
Topic Exchange наиболее подходит для данного сценария, так как он позволяет маршрутизировать сообщения в очереди на основе совпадения шаблона маршрутизации с ключом маршрутизации.

## Возможности Масштабирования
Введение RabbitMQ позволяет горизонтально масштабировать систему, добавляя больше потребителей для параллельной обработки сообщений. Это также обеспечивает балансировку нагрузки и устойчивость к сбоям, позволяя системе обрабатывать больший объем нагрузки и поддерживать доступность даже при частичных сбоях системы.

## Топология "Replication" Queue в RabbitMQ
RabbitMQ предлагает функцию "Mirrored Queues" для репликации, которая обеспечивает сохранность сообщений по всему кластеру брокеров, защищая от сбоев узлов и гарантируя отсутствие потери сообщений.