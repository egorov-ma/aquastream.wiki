# Backend Gateway

## Обзор

Backend Gateway является центральной точкой входа для всех клиентских запросов в микросервисную архитектуру AquaStream. Построенный на базе Spring Cloud Gateway, он обеспечивает маршрутизацию запросов к соответствующим микросервисам, применяет механизмы аутентификации и авторизации, а также обеспечивает отказоустойчивость и балансировку нагрузки.

## Основные функции

- **Маршрутизация запросов** к нужным микросервисам на основе URL
- **Проверка JWT-токенов** для аутентификации и авторизации запросов
- **Балансировка нагрузки** между несколькими экземплярами одного сервиса
- **Реализация паттернов отказоустойчивости** (Circuit Breaker, Retry, Fallback)
- **Rate Limiting** для защиты от DoS-атак
- **CORS-конфигурация** для обеспечения безопасности веб-приложения
- **Логирование и мониторинг** запросов

## Технологии

- Spring Cloud Gateway
- Spring Security
- Spring Cloud Circuit Breaker
- Spring Cloud LoadBalancer
- JWT для аутентификации

## Конфигурация маршрутов

Маршруты в Gateway настраиваются через конфигурационный файл `application.yml` и определяют, как запросы будут перенаправляться на различные сервисы.

Пример конфигурации маршрутов:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://backend-user
          predicates:
            - Path=/api/users/**
          filters:
            - StripPrefix=1
            - name: CircuitBreaker
              args:
                name: userServiceCircuitBreaker
                fallbackUri: forward:/fallback/user

        - id: planning-service
          uri: lb://backend-planning
          predicates:
            - Path=/api/planning/**
          filters:
            - StripPrefix=1
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

## Аутентификация и авторизация

API Gateway интегрируется с сервисом backend-user для аутентификации и проверки JWT-токенов. Все входящие запросы к защищенным ресурсам проверяются на наличие действительного JWT-токена в заголовке Authorization.

## Мониторинг

API Gateway предоставляет Actuator endpoints для мониторинга состояния сервиса, доступные по адресу `/actuator`:

- `/actuator/health` - проверка состояния сервиса
- `/actuator/metrics` - метрики сервиса
- `/actuator/gateway/routes` - информация о настроенных маршрутах

## Масштабирование

Gateway может быть масштабирован горизонтально путем запуска нескольких экземпляров за балансировщиком нагрузки. Это обеспечивает высокую доступность и отказоустойчивость API шлюза.
