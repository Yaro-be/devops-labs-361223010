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

## Стартиране с Compose

- Стартиране на услугите в заден фон: `docker compose up -d --build`
- Проверка на статуса: `docker compose ps`
- Преглед на логовете: `docker compose logs -f app`
- Спиране и премахване на контейнерите и мрежата (данните във volume се пазят): `docker compose down`
- Пълно изчистване заедно с именуваните volumes (изтрива базата данни): `docker compose down -v`
