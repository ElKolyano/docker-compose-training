# docker-compose-training

Страница на PHP, которая показывает данные из двух баз: MySQL и PostgreSQL.

## Сервисы

| Сервис | Образ | Адрес |
| --- | --- | --- |
| www | собирается из `Dockerfile` | http://localhost:8001 |
| phpmyadmin | `phpmyadmin` | http://localhost:8000 |
| db | `mysql:5.7` | localhost:3306 |
| postgresql | `elkolyano/postgres-training:1.0` | localhost:5432 |

## Запуск

```
docker compose up -d --build
```

Остановить: `docker compose down`. Остановить и удалить данные баз: `docker compose down -v`.

## Что добавлено

- Сервис `postgresql` на собственном образе с Docker Hub. Образ описан в `postgres/Dockerfile`.
- Таблица и данные для PostgreSQL. Они лежат в `postgres/init.sql` и загружаются при первом запуске базы.
- Вывод данных из PostgreSQL в `www/index.php`.
- Проверка готовности баз: `www` запускается, когда обе базы готовы принимать запросы.

## Что изменено в исходном окружении

- `mysql:5.7.13` → `mysql:5.7`: образ 2016 года не скачивается в Docker 29.
- `php:7.0.30` → `php:8.4`: репозитории Debian 9, на котором собран старый образ, закрыты, и драйвер PostgreSQL в него не поставить.
- `fetch_array()` → `fetch_assoc()`: значения в таблице MySQL выводились дважды.

## Сборка образа PostgreSQL

```
docker build -t elkolyano/postgres-training:1.0 ./postgres
docker push elkolyano/postgres-training:1.0
```
