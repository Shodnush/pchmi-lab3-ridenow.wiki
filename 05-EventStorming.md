# EventStorming

В данном разделе представлена спецификация системы RideNow с использованием метода EventStorming.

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

(U) **User** as User
(C) Scan_QR as C1
(E) Scooter_Unlocked as E1
(A) Ride as A1
(P) Check_Balance as P1
(E) Ride_Started as E2
(E) Ride_Finished as E3
(C) Finish_Ride as C2
(S) Payment_Gateway as PG
(E) Payment_Success as E4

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