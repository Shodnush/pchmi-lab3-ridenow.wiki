# Архитектура системы (C4 Model)

В данном разделе описана архитектура системы RideNow с использованием подхода C4 Model (Context и Container уровни).

## 1. Уровень контекста (System Context)

```plantuml
@startuml
!include <C4/C4_Context>

Person(user, "Арендатор", "Ищет и арендует самокаты^)
Person(operator, "Оператор", "Управляет парком и тарифами^)
Person(admin, "Администратор", "Обрабатывает жалобы^)

System(ridenow, "RideNow System", "Платформа аренды самокатов^)
System_Ext(payment, "Платежный шлюз", "Обработка платежей^)
System_Ext(maps, "Картографический сервис", "Геолокация и зоны^)
System_Ext(push, "Push-сервис", "Уведомления^)

Rel(user, ridenow, "Арендует, оплачивает^)
Rel(operator, ridenow, "Управляет парком^)
Rel(admin, ridenow, "Модерирует^)
Rel(ridenow, payment, "Списывает средства^)
Rel(ridenow, maps, "Запрашивает геоданные^)
Rel(ridenow, push, "Отправляет уведомления^)
@enduml
```

## 2. Уровень контейнеров (Container)

```plantuml
@startuml
!include <C4/C4_Container>

Person(user, "Арендатор^)

System_Boundary(ridenow, "RideNow System") {
  Container(mobile, "Мобильное приложение", "iOS/Android", "Аренда, карта, QR^)
  Container(web, "Веб-приложение", "React", "Кабинет оператора и админа^)
  Container(api, "API Gateway", "Node.js", "Маршрутизация запросов^)
  Container(ride_svc, "Ride Service", "Go", "Управление поездками^)
  Container(billing_svc, "Billing Service", "Java", "Оплата и тарифы^)
  ContainerDb(db, "PostgreSQL", "База данных^)
}

Rel(user, mobile, "Использует^)
Rel(user, web, "Использует^)
Rel(mobile, api, "HTTPS^)
Rel(web, api, "HTTPS^)
Rel(api, ride_svc, "gRPC^)
Rel(api, billing_svc, "gRPC^)
Rel(ride_svc, db, "SQL^)
Rel(billing_svc, db, "SQL^)
@enduml
```
