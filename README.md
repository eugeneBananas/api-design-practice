# API Design Practice

Работы по проектированию, разработке и документированию API.

## О проекте

Цикл из 8 работ по различным архитектурным стилям API — от базового REST до GraphQL и gRPC. Реализованы реальные рабочие серверы, задокументированные в формате OpenAPI/Swagger.

<img width="974" height="473" alt="image" src="https://github.com/user-attachments/assets/75471a11-e5b9-43ca-9c5a-e08822fec338" />

<img width="974" height="491" alt="image" src="https://github.com/user-attachments/assets/5b5608e6-0fa3-412e-abb9-57110e762616" />


## Что сделано

### REST API
- Работа с публичными API (погода, валюты) через HTTP-запросы и curl
- Создал REST API для управления библиотекой (авторы, книги) — GET, POST, PUT, DELETE
- Разработал REST API для управления контактами в стеке MEAN (MongoDB, Express, Node.js), задеплоил на Render

### OpenAPI / Swagger
- Создал файл `openapi.json` с полной документацией API
- Сгенерировал Swagger UI и ReDoc на основе спецификации

### GraphQL
- Реализовал GraphQL-сервер с резолверами для запросов и мутаций
- Разработал клиентскую часть на React с подключением к GraphQL API
- Реализовал операции с книгами (чтение, добавление, удаление)

### gRPC
- Реализовал сервис аутентификации с регистрацией, входом и обновлением данных пользователя
- Разработал клиентскую часть с формами регистрации и авторизации

## Стек и инструменты

`REST API` `OpenAPI/Swagger` `GraphQL` `gRPC` `Node.js` `Express` `MongoDB` `React` `Postman` `curl`

## Файлы

| Файл | Описание |
|------|----------|
| `openapi.json` | Спецификация REST API в формате OpenAPI 3.0 |

## Навыки

- Проектирование и документирование REST API
- Работа с HTTP-методами и кодами ответов
- Создание OpenAPI/Swagger документации
- Понимание архитектурных стилей REST, GraphQL, gRPC
- Тестирование API через Postman и curl
- Деплой Node.js приложений
