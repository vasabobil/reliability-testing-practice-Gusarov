# [BUG][elasticsearch] AccessDeniedException при запуске Elasticsearch

**Приоритет:** critical  
**Серьезность:** blocker  
**Компонент:** elasticsearch / infra

## Шаги воспроизведения
1. Запустить окружение docker-compose с сервисом Elasticsearch и смонтированным volume данных.
2. Дождаться старта контейнеров.
3. Открыть лог `artifacts/error_file.log` и найти сообщения `elasticsearch`.

## Ожидаемый результат
Elasticsearch запускается, открывает каталог `/usr/share/elasticsearch/data/nodes` и переходит в состояние ready.

## Фактический результат
Сервис падает на этапе инициализации из-за отсутствия прав доступа к каталогу данных.

## Цитата из лога
```text
"stacktrace": ["org.elasticsearch.bootstrap.StartupException: ElasticsearchException[failed to bind service]; nested: AccessDeniedException[/usr/share/elasticsearch/data/nodes];"
"Caused by: java.nio.file.AccessDeniedException: /usr/share/elasticsearch/data/nodes"
```

## Рекомендация
Проверить права на volume, владельца каталога и пользователя контейнера. После исправления перезапустить сервис и убедиться, что ошибка не повторяется.
