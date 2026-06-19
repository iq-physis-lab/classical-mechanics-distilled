# 04. 순환 좌표와 보존량

*라그랑지안이 어떤 좌표를 "보지 못한다"면, 그 방향의 운동량은 영원히 변하지 않는다.*

---

## 🎯 핵심 질문

중심력 문제에서 각운동량이 보존되는 이유는 무엇인가? 뉴턴적 답("토크가 0이므로")은 옳지만 깊지 않다. 더 근본적인 답: **퍼텐셜이 각도를 모른다 — 즉 회전 대칭이 있다.** 그리고 이 대칭이 보존량을 낳는다.

순환 좌표(cyclic coordinate)는 이 연결의 첫 번째, 가장 직접적인 형태다. 유도할 수 없다면 이해한 게 아니다 — 유도하자.

**정확한 질문**: 만약 $\frac{\partial L}{\partial q_k} = 0$이면, 무엇이 보존되는가? 그리고 이것이 대칭과 어떻게 연결되는가?

---

## 🌍 어디서 나타나나

- **중심력 문제**: 퍼텐셜 $V = V(r)$이 $\theta, \phi$에 독립 → 각운동량 보존. 행성 궤도, 원자 모형.
- **균일 자기장 속 하전 입자**: 라모어 운동, 드리프트 운동에서 보존량 분석.
- **원통 대칭 계**: 축 방향($z$) 병진 대칭 → 선운동량 $p_z$ 보존, 방위각($\phi$) 회전 대칭 → 각운동량 $L_z$ 보존.
- **이체 문제**: 질량 중심 좌표 = 순환 좌표 → 전체 운동량 보존. 상대 좌표만 남는다.
- **결정 격자**: 격자 병진 대칭 → 준운동량(quasi-momentum) 보존. 고체물리학의 블로흐 정리.
- **해밀턴-야코비 이론**: 순환 좌표가 많을수록 방정식이 단순해진다. 완전히 적분 가능한 계(→ ch4).

---

## 🔍 직관의 함정

**함정 1. "순환 좌표는 변하지 않는다"**
아니다. 순환 좌표 $q_k$는 시간에 따라 변할 수 있다. 보존되는 것은 $q_k$가 아니라 **켤레 운동량** $p_k = \partial L / \partial \dot{q}_k$이다.

**함정 2. "켤레 운동량 = 선운동량"**
반드시 그렇지 않다. $q_k$가 각도이면 $p_k$는 각운동량, $q_k$가 전자기 퍼텐셜과 결합된 좌표이면 $p_k$는 "정준 운동량(canonical momentum)"으로 물리적 선운동량과 다르다.

**함정 3. "대칭이 있으면 항상 순환 좌표가 존재한다"**
올바른 좌표 선택에 달려 있다. 데카르트 좌표에서 중심력 문제를 기술하면 어떤 좌표도 순환이 아니다. 극좌표를 선택해야 $\theta$가 순환이 된다. **대칭에 맞는 좌표 선택이 핵심이다.**

**함정 4. "순환 좌표와 뇌터 정리는 같은 것이다"**
순환 좌표 → 보존량은 뇌터 정리의 **특수한 경우**다. 뇌터 정리는 연속 대칭이 반드시 좌표로 표현되지 않아도 보존량을 준다(→ ch3). 순환 좌표는 뇌터 정리가 가장 직접적으로 드러나는 경우다.

---

## ⚙️ 제1원리 유도

### 단계 1. 순환 좌표의 정의

좌표 $q_k$가 라그랑지안에 명시적으로 나타나지 않는다면:

$$\frac{\partial L}{\partial q_k} = 0.$$

이때 $q_k$를 **순환 좌표(cyclic coordinate)** 또는 **무지 좌표(ignorable coordinate)**라 한다.

### 단계 2. EL 방정식으로부터 보존 증명

$q_k$에 대한 EL 방정식(→ 03):

$$\frac{d}{dt}\frac{\partial L}{\partial \dot{q}_k} - \frac{\partial L}{\partial q_k} = 0.$$

$\frac{\partial L}{\partial q_k} = 0$을 대입하면:

$$\frac{d}{dt}\frac{\partial L}{\partial \dot{q}_k} = 0.$$

따라서:

$$p_k \equiv \frac{\partial L}{\partial \dot{q}_k} = \text{const.} \quad \square$$

**켤레 운동량 $p_k$가 보존된다.** 매우 직접적이고 명쾌하다.

### 단계 3. 중심력 문제: 각운동량 보존

2차원 중심력 문제, 극좌표 $(r, \theta)$:

$$T = \frac{1}{2}m(\dot{r}^2 + r^2\dot{\theta}^2), \quad V = V(r).$$

$$L = \frac{1}{2}m(\dot{r}^2 + r^2\dot{\theta}^2) - V(r).$$

$\theta$에 대한 편미분:

$$\frac{\partial L}{\partial \theta} = 0. \tag{$\theta$는 순환 좌표}$$

켤레 운동량:

$$p_\theta = \frac{\partial L}{\partial \dot{\theta}} = mr^2\dot{\theta} \equiv L_z.$$

EL 방정식으로부터:

$$\dot{p}_\theta = 0 \implies L_z = mr^2\dot{\theta} = \text{const.} \quad \square$$

이것이 **각운동량 보존 법칙**이다. 구속력(중심력) 자체가 보존을 만들지 않는다 — **라그랑지안의 $\theta$ 독립성**, 즉 **회전 대칭**이 만든다.

### 단계 4. $r$ 방정식과 유효 퍼텐셜

$r$에 대한 EL 방정식:

$$\frac{d}{dt}(m\dot{r}) - mr\dot\theta^2 + \frac{\partial V}{\partial r} = 0$$

$$m\ddot{r} - mr\dot\theta^2 + V'(r) = 0.$$

$p_\theta = mr^2\dot\theta = L_z = \text{const.}$를 이용하면 $\dot\theta = L_z/(mr^2)$이므로:

$$m\ddot{r} = \frac{L_z^2}{mr^3} - V'(r) = -\frac{d}{dr}V_{\text{eff}}(r),$$

여기서 **유효 퍼텐셜(effective potential)**:

$$V_{\text{eff}}(r) = V(r) + \frac{L_z^2}{2mr^2}.$$

순환 좌표가 1차원 문제로의 환원을 가능하게 했다!

### 단계 5. 에너지와 순환 좌표

라그랑지안이 $t$에 명시적으로 의존하지 않으면, **에너지**도 보존된다:

$$H = \sum_i p_i\dot{q}_i - L = \text{const.} \quad (\text{스클레로노믹 계})$$

$t$는 일반적으로 라그랑지안의 명시적 변수이므로, $t$가 "순환"이면 에너지가 보존된다. (→ ch3 뇌터 정리로 일반화)

### 단계 6. 이체 문제: 질량 중심의 순환

두 질점 $(m_1, \vec{r}_1)$, $(m_2, \vec{r}_2)$에 대해 상호작용 $V(|\vec{r}_1 - \vec{r}_2|)$:

질량 중심: $\vec{R} = (m_1\vec{r}_1 + m_2\vec{r}_2)/(m_1+m_2)$, 상대 위치: $\vec{r} = \vec{r}_1 - \vec{r}_2$.

$$L = \frac{1}{2}(m_1+m_2)\dot{\vec{R}}^2 + \frac{1}{2}\mu|\dot{\vec{r}}|^2 - V(|\vec{r}|),$$

여기서 $\mu = m_1m_2/(m_1+m_2)$는 환산 질량.

$\vec{R}$이 라그랑지안에 나타나지 않으므로(순환 좌표):

$$\vec{P}_{\text{총}} = (m_1+m_2)\dot{\vec{R}} = \text{const.}$$

**전체 운동량 보존**. 이체 문제가 두 개의 독립 문제(질량 중심 등속 운동 + 환산 질량 일체 문제)로 분리된다.

---

## 🧪 실험·관측 증거

- **행성의 케플러 법칙**: 태양-행성 계에서 $L_z = \mu r^2\dot\phi = \text{const.}$ → 면적 속도 일정(케플러 제2법칙). 수천 년의 천문 관측으로 검증.
- **수소 원자 스펙트럼**: 쿨롱 퍼텐셜의 구형 대칭 → $L_z$ 및 $L^2$ 보존 → 양자수 $m$, $\ell$. 스펙트럼 선의 간격이 이로부터 정확히 예측됨.
- **입자 충돌기**: 충돌 전후 전체 운동량 보존은 전 세계 입자 물리 실험에서 극도의 정밀도로 확인됨.
- **강체 팽이**: 대칭 팽이에서 방위각 $\phi$가 순환 → $L_z$ 보존 → 세차 운동의 이론값과 실험 일치.

---

## 🔬 경계

- **좌표 선택 의존성**: 어떤 좌표계에서 순환인 좌표는 다른 좌표계에서 순환이 아닐 수 있다. 보존량 자체는 좌표 독립적이지만, "순환 좌표"라는 개념은 좌표 선택에 의존한다.
- **비보존력**: 마찰이나 시변 외력이 있을 때 $L$이 시간에 의존하거나 $q_k$에 의존하게 되면 보존이 깨진다.
- **이산 대칭**: 순환 좌표는 연속 대칭에 대응한다. 이산 대칭(결정 격자의 이산 병진)은 연속 보존량을 주지 않는다.
- **양자 보정**: 고전적으로 보존되는 양도 양자역학에서 이상 현상(anomaly)에 의해 보존이 깨질 수 있다. 카이럴 이상현상(chiral anomaly)이 대표적.

---

## 🧬 횡단 원리

- **뇌터 정리 (→ L0 symmetry, → ch3)**: 연속 대칭 $\to$ 보존량의 일반 원리. 순환 좌표는 라그랑지안이 좌표 변환 $q_k \to q_k + \epsilon$에 대해 불변일 때의 특수 케이스.
- **해밀턴-야코비 이론 (→ ch4)**: 모든 좌표를 순환으로 만드는 정준 변환을 찾는 것이 해밀턴-야코비 방법의 목표. 완전히 가능하면 계가 적분 가능(integrable)하다.
- **고체 물리학**: 결정의 병진 대칭 → 준운동량 보존 → 블로흐 정리. 에너지 밴드 구조의 기초.
- **게이지 이론**: 전자기 위상 대칭 $\psi \to e^{i\alpha}\psi$가 전기 전하 보존을 낳는다. 뇌터 정리의 내부 대칭 버전.

---

## 🪜 창발

1. **대칭 = 보존량**: 순환 좌표는 "대칭이 보존량을 낳는다"는 물리학의 가장 심오한 원리의 첫 번째 구체적 실현이다. 여기서 시작하여 → 뇌터 정리 → 게이지 불변성 → 표준 모형까지 이어진다.

2. **차원 감소**: 순환 좌표는 문제의 차원을 줄인다. $n$차원 문제에서 $k$개의 순환 좌표가 있으면 $(n-k)$차원 유효 문제로 환원된다.

3. **적분 가능성**: 충분히 많은 보존량이 있으면 계가 완전히 해석적으로 풀린다(Liouville의 적분 가능성 정리 → ch4). 카오스와 정규 운동의 경계를 정의한다.

---

## 📐 예측·반증

- **예측**: 구형 대칭 퍼텐셜 안의 입자는 항상 평면에서 운동한다. 이는 $L_z$ 보존의 결과로, 궤도 면이 초기 조건에 의해 고정된다.
- **검증**: 케플러 문제에서 이심률 벡터(Runge-Lenz 벡터)도 보존됨 — 이 "숨겨진 대칭"은 $1/r$ 퍼텐셜의 특별한 성질이다.
- **반증 시도**: 만약 중심력 문제에서 각운동량이 보존되지 않는 현상을 관측하면, 퍼텐셜에 각도 의존성이 있거나 비보존력이 작용하는 것이다.
- **양자적 대응**: 고전적 보존량 $L_z$는 양자역학에서 $\hat{L}_z$ 연산자로 대응되며, 측정 시 $m\hbar$ 형태의 이산 값을 가진다. 이 예측이 원자 스펙트럼의 자기 분열(Zeeman effect)로 확인된다.

---

## 🤔 다음 질문

1. "순환 좌표의 켤레 운동량이 보존된다"는 명제와 뇌터 정리는 정확히 어떤 관계인가? 뇌터 정리가 더 일반적인가? (→ ch3)
2. 모든 보존량이 순환 좌표에서 오는가? 에너지 보존은 어떤 "순환" 조건에서 오는가?
3. 여러 보존량이 존재할 때 계가 적분 가능(integrable)해지는 조건은 무엇인가? (→ ch4 해밀턴 역학)
4. 구속이 있을 때도 순환 좌표와 켤레 운동량 보존이 성립하는가? (→ 05)

---

```
🧩 Principle  — $\partial L/\partial q_k = 0$이면 켤레 운동량 $p_k = \partial L/\partial \dot q_k$가 보존된다. 이는 라그랑지안의 $q_k$ 방향 대칭의 직접적 결과다.
🔬 Boundary   — 비보존력, 이산 대칭, 양자 이상현상에서 고전적 보존이 깨질 수 있다. 좌표 선택에 따라 순환 여부가 바뀐다.
🪜 Emergence  — 순환 좌표 → 차원 감소 → 적분 가능성. 이 연결이 뇌터 정리, 해밀턴-야코비 이론, 게이지 장론의 출발점이다.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 3차원 자유 입자($V=0$)를 구면좌표 $(r, \theta, \phi)$로 기술하라. (a) 라그랑지안을 구하라. (b) 순환 좌표를 모두 찾아라. (c) 각 순환 좌표에 대한 보존량을 구하고 물리적 의미를 설명하라.

**해설**:

(a) 구면좌표에서의 운동에너지:
$$T = \frac{1}{2}m(\dot{r}^2 + r^2\dot\theta^2 + r^2\sin^2\theta\,\dot\phi^2), \quad V = 0.$$
$$L = \frac{1}{2}m(\dot{r}^2 + r^2\dot\theta^2 + r^2\sin^2\theta\,\dot\phi^2).$$

(b) $\partial L/\partial r \neq 0$ (순환 아님), $\partial L/\partial \theta \neq 0$ (순환 아님), $\partial L/\partial \phi = 0$ (**순환**).

$r$과 $\theta$는 순환이 아니다 — $T$에 $r$과 $\theta$가 명시적으로 나타나기 때문이다.

(c) 순환 좌표 $\phi$에 대한 켤레 운동량:
$$p_\phi = \frac{\partial L}{\partial\dot\phi} = mr^2\sin^2\theta\,\dot\phi = L_z$$

이는 $z$축에 대한 각운동량 성분이다. $V=0$이므로 $L_z$ 보존은 자명하지만, 구면좌표에서 $\phi$ 방향 대칭으로 명시적으로 보인다.

$r$, $\theta$ 방정식이 비선형이므로 이 계는 일반적으로 카오스가 없지만(에너지와 $L_z$, $L^2$ 보존으로 3D → 2D 궤도로 환원), 구면 대칭의 완전한 활용을 위해서는 $L^2$ 보존도 필요하다.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 균일한 자기장 $\vec{B} = B\hat{z}$ 속에 하전 입자($q$, $m$)가 있다. 벡터 퍼텐셜 $\vec{A} = \frac{B}{2}(-y, x, 0)$ (대칭 게이지). (a) 라그랑지안을 구하라. (b) 순환 좌표를 찾아라. (c) 보존되는 켤레 운동량을 구하고 해석하라.

**해설**:

(a) $\vec{A} = \frac{B}{2}(-y, x, 0)$이므로:

$$L = \frac{1}{2}m(\dot{x}^2+\dot{y}^2+\dot{z}^2) + q\dot{\vec{r}}\cdot\vec{A}$$
$$= \frac{1}{2}m(\dot{x}^2+\dot{y}^2+\dot{z}^2) + \frac{qB}{2}(-y\dot{x}+x\dot{y}).$$

(b) $z$ 좌표에 대해: $\frac{\partial L}{\partial z} = 0$ → $z$는 순환 좌표.
$x$, $y$는 $L$에 명시적으로 등장하므로 순환이 아니다.

(c) 보존량:
$$p_z = \frac{\partial L}{\partial\dot{z}} = m\dot{z} = \text{const.}$$

이는 $z$ 방향 선운동량 보존이다(자기력은 $z$ 방향 힘을 주지 않음).

원통좌표 $(r, \phi, z)$에서 $\frac{\partial L}{\partial\phi} = 0$ → $p_\phi = mr^2\dot\phi + \frac{qB}{2}r^2 = \text{const.}$

이 켤레 운동량은 기계적 각운동량 $L_z = mr^2\dot\phi$에 벡터 퍼텐셜 기여가 더해진 "정준 각운동량"이다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: 다음 주장을 평가하라: "대칭이 있으면 반드시 순환 좌표가 존재하므로, 임의의 보존량은 항상 적절한 좌표 선택을 통해 순환 좌표로 표현될 수 있다."

**해설**:

**부분적으로 옳다**: 연속 대칭군에 의한 보존량(뇌터 전류)이 존재하면, 이론적으로 그 대칭 방향을 좌표 축으로 잡으면 해당 좌표가 순환이 된다. 예: 회전 대칭 → 구면좌표에서 $\phi$ 순환.

**틀린 부분 1 — 숨겨진 대칭(hidden symmetry)**: 케플러 문제의 Runge-Lenz 벡터는 보존되지만, 이에 대응하는 명시적인 순환 좌표를 3차원 유클리드 공간에서 자연스럽게 찾기 어렵다. 이 대칭은 4차원 구의 등거리변환 군($SO(4)$)이므로, 표준 3D 좌표계에서 순환 좌표로 직접 표현되지 않는다.

**틀린 부분 2 — 카오스 계**: 카오스계에도 에너지 보존이 있지만, 나머지 보존량이 없어 완전 적분 가능하지 않다. 이 경우 모든 보존량을 순환 좌표로 만드는 정준 변환이 존재하지 않을 수 있다.

**틀린 부분 3 — 이산 대칭**: 결정의 이산 병진 대칭은 연속 보존량을 주지 않으므로, 순환 좌표 논의가 적용되지 않는다.

**결론**: 이 주장은 연속 대칭이 있는 계에서 제한적으로 성립하나, "반드시"와 "항상"이라는 표현은 과장이다. 뇌터 정리가 더 정확한 진술을 제공한다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 중심력 문제: 각운동량 보존 수치 확인

```python
"""
2D 중심력 문제 (역제곱 법칙)를 수치 적분하고
각운동량 Lz = m*r^2*thetadot의 보존을 확인한다.
r에 대한 유효 퍼텐셜도 그린다.
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
from sympy import *

# SymPy로 EL 방정식 유도
print("=== SymPy: 중심력 문제 EL 방정식 유도 ===")
t_s = symbols('t', real=True, positive=True)
m_s, G_s, M_s = symbols('m G M', positive=True)
r = Function('r')(t_s)
theta_f = Function('theta')(t_s)
rdot = diff(r, t_s)
thdot = diff(theta_f, t_s)

L_sym = Rational(1,2)*m_s*(rdot**2 + r**2*thdot**2) + G_s*M_s*m_s/r

# r 방정식
EL_r = diff(diff(L_sym, rdot), t_s) - diff(L_sym, r)
print("EL(r):", simplify(EL_r), "= 0")

# theta 방정식
p_theta = diff(L_sym, thdot)
EL_theta = diff(p_theta, t_s) - diff(L_sym, theta_f)
print("EL(θ):", simplify(EL_theta), "= 0  → θ는 순환 좌표!")
print("켤레 운동량 p_θ =", p_theta)

# 수치 적분
print("\n=== 수치 적분: 케플러 궤도 ===")
G_n = 6.674e-11   # [N m^2/kg^2]
M_n = 1.989e30    # 태양 질량 [kg]
m_n = 1.0         # 테스트 질량

# 초기 조건 (지구 근사)
r0    = 1.496e11  # 1 AU [m]
v0    = 2.98e4    # 지구 공전 속도 [m/s]
theta0 = 0.0
# 원형 궤도에서 thetadot = v0/r0
thetadot0 = v0 / r0
rdot0 = 0.0       # 원형 궤도에서 r 변화 없음

def kepler_ode(t, y):
    r_v, rdot_v, theta_v, thetadot_v = y
    rddot = r_v * thetadot_v**2 - G_n * M_n / r_v**2
    # p_theta = m*r^2*thetadot = const → thetadot = L_z / (m*r^2)
    Lz = m_n * r0**2 * thetadot0  # 보존량
    thetadot_new = Lz / (m_n * r_v**2)
    thetaddot = -2 * rdot_v * thetadot_v / r_v
    return [rdot_v, rddot, thetadot_v, thetaddot]

T_orbit = 2 * np.pi * r0 / v0   # 공전 주기 근사
y0 = [r0, rdot0, theta0, thetadot0]
sol = solve_ivp(kepler_ode, [0, 2*T_orbit], y0,
                t_eval=np.linspace(0, 2*T_orbit, 5000),
                method='DOP853', rtol=1e-12, atol=1e-15)

r_sol = sol.y[0]
theta_sol = sol.y[2]
Lz_sol = m_n * r_sol**2 * sol.y[3]  # 각운동량

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle('케플러 궤도: 각운동량(순환 좌표 $\\theta$의 켤레 운동량) 보존', fontsize=13)

# 궤도 그림
x_sol = r_sol * np.cos(theta_sol)
y_sol = r_sol * np.sin(theta_sol)
axes[0].plot(x_sol/1e11, y_sol/1e11, 'b-', lw=1.5)
axes[0].plot(0, 0, 'yo', markersize=15, label='태양')
axes[0].plot(x_sol[0]/1e11, y_sol[0]/1e11, 'go', markersize=8, label='시작')
axes[0].set_xlabel('x [AU]')
axes[0].set_ylabel('y [AU]')
axes[0].set_title('케플러 궤도')
axes[0].legend()
axes[0].set_aspect('equal')
axes[0].grid(True, alpha=0.3)

# 각운동량 보존
axes[1].plot(sol.t / T_orbit, Lz_sol / Lz_sol[0], 'r-', lw=2)
axes[1].axhline(1.0, color='k', ls='--', label='$L_z/L_{z,0} = 1$')
axes[1].set_xlabel('시간 [공전 주기]')
axes[1].set_ylabel('$L_z / L_{z,0}$')
axes[1].set_title('각운동량 보존 확인')
axes[1].legend()
axes[1].set_ylim([0.9999, 1.0001])
axes[1].grid(True, alpha=0.3)

# 유효 퍼텐셜
Lz0 = m_n * r0**2 * thetadot0
r_arr = np.linspace(0.5*r0, 2.5*r0, 200)
V_grav = -G_n * M_n * m_n / r_arr
V_cent = Lz0**2 / (2 * m_n * r_arr**2)
V_eff = V_grav + V_cent
E_tot = -G_n * M_n * m_n / (2*r0)  # 원형 궤도 에너지

axes[2].plot(r_arr/r0, V_grav/abs(E_tot), 'b--', label='중력 퍼텐셜 V(r)', lw=2)
axes[2].plot(r_arr/r0, V_cent/abs(E_tot), 'r--', label='원심력 퍼텐셜', lw=2)
axes[2].plot(r_arr/r0, V_eff/abs(E_tot), 'k-', label='유효 퍼텐셜 $V_{\\rm eff}$', lw=2.5)
axes[2].axhline(E_tot/abs(E_tot), color='g', ls=':', label='전체 에너지 E')
axes[2].axvline(1.0, color='purple', ls=':', label='$r = r_0$')
axes[2].set_xlabel('$r / r_0$')
axes[2].set_ylabel('에너지 / |E|')
axes[2].set_title('유효 퍼텐셜 (순환 좌표 $\\theta$ 적분 후)')
axes[2].set_ylim([-3, 3])
axes[2].legend(fontsize=8)
axes[2].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('cyclic_coords_kepler.png', dpi=150, bbox_inches='tight')
plt.show()

Lz_drift = (Lz_sol.max() - Lz_sol.min()) / abs(Lz_sol.mean())
print(f"각운동량 보존 정도 (상대 오차): {Lz_drift:.2e}")
print(f"Lz0 = {Lz_sol[0]:.6e} kg·m²/s")
```

### 실험 2 — SymPy로 다양한 계에서 순환 좌표 자동 탐색

```python
"""
여러 계의 라그랑지안에서 순환 좌표를 자동으로 찾고
대응하는 보존량을 출력한다.
"""
from sympy import *

t_s = symbols('t', real=True)

def find_cyclic(L_expr, coords, t_s, names):
    """
    L_expr에서 순환 좌표를 찾고 켤레 운동량을 반환한다.
    """
    cyclic = []
    for q, name in zip(coords, names):
        dLdq = diff(L_expr, q)
        if dLdq == 0:
            p_q = diff(L_expr, diff(q, t_s))
            cyclic.append((name, p_q))
            print(f"  순환 좌표: {name}, p = {simplify(p_q)} = const")
        else:
            print(f"  비순환:   {name}, ∂L/∂q = {simplify(dLdq)} ≠ 0")
    return cyclic

# 계 1: 2D 중심력
print("=== 2D 중심력 문제 ===")
m_s, k_s = symbols('m k', positive=True)
r_f  = Function('r')(t_s)
th_f = Function('theta')(t_s)
L1 = Rational(1,2)*m_s*(diff(r_f,t_s)**2 + r_f**2*diff(th_f,t_s)**2) - k_s/r_f
find_cyclic(L1, [r_f, th_f], t_s, ['r', 'θ'])

# 계 2: 이체 문제 (질량 중심 좌표)
print("\n=== 이체 문제 (질량 중심 + 상대 좌표) ===")
M_s, mu_s = symbols('M mu', positive=True)
R_f = Function('R')(t_s)  # 질량 중심
r_rel = Function('r_rel')(t_s)  # 상대 좌표 (크기)
th_rel = Function('theta_rel')(t_s)
L2 = (Rational(1,2)*M_s*diff(R_f,t_s)**2
      + Rational(1,2)*mu_s*(diff(r_rel,t_s)**2 + r_rel**2*diff(th_rel,t_s)**2)
      - k_s/r_rel)
find_cyclic(L2, [R_f, r_rel, th_rel], t_s, ['R', 'r_rel', 'θ_rel'])

# 계 3: 수직 자유도 + 중력 (원통 대칭)
print("\n=== 원통 대칭 계 (r, φ, z) ===")
r_c = Function('r')(t_s)
phi_c = Function('phi')(t_s)
z_c = Function('z')(t_s)
L3 = (Rational(1,2)*m_s*(diff(r_c,t_s)**2 + r_c**2*diff(phi_c,t_s)**2 + diff(z_c,t_s)**2)
      - m_s * symbols('g', positive=True) * z_c)
find_cyclic(L3, [r_c, phi_c, z_c], t_s, ['r', 'φ', 'z'])
```

### 실험 3 — 유효 퍼텐셜과 궤도 안정성

```python
"""
중심력 V(r) = -k/r^n에 대해 유효 퍼텐셜을 그리고
원형 궤도의 안정성을 분석한다.
"""
import numpy as np
import matplotlib.pyplot as plt

# 유효 퍼텐셜
def V_eff(r, k, L, m, n):
    return -k / r**n + L**2 / (2 * m * r**2)

r_arr = np.linspace(0.3, 3.0, 500)
k_val, L_val, m_val = 1.0, 1.0, 1.0

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
powers = [1, 2, 3]
labels = ['중력/쿨롱 $V \\propto -1/r$',
          '조화 진동자 $V \\propto -1/r^2$',
          '$V \\propto -1/r^3$ (불안정)']
colors = ['blue', 'red', 'green']

for ax, n, lbl, col in zip(axes, powers, labels, colors):
    V = V_eff(r_arr, k_val, L_val, m_val, n)
    V_clamp = np.clip(V, -5, 5)
    ax.plot(r_arr, V_clamp, color=col, lw=2.5, label=lbl)

    # 최솟값 (원형 궤도 반지름) 찾기
    min_idx = np.argmin(V_clamp[10:]) + 10
    if V[min_idx] < 4.9:
        ax.plot(r_arr[min_idx], V[min_idx], 'ko', markersize=10, label=f'원형궤도 r={r_arr[min_idx]:.2f}')

    ax.axhline(0, color='k', ls='--', lw=0.8, alpha=0.5)
    ax.set_xlabel('r [임의 단위]')
    ax.set_ylabel('$V_{\\rm eff}(r)$')
    ax.set_title(lbl, fontsize=11)
    ax.set_ylim([-5, 5])
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

    # 안정성 분석
    d2V = np.gradient(np.gradient(V_clamp, r_arr), r_arr)
    stab = d2V[min_idx]
    stability = "안정" if stab > 0 else "불안정"
    print(f"n={n}: 원형궤도 r≈{r_arr[min_idx]:.2f}, d²V/dr²≈{stab:.3f} → {stability}")

plt.suptitle('중심력의 유효 퍼텐셜과 원형 궤도 안정성\n(각운동량 보존 → 1D 문제로 환원)', fontsize=13)
plt.tight_layout()
plt.savefig('effective_potential_stability.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

<div align="center">

[◀ 이전: 최소작용에서 라그랑주로](./03-least-action-to-lagrange.md) · [🏠 README](../README.md) · [다음: 라그랑주 승수와 구속력 ▶](./05-lagrange-multipliers.md)

</div>
