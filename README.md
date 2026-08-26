# Weather Sensor API

Spring Boot API и Java-клиент для регистрации датчиков, отправки погодных измерений и построения графика температуры.

## API

| Метод | Путь | Назначение |
|---|---|---|
| `POST` | `/sensors/registration` | регистрация датчика |
| `POST` | `/measurements/add` | добавление измерения |
| `GET` | `/measurements` | список измерений |
| `GET` | `/measurements/rainyDaysCount` | количество дождливых дней |

Клиент умеет регистрировать датчик, генерировать тестовые измерения, получать статистику и строить график через XChart.

## Стек

Java 22, Spring Boot 3.3, Spring Web, Spring Data JPA, PostgreSQL, RestTemplate, XChart, Maven.

## Запуск

```bash
cp src/main/resources/application.properties.origin \
  src/main/resources/application.properties
./mvnw spring-boot:run
```

Перед запуском укажите подключение к PostgreSQL в `application.properties`. После старта API запустите клиентские классы `Post` или `Get` из IDE.

## Скриншоты

**Регистрация датчика**

<img width="800" alt="Регистрация датчика клиентом" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/3562b68f-2108-4c2a-9eb3-e9e0ebf59d87">

<img width="500" alt="Датчик в базе данных" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/73205bc1-ae2e-4ac5-a5dd-776fda5bc36b">

**Генерация измерений**

<img width="800" alt="Отправка тестовых измерений" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/c7617f93-9505-4c3c-9f51-c930a09f58e7">

<img width="800" alt="Измерения в базе данных" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/5e7da95b-7a02-4f96-af42-571dcf31f376">

**Получение данных**

<img width="900" alt="Список измерений" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/d9176f5f-8b32-45e1-987f-732cd097cb0a">

<img width="700" alt="Количество дождливых дней" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/ad8e3ff2-a946-412f-b1a5-dc4b1a333e9b">

**График температуры**

<img width="900" alt="График температуры" src="https://github.com/devolw-learning/weather-sensor-api/assets/104515806/409549bd-3254-4e74-a015-9632f2393905">
