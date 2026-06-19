# 04. 정준변환

*좌표의 자유 — 심플렉틱 구조를 보존하는 변환의 전부가 허용된다.*

---

## 🎯 핵심 질문

해밀턴 방정식의 형태는 어떤 좌표 변환 아래서 보존되는가? "정준 좌표"란 정확히 무엇이고, 어떻게 새 좌표계를 찾는가? 생성함수(generating function)의 네 가지 유형은 무엇을 하는가? 그리고 이 변환이 작용–각 변수(action–angle variables)로 가는 지름길인 이유는 무엇인가?

---

## 🌍 어디서 나타나나

- **섭동론**: 가적분 계에서 작용–각 변수는 섭동이 작을 때 동역학을 투명하게 만든다. KAM 정리의 무대가 이 변수다.
- **비선형 광학**: 광자수와 위상이 작용–각 변수로 나타나고, 정준변환이 스퀴징(squeezing) 연산을 기술한다.
- **양자 정보**: 가우시안 양자 광학에서 심플렉틱 변환이 선형 광학 변환(빔분리기, 위상 이동)에 대응한다.
- **일반상대론**: ADM 형식에서 중력의 정준 변수 선택이 핵심 자유도이며 정준변환이 게이지 변환과 연결된다.
- **입자물리**: 해밀턴-야코비 이론(→ 05-hamilton-jacobi.md)은 정준변환 중 가장 강력한 것 — $H$를 0으로 만드는 변환 — 이다.

---

## 🔍 직관의 함정

**"아무 변환이나 $(q,p) \to (Q,P)$로 가면 되지 않나?"**

아니다. 임의의 변환 후에는 해밀턴 방정식의 형태가 깨질 수 있다. $\dot{Q}^i = \partial K/\partial P_i$, $\dot{P}_i = -\partial K/\partial Q^i$ 형태가 유지되기 위한 조건이 바로 심플렉틱 조건이다.

**"생성함수가 왜 네 가지인가?"**

르장드르 변환의 유형처럼, 어떤 변수를 독립변수로 쓰느냐에 따라 $F_1(q,Q), F_2(q,P), F_3(p,Q), F_4(p,P)$의 네 가지가 나온다. 이 중 $F_2 = qP$가 항등 변환을, $F_2 = \sum_i q^i P_i$의 일반화가 무한히 많은 변환을 생성한다.

**"포아송 괄호 $\{Q,P\} = 1$ 보존이 왜 정준성의 충분조건인가?"**

2차원에서는 $\{Q,P\}_{(q,p)} = 1$이 심플렉틱 조건과 동치다. 고차원에서는 $\{Q^i, P_j\}_{(q,p)} = \delta^i_{\ j}$, $\{Q^i, Q^j\} = 0$, $\{P_i, P_j\} = 0$ 모두 요구된다.

---

## ⚙️ 제1원리 유도

**심플렉틱 조건.** $(q^i, p_i) \to (Q^i, P_i)$가 정준변환(canonical transformation)이기 위한 조건은 심플렉틱 형식 $\omega = \sum_i dq^i \wedge dp_i$가 보존되는 것, 즉

$$\sum_i dQ^i \wedge dP_i = \sum_i dq^i \wedge dp_i. \tag{1}$$

이것은 야코비 행렬 $M_{ab} = \partial(Q,P)/\partial(q,p)$이 심플렉틱 행렬 조건 $M^T \mathbf{J} M = \mathbf{J}$를 만족함과 동치다.

**최소 작용 원리에서.** 변분 원리 $\delta \int (p_i \dot{q}^i - H) dt = 0$이 새 좌표에서도 같은 형태 $\delta \int (P_i \dot{Q}^i - K) dt = 0$로 성립하려면 두 피적분 함수의 차이가 완전 미분이어야 한다:

$$\sum_i p_i \dot{q}^i - H = \sum_i P_i \dot{Q}^i - K + \frac{dF}{dt}. \tag{2}$$

여기서 $F$가 생성함수다.

**$F_1(q,Q,t)$ 유형.** $F = F_1(q,Q,t)$로 놓으면

$$\frac{dF_1}{dt} = \sum_i\frac{\partial F_1}{\partial q^i}\dot{q}^i + \sum_i\frac{\partial F_1}{\partial Q^i}\dot{Q}^i + \frac{\partial F_1}{\partial t}.$$

식 (2)에 대입하고 $\dot{q}^i$와 $\dot{Q}^i$의 계수를 비교하면:

$$p_i = \frac{\partial F_1}{\partial q^i}, \qquad P_i = -\frac{\partial F_1}{\partial Q^i}, \qquad K = H + \frac{\partial F_1}{\partial t}. \tag{3}$$

**$F_2(q,P,t)$ 유형.** $F_1(q,Q) = F_2(q,P) - Q^i P_i$ (르장드르)를 이용하면:

$$p_i = \frac{\partial F_2}{\partial q^i}, \qquad Q^i = \frac{\partial F_2}{\partial P_i}, \qquad K = H + \frac{\partial F_2}{\partial t}. \tag{4}$$

$F_2 = \sum_i q^i P_i$이면 $p_i = P_i$, $Q^i = q^i$: 항등 변환.

**$F_3(p,Q,t)$, $F_4(p,P,t)$ 유형.** 유사하게 유도된다. 네 유형이 서로 르장드르 변환으로 연결된다.

**정준성의 포아송 괄호 기준.** 변환이 정준임 $\iff$

$$\{Q^i, P_j\}_{(q,p)} = \delta^i_{\ j}, \quad \{Q^i, Q^j\}_{(q,p)} = 0, \quad \{P_i, P_j\}_{(q,p)} = 0. \tag{5}$$

**증명 (1자유도).** $\{Q, P\}_{(q,p)} = \frac{\partial Q}{\partial q}\frac{\partial P}{\partial p} - \frac{\partial Q}{\partial p}\frac{\partial P}{\partial q}$. 이것이 $= 1$임과 $M^T\mathbf{J}M = \mathbf{J}$($2\times 2$ 경우 $\det M = 1$)이 동치임은 직접 계산으로 보인다. $\square$

**무한소 정준변환과 보존량.** $F_2 = \sum_i q^i P_i + \epsilon G(q,P)$로 놓으면

$$Q^i = q^i + \epsilon\frac{\partial G}{\partial p_i} + O(\epsilon^2), \quad P_i = p_i - \epsilon\frac{\partial G}{\partial q^i} + O(\epsilon^2).$$

즉 $\delta q^i = \epsilon\{q^i, G\}$, $\delta p_i = \epsilon\{p_i, G\}$. $G$가 $H$와 교환하면($\{G,H\}=0$), $G$는 보존량이고 이 변환은 대칭이다 — 뇌터 정리의 해밀턴 버전. $\square$

---

## 🧪 실험·관측 증거

- **조화진동자 작용–각 변수**: $J = E/\omega$, $\theta = \omega t + \phi_0$. 이 변수에서 $H = \omega J$가 상수이고 $\dot{\theta} = \omega$ — 이것이 분광학에서의 진동수와 동일하다.
- **천체역학의 들로네 변수(Delaunay variables)**: 케플러 문제의 작용–각 변수가 들로네 변수이며, 행성 섭동론의 표준 도구다. 인공위성 궤도 예측에 실용적으로 사용된다.
- **원자 단열 불변량**: 입자를 서서히 변화하는 자기장에 넣을 때 작용변수 $J = \oint p \, dq$가 보존된다. 이것이 자기 거울(magnetic mirror)의 원리이며 실험으로 확인된다.

---

## 🔬 경계

| 상황 | 한계 |
|---|---|
| 전역적 정준변환 | 위상공간의 위상(topology)이 변환을 막을 수 있다; 국소 vs. 전역 |
| 특이 생성함수 | $\det(\partial^2 F_1/\partial q \partial Q) = 0$ → 르장드르 변환 실패와 유사 |
| 시간 의존 변환 | $K = H + \partial F/\partial t \neq H$; 새 해밀토니안이 변환된다 |
| 비정준 양자화 | 위상공간의 정준변환이 양자역학에서 유니터리 변환으로 가지 않을 수 있다(→ L3, Groenewold) |

---

## 🧬 횡단 원리

**심플렉토모르피즘 군(Symplectomorphism group)**: 정준변환의 전체 집합은 심플렉틱 형식 $\omega$를 보존하는 미분동형사상(diffeomorphism)의 군, $\text{Symp}(\mathcal{P}, \omega)$를 이룬다. 이것은 무한차원 리 군이며, 그 리 대수가 해밀턴 벡터장의 대수다.

**다르부 정리(Darboux theorem)**: 임의의 심플렉틱 다양체 위 임의의 점 근방에서 정준 좌표 $(q^i, p_i)$가 존재하여 $\omega = \sum dq^i \wedge dp_i$ 표준형이 된다. 리만 기하학과 달리, 심플렉틱 기하학에는 국소 불변량(곡률 등)이 없다. 모든 심플렉틱 다양체는 국소적으로 동일하다.

**이중성**: 정준변환은 $q$와 $p$를 동등하게 교환할 수 있다. 가장 극단적 예: $Q = p$, $P = -q$ ($F_1 = qQ$). 이것은 푸리에 변환의 고전적 아날로그다.

---

## 🪜 창발

1. **좌표 독립성**: 물리는 좌표 선택과 무관하다. 정준변환 불변량 — 포아송 괄호, 심플렉틱 부피 — 이 진정한 물리량이다.
2. **가적분 계의 기하**: 리우빌–아르놀드 정리(Liouville–Arnold theorem)는 $n$자유도 가적분 계에서 $n$개의 독립 보존량이 공유하는 수준면(level set)이 $n$차원 토러스(torus)임을 말한다. 작용–각 변수가 이 토러스의 자연스러운 좌표다.
3. **단열 불변성**: 계가 천천히 변할 때 작용변수 $J = \oint p \, dq$는 보존된다. 이것은 양자역학의 단열 정리(adiabatic theorem)의 고전 선조다.
4. **해밀턴–야코비 이론의 위치**: $H$를 0으로 만드는 정준변환이 HJ 방정식을 낳는다(→ 05-hamilton-jacobi.md).

---

## 📐 예측·반증

1. **작용 불변 예측**: 자기장의 강도가 사이클로트론 주기보다 훨씬 천천히 변할 때 자기 모멘트 $\mu = mv_\perp^2/(2B)$가 보존된다. 이것은 자기 거울(plasma confinement) 실험에서 측정된다.
2. **반증 가능 경계**: 변화가 충분히 빠르면(단열 근사 파괴) 작용이 보존되지 않는다. 이 경계는 랜다우-제너(Landau-Zener) 전이 이론으로 계산되며, 원자 물리·양자 광학 실험에서 측정된다.
3. **전역 정준변환 불가**: 구면 위상공간(각운동량 위상공간 $S^2$)에서는 전역적으로 표준 좌표 $(J, \phi)$를 정의할 수 없다 — $S^2$의 위상학이 전역 차트를 막는다.

---

## 🤔 다음 질문

- $H$를 0으로 만드는 정준변환이 존재하는가? 그것이 해밀턴–야코비 방정식이다(→ 05-hamilton-jacobi.md).
- 작용변수 $J$와 각 변수 $\theta$는 구체적으로 어떻게 구하는가? 조화진동자와 케플러 문제에서.
- 심플렉틱 변환의 군 구조는 양자 정보(가우시안 채널)와 어떻게 연결되는가? (→ L3)

---

```
┌──────────────────────────────────────────────────────────────────┐
│ PRINCIPLE   {Qⁱ, Pⱼ}_(q,p) = δⁱⱼ  ⟺  정준변환 (symplectic)   │
│             생성함수: p = ∂F₂/∂q, Q = ∂F₂/∂P                   │
├──────────────────────────────────────────────────────────────────┤
│ BOUNDARY    위상학적 장애물 → 전역 정준좌표 불가                  │
│             비단열 → 작용변수 보존 파괴                           │
├──────────────────────────────────────────────────────────────────┤
│ EMERGENCE   다르부 정리: 국소 불변량 없음                         │
│             작용–각 변수, KAM 토러스, 단열 불변성                 │
└──────────────────────────────────────────────────────────────────┘
```

---

---

```
🧩 Principle — 심플렉틱 형식 $\omega = \sum dq^i \wedge dp_i$를 보존하는 변환 $M^T\mathbf{J}M=\mathbf{J}$만이 정준변환이며, 생성함수 $F_2(q,P)$로부터 $p_i=\partial F_2/\partial q^i$, $Q^i=\partial F_2/\partial P_i$가 새 해밀턴 방정식을 낳는다.
🔬 Boundary  — 위상공간의 위상학적 장애물(예: $S^2$ 각운동량 위상공간)은 전역적 정준 좌표를 막고, 비단열 변화($\dot{\omega}/\omega^2 \not\ll 1$)는 작용변수 $J=\oint p\,dq$의 보존을 파괴한다.
🪜 Emergence — 다르부 정리(국소 불변량 없음)가 확립되고, 작용–각 변수($J,\theta$) 위에서 리우빌–아르놀드 불변 토러스와 KAM 구조가 창발하며, $H$를 0으로 만드는 변환이 해밀턴–야코비 방정식을 낳는다(→ 05).
```

---

## 📝 연습문제

**문제 1 (기초)** 변환 $Q = \ln(q^{-1}\sin p)$, $P = q\cos p$가 정준변환인지 포아송 괄호를 계산하여 판정하라. (힌트: $\{Q,P\}_{(q,p)}$를 직접 계산하라.)

<details>
<summary>해설</summary>

$$\frac{\partial Q}{\partial q} = -\frac{1}{q}, \quad \frac{\partial Q}{\partial p} = \cot p, \quad \frac{\partial P}{\partial q} = \cos p, \quad \frac{\partial P}{\partial p} = -q\sin p.$$

$$\{Q,P\}_{(q,p)} = \frac{\partial Q}{\partial q}\frac{\partial P}{\partial p} - \frac{\partial Q}{\partial p}\frac{\partial P}{\partial q}$$
$$= \left(-\frac{1}{q}\right)(-q\sin p) - (\cot p)(\cos p) = \sin p - \frac{\cos^2 p}{\sin p} = \frac{\sin^2 p - \cos^2 p}{\sin p}.$$

이것은 일반적으로 $1$이 아니므로 **정준변환이 아니다**. $\square$

</details>

---

**문제 2 (심화)** 생성함수 $F_2(q, P) = \frac{1}{2}m\omega q^2 \cot P$를 이용하여 정의되는 정준변환 $(q,p) \to (Q,P)$를 구하라. 새 변수 $Q, P$가 조화진동자 $H = p^2/(2m) + m\omega^2 q^2/2$에서 작용–각 변수임을 보여라.

<details>
<summary>해설</summary>

식 (4): $p = \partial F_2/\partial q = m\omega q \cot P$, $Q = \partial F_2/\partial P = -\frac{1}{2}m\omega q^2 \csc^2 P$.

첫 번째 식: $q = p/(m\omega\cot P) = p\tan P/(m\omega)$.

두 번째 식: $Q = -\frac{1}{2m\omega}p^2\tan^2 P \cdot \csc^2 P = -\frac{p^2\tan P}{2m\omega\cos^2 P \cdot \cot P}$... 

더 직접적으로: $p = \sqrt{2m\omega J}\cos\theta$, $q = \sqrt{2J/(m\omega)}\sin\theta$로 놓으면

$$H = \frac{2m\omega J\cos^2\theta}{2m} + \frac{m\omega^2 \cdot 2J\sin^2\theta}{2m\omega} = \omega J(\cos^2\theta + \sin^2\theta) = \omega J.$$

따라서 $J$(작용)와 $\theta$(각)가 정준 쌍이며 $H = \omega J$: 해밀토니안이 $\theta$에 의존하지 않아 $J = \text{const}$, $\dot{\theta} = \omega = \text{const}$. $\square$

</details>

---

**문제 3 (논문 비평)** Arnold(1963)의 KAM 정리는 "가적분 계에 충분히 작은 비가적분 섭동을 가할 때, 충분히 비공명적(sufficiently irrational) 주파수를 가진 불변 토러스의 대부분이 살아남는다"를 말한다. 이 정리에서 "충분히 비공명적"이라는 조건이 수 이론의 어떤 조건과 연결되는지 설명하고, 정준변환 이론이 이 증명에서 어떤 역할을 하는지 서술하라.

<details>
<summary>해설</summary>

**수 이론적 조건**: 주파수 벡터 $\boldsymbol{\omega} = (\omega_1, \ldots, \omega_n)$이 **디오판토스 조건(Diophantine condition)**을 만족해야 한다:

$$|\mathbf{k} \cdot \boldsymbol{\omega}| \geq \frac{\gamma}{|\mathbf{k}|^\tau}, \quad \forall \mathbf{k} \in \mathbb{Z}^n \setminus \{0\}$$

for some $\gamma > 0$, $\tau > n-1$. 이것은 공명 조건 $\mathbf{k}\cdot\boldsymbol{\omega} = 0$을 피하는 조건이다. 황금비 $(\sqrt{5}-1)/2$처럼 "가장 무리수에 가까운" 수들이 이 조건을 잘 만족한다.

**정준변환의 역할**: KAM 증명의 핵심은 **뉴턴 반복법(Newton's method)** — 수렴 속도를 제곱씩 높이는 반복적 정준변환의 연속 합성이다. 각 단계에서 섭동을 제거하는 정준변환을 구성하고, 그 결과로 생성되는 새로운 섭동이 이전보다 제곱만큼 작아진다. 정준변환의 군 구조가 합성을 허용하며, 심플렉틱 구조 보존이 수렴을 보장한다. 이것은 아르놀드가 "기하학적 뉴턴법"이라 부른 것이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 정준변환 검증: 포아송 괄호 계산

```python
import sympy as sp

q, p = sp.symbols('q p')

# 변환 예시: 조화진동자 작용-각 변수
# Q = theta (각), P = J (작용)
m, omega = sp.symbols('m omega', positive=True)

# 역변환: q = sqrt(2J/mω) sin(θ), p = sqrt(2mωJ) cos(θ)
J, theta = sp.symbols('J theta', positive=True)

q_of_Jt = sp.sqrt(2*J/(m*omega)) * sp.sin(theta)
p_of_Jt = sp.sqrt(2*m*omega*J) * sp.cos(theta)

# 포아송 괄호 {theta, J}_(q,p) = ?
# 야코비 행렬 ∂(theta,J)/∂(q,p) 계산
# theta = arctan(p / (mω q)), J = (p² + m²ω²q²)/(2mω)
theta_expr = sp.atan2(p, m*omega*q)
J_expr = (p**2 + m**2*omega**2*q**2)/(2*m*omega)

pb = (sp.diff(theta_expr, q)*sp.diff(J_expr, p) -
      sp.diff(theta_expr, p)*sp.diff(J_expr, q))
pb_simplified = sp.simplify(pb)
print(f"{{theta, J}}_{{(q,p)}} = {pb_simplified}")

# 해밀토니안이 J에만 의존함을 확인
H = p**2/(2*m) + sp.Rational(1,2)*m*omega**2*q**2
H_in_action = H.subs([(q, q_of_Jt), (p, p_of_Jt)])
H_simplified = sp.simplify(H_in_action)
print(f"H(J,θ) = {H_simplified}")  # should be ω*J
```

### 실험 2 — 심플렉틱 행렬 조건 검증

```python
import numpy as np
import sympy as sp

# 일반적 정준변환의 야코비 행렬이 심플렉틱 조건 M^T J M = J를 만족하는지
q, p, m, omega = sp.symbols('q p m omega', positive=True)

# 변환: Q = arctan(p/(mω q)), P = (p² + m²ω²q²)/(2mω)
Q_expr = sp.atan2(p, m*omega*q)
P_expr = (p**2 + m**2*omega**2*q**2)/(2*m*omega)

# 야코비 행렬 M
M = sp.Matrix([
    [sp.diff(Q_expr, q), sp.diff(Q_expr, p)],
    [sp.diff(P_expr, q), sp.diff(P_expr, p)]
])

J_mat = sp.Matrix([[0, 1], [-1, 0]])

condition = sp.simplify(M.T * J_mat * M - J_mat)
print("심플렉틱 조건 M^T J M - J =")
print(condition)
print(f"조건 만족: {condition == sp.zeros(2,2)}")

# 행렬식(det M = 1 확인)
det_M = sp.simplify(M.det())
print(f"\ndet(M) = {det_M}")
```

### 실험 3 — 단열 불변량: 천천히 변하는 조화진동자

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

def slowly_varying_oscillator(t, y, omega_func):
    """천천히 변하는 진동수 ω(t)를 가진 진동자"""
    q, p = y
    omega_t = omega_func(t)
    return [p, -omega_t**2 * q]

# ω(t) = ω₀(1 + εt): 천천히 선형 증가
omega_0 = 1.0
epsilon = 0.01  # 느린 변화

def omega_slow(t):
    return omega_0 * (1 + epsilon * t)

def action(q, p, omega):
    """작용변수 J = E/ω"""
    E = 0.5 * p**2 + 0.5 * omega**2 * q**2
    return E / omega

t_max = 50.0
t_eval = np.linspace(0, t_max, 5000)
state0 = [1.0, 0.0]

sol = solve_ivp(
    lambda t, y: slowly_varying_oscillator(t, y, omega_slow),
    (0, t_max), state0, t_eval=t_eval, rtol=1e-12, atol=1e-14
)

J_t = np.array([action(sol.y[0, i], sol.y[1, i], omega_slow(t_eval[i]))
                for i in range(len(t_eval))])
J0 = J_t[0]

omega_t = omega_slow(t_eval)
E_t = 0.5*sol.y[1]**2 + 0.5*omega_t**2*sol.y[0]**2

fig, axes = plt.subplots(3, 1, figsize=(10, 9))

axes[0].plot(t_eval, sol.y[0], 'b-', linewidth=0.8, label=r'$q(t)$')
axes[0].set_ylabel('q'); axes[0].legend(); axes[0].grid(True, alpha=0.3)

axes[1].plot(t_eval, E_t, 'r-', label=r'$E(t)$ (증가)')
axes[1].set_ylabel('에너지'); axes[1].legend(); axes[1].grid(True, alpha=0.3)

axes[2].plot(t_eval, np.abs(J_t - J0)/J0, 'g-', label=r'$|J-J_0|/J_0$ (단열 불변)')
axes[2].set_xlabel('시간 t')
axes[2].set_ylabel(r'$|\Delta J|/J_0$')
axes[2].set_title(f'단열 불변량 보존 (ε={epsilon})')
axes[2].legend(); axes[2].grid(True, alpha=0.3)
axes[2].set_yscale('log')

plt.tight_layout()
plt.savefig('adiabatic_invariant.png', dpi=150)
plt.show()
print(f"에너지 변화: {(E_t[-1]-E_t[0])/E_t[0]:.3f}")
print(f"작용 변화: {np.max(np.abs(J_t-J0))/J0:.2e}")
```

---

<div align="center">

[◀ 이전: 포아송 괄호](./03-poisson-brackets.md) · [🏠 README](../README.md) · [다음: 해밀턴–야코비 이론 ▶](./05-hamilton-jacobi.md)

</div>
