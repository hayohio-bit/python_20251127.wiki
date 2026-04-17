# ⚙️ 03. 함수 - def, lambda, 재귀

> [[Home]] | 이전: [[제어문 - 조건문과 반복문|이전]] | 03 | [[자료구조 - List, Tuple, Dict, Set|다음: 자료구조]]

---

## 1. 함수 정의 (def)

```python
def 함수이름(매개변수):
    # 실행 코드
    return 반환값
```

```python
def greet(name):
    return f"Hello, {name}!"

result = greet("Python")  # "Hello, Python!"
print(result)
```

### 매개변수 종류

```python
# 1. 위치 인자 (positional)
def add(a, b):
    return a + b

add(1, 2)        # a=1, b=2
add(b=2, a=1)    # 키워드 인자로 순서 무관하게

# 2. 기본값 매개변수
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

greet("Alice")             # Hello, Alice!
greet("Bob", "Hi")         # Hi, Bob!

# 3. *args - 가변 위치 인자 (tuple로 받음)
def add_all(*args):
    return sum(args)

add_all(1, 2, 3, 4)       # 10

# 4. **kwargs - 가변 키워드 인자 (dict로 받음)
def print_info(**kwargs):
    for k, v in kwargs.items():
        print(f"{k}: {v}")

print_info(name="Alice", age=25)

# 5. 순서: positional > *args > keyword-only > **kwargs
def func(a, b, *args, sep=",", **kwargs):
    pass
```

### 반환값 (return)

```python
# 여러 값 반환 (tuple)
def min_max(lst):
    return min(lst), max(lst)

lo, hi = min_max([3, 1, 4, 1, 5])  # 언팡킹
print(lo, hi)  # 1 5

# return 없으면 None 반환
def do_nothing():
    pass

print(do_nothing())  # None
```

---

## 2. 스코프와 네임스페이스

```python
# 전역 변수 vs 지역 변수
x = 10  # 전역

def foo():
    x = 20       # 지역 (foo 내부)
    print(x)     # 20

foo()
print(x)        # 10 (전역은 변하지 않음)

# global 키워드
def update():
    global x
    x = 99

update()
print(x)  # 99

# nonlocal (중첩함수)
def outer():
    count = 0
    def inner():
        nonlocal count
        count += 1
    inner()
    return count  # 1
```

---

## 3. lambda (익명 함수)

```python
# lambda 매개변수: 표현식
func = lambda x: x * 2
print(func(5))   # 10

# 복수 매개변수
add = lambda a, b: a + b
print(add(3, 4))  # 7

# sorted와 조합
students = [("Alice", 90), ("Bob", 85), ("Charlie", 95)]
sorted_by_score = sorted(students, key=lambda x: x[1])
print(sorted_by_score)  # score 기준 오름차순

# map, filter와 조합
nums = [1, 2, 3, 4, 5]
doubles = list(map(lambda x: x * 2, nums))    # [2,4,6,8,10]
evens = list(filter(lambda x: x % 2 == 0, nums))  # [2,4]
```

> ⚠️ lambda는 단순 로직에만 사용. 복잡한 로직은 def로 작성할 것

---

## 4. 일급 함수 (First-Class Function)

```python
# 함수를 변수에 할당
my_func = print
my_func("Hello")  # Hello

# 함수를 인자로 전달
def apply(func, value):
    return func(value)

apply(str.upper, "hello")  # HELLO

# 함수를 반환
def make_multiplier(n):
    def multiply(x):
        return x * n
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5))  # 10
print(triple(5))  # 15
```

---

## 5. 재귀 함수 (Recursion)

```python
# 팬토리얼
def factorial(n):
    if n <= 1:          # 기저 조건 (Base Case)
        return 1
    return n * factorial(n - 1)  # 재귀 호출

print(factorial(5))  # 120

# 피보나치
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

# 재귀 대신 루프로 최적화
def fib_loop(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

> ⚠️ Python의 기본 재귀 한곌: 1000 (sys.setrecursionlimit 으로 변경 가능)

---

## 6. 유용한 함수 패턴

```python
# map() - 모든 요소에 함수 적용
nums = ["1", "2", "3"]
ints = list(map(int, nums))     # [1, 2, 3]

# filter() - 조건 필터링
evens = list(filter(lambda x: x % 2 == 0, range(10)))  # [0,2,4,6,8]

# sorted(key=) - 커스텀 정렬
words = ["banana", "apple", "cherry"]
sorted(words, key=len)           # 길이 순 정렬
sorted(words, key=str.lower)     # 대소문자 무시

# max/min(key=)
max(words, key=len)              # 가장 긴 단어
```

---

## ✅ 요약

| 항목 | 핵심 |
|------|------|
| `def` | 일반 함수 정의 |
| `return` | 반환값 (없으면 None) |
| `*args` | 가변 위치 인자 (tuple) |
| `**kwargs` | 가변 키워드 인자 (dict) |
| `lambda` | 익명 함수 (단순 로직에 사용) |
| 재귀 | 기저조건 필수, 스택오버플로우 주의 |

---

> [[제어문 - 조건문과 반복문|◀ 이전]] | [[Home]] | [[자료구조 - List, Tuple, Dict, Set|다음 ▶]]