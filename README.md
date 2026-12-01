# Order Management System (OMS)

Учебный REST API на Java для управления пользователями, товарами и заказами. Проект демонстрирует backend-разработку на Spring Boot: разделение на слои, бизнес-логику заказов, работу с PostgreSQL, DTO, обработку ошибок и unit-тесты.

> Это одно Spring Boot приложение с PostgreSQL, а не набор микросервисов.

## Возможности

- Создание, получение, обновление и удаление пользователей и товаров.
- Создание заказа с несколькими позициями и добавление позиций в заказ.
- Проверка наличия товара и обновление складского остатка.
- Отмена или удаление позиции заказа.
- Изменение статуса заказа с проверкой допустимых переходов.
- Сохранение истории изменения статусов заказа.
- Аналитика по числу заказов, статусам, сумме доставленных заказов и популярным товарам.
- Валидация входных DTO и единая обработка бизнес-ошибок.

## Технологии

- Java 21
- Spring Boot 3.5.9, Spring Web, Spring Data JPA
- PostgreSQL 15, Liquibase
- Maven
- JUnit 5, Mockito
- Docker Compose
- springdoc-openapi / Swagger UI
- Jakarta Validation, Lombok

## Структура проекта

```text
src/main/java/com/example/OrderManagment/
├── Controller/   # REST endpoints
├── Service/      # бизнес-логика
├── Repository/   # доступ к данным через Spring Data JPA
├── Entity/       # JPA-сущности и статусы
├── dto/          # объекты запросов и ответов API
├── mapper/       # преобразование Entity и DTO
├── Exception/    # бизнес-исключения и формат ошибок
└── Advice/       # глобальная обработка исключений

src/main/resources/
├── db/changelog/ # Liquibase changelog и миграции
└── application.yml
```

Основные сущности: `User`, `Product`, `Order`, `OrderItem`, `OrderHistory`. Заказ связан с пользователем и содержит позиции; позиция ссылается на товар и хранит цену на момент заказа.

## Запуск

Требуются JDK 21 и Docker с Docker Compose. Из корневой папки проекта запустите PostgreSQL:

```bash
docker compose up -d
```

Запустите приложение через Maven Wrapper:

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Приложение доступно на `http://localhost:8080`. PostgreSQL запускается на `localhost:5432`; параметры подключения заданы в `src/main/resources/application.yml`. Liquibase автоматически применяет миграции при старте приложения.

Для запуска тестов:

```bash
./mvnw test
```

## API

Базовый адрес: `http://localhost:8080`. Тела запросов и ответов передаются в JSON.

| Метод | Endpoint | Назначение |
|---|---|---|
| `POST` | `/api/users` | Создать пользователя |
| `GET` | `/api/users` | Получить всех пользователей |
| `GET` | `/api/users/{id}` | Получить пользователя по ID |
| `PUT` | `/api/users/update/{id}` | Обновить пользователя |
| `DELETE` | `/api/users/{id}` | Удалить пользователя |
| `POST` | `/api/products` | Создать товар |
| `GET` | `/api/products` | Получить все товары |
| `GET` | `/api/products/status/{productStatus}` | Получить товары по статусу |
| `PUT` | `/api/products/update/{id}` | Обновить товар |
| `PATCH` | `/api/products/update/status/{id}` | Изменить статус товара |
| `DELETE` | `/api/products/{id}` | Удалить товар |
| `GET` | `/api/products/analytics` | Получить популярные товары |
| `POST` | `/api/orders` | Создать заказ |
| `GET` | `/api/orders` | Получить все заказы |
| `GET` | `/api/orders/{id}` | Получить заказ по ID |
| `GET` | `/api/orders/user/{userId}` | Получить заказы пользователя |
| `POST` | `/api/orders/{orderId}/items` | Добавить позиции в заказ |
| `DELETE` | `/api/orders/{orderId}/orderItems/{orderItemId}/removeOrderItem` | Удалить позицию заказа |
| `PATCH` | `/api/orders/{orderId}/orderItem/{orderItemId}/cancel` | Отменить позицию заказа |
| `PATCH` | `/api/orders/update/{id}` | Изменить статус заказа |
| `GET` | `/api/orders/analytics/count` | Посчитать заказы |
| `GET` | `/api/orders/analytics/status` | Посчитать заказы по статусам |
| `GET` | `/api/orders/analytics/sum` | Посчитать сумму доставленных заказов |

### Пример: создать заказ

```http
POST /api/orders
Content-Type: application/json
```

```json
{
  "userId": 1,
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ]
}
```

### Пример: изменить статус заказа

```http
PATCH /api/orders/update/1
Content-Type: application/json
```

```json
{ "orderStatus": "PAID" }
```

## Swagger / OpenAPI

После запуска приложения:

- Swagger UI: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
- OpenAPI JSON: [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs)

## Тестирование

Unit-тесты написаны с JUnit 5 и Mockito. Зависимости `OrderServiceImpl` заменяются mock-объектами, чтобы проверять бизнес-сценарии и обработку исключений без подключения к реальной базе данных.
