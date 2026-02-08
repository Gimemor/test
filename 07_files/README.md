# Работа с файлами

## Чтение файлов

```python
# Чтение всего файла
with open('file.txt', 'r', encoding='utf-8') as f:
    content = f.read()
    print(content)

# Чтение построчно
with open('file.txt', 'r', encoding='utf-8') as f:
    for line in f:
        print(line.strip())

# Чтение всех строк в список
with open('file.txt', 'r', encoding='utf-8') as f:
    lines = f.readlines()
```

## Запись в файлы

```python
# Запись (перезаписывает файл)
with open('file.txt', 'w', encoding='utf-8') as f:
    f.write("Привет, мир!\n")
    f.write("Вторая строка\n")

# Дозапись в конец
with open('file.txt', 'a', encoding='utf-8') as f:
    f.write("Дополнительная строка\n")

# Запись списка строк
lines = ["строка 1\n", "строка 2\n"]
with open('file.txt', 'w', encoding='utf-8') as f:
    f.writelines(lines)
```

## Режимы открытия файлов

- `'r'` - чтение (файл должен существовать)
- `'w'` - запись (создает новый или перезаписывает)
- `'a'` - дозапись в конец
- `'r+'` - чтение и запись
- `'b'` - бинарный режим (например, `'rb'`, `'wb'`)

## Проверка существования файла

```python
import os

if os.path.exists('file.txt'):
    print("Файл существует")

# Получить размер файла
size = os.path.getsize('file.txt')
```

## Работа с путями

```python
import os

# Текущая директория
current_dir = os.getcwd()

# Объединение путей
path = os.path.join('folder', 'file.txt')

# Создание директории
os.makedirs('new_folder', exist_ok=True)
```

## Задания

1. `task_1_reading.py` - Чтение файлов
2. `task_2_writing.py` - Запись в файлы
3. `task_3_practice.py` - Практические задачи
