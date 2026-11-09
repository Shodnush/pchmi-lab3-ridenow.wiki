(
echo # UML-диаграммы (PlantUML^)
echo.
echo В данном разделе представлены базовые диаграммы системы RideNow, разработанные на языке PlantUML.
echo.
echo ## 1. Диаграмма вариантов использования (Use Case Diagram^)
echo **Описание:** Диаграмма показывает основных акторов и их взаимодействие с системой.
echo.
echo ```plantuml
echo @startuml
echo left to right direction
echo actor "Гость" as Guest
echo actor "Арендатор" as User
echo actor "Оператор парка" as Operator
echo actor "Администратор" as Admin
echo.
echo rectangle "Система RideNow" {
echo   usecase "Просмотреть карту и тарифы" as UC1
echo   usecase "Начать поездку (QR)" as UC2
echo   usecase "Завершить поездку и оплатить" as UC3
echo   usecase "Управлять парком и тарифами" as UC4
echo   usecase "Обрабатывать жалобы" as UC5
echo }
echo Guest --> UC1
echo User --> UC1
echo User --> UC2
echo User --> UC3
echo Operator --> UC4
echo Admin --> UC5
echo @enduml
echo ```
echo.
echo ## 2. Диаграмма деятельности (Activity Diagram^)
echo **Описание:** Процесс от поиска до оплаты.
echo.
echo ```plantuml
echo @startuml
echo start
echo :Поиск самоката;
echo if (Самокат найден?) then (Да^)
echo   :Сканирование QR;
echo   :Разблокировка;
echo   :Поездка;
echo   :Завершение;
echo   if (В разрешенной зоне?) then (Да^)
echo     :Оплата;
echo   else (Нет^)
echo     :Штраф;
echo     :Оплата со штрафом;
echo   endif
echo else (Нет^)
echo   :Ошибка;
echo endif
echo stop
echo @enduml
echo ```
echo.
echo ## 3. Диаграмма классов (Class Diagram^)
echo **Описание:** Основные сущности.
echo.
echo ```plantuml
echo @startuml
echo class User {
echo   +id: UUID
echo   +name: String
echo }
echo class Scooter {
echo   +id: String
echo   +status: String
echo }
echo class Ride {
echo   +id: UUID
echo   +startTime: Date
echo }
echo User "1" -- "*" Ride
echo Ride "1" -- "1" Scooter
echo @enduml
echo ```
) > 02-UML-PlantUML.md
