# Словари и множества

## Словари (dict)

Коллекция пар ключ-значение:

```python
# Создание словаря
person = {
    "name": "Иван",
    "age": 25,
    "city": "Москва"
}

# Доступ к значениям
print(person["name"])        # Иван
print(person.get("age"))     # 25
print(person.get("job", "Не указано"))  # Значение по умолчанию

# Изменение и добавление
person["age"] = 26
person["job"] = "Программист"

# Удаление
del person["city"]
removed = person.pop("job")

# Проверка наличия ключа
if "name" in person:
    print("Имя есть")
```

## Методы словарей

```python
d = {"a": 1, "b": 2}

d.keys()      # Все ключи
d.values()    # Все значения
d.items()     # Пары (ключ, значение)
d.clear()     # Очистить словарь
```

## Перебор словаря

```python
for key in person:
    print(key, person[key])

for key, value in person.items():
    print(f"{key}: {value}")
```

## Множества (set)

Неупорядоченная коллекция уникальных элементов:

```python
# Создание множества
numbers = {1, 2, 3, 4, 5}
empty = set()

# Добавление и удаление
numbers.add(6)
numbers.remove(1)
numbers.discard(10)  # Не вызовет ошибку, если элемента нет

# Операции с множествами
set1 = {1, 2, 3}
set2 = {3, 4, 5}

set1 | set2  # Объединение: {1, 2, 3, 4, 5}
set1 & set2  # Пересечение: {3}
set1 - set2  # Разность: {1, 2}
```

## Задания

1. `task_1_dictionaries.py` - Основы словарей
2. `task_2_dict_practice.py` - Практика со словарями
3. `task_3_sets.py` - Работа с множествами
