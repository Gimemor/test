# Функции

## Определение функции

```python
def greet():
    print("Привет!")

greet()  # Вызов функции
```

## Параметры функции

```python
def greet(name):
    print(f"Привет, {name}!")

greet("Иван")

# Значения по умолчанию
def greet(name="Гость"):
    print(f"Привет, {name}!")

greet()        # Привет, Гость!
greet("Мария") # Привет, Мария!
```

## Возвращаемые значения

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)  # 8

# Возврат нескольких значений
def divide_and_remainder(a, b):
    quotient = a // b
    remainder = a % b
    return quotient, remainder

q, r = divide_and_remainder(17, 5)
```

## Область видимости

```python
x = 10  # Глобальная переменная

def func():
    y = 5  # Локальная переменная
    print(x)  # Доступ к глобальной
    print(y)

func()
# print(y)  # Ошибка! y не существует вне функции
```

## Задания

1. `task_1_basic_functions.py` - Основы функций
2. `task_2_parameters.py` - Параметры и возвращаемые значения
3. `task_3_practice.py` - Практические задачи
