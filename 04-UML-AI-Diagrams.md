# UML-диаграммы (сгенерированные ИИ)

В данном разделе представлены расширенные диаграммы и сценарии, сгенерированные с помощью ИИ-агентов.

## 1. Детальные сценарии вариантов использования (Use Cases)
### UC-1: Старт поездки
* **Предусловия:** Пользователь авторизован, на счету достаточно средств, самокат доступен.
* **Основной поток:**
  1. Пользователь сканирует QR-код.
  2. Система распознает ID самоката.
  3. Система проверяет статус самоката.
  4. Система блокирует средства.
  5. Система отправляет команду на разблокировку.
  6. Самокат разблокирован, таймер запущен.
* **Альтернативный поток:** Самокат неисправен -> Система выводит ошибку.
* **Постусловия:** Поездка активна.

### UC-2: Завершение поездки
* **Предусловия:** Активная поездка.
* **Основной поток:**
  1. Пользователь нажимает <Завершить>.
  2. Система запрашивает геолокацию.
  3. Система проверяет разрешенную зону.
  4. Система блокирует колеса.
  5. Система рассчитывает стоимость и списывает деньги.
* **Альтернативный поток (Вне зоны):** Система добавляет штраф.
* **Постусловия:** Поездка завершена, чек сформирован.

### UC-3: Управление парком
* **Предусловия:** Пользователь авторизован как Оператор.
* **Основной поток:**
  1. Оператор открывает список самокатов.
  2. Выбирает самокат для перевода в статус "В ремонте".
  3. Система обновляет статус в БД.
* **Постусловия:** Самокат недоступен для аренды.

## 2. Диаграмма компонентов (Component Diagram)

```plantuml
@startuml
package "Mobile App" {
  [iOS/Android Client]
}
package "Backend" {
  [API Gateway] as API
  [Ride Service] as Ride
  [Billing Service] as Billing
  [Fleet Service] as Fleet
  API --> Ride
  API --> Billing
  API --> Fleet
}
database "PostgreSQL" as DB
queue "Message Broker" as MQ
Ride --> DB
Billing --> DB
Fleet --> DB
Ride --> MQ : Событие RideFinished
MQ --> Billing : Расчет
@enduml
```

## 3. Диаграмма развертывания (Deployment Diagram)

```plantuml
@startuml
node "Mobile Device" {
  [RideNow App]
}
node "Cloud ^(AWS/K8s^)" {
  node "Load Balancer"
  node "API Gateway"
  node "Ride Service Pod" as RidePod
  node "Billing Service Pod" as BillPod
  database "PostgreSQL" as DB
  database "Redis" as Redis
  [RideNow App] -right-> "Load Balancer" : HTTPS
  "Load Balancer" --> "API Gateway"
  "API Gateway" --> RidePod
  "API Gateway" --> BillPod
  RidePod --> DB
  BillPod --> DB
  RidePod --> Redis
}
@enduml
```

## 4. Схема базы данных (ERD)

```plantuml
@startuml
entity "users" {
  * id : uuid <<PK>>
  --
  name : varchar
  phone : varchar
  balance : decimal
}
entity "scooters" {
  * id : varchar <<PK>>
  --
  model : varchar
  status : varchar
  battery : int
  zone_id : uuid <<FK>>
}
entity "zones" {
  * id : uuid <<PK>>
  --
  name : varchar
  polygon : text
}
entity "rides" {
  * id : uuid <<PK>>
  --
  user_id : uuid <<FK>>
  scooter_id : varchar <<FK>>
  start_time : timestamp
  end_time : timestamp
  cost : decimal
}
entity "payments" {
  * id : uuid <<PK>>
  --
  ride_id : uuid <<FK>>
  amount : decimal
  status : varchar
}
users ||--o{ rides
scooters ||--o{ rides
zones ||--o{ scooters
rides ||--|| payments
@enduml
```
