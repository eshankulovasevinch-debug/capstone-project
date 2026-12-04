# Презентация (6 слайд)

## Слайд 1 — Титул
Capstone Project — ASP.NET Core MVC
Султанова Севинч
7-апта қорытынды қорғау

## Слайд 2 — Жоба туралы
- CRUD + Identity + рөлдер
- Іздеу + пагинация
- Файл жүктеу (JPEG/PNG)
- Технология: ASP.NET Core 8, EF Core, SQL Server

## Слайд 3 — Архитектура
MVC паттерн
Middleware реті:
ExceptionHandler → HSTS → HTTPS → Static → Routing → Auth

## Слайд 4 — Тестілеу
12 тест сценарийі
12/12 PASS
2 қате табылып түзетілді

## Слайд 5 — Қауіпсіздік
- Құпиялар environment variables-та
- Production-да Stack Trace жоқ
- HTTPS + HSTS
- Рөлдік рұқсат [Authorize(Roles="Admin")]

## Слайд 6 — Жариялау
dotnet publish -c Release -o ./publish
IIS: No Managed Code
Smoke test: өтті
