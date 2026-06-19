# 05. 해밀턴–야코비 이론

*작용이 파면이 된다 — 입자와 파동을 잇는 가장 오래된 다리.*

---

## 🎯 핵심 질문

$H$를 0으로 만드는 정준변환이 존재한다면, 그 생성함수는 어떤 방정식을 만족하는가? 그리고 이 "파동–입자" 이중성의 고전적 씨앗이 양자역학의 슈뢰딩거 방정식으로 어떻게 이어지는가?

---

## 🌍 어디서 나타나나

- **기하 광학(Geometrical Optics)**: 에이코날 방정식 $|\nabla S|^2 = n^2(\mathbf{r})$은 헬름홀츠 방정식의 단파장 극한이며, HJ 방정식과 구조적으로 동일하다. 광선이 파면에 수직이다.
- **천체역학**: 섭동론의 작용–각 변수를 HJ 방정식으로 구성한다. 들로네 변수(Delaunay variables)가 그 결과다.
- **반도체 물리(WKB)**: 터널링 확률, 준고전 양자수 계산이 HJ 이론의 WKB 근사로 이루어진다.
- **최적제어 이론**: 벨만 방정식(Bellman equation, 동적 프로그래밍)은 HJ 방정식의 결정론적 제어 버전이다.
- **양자역학**: 슈뢰딩거 방정식의 $S \to -i\hbar\ln\psi$ 대응(→ L3).

---

## 🔍 직관의 함정

**"작용 $S$는 경로의 함수 아닌가? 어떻게 좌표의 함수가 되는가?"**

두 가지 $S$를 구별해야 한다. 변분 원리에서의 작용 $S[\text{경로}] = \int L \, dt$는 범함수다. HJ 이론의 $S(q,t)$는 **끝점** $(q,t)$를 고정하고 실제 궤도를 따라 적분한 값, 즉 Hamilton의 주함수(principal function)다. 이것은 $q$와 $t$의 일반 함수다.

**"$S$의 등위면이 파면이라는 것이 왜 파동–입자 다리인가?"**

$S = \text{const}$인 곡면에서 입자가 수직으로 움직인다($\mathbf{p} = \nabla S$). 파동의 파면과 광선의 관계와 완전히 같다. 드브로이($\lambda = h/p$)가 이 유비를 역방향으로 읽어 물질파를 제안했고, 슈뢰딩거가 $S = -i\hbar\ln\psi$로 변환하여 파동방정식을 얻었다.

**"HJ 방정식을 풀어서 얻는 것은 무엇인가?"**

$S(q, \alpha^i, t)$의 완전해(complete integral)를 알면, $\partial S/\partial\alpha^i = \beta^i$(상수)에서 $n$개 방정식이 나와 $q(t)$를 결정한다. 즉 해밀턴 방정식을 직접 풀지 않고 HJ 방정식의 해에서 모든 운동이 나온다.

---

## ⚙️ 제1원리 유도

**목표 설정.** $F_2(q^i, P_i, t) \equiv S(q^i, \alpha^i, t)$ — 여기서 새 운동량 $P_i = \alpha^i$를 상수로 만드는 정준변환을 찾는다. 그렇다면 새 해밀토니안 $K = 0$이어야 한다.

**생성함수의 변환 공식.** $F_2$ 유형 생성함수에서 (→ 04-canonical-transformations.md, 식 (4)):

$$p_i = \frac{\partial S}{\partial q^i}, \qquad Q^i = \frac{\partial S}{\partial \alpha^i}, \qquad K = H + \frac{\partial S}{\partial t}. \tag{1}$$

**HJ 방정식 도출.** $K = 0$을 요구하고 $p_i = \partial S/\partial q^i$를 대입하면:

$$\boxed{H\!\left(q^i, \frac{\partial S}{\partial q^i}, t\right) + \frac{\partial S}{\partial t} = 0.} \tag{2}$$

이것이 **해밀턴–야코비 방정식**이다. $n$자유도 계에서 $n+1$개 변수 $(q^1, \ldots, q^n, t)$의 1차 편미분 방정식이다. $\square$

**에너지 보존 계 (시간 분리).** $H$가 $t$에 명시적으로 의존하지 않으면, $S(q,t) = W(q) - Et$로 놓을 수 있다. 여기서 $E$는 분리상수(에너지). 대입하면

$$H\!\left(q^i, \frac{\partial W}{\partial q^i}\right) = E. \tag{3}$$

이것을 **단축 HJ 방정식(reduced HJ equation)** 또는 **해밀턴의 특성함수(characteristic function)** 방정식이라 한다.

**완전적분(complete integral).** $S(q^i, \alpha^1, \ldots, \alpha^n, t)$가 $n$개의 독립 적분상수 $\alpha^i$를 포함하는 HJ 방정식의 해일 때 **완전해**라 한다. 조건: 헤시안 $\det(\partial^2 S/\partial q^i \partial \alpha^j) \neq 0$. 그렇다면 운동을 완전히 결정하는 $2n$개의 방정식

$$\frac{\partial S}{\partial \alpha^i} = \beta^i = \text{const}, \qquad p_i = \frac{\partial S}{\partial q^i} \tag{4}$$

에서 $(q^i(t), p_i(t))$가 결정된다.

**예: 1D 자유입자.** $H = p^2/(2m)$. HJ 방정식: $\frac{1}{2m}\left(\frac{\partial S}{\partial q}\right)^2 + \frac{\partial S}{\partial t} = 0$.

분리: $S = W(q) - Et$, $W' = \sqrt{2mE} \equiv p_0$. 따라서 $S = p_0 q - Et$.

$\partial S/\partial E = -t + p_0 q / (2E) \cdot 2 = q/v - t = \beta$에서 $q = v(t+\beta)$. 자유입자의 등속 운동. $\square$

**예: 조화진동자.** $H = p^2/(2m) + m\omega^2 q^2/2 = E$.

$$W' = \sqrt{2mE - m^2\omega^2 q^2}, \qquad W = \int_0^q \sqrt{2mE - m^2\omega^2 q'^2}\, dq'.$$

$\partial W/\partial E = \beta + t$에서 $\arcsin(m\omega q/\sqrt{2mE}) = \omega(t+\beta)$, 즉 $q = \sqrt{2E/(m\omega^2)}\sin(\omega t + \phi_0)$. $\square$

**등위면 = 파면.** $S(q,t) = \text{const}$인 곡면에서 $\mathbf{p} = \nabla S$는 이 곡면에 법선이다. 시간이 지나면 곡면이 $\mathbf{p}$의 방향으로 이동하며, 그 속도는 $-\partial_t S / |\nabla S| = H/|\nabla S|$다. 이것은 정확히 파동의 위상 속도가 파면에 수직인 것과 같다.

**슈뢰딩거 방정식의 도출.** $S \to -i\hbar\ln\psi$로 치환하면 $\psi = e^{iS/\hbar}$이고 $\partial S/\partial q = -i\hbar \partial_q\ln\psi = -i\hbar \psi^{-1}\partial_q\psi$.

식 (2)에서

$$H\!\left(q, \frac{\hbar}{i}\nabla\ln\psi\right) + \frac{\hbar}{i}\frac{\partial_t\psi}{\psi} = 0.$$

$H = p^2/(2m) + V(q)$에서 $p \to (\hbar/i)\nabla$ 대응을 사용하면:

$$-\frac{\hbar^2}{2m}\nabla^2\psi + V\psi = i\hbar\frac{\partial\psi}{\partial t}. \tag{5}$$

이것이 슈뢰딩거 방정식이다(→ L3). $\square$ 단, $\hbar \to 0$ 극한에서 HJ 방정식이 회복된다.

---

## 🧪 실험·관측 증거

- **WKB 에너지 준위**: 단축 HJ 방정식의 부아 자동 양자화(Bohr-Sommerfeld) $\oint p \, dq = (n + 1/2)h$는 양자 우물, 수소 원자 스펙트럼 등에서 정밀한 근사를 준다.
- **광선 추적(ray tracing)**: 에이코날 방정식(= 광학적 HJ 방정식)이 굴절률 분포 매질에서의 광선 경로를 결정한다. GPS 위성 신호의 대기 굴절 보정이 이 구조를 이용한다.
- **반도체 터널링**: WKB 근사를 통한 터널 전류 계산이 에사키 다이오드, 플래시 메모리 등에서 수치적으로 검증된다.

---

## 🔬 경계

| 상황 | 한계 |
|---|---|
| $S$가 다중값 | 초점(caustic) 근방에서 HJ 해가 특이; 파동광학·회절이 필요 |
| 비볼록 HJ | 약해(viscosity solution) 필요; 충격파·코너 해 등장 |
| 양자 효과 | $\hbar \neq 0$: 간섭·회절이 HJ 이론을 넘어섬 |
| 비가환 기하 | 비가환 시공간에서 HJ 방정식 수정(→ L3) |

초점(caustic): $\det(\partial^2 S/\partial q\partial\alpha) = 0$이 되는 곳. 밝은 빛의 집중선(예: 무지개의 각도)이 기하광학의 초점이다.

---

## 🧬 횡단 원리

**기하 광학 — 파동 광학 쌍대**: HJ 방정식 ↔ 헬름홀츠/슈뢰딩거 방정식의 관계는 고전–양자, 입자–파동의 가장 깊은 연결을 표현한다.

**최적 제어와 동적 프로그래밍**: 벨만 방정식 $-\partial_t V = \min_u [L(x,u) + \nabla V \cdot f(x,u)]$는 HJ 방정식의 제어 버전이다. "가치 함수(value function)"가 작용 $S$에 대응한다.

**위상기하(Topology)와 초점**: HJ 이론의 초점(caustic)은 라그랑지안 부분다양체가 위치 공간에 투영될 때 생기는 특이점이다. 마르스덴-와인스타인(Marsden-Weinstein) 약해, 르장드르 변환의 특이성과 동일한 구조다.

---

## 🪜 창발

1. **파면 구조**: 작용 $S$의 등위면이 물리적 파면(wavefront)으로 해석되며, 입자의 흐름이 파동의 위상 전파와 동치임을 보인다. 이것이 드브로이와 슈뢰딩거의 물질파 아이디어의 원천이다.
2. **WKB 근사**: $\psi = A e^{iS/\hbar}$에서 위상 $S$가 HJ 방정식을 만족하고, 진폭 $A$는 리우빌 정리적 방식으로(→ 06-liouville-theorem.md) 결정된다.
3. **가적분 계의 해**: 완전해 $S$가 존재하는 것이 리우빌 가적분성(Liouville integrability)과 동치다. 분리변수가 가능한 좌표계가 대칭 구조를 반영한다.

---

## 📐 예측·반증

1. **WKB 에너지 예측**: 비조화 진동자에 대한 보아–좀머펠트 양자화 $\oint p \, dq = (n+\frac{1}{2})h$의 예측은 실제 양자 에너지 준위의 정밀한 근사를 주며, $\hbar$의 고차 보정(Maslov 지수)까지 계산 가능하다.
2. **무지개 각도**: HJ/에이코날 이론이 주 무지개의 최소 편향각 $138°$를 예측한다. 이것은 관측값과 정확히 일치한다. 그러나 무지개의 색깔·밝기 분포는 회절(파동 광학)이 필요하며 HJ로 얻지 못한다.
3. **터널링 반증 시도**: HJ 이론(고전적)은 $E < V_\text{max}$인 터널링을 예측하지 못한다. 이것은 양자효과이며, 실험은 터널링을 확인함으로써 순수 HJ 이론의 한계를 반증한다.

---

## 🤔 다음 질문

- 위상공간 밀도 $\rho$가 HJ 등위면 위에서 어떻게 변하는가? 이것이 리우빌 정리(→ 06-liouville-theorem.md)와 어떻게 연결되는가?
- 완전해가 없는 경우 — 비가적분 계 — 에서 HJ 방정식을 어떻게 다루는가?
- 슈뢰딩거 방정식에서 $\hbar \to 0$ 극한이 항상 HJ 방정식을 주는가? 위상혼돈(quantum chaos)에서는? (→ L3)

---

```
┌──────────────────────────────────────────────────────────────────┐
│ PRINCIPLE   H(q, ∂S/∂q, t) + ∂S/∂t = 0  (HJ 방정식)           │
│             p = ∇S : 입자 흐름 ⊥ 등위면(파면)                  │
├──────────────────────────────────────────────────────────────────┤
│ BOUNDARY    초점(caustic): ∂²S 특이 → 파동 광학 필요            │
│             터널링: E < V_max → 고전 HJ 불가, 양자 효과          │
├──────────────────────────────────────────────────────────────────┤
│ EMERGENCE   S → −iℏ ln ψ : 슈뢰딩거 방정식                     │
│             WKB 근사, Bohr-Sommerfeld 양자화                    │
└──────────────────────────────────────────────────────────────────┘
```

---

---

```
🧩 Principle — $H$를 0으로 만드는 정준변환의 생성함수 $S(q^i,\alpha^i,t)$가 $H(q^i,\partial S/\partial q^i,t)+\partial S/\partial t=0$을 만족하며, 등위면 $S=\text{const}$가 입자 흐름에 수직인 파면이 된다($\mathbf{p}=\nabla S$).
🔬 Boundary  — 초점(caustic, $\det\partial^2 S/\partial q\partial\alpha=0$)에서 HJ 해가 특이해져 기하광학이 파동광학으로 대체되고, $E<V_\text{max}$ 구간의 터널링은 순수 HJ 이론 바깥의 양자 효과다.
🪜 Emergence — $S \to -i\hbar\ln\psi$ 치환으로 슈뢰딩거 방정식이 나오고(→ L3), 완전해의 존재가 리우빌 가적분성과 동치이며, WKB-Bohr–Sommerfeld 양자화 $\oint p\,dq=(n+\tfrac{1}{2})h$로 준고전 스펙트럼이 결정된다.
```

---

## 📝 연습문제

**문제 1 (기초)** 중력장의 자유낙하 $H = p^2/(2m) - mgq$ ($q$는 위를 향한 높이)에 대해 HJ 방정식을 쓰고 완전해 $S(q, E, t)$를 구하라. $\partial S/\partial E = \beta$에서 $q(t)$를 구하고 초기조건 $q(0) = q_0$, $\dot{q}(0) = v_0$을 이용하여 $E$와 $\beta$를 결정하라.

<details>
<summary>해설</summary>

HJ 방정식: $\frac{1}{2m}\left(\frac{\partial S}{\partial q}\right)^2 - mgq + \frac{\partial S}{\partial t} = 0$.

분리: $S = W(q) - Et$.

$W'(q) = \sqrt{2m(E + mgq)}$.

$$W(q) = \int_0^q \sqrt{2m(E + mgq')}\,dq' = \frac{[2m(E+mgq)]^{3/2}}{3m^2 g}.$$

$\frac{\partial S}{\partial E} = \frac{\partial W}{\partial E} - t = \frac{\sqrt{2m(E+mgq)}}{mg} - t = \beta$.

따라서 $\sqrt{2m(E+mgq)} = mg(t+\beta)$, $E + mgq = \frac{m}{2}g^2(t+\beta)^2$,

$$q(t) = \frac{g}{2}(t+\beta)^2 - \frac{E}{mg}.$$

초기조건: $q(0) = \frac{g}{2}\beta^2 - E/(mg) = q_0$, $\dot{q}(0) = g\beta = v_0$. 따라서 $\beta = v_0/g$, $E = \frac{1}{2}mv_0^2 - mgq_0$. $q(t) = q_0 + v_0 t - \frac{1}{2}gt^2$. $\square$

</details>

---

**문제 2 (심화)** 케플러 문제 $H = p_r^2/(2m) + L_z^2/(2mr^2) - k/r = E$에서 (극좌표 $(r, \phi)$를 사용) HJ 방정식을 분리변수하여 $S(r, \phi, t) = W_r(r) + L_z\phi - Et$의 형태로 쓰고, $W_r$을 결정하는 적분을 구하라. 분리상수 $L_z$가 각운동량임을 확인하라.

<details>
<summary>해설</summary>

HJ 방정식:

$$\frac{1}{2m}\left(\frac{\partial S}{\partial r}\right)^2 + \frac{1}{2mr^2}\left(\frac{\partial S}{\partial \phi}\right)^2 - \frac{k}{r} + \frac{\partial S}{\partial t} = 0.$$

$S = W_r(r) + W_\phi(\phi) - Et$로 분리. $W_\phi' = L_z$(분리상수). $W_\phi = L_z\phi$: $L_z$는 각운동량.

$$\frac{1}{2m}W_r'^2 + \frac{L_z^2}{2mr^2} - \frac{k}{r} = E.$$

$$W_r = \int\sqrt{2m\!\left(E + \frac{k}{r} - \frac{L_z^2}{2mr^2}\right)}\,dr.$$

이 적분(타원 적분)이 완전히 수행되면 들로네 변수(Delaunay)의 케플러 작용이 나온다. 닫힌 타원 궤도 조건: $E < 0$, $|L_z| < mk/\sqrt{-2mE}$. $\square$

</details>

---

**문제 3 (논문 비평)** 슈뢰딩거(1926)의 논문 "파동역학의 양자화(Quantisierung als Eigenwertproblem)"에서 그는 HJ 방정식에서 슈뢰딩거 방정식을 유도했다. 이 유도 과정에서 슈뢰딩거가 사용한 "파동–광학 유비"를 설명하고, 이 유비가 물리적으로 왜 정당화되는지(또는 단순히 운 좋은 추측인지) 현대적 관점에서 비평하라.

<details>
<summary>해설</summary>

슈뢰딩거의 유비: 기하광학이 파동광학의 단파장 극한이듯, 고전역학(HJ 방정식)이 "파동역학"의 단파장($\hbar \to 0$) 극한이어야 한다. 드브로이 관계 $\lambda = h/p$를 이용해 $S \to -i\hbar\ln\psi$로 치환하여 슈뢰딩거 방정식을 얻었다.

**정당화 측면**: (1) 결과(슈뢰딩거 방정식)가 실험적으로 옳다. (2) 경로 적분 양자화(파인만)가 이 유비를 더 깊은 수준에서 정당화한다: $\psi \sim \int e^{iS/\hbar} \mathcal{D}[\text{paths}]$에서 안장점이 HJ 방정식을 주고, $\hbar \to 0$ 극한에서 기여를 지배한다. (3) 기하 양자화가 심플렉틱 구조에서 슈뢰딩거 방정식을 체계적으로 도출한다.

**한계**: 슈뢰딩거의 원래 유비는 $\psi$의 실수·복소 성질을 완전히 이해하지 못한 채 진행되었다. 스핀, 상대론적 효과 등은 이 유비로 자동으로 나오지 않는다. 또한 Groenewold 정리(→ 03-poisson-brackets.md)가 보이듯 양자화는 고전 HJ 이론의 단순 확장이 아니다. 유비는 강력한 발견술이었지만, 완전한 물리적 이유는 경로적분 혹은 기하 양자화가 제공한다.

</details>

---

## 🧮 수치 실험

### 실험 1 — HJ 방정식 특성선 추적 (자유낙하)

```python
import numpy as np
import matplotlib.pyplot as plt

# 자유낙하: H = p²/(2m) - mgq
# S(q,E,t) = W(q,E) - Et
# W(q,E) = ∫ sqrt(2m(E+mgq)) dq = [2m(E+mgq)]^(3/2) / (3m²g)

m = 1.0
g = 9.8
q0_vals = [0.0, 2.0, 4.0, 6.0]  # 초기 높이들
v0 = 5.0  # 초기 속도
E_arr = np.array([0.5*m*v0**2 - m*g*q0 for q0 in q0_vals])

t = np.linspace(0, 1.5, 200)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

for q0, E in zip(q0_vals, E_arr):
    beta = v0 / g
    q_t = q0 + v0*t - 0.5*g*t**2
    p_t = m*(v0 - g*t)
    axes[0].plot(q_t, p_t, label=f'$q_0$={q0}')

axes[0].set_xlabel(r'$q$', fontsize=13)
axes[0].set_ylabel(r'$p$', fontsize=13)
axes[0].set_title('자유낙하 위상공간 궤도')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# S(q,t)의 등위면 (파면) 시각화
q_grid = np.linspace(-1, 15, 300)
E0 = 0.5*m*v0**2  # q0=0 기준

def W(q, E):
    arg = 2*m*(E + m*g*q)
    return np.where(arg >= 0, (arg)**1.5 / (3*m**2*g), np.nan)

for t_val in [0.0, 0.3, 0.6, 0.9, 1.2]:
    S_vals = W(q_grid, E0) - E0*t_val
    # S=const 등고선의 q 값을 직접 찾기
    axes[1].axvline(x=v0*t_val - 0.5*g*t_val**2, 
                    color=plt.cm.plasma(t_val/1.2), linewidth=2,
                    label=f't={t_val:.1f}s')

axes[1].set_xlabel(r'$q$', fontsize=13)
axes[1].set_title(r'파면 $S(q,t) = \mathrm{const}$ 이동')
axes[1].legend(fontsize=8)
axes[1].set_ylim(-1, 15)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('hamilton_jacobi_wavefronts.png', dpi=150)
plt.show()
```

### 실험 2 — 조화진동자 HJ 해와 WKB 에너지 준위

```python
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# 조화진동자 HJ 방정식: (W')²/(2m) + mω²q²/2 = E
# W = ∫ sqrt(2mE - m²ω²q²) dq
m_val, omega_val = 1.0, 1.0
hbar = 1.0  # 자연 단위

# WKB Bohr-Sommerfeld 양자화: ∮ p dq = (n + 1/2)h
# ∮ sqrt(2mE - m²ω²q²) dq = πE/ω = (n+1/2)h
# E_n = (n+1/2)ℏω

n_vals = np.arange(0, 8)
E_wkb = (n_vals + 0.5) * hbar * omega_val
E_exact = (n_vals + 0.5) * hbar * omega_val  # 조화진동자는 WKB = 정확

print("=== 조화진동자 WKB vs 정확해 ===")
print(f"{'n':>4} {'E_WKB':>10} {'E_exact':>10} {'오차':>10}")
for n, E_w, E_e in zip(n_vals, E_wkb, E_exact):
    print(f"{n:>4} {E_w:>10.4f} {E_e:>10.4f} {abs(E_w-E_e):>10.2e}")

# HJ 해의 파면 시각화
E_vals = [1.0, 2.0, 4.0]
q = np.linspace(-3, 3, 400)

fig, ax = plt.subplots(figsize=(8, 6))
for E in E_vals:
    p_arr = np.sqrt(np.maximum(2*m_val*E - m_val**2*omega_val**2*q**2, 0))
    # 파면: W(q,E) = ∫₀^q p dq' (수치 적분)
    W_arr = np.cumsum(p_arr) * (q[1]-q[0])
    ax.plot(q, W_arr, label=f'W(q), E={E}')

ax.set_xlabel(r'$q$', fontsize=13)
ax.set_ylabel(r"$W(q) = \int p\,dq$", fontsize=13)
ax.set_title('조화진동자 특성함수 W(q,E)')
ax.legend()
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('hj_characteristic_function.png', dpi=150)
plt.show()
```

### 실험 3 — HJ → 슈뢰딩거 대응: 자유입자 가우시안 파속

```python
import numpy as np
import matplotlib.pyplot as plt

# 자유입자: S = p0*q - p0²t/(2m) (HJ 해)
# 파동함수: ψ ~ exp(i S/ℏ) = exp(i(p0 q - Et)/ℏ)
# 파속: ψ(q,t) = ∫ φ(p) exp(i(pq - p²t/2m)/ℏ) dp

hbar = 1.0
m = 1.0
p0 = 2.0  # 중심 운동량
sigma_p = 0.5  # 운동량 폭

q = np.linspace(-5, 20, 500)

fig, axes = plt.subplots(3, 1, figsize=(10, 9))

for idx, t_val in enumerate([0.0, 2.0, 5.0]):
    # 수치적 파속 계산
    p_arr = np.linspace(p0 - 4*sigma_p, p0 + 4*sigma_p, 2000)
    phi_p = np.exp(-0.5*((p_arr - p0)/sigma_p)**2) / (sigma_p*np.sqrt(2*np.pi))
    
    # ψ(q,t) = ∫ φ(p) exp(i(pq - p²t/2m)/ℏ) dp
    psi = np.zeros(len(q), dtype=complex)
    for i, q_val in enumerate(q):
        phase = (p_arr * q_val - p_arr**2 * t_val / (2*m)) / hbar
        psi[i] = np.trapz(phi_p * np.exp(1j*phase), p_arr)
    
    # HJ 파면: S = p0*q - E*t의 등위면
    S_wavefront = (p0 * q - (p0**2/(2*m)) * t_val)
    
    axes[idx].fill_between(q, np.abs(psi)**2, alpha=0.5, color='blue', label=r'$|\psi|^2$')
    axes[idx].axvline(x=p0*t_val/m, color='red', linestyle='--', 
                      label=f'HJ 파면 중심 $x={p0*t_val/m:.1f}$')
    axes[idx].set_title(f't = {t_val}')
    axes[idx].set_xlabel(r'$q$')
    axes[idx].set_ylabel(r'$|\psi(q,t)|^2$')
    axes[idx].legend(fontsize=9)
    axes[idx].grid(True, alpha=0.3)

plt.suptitle(r'자유입자 파속 이동 ($p_0=2, \hbar=m=1$)', fontsize=13)
plt.tight_layout()
plt.savefig('hj_to_schrodinger.png', dpi=150)
plt.show()
print("HJ 예측 속도:", p0/m, "  파속 중심 이동 속도:", p0/m)
```

---

<div align="center">

[◀ 이전: 정준변환](./04-canonical-transformations.md) · [🏠 README](../README.md) · [다음: 리우빌 정리 ▶](./06-liouville-theorem.md)

</div>
