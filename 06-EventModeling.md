```markdown
# Event Modeling

В данном разделе описана архитектура системы RideNow с использованием метода Event Modeling.

## Схема среза (Slicing)

```plantuml
@startuml
skinparam shadowing false
rectangle "Trigger: Scan QR" as T1 #White
rectangle "Command: StartRide" as C1 #LightBlue
rectangle "Event: RideStarted" as E1 #Orange
T1 --> C1
C1 --> E1

rectangle "View: Active Ride" as V1 #LightGreen
E1 --> V1

rectangle "Trigger: Finish" as T2 #White
rectangle "Command: FinishRide" as C2 #LightBlue
rectangle "Event: RideFinished" as E2 #Orange
T2 --> C2
C2 --> E2

rectangle "View: Check Zone" as V2 #LightGreen
rectangle "Command: ProcessPayment" as C3 #LightBlue
rectangle "Event: PaymentProcessed" as E3 #Orange
E2 --> V2
V2 --> C3
C3 --> E3
@enduml