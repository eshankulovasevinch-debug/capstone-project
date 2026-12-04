# Capstone Project — ASP.NET Core MVC

## Жоба туралы
Студенттерді басқару жүйесі. CRUD, Identity, рөлдер, іздеу, пагинация және файл жүктеу функциялары бар.

## Орындаған
Султанова Севинч

## Жүйелік талаптар
- .NET 8.0 SDK
- SQL Server немесе LocalDB
- Visual Studio 2022

## Іске қосу
dotnet restore
dotnet ef database update
dotnet run

## Конфигурация
Connection string environment variable арқылы беріледі.

## Тесттік аккаунттар
| Рөл | Email | Құпиясөз |
|-----|-------|----------|
| Admin | admin@test.com | Admin123! |
| Student | student@test.com | Student123! |

## Release жинағы
dotnet publish -c Release -o ./publish

## IIS-те жариялау
1. .NET Hosting Bundle орнату
2. Application Pool → No Managed Code
3. IIS_IUSRS рұқсатын беру

## Тестілеу
12 тест сценарийі, 12/12 PASS.
