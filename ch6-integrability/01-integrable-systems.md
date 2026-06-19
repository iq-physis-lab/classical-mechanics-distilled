# 01. 적분가능계

*왜 어떤 해밀턴 계는 완전히 풀리는가 — 리우빌–아놀트 정리와 작용–각 변수의 구조*

## 🎯 핵심 질문

$N$ 자유도 해밀턴 계가 **완전히 풀린다**는 것은 정확히 무엇을 의미하는가? 단순히 닫힌 해석해가 존재한다는 뜻인가, 아니면 더 깊은 기하학적 구조가 있는가? 그리고 그 구조가 존재할 때 위상 공간의 궤도는 어떤 모양을 갖는가?

이 질문에 대한 답이 **리우빌–아놀트 적분가능성(Liouville–Arnold integrability)** 이다. 핵심 조건은 두 가지다:

1. $N$ 자유도 계에 **$N$ 개의 독립적인 보존량** $F_1, F_2, \ldots, F_N$ 이 존재한다.
2. 이 보존량들이 **포아송 대합 조건(involution)** 을 만족한다: $\{F_i, F_j\} = 0 \quad \forall\, i, j$.

이 두 조건이 충족되면 계의 운동은 위상 공간 속 $N$-차원 토러스($\mathbb{T}^N$) 위에 갇히고, 그 위에서 **준주기(quasiperiodic)** 운동을 한다.

## 🌍 어디서 나타나나

적분가능계는 자연에서 드물지만 결코 인공적인 개념이 아니다. 실제 물리 맥락에서 다음과 같은 형태로 나타난다.

- **조화 진동자**: $N$개의 비결합 진동자로 이루어진 계. 각 진동자의 에너지 $E_k = \frac{1}{2}(p_k^2 + \omega_k^2 q_k^2)$ 가 독립 보존량이며 자명하게 대합을 이룬다.
- **중심력 문제**: 에너지 $E$, 각운동량 $L$, (3차원의 경우) $L_z$ — 세 보존량이 $N=3$ 자유도를 완전히 고정한다. 케플러 문제에서 편심률 벡터(룽게–렌츠 벡터)가 추가 보존량을 제공한다.
- **강체 자유 회전(오일러 톱)**: 각운동량의 세 성분이 완전 적분가능성을 보장한다.
- **칼로게로–모저(Calogero–Moser) 모델**: $N$ 입자 상호작용 계의 적분가능성이 정확히 $N$ 개의 보존량으로 증명된다.
- **솔리톤 방정식(KdV, 사인–고든)**: 무한 자유도 적분가능 계의 장 이론적 버전 (→ L3).

## 🔍 직관의 함정

**"보존량이 많을수록 좋다"는 착각.** 임의의 해밀턴 계에서 에너지는 항상 보존된다. 그러나 에너지 하나만으로는 $2N-1$ 차원 에너지 면 위 어디든 돌아다닐 수 있다. 보존량이 $N$개 있어야 비로소 운동이 $N$-차원 면으로 제한된다.

**"대합 조건은 기술적인 디테일"이라는 착각.** 포아송 괄호 $\{F_i, F_j\} = 0$ 은 단순한 수학적 편의가 아니다. 이 조건이 없으면 보존량들이 서로 독립적인 방향을 제한하지 않아, 운동의 기하학적 구조가 토러스가 되지 않는다. 예컨대 $SO(3)$ 대칭의 각운동량 성분들 $\{L_i, L_j\} = \epsilon_{ijk} L_k \neq 0$ 은 대합을 이루지 않아 3자유도 계를 완전히 고정하지 못한다.

**"적분가능하면 예측 가능하고, 아니면 카오스"라는 이분법.** 현실은 더 복잡하다. 적분가능 계는 완전히 예측 가능하지만, 아주 작은 섭동에도 토러스가 부서질 수 있다(→ KAM, `03-perturbation-kam.md`).

## ⚙️ 제1원리 유도

### 리우빌–아놀트 정리의 구성

$2N$-차원 위상 공간 $(q_k, p_k)$ 에서 해밀턴 함수 $H$ 와 $N$ 개의 독립 대합 보존량 $F_1 = H, F_2, \ldots, F_N$ 이 주어졌다고 하자.

**단계 1: 공통 수준면은 콤팩트 다양체다.**

고정된 값 $F_k = c_k$ 에 의해 정의되는 공통 수준면
$$\mathcal{M}_c = \{(q,p) : F_k(q,p) = c_k,\ k=1,\ldots,N\}$$
이 연결되고 콤팩트하면, $\mathcal{M}_c \cong \mathbb{T}^N$ (N-토러스)임을 보일 수 있다.

**단계 2: 작용 변수(action variable) 정의.**

토러스 $\mathbb{T}^N$ 위의 기본 사이클 $\gamma_k$ ($k$번째 독립 루프)를 따른 적분으로 작용 변수를 정의한다:
$$\boxed{I_k = \frac{1}{2\pi} \oint_{\gamma_k} p \, dq}$$

이 $I_k$ 들은 심플렉틱 형식 $\omega = \sum_k dp_k \wedge dq_k$ 에 대해 토러스의 위상수학적 불변량이며, 따라서 운동 중 변하지 않는다 ($\dot{I}_k = 0$).

**단계 3: 각 변수(angle variable) 정의와 해밀턴 방정식.**

정준 변환 $(q, p) \to (I, \theta)$ 를 수행하면 새 좌표에서 해밀턴 함수는 $\theta_k$ 에 의존하지 않는다:
$$H = H(I_1, I_2, \ldots, I_N)$$

이는 $I_k$ 들이 정준 운동량이고, $\theta_k$ 들이 순환 좌표이기 때문이다. 해밀턴 방정식은:
$$\dot{I}_k = -\frac{\partial H}{\partial \theta_k} = 0 \quad \Rightarrow \quad I_k = \text{const}$$
$$\dot{\theta}_k = \frac{\partial H}{\partial I_k} \equiv \omega_k(I) = \text{const}$$

따라서 해는:
$$\theta_k(t) = \omega_k t + \theta_k(0) \quad \square$$

**단계 4: 토러스 위 준주기 운동.**

$\theta_k \in [0, 2\pi)$ 이고 $\dot\theta_k = \omega_k$ 이므로 운동은 $N$-토러스 위에서 일정한 각속도로 진행한다. 진동수비 $\omega_i / \omega_j$ 가 유리수이면 궤도는 닫히고(주기 운동), 무리수이면 토러스 위에 조밀하게 분포한다(준주기 운동).

**조화 진동자 예시 확인.**

$H = \sum_k \frac{p_k^2 + \omega_k^2 q_k^2}{2}$ 에서 작용 변수:
$$I_k = \frac{1}{2\pi} \oint p_k \, dq_k = \frac{E_k}{\omega_k}$$
각 변수: $\theta_k = \omega_k t + \phi_k$. 이는 정확히 위 결과와 일치한다. $\square$

## 🧪 실험·관측 증거

- **케플러 궤도의 닫힘**: 중력 퍼텐셜 $V \propto 1/r$ 은 타원 궤도(닫힌 궤도)를 낳는다. 이는 숨겨진 대칭(룽게–렌츠 벡터)에 의한 추가 보존량 덕분이며, 리우빌–아놀트 구조의 직접적 귀결이다.
- **NMR 스펙트럼의 선명도**: 자기 공명에서 관측되는 날카로운 스펙트럼 선은 준주기 운동의 이산 진동수 구조를 반영한다.
- **분자 스펙트럼**: 이원자 분자의 진동–회전 스펙트럼은 적분가능 해밀턴계(케플러 + 조화진동자)의 근사로 정확히 기술된다.
- **입자 가속기 빔 안정성**: 선형 빔 광학은 적분가능 해밀턴 계로 기술되며, 베타트론 진동수 $\omega_x, \omega_y$ 가 작용–각 변수 언어로 정확히 분석된다.

## 🔬 경계

리우빌–아놀트 적분가능성에는 명확한 한계가 있다.

- **비콤팩트 수준면**: 수준면 $\mathcal{M}_c$ 가 비콤팩트이면 토러스 구조가 성립하지 않는다 (예: 쌍곡선 궤도).
- **보존량의 독립성 조건**: $dF_1 \wedge \cdots \wedge dF_N \neq 0$ 이 수준면 위에서 거의 모든 점에서 성립해야 한다. 이것이 깨지는 점(임계점)에서 토러스가 퇴화한다.
- **$N+1$ 번째 보존량의 존재**: 완전 적분가능 계보다 보존량이 더 많은 경우(초적분가능, superintegrable)에는 궤도가 더 낮은 차원의 다양체 위에 놓인다.
- **섭동의 민감성**: 완전 적분가능 해밀턴 함수에 아무리 작은 섭동 $\epsilon H_1$ 을 가해도 일부 토러스는 파괴된다 (→ `03-perturbation-kam.md`).
- **무한 자유도**: 장 이론에서의 적분가능성은 별도의 프레임워크(역산란 변환, Lax 쌍)를 요구한다 (→ L3).

## 🧬 횡단 원리

적분가능성 구조는 고전역학을 넘어 광범위하게 나타난다.

- **양자역학**: 작용 변수의 양자화 $I_k = n_k \hbar$ 가 보어–좀머펠트 양자화 조건이다 (→ `02-adiabatic-invariants.md`, → L3). 분리변수가 가능한 슈뢰딩거 방정식은 고전적 적분가능계에 대응한다.
- **열역학·통계역학**: 에르고딕 가설은 "계가 위상 공간을 균등하게 방문한다"를 요구하는데, 적분가능 계는 에르고딕이지 않다(토러스 위에만 머문다). 이것이 볼츠만의 에르고딕 가설을 위반하는 적분가능계의 핵심 특성이다.
- **정보이론**: 적분가능계의 낮은 엔트로피 생성률은 양자 정보 스크램블링(scrambling) 연구와 연결된다.
- **기하학**: 작용–각 변수는 위상 공간의 심플렉틱 기하학의 자연스러운 좌표계이며, 아놀트–류빌 정리는 심플렉틱 위상수학의 핵심 결과다.

## 🪜 창발

더 낮은 수준의 원리에서 적분가능성이 어떻게 창발하는가?

적분가능성은 **대칭으로부터 창발**한다. 뇌터 정리에 의해 연속 대칭 → 보존량. $N$ 개의 **가환(commuting) 대칭** 이 존재하면 자동으로 $N$ 개의 대합 보존량이 생성된다.

그러나 이것이 전부가 아니다. **숨겨진 대칭(hidden symmetry)** 이 있는 계는 명시적인 공간 대칭 없이도 추가 보존량을 가진다. 케플러 문제의 룽게–렌츠 벡터가 대표적 예다 — 이것은 $1/r$ 퍼텐셜의 특수한 형태에서 창발하는 동적 대칭이다.

토러스 구조 자체는 **가환군 $\mathbb{T}^N$의 작용** 에서 창발한다. 리 군론적으로, $N$ 개의 독립 가환 벡터장이 있으면 그것들의 흐름이 $N$-토러스를 생성한다.

## 📐 예측·반증

리우빌–아놀트 이론이 만드는 검증 가능한 예측:

1. **스펙트럼 구조**: 적분가능 계에서 에너지 준위는 $E = H(n_1\hbar, n_2\hbar, \ldots, n_N\hbar)$ 형태로 양자화된다. 실제 분자 스펙트럼에서 이 구조가 관측되면 고전 적분가능성의 증거다.
2. **푸앵카레 단면**: 적분가능 계의 푸앵카레 단면(→ `04-threshold-of-chaos.md`)은 부드러운 곡선(KAM 토러스의 단면)만 보여야 하며, 흩뿌려진 점이 없어야 한다.
3. **선형 엔트로피 성장 없음**: 적분가능 계에서는 코모로고프–시나이 엔트로피가 0이다. 즉, 양의 리아푸노프 지수가 없다.

**반증 조건**: 위상 공간에서 양의 리아푸노프 지수가 측정되거나, 푸앵카레 단면에 흩뿌려진 영역이 나타나면, 계는 적분가능하지 않다.

## 🤔 다음 질문

- 파라미터가 천천히 변할 때 작용 변수 $I_k$ 는 얼마나 잘 보존되는가? (→ `02-adiabatic-invariants.md`)
- 작은 섭동 $\epsilon H_1$ 을 가하면 어떤 토러스가 살아남고 어떤 것이 파괴되는가? (→ `03-perturbation-kam.md`)
- 비적분 계에서 운동이 어떻게 카오스로 전이하는가? (→ `04-threshold-of-chaos.md`)
- 작용 변수의 양자화가 어떻게 보어 모형을 넘어 현대 반고전 이론으로 이어지는가? (→ L3)

---

```
원리: N 자유도 해밀턴계에 N개의 독립 대합 보존량이 존재하면,
      위상 공간의 궤도는 N-토러스 위에 갇히고 작용 변수 I_k는
      운동의 적분이며, 각 변수 θ_k = ω_k t + const 로 균일하게 진행한다.

경계: 비콤팩트 수준면, 보존량 임계점, 무한 자유도 장 이론에서는
      별도의 프레임워크가 필요하다.

창발: N개의 가환 연속 대칭 또는 숨겨진 동적 대칭으로부터 창발한다.
```

---

```
🧩 Principle — $N$ 자유도 해밀턴계에 $N$개의 독립 대합 보존량 $\{F_i, F_j\}=0$ 이 존재하면, 위상 공간의 궤도는 $N$-토러스 위에 갇히고 작용 변수 $I_k$는 상수, 각 변수는 $\theta_k = \omega_k t + \text{const}$ 로 균일 진행한다.
🔬 Boundary  — 비콤팩트 수준면(쌍곡선 궤도), 보존량 임계점($dF_1\wedge\cdots\wedge dF_N=0$인 점), 또는 $N+1$번째 보존량(초적분가능)이 있을 때 토러스 구조가 퇴화하거나 변한다.
🪜 Emergence — $N$개의 가환 연속 대칭(뇌터)으로부터 대합 보존량이 창발 → 작은 섭동 $\epsilon H_1$ 아래 일부 토러스 파괴 → KAM 이론 및 카오스(→ L2 `03`, `04`)로 이어진다.
```

---

## 📝 연습문제

**문제 1 (기초)** 2자유도 조화 진동자 $H = \frac{p_1^2}{2} + \frac{\omega_1^2 q_1^2}{2} + \frac{p_2^2}{2} + \frac{\omega_2^2 q_2^2}{2}$ 에서 작용 변수 $I_1, I_2$ 를 명시적으로 계산하고, $H$ 를 $I_1, I_2$ 의 함수로 표현하라. 진동수비 $\omega_1/\omega_2 = p/q$ (유리수)일 때와 무리수일 때 궤도의 성질을 비교하라.

<details>
<summary>해설</summary>

각 진동자에 대해 에너지 보존으로부터 $p_k = \sqrt{2E_k - \omega_k^2 q_k^2}$. 타원형 궤도를 한 바퀴 도는 적분:
$$I_k = \frac{1}{2\pi} \oint p_k \, dq_k = \frac{1}{2\pi} \cdot \pi \cdot \sqrt{\frac{2E_k}{\omega_k^2}} \cdot \sqrt{2E_k} = \frac{E_k}{\omega_k}$$

따라서 $H = \omega_1 I_1 + \omega_2 I_2$.

$\omega_1/\omega_2 = p/q$ (유리수)이면 $\theta_1(t) = \omega_1 t + \phi_1$, $\theta_2(t) = \omega_2 t + \phi_2$ 에서 공통 주기 $T = 2\pi p/\omega_1 = 2\pi q/\omega_2$ 후 궤도가 닫힌다(리사주 도형). 무리수이면 2-토러스 위에 조밀하게 분포하여 절대 닫히지 않는다.
</details>

**문제 2 (심화)** 케플러 문제($H = p_r^2/2 + p_\theta^2/(2r^2) - k/r$)에서 극좌표를 이용하여 $I_r = \frac{1}{2\pi}\oint p_r \, dr$, $I_\theta = \frac{1}{2\pi}\oint p_\theta \, d\theta = L/(2\pi) \cdot 2\pi = L$ 을 계산하고, 에너지를 $I_r + I_\theta$ 의 함수로 표현하라. 이로부터 $\omega_r = \omega_\theta$ 임을 보이고, 이것이 케플러 궤도의 닫힘과 어떻게 연결되는가를 설명하라.

<details>
<summary>해설</summary>

$p_\theta = L = $ const (각운동량 보존), $I_\theta = L$.

$p_r = \sqrt{2(E + k/r) - L^2/r^2}$, 이를 $r_{\min}$에서 $r_{\max}$까지 적분 후 닫힌 경로로 두 배:
$$I_r = \frac{1}{2\pi}\oint p_r \, dr = -I_\theta + \frac{k}{\sqrt{-2E}}$$
(복잡한 유수 계산 결과)

따라서 $I_r + I_\theta = k/\sqrt{-2E}$, 즉:
$$E = -\frac{k^2}{2(I_r + I_\theta)^2} \equiv H(I_r + I_\theta)$$

$\omega_r = \partial H/\partial I_r = k^2/(I_r+I_\theta)^3 = \omega_\theta = \partial H/\partial I_\theta$.

$\omega_r = \omega_\theta$ 는 반경 방향 진동수와 각도 방향 진동수가 같음을 의미한다. 즉 한 바퀴 공전할 때 정확히 한 번 근일점에 도달 → 타원 궤도가 닫힌다. 이것이 룽게–렌츠 벡터 보존의 역학적 귀결이다.
</details>

**문제 3 (논문 비평)** Arnold(1963)의 원 논문 "Small denominators and problems of stability of motion in classical and celestial mechanics"에서 리우빌–아놀트 정리의 증명 전략을 요약하라. 특히 "연결되고 콤팩트한 수준면은 토러스다"라는 위상수학적 주장이 어떤 가정에 의존하며, 비콤팩트 경우에 왜 다른 결론이 나오는지를 분석하라.

<details>
<summary>해설</summary>

아놀트의 증명 전략: (1) $N$ 개의 가환 벡터장 $X_{F_k} = \{F_k, \cdot\}$ 이 수준면 위에서 자유 아벨 군의 작용을 정의함을 보인다. (2) 수준면이 콤팩트·연결이면 이 군 작용은 $\mathbb{R}^N/\mathbb{Z}^N \cong \mathbb{T}^N$ 임을 위상수학적으로 보인다.

핵심 가정: (i) 수준면의 연결성과 콤팩트성, (ii) $dF_k$ 들이 수준면 위에서 일차독립(임계점 없음). 가정 (i)가 없으면: 예컨대 쌍곡선 궤도에서 $r \to \infty$ 허용, 수준면이 $\mathbb{R}^N$ 위상을 가질 수 있다. 가정 (ii)가 없으면: 임계점에서 위상이 바뀐다(분기).

비콤팩트 경우, 위상군이 $\mathbb{R}^k \times \mathbb{T}^{N-k}$ 형태가 되어 순수한 토러스 구조가 깨진다.
</details>

## 🧮 수치 실험

### 실험 1 — 2자유도 조화 진동자: 작용–각 변수와 리사주 도형

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 파라미터 설정
omega1, omega2 = 1.0, np.sqrt(2)  # 무리수비
E1, E2 = 1.0, 0.8

# 초기 조건 (작용 변수로부터)
q1_0 = np.sqrt(2 * E1) / omega1
q2_0 = 0.0
p1_0 = 0.0
p2_0 = np.sqrt(2 * E2)

def harmonic_rhs(t, y):
    q1, q2, p1, p2 = y
    dq1 = p1
    dq2 = p2
    dp1 = -omega1**2 * q1
    dp2 = -omega2**2 * q2
    return [dq1, dq2, dp1, dp2]

# 수치 적분
t_span = (0, 200)
t_eval = np.linspace(0, 200, 50000)
sol = solve_ivp(harmonic_rhs, t_span, [q1_0, q2_0, p1_0, p2_0],
                t_eval=t_eval, method='DOP853', rtol=1e-12, atol=1e-14)

# 작용 변수 계산 (시간에 따른 보존성 확인)
q1, q2, p1, p2 = sol.y
I1 = (p1**2 + omega1**2 * q1**2) / (2 * omega1)  # E1/omega1
I2 = (p2**2 + omega2**2 * q2**2) / (2 * omega2)

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# 리사주 도형 (구성 공간)
axes[0].plot(q1, q2, 'b-', lw=0.2, alpha=0.6)
axes[0].set_xlabel(r'$q_1$')
axes[0].set_ylabel(r'$q_2$')
axes[0].set_title(r'리사주 도형 ($\omega_2/\omega_1 = \sqrt{2}$)')
axes[0].set_aspect('equal')

# 작용 변수 보존성
axes[1].plot(sol.t, I1, 'r-', lw=1, label=r'$I_1 = E_1/\omega_1$')
axes[1].plot(sol.t, I2, 'b-', lw=1, label=r'$I_2 = E_2/\omega_2$')
axes[1].axhline(E1/omega1, color='r', ls='--', alpha=0.5)
axes[1].axhline(E2/omega2, color='b', ls='--', alpha=0.5)
axes[1].set_xlabel('시간 $t$')
axes[1].set_ylabel('작용 변수 $I_k$')
axes[1].set_title('작용 변수의 보존성')
axes[1].legend()
axes[1].set_ylim([0, 1.5])

# 각 변수 (선형 성장)
theta1 = np.arctan2(p1 / omega1, q1)
theta2 = np.arctan2(p2 / omega2, q2)
t_short = sol.t[:5000]
axes[2].plot(t_short, np.unwrap(theta1[:5000]) / (2*np.pi), 'r-', lw=1, label=r'$\theta_1/(2\pi)$')
axes[2].plot(t_short, np.unwrap(theta2[:5000]) / (2*np.pi), 'b-', lw=1, label=r'$\theta_2/(2\pi)$')
axes[2].set_xlabel('시간 $t$')
axes[2].set_ylabel(r'$\theta_k / (2\pi)$')
axes[2].set_title('각 변수의 선형 성장')
axes[2].legend()

plt.tight_layout()
plt.savefig('action_angle_harmonic.png', dpi=150)
plt.show()

print(f"I1 변동 (상대): {np.std(I1)/np.mean(I1):.2e}")
print(f"I2 변동 (상대): {np.std(I2)/np.mean(I2):.2e}")
```

### 실험 2 — 케플러 문제: 작용 변수와 토러스 구조

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 케플러 문제: H = (pr² + pθ²/r²)/2 - k/r
k = 1.0
E0 = -0.5  # 속박 궤도
L0 = 0.8   # 각운동량

# 직교 좌표 초기 조건
# 원일점에서 시작: r_max = 최대 거리
discriminant = (k**2 + 2*E0*L0**2)
r_max = (-k + np.sqrt(k**2 + 2*E0*L0**2)) / (2*E0)  # 주의: E0 < 0
r_max = (-k - np.sqrt(k**2 + 2*E0*L0**2)) / (2*E0)

x0 = r_max
y0 = 0.0
vx0 = 0.0
vy0 = L0 / r_max

def kepler_rhs(t, state):
    x, y, vx, vy = state
    r = np.sqrt(x**2 + y**2)
    ax = -k * x / r**3
    ay = -k * y / r**3
    return [vx, vy, ax, ay]

t_span = (0, 100)
t_eval = np.linspace(0, 100, 100000)
sol = solve_ivp(kepler_rhs, t_span, [x0, y0, vx0, vy0],
                t_eval=t_eval, method='DOP853', rtol=1e-12, atol=1e-14)

x, y, vx, vy = sol.y
r = np.sqrt(x**2 + y**2)

# 에너지와 각운동량 (보존량)
E = 0.5*(vx**2 + vy**2) - k/r
L = x*vy - y*vx

# 이론적 작용 변수
I_theta = np.mean(L)
I_r = k/np.sqrt(-2*E0) - I_theta  # 해석적 결과

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(x, y, 'b-', lw=1)
axes[0].plot(0, 0, 'yo', ms=10, label='초점')
axes[0].set_xlabel('$x$')
axes[0].set_ylabel('$y$')
axes[0].set_title('케플러 궤도 (타원)')
axes[0].legend()
axes[0].set_aspect('equal')

axes[1].plot(sol.t, E, 'r-', lw=0.5, label='에너지 $E$')
axes[1].plot(sol.t, L, 'b-', lw=0.5, label='각운동량 $L$')
axes[1].set_xlabel('시간 $t$')
axes[1].set_title('보존량 시간 변화')
axes[1].legend()

plt.tight_layout()
plt.savefig('kepler_action.png', dpi=150)
plt.show()

print(f"에너지 변동: {np.std(E):.2e}")
print(f"각운동량 변동: {np.std(L):.2e}")
print(f"I_θ (수치) = {np.mean(np.abs(L)):.6f}")
print(f"I_r (이론) = {I_r:.6f}")
```

---

<div align="center">

[◀ 이전: 산란](../ch5-oscillation-rigid-central/06-scattering.md) · [🏠 README](../README.md) · [다음: 단열 불변량 ▶](./02-adiabatic-invariants.md)

</div>
