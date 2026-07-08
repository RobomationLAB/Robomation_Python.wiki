# PID26 (PID-26 환경 센서)

CheeseStick 의 PID 슬롯에 장착하는 환경 센서 모듈입니다.  
온도, 습도, 기압을 측정합니다.

## 인스턴스 선언

```python
cheesestick = CheeseStick(0)
pid26 = cheesestick.PID26()
```

## 함수

### `start`

PID26 (환경 센서: 온도/습도/기압) 을 초기화합니다. 다른 함수를 사용하기 전에 한 번 호출해야 합니다.

**매개변수**: 없음

**예제**

```python
cheesestick = CheeseStick(0)
pid26 = cheesestick.PID26()
pid26.start()
```

---

### `temperature`

PID26 환경 센서의 온도 측정값을 반환합니다.

**매개변수**: 없음

**반환값**

온도 측정값 (정수 / 실수)

**예제**

```python
cheesestick = CheeseStick(0)
pid26 = cheesestick.PID26()
pid26.start()
pid26.temperature()
```

---

### `humidity`

PID26 환경 센서의 습도 측정값을 반환합니다.

**매개변수**: 없음

**반환값**

습도 측정값 (정수 / 실수)

**예제**

```python
cheesestick = CheeseStick(0)
pid26 = cheesestick.PID26()
pid26.start()
pid26.humidity()
```

---

### `pressure`

PID26 환경 센서의 기압 측정값을 반환합니다.

**매개변수**: 없음

**반환값**

기압 측정값 (정수 / 실수)

**예제**

```python
cheesestick = CheeseStick(0)
pid26 = cheesestick.PID26()
pid26.start()
pid26.pressure()
```

---
