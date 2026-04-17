# 🐍 01. Python 기초 - 변수, 자료형, 연산자

> [[Home]] | 01 | [[02-제어문---조건문과-반복문|다음: 제어문]]

---

## 1. 변수 (Variables)

```python
# 변수 할당 (타입 선언 불필요)
name = "Python"     # str
age = 3             # int
pi = 3.14           # float
is_fun = True       # bool

# 다중 할당
a, b, c = 1, 2, 3
x = y = z = 0

# 변수 이름 규칙
# - 소문자, 숫자, 언더스코어 사용
# - 숫자로 시작 불가
# - 예약어 사용 불가 (if, for, while, def, class ...)
# - snake_case 관행
```

### 변수 확인
```python
type(x)     # 타입 확인
id(x)       # 메모리 주소
```

---

## 2. 자료형 (Data Types)

### 2-1. 숫자형 (Numeric)

```python
# int - 정수
a = 10
b = -5
c = 0

# float - 실수
pi = 3.14159
e = 2.71e3     # 지수 표기: 2710.0

# complex - 복소수
z = 3 + 4j
print(z.real)  # 3.0
print(z.imag)  # 4.0

# 진수 리터럴
bin_n = 0b1010  # 2진수 = 10
oct_n = 0o12    # 8진수 = 10
hex_n = 0xA     # 16진수 = 10
```

### 2-2. 불린형 (Boolean)

```python
t = True
f = False

# Truthy / Falsy
# Falsy: 0, 0.0, "", [], {}, set(), None
# Truthy: 위를 제외한 모든 값

bool(0)    # False
bool("")   # False
bool([])   # False
bool(1)    # True
bool("hi") # True
```

### 2-3. None

```python
x = None
print(x is None)   # True (동일성 비교는 ==이 아닌 is 사용)
```

---

## 3. 형 변환 (Type Conversion)

### 명시적 형 변환

```python
# int()
int("10")      # 10
int(3.9)       # 3 (소수점 버림)
int(True)      # 1

# float()
float("3.14")  # 3.14
float(10)      # 10.0

# str()
str(100)       # "100"
str(3.14)      # "3.14"

# bool()
bool(0)        # False
bool(""  )     # False
bool("abc")    # True

# list(), tuple(), set()
list("abc")          # ['a', 'b', 'c']
list(range(5))       # [0, 1, 2, 3, 4]
tuple([1, 2, 3])     # (1, 2, 3)
set([1, 1, 2, 3])    # {1, 2, 3}
```

---

## 4. 연산자 (Operators)

### 4-1. 산술 연산자

| 연산자 | 의미 | 예시 |
|--------|------|------|
| `+` | 덧셈 | `3 + 2 = 5` |
| `-` | 뺄셈 | `3 - 2 = 1` |
| `*` | 곱셈 | `3 * 2 = 6` |
| `/` | 나누기(실수) | `7 / 2 = 3.5` |
| `//` | 정수 나누기 | `7 // 2 = 3` |
| `%` | 나머지 | `7 % 2 = 1` |
| `**` | 제곱 | `2 ** 3 = 8` |

```python
print(10 / 3)   # 3.3333...
print(10 // 3)  # 3
print(10 % 3)   # 1
print(2 ** 8)   # 256
```

### 4-2. 비교 연산자

```python
# ==, !=, >, <, >=, <=
a, b = 5, 3
print(a == b)  # False
print(a != b)  # True
print(a > b)   # True
print(a >= 5)  # True
```

### 4-3. 논리 연산자

```python
# and, or, not
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# 단라 평가 (Short-circuit evaluation)
x = 0
result = x != 0 and 10 / x > 1  # x==0이면 and 이후 평가 안 함
```

### 4-4. 대입 연산자

```python
x = 10
x += 5   # x = x + 5 => 15
x -= 3   # x = x - 3 => 12
x *= 2   # x = x * 2 => 24
x //= 5  # x = x // 5 => 4
x **= 2  # x = x ** 2 => 16
```

### 4-5. 멤버십 연산자

```python
# in, not in
fruits = ["apple", "banana", "cherry"]
print("apple" in fruits)      # True
print("grape" not in fruits)  # True

# is, is not ()메모리 주소 비교)
a = [1, 2, 3]
b = a
c = [1, 2, 3]
print(a is b)   # True (같은 객체)
print(a is c)   # False (다른 객체, 값은 같아도)
print(a == c)   # True (값 비교)
```

### 4-6. 연산자 우선순위

```
() > ** > +x/-x/~x > * / // % > + - > << >> > & > ^ > | > 비교 > not > and > or
```

---

## 5. 입출력 (Input / Output)

```python
# 출력
print("Hello, World!")
print("name:", name, "age:", age)   # 콤마로 구분
print("a", "b", sep="-")           # a-b
print("end없음", end="")             # 줄바꿼 없이

# 입력 (input은 항상 str 반환)
name = input("이름을 입력하세요: ")
age = int(input("나이를 입력하세요: "))  # int 변환 필수!
```

---

## ✅ 요약

| 항목 | 핵심 |
|------|------|
| 변수 | 동적 타입, snake_case |
| 숫자형 | int, float, complex |
| 불린 | True/False, Truthy/Falsy 주의 |
| 형변환 | int(), float(), str(), list() |
| 연산자 | /는 실수나누기, //는 정수나뉔기, **는 제곱 |

---

> [[Home|폴 Home]] | [[02-제어문---조건문과-반복문|다음 ▶]]