# 01. 뇌터 정리 (역학)

*대칭이 있으면 반드시 무언가 변하지 않는다 — 연속 대칭과 보존량의 일대일 대응.*

## 🎯 핵심 질문

왜 에너지, 운동량, 각운동량은 모두 보존될까? 그리고 이 세 가지는 서로 무관한 우연인가, 아니면 하나의 더 깊은 원리에서 비롯되는가?

에밀리 뇌터(Emmy Noether, 1915)가 발견한 답은 단호하다: **모든 연속 대칭(continuous symmetry)은 대응하는 보존량을 낳는다.** 에너지 보존은 시간 병진 대칭의 결과이고, 운동량 보존은 공간 병진 대칭의 결과이며, 각운동량 보존은 회전 대칭의 결과다. 세 법칙은 하나의 정리의 세 가지 적용 사례에 불과하다.

고전역학의 맥락에서 이 정리는 라그랑주 형식주의(→ ch2-lagrangian)를 기반으로 가장 명확하게 표현된다. 작용(action)의 불변성에서 출발하여 어떻게 보존 전류가 필연적으로 도출되는지를 제1원리로부터 추적한다.

## 🌍 어디서 나타나나

뇌터 정리의 흔적은 물리학 전역에 퍼져 있다.

**고전역학:** 중심력 문제(케플러, 조화진동자)에서 각운동량 보존과 에너지 보존이 궤도를 완전히 결정한다. 보존량의 수가 자유도의 수와 같을 때 계는 **적분 가능(integrable)**하며 해석적 해를 갖는다.

**전자기학:** 맥스웰 방정식의 게이지 불변성(U(1) 대칭)은 전하 보존을 낳는다. 이것도 뇌터 정리의 직접적인 적용이다(→ L2 전자기학).

**양자역학:** 해밀토니안이 시간 독립적이면 에너지가 보존된다는 것, 공간 병진 대칭이 있으면 운동량이 보존된다는 것 — 모두 같은 정리의 양자 버전이다.

**입자물리학:** 쿼크 색 대칭(SU(3)), 약한 동위 스핀(SU(2)), 초전하(U(1))에서 비롯되는 보존 전류들이 표준 모형을 떠받친다.

**일상적 예시:** 마찰이 없는 진자를 생각하자. 진자를 왼쪽이나 오른쪽으로 밀어도 운동 방정식이 바뀌지 않는다면(회전 대칭), 각운동량이 보존된다. 마찰을 추가하는 순간 이 대칭이 깨지고 각운동량은 더 이상 보존되지 않는다.

## 🔍 직관의 함정

**함정 1: "대칭이 있으면 운동이 단순해진다"는 오해**

대칭이 보존량을 준다는 것은 맞지만, 그것이 운동을 단순하게 만든다는 보장은 없다. 보존량이 충분하지 않으면 계는 여전히 카오스적일 수 있다. 뇌터 정리는 보존량의 존재를 보장하지, 가적분성(integrability)을 보장하지 않는다.

**함정 2: "이산 대칭도 보존량을 낳는다"**

거울 반사(parity)나 시간 역전은 이산 대칭이다. 뇌터 정리는 **연속** 대칭에만 적용된다. 이산 대칭은 보존되는 연속적 전류를 낳지 않는다(양자역학에서는 선택 규칙을 낳지만, 이는 별개의 이야기다).

**함정 3: "라그랑지안의 불변성"과 "작용의 불변성"을 동일시**

뇌터 정리의 더 일반적인 형태는 라그랑지안이 정확히 불변일 필요가 없고, 전체 시간 미분(total time derivative)만큼 변해도 된다는 것을 허용한다:

$$L \to L + \varepsilon \frac{d\Lambda}{dt}$$

이 경우에도 보존량이 존재하지만, 그 형태가 달라진다. 갈릴레이 부스트가 대표적인 예다(→ 04-galilean-group.md).

**함정 4: 보존량과 적분 상수의 혼동**

운동 방정식을 적분하면 적분 상수가 생긴다. 이것들이 모두 뇌터 보존량인 것은 아니다. 뇌터 보존량은 대칭에서 유도되는 특별한 구조를 갖는다.

## ⚙️ 제1원리 유도

**설정.** 일반화 좌표 $q_i$ ($i = 1, \ldots, n$)와 라그랑지안 $L(q_i, \dot{q}_i, t)$를 갖는 계를 고려한다. 작용은

$$S = \int_{t_1}^{t_2} L(q_i, \dot{q}_i, t)\, dt.$$

**연속 대칭의 정의.** 매개변수 $\varepsilon$에 의한 좌표 변환

$$q_i \to q_i' = q_i + \varepsilon\, \delta q_i(q, \dot{q}, t)$$

을 생각하자. 여기서 $\delta q_i$는 변분(variation)의 방향을 나타내는 함수다. 이 변환이 **대칭**이란 라그랑지안이 1차 근사에서 전체 미분만큼만 변한다는 뜻이다:

$$L(q_i', \dot{q}_i', t) = L(q_i, \dot{q}_i, t) + \varepsilon \frac{d\Lambda}{dt} + O(\varepsilon^2).$$

가장 단순한 경우는 $\Lambda = 0$, 즉 $L$이 정확히 불변인 경우다.

**변분 계산.** $L$의 변화를 $\varepsilon$ 1차까지 계산하면

$$\delta L = \sum_i \left( \frac{\partial L}{\partial q_i} \delta q_i + \frac{\partial L}{\partial \dot{q}_i} \delta \dot{q}_i \right) = \varepsilon \frac{d\Lambda}{dt}.$$

여기서 $\delta \dot{q}_i = \frac{d}{dt}(\delta q_i)$임을 이용하여 두 번째 항을 부분 적분한다:

$$\frac{\partial L}{\partial \dot{q}_i} \delta \dot{q}_i = \frac{d}{dt}\!\left(\frac{\partial L}{\partial \dot{q}_i} \delta q_i\right) - \frac{d}{dt}\!\left(\frac{\partial L}{\partial \dot{q}_i}\right) \delta q_i.$$

따라서

$$\delta L = \sum_i \left[\frac{\partial L}{\partial q_i} - \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i}\right] \delta q_i + \frac{d}{dt}\!\left(\sum_i \frac{\partial L}{\partial \dot{q}_i} \delta q_i\right) = \varepsilon \frac{d\Lambda}{dt}.$$

**오일러-라그랑주 방정식 적용.** 운동 방정식이 성립하는 물리 궤도 위에서는

$$\frac{\partial L}{\partial q_i} - \frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} = 0$$

이 모든 $i$에 대해 성립한다. 따라서 대괄호 안의 항이 사라지고

$$\frac{d}{dt}\!\left(\sum_i \frac{\partial L}{\partial \dot{q}_i} \delta q_i\right) = \varepsilon \frac{d\Lambda}{dt}.$$

**보존량.** $\varepsilon$으로 나누면

$$\frac{d}{dt}\!\left(\sum_i \frac{\partial L}{\partial \dot{q}_i} \delta q_i - \Lambda\right) = 0.$$

따라서 **뇌터 보존량(Noether charge)**

$$\boxed{Q = \sum_i \frac{\partial L}{\partial \dot{q}_i} \delta q_i - \Lambda}$$

은 운동 방정식을 만족하는 모든 궤도에서 시간에 대해 상수다. $\square$

**세 가지 즉각적인 적용.**

(a) **시간 병진:** $t \to t + \varepsilon$이면 $\delta q_i = \dot{q}_i$, $\Lambda = L$. 보존량은

$$Q = \sum_i \frac{\partial L}{\partial \dot{q}_i}\dot{q}_i - L \equiv h,$$

야코비 적분이자 (조건이 맞으면) 에너지다(→ 02-energy-conservation.md).

(b) **공간 병진:** $x \to x + \varepsilon$에서 $\delta q = 1$, $\Lambda = 0$이면 $Q = \frac{\partial L}{\partial \dot{x}} = p_x$, 즉 선운동량(→ 03-momentum-angular-momentum.md).

(c) **회전:** 각도 $\phi \to \phi + \varepsilon$에서 $Q = \frac{\partial L}{\partial \dot{\phi}} = p_\phi$, 즉 각운동량(→ 03-momentum-angular-momentum.md).

## 🧪 실험·관측 증거

뇌터 정리는 직접 '실험'하기 어렵지만, 그 귀결은 모든 물리 실험의 바탕에 깔려 있다.

**에너지 보존의 검증:** 진자 실험, 탄성 충돌, 핵반응에서 Q값 측정 등 수많은 실험이 에너지 보존을 확인한다. 이것은 우리의 실험실이 시간 방향으로 균일하다는(시간 병진 대칭) 사실의 반영이다.

**운동량 보존의 검증:** 충돌 실험(가속기에서의 입자 충돌 포함)은 총운동량이 보존됨을 $10^{-6}$ 수준의 정밀도로 확인한다. 공간이 균일하다는 가정을 검증하는 것이기도 하다.

**대칭 깨짐의 관측:** 약한 핵력은 패리티 대칭을 깬다(우-양 실험, 1957). 이것은 이산 대칭이고 뇌터 정리와 직접 관련은 없지만, 대칭 깨짐이 보존 법칙의 붕괴를 야기한다는 일반 원리의 증거다.

**케플러 제2법칙:** 행성의 면적속도가 일정하다는 것은 회전 대칭에서 비롯되는 각운동량 보존의 직접적인 결과다. 티코 브라헤의 관측(1600년대)이 검증하고, 현대 아스트로메트리가 $10^{-9}$ 수준의 정밀도로 재확인한다.

## 🔬 경계

뇌터 정리가 적용되려면 몇 가지 전제 조건이 필요하다.

**작용 원리의 존재:** 모든 물리 계가 라그랑지안 형식으로 쓰이는 것은 아니다. 마찰, 소산(dissipation)이 있는 계는 일반적인 의미의 라그랑지안을 갖지 않는다. 이런 계에서는 뇌터 정리를 직접 적용할 수 없다.

**연속 대칭의 요구:** 이산 대칭(패리티, 시간 역전, 격자 대칭)에는 뇌터 정리가 적용되지 않는다. 결정 속 전자의 운동은 연속 병진 대칭 대신 격자 주기성을 갖고, 이로부터 유사-운동량(quasi-momentum)이 보존되지만 이는 다른 이론 구조(블로흐 정리)를 요구한다.

**배경 시공간의 균일성:** 라그랑지안이 시간에 명시적으로 의존하면(외부 시간 의존 퍼텐셜 등) 시간 병진 대칭이 깨지고 에너지는 보존되지 않는다. 우주론에서 팽창하는 우주(허블 팽창)는 정확한 시간 병진 대칭을 갖지 않으므로, 우주 전체의 에너지 보존은 미묘한 개념이다.

**일반 상대성:** 곡선 시공간에서는 전역적인 에너지-운동량 보존이 정의되기 어렵다. 킬링 벡터가 있는 경우에만 보존량이 존재한다. 이것은 뇌터 정리의 일반 상대론 버전이 필요한 이유다.

## 🧬 횡단 원리

뇌터 정리는 물리학의 여러 층위를 관통한다.

**→ L0 대칭:** 뇌터 정리는 물리의 언어가 왜 대칭에 집착하는지를 설명한다. 대칭은 미학적 선호가 아니라 보존 법칙의 원천이다. 군(group)의 생성원(generator)이 보존량이 된다는 구조는 리 대수(Lie algebra)의 핵심이다.

**→ L0 차원 해석:** 보존량 $Q$는 작용(action)의 차원 $[E \cdot t]$을 갖거나, 그 분수다. 이것은 무차원 결합 상수를 정의할 때 기준이 된다.

**→ L2 장론(Field Theory):** 연속 계에서 뇌터 정리는 전류 보존 $\partial_\mu j^\mu = 0$으로 일반화된다. 에너지-운동량 텐서 $T^{\mu\nu}$는 시공간 병진 대칭에서 나오는 뇌터 전류다.

**→ L2 양자역학:** 정준 양자화에서 $\{Q, H\} = 0$(포아송 괄호) $\Rightarrow$ $[Q, \hat{H}] = 0$(교환자). 생성원이 해밀토니안과 교환하면 해당 대칭이 양자 상태를 불변으로 남긴다.

**→ 열역학:** 통계역학에서 보존량은 앙상블 분포(정준 분포, 대정준 분포)를 정의하는 라그랑주 승수로 등장한다. 에너지가 보존되기 때문에 온도라는 개념이 의미를 갖는다.

## 🪜 창발

개별 입자 수준의 대칭이 어떻게 거시적 보존 법칙으로 창발하는가?

$N$개 입자계에서 각 입자의 라그랑지안이 동일한 연속 대칭을 공유하면, **총** 뇌터 보존량은 각 입자의 기여의 합이다:

$$Q_{\text{total}} = \sum_{k=1}^N Q_k.$$

이것이 중요한 이유: 충돌 등 내부 상호작용이 아무리 복잡해도 (상호작용 자체가 대칭을 존중하는 한) 총 보존량은 변하지 않는다. 내력(internal forces)은 쌍으로 등장하고, 쌍 기여는 상쇄된다(뉴턴 제3법칙의 라그랑주 버전).

열역학적 한계에서, $N \to \infty$이고 통계적 기술이 필요할 때, 뇌터 보존량은 열역학 상태변수(에너지 → 온도, 입자수 → 화학 퍼텐셜)가 된다. 미시적 대칭이 거시적 열역학 변수로 창발하는 것이다(→ L2 통계역학).

반대 방향: 위상 전이에서 대칭이 자발적으로 깨진다(spontaneous symmetry breaking). 이때 골드스톤 정리(양자장론의 뇌터 정리 귀결)에 따라 질량 없는 보존 모드(골드스톤 보손)가 나타난다. 초유체의 음파, 강자성체의 마그논이 그 예다.

## 📐 예측·반증

**예측 1:** 만약 어떤 상호작용이 공간 병진 대칭을 깨는 항을 포함한다면, 총 선운동량은 보존되지 않아야 한다. 이 예측은 격자 계산(lattice QCD), 핀닝된 자기 소용돌이(pinned magnetic vortex) 등에서 확인된다.

**예측 2:** 뇌터 정리의 역(converse)도 부분적으로 성립한다. 보존량이 존재하면, 적어도 국소적으로 대응하는 대칭이 존재한다(역뇌터 정리). 이것은 새로운 보존량을 발견했을 때 어떤 대칭을 찾아야 하는지 안내한다.

**잠재적 반증:** 에너지 비보존을 관측한다면 — 우주의 시간 병진 대칭이 깨진다는 뜻이다. 현재 우주론적 관측에서는 암흑 에너지와 관련한 미묘한 문제가 있으나, 국소적 에너지 비보존의 직접 증거는 없다.

**탐색 과제:** 중력파 검출기(LIGO, LISA)는 충돌하는 블랙홀 계에서 복사되는 에너지를 측정한다. 이것은 시공간 곡률에서의 에너지-운동량 보존(킬링 벡터를 이용한 뇌터 정리)의 검증이다.

## 🤔 다음 질문

- 뇌터 정리가 에너지 보존을 보장하는 정확한 조건은 무엇인가? 야코비 적분이 에너지와 다를 때는 언제인가? (→ 02-energy-conservation.md)
- 갈릴레이 대칭의 10개 생성원 각각에 어떤 보존량이 대응하는가? (→ 04-galilean-group.md)
- 대칭이 없는 계에서도 '우연히' 보존량이 존재할 수 있는가? (숨겨진 대칭의 개념)
- 작용 원리 없이 — 예를 들어 소산계에서 — 뇌터 정리의 유사물을 구성할 수 있는가?
- 양자장론에서 뇌터 전류의 이상(anomaly)은 무엇이며, 보존 법칙이 양자 수준에서 깨지는 경우는?

---

```
🧩 Principle  — 라그랑지안의 연속 대칭마다 시간 불변 전하 Q = Σ(∂L/∂q̇ᵢ)δqᵢ − Λ 가 존재한다.
🔬 Boundary   — 연속 대칭과 작용 원리의 존재 필요; 소산계·이산 대칭·곡선 시공간에서는 수정 필요.
🪜 Emergence  — 미시적 대칭 → 거시적 보존량(에너지, 운동량) → 열역학 상태변수; 자발 대칭 깨짐 → 골드스톤 모드.
```

## 📝 연습문제

**문제 1 (기초)** 1차원 조화진동자 $L = \frac{1}{2}m\dot{x}^2 - \frac{1}{2}k x^2$에서 시간 병진 대칭을 적용하여 뇌터 보존량을 구하고, 그것이 $E = T + V$와 같음을 확인하라.

<details>
<summary>해설</summary>

시간 병진 $t \to t + \varepsilon$에 대해 $\delta q = \dot{x}$, $\Lambda = L$이다. 뇌터 보존량은

$$Q = \frac{\partial L}{\partial \dot{x}} \dot{x} - L = m\dot{x}^2 - \left(\frac{1}{2}m\dot{x}^2 - \frac{1}{2}kx^2\right) = \frac{1}{2}m\dot{x}^2 + \frac{1}{2}kx^2 = T + V = E.$$

따라서 뇌터 정리는 조화진동자의 에너지 보존을 자동으로 산출한다. $\square$
</details>

**문제 2 (심화)** $N = 2$ 입자계 $L = \frac{1}{2}m_1\dot{\vec{r}}_1^2 + \frac{1}{2}m_2\dot{\vec{r}}_2^2 - V(|\vec{r}_1 - \vec{r}_2|)$에서 공간 병진 대칭 $\vec{r}_i \to \vec{r}_i + \varepsilon \hat{n}$을 적용하여 뇌터 보존량을 구하고, 총 운동량이 보존됨을 보여라. 내력이 제3법칙을 만족함을 라그랑지안 관점에서 해석하라.

<details>
<summary>해설</summary>

$\hat{n}$ 방향 병진에서 $\delta q_1 = \delta q_2 = \hat{n}$, $\Lambda = 0$. 보존량은

$$Q = \frac{\partial L}{\partial \dot{\vec{r}}_1}\cdot\hat{n} + \frac{\partial L}{\partial \dot{\vec{r}}_2}\cdot\hat{n} = (m_1\dot{\vec{r}}_1 + m_2\dot{\vec{r}}_2)\cdot\hat{n} = \vec{P}\cdot\hat{n}.$$

$\hat{n}$이 임의적이므로 $\vec{P} = m_1\dot{\vec{r}}_1 + m_2\dot{\vec{r}}_2$ 전체가 보존된다.

라그랑지안 관점에서 상호작용 퍼텐셜 $V(|\vec{r}_1 - \vec{r}_2|)$는 두 입자의 상대 좌표에만 의존한다. 이는 뉴턴 제3법칙($\vec{F}_{12} = -\vec{F}_{21}$)을 자동으로 담보하며, 공간 병진 대칭의 구체적인 표현이다. $\square$
</details>

**문제 3 (논문 비평)** Goldstein (1951) 『Classical Mechanics』 1판에서는 뇌터 정리를 명시적으로 다루지 않고 순수하게 운동 방정식에서 보존 법칙을 유도한다. 이 접근법의 장단점을 논하고, 뇌터 정리가 제공하는 개념적 부가가치를 서술하라.

<details>
<summary>해설</summary>

**장점(운동 방정식 직접 유도):** 수학적으로 직접적이고, 라그랑지안 형식 없이도 가르칠 수 있다. 개별 보존 법칙의 물리적 의미가 명확하다.

**단점:** 각 보존 법칙을 독립적으로 증명해야 한다. 왜 에너지, 운동량, 각운동량이 보존되는지에 대한 통일된 설명이 없다. 새로운 보존량을 발견하는 방법론적 지침을 제공하지 못한다.

**뇌터 정리의 부가가치:** (1) 세 보존 법칙을 단일 원리에서 유도한다 — 설명의 경제성. (2) 대칭과 보존량의 일대일 대응을 제공하여 새로운 물리 이론을 구성할 때 방법론적 지침이 된다. (3) 대칭이 깨질 때 어떤 보존 법칙이 깨지는지 예측한다. (4) 장론, 양자역학, 일반 상대론으로 직접 일반화된다. Goldstein 후기 판(2판, 3판)에서 뇌터 정리가 포함된 것은 이러한 인식의 변화를 반영한다. $\square$
</details>

## 🧮 수치 실험

### 실험 1 — 뇌터 보존량의 수치 검증 (조화진동자)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 조화진동자 파라미터
m, k = 1.0, 1.0

def harmonic_odes(t, y):
    x, v = y
    return [v, -k/m * x]

# 초기 조건
y0 = [1.0, 0.5]
t_span = (0, 20)
t_eval = np.linspace(*t_span, 2000)

sol = solve_ivp(harmonic_odes, t_span, y0, t_eval=t_eval, method='RK45', rtol=1e-10)

x, v = sol.y
# 뇌터 보존량 Q = E = T + V
Q = 0.5 * m * v**2 + 0.5 * k * x**2

fig, axes = plt.subplots(2, 1, figsize=(10, 6))

axes[0].plot(sol.t, x, label='x(t)', color='steelblue')
axes[0].plot(sol.t, v, label='v(t)', color='coral', linestyle='--')
axes[0].set_ylabel('위치 / 속도')
axes[0].legend()
axes[0].set_title('조화진동자 궤도')

axes[1].plot(sol.t, Q, color='green', label='뇌터 보존량 Q = E')
axes[1].axhline(Q[0], color='red', linestyle=':', label=f'초기값 Q₀ = {Q[0]:.6f}')
axes[1].set_ylabel('Q')
axes[1].set_xlabel('시간 t')
axes[1].legend()
axes[1].set_title(f'보존량 변동: max|ΔQ| = {np.max(np.abs(Q - Q[0])):.2e}')

plt.tight_layout()
plt.savefig('noether_conservation.png', dpi=150)
plt.show()

print(f"Q 최대 변동: {np.max(np.abs(Q - Q[0])):.2e}")
print(f"Q 초기값: {Q[0]:.8f}, 최종값: {Q[-1]:.8f}")
```

### 실험 2 — 대칭 깨짐과 보존량 붕괴

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 시간 의존 퍼텐셜 (시간 병진 대칭 깨짐)
m, k, eps = 1.0, 1.0, 0.1

def broken_sym_odes(t, y):
    x, v = y
    # 퍼텐셜이 시간에 의존: k(t) = k(1 + eps*sin(t))
    k_t = k * (1 + eps * np.sin(t))
    return [v, -k_t / m * x]

y0 = [1.0, 0.0]
t_span = (0, 50)
t_eval = np.linspace(*t_span, 5000)

sol = solve_ivp(broken_sym_odes, t_span, y0, t_eval=t_eval, rtol=1e-10)
x, v = sol.y

# "에너지" (시간 불변 퍼텐셜 가정시)
E_naive = 0.5 * m * v**2 + 0.5 * k * x**2

plt.figure(figsize=(10, 4))
plt.plot(sol.t, E_naive, color='darkorange', label='E (대칭 깨진 계)')
plt.xlabel('시간 t')
plt.ylabel('E')
plt.title('시간 병진 대칭 깨짐 → 에너지 비보존')
plt.legend()
plt.tight_layout()
plt.savefig('symmetry_breaking.png', dpi=150)
plt.show()

print(f"초기 에너지: {E_naive[0]:.4f}")
print(f"최종 에너지: {E_naive[-1]:.4f}")
print(f"상대 변화: {abs(E_naive[-1]-E_naive[0])/E_naive[0]*100:.2f}%")
```

---

<div align="center">

[◀ 이전: 라그랑주 역학 실전](../ch2-lagrangian/06-lagrangian-in-practice.md) · [🏠 README](../README.md) · [다음: 에너지 보존의 조건 ▶](./02-energy-conservation.md)

</div>
