# 🐍 Python 완전 정복 Wiki

> 부트캠프(2025.11.27~) Python 학습 내용을 체계적으로 정리한 레퍼런스 위키입니다.  
> 필요한 개념, 문법, 예시를 빠르게 찾아볼 수 있도록 구성되어 있습니다.

---

## 📚 목차 (Table of Contents)

| # | 주제 | 주요 내용 |
|---|------|-----------|
| 01 | [[Python 기초 - 변수, 자료형, 연산자]] | 변수 선언, 기본 자료형, 형변환, 연산자 |
| 02 | [[제어문 - 조건문과 반복문]] | if/elif/else, for, while, break/continue |
| 03 | [[함수 - def, lambda, 재귀]] | 함수 정의, 매개변수, 람다, 재귀함수 |
| 04 | [[자료구조 - List, Tuple, Dict, Set]] | 리스트, 튜플, 딕셔너리, 집합 |
| 05 | [[문자열 처리]] | 문자열 메서드, 슬라이싱, 포매팅 |
| 06 | [[파일 입출력]] | 파일 읽기/쓰기, with문, CSV, JSON |
| 07 | [[객체지향 프로그래밍 - OOP]] | 클래스, 상속, 캡슐화, 다형성 |
| 08 | [[모듈과 패키지]] | import, 표준 모듈, pip, 가상환경 |
| 09 | [[예외 처리]] | try/except/finally, 사용자 정의 예외 |
| 10 | [[고급 기능 - Comprehension, Decorator, Generator]] | 리스트 내포, 데코레이터, 제너레이터, 이터레이터 |
| 11 | [[표준 라이브러리]] | os, sys, datetime, math, random, collections 등 |
| 12 | [[실용 예제와 팁]] | 자주 쓰는 패턴, 코딩 팁, 면접 대비 문법 정리 |

---

## 🗂️ 빠른 참조 (Quick Reference)

### 자료형 한눈에 보기
```python
# 숫자형
x = 10          # int
y = 3.14        # float
z = 1 + 2j      # complex

# 문자열
s = "Hello, Python!"

# 불린
b = True

# 컬렉션
my_list  = [1, 2, 3]           # list   - 순서O, 중복O, 변경O
my_tuple = (1, 2, 3)           # tuple  - 순서O, 중복O, 변경X
my_dict  = {"key": "value"}    # dict   - 키-값 쌍
my_set   = {1, 2, 3}           # set    - 순서X, 중복X
```

### 자주 쓰는 내장 함수
```python
len()      # 길이
range()    # 범위 생성
type()     # 타입 확인
print()    # 출력
input()    # 입력
int()      # 정수 변환
str()      # 문자열 변환
list()     # 리스트 변환
dict()     # 딕셔너리 변환
sorted()   # 정렬(새 객체)
reversed() # 역순
enumerate()# 인덱스+값 동시 순회
zip()      # 여러 이터러블 묶기
map()      # 함수 적용
filter()   # 조건 필터링
sum()      # 합계
max()      # 최댓값
min()      # 최솟값
abs()      # 절댓값
round()    # 반올림
```

---

## 🧭 학습 로드맵

```
기초 문법
  ├── 변수 & 자료형
  ├── 연산자
  └── 입출력 (input/print)
        ↓
제어 흐름
  ├── 조건문 (if/elif/else)
  └── 반복문 (for/while)
        ↓
함수와 모듈화
  ├── 함수 정의 (def)
  ├── 람다 (lambda)
  └── 모듈 (import)
        ↓
자료구조
  ├── List / Tuple
  ├── Dict / Set
  └── 문자열 심화
        ↓
객체지향 (OOP)
  ├── 클래스 & 객체
  ├── 상속 & 오버라이딩
  └── 캡슐화 & 다형성
        ↓
고급 기능
  ├── Comprehension
  ├── Decorator
  ├── Generator / Iterator
  └── 예외 처리
        ↓
실전 활용
  ├── 파일 I/O
  ├── 표준 라이브러리
  └── 실용 예제
```

---

## 📌 이 Wiki 사용법

- **개념 검색**: 상단 Wiki 검색창에서 키워드로 검색
- **페이지 이동**: 위 목차의 링크 클릭
- **빠른 참조**: 이 Home 페이지의 Quick Reference 섹션 활용
- **예제 코드**: 각 페이지에 실행 가능한 코드 예시 포함

---

*마지막 업데이트: 2026-04-17*