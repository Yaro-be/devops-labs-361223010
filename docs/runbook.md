# Runbook — Оперативни команди

## Инсталиране на зависимости
```bash
pip install -r requirements.txt
```

## Стартиране на услугата
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Проверка на състоянието
```bash
curl -i http://localhost:8000/health
curl -i http://localhost:8000/ready
```
## Стартиране с Docker

- Изграждане на образа: `docker build -t notex-api:0.3.0 .`
- Стартиране в заден фон: `docker run -d --name notex-api -p 8000:8000 notex-api:0.3.0`
- Преглед на логовете: `docker logs -f notex-api`
- Спиране и премахване: `docker rm -f notex-api`
