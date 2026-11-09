```markdown
# Архитектура системы (C4 Model)

## 1. Уровень контекста

```plantuml
@startuml
!include <C4/C4_Context>
Person(user, 'Rider', 'Rents scooters')
System(ridenow, 'RideNow System', 'Rental Platform')
System_Ext(payment, 'Payment Gateway', 'Processes payments')
Rel(user, ridenow, 'Uses')
Rel(ridenow, payment, 'Charges')
@enduml

2. Уровень контейнеров
@startuml
!include <C4/C4_Container>
Person(user, 'Rider')
System_Boundary(ridenow, 'RideNow System') {
  Container(mobile, 'Mobile App', 'iOS/Android', 'Renting')
  Container(api, 'API Gateway', 'Node.js', 'Routing')
  Container(ride_svc, 'Ride Service', 'Go', 'Ride management')
  ContainerDb(db, 'PostgreSQL', 'Database')
}
Rel(user, mobile, 'Uses')
Rel(mobile, api, 'HTTPS')
Rel(api, ride_svc, 'gRPC')
Rel(ride_svc, db, 'SQL')
@enduml
