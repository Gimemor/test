# Основы ООП (Объектно-Ориентированное Программирование)

## Классы и объекты

```python
# Определение класса
class Person:
    def __init__(self, name, age):
        self.name = name  # Атрибут
        self.age = age

    def greet(self):  # Метод
        print(f"Привет, я {self.name}")

# Создание объекта
person1 = Person("Иван", 25)
person1.greet()  # Привет, я Иван
```

## Конструктор __init__

Специальный метод, который вызывается при создании объекта:

```python
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year
        self.mileage = 0  # Значение по умолчанию

car = Car("Toyota", "Camry", 2020)
```

## Методы класса

```python
class BankAccount:
    def __init__(self, balance=0):
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        return self.balance

    def withdraw(self, amount):
        if amount <= self.balance:
            self.balance -= amount
            return True
        return False

    def get_balance(self):
        return self.balance
```

## Инкапсуляция (приватные атрибуты)

```python
class Student:
    def __init__(self, name):
        self.name = name
        self.__grades = []  # Приватный атрибут

    def add_grade(self, grade):
        if 1 <= grade <= 5:
            self.__grades.append(grade)

    def get_average(self):
        if self.__grades:
            return sum(self.__grades) / len(self.__grades)
        return 0
```

## Наследование

```python
# Базовый класс
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        pass

# Производные классы
class Dog(Animal):
    def speak(self):
        return f"{self.name} говорит: Гав!"

class Cat(Animal):
    def speak(self):
        return f"{self.name} говорит: Мяу!"

dog = Dog("Бобик")
print(dog.speak())  # Бобик говорит: Гав!
```

## Специальные методы

```python
class Book:
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages

    def __str__(self):
        # Строковое представление для print()
        return f"{self.title} ({self.author})"

    def __len__(self):
        # Длина для len()
        return self.pages

    def __eq__(self, other):
        # Сравнение ==
        return self.title == other.title

book = Book("Python", "Автор", 300)
print(book)  # Python (Автор)
print(len(book))  # 300
```

## Задания

1. `task_1_classes.py` - Основы классов
2. `task_2_methods.py` - Методы и атрибуты
3. `task_3_inheritance.py` - Наследование
