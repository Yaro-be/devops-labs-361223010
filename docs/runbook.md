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