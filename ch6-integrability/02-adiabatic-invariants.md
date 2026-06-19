# 02. 단열 불변량

*파라미터가 천천히 변할 때 작용 변수는 왜 보존되는가 — 단열 정리와 고전적 양자화의 선조*

## 🎯 핵심 질문

진자의 길이가 매우 천천히 변할 때, 진폭은 어떻게 변하는가? 에너지는 보존되는가? 만약 아니라면, 무엇이 보존되는가?

더 일반적으로: 해밀턴 함수 $H(q, p; \lambda(t))$ 가 천천히 변하는 파라미터 $\lambda(t)$ 를 포함할 때, 즉 변화율 $\dot\lambda$ 가 계의 고유 진동수 $\omega$ 에 비해 매우 작을 때($\dot\lambda \ll \lambda \omega$), 어떤 양이 보존되는가?

답은 **작용 변수**
$$\boxed{I = \frac{1}{2\pi} \oint p \, dq}$$
이다. 이것이 **단열 불변량(adiabatic invariant)** 이며, $\lambda$ 가 얼마나 변했는지와 무관하게 운동의 위상학적 불변량으로 남는다.

## 🌍 어디서 나타나나

단열 불변량은 시간 척도 분리가 존재하는 모든 물리 계에서 핵심 역할을 한다.

- **진자 길이 변화**: 줄의 끝을 천천히 잡아당길 때 $E/\omega$ 보존 → 진폭 감소, 에너지 증가.
- **자기 거울(magnetic mirror)**: 플라즈마 물리에서 자기장이 천천히 강해지는 영역으로 진입하는 입자의 자기 모멘트 $\mu = mv_\perp^2/(2B)$ 가 단열 불변량. 이것이 반 알렌대 포획의 원리다.
- **단열 압축**: 기체를 천천히 압축할 때 각 분자의 $E/\omega$ 보존 → $TV^{\gamma-1} = $ const (열역학 단열 과정과 연결).
- **이온 트랩**: 레이저 냉각·트랩에서 진동수를 천천히 변화시키는 단열 조작.
- **보어–좀머펠트 양자화**: $I = nh$ (→ L3). 고전 단열 불변량이 양자수에 해당한다.
- **우주론**: 급팽창(inflation) 중 우주의 크기가 빠르게 변하지만, 충분히 느린 진화에서 단열 불변량이 원시 요동의 스펙트럼을 결정한다.
- **분자 동역학**: Born–Oppenheimer 근사. 전자의 빠른 운동과 핵의 느린 운동의 시간 척도 분리가 단열 근사의 핵심.

## 🔍 직관의 함정

**"천천히 변하면 에너지가 보존된다"는 착각.** 오히려 반대다. 파라미터가 변하면 외부에서 일이 가해지므로 에너지는 일반적으로 변한다. 보존되는 것은 에너지가 아니라 $I = E/\omega$ 다.

**"단열 = 느리기만 하면 된다"는 착각.** 단열 정리의 조건은 $|\dot\lambda/\lambda| \ll \omega$ 이지, $|\dot\lambda| \ll 1$ 이 아니다. 진동수 $\omega$ 에 대한 상대적 느림이다. 또한 공명 통과 시에는 단열 근사가 깨진다 (→ Landau–Zener 전이, → L3).

**"단열 불변량은 항상 정확히 보존된다"는 착각.** 이것은 점근적 결과다. 엄밀히는 $I$ 의 변화가 $O(e^{-\omega/\dot\lambda})$ — 지수적으로 작지만 정확히 0은 아니다. 이 지수적으로 작은 보정이 **단열 이탈(adiabatic breaking)** 을 유발한다.

## ⚙️ 제1원리 유도

### 변수 느린 변화 가정과 작용의 불변성 증명

$H = H(q, p; \lambda)$ 에서 $\lambda = \lambda(\epsilon t)$, $\epsilon \ll 1$.

**단계 1: 준정적 작용 정의.**

$\lambda$ 가 고정된 순간의 에너지 $E(t) = H(q,p;\lambda(t))$ 를 이용해 순간적 작용을 정의한다:
$$I(E, \lambda) = \frac{1}{2\pi} \oint_{H(q,p;\lambda)=E} p \, dq$$

**단계 2: $\dot I$ 계산.**

전미분:
$$\dot I = \frac{\partial I}{\partial E}\dot E + \frac{\partial I}{\partial \lambda}\dot\lambda$$

$H = H(q,p;\lambda)$ 에서 $\dot E = \frac{\partial H}{\partial \lambda}\dot\lambda$.

$\partial I/\partial E = 1/\omega$ (주기 $T = 2\pi/\omega$ 와의 관계로부터, 아래에서 유도):

$$\frac{\partial I}{\partial E} = \frac{1}{2\pi}\oint \frac{\partial p}{\partial E}\bigg|_\lambda dq = \frac{T}{2\pi} = \frac{1}{\omega}$$

(이는 $p = p(q, E, \lambda)$ 를 에너지로 미분하면 $\partial p/\partial E = 1/\dot q$ 이고, $\oint dq/\dot q = T$ 이기 때문.)

**단계 3: 진동 평균(orbital average).**

$$\dot I = \frac{1}{\omega}\dot E + \frac{\partial I}{\partial \lambda}\dot\lambda = \frac{\dot\lambda}{\omega}\left\langle\frac{\partial H}{\partial \lambda}\right\rangle_{\rm orbit} + \dot\lambda \frac{\partial I}{\partial \lambda}$$

여기서 시간 평균 $\langle \cdot \rangle_{\rm orbit}$ 은 한 주기에 대한 평균이다. 핵심 항등식:

$$\frac{\partial I}{\partial \lambda} = -\frac{1}{\omega}\left\langle\frac{\partial H}{\partial \lambda}\right\rangle_{\rm orbit}$$

이를 증명한다. 에너지 면에서:
$$\frac{\partial I}{\partial \lambda}\bigg|_E = \frac{1}{2\pi}\oint \frac{\partial p}{\partial \lambda}\bigg|_E dq$$

$H(q,p;\lambda) = E$ 로부터 $\frac{\partial H}{\partial \lambda} + \frac{\partial H}{\partial p}\frac{\partial p}{\partial \lambda} = 0$, 즉 $\frac{\partial p}{\partial \lambda}\bigg|_E = -\frac{\partial H/\partial \lambda}{\partial H/\partial p} = -\frac{\partial H/\partial \lambda}{\dot q}$.

따라서:
$$\frac{\partial I}{\partial \lambda}\bigg|_E = -\frac{1}{2\pi}\oint \frac{\partial H/\partial \lambda}{\dot q} dq = -\frac{1}{2\pi}\int_0^T \frac{\partial H}{\partial \lambda} dt = -\frac{1}{\omega}\left\langle\frac{\partial H}{\partial \lambda}\right\rangle$$

두 항이 정확히 상쇄:
$$\dot I = \frac{\dot\lambda}{\omega}\left\langle\frac{\partial H}{\partial \lambda}\right\rangle - \frac{\dot\lambda}{\omega}\left\langle\frac{\partial H}{\partial \lambda}\right\rangle = 0 \quad \square$$

이 상쇄는 위상 평균의 결과다. 한 주기보다 훨씬 느리게 변할 때만 성립한다.

### 진자 예시: $E/\omega$ 보존

단진자 $H = p^2/(2ml^2) + mgl(1-\cos\theta)$, 소진폭에서 $\omega = \sqrt{g/l}$.

작용: $I = E/\omega$. 길이 $l(t)$ 가 천천히 변하면:
- $\omega \propto l^{-1/2}$ 이므로 $E \propto \omega \propto l^{-1/2}$
- 진폭 $A \propto \sqrt{E}/\omega \propto l^{1/4}$ (줄 짧아질수록 진폭 작아짐)

검증: $E/\omega = \frac{1}{2}m\omega^2 A^2/\omega = \frac{1}{2}m\omega A^2$, $I \propto \omega A^2 \propto l^{-1/2} \cdot l^{1/2} = $ const. $\square$

## 🧪 실험·관측 증거

- **자기 거울 실험**: Fermi(1954) 가 예측하고 실험실 플라즈마에서 확인된 자기 모멘트 보존. $\mu = mv_\perp^2/2B$ 가 $B$ 가 천천히 변할 때 보존된다.
- **보어 수소 원자**: $I = nh/2\pi = n\hbar$ 의 고전적 유효성. 슈테른–게를라흐 실험에서 간접 확인된 양자화 조건이 고전 단열 불변량의 양자 버전이다.
- **레이저 냉각**: 이온 트랩에서 진동수를 단열적으로 변화시킬 때 양자수 $n$ 이 보존되는 것이 실험으로 확인(NIST, 1990년대).
- **분자 스펙트럼**: Born–Oppenheimer 근사의 정확도가 $m_e/M_{\rm nucleus}$ 의 단열성으로부터 이해된다.

## 🔬 경계

단열 불변성이 깨지는 조건들:

- **빠른 변화**: $|\dot\lambda| \sim \lambda \omega$ 이면 단열 근사 실패. 에너지 전달이 $O(1)$ 이 된다.
- **공명 통과**: $\lambda(t)$ 가 변화하면서 $\omega(\lambda)$ 가 특정 값을 지나칠 때(예: 이온 트랩의 공명 진동수). Landau–Zener 공식: $P_{\rm transition} \approx e^{-2\pi\Delta^2/\hbar|\dot\lambda|}$ (→ L3).
- **혼돈 계**: 단열 불변량은 1자유도에서 정확히 보존(지수적 보정 제외)되지만, 다자유도 계에서는 공명 중첩에 의해 카오스적 확산이 발생한다 (→ `04-threshold-of-chaos.md`).
- **세차 운동(precession)**: 기하학적 위상(베리 위상)이 단열 불변량에 추가 위상을 더한다 (→ L3).
- **초지수적 비단열성**: 비분석적 파라미터 변화는 $O(\epsilon^n)$ 이 아닌 임의로 작은 단열 이탈을 준다.

## 🧬 횡단 원리

단열 불변량의 개념은 물리의 여러 층위를 관통한다.

- **양자역학**: 양자 단열 정리(Born–Fock, 1928) — 해밀턴이 천천히 변하면 계는 순간 고유상태를 따라간다. 고전 $I = E/\omega$ 의 양자 버전은 $I = n\hbar$. 보어–좀머펠트 양자화는 이 연결의 반고전 극한이다 (→ L3).
- **열역학**: 가역 단열 과정에서 $S = $ const. 고전 단열 불변량 $I$ 의 보존이 미시적 수준에서 엔트로피 보존에 해당한다. "느린 변화 = 가역"이라는 통찰의 역학적 기원.
- **베리 위상**: 단열 이동 중 파동 함수가 축적하는 기하학적 위상. 고전 아날로그는 한 사이클 후 각도 변수의 홀로노미(holonomy).
- **우주론**: 인플레이션 중 양자 요동의 단열 진화가 우주 대규모 구조를 결정. 단열 불변량의 우주적 스케일 적용.

## 🪜 창발

**무엇으로부터 단열 불변성이 창발하는가?**

핵심은 **시간 척도 분리**와 **위상 평균(phase averaging)** 이다.

$\dot\lambda \ll \omega$ 일 때, 빠른 위상 $\theta = \omega t$ 에 대한 평균 연산은 느린 변수($I$, $E$)의 동역학을 지배하는 방정식에서 빠른 진동 기여를 소거한다. 이것이 **다중 스케일 분석(multi-scale analysis)** (→ `05-nonlinear-oscillations.md`) 의 본질이다.

위상 공간 기하학적으로: 느린 $\lambda$ 변화에서 에너지 면이 천천히 변형될 때, 그 에너지 면이 둘러싸는 위상 공간의 부피 $\Omega = \oint p \, dq$ 는 **심플렉틱 2-형식의 위상수학적 불변량**으로서 변하지 않는다. 이것이 가장 깊은 창발 기제다.

## 📐 예측·반증

1. **진폭 스케일링 검증**: 진자 길이를 인수 4로 줄이면 진폭은 $A \propto l^{1/4}$ 에 의해 $\sqrt{2}$ 배 감소해야 한다. 실험으로 정밀 검증 가능.
2. **자기 거울 반사 임계각**: $\sin^2\theta_{\rm loss} = B_{\rm min}/B_{\rm max}$. 단열 불변량 $\mu = mv_\perp^2/2B = $ const 에서 직접 유도. Van Allen 대 포획 관측으로 확인.
3. **단열 파괴 임계 속도**: $|\dot\lambda/\lambda| \gtrsim \omega/10$ 이면 $I$ 의 변화가 측정 가능해진다. 실험실 이온 트랩에서 제어된 비단열 실험으로 Landau–Zener 전이율 측정.
4. **반증 조건**: 단열 정리가 성립하는 조건에서 $I$ 가 체계적으로 변한다면, 숨겨진 공명이 있거나 계가 카오스적임을 의미한다.

## 🤔 다음 질문

- 다자유도 계에서 여러 작용 변수 $I_k$ 가 동시에 단열적으로 보존되는가? 공명이 있을 때는? (→ `03-perturbation-kam.md`)
- 단열 근사가 깨지는 상황에서 정확한 전이 확률은 어떻게 계산하는가? (→ L3, Landau–Zener)
- 베리 위상은 단열 불변량과 어떻게 공존하는가? (→ L3)
- 분자 역학에서 Born–Oppenheimer 근사의 정확도 한계는? (→ L3)

---

```
원리: 해밀턴계의 파라미터 λ(t)가 고유 진동수 ω에 비해 천천히 변할 때
      (|λ̇/λ| ≪ ω), 작용 변수 I = (1/2π)∮p dq 는 단열 불변량이다.
      파라미터의 변화량과 무관하게 I ≈ const.

경계: 빠른 변화(|λ̇| ~ λω), 공명 통과, 다자유도 계의 카오스 확산에서
      단열 불변성이 깨진다.

창발: 시간 척도 분리(τ_slow ≫ T_fast)와 위상 평균으로부터 창발.
      심플렉틱 기하학에서는 위상 공간 부피의 위상수학적 불변성이 근원.
```

---

```
🧩 Principle — 파라미터 $\lambda(t)$가 고유 진동수 $\omega$에 비해 천천히 변할 때($|\dot\lambda/\lambda|\ll\omega$), 작용 변수 $I=(1/2\pi)\oint p\,dq$ 는 단열 불변량으로 보존되며, 변화량과 무관하게 $\Delta I = O(e^{-\omega/|\dot\lambda|})$에 그친다.
🔬 Boundary  — $|\dot\lambda|\sim\lambda\omega$인 빠른 변화, 진동수 공명 통과(Landau–Zener 전이), 또는 다자유도 계의 공명 중첩(카오스 확산)에서 단열 불변성이 깨진다.
🪜 Emergence — 시간 척도 분리($\tau_{\rm slow}\gg T_{\rm fast}$)와 궤도 위상 평균의 두 항이 정확히 상쇄하여 $\dot I=0$이 창발 → 보어–좀머펠트 양자화 $I=n\hbar$(→ L3)의 고전적 선조.
```

---

## 📝 연습문제

**문제 1 (기초)** 용수철 상수 $k(t) = k_0 (1 + \epsilon t)$ ($0 < \epsilon \ll \omega_0 = \sqrt{k_0/m}$) 인 조화 진동자에서, 시간 $t = 0$ 에서 $A_0, \omega_0$ 이었을 때, 시간 $t = T$ ($T \ll 1/\epsilon$) 에서의 진폭 $A(T)$ 를 단열 불변량 $I = E/\omega$ 을 이용하여 구하라.

<details>
<summary>해설</summary>

$\omega(t) = \sqrt{k(t)/m} = \omega_0 \sqrt{1+\epsilon t} \approx \omega_0(1+\epsilon t/2)$ (느린 변화).

$I = E/\omega = \frac{1}{2}m\omega^2 A^2 / \omega = \frac{1}{2}m\omega A^2 = $ const.

따라서 $\omega(t) A(t)^2 = \omega_0 A_0^2$, 즉:
$$A(t) = A_0 \sqrt{\frac{\omega_0}{\omega(t)}} = A_0 (1+\epsilon t)^{-1/4}$$

용수철이 강해질수록($k$ 증가, $\omega$ 증가) 진폭은 감소. 에너지는 $E(t) = \frac{1}{2}m\omega(t)^2 A(t)^2 = I\omega(t) \propto (1+\epsilon t)^{1/2}$ 로 증가 — 외부 일이 가해지기 때문.
</details>

**문제 2 (심화)** 자기 거울에서 균일하지 않은 자기장 $B(z)$ 속을 운동하는 전하 $q$, 질량 $m$ 인 입자를 고려하자. 입자의 자기 모멘트 $\mu = mv_\perp^2/(2B)$ 가 단열 불변량임을 보이고, 이로부터 자기 거울 임계각 $\sin^2\theta_0 = B_{\min}/B_{\max}$ 를 유도하라. (단, $\theta_0$ 는 $B_{\min}$ 지점에서 속도 벡터와 자기장 방향이 이루는 각도이다.)

<details>
<summary>해설</summary>

사이클로트론 운동의 작용 변수: $I = \frac{1}{2\pi}\oint p_\perp \, d\ell = \frac{mv_\perp}{qB} \cdot mv_\perp = \frac{mv_\perp^2}{\omega_c} = \frac{mv_\perp^2}{qB/m} \cdot \frac{m}{m}$

더 직접적으로: $I = \frac{mv_\perp^2}{2B} \cdot \frac{1}{\omega_c/(2\pi)} \cdot \frac{1}{2\pi} \cdot \ldots$ 보다는 직접:
$\mu \equiv mv_\perp^2/(2B)$ 가 단열 불변량임을 에너지 보존과 결합:

에너지 보존: $\frac{1}{2}m(v_\perp^2 + v_\parallel^2) = E = $ const.
단열 불변량: $\mu = mv_\perp^2/(2B) = $ const $\Rightarrow v_\perp^2 = 2\mu B/m$.

$v_\parallel^2 = 2E/m - 2\mu B/m$.

반사 조건: $v_\parallel = 0$, 즉 $B_{\max} = E/\mu = mv_\perp^2(B_{\min})/(2\mu) = B_{\min} v^2/v_\perp^2(B_{\min})$.

$v_\perp(B_{\min}) = v\sin\theta_0$ 이므로 $\sin^2\theta_0 = B_{\min}/B_{\max}$. $\square$

손실 원뿔: $\theta_0 < \arcsin\sqrt{B_{\min}/B_{\max}}$ 인 입자는 반사되지 못하고 거울을 탈출한다.
</details>

**문제 3 (논문 비평)** Landau & Lifshitz 『역학』(§49)의 단열 불변량 처리와 Berry(1984)의 기하학적 위상 논문을 비교하라. 고전 단열 불변량이 양자 단열 정리로 넘어갈 때 무엇이 새로 나타나는가(베리 위상)? 그리고 고전 역학에서 베리 위상에 해당하는 것은 무엇인가?

<details>
<summary>해설</summary>

Landau–Lifshitz: $I = E/\omega$ 보존을 위상 평균으로 증명. 순수히 위상 공간 기하학적 접근. 베리 위상에 대한 언급 없음(1960년 이전 시각).

Berry(1984): 해밀턴이 파라미터 공간 $\mathbf{R}(\lambda_1, \lambda_2, \ldots)$ 를 천천히 한 바퀴 돌 때 파동 함수가 동적 위상 $e^{-i\int E\,dt/\hbar}$ 외에 **기하학적 위상** $e^{i\gamma_n}$ 을 축적한다. $\gamma_n = \oint \langle n|\nabla_R|n\rangle \cdot d\mathbf{R}$ (베리 연결의 적분).

고전 아날로그: Hannay(1985)가 발견. 각 변수 $\theta$ 가 아단열 보정으로 $\Delta\theta_{\rm Hannay}$ 를 얻는다. 이것이 고전 베리 위상 = 홀로노미. 예: 푸코 진자의 세차 각도가 Hannay 각의 고전 예.

핵심 차이: 양자에서는 위상이 관측 가능(간섭 실험). 고전에서는 각도 변수의 이동으로만 나타난다.
</details>

## 🧮 수치 실험

### 실험 1 — 천천히 변하는 진자: 단열 불변량 보존 확인

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def slowly_varying_pendulum(epsilon=0.01, t_max=200.0, n_points=100000):
    """
    진자 길이 l(t) = l0*(1 + epsilon*t) 의 단열 불변량 I = E/omega 보존 확인.
    소각도 근사: omega(t) = sqrt(g/l(t))
    """
    g = 9.8
    l0 = 1.0
    omega0 = np.sqrt(g / l0)
    
    # 초기 조건: 작은 각도 진동
    theta0 = 0.1  # rad
    dtheta0 = 0.0
    
    def rhs(t, y):
        theta, dtheta = y
        l_t = l0 * (1.0 + epsilon * t)
        omega_t = np.sqrt(g / l_t)
        ddtheta = -omega_t**2 * np.sin(theta)  # 정확한 비선형 방정식
        return [dtheta, ddtheta]
    
    t_eval = np.linspace(0, t_max, n_points)
    sol = solve_ivp(rhs, [0, t_max], [theta0, dtheta0],
                    t_eval=t_eval, method='DOP853', rtol=1e-11, atol=1e-13)
    
    t = sol.t
    theta, dtheta = sol.y
    l_t = l0 * (1.0 + epsilon * t)
    omega_t = np.sqrt(g / l_t)
    
    # 에너지 (소각도 근사)
    E_t = 0.5 * l_t**2 * dtheta**2 + g * l_t * (1 - np.cos(theta))
    # 정확한 E/omega (단열 불변량)
    I_t = E_t / omega_t
    # 이론: I = (1/2) * g * l0 * theta0^2 / omega0 = (1/2)*l0^(3/2)*sqrt(g)*theta0^2
    I_theory = 0.5 * g * l0 * theta0**2 / omega0
    
    fig, axes = plt.subplots(1, 3, figsize=(15, 5))
    
    # 진동 포락선
    axes[0].plot(t, theta, 'b-', lw=0.5, alpha=0.7)
    amp_theory = theta0 * (l_t / l0)**0.25  # A ∝ l^{1/4}
    axes[0].plot(t, amp_theory, 'r--', lw=1.5, label=r'이론 포락선 $A\propto l^{1/4}$')
    axes[0].plot(t, -amp_theory, 'r--', lw=1.5)
    axes[0].set_xlabel('시간 $t$')
    axes[0].set_ylabel(r'$\theta(t)$')
    axes[0].set_title(f'진자 진동 ($\epsilon={epsilon}$)')
    axes[0].legend()
    
    # 단열 불변량 I = E/omega
    axes[1].plot(t, I_t / I_theory, 'g-', lw=0.8)
    axes[1].axhline(1.0, color='k', ls='--', lw=1.5)
    axes[1].set_xlabel('시간 $t$')
    axes[1].set_ylabel(r'$I(t)/I_{\rm theory}$')
    axes[1].set_title('단열 불변량 $I = E/\omega$ 보존')
    axes[1].set_ylim([0.95, 1.05])
    
    # 에너지 변화 (보존되지 않음)
    axes[2].plot(t, E_t / E_t[0], 'r-', lw=0.8, label='에너지 $E$')
    axes[2].plot(t, omega_t / omega0, 'b-', lw=0.8, label=r'$\omega/\omega_0$')
    axes[2].set_xlabel('시간 $t$')
    axes[2].set_ylabel('정규화된 값')
    axes[2].set_title('에너지는 변하지만 $I=E/\\omega$ 는 보존')
    axes[2].legend()
    
    plt.tight_layout()
    plt.savefig('adiabatic_pendulum.png', dpi=150)
    plt.show()
    
    print(f"단열 불변량 I 변동 (상대): {np.std(I_t)/np.mean(I_t):.4e}")
    print(f"에너지 변화율: {(E_t[-1]-E_t[0])/E_t[0]*100:.2f}%")

slowly_varying_pendulum(epsilon=0.005)
```

### 실험 2 — 단열 파괴: 빠른 변화에서의 이탈

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def adiabaticity_check():
    """
    epsilon(변화율)을 바꾸며 단열 불변량 보존도 측정.
    epsilon << omega: 보존 / epsilon ~ omega: 이탈
    """
    g = 9.8
    l0 = 1.0
    omega0 = np.sqrt(g / l0)
    theta0 = 0.1
    
    epsilons = np.logspace(-3, 0, 20)  # 아주 느림부터 빠름까지
    I_deviations = []
    
    for epsilon in epsilons:
        t_max = min(10.0 / epsilon, 500.0)  # l이 10배 증가하는 시간
        n_pts = max(10000, int(t_max * 100))
        
        def rhs(t, y):
            theta, dtheta = y
            l_t = l0 * (1.0 + epsilon * t)
            omega_t = np.sqrt(g / l_t)
            return [dtheta, -omega_t**2 * np.sin(theta)]
        
        sol = solve_ivp(rhs, [0, t_max], [theta0, 0.0],
                        max_step=0.01/omega0, rtol=1e-10, atol=1e-12)
        
        t = sol.t
        theta, dtheta = sol.y
        l_t = l0 * (1.0 + epsilon * t)
        omega_t = np.sqrt(g / l_t)
        E_t = 0.5 * l_t**2 * dtheta**2 + g * l_t * (1 - np.cos(theta))
        I_t = E_t / omega_t
        I_deviations.append(np.std(I_t) / np.mean(I_t))
    
    fig, ax = plt.subplots(figsize=(8, 5))
    ax.loglog(epsilons / omega0, I_deviations, 'bo-', lw=1.5, ms=5)
    ax.axvline(1.0, color='r', ls='--', label=r'$\epsilon=\omega_0$ (단열 한계)')
    ax.set_xlabel(r'$\epsilon/\omega_0$ (변화 속도 / 진동수)')
    ax.set_ylabel(r'$\sigma_I / \langle I \rangle$ (단열 불변량 변동)')
    ax.set_title('단열성 파라미터와 불변량 보존도')
    ax.legend()
    ax.grid(True, which='both', alpha=0.3)
    plt.tight_layout()
    plt.savefig('adiabaticity_breakdown.png', dpi=150)
    plt.show()

adiabaticity_check()
```

---

<div align="center">

[◀ 이전: 적분가능계](./01-integrable-systems.md) · [🏠 README](../README.md) · [다음: 섭동과 KAM 정리 ▶](./03-perturbation-kam.md)

</div>
