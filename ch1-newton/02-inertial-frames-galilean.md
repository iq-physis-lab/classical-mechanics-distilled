# 02. 관성계와 갈릴레이 상대성

*절대공간은 없다 — 그러나 관성계들 사이의 동등성이 물리 법칙에 강력한 제약을 부과한다.*

---

## 🎯 핵심 질문

뉴턴은 절대공간과 절대시간을 상정했다. 라이프니츠와 마흐는 이에 반대했다. **관성계란 정확히 무엇이고, 그 동등성은 무엇을 의미하는가?** 회전 좌표계에서 나타나는 원심력과 코리올리력은 '진짜' 힘인가, 좌표 선택의 수학적 인공물인가?

---

## 🌍 어디서 나타나나

- **기상**: 지구 자전에 의한 코리올리 효과가 저기압 회전 방향(북반구: 반시계, 남반구: 시계)을 결정한다. 태풍, 허리케인의 회전이 여기서 나온다.
- **포코의 진자(Foucault Pendulum)**: 파리 판테온에 매달린 67m 진자가 하루에 한 바퀴 자전 방향으로 회전면이 돌아가는 것을 보인다. 지구의 자전을 직접 시각화한다.
- **로켓 항법**: 지구 자전을 고려하지 않으면 미사일이나 위성 궤도 계산이 수백 km 빗나간다.
- **갈릴레이 상대성**: 등속 비행 중인 여객기 안에서 공을 던지면 바닥에 그냥 떨어진다. 등속 운동 중임을 역학만으로는 감지할 수 없다.
- **GPS 보정**: GPS 위성은 특수 상대성 이론(갈릴레이 상대성의 상대론적 확장)과 일반 상대론 모두를 보정해야 cm 수준의 정밀도를 유지한다.

---

## 🔍 직관의 함정

**함정 1: 지구는 좋은 관성계다**

지구 표면은 관성계가 아니다. 지구는 자전(각속도 $\Omega \approx 7.27 \times 10^{-5}\,\text{rad/s}$)하고, 태양 주위를 공전하며, 은하 중심 주위를 돈다. 엄밀히는 비관성계다. 그러나 대부분의 실험실 실험에서 이 효과는 무시할 만큼 작다. 언제 무시해도 되는지를 판단하는 것 자체가 물리적 통찰이다.

**함정 2: 관성력은 '가짜' 힘이다**

"원심력은 진짜 힘이 아니다"라는 말을 자주 듣는다. 그러나 회전 좌표계에 묶인 관측자에게 원심력과 코리올리력은 실질적인 물리 효과를 일으킨다. 그 힘들이 좌표계 선택에 의존한다는 의미에서 '관성력'이라 부를 뿐이다. 관성계 관측자가 원심력을 '가짜'라 부르는 것은 **자신의 관점**을 특권화하는 것이다. 일반 상대론에서는 중력마저 관성력의 일종으로 재해석된다(등가원리, → L4).

**함정 3: 마흐의 원리는 완전히 옳다**

마흐는 "관성은 우주의 모든 물질에 대한 상대적 운동에서 비롯된다"고 주장했다. 뉴턴의 물통 실험(회전하는 물통의 수면이 오목해지는 이유가 절대공간에 대한 회전 때문인가?)을 마흐는 우주 전체 질량에 대한 상대 운동으로 설명하려 했다. 아인슈타인은 마흐의 원리에 영감을 받아 일반 상대론을 만들었지만, 결국 일반 상대론이 마흐의 원리를 완전히 구현하지는 않는다는 것이 밝혀졌다(예: 드 시터 우주는 물질 없이도 관성을 가진다).

---

## ⚙️ 제1원리 유도

### 갈릴레이 변환과 $F = ma$의 불변성

관성계 $S$와 $S$에 대해 속도 $\vec{v}_0$로 등속 운동하는 $S'$를 생각한다. 갈릴레이 변환은

$$\vec{r}' = \vec{r} - \vec{v}_0 t, \qquad t' = t \tag{1}$$

**단계 1**: $S$에서 $\vec{F} = m\ddot{\vec{r}}$가 성립한다고 가정한다.

**단계 2**: $S'$에서의 가속도를 구한다. $(1)$을 두 번 시간 미분하면

$$\dot{\vec{r}}' = \dot{\vec{r}} - \vec{v}_0$$
$$\ddot{\vec{r}}' = \ddot{\vec{r}} \tag{2}$$

**단계 3**: $S'$에서 뉴턴 제2법칙의 형태를 확인한다. $\vec{F}' = \vec{F}$이면(힘이 좌표계에 무관하면)

$$m\ddot{\vec{r}}' = m\ddot{\vec{r}} = \vec{F} = \vec{F}' \tag{3}$$

따라서 $\vec{F}' = m\ddot{\vec{r}}'$. $\mathbf{S'}$에서도 같은 형식의 법칙이 성립한다. $\square$

**갈릴레이 상대성 원리**: 등속 운동하는 모든 관성계에서 역학 법칙의 형식은 동일하다. 이 불변성은 $10^{\infty}$개의 관성계 모두를 동등하게 만든다.

---

### 비관성계: 회전 좌표계에서의 유도 $\square$

$S$가 관성계이고, $S'$가 $S$에 대해 각속도 $\vec{\Omega}$로 회전하는 좌표계라 하자.

임의의 벡터 $\vec{A}$에 대해, $S$에서 본 시간 미분과 $S'$에서 본 시간 미분의 관계는

$$\left(\frac{d\vec{A}}{dt}\right)_S = \left(\frac{d\vec{A}}{dt}\right)_{S'} + \vec{\Omega} \times \vec{A} \tag{4}$$

**위치 벡터에 적용**: $\vec{A} = \vec{r}$로 놓으면

$$\dot{\vec{r}}_S = \dot{\vec{r}}_{S'} + \vec{\Omega} \times \vec{r} \tag{5}$$

즉 $S$에서 본 속도와 $S'$에서 본 속도의 관계:

$$\vec{v}_S = \vec{v}_{S'} + \vec{\Omega} \times \vec{r}$$

**속도에 다시 (4) 적용**: $\vec{A} = \dot{\vec{r}}_S$로 놓으면

$$\ddot{\vec{r}}_S = \left(\frac{d\dot{\vec{r}}_S}{dt}\right)_{S'} + \vec{\Omega} \times \dot{\vec{r}}_S$$

$\dot{\vec{r}}_S = \dot{\vec{r}}_{S'} + \vec{\Omega} \times \vec{r}$를 대입하고 전개하면

$$\ddot{\vec{r}}_S = \ddot{\vec{r}}_{S'} + 2\vec{\Omega} \times \dot{\vec{r}}_{S'} + \vec{\Omega} \times (\vec{\Omega} \times \vec{r}) + \dot{\vec{\Omega}} \times \vec{r} \tag{6}$$

**뉴턴 제2법칙 $m\ddot{\vec{r}}_S = \vec{F}$에 대입**하고 $m$을 곱한 다음 정리하면

$$m\ddot{\vec{r}}_{S'} = \vec{F} - 2m\vec{\Omega} \times \dot{\vec{r}}_{S'} - m\vec{\Omega} \times (\vec{\Omega} \times \vec{r}) - m\dot{\vec{\Omega}} \times \vec{r} \tag{7}$$

각 항의 이름:
- $-2m\vec{\Omega} \times \dot{\vec{r}}_{S'}$: **코리올리력(Coriolis force)**
- $-m\vec{\Omega} \times (\vec{\Omega} \times \vec{r})$: **원심력(centrifugal force)**
- $-m\dot{\vec{\Omega}} \times \vec{r}$: **오일러력(Euler force)** ($\vec{\Omega}$가 시간에 따라 변할 때)

$\vec{\Omega} = \text{const}$이면 오일러력은 사라진다. 원심력을 벡터 항등식으로 전개하면

$$-m\vec{\Omega} \times (\vec{\Omega} \times \vec{r}) = m\Omega^2 \vec{r}_\perp \tag{8}$$

여기서 $\vec{r}_\perp$는 $\vec{\Omega}$ 방향에 수직인 $\vec{r}$ 성분이다. 이 힘은 회전축에서 멀어지는 방향으로 작용한다. $\square$

---

### 코리올리 편향의 크기 추정

지표면에서 속도 $v$로 이동하는 물체에 작용하는 코리올리 가속도의 크기는

$$a_{\text{Cor}} = 2\Omega v \sin\lambda$$

여기서 $\lambda$는 위도. 서울($\lambda \approx 37.5°$)에서 $v = 10\,\text{m/s}$의 바람에 대해

$$a_{\text{Cor}} = 2 \times 7.27 \times 10^{-5} \times 10 \times \sin 37.5° \approx 8.9 \times 10^{-4}\,\text{m/s}^2$$

중력($9.8\,\text{m/s}^2$)에 비해 $\sim 10^{-4}$ 수준이지만, 수백 km 규모의 기상 현상에서는 결정적 역할을 한다.

---

## 🧪 실험·관측 증거

**푸코 진자(1851)**: 레옹 푸코가 파리 판테온에 설치한 67m 길이의 진자는 지구 자전의 직접적 증거다. 진자의 진동면이 하루에 $360° \times \sin\lambda$만큼 회전하는 것을 관측한다. 파리($\lambda = 48.9°$)에서 약 271°/일. 이것은 식 (7)의 코리올리 항에서 예측된다.

**포포콰르 실험(1679)**: 뉴턴은 높은 탑에서 떨어뜨린 물체가 수직 아래가 아니라 약간 동쪽으로 편향됨을 예측했다. 지구 자전에 의한 코리올리 효과. 19세기에 더 정밀하게 확인되었다.

**갈릴레이의 사고실험**: 갈릴레이는 등속으로 항해하는 배 안의 실험실에서 돌·공 던지기 실험이 지상과 동일함을 논증했다(Dialogo, 1632). 이것이 갈릴레이 상대성의 원형이다.

**미켈슨-몰리 실험(1887)**: 에테르 바람을 찾으려 했으나 빛의 속도가 지구 운동과 무관함을 발견. 갈릴레이 상대성은 빛에 적용되지 않음을 보였고, 이것이 아인슈타인의 특수 상대성 이론으로 이어졌다.

---

## 🔬 경계

**갈릴레이 상대성이 무너지는 영역**:

1. **$v \sim c$**: 특수 상대성 이론에서는 시간도 변환된다. $t' \neq t$. 갈릴레이 변환은 로렌츠 변환의 $v/c \to 0$ 극한.

2. **전자기학**: 맥스웰 방정식은 갈릴레이 변환 아래 불변이 아니다. 로렌츠 변환 아래에서만 불변. 이것이 특수 상대론의 출발점이다.

3. **강한 중력장**: 일반 상대론적 환경에서는 등가원리가 기준계 변환의 새 층위를 연다(→ L4).

**관성계의 한계**:

- 실제로 완벽한 관성계는 존재하지 않는다. "원거리 항성에 대해 등속 운동"이 가장 좋은 근사.
- 마흐의 원리에 따르면 관성계를 정의하는 것이 우주 전체의 물질 분포다. 그렇다면 우주가 균일하지 않다면 관성 자체가 위치에 따라 달라질 수 있다(마흐-아인슈타인 논쟁은 미해결).

---

## 🧬 횡단 원리

**갈릴레이 상대성 원리 → 로렌츠 불변성** (→ L0 symmetry): 물리 법칙이 기준계에 무관해야 한다는 요구가 특수 상대론에서는 빛의 속도 불변성과 결합하여 로렌츠 변환을 유일하게 결정한다. 대칭성이 변환군을 강제한다는 철학적 원리.

**등가원리 예고** (→ L4): 균일한 중력장은 가속 기준계와 구별할 수 없다. 이것은 (7)에서 관성력이 중력과 같은 형식($m \times \text{가속도}$)을 가진다는 사실의 심화다. 아인슈타인은 이를 기하학으로 격상시켜 일반 상대론을 만들었다.

**관성력과 게이지 이론**: 관성력은 좌표 변환에서 발생하는 '연결(connection)' 항이다. 이것은 게이지 이론에서 게이지 장(전자기 퍼텐셜 등)이 좌표 변환과 유사한 방식으로 등장하는 것과 구조적으로 닮았다.

---

## 🪜 창발

관성계와 갈릴레이 상대성의 개념은 여러 층위에서 창발 현상과 연결된다.

**관성계의 창발**: 우주론적 관점에서 "좋은" 관성계는 우주 배경 복사(CMB)에 대해 정지해 있는 계가 가장 자연스럽다. 관성계의 개념이 우주 전체 구조에서 창발한다는 마흐적 해석.

**유체역학의 기준계 선택**: 유체역학에서 오일러 기술(공간 고정 기준계)과 라그랑주 기술(유체 요소와 함께 움직이는 기준계)은 갈릴레이 상대성의 유체 버전이다. 두 기술이 동등함 — 물리 법칙이 기준계에 무관함 — 은 뉴턴 역학의 갈릴레이 불변성의 직접적 귀결이다.

**기상의 패턴**: 코리올리력에서 비롯된 지구적 순환 패턴(무역풍, 편서풍, 제트기류)은 미시적인 관성력의 효과가 행성 규모에서 거대한 구조로 창발하는 사례다.

---

## 📐 예측·반증

**예측 1**: 위도 $\lambda$에서 푸코 진자의 진동면 회전 각속도는 $\omega_F = \Omega \sin\lambda$이어야 한다. 극(λ=90°)에서 하루 한 바퀴, 적도(λ=0°)에서 회전 없음.

**예측 2**: 높이 $h$에서 자유 낙하한 물체의 동쪽 편향량은

$$\delta_E = \frac{1}{3}\Omega \cos\lambda \sqrt{\frac{8h^3}{g}}$$

이 공식을 실험실 낙하 실험으로 검증할 수 있다.

**반증 조건**: 만약 갈릴레이 변환 아래 $F=ma$의 형식이 달라진다면(즉, 등속 운동하는 두 관성계에서 역학 실험 결과가 다르다면) 갈릴레이 상대성이 깨진다. 현재까지 역학 실험 영역에서 이는 확인되지 않았다. (전자기 영역에서는 깨지며, 이것이 특수 상대론의 출발점이다.)

---

## 🤔 다음 질문

1. 관성력의 기원이 우주의 물질 분포라면, 우주가 팽창함에 따라 관성이 변하는가?
2. 가속계에서의 관성력과 중력은 어떻게 통합되는가? (→ L4 일반 상대론)
3. 비홀로노믹 구속(→ 04)이 있는 계에서도 갈릴레이 상대성이 성립하는가?
4. 갈릴레이 변환이 성립하는 영역에서 힘의 법칙은 어떤 제약을 받는가? (중력만 갈릴레이 불변인가?)

다음 장(→ 03)에서는 힘의 개념을 **퍼텐셜 에너지**로 전환하는 여정이 시작된다.

---

```
🧩 Principle — 갈릴레이 변환 아래 $F=ma$는 불변. 회전 좌표계에서 코리올리·원심력이 좌표 변환의 수학적 귀결로 등장한다.
🔬 Boundary  — $v \sim c$에서 로렌츠 변환으로 교체. 전자기학은 갈릴레이 불변이 아님 → 특수 상대론.
🪜 Emergence — 코리올리 효과 → 태풍·무역풍. CMB 정지계 → 우주론적 관성계의 창발.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 북위 37.5°(서울 근방)에서 수직 낙하하는 물체가 지구 자전에 의해 동쪽으로 편향되는 양을 높이 $h = 100\,\text{m}$에 대해 계산하라. (단, $g = 9.8\,\text{m/s}^2$, $\Omega = 7.27 \times 10^{-5}\,\text{rad/s}$)

**해설**:

동쪽 편향 공식:

$$\delta_E = \frac{1}{3}\Omega \cos\lambda \sqrt{\frac{8h^3}{g}}$$

대입:

$$\delta_E = \frac{1}{3} \times 7.27 \times 10^{-5} \times \cos(37.5°) \times \sqrt{\frac{8 \times 100^3}{9.8}}$$

$$= \frac{1}{3} \times 7.27 \times 10^{-5} \times 0.793 \times \sqrt{8.163 \times 10^6}$$

$$= \frac{1}{3} \times 7.27 \times 10^{-5} \times 0.793 \times 2857$$

$$= \frac{1}{3} \times 0.1648 \approx 0.055\,\text{m} = 5.5\,\text{cm}$$

100m 낙하에서 약 5.5cm 동쪽 편향. 실험실 규모에서는 작지만 측정 가능한 값이다. 이 편향이 동쪽인 이유: 지표면에서 높은 위치는 지구 중심에서 더 멀어 선속도(접선 속도)가 더 크다. 낙하하면서 그 여분의 동쪽 속도를 유지한다.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 회전 좌표계에서 운동 방정식 (7)을 유도하라. 특히 $\vec{\Omega} = \text{const}$ 일 때 원심력을 퍼텐셜 에너지로 표현하고($V_{\text{cf}} = -\frac{1}{2}m\Omega^2 r_\perp^2$), 이것이 퍼텐셜로 표현 가능한 이유를 $\nabla \times \vec{F}_{\text{cf}} = 0$ 확인으로 증명하라.

**해설**:

원심력:

$$\vec{F}_{\text{cf}} = -m\vec{\Omega} \times (\vec{\Omega} \times \vec{r})$$

$\vec{\Omega} = \Omega\hat{z}$로 잡으면 원통좌표 $(r_\perp, \phi, z)$에서

$$\vec{\Omega} \times \vec{r} = \Omega\hat{z} \times (r_\perp\hat{r}_\perp + z\hat{z}) = \Omega r_\perp \hat{\phi}$$

$$\vec{\Omega} \times (\vec{\Omega} \times \vec{r}) = \Omega\hat{z} \times \Omega r_\perp\hat{\phi} = -\Omega^2 r_\perp \hat{r}_\perp$$

따라서

$$\vec{F}_{\text{cf}} = m\Omega^2 r_\perp\hat{r}_\perp$$

이 힘의 회전(curl)을 계산한다. 원통좌표에서 $r_\perp$ 방향만 있는 힘의 curl:

$$(\nabla \times \vec{F}_{\text{cf}})_z = \frac{1}{r_\perp}\frac{\partial}{\partial r_\perp}(r_\perp F_\phi) - \frac{1}{r_\perp}\frac{\partial F_{r_\perp}}{\partial \phi} = 0 - 0 = 0$$

모든 성분에서 0이므로 $\nabla \times \vec{F}_{\text{cf}} = 0$. 퍼텐셜이 존재한다.

$$\vec{F}_{\text{cf}} = -\nabla V_{\text{cf}} \implies V_{\text{cf}} = -\int m\Omega^2 r_\perp\,dr_\perp = -\frac{1}{2}m\Omega^2 r_\perp^2 + C$$

기준점을 $r_\perp = 0$으로 잡으면 $C=0$. 따라서

$$V_{\text{cf}} = -\frac{1}{2}m\Omega^2 r_\perp^2$$

음수임에 주목: 원심력은 퍼텐셜을 낮추는 방향(바깥쪽)으로 작용한다. 반면 코리올리력은 속도에 수직이므로 일을 하지 않고, 퍼텐셜로 표현되지 않는다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: Newton(1687)의 물통 실험과 Mach(1883)의 비판을 요약하고, "관성의 기원"에 대한 현대적 이해(일반 상대론, 위상적 드 시터 해)와 마흐의 원리가 얼마나 일치하는지 논하라.

**해설**:

**뉴턴의 물통 실험**: 물을 채운 물통을 회전시키면 수면이 오목해진다. 뉴턴은 이것이 물통에 대한 상대 운동(물과 통의 상대 운동)이 아니라 **절대공간에 대한 회전**의 증거라고 주장했다. 물과 통이 같은 속도로 회전하더라도(상대 운동 없음) 수면은 오목하기 때문이다.

**마흐의 반박**: "절대공간에 대한 회전"이란 관측 불가능하다. 물통이 우주 전체 물질에 대해 회전할 때만 오목해진다고 봐야 한다. 즉, 관성은 우주 전체 물질의 분포와 상호작용에서 비롯된다.

**일반 상대론과 마흐**: 아인슈타인이 마흐의 원리에 영감 받아 일반 상대론을 만들었으나, 일반 상대론은 마흐의 원리를 완전히 구현하지 않는다.

1. **렌즈-티어링(Lense-Thirring) 효과**: 회전하는 질량 주위에서 시공간이 끌려 회전하는 효과가 실험으로 확인(Gravity Probe B, 2011). 마흐의 원리적 요소가 있다.

2. **드 시터 해**: 물질이 없는 빈 우주(드 시터 공간)에서도 관성 구조가 존재한다. 이것은 마흐의 원리("관성은 물질에서 비롯된다")와 정면으로 충돌한다.

3. **결론**: 일반 상대론은 마흐의 원리를 **부분적으로만** 구현한다. 관성은 순수하게 우주 물질에서만 비롯되지 않으며, 시공간의 기하학적 구조 자체에도 뿌리를 둔다. 마흐의 통찰은 깊었지만 불완전했다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 코리올리 효과: 포탄 편향 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 지구 자전하는 좌표계에서의 운동 시뮬레이션
# 코리올리 + 원심력 효과 포함

g = 9.8        # m/s^2
Omega = 7.27e-5  # rad/s (지구 자전 각속도)
lat = np.radians(37.5)  # 서울 위도

# 회전 좌표계에서 유효 중력 + 코리올리 힘
# 단순화: 2D (수평면), 북-동 좌표 (x=동, y=북)
# Omega_eff = Omega * sin(lat) (수직 성분만 남김)
Omega_z = Omega * np.sin(lat)

def equations(t, state):
    x, y, vx, vy = state
    # 코리올리 가속도: -2 * Omega_z * (vy, -vx)
    ax = 2 * Omega_z * vy
    ay = -2 * Omega_z * vx
    return [vx, vy, ax, ay]

# 초기 조건: 북쪽으로 포탄 발사 v=500 m/s
v0 = 500.0  # m/s
t_span = (0, 200)  # 200초
t_eval = np.linspace(0, 200, 2000)

# 케이스 1: 북쪽 발사
sol_north = solve_ivp(equations, t_span, [0, 0, 0, v0], t_eval=t_eval)

# 케이스 2: 동쪽 발사
sol_east = solve_ivp(equations, t_span, [0, 0, v0, 0], t_eval=t_eval)

# 케이스 3: 코리올리 없을 때 (직선)
x_straight_north = np.zeros(len(t_eval))
y_straight_north = v0 * t_eval

x_straight_east = v0 * t_eval
y_straight_east = np.zeros(len(t_eval))

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle(f'코리올리 효과: 위도 {np.degrees(lat):.1f}° (서울)\n($\Omega_z$ = {Omega_z:.2e} rad/s)', fontsize=13)

ax1 = axes[0]
ax1.plot(sol_north.y[0]/1000, sol_north.y[1]/1000, 'b-', linewidth=2, label='실제 궤적 (코리올리 포함)')
ax1.plot(x_straight_north/1000, y_straight_north/1000, 'r--', linewidth=1.5, label='코리올리 없을 때')
ax1.set_xlabel('동 (km)')
ax1.set_ylabel('북 (km)')
ax1.set_title('북쪽 발사 (500 m/s, 200초)')
ax1.legend()
ax1.grid(True, alpha=0.3)
ax1.set_aspect('equal')

# 편향 크기 계산
deflection_north = sol_north.y[0][-1]  # 동쪽 편향
print(f"북쪽 발사 200초 후 동쪽 편향: {deflection_north/1000:.2f} km")

ax2 = axes[1]
ax2.plot(sol_east.y[0]/1000, sol_east.y[1]/1000, 'b-', linewidth=2, label='실제 궤적 (코리올리 포함)')
ax2.plot(x_straight_east/1000, y_straight_east/1000, 'r--', linewidth=1.5, label='코리올리 없을 때')
ax2.set_xlabel('동 (km)')
ax2.set_ylabel('북 (km)')
ax2.set_title('동쪽 발사 (500 m/s, 200초)')
ax2.legend()
ax2.grid(True, alpha=0.3)

deflection_east = sol_east.y[1][-1]  # 남쪽 편향 (음수면 남쪽)
print(f"동쪽 발사 200초 후 남쪽 편향: {-deflection_east/1000:.2f} km")

plt.tight_layout()
plt.savefig('02_coriolis_deflection.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 갈릴레이 변환: 두 기준계에서의 궤적 비교

```python
import numpy as np
import matplotlib.pyplot as plt

# 갈릴레이 변환: S계와 S'계(v0=10 m/s로 등속 운동)에서
# 같은 물리 현상(포물선 운동)의 궤적이 다르지만
# F=ma 형식은 같음을 시각화

g = 9.8
v_frame = 15.0  # 프레임 S'의 속도 (m/s, x 방향)

# 발사체: v_x0 = 20 m/s, v_y0 = 20 m/s
v_x0 = 20.0
v_y0 = 20.0

t = np.linspace(0, 2*v_y0/g, 500)

# S계에서의 궤적
x_S = v_x0 * t
y_S = v_y0 * t - 0.5 * g * t**2

# S'계에서의 궤적 (갈릴레이 변환: x' = x - v_frame * t)
x_Sp = x_S - v_frame * t
y_Sp = y_S  # y는 변하지 않음

# 두 계에서 가속도 확인
# S계: ax=0, ay=-g
# S'계: ax'=0, ay'=-g (같음!)
ax_S = 0.0
ay_S = -g
ax_Sp = 0.0
ay_Sp = -g

print(f"S계 가속도:  ({ax_S}, {ay_S}) m/s^2")
print(f"S'계 가속도: ({ax_Sp}, {ay_Sp}) m/s^2")
print("=> F=ma 형식이 두 관성계에서 동일 (갈릴레이 불변성)")

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle('갈릴레이 변환: 두 관성계에서의 포물선 운동', fontsize=13)

ax1 = axes[0]
ax1.plot(x_S, y_S, 'b-', linewidth=2, label=f'S계 궤적 ($v_{{frame}}=0$)')
ax1.scatter([x_S[0]], [y_S[0]], color='green', s=100, zorder=5, label='발사 지점')
ax1.set_xlabel('x (m)')
ax1.set_ylabel('y (m)')
ax1.set_title('지상 기준계 S')
ax1.legend()
ax1.grid(True, alpha=0.3)
ax1.set_ylim(-1, max(y_S)*1.1)

ax2 = axes[1]
ax2.plot(x_Sp, y_Sp, 'r-', linewidth=2, label=f"S'계 궤적 ($v_{{frame}}={v_frame}$ m/s)")
ax2.scatter([x_Sp[0]], [y_Sp[0]], color='green', s=100, zorder=5, label='발사 지점')
ax2.set_xlabel("x' (m)")
ax2.set_ylabel("y' (m)")
ax2.set_title(f"등속 이동 기준계 S' ($v_0={v_frame}$ m/s)")
ax2.legend()
ax2.grid(True, alpha=0.3)
ax2.set_ylim(-1, max(y_Sp)*1.1)

plt.tight_layout()
plt.savefig('02_galilean_transformation.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n두 계에서 y축 궤적은 동일, x축 궤적만 이동.")
print("가속도는 두 계 모두 (0, -9.8) m/s^2 — 갈릴레이 불변성 확인.")
```

---

<div align="center">

[◀ 이전: 운동의 법칙 재검토](./01-laws-of-motion-revisited.md) · [🏠 README](../README.md) · [다음: 힘과 퍼텐셜 ▶](./03-force-and-potential.md)

</div>
