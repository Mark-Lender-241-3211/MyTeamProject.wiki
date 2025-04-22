# Проект по ТМП
## Участники и распределение ролей
1. Лендер Марк Сергеевич![5415590479037208432 (1)](https://github.com/user-attachments/assets/d60dcd62-8517-4179-bed7-5a3820ed2ac3) ([Mark-Lender-241-3211](https://github.com/Mark-Lender-241-3211))
> * Вики и структура Гит, сервер на несколько клиентов, стратегия тестирования
2. Голик Владислав Сергеевич![Влад_2](https://github.com/user-attachments/assets/ca32a509-d4a6-4840-88a4-d72275c795ef) ([impeaone](https://github.com/impeaone))
> * База данных и сервер
3. Неткачев Даниил Евгеньевич![Даня](https://github.com/user-attachments/assets/14acfbe5-54d4-4a97-a7a7-96e5e1b9fb37) ([NetkachevDaniil](https://github.com/NetkachevDaniil)) 
> * Оконный интерфейс и клиентская часть
4. Еннер Илья Романович![Илья](https://github.com/user-attachments/assets/39646a88-e87f-4c47-a3f9-10a057f4ba23) ([Nice-Typhoon](https://github.com/Nice-Typhoon)) 
> * Докер, документация, доксиджн

## Тема
Тема №13
Расчет характеристик легкового автомобиля

## Структура GitHub
![Структура веток ГитХаб](https://github.com/user-attachments/assets/7724de79-1dda-449d-a866-7728ba257d89)
### [documents](https://github.com/Mark-Lender-241-3211/MyTeamProject/tree/documents)
Диаграммы
- Разработчик [Илья](https://github.com/Nice-Typhoon)
### [main](https://github.com/Mark-Lender-241-3211/MyTeamProject/tree/main)
Рабочие версии приложения
### [current](https://github.com/Mark-Lender-241-3211/MyTeamProject/tree/current)
Ветка с текущей разработкой и нестабильными / не протестированными / не рабочими ветками
### [server_and_database](https://github.com/Mark-Lender-241-3211/MyTeamProject/tree/server_and_database)
Разработка сервера, базы данных и их взаимодействия. 
- Разработчик - [Влад](https://github.com/impeaone)
### server_for_many_clients
Разработка сервера, способного обрабатывать несколько клиентов одновременно 
- Разработчик - [Марк](https://github.com/Mark-Lender-241-3211)
### [client_window](https://github.com/Mark-Lender-241-3211/MyTeamProject/tree/Client_Window)
Разработка оконного клиентского приложения
- Разработчик - [Даниил](https://github.com/NetkachevDaniil)
### [console_client](https://github.com/Mark-Lender-241-3211/MyTeamProject/tree/Console_Client)
Разработка взаимодействия сервера и клиента
- Разработчик - [Даниил](https://github.com/NetkachevDaniil)

## Документация
### Диаграмма классов сервера
### Диаграмма классов клиента
### Диаграмма UseCase

## Тест-план
[Тест-план, чек-лист, TestCase, дефекты](https://docs.google.com/spreadsheets/d/1dwbQmwxYxjAH5V2j5iYNo4w0fF5SDwqY/edit?gid=1380406254#gid=1380406254)

## Ход работы
### 13.02.2025-21.02.2025
1) Создана Wiki - [Марк](https://github.com/Mark-Lender-241-3211)
### 07.03.2025-13.03.2025
1) Созданы ветки - [Марк](https://github.com/Mark-Lender-241-3211)
2) Разработана начальная версия оконного приложения - [Даниил](https://github.com/NetkachevDaniil)
3) Разработан клиент в Синглтоне - [Даниил](https://github.com/NetkachevDaniil)
### 14.03.2025-20.03.2025
1) Добавлена новая версия оконного интерфейса. Теперь окна открываются в нужном порядке. Добавлено новое окно для расчёта характеристик пользователем. Интегрирован ClientAPI (клиент в Синглтоне) для работы с сервером - [Даниил](https://github.com/NetkachevDaniil)
2) Добавлена картинка и описание веток Git - [Марк](https://github.com/Mark-Lender-241-3211)
### 04.04.2025-10.04.2025
1) Залит сервер с базой данных - [Влад](https://github.com/impeaone)
### 18.04.2025-24.04.2025
1) Залит сервер для нескольких клиентов - [Марк](https://github.com/Mark-Lender-241-3211)
2) Залита рабочая версия приложения в ветку current - [Марк](https://github.com/Mark-Lender-241-3211)