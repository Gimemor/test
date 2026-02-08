# Работа со строками

## Создание строк

```python
# Одинарные или двойные кавычки
text1 = 'Hello'
text2 = "World"

# Многострочные строки
text3 = """Это
многострочная
строка"""

# f-строки (форматирование)
name = "Иван"
age = 25
message = f"Меня зовут {name}, мне {age} лет"
```

## Основные операции

```python
# Конкатенация
s = "Hello" + " " + "World"

# Повторение
s = "Ha" * 3  # "HaHaHa"

# Длина
len("Hello")  # 5

# Доступ по индексу
s = "Python"
s[0]   # 'P'
s[-1]  # 'n'

# Срезы
s[0:3]   # 'Pyt'
s[:3]    # 'Pyt'
s[2:]    # 'thon'
s[::2]   # 'Pto' (каждый второй)
```

## Методы строк

```python
s = "Hello, World!"

s.upper()        # HELLO, WORLD!
s.lower()        # hello, world!
s.capitalize()   # Hello, world!
s.title()        # Hello, World!

s.strip()        # Удалить пробелы по краям
s.replace("o", "0")  # Hell0, W0rld!

s.split(",")     # ['Hello', ' World!']
",".join(['a', 'b', 'c'])  # 'a,b,c'

s.startswith("Hello")  # True
s.endswith("!")        # True
s.find("World")        # 7 (индекс)
s.count("l")           # 3

s.isdigit()      # Состоит ли из цифр
s.isalpha()      # Состоит ли из букв
```

## Задания

1. `task_1_string_basics.py` - Основы работы со строками
2. `task_2_string_methods.py` - Методы строк
3. `task_3_string_practice.py` - Практические задачи
