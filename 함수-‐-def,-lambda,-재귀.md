# ⚙️ 03. 함수 - def, lambda, 재귀

> [[Home]] | 이전: [[제어문 - 조건문과 반복문|제어문 - 조건문과 반복문]] | 03 | [[다음: 자료구조|자료구조 ‐ List, Tuple, Dict, Set]]

---

## 1. 함수 정의 (def)
함수는 특정 작업을 수행하는 코드의 집합입니다.

```python
def 함수이름(매개변수):
    # 실행 코드
    return 반환값
```

### 기본 예시
```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Python")) # Hello, Python!
```

## 2. 매개변수와 인수

### 위치 인수 및 키워드 인수
```python
def describe_pet(animal_type, pet_name):
    print(f"I have a {animal_type} named {pet_name}.")

describe_pet("Hamster", "Harry") # 위치 인수
describe_pet(pet_name="Harry", animal_type="Hamster") # 키워드 인수
```

### 기본 매개변수 (Default Parameters)
```python
def greet(name, message="안녕하세요"):
    return f"{name}님, {message}!"

print(greet("철수")) # 철수님, 안녕하세요!
```

### 가변 인수 (*args, **kwargs)
- `*args`: 여러 개의 인수를 튜플(Tuple)로 받음
- `**kwargs`: 여러 개의 키워드 인수를 딕셔너리(Dict)로 받음

```python
def print_args(*args):
    print(args)

def print_kwargs(**kwargs):
    print(kwargs)

print_args(1, 2, 3) # (1, 2, 3)
print_kwargs(a=1, b=2) # {'a': 1, 'b': 2}
```

## 3. 람다 함수 (lambda)
이름 없이 한 줄로 정의되는 익명 함수입니다.

```python
# lambda 매개변수: 표현식
add = lambda x, y: x + y
print(add(5, 3)) # 8

# sorted 등에서 key로 자주 사용
pairs = [(1, 'one'), (2, 'two'), (3, 'three'), (4, 'four')]
pairs.sort(key=lambda pair: pair[1])
```

## 4. 재귀 함수 (Recursion)
함수 내부에서 자기 자신을 호출하는 함수입니다. 반드시 **종료 조건**이 필요합니다.

```python
def factorial(n):
    if n == 1: # 종료 조건
        return 1
    return n * factorial(n - 1)

print(factorial(5)) # 120
```

---
> [[◀ 이전: 제어문|제어문 ‐ 조건문과 반복문]] | [[Home]] | [[다음: 자료구조 ▶|자료구조 ‐ List, Tuple, Dict, Set]]
---