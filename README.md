cd ~/Documents/API
pwd
source venv/bin/activate

(venv) yanotovna@MacBook-Air-Yana API %

(Иногда) установить зависимости
Это нужно только:
на новом компьютере
после git clone проекта
pip install -r requirements.txt


uvicorn app.main:app --reload


| Было (v1)      | Стало (v2)           |
| -------------- | -------------------- |
| `.dict()`      | `.model_dump()`      |
| `.json()`      | `.model_dump_json()` |
| `.parse_obj()` | `.model_validate()`  |