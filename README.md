# SHIFTLINE

Статический сайт каталога игровой периферии SHIFTLINE, подготовленный к запуску в Docker на базе Nginx.

## Сборка образа

```bash
docker build -t shiftline:1.0 .
```

## Запуск контейнера

```bash
docker run -d --name shiftline-web -p 127.0.0.1:8080:80 shiftline:1.0
```

После запуска сайт доступен по адресу: `http://127.0.0.1:8080`

## Проверка

Проверка статуса контейнера:

```bash
docker ps --filter "name=shiftline-web"
```

Проверка ответа веб-сервера:

```bash
curl -I [http://127.0.0.1:8080](http://127.0.0.1:8080)
```

Просмотр логов контейнера:

```bash
docker logs shiftline-web
```

## Остановка и удаление

```bash
docker stop shiftline-web
docker rm shiftline-web
```

Удаление собранного образа (при необходимости):

```bash
docker rmi shiftline:1.0
```
