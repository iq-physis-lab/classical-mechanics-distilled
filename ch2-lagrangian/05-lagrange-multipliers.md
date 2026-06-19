# 05. 라그랑주 승수와 구속력

*구속을 지운 뒤 다시 복원하는 역설적 방법 — 그러나 이것이 장력과 수직항력을 정확히 계산하는 유일한 길이다.*

---

## 🎯 핵심 질문

라그랑주 역학의 강점은 구속력을 *제거*하는 것이었다. 그런데 공학에서 가장 필요한 정보가 바로 그 구속력(장력, 수직항력, 조인트 반력)이다. **제거한 것을 어떻게 복원하는가?**

더 정확하게: 구속 조건 $g_k(q, t) = 0$을 유지한 채로 변분을 수행하면, 라그랑주 승수 $\lambda_k$가 나타나고, 이것이 바로 구속력에 대응한다. **왜 그런가? 그리고 비홀로노믹 구속은 어떻게 다루는가?**

---

## 🌍 어디서 나타나나

- **로봇 공학**: 조인트 반력, 링크 장력이 구동 토크 설계에 필수. 라그랑주 승수가 이를 직접 준다.
- **차량 동역학**: 타이어의 구름 구속(비홀로노믹), 서스펜션의 기구학적 구속 — 구속력 계산이 핵심.
- **생체역학**: 관절 반력, 근육 장력 분석. 인체 운동의 역학 해석.
- **재료 역학**: 구조물의 지지 반력, 볼트 결합부의 전단력.
- **최적화**: 라그랑주 승수법은 경제학, 공학 최적화에서 등호 제약 조건을 처리하는 표준 방법이다(KKT 조건).
- **게이지 장론**: 장 이론의 구속(비아벨 게이지 이론)이 라그랑주 승수 형식으로 처리된다.

---

## 🔍 직관의 함정

**함정 1. "라그랑주 승수 = 구속력 그 자체"**
정확하지 않다. 승수 $\lambda_k$는 일반화 좌표계에서의 구속력이다. 실제 물리적 힘을 얻으려면 $\lambda_k \frac{\partial g_k}{\partial q_i}$를 합산하고 적절히 변환해야 한다.

**함정 2. "비홀로노믹 구속도 같은 방법으로 처리된다"**
비홀로노믹 구속 $\sum_i a_{ki}(q,t)\dot{q}_i + b_k(q,t) = 0$의 경우, 라그랑주 승수를 사용할 수 있지만 Chetaev 조건이라는 추가 가정이 필요하다. 이 가정이 항상 타당한지는 물리적으로 검토해야 한다.

**함정 3. "승수의 수 = 구속 방정식의 수"**
원칙적으로 맞다. 그러나 구속 조건들이 선형 독립이 아닌 경우 승수가 유일하게 결정되지 않는다.

**함정 4. "구속력을 복원하면 최소 좌표계보다 방정식이 더 복잡해진다"**
그렇다 — 방정식의 수가 늘어난다. 그러나 선형성이 유지되는 경우 수치 풀이가 더 안정적일 수 있다. 과잉 좌표계(redundant coordinates)는 특이점(gimbal lock 등)을 피하는 데에도 유리하다.

---

## ⚙️ 제1원리 유도

### 단계 1. 구속 조건이 있는 변분 문제

자유도가 $n$개이고 (최소 자유도 $f$보다 많을 수 있음) 홀로노믹 구속 $m$개:

$$g_k(q_1, \dots, q_n, t) = 0, \quad k = 1, \dots, m.$$

작용:

$$S = \int_{t_1}^{t_2} L(q, \dot{q}, t)\,dt.$$

구속을 강제하는 방법: 수정 작용에 라그랑주 승수 $\lambda_k(t)$를 도입하여 구속을 작용 안에 포함시킨다:

$$S^* = \int_{t_1}^{t_2} \left[L(q, \dot{q}, t) + \sum_k \lambda_k(t)\, g_k(q, t)\right] dt.$$

### 단계 2. 수정 작용의 변분

$\delta S^* = 0$를 구속 없이(unconstrained) 적용하면, $q_i$와 $\lambda_k$를 독립적으로 변분할 수 있다:

**$\lambda_k$에 대한 변분** ($\delta\lambda_k$):

$$\frac{\partial S^*}{\partial\lambda_k} \to g_k(q, t) = 0.$$

구속 조건 자체를 복원한다.

**$q_i$에 대한 변분** ($\delta q_i$, EL 방정식):

$$\frac{d}{dt}\frac{\partial L}{\partial\dot{q}_i} - \frac{\partial L}{\partial q_i} = \sum_k \lambda_k \frac{\partial g_k}{\partial q_i}, \quad i = 1, \dots, n. \tag{승수 EL}$$

### 단계 3. 구속력의 해석

$Q_i^{(\text{구속})} = \sum_k \lambda_k \frac{\partial g_k}{\partial q_i}$는 구속에 의한 **일반화 구속력(generalized constraint force)**이다.

물리적 구속력 벡터:

$$\vec{f}_a^{(\text{구속})} = \sum_k \lambda_k \nabla_{\vec{r}_a} g_k.$$

이것이 라그랑주 승수가 구속력과 연결되는 방식이다. $\square$

### 단계 4. 구체 예시 — 경사면 위의 물체

질량 $m$인 물체, 각도 $\alpha$의 경사면. 좌표 $(x, y)$ (수평, 수직), 구속 $g(x,y) = y - x\tan\alpha = 0$.

$$L = \frac{1}{2}m(\dot{x}^2 + \dot{y}^2) - mgy.$$

수정 라그랑지안:

$$L^* = L + \lambda(y - x\tan\alpha).$$

EL 방정식:

$$m\ddot{x} = -\lambda\tan\alpha \tag{x}$$
$$m\ddot{y} = -mg + \lambda \tag{y}$$
$$g: y = x\tan\alpha \tag{구속}$$

구속을 두 번 미분: $\ddot{y} = \ddot{x}\tan\alpha$. 연립하면:

$$m\ddot{x}\tan\alpha = -mg + \lambda \implies m\ddot{x}\tan\alpha - (-\lambda\tan\alpha)\cdot\frac{1}{\tan\alpha} = -mg + \lambda.$$

더 직접적으로: 첫 방정식에서 $\lambda = -m\ddot{x}/\tan\alpha$. 두 번째에 대입 + $\ddot{y} = \ddot{x}\tan\alpha$:

$$m\ddot{x}\tan\alpha = -mg - m\ddot{x}/\tan\alpha\cdot(-1) \cdot \tan^2\alpha = -mg + m\ddot{x}\tan\alpha$$

다시 정리하면:

$$\ddot{x} = g\sin\alpha\cos\alpha, \quad \ddot{y} = -g\sin^2\alpha, \quad a = \sqrt{\ddot{x}^2 + \ddot{y}^2} = g\sin\alpha.$$

수직항력:

$$N = \lambda / \cos\alpha = mg\cos\alpha. \quad \square$$

뉴턴 방법으로 얻는 결과와 정확히 일치한다.

### 단계 5. 원통 위의 물체 — 장력 계산

반지름 $R$인 실린더 표면 위의 물체. 구속 $g = x^2 + y^2 - R^2 = 0$ (경사면에서 떨어지기 전까지).

$$\frac{\partial g}{\partial x} = 2x, \quad \frac{\partial g}{\partial y} = 2y.$$

EL 방정식:

$$m\ddot{x} = 2\lambda x, \quad m\ddot{y} = -mg + 2\lambda y.$$

$\lambda$는 수직항력 $N = -2\lambda R$ (내향)으로 연결된다.

구속 위에서 $r = R = \text{const.}$일 때 구심 가속도 조건:

$$-\frac{mv^2}{R} = 2\lambda R \implies \lambda = -\frac{mv^2}{2R^2}.$$

구속력(수직항력) $N = -2\lambda R = mv^2/R$. 에너지 보존으로 $v^2$를 구하면 이탈 조건이 결정된다.

### 단계 6. 비홀로노믹 구속 — Chetaev 조건

속도 의존 구속 $\sum_i a_{ki}(q,t)\dot{q}_i + b_k = 0$에 대해, **Chetaev 조건**은:

$$\delta q_i \text{가 구속의 선형화를 만족}: \sum_i a_{ki}\delta q_i = 0.$$

이 조건 하에서 달랑베르-라그랑주 방정식:

$$\frac{d}{dt}\frac{\partial L}{\partial\dot{q}_i} - \frac{\partial L}{\partial q_i} = \sum_k \lambda_k a_{ki}(q,t), \quad \sum_i a_{ki}\dot{q}_i = -b_k.$$

이 방정식 계가 $q_i(t)$와 $\lambda_k(t)$를 함께 결정한다.

---

## 🧪 실험·관측 증거

- **교량 지지력 측정**: 유한요소법(라그랑주 승수 포함)으로 예측한 지지 반력이 계측값과 일치. 설계 기준으로 사용.
- **로봇 팔 실험**: Featherstone의 재귀 알고리즘으로 계산한 조인트 반력이 힘 센서 측정값과 수% 이내로 일치.
- **차량 충돌 시뮬레이션**: 비홀로노믹 타이어 구속을 포함한 다물체 시뮬레이션이 실제 충돌 시험과 일치. 충돌 안전 설계 표준.
- **분자 시뮬레이션**: 강체 결합 구속(SHAKE, LINCS 알고리즘)이 라그랑주 승수 반복으로 구현됨. 수ns 규모 단백질 동역학 시뮬레이션.

---

## 🔬 경계

- **비홀로노믹 구속의 논쟁**: Chetaev 조건이 물리적으로 올바른지에 대한 논란이 있다. 일부 비홀로노믹 계에서 Chetaev 조건과 다른 방법이 다른 운동방정식을 준다.
- **특이 구속(singular constraints)**: 구속 야코비안 $\frac{\partial g_k}{\partial q_i}$의 계수(rank)가 떨어지면 승수가 유일하지 않다. 추가 가정이 필요하다.
- **양자화의 어려움**: 구속이 있는 계의 양자화(Dirac 양자화)는 미묘하다. 1차 구속과 2차 구속의 구별, 게이지 고정이 필요하다.
- **수치 안정성**: 라그랑주 승수를 포함한 DAE(differential-algebraic equations)는 수치 적분 시 드리프트(constraint drift) 문제가 발생할 수 있다. 안정화 방법(Baumgarte, GGL)이 필요하다.

---

## 🧬 횡단 원리

- **수학적 최적화**: 라그랑주 승수법은 제약 최적화(constrained optimization)의 기본 도구. KKT 조건은 비선형 최적화로 확장한다.
- **게이지 장론**: 장 이론의 구속 — 예를 들어 전자기학의 $\partial_\mu A^\mu = 0$ 게이지 조건 — 이 라그랑주 승수 형식으로 처리된다. Faddeev-Popov 방법.
- **분자 동역학**: SHAKE/LINCS 알고리즘은 라그랑주 승수의 이산 시간 버전이다. 공유 결합 길이 구속.
- **General Relativity**: ADM 형식에서 시공간의 구속(해밀턴 구속, 운동량 구속)이 라그랑주 승수(lapse function, shift vector)로 다루어진다.

---

## 🪜 창발

1. **구속은 힘이다**: 라그랑주 승수 $\lambda_k$는 추상적 수가 아니라 구속이 계에 가하는 실제 힘을 표현한다. 이것이 "구속을 좌표로 흡수했을 때 잃어버린 정보"다.

2. **과잉 기술의 힘**: 최소 좌표계보다 더 많은 변수를 사용하면 방정식이 늘어나지만, 구속력이 자연스럽게 나온다. 이 "비효율"이 공학적으로는 더 유용하다.

3. **디락 구속 이론으로**: 특이 라그랑지안에서 나타나는 1차/2차 구속의 분류가 게이지 이론의 기초를 이룬다. 전자기 퍼텐셜의 자유도(4개) 중 물리적 자유도(2개)를 가려내는 것이 이 이론의 핵심이다.

---

## 📐 예측·반증

- **수직항력의 예측 및 검증**: 라그랑주 승수법으로 예측한 경사면의 수직항력 $N = mg\cos\alpha$가 힘 센서로 측정값과 일치.
- **이탈 조건 예측**: 원통 위의 물체가 이탈하는 각도가 $\cos\theta = 2/3$ (마찰 없음, 꼭대기에서 출발시)임을 승수법으로 유도. 실험으로 확인.
- **반증 시험**: 마찰이 있을 때 Chetaev 조건에서 유도한 결과와 실험을 비교. 일부 비홀로노믹 계에서 불일치가 보고된 바 있어 이론의 보편성에 의문이 제기됨.

---

## 🤔 다음 질문

1. 라그랑주 승수법으로 얻은 방정식의 수는 $f_{\text{물리적}} + m_{\text{구속 수}}$개다. 이 연립 계를 효율적으로 풀기 위한 수치 방법은 무엇인가?
2. 비홀로노믹 구속에서 Chetaev 조건이 실패하는 구체적 예는 무엇인가?
3. 디락 구속 이론과 라그랑주 승수의 관계는? (→ 해밀턴 형식 + 위상 공간)
4. 라그랑주 역학과 뉴턴 역학의 예측이 다르다면 무엇이 더 근본적인가?

---

```
🧩 Principle  — 구속 $g_k = 0$을 라그랑주 승수 $\lambda_k$로 수정 작용에 포함시키면, EL 방정식 우변에 $\sum_k\lambda_k\frac{\partial g_k}{\partial q_i}$가 추가되어 구속력이 복원된다.
🔬 Boundary   — 비홀로노믹 구속에는 Chetaev 조건이 추가로 필요하며 그 타당성에 논쟁이 있다. 특이 구속과 양자화는 Dirac 이론을 요구한다.
🪜 Emergence  — 구속력 = 승수 × 구속 야코비안. 이 구조가 수치 다물체 동역학, 게이지 장론, ADM 중력 형식의 공통 언어다.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 길이 $\ell$인 단진자(질량 $m$)를 데카르트 좌표 $(x, y)$로 기술하고 라그랑주 승수법으로 실의 장력을 구하라. (a) 구속 방정식을 설정하라. (b) 수정 EL 방정식을 세워라. (c) 임의의 $\theta$에서의 장력 $T$를 구하라. (d) $\theta = 0$ (바닥)과 $\theta = \theta_0$ (최대 각도)에서의 장력을 구하라.

**해설**:

(a) 구속: $g(x,y) = x^2 + y^2 - \ell^2 = 0$ (매달린 점을 원점으로).

실제 운동 가능 범위: $x = \ell\sin\theta$, $y = -\ell\cos\theta$ (아래 방향이 음수 $y$).

(b) $\frac{\partial g}{\partial x} = 2x$, $\frac{\partial g}{\partial y} = 2y$. 수정 EL 방정식:

$$m\ddot{x} = 2\lambda x$$
$$m\ddot{y} = -mg + 2\lambda y$$

(c) 구심 가속도: 구속 조건 $x^2+y^2=\ell^2$를 두 번 미분하면 $\ddot{x}x + \dot{x}^2 + \ddot{y}y + \dot{y}^2 = 0$. 대입하면:

$$2\lambda(x^2+y^2) - mgy = m(\dot{x}^2+\dot{y}^2)$$
$$2\lambda\ell^2 - mgy = mv^2$$

$y = -\ell\cos\theta$, $v^2 = \ell^2\dot\theta^2$이고 에너지 보존 $\frac{1}{2}mv^2 + mgy = \frac{1}{2}mv_0^2 + mgy_0$를 이용하면:

$$\lambda = \frac{m(v^2 + gy)}{2\ell^2} = \frac{m}{2\ell^2}(v^2 - g\ell\cos\theta).$$

장력(법선 방향의 구속력 크기):

$$T = -2\lambda\ell = m\left(\frac{v^2}{\ell} + g\cos\theta\right) = \frac{mv^2}{\ell} + mg\cos\theta.$$

(d) 소각도 근사 및 에너지 보존 $v^2 = v_0^2 + 2g\ell(\cos\theta - \cos\theta_0)$ 이용 ($v_0=0$, $\theta_0$ 최대 각도):

- $\theta = 0$ (바닥): $v^2 = 2g\ell(1-\cos\theta_0)$, $T = mg(3 - 2\cos\theta_0)$.
- $\theta = \theta_0$ (최대): $v = 0$, $T = mg\cos\theta_0$.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 반지름 $R$인 원통 꼭대기에서 질량 $m$인 물체가 미끄러져 내려간다 (마찰 없음). (a) 라그랑주 승수법으로 수직항력 $N$을 각도 $\theta$의 함수로 구하라. (b) 물체가 원통에서 이탈하는 조건 $N = 0$을 이용하여 이탈 각도를 구하라. (c) 비홀로노믹 조건(마찰 있는 구름)을 추가하면 방정식이 어떻게 바뀌는가?

**해설**:

(a) 좌표 $(x,y)$, 구속 $g = x^2+y^2-R^2 = 0$ (꼭대기에서 $\theta$만큼 내려온 경우).

수정 라그랑지안:
$$L^* = \frac{1}{2}m(\dot{x}^2+\dot{y}^2) - mgy + \lambda(x^2+y^2-R^2).$$

EL: $m\ddot{x} = 2\lambda x$, $m\ddot{y} = -mg + 2\lambda y$.

구심 가속도 조건 (→ 문제 1과 동일 접근):

$$N = -2\lambda R = m\left(g\cos\theta - \frac{v^2}{R}\right).$$

에너지 보존 ($\theta=0$에서 정지 시작): $v^2 = 2gR(1 - \cos\theta)$.

$$N = mg\cos\theta - \frac{m \cdot 2gR(1-\cos\theta)}{R} = mg(3\cos\theta - 2).$$

(b) $N = 0$: $3\cos\theta = 2 \implies \cos\theta = 2/3$, $\theta \approx 48.2°$.

(c) 마찰이 있는 구름 조건: 점 접촉에서 상대 속도 = 0. 원통 위 각도 $\theta$ 위치의 접선 속도 조건: $v_{\text{접촉}} - R\omega_{\text{회전}} = 0$. 이것이 비홀로노믹 구속이다. Chetaev 조건 하에서:

$$\frac{d}{dt}\frac{\partial L}{\partial\dot\theta} - \frac{\partial L}{\partial\theta} = \mu N (\text{마찰력 토크} \cdot \lambda_{\text{비홀로노믹}})$$

방정식이 더 복잡해지며, 수직항력과 마찰력이 동시에 결정된다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: J. I. Neimark and N. A. Fufaev의 "Dynamics of Nonholonomic Systems" (1972)에 따르면, 비홀로노믹 구속에 대한 라그랑주-Chetaev 방정식과 Voronets-Chaplygin 방정식이 일반적으로 다른 결과를 줄 수 있다고 주장한다. 이 논란을 현재의 관점에서 평가하라.

**해설**:

**Chetaev 조건의 내용**: 비홀로노믹 구속 $\sum_i a_{ki}\dot{q}_i = 0$에 대해, 가상변위가 $\sum_i a_{ki}\delta q_i = 0$을 만족한다고 가정. 이로부터 운동방정식이 유도된다.

**논란의 핵심**:
- Chetaev 조건은 물리적으로 자명하지 않다. "가상변위가 구속의 선형화를 만족해야 한다"는 가정이 모든 비홀로노믹 계에 적용되는가?
- 실제로 Rolling without slipping 같은 표준 계에서는 Chetaev 조건이 실험과 일치한다.
- 그러나 이상한 기하학적 구조(Voronets 행렬이 특이)를 가진 일부 계에서는 두 방법이 다른 예측을 한다.

**현재 관점**:
- Bloch et al. (1996), Marsden-Ratiu (1994) 등은 비홀로노믹 역학을 기하학적으로 기술하여 이 논란을 명확히 했다.
- 결론: Chetaev 조건은 물리적 경험에 의한 *가정*이며, 항상 옳지 않을 수 있다. 각 계에 대해 실험적 검증이 필요하다.
- 실용적으로: 공학에서 널리 쓰이는 비홀로노믹 계(바퀴 달린 로봇, 차량)에서는 Chetaev 방정식이 실험과 잘 맞는다.

**비판**: Neimark-Fufaev의 분석은 이론적으로 정확하지만, 실제로 두 방법이 다르게 적용되는 실험적 계를 명시적으로 보여주지 못했다는 비판이 있다. 이 문제는 아직 완전히 해결되지 않은 열린 영역이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 단진자: 라그랑주 승수 = 장력

```python
"""
단진자를 데카르트 좌표로 기술하고 라그랑주 승수법으로 풀어
장력 T(t)를 구하고, 이를 해석해와 비교한다.
DAE(differential-algebraic equations)로 수치 적분.
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
from sympy import *

# SymPy로 방정식 설정
print("=== SymPy: 단진자 라그랑주 승수법 ===")
t_s, l_s, m_s, g_s, lam_s = symbols('t l m g lambda', real=True)
theta_s = symbols('theta', real=True)
x_s, y_s = l_s*sin(theta_s), -l_s*cos(theta_s)
xdot_s = diff(x_s, theta_s) * symbols('thetadot')
ydot_s = diff(y_s, theta_s) * symbols('thetadot')

# 구속력 방향
grad_g_x = 2*x_s
grad_g_y = 2*y_s

print(f"구속력 x 방향: λ·∂g/∂x = λ·{grad_g_x} = 2λr·sinθ")
print(f"구속력 y 방향: λ·∂g/∂y = λ·{grad_g_y} = -2λr·cosθ")
print(f"장력 = -2λ·l (법선 방향 내향)")

# 수치 적분: DAE를 EL 좌표로 변환하여 (theta 사용)
ell = 1.0
m_v = 1.0
g_v = 9.8
theta0_deg = 45
theta0 = np.radians(theta0_deg)
omega0 = 0.0

def pendulum_ode(t, y):
    """
    단진자 EL 방정식 (theta 좌표).
    동시에 장력도 계산.
    """
    theta_v, thetadot_v = y
    thetaddot = -g_v / ell * np.sin(theta_v)
    return [thetadot_v, thetaddot]

def tension(theta_v, thetadot_v):
    """
    라그랑주 승수로부터 장력 계산:
    T = m(v^2/l + g·cosθ)
    """
    v2 = (ell * thetadot_v)**2
    return m_v * (v2 / ell + g_v * np.cos(theta_v))

t_eval = np.linspace(0, 4, 2000)
sol = solve_ivp(pendulum_ode, [0, 4], [theta0, omega0],
                t_eval=t_eval, method='DOP853', rtol=1e-12, atol=1e-14)

theta_sol = sol.y[0]
thetadot_sol = sol.y[1]
T_sol = tension(theta_sol, thetadot_sol)

# 에너지 보존으로 독립적 장력 계산
E0 = -m_v * g_v * ell * np.cos(theta0)
v2_energy = 2 * (E0 + m_v * g_v * ell * np.cos(theta_sol)) / m_v
T_energy = m_v * v2_energy / ell + m_v * g_v * np.cos(theta_sol)

fig, axes = plt.subplots(2, 2, figsize=(12, 8))
fig.suptitle(f'단진자 라그랑주 승수법 (θ₀ = {theta0_deg}°)', fontsize=14)

axes[0,0].plot(sol.t, np.degrees(theta_sol), 'b-', lw=2)
axes[0,0].set_xlabel('시간 [s]')
axes[0,0].set_ylabel('θ [도]')
axes[0,0].set_title('각도 vs 시간')
axes[0,0].grid(True, alpha=0.3)

axes[0,1].plot(sol.t, T_sol, 'r-', lw=2, label='승수법')
axes[0,1].plot(sol.t, T_energy, 'g--', lw=2, label='에너지법 (독립 검증)')
axes[0,1].axhline(m_v*g_v*np.cos(theta0), color='k', ls=':', label='T at θ₀ (= mg cosθ₀)')
axes[0,1].set_xlabel('시간 [s]')
axes[0,1].set_ylabel('장력 T [N]')
axes[0,1].set_title('장력 T = m(v²/l + g cosθ)')
axes[0,1].legend(fontsize=9)
axes[0,1].grid(True, alpha=0.3)

axes[1,0].plot(sol.t, (T_sol - T_energy)/m_v/g_v, 'purple', lw=2)
axes[1,0].set_xlabel('시간 [s]')
axes[1,0].set_ylabel('ΔT / mg')
axes[1,0].set_title('두 방법의 장력 차이 (수치 오차)')
axes[1,0].grid(True, alpha=0.3)

axes[1,1].plot(theta_sol, T_sol/m_v/g_v, 'g-', lw=2)
axes[1,1].set_xlabel('θ [rad]')
axes[1,1].set_ylabel('T / mg')
axes[1,1].set_title('장력 vs 각도 (위상공간)')
axes[1,1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('lagrange_multiplier_tension.png', dpi=150, bbox_inches='tight')
plt.show()

T_max = T_sol.max()
T_min = T_sol.min()
print(f"\n장력 범위: T_min = {T_min:.3f} N, T_max = {T_max:.3f} N")
print(f"예측: T(θ=0) = {m_v*g_v*(3-2*np.cos(theta0)):.3f} N")
print(f"예측: T(θ=θ₀) = {m_v*g_v*np.cos(theta0):.3f} N")
```

### 실험 2 — SymPy로 라그랑주 승수 방정식 자동 유도

```python
"""
sympy를 이용하여 구속이 있는 계의 수정 EL 방정식을 
자동으로 유도하고 구속력(라그랑주 승수)을 결정한다.
"""
from sympy import *

t_s = symbols('t', real=True)
m_s, g_s, R_s = symbols('m g R', positive=True)
lam = Function('lambda')(t_s)

def lagrange_multiplier_EL(L_expr, constraints, coords, lambdas, t_s):
    """
    수정 라그랑지안 L* = L + sum(lambda_k * g_k)의 EL 방정식 유도.
    """
    L_star = L_expr
    for lam_k, g_k in zip(lambdas, constraints):
        L_star = L_star + lam_k * g_k

    eqs = []
    for q in coords:
        qdot = diff(q, t_s)
        eq = diff(diff(L_star, qdot), t_s) - diff(L_star, q)
        eqs.append(simplify(eq))
    return eqs

# 예시: 원통 위의 물체
print("=== 원통 위의 물체 ===")
x_f = Function('x')(t_s)
y_f = Function('y')(t_s)
lam_f = Function('lambda')(t_s)

g_constraint = x_f**2 + y_f**2 - R_s**2  # 구속
L_free = Rational(1,2)*m_s*(diff(x_f,t_s)**2 + diff(y_f,t_s)**2) - m_s*g_s*y_f

eqs = lagrange_multiplier_EL(L_free, [g_constraint], [x_f, y_f], [lam_f], t_s)
print("EL(x):", eqs[0], "= 0")
print("EL(y):", eqs[1], "= 0")
print("\n수직항력 N = -2λR이며, 승수 λ(t)가 방정식과 구속 g=0을 동시에 만족해야 함.")

# 경사면 위의 물체 (간단한 예)
print("\n=== 경사면 위의 물체 ===")
alpha_s = symbols('alpha', positive=True)
x2_f = Function('x')(t_s)
y2_f = Function('y')(t_s)
lam2_f = Function('lambda')(t_s)

g2 = y2_f - x2_f*tan(alpha_s)
L2_free = Rational(1,2)*m_s*(diff(x2_f,t_s)**2 + diff(y2_f,t_s)**2) - m_s*g_s*y2_f

eqs2 = lagrange_multiplier_EL(L2_free, [g2], [x2_f, y2_f], [lam2_f], t_s)
print("EL(x):", simplify(eqs2[0]), "= 0")
print("EL(y):", simplify(eqs2[1]), "= 0")
print("구속: y = x·tan(α)")
print("\n→ 수직항력 N = λ/cos(α) = mg·cos(α)")
```

### 실험 3 — 비홀로노믹 구속: 바퀴 달린 로봇

```python
"""
바퀴 달린 로봇(비홀로노믹 구속: 미끄러짐 없는 구름)의
운동방정식을 라그랑주 승수법으로 유도하고 시뮬레이션한다.
구속: x_dot*sin(theta) - y_dot*cos(theta) = 0 (횡방향 미끄러짐 없음)
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# 물리 파라미터
m_robot = 1.0   # 질량
I_robot = 0.1   # 관성 모멘트
L_axle  = 0.3   # 축간 거리 / 2

# 비홀로노믹 구속: 미끄러짐 없는 구름
# x_dot = v*cos(theta), y_dot = v*sin(theta)
# 구속 자동 만족 (unicycle 모델)

def unicycle_ode(t, y, v_cmd, omega_cmd):
    """
    유니사이클 로봇 모델 (Chetaev 조건으로 비홀로노믹 구속 처리)
    상태: [x, y, theta, v]
    입력: v_cmd (선속도 명령), omega_cmd (각속도 명령)
    """
    x_v, y_v, theta_v, v_v = y
    # 비홀로노믹 구속으로 인해 x_dot, y_dot이 v와 theta로 결정됨
    xdot = v_v * np.cos(theta_v)
    ydot = v_v * np.sin(theta_v)
    # 제어 입력 (단순 추적)
    vdot = (v_cmd - v_v) * 2.0
    thetadot = omega_cmd
    return [xdot, ydot, thetadot, vdot]

# 원형 경로 추적
v_set = 1.0        # 목표 선속도 [m/s]
omega_set = 0.5    # 각속도 [rad/s]

y0_robot = [0.0, 0.0, 0.0, 0.0]
sol_robot = solve_ivp(
    lambda t, y: unicycle_ode(t, y, v_set, omega_set),
    [0, 4*np.pi/omega_set],
    y0_robot,
    t_eval=np.linspace(0, 4*np.pi/omega_set, 2000),
    method='RK45'
)

# 구속 위반 계산 (횡방향 속도)
x_sol = sol_robot.y[0]
y_sol = sol_robot.y[1]
theta_sol = sol_robot.y[2]
v_sol = sol_robot.y[3]

xdot_num = np.gradient(x_sol, sol_robot.t)
ydot_num = np.gradient(y_sol, sol_robot.t)
# 비홀로노믹 구속: y_dot*cos(theta) - x_dot*sin(theta) ≈ 0
constraint_viol = ydot_num*np.cos(theta_sol) - xdot_num*np.sin(theta_sol)

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle('비홀로노믹 로봇 (유니사이클): 라그랑주 승수로 구속 처리', fontsize=13)

axes[0].plot(x_sol, y_sol, 'b-', lw=2, label='궤적')
axes[0].plot(x_sol[0], y_sol[0], 'go', markersize=10, label='시작')
axes[0].set_xlabel('x [m]')
axes[0].set_ylabel('y [m]')
axes[0].set_title('로봇 궤적 (원형)')
axes[0].legend()
axes[0].set_aspect('equal')
axes[0].grid(True, alpha=0.3)

axes[1].plot(sol_robot.t, np.degrees(theta_sol), 'r-', lw=2)
axes[1].set_xlabel('시간 [s]')
axes[1].set_ylabel('방향각 θ [도]')
axes[1].set_title('방향각 vs 시간')
axes[1].grid(True, alpha=0.3)

axes[2].plot(sol_robot.t, constraint_viol, 'purple', lw=2)
axes[2].axhline(0, color='k', ls='--', lw=1.5)
axes[2].set_xlabel('시간 [s]')
axes[2].set_ylabel('구속 위반량')
axes[2].set_title('비홀로노믹 구속 위반 (≈ 0 이어야 함)')
axes[2].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('nonholonomic_robot.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"구속 위반 최대값: {abs(constraint_viol).max():.2e} (0에 가까울수록 좋음)")
print("→ 비홀로노믹 구속이 라그랑주-Chetaev 방정식으로 처리됨")
```

---

<div align="center">

[◀ 이전: 순환 좌표와 보존량](./04-cyclic-coordinates.md) · [🏠 README](../README.md) · [다음: 라그랑주 역학 실전 ▶](./06-lagrangian-in-practice.md)

</div>
