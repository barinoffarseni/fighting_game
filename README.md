# HTML canvas fighting game

[ссылка на игру](https://barinoffarseni.github.io/fighting_game)

## Инструкция по запуску

1. В папке проекта выполнить команду `docker-compose up -d`.
2. Открыть в браузере [http://localhost](http://localhost)

При запуске контейнера `npm ci` устанавливает зависимости и автоматически копирует клиентскую библиотеку Socket.IO в `client/socket.io.js`. При установке через `npm install` файл тоже копируется автоматически.

## Благодарности

Игра сделана на основе урока от `Chris Courses` на `youtube`.

* [github](https://github.com/chriscourses/fighting-game)
* [youtube](https://www.youtube.com/watch?v=vyqbNFMDRGQ)

## Команды

* `docker compose -f docker-compose.yml -f docker-compose.local.yml up -d` - запустить проект локально в режиме отладки
* `docker-compose up -d` - запустить проект в продакшене
* `docker-compose restart` - перезапустить проект
* `docker-compose exec node npx eslint` - проверить код на ошибки
* `docker-compose exec node npx standard --fix` - исправить стиль кода