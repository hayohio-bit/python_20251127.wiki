# ✨ 10. 고급 기능 - Comprehension, Decorator, Generator

> [[Home]] | 이전: [[예외 처리|예외 처리]] | 10 | [[표준 라이브러리|표준 라이브러리]]

---

## 1. Comprehension (내포 표현)

### 리스트 내포
```python
# 기본 형태
squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# 조건 포함
evens = [x for x in range(20) if x % 2 == 0]

# 중첩
matrix = [[i*j for j in range(1,4)] for i in range(1,4)]
```

### 딕셔너리 내포
```python
square_dict = {x: x**2 for x in range(5)}
# {0:0, 1:1, 2:4, 3:9, 4:16}
```

### 집합 내포
```python
unique_squares = {x**2 for x in range(-3, 4)}
# {0, 1, 4, 9}
```

### 제너레이터 표현식
```python
gen = (x**2 for x in range(10))  # () 사용
print(next(gen))  # 0
# 메모리 효율적
```

---

## 2. 데코레이터 (Decorator)

```python
# 기초 데코레이터
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("함수 실행 전")
        result = func(*args, **kwargs)
        print("함수 실행 후")
        return result
    return wrapper

@my_decorator
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("Alice")
# 함수 실행 전
# Hello, Alice!
# 함수 실행 후
```

```python
# 실용 예시: 실행 시간 측정
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__}: {end-start:.3f}s")
        return result
    return wrapper

@timer
def slow_func():
    time.sleep(1)
```

---

## 3. 제너레이터 (Generator)

```python
# yield로 매번 하나씩 반환
def count_up(n):
    for i in range(n):
        yield i  # 여기서 일시 정지

gen = count_up(3)
print(next(gen))  # 0
print(next(gen))  # 1
print(next(gen))  # 2
# next(gen) -> StopIteration

# for로 순회
for val in count_up(5):
    print(val)
```

---

## 4. 이터레이터 (Iterator)

```python
class Countdown:
    def __init__(self, start):
        self.current = start
    
    def __iter__(self):   # iter() 호출 시
        return self
    
    def __next__(self):   # next() 호출 시
        if self.current <= 0:
            raise StopIteration
        val = self.current
        self.current -= 1
        return val

for n in Countdown(3):
    print(n)  # 3, 2, 1
```

---

## ✅ 요약

| 기능 | 설명 |
|------|------|
| List Comprehension | `[x for x in ...]` |
| Dict Comprehension | `{k: v for ...}` |
| Generator | `yield`, 메모리 효율적 |
| Decorator | `@wrapper`, 함수 보강 |

---

> [[◀ 이전|예외 처리]] | [[Home]] | [[다음 ▶|표준 라이브러리]]