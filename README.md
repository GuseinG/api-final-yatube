# API Yatube

REST API для социальной сети Yatube: публикации, комментарии, сообщества
и подписки на авторов. Проект выполнен по документации в формате Redoc,
она служит техническим заданием и доступна после запуска по адресу
http://127.0.0.1:8000/redoc/.

## Возможности

- Получение, создание, редактирование и удаление публикаций и комментариев.
- Список сообществ и информация о каждом сообществе (только чтение).
- Подписки на авторов: список своих подписок с поиском по параметру
  `search`, оформление подписки.
- Аутентификация по JWT-токенам (Djoser + Simple JWT).
- Анонимным пользователям доступно только чтение, кроме эндпоинта
  `/follow/`, он требует аутентификации. Изменять и удалять контент
  может только его автор.
- Пагинация списка публикаций по параметрам `limit` и `offset`.

## Установка

Клонируйте репозиторий и перейдите в его папку:

```bash
git clone git@github.com:GuseinG/api-final-yatube.git
cd api-final-yatube
```

Создайте и активируйте виртуальное окружение, установите зависимости:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Выполните миграции и запустите сервер разработки:

```bash
python yatube_api/manage.py migrate
python yatube_api/manage.py runserver
```

Документация API: http://127.0.0.1:8000/redoc/.
Админка: http://127.0.0.1:8000/admin/ (суперпользователь создается командой
`python yatube_api/manage.py createsuperuser`).

## Примеры запросов

Получение JWT-токена:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/jwt/create/ \
  -H "Content-Type: application/json" \
  -d '{"username": "anton", "password": "your_password"}'
```

Ответ:

```json
{
    "refresh": "...",
    "access": "..."
}
```

Список публикаций (доступен без токена):

```bash
curl http://127.0.0.1:8000/api/v1/posts/
```

Создание публикации:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/posts/ \
  -H "Authorization: Bearer <access-токен>" \
  -H "Content-Type: application/json" \
  -d '{"text": "Вечером собрались в редакции.", "group": 1}'
```

Ответ:

```json
{
    "id": 14,
    "author": "anton",
    "text": "Вечером собрались в редакции.",
    "pub_date": "2021-06-01T08:47:11.084589Z",
    "image": null,
    "group": 1
}
```

Комментарии к публикации:

```bash
curl http://127.0.0.1:8000/api/v1/posts/14/comments/
```

Подписка на автора:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/follow/ \
  -H "Authorization: Bearer <access-токен>" \
  -H "Content-Type: application/json" \
  -d '{"following": "leo"}'
```

Свои подписки с поиском:

```bash
curl "http://127.0.0.1:8000/api/v1/follow/?search=leo" \
  -H "Authorization: Bearer <access-токен>"
```

## Тесты

```bash
pytest
```