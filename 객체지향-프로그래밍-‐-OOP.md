# 🏛️ 07. 객체지향 프로그래밍 (OOP)

> [[Home]] | 이전: [[파일 입출력|이전]] | 07 | [[모듈과 패키지|다음]]

---

## 1. 클래스 기초

```python
class Dog:
    # 생성자
    def __init__(self, name, age):
        self.name = name    # 인스턴스 변수
        self.age = age
    
    # 메서드
    def bark(self):
        return f"{self.name} says Woof!"

# 객체 생성
dog1 = Dog("Max", 3)
print(dog1.bark())  # Max says Woof!
```

---

## 2. 상속 (Inheritance)

```python
# 부모 클래스
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass

# 자식 클래스
class Dog(Animal):
    def speak(self):
        return f"{self.name} barks"

class Cat(Animal):
    def speak(self):
        return f"{self.name} meows"

dog = Dog("Max")
cat = Cat("Kitty")
print(dog.speak())  # Max barks
print(cat.speak())  # Kitty meows
```

---

## 3. 캡슐화 (Encapsulation)

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance  # private (외부 접근 불가)
    
    def deposit(self, amount):
        self.__balance += amount
    
    def get_balance(self):  # getter
        return self.__balance

acc = BankAccount("Alice", 1000)
acc.deposit(500)
print(acc.get_balance())  # 1500
# print(acc.__balance)  # Error!
```

---

## 4. 특수 메서드

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def __str__(self):  # print() 호출 시
        return f"{self.name} ({self.age})"
    
    def __repr__(self):  # 객체 표현
        return f"Person('{self.name}', {self.age})"
    
    def __eq__(self, other):  # == 비교
        return self.name == other.name and self.age == other.age

p = Person("Alice", 25)
print(p)  # Alice (25)
```

---

## 5. 클래스 변수 vs 인스턴스 변수

```python
class Counter:
    count = 0  # 클래스 변수 (모든 인스턴스 공유)
    
    def __init__(self):
        Counter.count += 1
        self.id = Counter.count  # 인스턴스 변수

c1 = Counter()  # count = 1
c2 = Counter()  # count = 2
print(Counter.count)  # 2
```

---

## ✅ 요약

| 개념 | 설명 |
|------|------|
| `__init__` | 생성자 |
| `self` | 인스턴스 자신 |
| 상속 | `class Child(Parent):` |
| 캡슐화 | `__` (private) |
| 특수메서드 | `__str__`, `__repr__`, `__eq__` |

---

> [[파일 입출력|◀ 이전]] | [[Home]] | [[모듈과 패키지|다음 ▶]]