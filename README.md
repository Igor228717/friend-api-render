# TODO API — бекенд друга

10 эндпоинтов для списка задач (данные в памяти). Код тот же, что у «Моего
бекенда», отличается только название сервиса.

## Локальный запуск

```powershell
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8002
```

Swagger: http://127.0.0.1:8002/docs

## Запуск на Render

- Build: `pip install -r requirements.txt`
- Start: `uvicorn main:app --host 0.0.0.0 --port $PORT`
