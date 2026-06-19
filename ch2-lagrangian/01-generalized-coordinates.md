# 01. 일반화 좌표와 자유도

*구속을 좌표 선택으로 흡수하면, 복잡한 역학 문제가 우아한 기하학으로 변환된다.*

---

## 🎯 핵심 질문

실 끝에 매달린 진자, 구면 위를 구르는 공, 링크로 연결된 로봇 팔 — 이 모든 계는 수백 개의 데카르트 좌표 대신 훨씬 적은 수의 변수로 완전히 기술된다. **왜 그런가? 그리고 어떤 좌표를 선택해야 방정식이 가장 단순해지는가?**

$N$개의 질점을 기술하려면 원칙적으로 $3N$개의 스칼라가 필요하다. 그러나 계에 구속(constraint)이 존재하면 독립적인 자유도의 수 $f$는 그보다 줄어든다:

$$f = 3N - m$$

여기서 $m$은 홀로노믹 구속의 수이다. 일반화 좌표(generalized coordinates) $\{q_1, q_2, \dots, q_f\}$는 이 $f$차원 배위공간(configuration space)에서 계의 상태를 최소한의 매개변수로 표현하는 좌표계이다.

---

## 🌍 어디서 나타나나

- **단진자**: 끈의 길이 $\ell$이 고정 → 2D 데카르트 $(x,y)$에서 $x^2+y^2=\ell^2$ 구속 → 자유도 1, 일반화 좌표 $q = \theta$.
- **이중진자**: 자유도 2, $q_1 = \theta_1$, $q_2 = \theta_2$.
- **구면 위의 입자**: $x^2+y^2+z^2=R^2$ 구속 → 자유도 2, $q_1 = \theta$, $q_2 = \phi$.
- **강체 회전**: 6 자유도(3 병진 + 3 회전). 고정점이 있으면 3 자유도 → 오일러 각 $(\phi, \theta, \psi)$.
- **로봇 팔**: 각 관절의 각도가 곧 일반화 좌표. 뉴턴 방정식보다 훨씬 직관적.
- **장론의 극한**: 연속체 역학에서 장 $\phi(\vec{x},t)$는 무한히 많은 일반화 좌표로 볼 수 있다.

일반화 좌표는 각도, 길이, 면적, 심지어 차원이 없는 수도 될 수 있다. **물리적 의미보다 독립성과 완전성이 중요하다.**

---

## 🔍 직관의 함정

**함정 1. "좌표가 많을수록 더 정확하다"**
오히려 반대다. 불필요한 좌표를 사용하면 구속 방정식이 추가로 필요해지고, 방정식 계가 over-determined 되거나 라그랑주 승수 처리가 필요해진다. 최소 좌표 집합을 찾는 것이 목표다.

**함정 2. "일반화 좌표는 항상 직교 좌표계다"**
전혀 아니다. 극좌표, 구면좌표, 타원좌표, 심지어 위상공간 위의 추상적 매개변수도 일반화 좌표다. 계량 텐서 $g_{ij}$가 단위행렬이 아니어도 된다.

**함정 3. "구속은 방정식을 복잡하게 만든다"**
뉴턴 역학에서는 그렇다. 구속력(장력, 수직항력)을 명시적으로 다루어야 한다. 그러나 일반화 좌표를 올바르게 선택하면 **구속이 좌표 선택 안에 이미 녹아 들어 있어**, 방정식에서 구속력 자체가 사라진다(단, 구속력이 필요하다면 라그랑주 승수법을 써야 한다 → 05).

**함정 4. "시간에 의존하는 구속은 어떻게 하나"**
홀로노믹 구속 $g_k(q_1,\dots,q_f,t)=0$이 명시적으로 $t$에 의존하면 스클레로노믹(scleronomic)이 아니라 레오노믹(rheonomic)이다. 변환 $\vec{r}_a = \vec{r}_a(q_1,\dots,q_f,t)$에 $t$가 명시적으로 등장하므로, 운동에너지 $T$가 $\dot{q}$에 대해 단순 이차형식이 아닐 수 있다.

---

## ⚙️ 제1원리 유도

### 단계 1. 데카르트 좌표와 구속

$N$개의 질점 위치를 $\vec{r}_1, \dots, \vec{r}_N \in \mathbb{R}^3$으로 표기하자. 홀로노믹 구속 $m$개가 있다:

$$g_k(\vec{r}_1, \dots, \vec{r}_N, t) = 0, \quad k = 1, \dots, m.$$

이 구속은 $3N$차원 공간에서 $(3N - m)$차원 곡면(배위다양체)을 정의한다.

### 단계 2. 일반화 좌표의 도입

자유도 $f = 3N - m$개의 독립 매개변수 $q_1, \dots, q_f$를 택하여 모든 입자 위치를 표현한다:

$$\vec{r}_a = \vec{r}_a(q_1, q_2, \dots, q_f, t), \quad a = 1, \dots, N.$$

이 변환이 **가역적(invertible)**이면, 즉 $q_i$를 알면 모든 $\vec{r}_a$를 알 수 있으면, $\{q_i\}$는 계를 완전히 기술한다.

### 단계 3. 속도의 변환

연쇄 법칙(chain rule)으로 속도를 구한다:

$$\dot{\vec{r}}_a = \sum_{i=1}^{f} \frac{\partial \vec{r}_a}{\partial q_i} \dot{q}_i + \frac{\partial \vec{r}_a}{\partial t}.$$

이 식은 결정적인 성질을 가진다:

$$\frac{\partial \dot{\vec{r}}_a}{\partial \dot{q}_i} = \frac{\partial \vec{r}_a}{\partial q_i} \tag{*}$$

(*) 는 "점 취소 규칙(cancellation of dots)"이라 불리며, 달랑베르 원리에서 라그랑주 방정식으로 넘어가는 핵심 도구다(→ 02).

### 단계 4. 운동에너지의 변환

$$T = \frac{1}{2}\sum_a m_a |\dot{\vec{r}}_a|^2 = \frac{1}{2}\sum_a m_a \left|\sum_i \frac{\partial \vec{r}_a}{\partial q_i}\dot{q}_i + \frac{\partial \vec{r}_a}{\partial t}\right|^2.$$

이를 전개하면:

$$T = \frac{1}{2}\sum_{i,j} M_{ij}(q,t)\,\dot{q}_i\dot{q}_j + \sum_i N_i(q,t)\,\dot{q}_i + P(q,t),$$

여기서 $M_{ij}$는 질량 행렬(mass matrix), 또는 배위공간에서의 계량 텐서다. 스클레로노믹 계($t$ 의존성 없음)에서는 $N_i = P = 0$이고 $T$는 $\dot{q}$에 대해 순수 이차형식이다.

### 단계 5. 배위공간의 기하학

일반화 좌표는 $f$차원 **배위공간(configuration space)** $\mathcal{Q}$를 매개변수화한다. 시간 발전은 $\mathcal{Q}$ 위의 곡선 $\gamma: t \mapsto (q_1(t), \dots, q_f(t))$이다. 배위공간에 질량 행렬 $M_{ij}$로 정의된 리만 계량(Riemannian metric)을 부여하면, 라그랑주 역학은 이 계량에 대한 측지선(geodesic) 방정식으로 해석할 수 있다(외력이 없을 때).

### 단계 6. 단진자 예시

길이 $\ell$인 단진자, 질량 $m$:

$$x = \ell\sin\theta, \quad y = -\ell\cos\theta.$$

$\dot{x} = \ell\cos\theta\,\dot\theta$, $\dot{y} = \ell\sin\theta\,\dot\theta$이므로:

$$T = \frac{1}{2}m(\dot{x}^2 + \dot{y}^2) = \frac{1}{2}m\ell^2\dot\theta^2.$$

$$V = mgy = -mg\ell\cos\theta.$$

자유도 1, 일반화 좌표 $q=\theta$. 뉴턴 방법에서 장력을 제거하는 번거로운 과정이 **좌표 선택 하나로 해결**된다. $\square$

---

## 🧪 실험·관측 증거

- **이중진자 카오스 실험**: 두 개의 일반화 각도 $\theta_1, \theta_2$로 완전히 기술. 초기 조건에 극도로 민감한 카오스적 운동이 실험에서 확인됨.
- **위성 궤도 결정**: 6개의 궤도 요소(orbital elements)는 일반화 좌표의 천문학적 버전. 섭동론과 결합하여 위성 추적에 사용.
- **분자 동역학**: 단백질 접힘 시뮬레이션에서 이면각(dihedral angle)을 일반화 좌표로 사용. 원자 수보다 훨씬 적은 차원으로 상태 기술.
- **로보틱스 제어**: 관절 각도를 일반화 좌표로 설정한 라그랑주 공식이 실시간 제어 알고리즘의 표준.

---

## 🔬 경계

- **비홀로노믹 구속(non-holonomic constraints)**: $g_k(\vec{r}, \dot{\vec{r}}, t) = 0$ 형태로 속도에 의존하는 구속(예: 미끄러지지 않는 구름 조건)은 단순한 좌표 감소로 처리할 수 없다. 라그랑주 승수 또는 다른 방법이 필요하다(→ 05).
- **특이점(singularities)**: 구면좌표의 극점($\theta = 0, \pi$)처럼, 일반화 좌표가 특이한 점에서는 변환의 야코비안이 0이 된다. 전역 좌표가 없는 경우 여러 좌표 패치를 사용해야 한다.
- **무한 자유도**: 연속체 역학과 장론에서 일반화 좌표는 필드값으로 대체되고, 합은 적분으로 바뀐다.
- **양자역학의 경계**: 좌표와 운동량이 교환자 관계를 만족하는 연산자가 되면, 고전적인 배위공간 개념은 힐베르트 공간으로 대체된다.

---

## 🧬 횡단 원리

- **미분기하학**: 배위공간은 리만 다양체. 질량 행렬은 계량 텐서. 이 시각에서 뉴턴의 $F=ma$는 공변 측지선 방정식이 된다.
- **제어 이론**: 상태 공간(state space)은 배위공간의 접속다발(tangent bundle) $T\mathcal{Q}$. 제어 가능성(controllability)은 배위공간의 기하학적 속성.
- **통계역학**: 상변환에서 질서 변수(order parameter)는 일반화 좌표의 역할을 한다. 란다우 이론의 기초.
- **정보기하학**: 확률분포의 공간도 피셔 계량을 가진 리만 다양체. 일반화 좌표의 개념이 그대로 적용된다.

---

## 🪜 창발

일반화 좌표는 단순한 계산 편의가 아니다. 더 깊은 구조를 드러낸다:

1. **구속의 기하학화**: 물리적 구속이 수식이 아니라 공간의 형태로 인코딩된다. 배위공간의 곡률이 계의 구조를 반영한다.

2. **대칭의 가시화**: 계의 대칭성이 배위공간의 등거리변환(isometry)으로 나타난다. 이것이 뇌터 정리로 가는 길이다(→ ch3).

3. **라그랑주 역학의 좌표 독립성**: EL 방정식은 좌표 변환에 대해 공변(covariant)하다. 즉, 어떤 일반화 좌표를 선택해도 같은 물리를 기술한다. 이 성질이 일반 상대성 이론의 일반 공변성(general covariance) 원리의 시초다.

---

## 📐 예측·반증

- **예측**: 구속이 $m$개인 $N$입자 계의 독립 방정식 수는 정확히 $3N - m$개여야 한다. 이보다 많거나 적으면 좌표 선택이 잘못된 것이다.
- **검증**: 이중진자의 운동주기를 $\theta_1, \theta_2$만으로 완전히 예측 → 실험 결과와 일치.
- **반증 가능성**: 만약 일반화 좌표로 기술한 계의 EL 방정식이 실험과 맞지 않는다면, 구속 조건의 설정이 잘못되었거나 비홀로노믹 구속을 간과한 것이다.
- **차원 계산**: 단진자 $f=1$, 이중진자 $f=2$, 구면진자 $f=2$, 자유 강체 $f=6$. 각 경우에 대해 운동방정식의 수가 $f$와 일치하는지 확인하는 것이 기초 검증이다.

---

## 🤔 다음 질문

1. 좌표를 올바르게 선택했다면, 구속력은 어디로 갔는가? 구속력이 *필요할 때* 어떻게 복원할 수 있는가? (→ 05)
2. 일반화 좌표를 쓰면 뉴턴의 $F=ma$가 어떤 형태로 변환되는가? 달랑베르 원리는 이 과정에서 어떤 역할을 하는가? (→ 02)
3. 좌표의 선택이 *자유롭다*면, 물리적으로 가장 자연스러운 좌표는 어떤 기준으로 선택하는가?
4. 배위공간의 곡률과 물리적 힘은 어떤 관계인가? (→ ch5 일반 상대성 이론 연결)

---

```
🧩 Principle  — 구속이 $m$개인 $N$입자 계는 $f = 3N - m$개의 일반화 좌표로 완전히 기술된다. 좌표 선택은 자유이나, 올바른 선택은 구속을 자동으로 흡수하여 운동방정식을 최소화한다.
🔬 Boundary   — 비홀로노믹 구속, 좌표 특이점, 무한 자유도 계(장론)에서는 단순 좌표 감소가 불충분하다.
🪜 Emergence  — 배위공간은 리만 다양체이며, 대칭은 등거리변환으로 나타난다. 이것이 뇌터 정리와 일반 공변성의 씨앗이다.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 수평면 위의 이중진자를 생각하자. 첫 번째 링크의 길이는 $\ell_1$, 두 번째 링크의 길이는 $\ell_2$이고, 질점 질량은 각각 $m_1$, $m_2$이다. (a) 일반화 좌표를 명시하고 자유도를 구하라. (b) 각 질점의 데카르트 좌표를 일반화 좌표로 표현하라. (c) 운동에너지를 일반화 좌표와 일반화 속도로 표현하라.

**해설**:

(a) 자유도: 질점 2개이므로 원래 $3 \times 2 = 6$차원. 수평면 구속(각각 $z_1 = 0$, $z_2 = 0$, 2개)과 링크 길이 구속(2개) → $f = 6 - 4 = 2$. 일반화 좌표: $q_1 = \theta_1$ (첫 링크의 각도), $q_2 = \theta_2$ (두 번째 링크의 각도).

(b) 좌표 변환:
$$x_1 = \ell_1 \cos\theta_1, \quad y_1 = \ell_1 \sin\theta_1$$
$$x_2 = \ell_1\cos\theta_1 + \ell_2\cos\theta_2, \quad y_2 = \ell_1\sin\theta_1 + \ell_2\sin\theta_2$$

(c) 속도:
$$\dot{x}_1 = -\ell_1\sin\theta_1\,\dot\theta_1, \quad \dot{y}_1 = \ell_1\cos\theta_1\,\dot\theta_1$$
$$\dot{x}_2 = -\ell_1\sin\theta_1\,\dot\theta_1 - \ell_2\sin\theta_2\,\dot\theta_2, \quad \dot{y}_2 = \ell_1\cos\theta_1\,\dot\theta_1 + \ell_2\cos\theta_2\,\dot\theta_2$$

운동에너지:
$$T = \frac{1}{2}m_1\ell_1^2\dot\theta_1^2 + \frac{1}{2}m_2\left[\ell_1^2\dot\theta_1^2 + \ell_2^2\dot\theta_2^2 + 2\ell_1\ell_2\cos(\theta_1-\theta_2)\dot\theta_1\dot\theta_2\right]$$

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 반지름 $R$인 구면 위에 구속된 질점을 구면좌표 $(\theta, \phi)$로 기술하라. (a) 운동에너지를 $\theta, \phi, \dot\theta, \dot\phi$로 표현하라. (b) 질량 행렬 $M_{ij}$를 구하라. (c) 이 계량에서 $\theta = \pi/2$ (적도)와 $\theta = 0$ (극점)에서의 계량 텐서를 비교하고, 극점에서 좌표가 특이해지는 이유를 기하학적으로 설명하라.

**해설**:

(a) 구면 위 $r = R = \text{const}$:
$$\vec{r} = R(\sin\theta\cos\phi, \sin\theta\sin\phi, \cos\theta)$$
$$\dot{\vec{r}} = R(\dot\theta\cos\theta\cos\phi - \dot\phi\sin\theta\sin\phi, \; \dot\theta\cos\theta\sin\phi + \dot\phi\sin\theta\cos\phi, \; -\dot\theta\sin\theta)$$
$$T = \frac{1}{2}mR^2(\dot\theta^2 + \sin^2\theta\,\dot\phi^2)$$

(b) 질량 행렬:
$$M = mR^2\begin{pmatrix} 1 & 0 \\ 0 & \sin^2\theta \end{pmatrix}$$

(c) 적도 $\theta = \pi/2$: $M = mR^2 \text{diag}(1,1)$ — 등방적. 극점 $\theta = 0$: $M = mR^2\text{diag}(1,0)$ — $\phi$ 방향 계량이 0. 기하학적으로, 극점에서는 모든 경선이 한 점에서 만나므로 $\phi$의 변화가 실제 변위를 생성하지 않는다. 야코비안 $\det M \propto \sin^2\theta = 0$이 되어 좌표 변환이 가역적이지 않다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: 다음 주장을 비판적으로 평가하라: "일반화 좌표는 항상 최소 자유도를 주는 좌표 집합이므로, 가장 효율적인 기술을 제공한다. 따라서 모든 역학 문제에서 일반화 좌표를 사용해야 한다."

**해설**:

이 주장은 부분적으로 옳지만 중요한 예외를 무시한다.

**옳은 부분**: 홀로노믹 구속이 있는 계에서, 구속을 흡수한 일반화 좌표는 독립 방정식의 수를 최소화한다.

**문제점 1 — 비홀로노믹 구속**: 구름 조건처럼 $\dot{q}$에 의존하는 구속은 좌표 수를 줄이지 못한다. 이 경우 일반화 좌표를 도입해도 구속 방정식이 별도로 남는다.

**문제점 2 — 구속력이 필요한 경우**: 공학에서는 종종 구속력(장력, 반력) 자체를 알아야 한다. 최소 좌표계에서는 이 정보가 사라지므로, 라그랑주 승수를 도입하는 더 많은 좌표 계를 사용해야 한다(→ 05).

**문제점 3 — 수치 계산**: 어떤 경우에는 과잉 좌표계(redundant coordinates)가 수치 안정성에 더 유리하다. 예를 들어, 강체 회전을 3×3 회전행렬(9개 성분, 6개 구속)로 다루는 것이 오일러 각의 짐벌락(gimbal lock)을 피할 수 있다.

**결론**: "항상"이라는 주장은 틀렸다. 문제의 목적(운동 예측 vs. 구속력 계산 vs. 수치 안정성)에 따라 좌표 선택이 달라진다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 이중진자의 배위공간 가시화

```python
"""
이중진자의 배위공간 (theta1, theta2)에서 등에너지 곡선을 그린다.
일반화 좌표를 통한 에너지 지형 시각화.
"""
import numpy as np
import matplotlib.pyplot as plt
from sympy import symbols, cos, Rational, latex

# 물리 파라미터
m1, m2 = 1.0, 1.0
l1, l2 = 1.0, 1.0
g = 9.8

# 위치에너지 함수 (데카르트 좌표로 변환)
def potential_energy(theta1, theta2):
    y1 = -l1 * np.cos(theta1)
    y2 = y1 - l2 * np.cos(theta2)
    return m1 * g * y1 + m2 * g * y2

# 배위공간 그리드
t1 = np.linspace(-np.pi, np.pi, 300)
t2 = np.linspace(-np.pi, np.pi, 300)
T1, T2 = np.meshgrid(t1, t2)
V = potential_energy(T1, T2)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 등고선 그림
ax1 = axes[0]
contour = ax1.contourf(T1, T2, V, levels=50, cmap='viridis')
plt.colorbar(contour, ax=ax1, label='퍼텐셜 에너지 V [J]')
ax1.set_xlabel(r'$\theta_1$ [rad]', fontsize=12)
ax1.set_ylabel(r'$\theta_2$ [rad]', fontsize=12)
ax1.set_title('이중진자 배위공간의 퍼텐셜 에너지', fontsize=13)
ax1.axhline(0, color='w', lw=0.5, alpha=0.5)
ax1.axvline(0, color='w', lw=0.5, alpha=0.5)
ax1.set_xticks([-np.pi, -np.pi/2, 0, np.pi/2, np.pi])
ax1.set_xticklabels([r'$-\pi$', r'$-\pi/2$', r'$0$', r'$\pi/2$', r'$\pi$'])
ax1.set_yticks([-np.pi, -np.pi/2, 0, np.pi/2, np.pi])
ax1.set_yticklabels([r'$-\pi$', r'$-\pi/2$', r'$0$', r'$\pi/2$', r'$\pi$'])

# 최솟값 표시 (평형점)
ax1.plot(0, 0, 'r*', markersize=15, label='안정 평형점')
ax1.plot(np.pi, np.pi, 'g*', markersize=15, label='불안정 평형점')
ax1.legend(fontsize=10)

# 자유도 vs 입자 수 관계 표
ax2 = axes[1]
ax2.axis('off')
table_data = [
    ['계', 'N', 'm (구속)', 'f = 3N - m', '좌표'],
    ['단진자', '1', '2 (x²+y²=ℓ², z=0)', '1', 'θ'],
    ['이중진자', '2', '4 (링크 2 + 평면 2)', '2', 'θ₁, θ₂'],
    ['구면진자', '1', '1 (r=R)', '2', 'θ, φ'],
    ['자유 강체', '∞', '강체 조건', '6', 'x,y,z,φ,θ,ψ'],
    ['고정점 강체', '∞', '+3 (점 고정)', '3', 'φ, θ, ψ'],
]
table = ax2.table(
    cellText=table_data[1:],
    colLabels=table_data[0],
    loc='center',
    cellLoc='center'
)
table.auto_set_font_size(False)
table.set_fontsize(10)
table.scale(1.2, 1.8)
ax2.set_title('자유도 계산 요약', fontsize=13, pad=20)

plt.tight_layout()
plt.savefig('generalized_coords_config_space.png', dpi=150, bbox_inches='tight')
plt.show()
print("배위공간 그림 저장 완료.")
print(f"\n주요 자유도:")
for name, N, m, f in [("단진자", 1, 2, 1), ("이중진자", 2, 4, 2),
                       ("구면진자", 1, 1, 2), ("3D 이중진자", 2, 2, 4)]:
    print(f"  {name}: N={N}, m={m}, f=3×{N}-{m}={f}")
```

### 실험 2 — SymPy로 좌표 변환 검증

```python
"""
sympy를 이용하여 구면진자의 운동에너지를 
데카르트 좌표에서 일반화 좌표로 변환하고 검증한다.
"""
from sympy import *

# 기호 정의
theta, phi, t_sym = symbols('theta phi t', real=True)
R, m, g_sym = symbols('R m g', positive=True)
theta_t = Function('theta')(t_sym)
phi_t   = Function('phi')(t_sym)

# 구면 좌표 변환
x = R * sin(theta_t) * cos(phi_t)
y = R * sin(theta_t) * sin(phi_t)
z = R * cos(theta_t)

# 속도
xdot = diff(x, t_sym)
ydot = diff(y, t_sym)
zdot = diff(z, t_sym)

# 운동에너지
T = Rational(1, 2) * m * (xdot**2 + ydot**2 + zdot**2)
T_simplified = simplify(T)
print("운동에너지 T =")
print(T_simplified)
print("\nLaTeX:", latex(T_simplified))

# 퍼텐셜
V = m * g_sym * z
print("\n퍼텐셜 V =", V)

# 질량 행렬 추출 (theta_dot, phi_dot의 이차형식)
theta_dot, phi_dot = symbols('dtheta dphi')
T_sub = T_simplified.subs([
    (diff(theta_t, t_sym), theta_dot),
    (diff(phi_t, t_sym), phi_dot),
    (theta_t, theta),
    (phi_t, phi)
])
print("\n(치환 후) T =", simplify(T_sub))

# 계량 텐서 성분
M_tt = diff(diff(T_sub, theta_dot), theta_dot)
M_pp = diff(diff(T_sub, phi_dot), phi_dot)
M_tp = diff(diff(T_sub, theta_dot), phi_dot)
print(f"\n계량 텐서:")
print(f"  M_θθ = {simplify(M_tt)}")
print(f"  M_φφ = {simplify(M_pp)}")
print(f"  M_θφ = {simplify(M_tp)}")
print("\n→ 대각 계량: θ와 φ 방향이 직교")
print(f"→ 극점 θ=0에서 M_φφ = {M_pp.subs(theta, 0)} (좌표 특이점)")
```

---

<div align="center">

[◀ 이전: 결정론과 라플라스의 악마](../ch1-newton/05-determinism-laplace-demon.md) · [🏠 README](../README.md) · [다음: 달랑베르 원리 ▶](./02-dalembert-principle.md)

</div>
