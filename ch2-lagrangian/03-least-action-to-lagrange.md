# 03. 최소작용에서 라그랑주로

*작용이 정지하는 경로가 바로 자연이 선택하는 경로다 — 이 한 마디에 고전역학의 전체가 담겨 있다.*

---

## 🎯 핵심 질문

왜 입자는 포물선을 그리며 날아가는가? 왜 행성은 타원 궤도를 도는가? 뉴턴은 힘이 원인이라고 말한다. 그러나 더 깊은 답이 있다: **자연은 항상 작용(action)을 극값(extremum)으로 만드는 경로를 선택한다.**

이 "최소작용 원리"는 어디서 오는가? 그리고 이로부터 오일러-라그랑주 방정식을 어떻게 유도하는가? 더 나아가, $L = T - V$라는 형태는 왜 옳은가?

---

## 🌍 어디서 나타나나

- **고전역학**: 뉴턴 방정식의 동치 형식. 그러나 훨씬 더 강력한 관점을 제공한다.
- **광학**: 페르마의 원리("빛은 시간이 최소인 경로를 택한다")는 최소작용 원리의 광학 버전이다.
- **전자기학**: 맥스웰 방정식은 전자기 작용 $S = \int (F_{\mu\nu}F^{\mu\nu} + A_\mu J^\mu)d^4x$의 EL 방정식이다.
- **일반 상대론**: 아인슈타인 방정식은 힐베르트 작용 $S = \int R\sqrt{-g}\,d^4x$의 EL 방정식이다.
- **양자역학**: 파인만의 경로 적분 $\langle q_f|q_i\rangle = \int \mathcal{D}[q]\,e^{iS/\hbar}$에서, $\hbar \to 0$ 극한이 최소작용 원리를 복원한다.
- **장론**: 입자물리학의 표준모형 전체가 하나의 작용 범함수로 표현된다.

---

## 🔍 직관의 함정

**함정 1. "최소작용인가, 정지작용인가"**
"최소"는 틀린 이름이다. 작용은 최소값이 아니라 **정지점(stationary point)**을 가진다 — 즉 $\delta S = 0$. 정지점은 최소, 최대, 또는 안장점(saddle point)일 수 있다. "해밀턴의 정류 원리(principle of stationary action)"가 더 정확한 이름이다.

**함정 2. "경로가 전체 경로를 미리 안다"**
목적론적 오해다. 최소작용 원리는 경로 전체에 대한 전역 조건이지만, 이것은 EL 방정식이라는 **국소(local) 미분방정식**과 동치다. 입자는 미래를 "알지" 않는다 — 국소 방정식을 따를 뿐이다.

**함정 3. "$L = T - V$는 자명하다"**
전혀 아니다. 변분 원리로부터 $L$의 형태가 고정되지 않는다. $L = T - V$는 뉴턴 역학과의 일치 조건을 통해 결정된다. 다른 계(전자기장 속 입자, 상대론)에서 $L$의 형태는 달라진다.

**함정 4. "변분은 미분이다"**
변분 $\delta S$는 범함수 미분(functional derivative)이다. 보통의 미분과 유사하지만, 함수 공간에서 정의된다. 경계 조건과 부분적분 처리를 정확히 해야 한다.

---

## ⚙️ 제1원리 유도

### 단계 1. 작용 범함수의 정의

일반화 좌표 $q_i(t)$의 경로에 대해 작용을 정의한다:

$$S[q] = \int_{t_1}^{t_2} L(q_1,\dots,q_f,\dot{q}_1,\dots,\dot{q}_f,t)\,dt.$$

$S$는 함수(function)가 아니라 **범함수(functional)**: 함수를 입력으로 받아 수를 출력한다.

### 단계 2. 경로의 변분

실제 경로 $q_i(t)$ 주변으로 미소 변분을 가한다:

$$q_i(t) \to q_i(t) + \epsilon\,\eta_i(t),$$

여기서 $\eta_i(t)$는 임의의 부드러운 함수이고, **경계 조건**을 만족한다:

$$\eta_i(t_1) = \eta_i(t_2) = 0.$$

이는 경로의 끝점이 고정된다는 것을 의미한다.

### 단계 3. 작용의 변분 계산

$$S[\epsilon] = \int_{t_1}^{t_2} L(q_i + \epsilon\eta_i, \dot{q}_i + \epsilon\dot\eta_i, t)\,dt.$$

$\epsilon = 0$에서의 1계 변분:

$$\frac{dS}{d\epsilon}\bigg|_{\epsilon=0} = \delta S = \int_{t_1}^{t_2} \sum_i \left(\frac{\partial L}{\partial q_i}\eta_i + \frac{\partial L}{\partial \dot{q}_i}\dot\eta_i\right)dt = 0.$$

### 단계 4. 부분 적분

두 번째 항에 대해 부분 적분(integration by parts):

$$\int_{t_1}^{t_2} \frac{\partial L}{\partial \dot{q}_i}\dot\eta_i\,dt = \left[\frac{\partial L}{\partial \dot{q}_i}\eta_i\right]_{t_1}^{t_2} - \int_{t_1}^{t_2} \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i}\cdot\eta_i\,dt.$$

경계 조건 $\eta_i(t_1) = \eta_i(t_2) = 0$으로 **경계항이 소거**:

$$\left[\frac{\partial L}{\partial \dot{q}_i}\eta_i\right]_{t_1}^{t_2} = 0.$$

### 단계 5. 오일러-라그랑주 방정식 도출

대입하면:

$$\delta S = \int_{t_1}^{t_2} \sum_i \left(\frac{\partial L}{\partial q_i} - \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i}\right)\eta_i\,dt = 0.$$

$\eta_i(t)$가 임의적이므로, **기본 변분의 보조정리(fundamental lemma of calculus of variations)**에 의해:

$$\boxed{\frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} - \frac{\partial L}{\partial q_i} = 0, \quad i = 1, \dots, f.} \tag{EL}$$

이것이 오일러-라그랑주(Euler-Lagrange) 방정식이다. $\square$

### 단계 6. $L = T - V$의 정당화

단일 질점, 보존력 $\vec{F} = -\nabla V$에 대해:

$$L = T - V = \frac{1}{2}m(\dot{x}^2 + \dot{y}^2 + \dot{z}^2) - V(x,y,z).$$

EL 방정식 ($q = x$ 성분):

$$\frac{d}{dt}\frac{\partial L}{\partial \dot{x}} - \frac{\partial L}{\partial x} = m\ddot{x} - \left(-\frac{\partial V}{\partial x}\right) = m\ddot{x} + \frac{\partial V}{\partial x} = 0.$$

즉 $m\ddot{x} = -\frac{\partial V}{\partial x} = F_x$. 이는 정확히 뉴턴의 $F = ma$이다.

마찬가지로 $y$, $z$ 성분도 뉴턴 방정식을 복원한다. **뉴턴 역학은 $L = T-V$를 선택했을 때의 EL 방정식과 동치**임이 증명되었다. $\square$

### 단계 7. 라그랑지안의 비유일성

$L' = L + \frac{d}{dt}F(q,t)$ (전미분 추가)로 정의하면:

$$S' = S + [F]_{t_1}^{t_2}.$$

경계값은 변분에 기여하지 않으므로 $\delta S' = \delta S$. 따라서 **라그랑지안은 전미분 항만큼의 자유도**를 가진다. 이 자유도는 게이지 변환(→ 전자기학)에서 중요한 역할을 한다.

---

## 🧪 실험·관측 증거

- **페르마의 원리와 광학**: 빛의 굴절(스넬의 법칙)이 광학적 작용 원리에서 직접 유도된다. 측정값과 정확히 일치.
- **행성 궤도**: 중력 퍼텐셜 $V = -GMm/r$에 대한 EL 방정식이 케플러 타원 궤도를 예측. 수백 년간 천문 관측으로 확인.
- **양자역학**: 파인만 경로 적분이 이중 슬릿 실험의 간섭 무늬를 $e^{iS/\hbar}$ 위상으로 설명. 실험과 완벽히 일치.
- **일반 상대성 이론**: 힐베르트 작용의 EL 방정식 = 아인슈타인 방정식. 중력파 검출(2015년 LIGO)로 확인.

---

## 🔬 경계

- **비보존력**: 마찰, 비보존 자기력이 있을 때 $\delta S = 0$ 형태의 단순한 최소작용 원리가 성립하지 않는다. Rayleigh 산일 함수(dissipation function)를 도입하거나, 달랑베르 원리의 비보존 확장을 사용해야 한다.
- **비홀로노믹 구속**: 속도 의존 구속이 있을 때, 작용 변분에 구속 조건을 라그랑주 승수로 추가해야 한다(→ 05).
- **특이 라그랑지안**: $\det\left(\frac{\partial^2 L}{\partial \dot{q}_i \partial \dot{q}_j}\right) = 0$이면 EL 방정식이 $\ddot{q}$를 유일하게 결정하지 못한다. 디락(Dirac)의 구속 이론이 필요하다 — 게이지 장론의 기초.
- **전역 vs 국소 극값**: $\delta S = 0$은 국소 극값만을 보장한다. 장론에서 여러 안장점이 존재하는 경우 위상 전환(tunneling)이 일어날 수 있다.
- **상대론적 확장**: 시간 $t$를 비공변적으로 적분 변수로 쓰는 것은 상대론과 충돌한다. 공변 작용 $S = -m\int d\tau$로 일반화해야 한다.

---

## 🧬 횡단 원리

- **변분 미적분학 (→ L0 variational)**: EL 방정식은 범함수 극값 조건의 일반 형태다. 측지선 방정식, 최적 제어, 등주 문제(isoperimetric problem)에서 동일한 수학 구조가 나타난다.
- **대칭과 보존 (→ L0 symmetry, → ch3)**: 작용의 대칭이 뇌터 전류(Noether current)와 보존량을 생성한다. 최소작용 원리 없이는 뇌터 정리를 가장 자연스럽게 표현하기 어렵다.
- **통계역학**: 자유 에너지 $F = -k_BT\ln Z$의 최솟값 조건은 열역학 평형 조건. 작용 원리의 열통계역학적 아날로그.
- **정보 이론**: 변분 추론(variational inference)에서 ELBO(evidence lower bound) 최대화는 작용 원리의 확률론적 버전이다.

---

## 🪜 창발

1. **단일 스칼라로의 환원**: 벡터 방정식 $3N$개에서 스칼라 하나($L$)로. 이 차원 감소가 역학의 모든 복잡성을 품는다.

2. **좌표 독립성**: EL 방정식은 일반 좌표 변환 하에서 형태가 보존된다 — 공변성(covariance). 이것이 일반 상대론의 핵심 원리로 이어진다.

3. **역학의 역전**: 뉴턴의 관점은 "현재 → 미래". 최소작용의 관점은 "시작점 + 끝점 → 경로". 이 전역적 관점이 이차 양자화와 경로 적분의 토대다.

4. **자연의 언어**: 물리학의 모든 기본 법칙은 작용 원리로 표현된다. 이것이 우연인가, 아니면 "왜 물리 법칙은 변분 원리를 따르는가"라는 더 깊은 질문을 제기한다.

---

## 📐 예측·반증

- **예측**: EL 방정식에서 나온 운동방정식은 뉴턴 방정식과 수학적으로 동치이므로, 모든 뉴턴 역학 예측을 재현해야 한다.
- **반증 시도**: 만약 어떤 계에서 EL 방정식과 뉴턴 방정식이 다른 결과를 준다면, 라그랑지안의 설정($L \neq T-V$)이 잘못된 것이다.
- **새로운 예측**: 전자기장 속 하전 입자의 라그랑지안 $L = \frac{1}{2}m\dot{r}^2 + q\dot{\vec{r}}\cdot\vec{A} - q\phi$은 로렌츠 힘을 예측한다. 실험으로 확인.
- **오일러-라그랑주의 보편성**: 임의의 물리 법칙이 작용 원리로 표현될 수 있는지는 열린 문제이나, 현재까지 알려진 모든 기본 법칙이 이를 만족한다.

---

## 🤔 다음 질문

1. $L$이 $q_k$에 명시적으로 의존하지 않으면 어떤 보존량이 생기는가? 이것이 대칭과 어떤 관계인가? (→ 04)
2. 라그랑지안의 비유일성($L \to L + \dot{F}$)은 물리에 어떤 의미를 가지는가? 게이지 불변성과 연결되는가?
3. 구속이 있을 때 작용 원리를 어떻게 수정해야 하는가? (→ 05)
4. 해밀턴 형식(Hamiltonian formalism)으로 전환하면 어떤 장점이 있는가? (→ ch4)

---

```
🧩 Principle  — $\delta S = \delta\int L\,dt = 0$으로부터 오일러-라그랑주 방정식이 도출된다. $L = T-V$는 뉴턴 역학과의 일치로 정해지며, 이 선택으로 EL 방정식이 $F=ma$를 재현한다.
🔬 Boundary   — 비보존력, 비홀로노믹 구속, 특이 라그랑지안(게이지 장론)에서 단순 작용 원리는 수정이 필요하다.
🪜 Emergence  — 작용 원리는 물리 법칙의 보편 언어다. 전자기학, 일반 상대론, 표준 모형이 모두 하나의 스칼라 $L$로 표현된다.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 단진자($\theta$가 일반화 좌표, 길이 $\ell$, 질량 $m$)에 대해 (a) 라그랑지안 $L(\theta, \dot\theta)$을 구하라. (b) EL 방정식을 유도하라. (c) 소각도 근사($\sin\theta \approx \theta$)에서 진동 주기를 구하라. (d) 경계항 소거가 왜 중요한지 설명하라.

**해설**:

(a) 운동에너지와 퍼텐셜:
$$T = \frac{1}{2}m\ell^2\dot\theta^2, \quad V = -mg\ell\cos\theta.$$
$$L = T - V = \frac{1}{2}m\ell^2\dot\theta^2 + mg\ell\cos\theta.$$

(b) EL 방정식:
$$\frac{\partial L}{\partial \dot\theta} = m\ell^2\dot\theta, \quad \frac{d}{dt}\frac{\partial L}{\partial \dot\theta} = m\ell^2\ddot\theta.$$
$$\frac{\partial L}{\partial \theta} = -mg\ell\sin\theta.$$
$$m\ell^2\ddot\theta - (-mg\ell\sin\theta) = 0 \implies \ddot\theta + \frac{g}{\ell}\sin\theta = 0.$$

(c) 소각도: $\ddot\theta + \frac{g}{\ell}\theta = 0$. 각진동수 $\omega = \sqrt{g/\ell}$, 주기 $T = 2\pi\sqrt{\ell/g}$.

(d) 경계항 소거가 없으면 $\int \frac{\partial L}{\partial\dot\theta}\delta\dot\theta\,dt$에서 경계 기여 $[\frac{\partial L}{\partial\dot\theta}\eta]_{t_1}^{t_2}$가 남아 EL 방정식이 올바르게 도출되지 않는다. 경계 조건 $\eta(t_1)=\eta(t_2)=0$이 부분 적분 후 이 항을 제거한다.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 전자기장 속 하전 입자($q$, $m$)의 라그랑지안은 $L = \frac{1}{2}m\dot{\vec{r}}^2 + q\dot{\vec{r}}\cdot\vec{A}(\vec{r},t) - q\phi(\vec{r},t)$이다. (a) EL 방정식을 유도하라. (b) 결과가 로렌츠 힘 $\vec{F} = q(\vec{E} + \dot{\vec{r}}\times\vec{B})$와 일치함을 보여라.

**해설**:

(a) $x$ 성분 EL 방정식:
$$\frac{d}{dt}(m\dot{x} + qA_x) = q\left(\dot{x}\frac{\partial A_x}{\partial x} + \dot{y}\frac{\partial A_y}{\partial x} + \dot{z}\frac{\partial A_z}{\partial x}\right) - q\frac{\partial\phi}{\partial x}.$$

좌변: $m\ddot{x} + q\dot{A}_x = m\ddot{x} + q\left(\frac{\partial A_x}{\partial t} + \dot{x}\frac{\partial A_x}{\partial x} + \dot{y}\frac{\partial A_x}{\partial y} + \dot{z}\frac{\partial A_x}{\partial z}\right)$.

정리하면:
$$m\ddot{x} = q\left[-\frac{\partial\phi}{\partial x} - \frac{\partial A_x}{\partial t}\right] + q\left[\dot{y}\left(\frac{\partial A_y}{\partial x} - \frac{\partial A_x}{\partial y}\right) - \dot{z}\left(\frac{\partial A_x}{\partial z} - \frac{\partial A_z}{\partial x}\right)\right].$$

(b) $\vec{E} = -\nabla\phi - \partial\vec{A}/\partial t$이고 $\vec{B} = \nabla\times\vec{A}$이므로:

$$m\ddot{x} = q E_x + q(\dot{y}B_z - \dot{z}B_y) = q(E_x + (\dot{\vec{r}}\times\vec{B})_x).$$

이것이 정확히 로렌츠 힘의 $x$ 성분이다. $\square$

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: Feynman (1948)의 "Space-Time Approach to Non-Relativistic Quantum Mechanics"는 경로 적분을 이용하여 고전 극한에서 최소작용 원리가 어떻게 나타나는지 보여준다. 이 논문의 핵심 주장을 요약하고, "고전 입자는 모든 경로를 동시에 간다"는 주장의 물리적 의미를 비판적으로 평가하라.

**해설**:

**Feynman의 핵심 주장**:
전파자(propagator)는 $\langle q_f, t_f | q_i, t_i \rangle = \int \mathcal{D}[q]\, e^{iS[q]/\hbar}$ — 모든 경로에 걸친 진폭의 합. 각 경로는 위상 $e^{iS/\hbar}$를 기여한다.

**고전 극한($\hbar \to 0$)**:
위상이 빠르게 진동하므로 거의 모든 경로들이 상쇄 간섭(destructive interference)을 일으킨다. 예외는 인접 경로들의 위상이 일치하는 곳, 즉 $\delta S = 0$인 경로 주변이다. 이것이 최소작용 원리를 복원한다.

**비판적 평가**:
- 긍정적: 이 관점은 최소작용 원리를 증명하지 않고 양자역학의 자연스러운 귀결로 설명한다. 더 근본적인 원리(경로 적분)에서 나온다.
- 주의점: "고전 입자가 모든 경로를 간다"는 고전적으로 의미 없다. 이것은 양자역학적 진술이며, 고전 극한에서 지배적 경로만 살아남는다.
- 한계: 경로 적분의 수학적 엄밀성(측도 이론)은 아직 완전히 해결되지 않았다. Feynman의 논의는 발견법적(heuristic)이다.
- 더 깊은 질문: 경로 적분 자체는 어디서 오는가? 이것도 또 다른 작용 원리의 변형인가?

</details>

---

## 🧮 수치 실험

### 실험 1 — SymPy로 EL 방정식 자동 유도

```python
"""
sympy의 변분 도구를 이용하여 임의의 라그랑지안에서 
EL 방정식을 자동으로 유도한다.
이 함수는 ch2 전체에서 재사용 가능한 핵심 도구다.
"""
from sympy import *

def euler_lagrange(L_expr, q_func, t):
    """
    L_expr: sympy 표현식 (라그랑지안)
    q_func: 좌표 함수 (예: Function('theta')(t))
    t: 시간 기호
    반환: EL 방정식 (= 0)의 좌변
    """
    qdot = diff(q_func, t)
    dL_dqdot = diff(L_expr, qdot)
    dL_dq    = diff(L_expr, q_func)
    EL = diff(dL_dqdot, t) - dL_dq
    return simplify(EL)

t = symbols('t', real=True, positive=True)
l, m_s, g_s = symbols('ell m g', positive=True)

# 예시 1: 단진자
theta = Function('theta')(t)
theta_dot = diff(theta, t)
T1 = Rational(1,2) * m_s * l**2 * theta_dot**2
V1 = -m_s * g_s * l * cos(theta)
L1 = T1 - V1
EL1 = euler_lagrange(L1, theta, t)
print("=== 단진자 ===")
print("L =", L1)
print("EL 방정식:", EL1, "= 0")
print("LaTeX:", latex(EL1))

# 예시 2: 이중진자 (theta1)
theta1, theta2 = Function('theta1')(t), Function('theta2')(t)
l1, l2, m1, m2 = symbols('l1 l2 m1 m2', positive=True)
th1d = diff(theta1, t)
th2d = diff(theta2, t)

x1 = l1 * sin(theta1)
y1 = -l1 * cos(theta1)
x2 = x1 + l2 * sin(theta2)
y2 = y1 - l2 * cos(theta2)

xd1 = diff(x1, t)
yd1 = diff(y1, t)
xd2 = diff(x2, t)
yd2 = diff(y2, t)

T2 = Rational(1,2)*m1*(xd1**2+yd1**2) + Rational(1,2)*m2*(xd2**2+yd2**2)
V2 = m1*g_s*y1 + m2*g_s*y2
L2 = T2 - V2
L2 = expand(trig(simplify(L2)))

print("\n=== 이중진자 (theta1 방정식) ===")
EL2_1 = euler_lagrange(L2, theta1, t)
EL2_1_simplified = simplify(EL2_1)
print("EL₁ =", EL2_1_simplified, "= 0")

# 예시 3: 라그랑지안의 비유일성 확인
print("\n=== 전미분 항 추가 후 동일한 EL 방정식 ===")
F_gauge = m_s * l**2 * theta * theta_dot  # 임의의 F(q,t)의 전미분 성분 예시
L1_prime = L1 + diff(F_gauge, t)
EL1_prime = euler_lagrange(L1_prime, theta, t)
print("L' = L + dF/dt")
print("EL'방정식:", simplify(EL1_prime), "= 0")
print("동일한가:", simplify(EL1 - EL1_prime) == 0)
```

### 실험 2 — 작용의 정지점 시각화

```python
"""
단진자에서 여러 경로에 대한 작용 S를 계산하고,
실제 경로에서 작용이 정지함을 수치로 보인다.
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# 파라미터
ell_val = 1.0
m_val   = 1.0
g_val   = 9.8
omega   = np.sqrt(g_val / ell_val)

# 경계 조건: t1=0, t2=T/2 (반주기), theta(0)=theta_max, theta(T/2)=0
theta_max = np.radians(20)  # 20도 (소각도 근사 유효)
T_half    = np.pi / omega   # 반주기

# 실제 (소각도 근사) 경로
def q_true(t):
    return theta_max * np.cos(omega * t)

def qdot_true(t):
    return -theta_max * omega * np.sin(omega * t)

# 변형 경로: q_eps(t) = q_true(t) + eps * sin(n*pi*t/T_half) (경계조건 만족)
def action(eps, n=1):
    def integrand(t):
        q = q_true(t) + eps * np.sin(n * np.pi * t / T_half)
        qdot = qdot_true(t) + eps * n * np.pi / T_half * np.cos(n * np.pi * t / T_half)
        T_k = 0.5 * m_val * ell_val**2 * qdot**2
        V_k = m_val * g_val * ell_val * (1 - np.cos(q))
        return T_k - V_k
    val, _ = quad(integrand, 0, T_half, limit=200)
    return val

eps_range = np.linspace(-0.2, 0.2, 200)
S_values  = [action(e) for e in eps_range]
S_true    = action(0)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 작용 vs 변분 크기
axes[0].plot(eps_range, S_values, 'b-', lw=2)
axes[0].axhline(S_true, color='r', ls='--', label=f'실제 경로: S = {S_true:.4f} J·s')
axes[0].axvline(0, color='g', ls=':', lw=2, label='극값 위치 ε=0')
axes[0].set_xlabel(r'변분 크기 $\varepsilon$', fontsize=12)
axes[0].set_ylabel(r'작용 $S[\varepsilon]$ [J·s]', fontsize=12)
axes[0].set_title('작용의 변분: 실제 경로에서 정지', fontsize=13)
axes[0].legend(fontsize=10)
axes[0].grid(True, alpha=0.3)

# 1계 도함수 (수치)
dS = np.gradient(S_values, eps_range)
axes[1].plot(eps_range, dS, 'purple', lw=2)
axes[1].axhline(0, color='r', ls='--', lw=2, label=r'$\delta S = 0$')
axes[1].axvline(0, color='g', ls=':', lw=2, label='극값 위치')
axes[1].set_xlabel(r'$\varepsilon$', fontsize=12)
axes[1].set_ylabel(r'$dS/d\varepsilon$', fontsize=12)
axes[1].set_title(r'$\delta S = 0$ 확인: 실제 경로에서 도함수 = 0', fontsize=13)
axes[1].legend(fontsize=10)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('stationary_action.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"실제 경로의 작용: S = {S_true:.6f} J·s")
print(f"ε=0에서 dS/dε ≈ {np.interp(0, eps_range, dS):.2e} (0에 가까워야 함)")
print("→ 실제 경로에서 작용이 정지(stationary)함이 수치로 확인됨")
```

### 실험 3 — 다양한 계에서의 EL 방정식 유도

```python
"""
sympy를 이용하여 구면진자, 경사면 위의 물체 등 
다양한 계의 EL 방정식을 자동 유도하여 비교한다.
"""
from sympy import *

t = symbols('t', real=True, positive=True)
g_sym = symbols('g', positive=True)

# 공통 EL 유도 함수
def get_EL(L_expr, coords, t):
    eqs = []
    for q in coords:
        qdot = diff(q, t)
        eq = diff(diff(L_expr, qdot), t) - diff(L_expr, q)
        eqs.append(simplify(eq))
    return eqs

print("="*60)
print("구면진자")
print("="*60)
R_s, m_s = symbols('R m', positive=True)
theta = Function('theta')(t)
phi   = Function('phi')(t)
T_sp = Rational(1,2)*m_s*R_s**2*(diff(theta,t)**2 + sin(theta)**2*diff(phi,t)**2)
V_sp = m_s*g_sym*R_s*cos(theta)
L_sp = T_sp - V_sp
eqs_sp = get_EL(L_sp, [theta, phi], t)
print("EL(θ):", eqs_sp[0], "= 0")
print("EL(φ):", eqs_sp[1], "= 0")

print("\n" + "="*60)
print("경사면(각도 α) 위의 질점")
print("="*60)
alpha, m_r = symbols('alpha m', positive=True)
x_r = Function('x')(t)
L_ramp = Rational(1,2)*m_r*diff(x_r,t)**2 - m_r*g_sym*sin(alpha)*x_r
eq_ramp = get_EL(L_ramp, [x_r], t)
print("EL(x):", eq_ramp[0], "= 0")
print("→", simplify(eq_ramp[0].rewrite(cos)), "= 0")
print("→ 가속도 = g sin(α) (뉴턴 결과와 일치)")

print("\n" + "="*60)
print("자유 입자 (V=0)")
print("="*60)
m_f = symbols('m', positive=True)
x_f = Function('x')(t)
L_free = Rational(1,2)*m_f*diff(x_f,t)**2
eq_free = get_EL(L_free, [x_f], t)
print("EL(x):", eq_free[0], "= 0")
print("→ 등속 운동 (관성 법칙 복원)")
```

---

<div align="center">

[◀ 이전: 달랑베르 원리](./02-dalembert-principle.md) · [🏠 README](../README.md) · [다음: 순환 좌표와 보존량 ▶](./04-cyclic-coordinates.md)

</div>
