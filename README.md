* Структура проекта
* PracticeLeraAreal/
* ├── api/                          Серверная часть
* │   ├── migrations/               Место для миграций
* │   ├── src/                      Исходный код
* │   ├── .env.example              Пример настроек
* │   ├── package.json
* │   └── nest-cli.json
* ├── app/                          Клиентская часть (frontend)
* │   ├── src/                      Исходный код Vue-приложения
* │   ├── index.html
* │   ├── package.json
* │   └── vite.config.js
* ├── containers/
* │   ├── api/                      Место для Dockerfile backend
* │   └── app/                      Место для Dockerfile frontend
* ├── docs/                         Схема БД и документация
* │   ├── database-schema.drawio    ER-схема базы данных
* │   ├── database-schema-notes.md  Пояснения к таблицам и связям
* │   ├── structure.md              Описание структуры проекта
* ├── .env.example                  Пример общих переменных окружения
* ├── .gitignore
* ├── docker-compose.yml            Заготовка для последующей
* └── README.md

