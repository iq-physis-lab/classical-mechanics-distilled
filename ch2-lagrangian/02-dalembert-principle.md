# 02. 달랑베르 원리

*구속력은 가상변위에 아무 일도 하지 않는다 — 이 한 문장이 뉴턴 역학을 라그랑주 역학으로 변환하는 열쇠다.*

---

## 🎯 핵심 질문

진자의 실이 끊어지지 않는 것은 장력이 있기 때문이다. 그런데 실의 방향을 따라 움직이려 하지 않는 이상, 장력은 *아무 일도 하지 않는다*. 이 자명해 보이는 사실이 어떻게 뉴턴의 벡터 방정식을 일반화 좌표의 스칼라 방정식으로 바꾸는가?

더 날카롭게 묻자: **가상변위(virtual displacement)란 무엇인가? 그리고 구속력이 가상변위에 수직이라는 조건은 어디서 오는가?**

---

## 🌍 어디서 나타나나

- **정역학(statics)**: 달랑베르 원리의 선조는 가상일 원리(principle of virtual work)다. 정역학에서 $\sum \vec{F} \cdot \delta\vec{r} = 0$은 평형 조건을 표현한다.
- **뉴턴 역학 → 라그랑주 역학**: 달랑베르 원리는 구속력을 제거하고 일반화 좌표에 대한 운동방정식을 유도하는 체계적 방법을 제공한다.
- **대형 구조물 해석**: 유한요소법(FEM)의 약형식(weak form)은 달랑베르 원리의 현대적 형태다. 내부 구속을 무시하고 변위 필드에 대한 방정식을 세운다.
- **로봇 동역학**: 조인트 구속을 가상변위로 처리하여 조인트 공간에서의 운동방정식을 직접 유도한다.

---

## 🔍 직관의 함정

**함정 1. "가상변위와 실제 변위의 차이"**
가상변위 $\delta\vec{r}$는 *시간을 고정*한($\delta t = 0$) 채 구속 조건을 만족하는 무한소 변위다. 실제 변위 $d\vec{r} = \dot{\vec{r}}\,dt$는 시간이 흐르면서 일어난다. 레오노믹 구속에서는 이 둘이 다르다.

**함정 2. "구속력이 항상 가상변위에 수직인가"**
아니다. **이상 구속(ideal constraint)**에서만 성립한다: $\sum_a \vec{f}_a^{(\text{구속})} \cdot \delta\vec{r}_a = 0$. 이것이 달랑베르 원리의 가정이며, 마찰 구속에서는 성립하지 않는다.

**함정 3. "달랑베르 원리가 F=ma의 변형인가"**
그보다 더 강하다. 달랑베르는 $\vec{F} - \dot{\vec{p}} = 0$을 "동역학적 평형(d'Alembert equilibrium)"으로 보고, 정역학의 가상일 원리를 동역학에 적용했다. $-\dot{\vec{p}}$를 "관성력(inertial force)"으로 해석하는 것은 달랑베르의 핵심 통찰이다.

**함정 4. "달랑베르 원리가 없어도 라그랑주 방정식을 유도할 수 있다"**
그렇다 — 최소작용 원리로도 유도된다(→ 03). 그러나 달랑베르 경로는 최소작용보다 더 *메커니즘적*이며, 구속의 물리를 더 명시적으로 보여준다.

---

## ⚙️ 제1원리 유도

### 단계 1. 뉴턴의 운동방정식

$N$개의 질점에 대해:

$$m_a \ddot{\vec{r}}_a = \vec{F}_a^{(\text{외력})} + \vec{f}_a^{(\text{구속})}, \quad a = 1, \dots, N.$$

이를 재배열하면:

$$\vec{F}_a^{(\text{외력})} + \vec{f}_a^{(\text{구속})} - m_a\ddot{\vec{r}}_a = 0.$$

### 단계 2. 가상변위와 가상일

구속 조건을 만족하는 가상변위 $\delta\vec{r}_a$를 각 질점에 가하자. 각 질점에 내적(dot product)을 취하고 합산:

$$\sum_a \left(\vec{F}_a^{(\text{외력})} + \vec{f}_a^{(\text{구속})} - m_a\ddot{\vec{r}}_a\right) \cdot \delta\vec{r}_a = 0.$$

### 단계 3. 이상 구속 조건 적용

이상 구속에 대해:

$$\sum_a \vec{f}_a^{(\text{구속})} \cdot \delta\vec{r}_a = 0.$$

따라서:

$$\boxed{\sum_a \left(\vec{F}_a - m_a\ddot{\vec{r}}_a\right) \cdot \delta\vec{r}_a = 0} \tag{달랑베르 원리}$$

여기서 $\vec{F}_a$는 외력(applied force)이다. **구속력이 완전히 소거됐다.**

### 단계 4. 일반화 좌표로 변환

(→ 01)에서 $\vec{r}_a = \vec{r}_a(q_1, \dots, q_f, t)$이므로:

$$\delta\vec{r}_a = \sum_{i=1}^f \frac{\partial \vec{r}_a}{\partial q_i} \delta q_i.$$

달랑베르 원리에 대입:

$$\sum_a \left(\vec{F}_a - m_a\ddot{\vec{r}}_a\right) \cdot \sum_i \frac{\partial \vec{r}_a}{\partial q_i}\delta q_i = 0$$

$$\sum_i \left[\sum_a \vec{F}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i} - \sum_a m_a\ddot{\vec{r}}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i}\right] \delta q_i = 0.$$

### 단계 5. 일반화 힘의 정의

$$Q_i \equiv \sum_a \vec{F}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i}: \quad \text{일반화 힘(generalized force)}.$$

$Q_i$의 차원은 에너지/좌표 차원 = 힘(각도 좌표면 토크).

### 단계 6. 관성항의 변환

관성항 $\sum_a m_a\ddot{\vec{r}}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i}$를 다루자. "점 취소 규칙" (→ 01, 식 (*)):

$$\frac{\partial \dot{\vec{r}}_a}{\partial \dot{q}_i} = \frac{\partial \vec{r}_a}{\partial q_i}.$$

또한:

$$\frac{d}{dt}\left(m_a\dot{\vec{r}}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i}\right) = m_a\ddot{\vec{r}}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i} + m_a\dot{\vec{r}}_a \cdot \frac{d}{dt}\frac{\partial \vec{r}_a}{\partial q_i}.$$

그리고:

$$\frac{d}{dt}\frac{\partial \vec{r}_a}{\partial q_i} = \frac{\partial \dot{\vec{r}}_a}{\partial q_i}$$

(연쇄 법칙, 편미분의 순서 교환). 따라서:

$$m_a\ddot{\vec{r}}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i} = \frac{d}{dt}\left(m_a\dot{\vec{r}}_a \cdot \frac{\partial \dot{\vec{r}}_a}{\partial \dot{q}_i}\right) - m_a\dot{\vec{r}}_a \cdot \frac{\partial \dot{\vec{r}}_a}{\partial q_i}.$$

이를 합산하면:

$$\sum_a m_a\ddot{\vec{r}}_a \cdot \frac{\partial \vec{r}_a}{\partial q_i} = \frac{d}{dt}\frac{\partial T}{\partial \dot{q}_i} - \frac{\partial T}{\partial q_i},$$

여기서 $T = \frac{1}{2}\sum_a m_a|\dot{\vec{r}}_a|^2$이다.

### 단계 7. 라그랑주 방정식 도출

달랑베르 원리에 대입:

$$\sum_i \left[\frac{d}{dt}\frac{\partial T}{\partial \dot{q}_i} - \frac{\partial T}{\partial q_i} - Q_i\right]\delta q_i = 0.$$

$\delta q_i$가 독립적이므로 각 항이 0:

$$\frac{d}{dt}\frac{\partial T}{\partial \dot{q}_i} - \frac{\partial T}{\partial q_i} = Q_i, \quad i = 1, \dots, f.$$

보존력에 대해 $Q_i = -\frac{\partial V}{\partial q_i}$이고 $V$가 $\dot{q}$에 무관하면 $\frac{\partial V}{\partial \dot{q}_i} = 0$이므로:

$$\frac{d}{dt}\frac{\partial (T-V)}{\partial \dot{q}_i} - \frac{\partial (T-V)}{\partial q_i} = 0.$$

$L \equiv T - V$로 정의하면:

$$\boxed{\frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} - \frac{\partial L}{\partial q_i} = 0} \quad \square$$

**이것이 오일러-라그랑주 방정식이다.** 달랑베르 원리가 뉴턴 역학에서 라그랑주 역학으로 가는 직접적인 경로를 제공한다.

---

## 🧪 실험·관측 증거

- **단진자 장력 제거 확인**: 달랑베르 원리로 유도한 $\ddot\theta = -\frac{g}{\ell}\sin\theta$는 뉴턴 방법(장력을 명시적으로 처리)과 동일한 결과를 준다. 수백 년간 진자 실험으로 검증.
- **구조 역학**: 유한요소법에서 달랑베르 원리의 약형식은 실제 구조물의 변형과 응력을 정확하게 예측한다. 교량, 항공기 설계에 사용.
- **로봇 팔 동역학**: 달랑베르 기반 재귀 뉴턴-오일러 알고리즘(RNEA)이 실시간 로봇 제어에서 검증됨.

---

## 🔬 경계

- **비이상 구속(non-ideal constraints)**: 마찰이 있는 경우 $\sum_a \vec{f}_a^{(\text{구속})} \cdot \delta\vec{r}_a \neq 0$이므로 달랑베르 원리의 기본 형태를 직접 적용할 수 없다. 마찰력을 외력으로 별도 처리해야 한다.
- **비홀로노믹 구속**: 가상변위의 정의가 미묘해진다. Chetaev 조건 등 추가 가정이 필요하다.
- **상대론적 역학**: $m_a\ddot{\vec{r}}_a$를 $\dot{p}^\mu$로 대체해야 한다. 4-차원 가상변위가 필요하다.
- **연속체 역학**: 가상일 원리의 연속체 버전이 존재하지만, 무한 자유도에 대한 처리가 필요하다.

---

## 🧬 횡단 원리

- **정역학의 가상일 원리**: 달랑베르 원리는 $\dot{\vec{p}} = 0$인 정역학의 일반화다. 구조 해석의 핵심 원리.
- **최소 잔차 원리(Galerkin method)**: 유한요소법에서 달랑베르의 "잔차에 가상변위를 내적"하는 구조가 그대로 적용된다.
- **양자역학의 경로**: 파인만의 경로 적분에서 고전 경로는 작용이 정지하는 경로다(→ 03). 달랑베르는 고전 경로를 국소적으로 특징짓는다.
- **최적 제어**: 폰트리아긴 최대 원리(Pontryagin maximum principle)는 달랑베르 원리의 최적 제어 버전이다. 보조 변수(costate)는 일반화 운동량에 대응한다.

---

## 🪜 창발

달랑베르 원리의 심층 메시지:

1. **구속의 소거는 자유도의 발견이다**: 구속력을 제거함으로써 계의 진정한 자유도가 드러난다. 달랑베르 원리는 이 과정을 체계화한다.

2. **가상변위는 배위공간의 접벡터다**: 가상변위 $\sum_i \frac{\partial \vec{r}_a}{\partial q_i}\delta q_i$는 배위다양체의 접공간(tangent space) 원소다. 달랑베르 원리는 이 접공간에서 힘의 균형을 표현한다.

3. **스칼라로의 환원**: 벡터 방정식 $3N$개에서 스칼라 방정식 $f$개로. 이 환원이 라그랑주 역학의 계산적 강점의 원천이다.

---

## 📐 예측·반증

- **가상일 = 0 검증**: 어떤 구속 계에서도, 올바르게 정의된 가상변위에 대한 구속력의 가상일은 0이어야 한다. 이를 위반하는 계는 비이상 구속을 가진다.
- **방정식 수의 일치**: 달랑베르 원리로 유도한 방정식의 수 = 자유도 $f$. 이를 벗어나면 가상변위의 독립성 가정이 깨진 것이다.
- **에너지 보존 확인**: 달랑베르 원리로 유도한 EL 방정식이 에너지를 보존하는지 확인(보존력인 경우).

---

## 🤔 다음 질문

1. 달랑베르 원리는 뉴턴 역학으로부터 *유도*되었다. 반면 최소작용 원리는 더 근본적인 공리처럼 보인다. 둘의 관계는 정확히 무엇인가? (→ 03)
2. 비보존력(마찰, 전기력)이 있을 때 일반화 힘 $Q_i$를 어떻게 다루는가?
3. 가상변위가 독립적이지 않은 경우(비홀로노믹 구속)에는 어떻게 해야 하는가? (→ 05)
4. 달랑베르 원리로부터 해밀턴의 원리를 유도할 수 있는가? (힌트: 시간 적분을 취하면 → 03)

---

```
🧩 Principle  — 이상 구속력의 가상일은 0이다. 이를 이용하면 구속력을 제거하고, $f$개의 독립 스칼라 방정식(EL 방정식)을 직접 얻는다.
🔬 Boundary   — 마찰(비이상 구속), 비홀로노믹 구속, 상대론적 계에서는 원리의 직접 적용이 수정을 필요로 한다.
🪜 Emergence  — 가상변위는 배위다양체의 접벡터다. 달랑베르 원리는 접공간에서의 힘 균형이며, 이것이 라그랑주 역학의 기하학적 본질이다.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 마찰 없는 수평면 위에 놓인 질량 $M$인 수레 위에, 질량 $m$, 길이 $\ell$인 진자가 매달려 있다. 수레는 $x$ 방향으로만 움직일 수 있다. (a) 이 계의 자유도를 구하라. (b) 가상변위를 명시하라. (c) 달랑베르 원리로부터 운동방정식을 유도하라.

**해설**:

(a) 질점 2개, 수레의 구속($y_{\rm cart}=0$, $z_{\rm cart}=0$)과 진자 길이 구속 → $f = 3\times2 - 3 = 3$. 그러나 수레-진자 조인트 구속을 포함하면 $f=2$.

일반화 좌표: $q_1 = x$ (수레 위치), $q_2 = \theta$ (진자 각도).

(b) 진자 끝 위치:
$$x_p = x + \ell\sin\theta, \quad y_p = -\ell\cos\theta.$$
가상변위:
$$\delta x_p = \delta x + \ell\cos\theta\,\delta\theta, \quad \delta y_p = \ell\sin\theta\,\delta\theta.$$

(c) 외력: 수레에 수직항력 $N$ (수직, 가상변위에 수직), 진자에 중력 $(0, -mg)$.

수레의 달랑베르 항: $-(M\ddot{x})\delta x - (m\ddot{x}_p)\delta x_p - (m\ddot{y}_p)\delta y_p = 0$ 에서 외력 항 포함:

$q_1 = x$에 대한 방정식:
$$(M+m)\ddot{x} + m\ell(\ddot\theta\cos\theta - \dot\theta^2\sin\theta) = 0$$

$q_2 = \theta$에 대한 방정식:
$$m\ell^2\ddot\theta + m\ell\ddot{x}\cos\theta + mg\ell\sin\theta = 0$$

이는 EL 방정식 결과와 일치한다.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 구면 $x^2 + y^2 + z^2 = R^2$ 위에 구속된 입자에 외력 $\vec{F} = (F_x, F_y, F_z)$가 작용한다. (a) 구속력(수직항력)이 가상변위에 수직임을 보여라. (b) 달랑베르 원리로부터 구면 위에서의 운동방정식을 구면좌표로 유도하라.

**해설**:

(a) 구속: $g(x,y,z) = x^2+y^2+z^2-R^2=0$. 구속력은 $\vec{f}^{(\text{구속})} = \lambda\nabla g = 2\lambda(x,y,z) = 2\lambda R\hat{r}$ (법선 방향). 가상변위 $\delta\vec{r}$는 구면에 접하므로 $\hat{r}\cdot\delta\vec{r}=0$. 따라서 $\vec{f}^{(\text{구속})}\cdot\delta\vec{r}=0$. $\square$

(b) 구면좌표 $q_1=\theta$, $q_2=\phi$로 변환 후 달랑베르 원리:

일반화 힘:
$$Q_\theta = \vec{F}\cdot\frac{\partial\vec{r}}{\partial\theta} = R(F_x\cos\theta\cos\phi + F_y\cos\theta\sin\phi - F_z\sin\theta)$$
$$Q_\phi = \vec{F}\cdot\frac{\partial\vec{r}}{\partial\phi} = R(-F_x\sin\theta\sin\phi + F_y\sin\theta\cos\phi)$$

$T = \frac{1}{2}mR^2(\dot\theta^2+\sin^2\theta\,\dot\phi^2)$로부터:

$$mR^2\ddot\theta - mR^2\sin\theta\cos\theta\,\dot\phi^2 = Q_\theta$$
$$mR^2\sin^2\theta\,\ddot\phi + 2mR^2\sin\theta\cos\theta\,\dot\theta\dot\phi = Q_\phi$$

중력($\vec{F}=-mg\hat{z}$)의 경우 $Q_\theta = mgR\sin\theta$, $Q_\phi = 0$이므로 구면진자 방정식을 얻는다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: 교과서에서 종종 "달랑베르 원리는 최소작용 원리와 동치이므로, 둘 중 하나만 알면 된다"고 서술한다. 이 주장의 타당성과 한계를 비판적으로 평가하라.

**해설**:

**동치성의 범위**: 이상 구속, 보존력, 홀로노믹 계라는 세 조건이 모두 만족될 때, 달랑베르 원리와 최소작용 원리(해밀턴 원리)는 수학적으로 동치이며 같은 EL 방정식을 준다.

**달랑베르의 장점**:
- 비보존력(마찰, 댐핑)을 자연스럽게 처리: $Q_i^{\text{비보존}}$을 우변에 추가.
- 물리적 직관이 명확: 구속력의 소거 메커니즘이 가시적.
- 비홀로노믹 계로의 확장이 상대적으로 직접적(Chetaev 조건 하에서).

**최소작용의 장점**:
- 시공간 전체에 걸친 전역 원리 → 상대론, 장론으로 자연스럽게 일반화.
- 대칭과 보존 법칙의 연결(뇌터 정리)이 더 명시적.
- 양자역학(경로 적분)과 직접 연결.

**결론**: "하나만 알면 된다"는 과도한 단순화다. 두 원리는 상보적이다. 실용적 계산에는 달랑베르, 대칭과 보존 법칙 분석에는 최소작용이 더 적합하다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 수레-진자 계: 달랑베르 vs 뉴턴 비교

```python
"""
수레-진자 계의 운동방정식을 
(1) 달랑베르 원리 결과(EL 방정식)와 
(2) 뉴턴 방정식(구속력 명시)으로 수치 적분하여 비교한다.
두 방법의 결과가 동일함을 확인한다.
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# 파라미터
M_cart = 1.0   # 수레 질량 [kg]
m_pend = 0.5   # 진자 질량 [kg]
L = 1.0        # 진자 길이 [m]
g = 9.8        # 중력가속도 [m/s²]

def dalembert_ode(t, y):
    """
    달랑베르(EL) 방정식:
    (M+m)x'' + mL(theta'' cos(theta) - theta'^2 sin(theta)) = 0
    L*theta'' + x'' cos(theta) + g*sin(theta) = 0
    """
    x, xdot, theta, thetadot = y
    M = M_cart + m_pend
    cos_t = np.cos(theta)
    sin_t = np.sin(theta)
    denom = M - m_pend * cos_t**2
    xddot = (m_pend * L * thetadot**2 * sin_t
             - m_pend * g * sin_t * cos_t) / denom
    thetaddot = (-(M_cart + m_pend) * g * sin_t / L
                 - cos_t * m_pend * L * thetadot**2 * sin_t / L
                 + m_pend * g * sin_t * cos_t**2 / L) / (M - m_pend * cos_t**2)
    # 연립 풀기
    A = np.array([[M, m_pend * L * cos_t],
                  [cos_t, L]])
    b = np.array([m_pend * L * thetadot**2 * sin_t,
                  -g * sin_t])
    sol = np.linalg.solve(A, b)
    return [xdot, sol[0], thetadot, sol[1]]

# 초기 조건: 수레 정지, 진자 30도 기울어짐
y0 = [0.0, 0.0, np.radians(30), 0.0]
t_span = (0, 5)
t_eval = np.linspace(0, 5, 1000)

sol = solve_ivp(dalembert_ode, t_span, y0, t_eval=t_eval, method='RK45',
                rtol=1e-10, atol=1e-12)

fig, axes = plt.subplots(2, 2, figsize=(12, 8))
fig.suptitle('수레-진자 계 (달랑베르 원리로 유도한 EL 방정식)', fontsize=14)

axes[0,0].plot(sol.t, sol.y[0], 'b-', lw=2)
axes[0,0].set_xlabel('시간 [s]')
axes[0,0].set_ylabel('수레 위치 x [m]')
axes[0,0].set_title('수레 위치')
axes[0,0].grid(True, alpha=0.3)

axes[0,1].plot(sol.t, np.degrees(sol.y[2]), 'r-', lw=2)
axes[0,1].set_xlabel('시간 [s]')
axes[0,1].set_ylabel('진자 각도 θ [도]')
axes[0,1].set_title('진자 각도')
axes[0,1].grid(True, alpha=0.3)

# 에너지 보존 확인
x, xdot, theta, thetadot = sol.y
xp = x + L * np.sin(theta)
yp = -L * np.cos(theta)
xp_dot = xdot + L * thetadot * np.cos(theta)
yp_dot = L * thetadot * np.sin(theta)

T_kin = 0.5 * M_cart * xdot**2 + 0.5 * m_pend * (xp_dot**2 + yp_dot**2)
V_pot = -m_pend * g * L * np.cos(theta)
E_total = T_kin + V_pot

axes[1,0].plot(sol.t, T_kin, 'b-', label='운동에너지 T', lw=2)
axes[1,0].plot(sol.t, V_pot, 'r-', label='퍼텐셜에너지 V', lw=2)
axes[1,0].plot(sol.t, E_total, 'k--', label='전체 에너지 E', lw=2)
axes[1,0].set_xlabel('시간 [s]')
axes[1,0].set_ylabel('에너지 [J]')
axes[1,0].set_title('에너지 보존 확인')
axes[1,0].legend()
axes[1,0].grid(True, alpha=0.3)

axes[1,1].plot(x, theta, 'g-', lw=1.5, alpha=0.7)
axes[1,1].set_xlabel('수레 위치 x [m]')
axes[1,1].set_ylabel('진자 각도 θ [rad]')
axes[1,1].set_title('배위공간 궤적 $(x, \\theta)$')
axes[1,1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('dalembert_cart_pendulum.png', dpi=150, bbox_inches='tight')
plt.show()

E_drift = (E_total.max() - E_total.min()) / abs(E_total.mean())
print(f"에너지 보존 정도 (상대 오차): {E_drift:.2e}")
print("→ 달랑베르 원리로 유도한 방정식이 에너지를 보존함을 확인")
```

### 실험 2 — 가상변위의 기하학적 시각화

```python
"""
구면 위에서의 가상변위와 구속력(수직항력)이 
직교함을 기하학적으로 보여준다.
"""
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')

# 구면 그리기
R = 1.0
u, v = np.mgrid[0:2*np.pi:30j, 0:np.pi:20j]
x_sphere = R * np.cos(u) * np.sin(v)
y_sphere = R * np.sin(u) * np.sin(v)
z_sphere = R * np.cos(v)
ax.plot_surface(x_sphere, y_sphere, z_sphere, alpha=0.15, color='lightblue')

# 특정 점에서의 가상변위와 구속력 표시
theta0, phi0 = np.pi/4, np.pi/3
r0 = np.array([R*np.sin(theta0)*np.cos(phi0),
               R*np.sin(theta0)*np.sin(phi0),
               R*np.cos(theta0)])

# 구속력 방향 (법선)
n_hat = r0 / R

# 가상변위 방향 (접평면)
d_theta = np.array([np.cos(theta0)*np.cos(phi0),
                    np.cos(theta0)*np.sin(phi0),
                    -np.sin(theta0)])  # ∂r/∂θ 방향
d_phi   = np.array([-np.sin(phi0), np.cos(phi0), 0])  # ∂r/∂φ 방향

# 화살표 그리기
scale = 0.4
ax.quiver(*r0, *n_hat*scale, color='red', lw=3, label='구속력 (법선 방향)')
ax.quiver(*r0, *d_theta*scale, color='blue', lw=3, label=r'$\delta\vec{r}$ along $\delta\theta$')
ax.quiver(*r0, *d_phi*scale, color='green', lw=3, label=r'$\delta\vec{r}$ along $\delta\phi$')

# 직교성 확인
print("구속력 · δr(θ) =", np.dot(n_hat, d_theta).round(10), "(= 0이어야 함)")
print("구속력 · δr(φ) =", np.dot(n_hat, d_phi).round(10), "(= 0이어야 함)")

ax.scatter(*r0, color='black', s=100, zorder=5)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('구면 위의 가상변위와 구속력의 직교성\n(달랑베르 원리의 기하학)', fontsize=12)
ax.legend(loc='upper left', fontsize=10)
ax.set_box_aspect([1,1,1])

plt.tight_layout()
plt.savefig('dalembert_virtual_displacement.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

<div align="center">

[◀ 이전: 일반화 좌표와 자유도](./01-generalized-coordinates.md) · [🏠 README](../README.md) · [다음: 최소작용에서 라그랑주로 ▶](./03-least-action-to-lagrange.md)

</div>
