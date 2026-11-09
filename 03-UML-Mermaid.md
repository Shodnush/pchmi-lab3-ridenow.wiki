# UML-диаграммы (Mermaid)

## 1. Диаграмма вариантов использования

```mermaid
flowchart LR
    Guest((Гость))
    User((Арендатор))
    Operator((Оператор))
    Admin((Администратор))
    subgraph RideNow [Система RideNow]
        UC1(Просмотр карты и тарифов)
        UC2(Старт поездки через QR)
        UC3(Завершение и оплата)
        UC4(История поездок)
        UC5(Управление парком)
        UC6(Обработка жалоб)
    end
    Guest --> UC1
    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    Operator --> UC5
    Admin --> UC6
```

## 2. Диаграмма последовательности

```mermaid
sequenceDiagram
    actor User as Арендатор
    participant App as Мобильное приложение
    participant API as API Gateway
    participant RideService as Ride Service
    participant Scooter as Самокат
    User->>App: Нажимает "Сканировать QR"
    App->>App: Распознает QR-код
    App->>API: POST /rides/start
    API->>RideService: Проверка статуса
    RideService->>Scooter: Отправка Unlock
    Scooter-->>RideService: OK
    RideService-->>API: RideStarted
    API-->>App: 200 OK
    App-->>User: Показ таймера
```

## 3. Диаграмма классов

```mermaid
classDiagram
    class User {
        +UUID id
        +String name
        +String phone
        +login()
    }
    class Scooter {
        +String id
        +String model
        +String status
        +unlock()
    }
    class Ride {
        +UUID id
        +DateTime startTime
        +start()
        +finish()
    }
    User "1" -- "*" Ride : совершает
    Ride "1" -- "1" Scooter : использует
```
