# [BUG][api] API не находит объект keystore/migration в MinIO

**Приоритет:** high  
**Серьезность:** major  
**Компонент:** api / minio

## Шаги воспроизведения
1. Запустить окружение.
2. Дождаться запуска API.
3. Проверить лог контейнера `api_1_35fb1bd5ace7`.

## Ожидаемый результат
API корректно проходит инициализацию и либо находит обязательный объект `keystore/migration`, либо обрабатывает его отсутствие понятным сообщением.

## Фактический результат
API пишет ошибку `Unable to find file 'keystore/migration'`, далее MinIO возвращает `The specified key does not exist`.

## Цитата из лога
```text
2020-08-22 08:25:25.258 ERROR 6 --- [ main] c.e.t.r.f.d.minio.MinioDataStore : Unable to find file 'keystore/migration'
io.minio.errors.ErrorResponseException: The specified key does not exist.
```

## Рекомендация
Проверить наличие bucket/object в MinIO, seed-скрипты и миграции. Добавить проверку обязательных файлов на старте и понятное сообщение в логах.
