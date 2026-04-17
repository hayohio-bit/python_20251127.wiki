# 📊 04. 자료구조 - List, Tuple, Dict, Set

> [[Home]] | 이전: [[함수|함수 - def, lambda, 재귀]] | 04 | [[문자열 처리|문자열 처리]]

---

## 1. 리스트 (List)

> 순서가 있고, 중복 허용, **변경 가능** (mutable)

```python
# 선언
fruits = ["apple", "banana", "cherry"]
nums = [1, 2, 3, 4, 5]
mixed = [1, "text", 3.14, True]  # 타입 혼합 가능

# 빈 리스트
empty = []
empty2 = list()
```

### 인덱싱 & 슬라이싱

```python
arr = [10, 20, 30, 40, 50]

# 인덱싱 (음수는 뒤에서부터)
print(arr[0])    # 10
print(arr[-1])   # 50
print(arr[-2])   # 40

# 슬라이싱 [start:end:step]
print(arr[1:4])    # [20, 30, 40] (1번 인덱스부터 4 전까지)
print(arr[:3])     # [10, 20, 30] (처음부터 3 전까지)
print(arr[2:])     # [30, 40, 50] (2번부터 끝까지)
print(arr[::2])    # [10, 30, 50] (2칸씩 건너뛰기)
print(arr[::-1])   # [50, 40, 30, 20, 10] (역순)
```

### 메서드

```python
lst = [1, 2, 3]

# 추가
lst.append(4)         # [1, 2, 3, 4]
lst.insert(1, 99)     # [1, 99, 2, 3, 4] (1번 위치에 삽입)
lst.extend([5, 6])    # [1, 99, 2, 3, 4, 5, 6] (리스트 확장)

# 제거
lst.remove(99)        # 99 제거 (첫 번째 발견만)
popped = lst.pop()    # 마지막 요소 제거 및 반환
popped2 = lst.pop(0)  # 0번 인덱스 제거 및 반환
lst.clear()           # 모두 제거

# 검색
nums = [1, 2, 3, 2, 1]
print(nums.index(2))  # 1 (2가 처음 나오는 인덱스)
print(nums.count(1))  # 2 (1의 개수)

# 정렬
lst = [3, 1, 4, 1, 5]
lst.sort()            # [1, 1, 3, 4, 5] (in-place 정렬)
lst.sort(reverse=True) # [5, 4, 3, 1, 1] (내림차순)
lst.reverse()         # 역순으로 변경 (in-place)

# sorted() vs sort()
original = [3, 1, 2]
sorted_list = sorted(original)  # 새 리스트 반환 [1,2,3]
print(original)                  # [3, 1, 2] (원본 변화 없음)
```

---

## 2. 튜플 (Tuple)

> 순서가 있고, 중복 허용, **변경 불가** (immutable)

```python
# 선언
point = (3, 5)
colors = ("red", "green", "blue")
single = (42,)     # 원소 하나인 튜플은 콤마 필수!

# 괄호 생략 가능
coord = 10, 20     # (10, 20)

# 인덱싱은 리스트와 동일
print(point[0])    # 3

# 튜플 언팡킹
x, y = point
print(x, y)        # 3 5
```

### 튜플 vs 리스트

| 특성 | List | Tuple |
|------|------|-------|
| 변경 | O | X |
| 메모리 | 더 큼 | 더 작음 |
| 속도 | 느림 | 빠름 |
| 사용처 | 동적 데이터 | 고정 데이터, 함수 반환 |

---

## 3. 딕셔너리 (Dictionary)

> **key-value 쌍**, 순서 없음 (Python 3.7+에서는 삽입 순서 보장)

```python
# 선언
person = {
    "name": "Alice",
    "age": 25,
    "city": "Seoul"
}

# 접근
print(person["name"])         # "Alice"
print(person.get("age"))      # 25
print(person.get("job", "N/A")) # "N/A" (키가 없으면 기본값)

# 추가/수정
person["job"] = "Developer"   # 추가
person["age"] = 26            # 수정

# 제거
del person["city"]
removed = person.pop("age")   # 키 제거 및 값 반환

# 순회
for key in person:
    print(key, person[key])

for key in person.keys():
    print(key)

for value in person.values():
    print(value)

for key, value in person.items():
    print(f"{key}: {value}")

# 메서드
person.update({"email": "alice@example.com"})  # 병합
keys = person.keys()      # dict_keys 객체
values = person.values()  # dict_values 객체
```

---

## 4. 집합 (Set)

> **중복 불가**, 순서 없음, 변경 가능

```python
# 선언
fruits = {"apple", "banana", "cherry"}
nums = {1, 2, 3, 3, 3}  # 중복 제거 -> {1, 2, 3}

# 빈 집합
empty = set()  # {} 는 빈 dict임에 주의!

# 추가/제거
fruits.add("orange")
fruits.remove("banana")   # 없으면 KeyError
fruits.discard("grape")   # 없어도 에러 안 남

# 집합 연산
set1 = {1, 2, 3}
set2 = {3, 4, 5}

print(set1 | set2)  # 합집합 {1, 2, 3, 4, 5}
print(set1 & set2)  # 교집합 {3}
print(set1 - set2)  # 차집합 {1, 2}
print(set1 ^ set2)  # 대칭차 {1, 2, 4, 5}

# 메서드
set1.union(set2)         # | 와 동일
set1.intersection(set2)  # & 와 동일
set1.difference(set2)    # - 와 동일
```

---

## ✅ 비교표

| 특성 | List | Tuple | Dict | Set |
|------|------|-------|------|-----|
| 순서 | O | O | O (3.7+) | X |
| 중복 | O | O | key는 X | X |
| 변경 | O | X | O | O |
| 인덱싱 | O | O | key로 | X |
| 사용처 | 동적 데이터 | 고정 | key-value | 중복 제거 |

---

> [[◀ 이전|함수 - def, lambda, 재귀]] | [[Home]] | [[다음 ▶|문자열 처리]]