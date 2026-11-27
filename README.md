# probe — лабораторная работа № 2

Учебный Flask-сервис для изучения Docker image, build cache, writable layer и volumes.

## Эндпоинты

| Путь | Ответ |
|---|---|
| `/` | Маркер и имя хоста контейнера |
| `/me` | JSON с ФИО, группой, маркером, hostname и версией |
| `/uptime` | JSON с маркером и временем работы процесса в секундах |

## Сборка и запуск

```bash
docker build --build-arg VERSION=1.0 -t kolgushkin-01/probe:1.0 .
docker run -d --name kolgushkin-01-web -p 8003:5001 kolgushkin-01/probe:1.0
```

Проверка: `http://localhost:8003/me` и `http://localhost:8003/uptime`.

Переменную `MARKER` можно задать при запуске, например `-e MARKER=drugoe`. Версия записывается в `/app/VERSION` на этапе сборки через `--build-arg VERSION=...`.
