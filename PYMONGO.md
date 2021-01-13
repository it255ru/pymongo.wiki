### ПОДКЛЮЧАЕМСЯ К MONGOCLIENT

Первым шагом при работе с PyMongo является создание MongoClient для запуска экземпляра mongod:
```python
from pymongo import MongoClient
client = MongoClient()
```
Таким образом мы подключаемся к стандартному хосту и порту. Чтобы явно указать хост и порт пишем так:
```python
client = MongoClient('localhost', 27017)
```
Или используя MongoDB URI формат:
```python
client = MongoClient('mongodb://localhost:27017/')
```

### ПОЛУЧАЕМ БАЗУ ДАННЫХ
Один экземпляр MongoDB может поддерживать несколько независимых баз данных. Получение доступа к базе данных:
```python
db = client.test_database
```
А так же следующим образом, если имя вашей базы данных не позволяет использовать предыдущий способ.
```python
db = client['test-database']
```