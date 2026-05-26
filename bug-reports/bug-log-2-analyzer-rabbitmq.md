# [BUG][analyzer] Analyzer не подключается к RabbitMQ: vhost analyzer not found

**Приоритет:** high  
**Серьезность:** major  
**Компонент:** analyzer / rabbitmq

## Шаги воспроизведения
1. Запустить окружение ReportPortal.
2. Дождаться старта RabbitMQ и Analyzer.
3. Проверить лог `artifacts/error_file.log` по контейнеру `analyzer_1_da620d9dd565`.

## Ожидаемый результат
Analyzer устанавливает AMQP-соединение и начинает получать события из очередей.

## Фактический результат
Analyzer многократно пишет, что AMQP-соединение не установлено, потому что vhost `analyzer` отсутствует.

## Цитата из лога
```text
2020-08-22 08:24:44,686 - analyzerApp - ERROR - Amqp connection was not established
2020-08-22 08:24:44,686 - analyzerApp - ERROR - (530, 'NOT_ALLOWED - vhost analyzer not found')
```

## Рекомендация
Создать vhost `analyzer`, назначить права пользователю, проверить AMQP_URL/RABBITMQ_* переменные. Добавить healthcheck для проверки vhost до запуска Analyzer.
