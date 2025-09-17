# 🧮 Задание 1: Калькулятор на Python

## Описание
Создайте простой калькулятор на Python, который выполняет основные математические операции. Это задание поможет освоить основы программирования на Python, включая функции, циклы, условные операторы и обработку пользовательского ввода.

## Цели обучения
- Освоить основы синтаксиса Python
- Понять работу с функциями
- Изучить обработку пользовательского ввода
- Понять основы тестирования
- Научиться документировать код

## Требования

### Функциональные требования
- [ ] Калькулятор должен выполнять операции: сложение, вычитание, умножение, деление
- [ ] Поддержка работы с десятичными числами
- [ ] Обработка ошибок (деление на ноль, неверный ввод)
- [ ] Возможность выполнения цепочки операций
- [ ] История выполненных операций
- [ ] Возможность очистки истории

### Технические требования
- [ ] Код должен быть написан на Python 3.8+
- [ ] Использование функций для каждой операции
- [ ] Обработка исключений
- [ ] Документация функций (docstrings)
- [ ] Unit тесты для основных функций
- [ ] Читаемый и понятный код

## Пошаговое выполнение

### Шаг 1: Базовая структура
```python
def add(a, b):
    """Сложение двух чисел"""
    return a + b

def subtract(a, b):
    """Вычитание двух чисел"""
    return a - b

def multiply(a, b):
    """Умножение двух чисел"""
    return a * b

def divide(a, b):
    """Деление двух чисел"""
    if b == 0:
        raise ValueError("Деление на ноль невозможно")
    return a / b
```

### Шаг 2: Основной интерфейс
```python
def main():
    """Основная функция калькулятора"""
    history = []
    
    while True:
        print("\n=== КАЛЬКУЛЯТОР ===")
        print("1. Сложение")
        print("2. Вычитание")
        print("3. Умножение")
        print("4. Деление")
        print("5. История операций")
        print("6. Выход")
        
        choice = input("Выберите операцию (1-6): ")
        
        if choice == '6':
            break
        elif choice in ['1', '2', '3', '4']:
            try:
                a = float(input("Введите первое число: "))
                b = float(input("Введите второе число: "))
                
                if choice == '1':
                    result = add(a, b)
                    operation = f"{a} + {b} = {result}"
                elif choice == '2':
                    result = subtract(a, b)
                    operation = f"{a} - {b} = {result}"
                elif choice == '3':
                    result = multiply(a, b)
                    operation = f"{a} * {b} = {result}"
                elif choice == '4':
                    result = divide(a, b)
                    operation = f"{a} / {b} = {result}"
                
                print(f"Результат: {result}")
                history.append(operation)
                
            except ValueError as e:
                print(f"Ошибка: {e}")
            except Exception as e:
                print(f"Неожиданная ошибка: {e}")
        
        elif choice == '5':
            print("\n=== ИСТОРИЯ ОПЕРАЦИЙ ===")
            if history:
                for i, op in enumerate(history, 1):
                    print(f"{i}. {op}")
            else:
                print("История пуста")
        
        else:
            print("Неверный выбор. Попробуйте снова.")

if __name__ == "__main__":
    main()
```

### Шаг 3: Добавление тестов
```python
import unittest

class TestCalculator(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)
        self.assertEqual(add(-1, 1), 0)
        self.assertEqual(add(0, 0), 0)
    
    def test_subtract(self):
        self.assertEqual(subtract(5, 3), 2)
        self.assertEqual(subtract(0, 5), -5)
        self.assertEqual(subtract(-1, -1), 0)
    
    def test_multiply(self):
        self.assertEqual(multiply(3, 4), 12)
        self.assertEqual(multiply(-2, 3), -6)
        self.assertEqual(multiply(0, 5), 0)
    
    def test_divide(self):
        self.assertEqual(divide(10, 2), 5)
        self.assertEqual(divide(7, 3), 7/3)
        self.assertRaises(ValueError, divide, 5, 0)

if __name__ == "__main__":
    unittest.main()
```

### Шаг 4: Улучшения
- [ ] Добавить поддержку скобок
- [ ] Реализовать вычисление выражений (например, "2 + 3 * 4")
- [ ] Добавить математические функции (sin, cos, sqrt)
- [ ] Создать графический интерфейс с tkinter
- [ ] Сохранение истории в файл

## Ожидаемый результат

### Файловая структура
```
calculator/
├── calculator.py          # Основной код калькулятора
├── test_calculator.py     # Unit тесты
├── requirements.txt       # Зависимости
├── README.md             # Документация
└── examples/             # Примеры использования
    └── demo.py
```

### Демонстрация работы
```
=== КАЛЬКУЛЯТОР ===
1. Сложение
2. Вычитание
3. Умножение
4. Деление
5. История операций
6. Выход
Выберите операцию (1-6): 1
Введите первое число: 10
Введите второе число: 5
Результат: 15.0
```

## Критерии оценки

### Техническое выполнение (40%)
- [ ] Корректность математических операций
- [ ] Обработка ошибок
- [ ] Качество кода
- [ ] Прохождение всех тестов

### Документация (25%)
- [ ] Docstrings для всех функций
- [ ] Комментарии в коде
- [ ] README с инструкциями
- [ ] Примеры использования

### Тестирование (20%)
- [ ] Unit тесты для всех функций
- [ ] Тестирование граничных случаев
- [ ] Тестирование обработки ошибок
- [ ] Покрытие тестами > 80%

### Инновации (15%)
- [ ] Дополнительные функции
- [ ] Улучшенный пользовательский интерфейс
- [ ] Креативные решения
- [ ] Современные практики Python

## Полезные ресурсы

### Документация
- [Python 3 Documentation](https://docs.python.org/3/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Style Guide (PEP 8)](https://www.python.org/dev/peps/pep-0008/)

### Учебные материалы
- [Python for Beginners](https://www.python.org/about/gettingstarted/)
- [Real Python](https://realpython.com/)
- [Python.org Tutorial](https://docs.python.org/3/tutorial/)

### Инструменты
- [VS Code Python Extension](https://code.visualstudio.com/docs/python/python-tutorial)
- [PyCharm Community Edition](https://www.jetbrains.com/pycharm/)
- [Python IDLE](https://docs.python.org/3/library/idle.html)

## Следующие шаги

После завершения этого задания вы будете готовы к:
- [Задание 2: Система управления библиотекой](../02-library-management/README.md)
- Изучению более сложных концепций Python
- Работе с файлами и базами данных
- Созданию веб-приложений

---

[← Назад к списку заданий](../README.md) | [Далее → Задание 2](../02-library-management/README.md)
