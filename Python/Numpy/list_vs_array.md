# Python Lists and NumPy Arrays

파이썬 리스트와 NumPy 배열에서 값을 추가하고 꺼내는 방법, 숫자와 문자열을 함께 넣었을 때의 차이를 정리했다.

## 1. 값 추가하기

리스트의 `append()`는 기존 리스트에 값을 추가한다. 반환값은 `None`이므로 `a = a.append(4)`라고 쓰면 `a`에 `None`이 저장된다.

```python
a = [1, 2, 3]
a.append(4)

print(a)  # [1, 2, 3, 4]
```

NumPy의 `np.append()`는 값이 추가된 새 배열을 반환한다. 원래 배열 `b`의 값은 그대로다.

```python
import numpy as np

b = np.array([1, 2, 3])
new_b = np.append(b, 4)

print(b)      # [1 2 3]
print(new_b)  # [1 2 3 4]
```

## 2. 숫자와 문자열을 함께 넣으면?

리스트는 요소마다 자료형을 유지한다. 아래 예제에서 NumPy 배열은 하나의 자료형(`dtype`)을 사용하기 위해 숫자도 문자열로 변환한다.

```python
a = [1, 2, "banana"]
b = np.array(a)

print(type(a[0]).__name__)  # int
print(type(b[0]).__name__)  # str_
```

## 3. 2차원에서 값 꺼내기

행(`row`)은 가로줄, 열(`column`)은 세로줄이다. 파이썬은 인덱스를 `0`부터 세므로 두 번째 행과 두 번째 열의 인덱스는 각각 `1`이다.

```python
a = [[1, 2, 3], [4, 5, 6]]
b = np.array(a)

print(a[1])     # [4, 5, 6] → 두 번째 행
print(a[1][1])  # 5 → 두 번째 행에서 두 번째 값
print(b[1][1])  # 5
print(b[1, 1])  # 5 → 행과 열을 한 번에 지정
print(b.shape)  # (2, 3) → 2행 3열
```

중첩 리스트에서는 `a[1][1]`처럼 행을 꺼낸 뒤 그 안에서 값을 고른다. `a[1, 1]`을 실행하면 `TypeError`가 난다. NumPy 배열에서는 두 방식 모두 사용할 수 있다.