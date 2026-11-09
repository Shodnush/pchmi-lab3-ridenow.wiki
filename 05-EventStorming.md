# EventStorming (Моделирование событий)

В данном разделе представлена спецификация системы RideNow с использованием метода EventStorming. Модель показывает поток событий от сканирования самоката до завершения поездки и оплаты.

## Схема EventStorming (Big Picture & Process Modeling)

```plantuml
@startuml
skinparam shadowing false
skinparam defaultFontName Arial

!define EVENT (E) #F7A041
!define COMMAND (C) #6BA4E7
!define AGGREGATE (A) #F7E041
!define POLICY (P) #C98BE6
!define ACTOR (U) #F9E79F
!define SYSTEM (S) #F5B7B1

title RideNow: Event Storming

' Timeline
(U) **Арендатор** as User
(C) Сканировать_QR as C1
(E) Самокат_разблокирован as E1
(A) Ride as A1
(P) Проверка_баланса as P1
(E) Поездка_начата as E2
(E) Поездка_завершена as E3
(C) Завершить_поездку as C2
(S) Платежный_шлюз as PG
(E) Оплата_прошла as E4

User --> C1
C1 --> E1
E1 --> A1
A1 --> P1
P1 --> E2
E2 --> C2
C2 --> E3
E3 --> PG
PG --> E4
@enduml
```
