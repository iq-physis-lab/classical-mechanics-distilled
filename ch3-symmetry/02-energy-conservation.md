# 02. 에너지 보존의 조건

*라그랑지안이 시간을 명시적으로 포함하지 않을 때 야코비 적분은 보존된다 — 그러나 그것이 항상 에너지와 같지는 않다.*

## 🎯 핵심 질문

에너지는 언제 보존되는가? "에너지 보존 법칙"이라는 말은 너무 자연스러워서 조건이 있다는 사실을 잊기 쉽다. 실제로는 두 가지 구분이 필요하다:

1. **야코비 적분(Jacobi integral)** $h$가 보존되는 조건: 라그랑지안이 시간에 명시적으로 의존하지 않을 것.
2. **야코비 적분이 에너지 $E = T + V$와 같아지는 조건:** 구속 조건이 시간 독립적(스클러로노믹)이고, 퍼텐셜이 속도 비의존적일 것.

회전 좌표계에서는 야코비 적분이 보존되지만 그것이 에너지가 아닌 경우가 있다. 외부 시간 의존 퍼텐셜이 있으면 야코비 적분 자체가 보존되지 않는다. 이 두 가지 오류를 명확히 구분하는 것이 이 장의 목표다.

## 🌍 어디서 나타나나

**단순한 경우 — 에너지 보존이 성립:** 중력장에서의 포물체 운동, 용수철 진동, 행성 궤도. 라그랑지안이 $t$를 명시적으로 포함하지 않고, 구속 조건이 고정되어 있다. 야코비 적분 = 에너지.

**야코비 적분은 보존되지만 에너지가 아닌 경우:** 균일하게 회전하는 기준계(회전 좌표계). 원심 퍼텐셜이 등장하는 효과적 퍼텐셜은 관성계에서의 에너지와 다르다. 로슈 한계, 라그랑주 점, 천체역학의 야코비 상수가 이 범주에 속한다.

**야코비 적분이 보존되지 않는 경우:** 시간 의존 전자기장에서의 하전 입자, 조석 변형이 있는 위성 궤도, 외부 펌프가 있는 진동자. 에너지가 계로 유입되거나 유출된다.

**공학 응용:** 비보존력(마찰, 공기 저항)을 포함한 계에서 수정된 에너지 방정식(에너지 손실률 = 비보존력이 한 일의 시간 변화율)이 사용된다.

## 🔍 직관의 함정

**함정 1: "라그랑지안이 시간에 의존하면 에너지가 안 보존된다"는 과잉 일반화**

정확한 진술은: "라그랑지안이 시간에 명시적으로 의존하면 야코비 적분이 보존되지 않는다." 그러나 더 큰 계(계 + 외부 시스템)에서는 전체 에너지가 여전히 보존될 수 있다.

**함정 2: 야코비 적분 = 에너지의 무조건 동일시**

회전 좌표계에서 야코비 적분 $h$는 보존되지만, 관성계의 에너지 $E$와 다르다:

$$h = E - \vec{\Omega}\cdot\vec{L},$$

여기서 $\vec{\Omega}$는 회전 각속도, $\vec{L}$은 각운동량이다. 두 양 모두 보존될 수도 있고 하나만 보존될 수도 있다.

**함정 3: 속도 의존 퍼텐셜과 에너지**

자기력처럼 속도 의존 퍼텐셜 $U(q, \dot{q})$가 있을 때, 야코비 적분은

$$h = \sum_i \frac{\partial L}{\partial \dot{q}_i}\dot{q}_i - L$$

이지만, 이것이 역학적 에너지 $T + V$와 같은지는 $U$의 구체적인 형태에 달려 있다.

**함정 4: 스클러로노믹 vs. 레오노믹 구속 조건**

- **스클러로노믹(scleronomic):** 구속 조건이 시간 독립. $f(q) = 0$. 이때 $T$는 $\dot{q}$의 이차 동차 함수이고 $h = E$.
- **레오노믹(rheonomic):** 구속 조건이 시간 의존. $f(q, t) = 0$. 이때 일반적으로 $h \neq E$.

## ⚙️ 제1원리 유도

**야코비 적분의 보존.**

라그랑지안 $L(q_i, \dot{q}_i, t)$를 갖는 계의 운동 방정식이 성립하는 궤도에서 $L$의 전 시간 미분을 계산한다:

$$\frac{dL}{dt} = \sum_i \frac{\partial L}{\partial q_i}\dot{q}_i + \sum_i \frac{\partial L}{\partial \dot{q}_i}\ddot{q}_i + \frac{\partial L}{\partial t}.$$

오일러-라그랑주 방정식 $\frac{\partial L}{\partial q_i} = \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i}$를 첫 항에 대입하면

$$\frac{dL}{dt} = \sum_i \frac{d}{dt}\!\left(\frac{\partial L}{\partial \dot{q}_i}\right)\dot{q}_i + \sum_i \frac{\partial L}{\partial \dot{q}_i}\ddot{q}_i + \frac{\partial L}{\partial t} = \frac{d}{dt}\!\left(\sum_i \frac{\partial L}{\partial \dot{q}_i}\dot{q}_i\right) + \frac{\partial L}{\partial t}.$$

따라서

$$\frac{d}{dt}\!\left(\sum_i \frac{\partial L}{\partial \dot{q}_i}\dot{q}_i - L\right) = -\frac{\partial L}{\partial t}.$$

**야코비 적분을** 다음과 같이 정의한다:

$$\boxed{h \equiv \sum_i \frac{\partial L}{\partial \dot{q}_i}\dot{q}_i - L.}$$

그러면

$$\frac{dh}{dt} = -\frac{\partial L}{\partial t}.$$

**결론:** $\partial L / \partial t = 0$, 즉 라그랑지안이 시간에 명시적으로 의존하지 않으면 $h$는 보존된다. $\square$

이것은 뇌터 정리(→ 01-noether-theorem.md)의 직접적인 귀결이다: 시간 병진 대칭 $t \to t + \varepsilon$ 하에서 $L$이 불변이면, 대응하는 보존량이 $h$다.

---

**$h = E$이 되는 조건.**

$h$가 역학적 에너지 $E = T + V$와 같아지려면 두 조건이 동시에 필요하다.

**조건 1: 스클러로노믹 구속 조건.** 구속 조건이 시간 독립적이면, 카르테시안 좌표와 일반화 좌표의 관계

$$\vec{r}_\alpha = \vec{r}_\alpha(q_1, \ldots, q_n)$$

에서 속도는

$$\dot{\vec{r}}_\alpha = \sum_i \frac{\partial \vec{r}_\alpha}{\partial q_i}\dot{q}_i$$

이며, 운동에너지는

$$T = \sum_{\alpha} \frac{1}{2}m_\alpha \dot{\vec{r}}_\alpha^2 = \sum_{i,j} \frac{1}{2}g_{ij}(q)\,\dot{q}_i \dot{q}_j,$$

즉 $\dot{q}$의 **이차 동차 함수(homogeneous quadratic)**다. 오일러의 동차 함수 정리에 의해

$$\sum_i \frac{\partial T}{\partial \dot{q}_i}\dot{q}_i = 2T.$$

**조건 2: 속도 독립 퍼텐셜.** $V = V(q)$이면 $\frac{\partial V}{\partial \dot{q}_i} = 0$이므로

$$\sum_i \frac{\partial L}{\partial \dot{q}_i}\dot{q}_i = \sum_i \frac{\partial T}{\partial \dot{q}_i}\dot{q}_i = 2T.$$

따라서

$$h = 2T - (T - V) = T + V = E. \quad \square$$

**요약:**

| 조건 | $\partial L/\partial t = 0$ | 스클러로노믹 + $V=V(q)$ |
|------|:---:|:---:|
| $h$ 보존 | ✓ | 불필요 |
| $h = E$ | 불필요 | ✓ |

두 조건이 모두 성립할 때 에너지 $E$가 보존된다.

---

**회전 좌표계 예시 — $h \neq E$.**

각속도 $\Omega$로 회전하는 2차원 좌표계에서 관성계 속도를 회전 좌표계 속도 $\dot{q}$로 표현하면

$$T = \frac{1}{2}m[(\dot{x} - \Omega y)^2 + (\dot{y} + \Omega x)^2],$$

라그랑지안은

$$L = T - V = \frac{1}{2}m(\dot{x}^2 + \dot{y}^2) + m\Omega(x\dot{y} - y\dot{x}) + \frac{1}{2}m\Omega^2(x^2+y^2) - V.$$

구속 조건에 시간 의존성이 없어도(회전은 좌표계 선택이므로), $L$이 $t$에 명시적으로 의존하지 않으면 $h$는 보존된다:

$$h = \frac{\partial L}{\partial \dot{x}}\dot{x} + \frac{\partial L}{\partial \dot{y}}\dot{y} - L = \frac{1}{2}m(\dot{x}^2+\dot{y}^2) + V - \frac{1}{2}m\Omega^2(x^2+y^2).$$

이를 관성계 에너지 $E = T_{\text{inertial}} + V$와 비교하면

$$h = E - \vec{\Omega}\cdot\vec{L}_z$$

($\vec{L}_z$는 관성계에서의 각운동량 $z$성분). 회전 좌표계에서 $h$가 야코비 상수로 천체역학에서 중요하게 쓰인다. $\square$

## 🧪 실험·관측 증거

**진자 실험의 에너지 추적:** 단진자에서 최저점과 최고점 사이의 에너지 변환($T \leftrightarrow V$)은 $0.1\%$ 이내의 정밀도로 검증된다. 마찰 보정을 포함하면 에너지 수지가 완전히 맞는다.

**야코비 상수와 제한 3체 문제:** 태양-목성-소행성 계에서 야코비 상수 $C_J = 2U + \Omega^2(x^2+y^2) - v^2$는 소행성 궤도에 걸쳐 보존된다. 힐의 구(Hill sphere, 행성의 중력 지배 영역)의 경계는 이 야코비 상수의 제로-속도 곡선으로 정의된다.

**가속기에서의 에너지 수지:** LHC에서 양성자-양성자 충돌 시 총 에너지(정지 에너지 포함)와 최종 상태 입자들의 에너지 합은 $10^{-4}$ 이하의 정밀도로 보존된다. 이는 QCD 상호작용이 시간 병진 대칭을 만족한다는 직접적 증거다.

**조석 가속:** 달의 조석 효과로 인해 지구의 자전이 느려지고(에너지 손실) 달이 멀어진다(위치에너지 증가). 총 역학적 에너지는 조석 마찰로 인해 보존되지 않지만, 더 큰 계(지구-달-열에너지)에서는 에너지가 보존된다.

## 🔬 경계

**시간 의존 외부 장:** 교류 전자기장 안의 입자, 레이저 펄스를 받는 원자 등. $\partial L/\partial t \neq 0$이므로 야코비 적분이 보존되지 않는다. 이때 에너지는 장과 입자 사이에서 교환된다.

**레오노믹 구속 조건:** 시간에 따라 움직이는 벽(팽창 상자)에서의 기체 입자. 구속 조건 $x \leq L(t)$가 시간 의존이므로 $h \neq E$이고, $h$ 자체도 보존되지 않을 수 있다(벽이 일을 하기 때문). 통계역학의 단열 불변량(adiabatic invariant) 이론이 이 상황에서 중요하다.

**일반 상대성:** 시공간이 정적(static)이지 않으면 에너지 보존이 미묘해진다. 우주론적 적색편이는 광자의 에너지가 감소하는 현상으로 보이지만, 이는 시공간 곡률이 시간 의존적이기 때문이다. 우주 전체의 에너지 보존은 여전히 능동적인 연구 주제다.

**통계역학과의 경계:** 에르고딕 가설은 충분히 복잡한 계에서 시간 평균이 앙상블 평균과 같다고 주장한다. 이때 보존 에너지가 정준 앙상블을 정의하는 라그랑주 승수(역온도 $\beta$)와 연결된다(→ L2 통계역학).

## 🧬 횡단 원리

**→ L0 대칭:** 야코비 적분의 보존은 시간 병진 대칭의 직접적 결과다. 대칭이 존재하는지 확인하는 가장 빠른 방법은 $\partial L/\partial t$를 계산하는 것이다.

**→ L0 차원 해석:** $[h] = [T] = [V] = \mathrm{ML^2T^{-2}}$. 무차원화하면 $h/(m v_0^2)$ 형태의 보존된 무차원 수가 나오며, 이것이 다양한 유사성 해(similarity solution)의 기초가 된다.

**→ L2 해밀토니안 역학:** 야코비 적분은 르장드르 변환 후 해밀토니안 $H(q, p, t)$가 된다. $\partial H/\partial t = 0$이면 $H$는 운동 상수다. 해밀토니안 방정식의 전체 구조가 이 보존량 위에 세워진다(→ ch4-hamiltonian).

**→ L2 통계역학:** 미시계에서 에너지가 보존될 때 마이크로카노니컬 앙상블(microcanonical ensemble)이 정의된다. 에너지가 고정된 상수면 등에너지 면(energy shell)에서의 균일 분포가 볼츠만 방정식의 평형 해다.

**→ 단열 불변량(Adiabatic invariants):** 외부 매개변수가 느리게 변할 때($\partial L/\partial t \neq 0$이지만 느림), 작용 변수 $J = \oint p\, dq$가 근사적으로 보존된다. 이것은 양자역학의 단열 정리와 연결되며, 보어 원자 모형의 양자 조건의 기원이다.

## 🪜 창발

단일 입자 수준의 야코비 적분이 어떻게 거시적 열역학으로 창발하는가?

$N$개 입자의 집합에서 각 입자가 동일한 라그랑지안(시간 독립)을 공유하면, 총 에너지

$$E_{\text{total}} = \sum_{k=1}^N h_k$$

가 보존된다. 단, 입자 간 상호작용이 있으면 $h_k$ 개별적으로는 보존되지 않지만 총합은 보존된다.

$N \to \infty$ 한계에서:
- 에너지 보존 → 내부에너지 $U$의 개념
- 에너지 흐름 → 열(heat) $Q$와 일(work) $W$의 구분
- 에너지 보존 법칙이 **열역학 제1법칙** $dU = \delta Q - \delta W$로 창발

역방향: 열역학 제1법칙에서 역추적하면, 그 바탕에 미시적 라그랑지안의 시간 병진 대칭이 있음을 알 수 있다. 에너지 개념 자체가 시간 균일성의 창발이다.

## 📐 예측·반증

**예측 1:** 라그랑지안이 $t$에 명시적으로 의존한다면, 야코비 적분의 시간 변화율은 정확히 $-\partial L/\partial t$와 같아야 한다. 이것은 임의의 계에서 수치적으로 검증 가능하다.

**예측 2:** 회전 좌표계에서 야코비 상수는 $L$이 $t$에 명시적으로 의존하지 않는 한 보존된다. 이 예측은 N체 시뮬레이션에서 소수점 이하 여러 자리의 정밀도로 확인된다.

**예측 3:** 스클러로노믹 구속 조건이 레오노믹으로 바뀌는 순간(예: 진자의 실 길이가 변하기 시작), $h = E$의 동등성이 깨져야 한다. 실험적으로는 가변 길이 진자의 에너지 추적으로 검증할 수 있다.

**잠재적 반증:** 만약 $\partial L/\partial t = 0$임에도 야코비 적분이 변한다면 — 이것은 수학적 불가능이다. 따라서 반증은 라그랑지안 형식 자체의 붕괴를 의미할 것이다.

## 🤔 다음 질문

- 공간 병진 대칭과 회전 대칭은 각각 어떤 보존량을 낳는가? (→ 03-momentum-angular-momentum.md)
- 야코비 적분과 해밀토니안의 관계는 무엇인가? 르장드르 변환을 통해 어떻게 연결되는가? (→ ch4-hamiltonian/01-legendre-transform.md)
- 에너지 보존과 시간 대칭이 깨지는 우주론적 맥락에서 에너지는 어떻게 정의되는가?
- 단열 불변량은 왜 에너지가 보존되지 않는 계에서도 보존되는가? 이것의 위상기하학적 의미는?
- 해밀토니안이 시간 의존적인 경우, 양자역학에서 에너지 고유값은 어떤 의미를 갖는가?

---

```
🧩 Principle  — ∂L/∂t = 0 이면 야코비 적분 h = Σ(∂L/∂q̇ᵢ)q̇ᵢ − L 이 보존된다; 스클러로노믹·속도 독립 퍼텐셜 조건에서 h = E.
🔬 Boundary   — 레오노믹 구속, 시간 의존 퍼텐셜, 일반 상대론적 시공간에서는 h ≠ E 이거나 h 자체가 보존 안 됨.
🪜 Emergence  — 미시적 시간 병진 대칭 → 거시적 에너지 보존 → 열역학 제1법칙 (내부에너지 개념).
```

## 📝 연습문제

**문제 1 (기초)** 길이 $l(t) = l_0(1 + \alpha t)$로 선형 증가하는 진자(레오노믹)에서 야코비 적분 $h$를 구하고, 그것이 보존되는지 확인하라. 또 $h$와 역학적 에너지 $E = T + V$의 차이를 구하라.

<details>
<summary>해설</summary>

각도 $\theta$를 일반화 좌표로 쓰면:

$$T = \frac{1}{2}m[l^2\dot\theta^2 + \dot{l}^2 + 2l\dot{l}\dot\theta\sin\theta \cdot 0] = \frac{1}{2}m(l^2\dot\theta^2 + \dot{l}^2),$$

$$V = -mgl\cos\theta.$$

실제로 구속 조건에서 카르테시안 속도 성분은 $\dot{x} = l\dot\theta\cos\theta + \dot{l}\sin\theta$, $\dot{y} = -l\dot\theta\sin\theta + \dot{l}\cos\theta$이므로

$$T = \frac{1}{2}m(\dot{l}^2 + l^2\dot\theta^2).$$

라그랑지안 $L = T - V = \frac{1}{2}m(\dot{l}^2 + l^2\dot\theta^2) + mgl\cos\theta$.

야코비 적분: $h = \frac{\partial L}{\partial\dot\theta}\dot\theta - L$ (단, $l = l(t)$는 좌표가 아니라 주어진 함수이므로 자유도는 $\theta$ 하나).

$$\frac{\partial L}{\partial\dot\theta} = ml^2\dot\theta, \quad h = ml^2\dot\theta^2 - \frac{1}{2}m(\dot{l}^2 + l^2\dot\theta^2) - mgl\cos\theta.$$

$$h = \frac{1}{2}ml^2\dot\theta^2 - mgl\cos\theta - \frac{1}{2}m\dot{l}^2.$$

$L$이 $t$에 명시적으로 의존($l = l(t)$)하므로 $h$는 보존되지 않는다. 역학적 에너지는 $E = T + V = \frac{1}{2}m(\dot{l}^2 + l^2\dot\theta^2) - mgl\cos\theta$이며, $h = E - m\dot{l}^2 \neq E$이다. $\square$
</details>

**문제 2 (심화)** 균일 회전하는 좌표계($\Omega = \text{const}$)에서 입자의 야코비 적분을 유도하고, 그것이 관성계 에너지 $E$와 각운동량 $L_z$의 선형 결합 $h = E - \Omega L_z$임을 보여라.

<details>
<summary>해설</summary>

회전 좌표계에서 $(x', y')$, 관성계에서 $(x, y)$:

$$\begin{pmatrix}x\\y\end{pmatrix} = \begin{pmatrix}\cos\Omega t & -\sin\Omega t\\ \sin\Omega t & \cos\Omega t\end{pmatrix}\begin{pmatrix}x'\\y'\end{pmatrix}.$$

속도 관계: $\dot{\vec{r}} = \dot{\vec{r}}' + \vec\Omega\times\vec{r}'$이므로

$$T = \frac{1}{2}m|\dot{\vec{r}}|^2 = \frac{1}{2}m(|\dot{\vec{r}}'|^2 + 2\vec\Omega\cdot(\vec{r}'\times\dot{\vec{r}}') + \Omega^2 r'^2).$$

라그랑지안 $L' = T - V = \frac{1}{2}m|\dot{\vec{r}}'|^2 + m\vec\Omega\cdot(\vec{r}'\times\dot{\vec{r}}') + \frac{1}{2}m\Omega^2 r'^2 - V$.

$L'$이 $t$에 명시적으로 의존하지 않으므로($\Omega = \text{const}$), 야코비 적분

$$h = \frac{\partial L'}{\partial\dot{x}'}\dot{x}' + \frac{\partial L'}{\partial\dot{y}'}\dot{y}' - L'.$$

계산하면 $h = \frac{1}{2}m|\dot{\vec{r}}'|^2 + V - \frac{1}{2}m\Omega^2 r'^2$.

관성계에서 $E = T_{\text{in}} + V = \frac{1}{2}m|\dot{\vec{r}}|^2 + V$, $L_z = m(\vec{r}'\times\dot{\vec{r}}')_z = m(x'\dot{y}' - y'\dot{x}')$.

전개하면 $T_{\text{in}} = \frac{1}{2}m|\dot{\vec{r}}'|^2 + m\Omega L_z/m + \frac{1}{2}m\Omega^2r'^2$이므로

$$h = E - \Omega L_z. \quad\square$$
</details>

**문제 3 (논문 비평)** 야코비(1866년)가 편미분 방정식 이론에서 적분을 처음 다뤘을 때, 에너지 보존과 야코비 적분의 구분이 없었다. 현대적 관점에서 이 구분이 왜 중요한지를, 회전 좌표계에서의 야코비 상수와 레오노믹 계에서의 에너지 비보존을 예로 들어 논술하라.

<details>
<summary>해설</summary>

역사적으로 에너지 보존의 개념(헬름홀츠, 1847)과 야코비 적분(야코비, 1866년대)은 서로 다른 맥락에서 발전했다. 19세기 역학에서는 "에너지 보존"과 "어떤 양의 시간 불변성"이 명확히 구분되지 않는 경우가 많았다.

현대적 구분의 중요성:

1. **회전 좌표계:** 야코비 상수 $C_J = -v'^2 + 2U_{\text{eff}}(r')$는 제한 3체 문제에서 보존된다. 하지만 이것은 관성계의 에너지가 아니다. 이를 에너지로 오인하면 보존 법칙의 물리적 내용을 잘못 해석한다. 힐 구의 경계나 라그랑주 점의 안정성 분석에서 야코비 상수가 결정적 역할을 한다.

2. **레오노믹 계:** 가변 길이 진자에서 $h \neq E$이고 $h$도 보존 안 됨. 하지만 더 큰 계(진자 + 줄을 당기는 기계)에서는 전체 에너지가 보존된다. 이 구분 없이는 "어디로 에너지가 갔는가"를 추적할 수 없다.

3. **방법론적 의의:** 뇌터 정리(→ 01-noether-theorem.md)의 관점에서 야코비 적분은 시간 병진 대칭의 보존량이고, $h = E$는 추가 구조적 조건(스클러로노믹, 속도 독립 퍼텐셜)에서만 성립한다. 이 계층 구조를 이해해야 새로운 계에서 어떤 양이 보존되는지 예측할 수 있다. $\square$
</details>

## 🧮 수치 실험

### 실험 1 — 야코비 적분 vs 에너지: 스클러로노믹 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 스클러로노믹 단진자 (h = E)
g, l = 9.8, 1.0
m = 1.0

def pendulum(t, y):
    theta, omega = y
    return [omega, -g/l * np.sin(theta)]

y0 = [np.pi/3, 0.0]
t_span = (0, 10)
t_eval = np.linspace(*t_span, 2000)
sol = solve_ivp(pendulum, t_span, y0, t_eval=t_eval, rtol=1e-12)

theta, omega = sol.y
T = 0.5 * m * l**2 * omega**2
V = -m * g * l * np.cos(theta)
E = T + V

# 야코비 적분 = pθ * θ̇ - L = ml²ω² - (T - V) = T + V = E
# 확인: dL/dω = ml²ω, h = ml²ω² - L = 2T - (T-V) = T+V
h = 2*T - (T - V)

fig, axes = plt.subplots(2, 1, figsize=(10, 6))
axes[0].plot(sol.t, E, label='E = T+V', color='blue')
axes[0].plot(sol.t, h, label='야코비 h', color='red', linestyle='--', linewidth=2)
axes[0].set_ylabel('에너지 [J]')
axes[0].set_title('스클러로노믹 진자: h = E (두 선이 겹침)')
axes[0].legend()

dE = E - E[0]
axes[1].plot(sol.t, dE, color='green', label='ΔE')
axes[1].set_ylabel('ΔE [J]')
axes[1].set_xlabel('시간 t [s]')
axes[1].set_title(f'에너지 드리프트: max|ΔE| = {np.max(np.abs(dE)):.2e} J')
axes[1].legend()

plt.tight_layout()
plt.savefig('jacobi_scleronomic.png', dpi=150)
plt.show()
```

### 실험 2 — 회전 좌표계의 야코비 상수

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 제한 2체 문제 (태양-지구계)
# 야코비 상수 C_J = v'^2 - Omega^2 r'^2 - 2*U (관습에 따라 부호 다름)
Omega = 1.0  # 회전 각속도 (정규화)
mu = 0.01    # 2차 천체의 질량 비 (지구/태양)

def eff_potential(x, y):
    # 유효 퍼텐셜 (원심 + 중력)
    r1 = np.sqrt((x + mu)**2 + y**2)     # 태양까지 거리
    r2 = np.sqrt((x - 1 + mu)**2 + y**2)  # 지구까지 거리
    return -((1-mu)/r1 + mu/r2 + 0.5*(x**2 + y**2))

def restricted_3body(t, state):
    x, y, vx, vy = state
    r1 = np.sqrt((x + mu)**2 + y**2)
    r2 = np.sqrt((x - 1 + mu)**2 + y**2)
    ax = 2*vy + x - (1-mu)*(x+mu)/r1**3 - mu*(x-1+mu)/r2**3
    ay = -2*vx + y - (1-mu)*y/r1**3 - mu*y/r2**3
    return [vx, vy, ax, ay]

# 초기 조건
x0, y0_pos = 0.7, 0.0
vx0, vy0 = 0.0, 1.5

state0 = [x0, y0_pos, vx0, vy0]
t_span = (0, 20)
t_eval = np.linspace(*t_span, 5000)

sol = solve_ivp(restricted_3body, t_span, state0, t_eval=t_eval, rtol=1e-11)
x, y, vx, vy = sol.y

# 야코비 상수 C_J
v2 = vx**2 + vy**2
r1 = np.sqrt((x + mu)**2 + y**2)
r2 = np.sqrt((x - 1 + mu)**2 + y**2)
CJ = v2 - (x**2 + y**2) - 2*((1-mu)/r1 + mu/r2)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))
axes[0].plot(x, y, color='steelblue', linewidth=0.5)
axes[0].set_xlabel('x')
axes[0].set_ylabel('y')
axes[0].set_title('제한 3체 궤도 (회전 좌표계)')
axes[0].set_aspect('equal')

axes[1].plot(sol.t, CJ, color='darkorange')
axes[1].axhline(CJ[0], color='red', linestyle=':', label=f'초기 C_J = {CJ[0]:.6f}')
axes[1].set_xlabel('시간 t')
axes[1].set_ylabel('야코비 상수 C_J')
axes[1].set_title(f'야코비 상수 드리프트: {np.max(np.abs(CJ-CJ[0])):.2e}')
axes[1].legend()

plt.tight_layout()
plt.savefig('jacobi_rotating.png', dpi=150)
plt.show()
```

### 실험 3 — 레오노믹 진자에서 에너지 비보존

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

g = 9.8
m = 1.0
l0 = 1.0
alpha = 0.05  # 길이 변화율 [m/s]

def variable_pendulum(t, y):
    theta, omega = y
    l = l0 + alpha * t
    ldot = alpha
    # 오일러-라그랑주: d/dt(ml²ω) = -mgl sinθ + ...
    # ml²θ̈ + 2ml·l̇·ω = -mgl sinθ
    # θ̈ = -g/l sinθ - 2(l̇/l)ω
    theta_ddot = -g/l * np.sin(theta) - 2*(ldot/l)*omega
    return [omega, theta_ddot]

y0 = [np.pi/4, 0.0]
t_span = (0, 15)
t_eval = np.linspace(*t_span, 3000)

sol = solve_ivp(variable_pendulum, t_span, y0, t_eval=t_eval, rtol=1e-10)
theta, omega = sol.y

l_arr = l0 + alpha * sol.t
T = 0.5 * m * l_arr**2 * omega**2
V = -m * g * l_arr * np.cos(theta)
E = T + V

plt.figure(figsize=(10, 4))
plt.plot(sol.t, E, color='crimson', label='E = T+V (레오노믹)')
plt.plot(sol.t, T, color='steelblue', linestyle='--', label='T')
plt.plot(sol.t, V, color='seagreen', linestyle=':', label='V')
plt.xlabel('시간 t [s]')
plt.ylabel('에너지 [J]')
plt.title('레오노믹 진자: 에너지 비보존 (길이가 늘어나며 일을 받음)')
plt.legend()
plt.tight_layout()
plt.savefig('rheonomic_pendulum.png', dpi=150)
plt.show()

print(f"초기 에너지: {E[0]:.4f} J")
print(f"최종 에너지: {E[-1]:.4f} J")
print(f"에너지 변화: {E[-1]-E[0]:.4f} J (+: 외부에서 일 입력)")
```

---

<div align="center">

[◀ 이전: 뇌터 정리 (역학)](./01-noether-theorem.md) · [🏠 README](../README.md) · [다음: 운동량·각운동량 ▶](./03-momentum-angular-momentum.md)

</div>
