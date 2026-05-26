# Анализ error_file.log

Источник: error_file.log, docker-compose окружение ReportPortal/Selenide.
Объем: 1096 строк.

## Уникальные проблемы

1. Elasticsearch не запускается из-за прав доступа:
```text
StartupException: ElasticsearchException[failed to bind service]; nested: AccessDeniedException[/usr/share/elasticsearch/data/nodes]
Caused by: java.nio.file.AccessDeniedException: /usr/share/elasticsearch/data/nodes
```

2. Analyzer не подключается к RabbitMQ:
```text
ERROR - Amqp connection was not established
(530, 'NOT_ALLOWED - vhost analyzer not found')
```

3. API не находит объект в MinIO:
```text
ERROR - Unable to find file 'keystore/migration'
io.minio.errors.ErrorResponseException: The specified key does not exist.
```

4. Предупреждение конфигурации JWT:
```text
WARN JwtAccessTokenConverter : Unable to create an RSA verifier from verifierKey
```

5. Утечка HTTP-соединения к MinIO:
```text
WARN okhttp3.OkHttpClient : A connection to http://minio:9000/ was leaked. Did you forget to close a response body?
```

6. Предупреждения совместимости Java reflective access:
```text
WARNING: Illegal reflective access operation has occurred
WARNING: All illegal access operations will be denied in a future release
```
