# Event Modeling

В данном разделе описана архитектура системы RideNow с использованием метода Event Modeling.

```plantuml
@startuml
skinparam shadowing false
skinparam defaultFontName Arial

rectangle "Триггер: Сканирование QR" as T1 #White
rectangle "Команда: StartRide" as C1 #LightBlue
rectangle "Событие: RideStarted" as E1 #Orange
T1 --> C1
C1 --> E1

rectangle "Представление: Экран поездки" as V1 #LightGreen
E1 --> V1

rectangle "Триггер: Кнопка Завершить" as T2 #White
rectangle "Команда: FinishRide" as C2 #LightBlue
rectangle "Событие: RideFinished" as E2 #Orange
T2 --> C2
C2 --> E2

rectangle "Представление: Проверка зоны" as V2 #LightGreen
rectangle "Команда: ProcessPayment" as C3 #LightBlue
rectangle "Событие: PaymentProcessed" as E3 #Orange
E2 --> V2
V2 --> C3
C3 --> E3
@enduml
```
