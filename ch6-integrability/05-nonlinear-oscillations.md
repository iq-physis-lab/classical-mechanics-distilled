# 05. 비선형 진동

*진폭이 진동수를 결정한다 — Duffing 방정식, 다중 스케일 분석, 그리고 약한 비선형의 세계*

## 🎯 핵심 질문

조화 진동자 $\ddot x + \omega_0^2 x = 0$ 의 진동수는 진폭과 무관하다. 그러나 실제 진자, 분자 진동, 결정 격자 모두 **비조화(anharmonic)** 성분을 가진다. 비선형 항이 작을 때($\epsilon \ll 1$) 무슨 일이 생기는가?

$$\ddot x + x + \epsilon x^3 = 0 \quad \text{(Duffing 방정식, 비결합)}$$

직선적인 섭동론은 금세 실패한다 — **영년항(secular term)** $t\cos t$ 가 등장해 해가 발산한다. 올바른 방법은 **다중 스케일 분석(multiple-scale analysis)** 이며, 이를 통해:

$$\omega(A) = 1 + \frac{3}{8}\epsilon A^2 + O(\epsilon^2)$$

즉, **진동수가 진폭에 의존한다**. 이것이 비선형 진동의 핵심이며, KAM 이론의 진동수 이동, 공명 파괴, 그리고 카오스 전이의 미시적 기원이다.

## 🌍 어디서 나타나나

진폭 의존 진동수는 비선형 계 어디서나 나타난다.

- **단진자**: $\omega(A) = \omega_0\left(1 - \frac{A^2}{16} - \frac{11A^4}{3072} - \cdots\right)$ ($A$: 각진폭). 진폭이 크면 주기가 길어진다.
- **Duffing 진동자**: $V = x^2/2 + \epsilon x^4/4$ (경화 용수철), 또는 $V = x^2/2 - \epsilon x^4/4$ (연화 용수철). 많은 기계·전기 시스템의 표준 비선형 모형.
- **양자 조화 진동자 보정**: 분자 퍼텐셜의 Morse 퍼텐셜 $V = D_e(1-e^{-\alpha r})^2$ 의 비조화 보정항이 진동 스펙트럼 간격 불균일성을 설명한다.
- **BEC(보스-아인슈타인 응축)**: 비선형 슈뢰딩거(GP) 방정식의 솔리톤 진동수 이동.
- **광섬유 비선형 광학**: Kerr 효과에서 세기 의존 굴절률 → 비선형 위상 이동.
- **격자 진동(포논)**: 비조화 격자 진동이 열팽창과 열전도도를 결정한다.
- **MEMS 공진기**: 나노·마이크로 공진기에서 Duffing 비선형이 주파수-진폭 관계를 지배.

## 🔍 직관의 함정

**"작은 비선형이니 작은 보정만 준다"는 착각.** 시간이 지남에 따라 보정이 누적된다. 1차 섭동론의 영년항 $\epsilon t \sin t$ 는 $t \sim 1/\epsilon$ 이 되면 0차항과 비슷한 크기가 된다. 즉, $t \gg 1/\epsilon$ 에서 나이브한 섭동론은 완전히 실패한다.

**"비선형이면 에너지 보존이 깨진다"는 착각.** 비결합 비선형 보존계에서 에너지는 여전히 보존된다. 비선형성은 진동수를 이동시키고 파형을 변형시키지만, 에너지 보존을 깨지 않는다.

**"진동수 이동이 관측 불가능할 정도로 작다"는 착각.** MEMS 공진기에서 $\epsilon A^2 \sim 0.01$ 이더라도 $\omega$ 의 0.5% 이동이 센서 정밀도 내에서 관측된다. 또한 이 이동이 커지면 공명 불안정성으로 이어진다 (→ `03-perturbation-kam.md`).

**"다중 스케일은 단순한 계산 트릭"이라는 착각.** 다중 스케일 분석은 물리적으로 의미 있는 분리: 빠른 시간 척도 $T_0 = t$ 와 느린 시간 척도 $T_1 = \epsilon t$, $T_2 = \epsilon^2 t$ 등이 실제로 독립 변수다. 이것이 단열 불변량(→ `02-adiabatic-invariants.md`)과 같은 구조다.

## ⚙️ 제1원리 유도

### 나이브 섭동론과 영년항의 등장

$\ddot x + x + \epsilon x^3 = 0$, 초기 조건 $x(0) = A$, $\dot x(0) = 0$.

$x = x_0 + \epsilon x_1 + O(\epsilon^2)$ 로 치환하면:

**0차**: $\ddot x_0 + x_0 = 0 \Rightarrow x_0 = A\cos t$

**1차**: $\ddot x_1 + x_1 = -x_0^3 = -A^3\cos^3 t = -\frac{A^3}{4}(3\cos t + \cos 3t)$

우변의 $3\cos t$ 항이 **강제 공명(forcing at natural frequency)** 을 일으킨다. 특수해:

$$x_1 = \frac{3A^3}{8} t\sin t - \frac{A^3}{32}\cos 3t$$

첫 항 $\frac{3A^3}{8}t\sin t$ 이 **영년항(secular term)** — $t$ 와 함께 선형으로 성장. $t \sim 8/(3A^2\epsilon)$ 에서 0차항과 비슷해져 섭동 전개 붕괴. $\square$

### 다중 스케일 분석 (Lindstedt–Poincaré / 다중 스케일)

**방법 1: Lindstedt–Poincaré (진동수 직접 보정)**

해의 진동수 자체가 $\epsilon$ 에 의해 이동함을 처음부터 가정:
$$\omega^2 = 1 + \epsilon\omega_2 + O(\epsilon^2)$$
$$x = x_0(\tau) + \epsilon x_1(\tau) + \cdots, \quad \tau = \omega t$$

Duffing 방정식을 $\tau$ 에 대해 다시 쓰면:
$$\omega^2 x'' + x + \epsilon x^3 = 0$$

**0차** ($\epsilon^0$): $x_0'' + x_0 = 0 \Rightarrow x_0 = A\cos\tau$

**1차** ($\epsilon^1$): $x_1'' + x_1 = -x_0^3 - \omega_2 x_0'' = -A^3\cos^3\tau + \omega_2 A\cos\tau$

$\cos^3\tau = \frac{3}{4}\cos\tau + \frac{1}{4}\cos 3\tau$ 를 이용:

$$x_1'' + x_1 = \left(\omega_2 A - \frac{3A^3}{4}\right)\cos\tau - \frac{A^3}{4}\cos 3\tau$$

영년항 제거 조건: $\cos\tau$ 계수 = 0:
$$\omega_2 A - \frac{3A^3}{4} = 0 \Rightarrow \omega_2 = \frac{3A^2}{4}$$

따라서:
$$\omega^2 = 1 + \frac{3\epsilon A^2}{4} + O(\epsilon^2)$$
$$\omega = \sqrt{1 + \frac{3\epsilon A^2}{4}} \approx 1 + \frac{3\epsilon A^2}{8} + O(\epsilon^2) \quad \square$$

$$\boxed{\omega(A) = 1 + \frac{3}{8}\epsilon A^2 + O(\epsilon^2)}$$

이것이 **진폭 의존 진동수(amplitude-dependent frequency)** 의 핵심 결과다.

$x_1$ 의 특수해:
$$x_1 = \frac{A^3}{32}(\cos 3\tau - \cos\tau) + \text{const}\cdot\cos\tau$$

전체 1차 해 (초기 조건 $x_1(0)=0$, $x_1'(0)=0$ 으로부터):
$$x(\tau) \approx A\cos\tau + \frac{\epsilon A^3}{32}(\cos 3\tau - \cos\tau) + O(\epsilon^2)$$

**방법 2: 다중 스케일 분석 (독립 시간 척도)**

$T_0 = t$, $T_1 = \epsilon t$. $x = x_0(T_0, T_1) + \epsilon x_1(T_0, T_1) + \cdots$.

$d/dt = \partial/\partial T_0 + \epsilon \partial/\partial T_1 + \cdots$

**0차**: $\partial^2 x_0/\partial T_0^2 + x_0 = 0$

$$x_0 = A(T_1) e^{iT_0} + \text{c.c.}$$

진폭 $A(T_1)$ 이 느린 시간에 의존함을 허용.

**1차**: 영년항 제거 → 진폭 방정식:
$$2i\frac{\partial A}{\partial T_1} + 3|A|^2 A = 0$$

$A = \frac{a}{2}e^{i\psi}$ ($a$: 실수 진폭)으로 쓰면:
$$\frac{da}{dT_1} = 0 \Rightarrow a = \text{const}$$
$$\frac{d\psi}{dT_1} = \frac{3a^2}{8} \Rightarrow \psi = \frac{3a^2}{8}T_1 = \frac{3\epsilon a^2}{8}t$$

따라서 $x_0 = a\cos\left(t + \frac{3\epsilon a^2}{8}t + \phi_0\right) = a\cos\left[\left(1+\frac{3\epsilon a^2}{8}\right)t + \phi_0\right]$

진동수: $\omega = 1 + \frac{3\epsilon A^2}{8}$. 같은 결과. $\square$

### 단진자에서의 적용

$\ddot\theta + \sin\theta = 0$. $\sin\theta = \theta - \theta^3/6 + \theta^5/120 - \cdots$

Duffing 형태: $\ddot\theta + \theta - \theta^3/6 = 0$, 즉 $\epsilon = -1/6$ (연화 용수철).

$$\omega(A) = 1 - \frac{A^2}{16} + O(A^4) \quad (A\text{: 각진폭})$$

이것이 단진자의 잘 알려진 비선형 보정이다. 큰 진폭에서 주기가 길어진다.

완전한 비선형 공식:
$$T = 4\int_0^{A} \frac{d\theta}{\sqrt{2(\cos\theta - \cos A)}} = 4K(\sin(A/2)) / \omega_0$$

$K$: 제1종 완전 타원 적분.

## 🧪 실험·관측 증거

- **진자 주기 측정**: $L=1$ m 진자에서 $A = 30°$ 일 때 $T \approx 2.026$ s (선형 예측 $2.006$ s 보다 1% 길다). 스톱워치로도 측정 가능한 차이.
- **MEMS 공진기**: 나노미터 진폭에서 Duffing 비선형이 측정됨. $\omega(A) - \omega_0 \propto A^2$ 의 선형 관계가 여러 실험 그룹에서 확인(Chan et al., 2001).
- **분자 진동 스펙트럼**: $n$번째 진동 준위 에너지 $E_n = \hbar\omega_e(n+1/2) - \hbar\omega_e x_e (n+1/2)^2 + \cdots$ 에서 비조화 상수 $x_e$ 가 진폭 의존 진동수의 양자 버전. HCl, CO 등에서 정밀 측정.
- **BEC 솔리톤 진동**: 조화 트랩 속 BEC의 Gross–Pitaevskii 방정식에서 비선형 진동수 이동이 실험으로 확인 (MIT, 1999).

## 🔬 경계

비선형 진동 이론의 한계:

- **공명 근처**: $\omega_0 \approx \omega_{\rm drive}$ 에서 강제 비선형 진동(강제 Duffing)은 히스테리시스, 다중 안정 상태, 준주기 운동, 카오스가 나타난다.
- **큰 진폭**: 섭동 전개는 $\epsilon A^2 \ll 1$ 에서만 타당. 진폭이 커지면 KAM 구조 전체가 관련된다 (→ `03-perturbation-kam.md`).
- **다자유도 비선형**: 두 모드 사이의 내부 공명($\omega_2 \approx 3\omega_1$ 등)에서 에너지 교환이 일어난다(페르미 공명). 단일 모드 분석 불충분.
- **소산 Duffing**: 감쇠 + 구동이 있으면 이상 어트랙터, 구조 안정성 파괴 등이 나타난다 (→ L3).
- **영년항의 재등장**: 다중 스케일에서도 고차 $\epsilon^n$ 에서 새로운 영년항이 나타날 수 있다 (RG 방법이 더 체계적).

## 🧬 횡단 원리

- **작용–각 언어**: 비선형 진동수 $\omega(A) = \omega(I)$ 는 작용 변수 $I$ 의 함수다. Lindstedt–Poincaré 결과는 $H(I) = \omega_0 I + \frac{3\epsilon}{8m^2\omega_0^2}I^2 + \cdots$ 의 형태로 적혀, 작용-각 그림 안에서 자연스럽게 이해된다.
- **KAM과 연결**: 진폭 의존 진동수 $\omega(I)$ 가 있어야 KAM의 비퇴화 조건 $\det(\partial^2H/\partial I^2) \neq 0$ 이 성립한다. 즉, 비선형 보정이 KAM 이론의 전제 조건을 제공한다 (→ `03-perturbation-kam.md`).
- **재규격화군(RG)**: 영년항의 반복 제거가 RG 흐름의 구조와 동일하다. Chen–Goldenfeld–Oono의 RG 섭동론이 이것을 체계화했다.
- **양자 비조화**: 비조화 진동자의 양자 에너지 준위 $E_n \propto n + \alpha n^2 + \cdots$ 가 고전 $\omega(A)$ 의 WKB/보어-좀머펠트 양자화로 얻어진다 (→ L3).
- **광학 솔리톤**: 비선형 슈뢰딩거 방정식(NLSE)의 솔리톤 진동수 이동이 Duffing 진동수 이동의 장 이론 버전 (→ L3).

## 🪜 창발

**비선형으로부터 진동수 이동의 창발:**

$V(x) = \omega_0^2 x^2/2 + \lambda x^4/4$ (경화 퍼텐셜). 에너지 보존:
$$E = \frac{\dot x^2}{2} + \frac{\omega_0^2 x^2}{2} + \frac{\lambda x^4}{4}$$

진폭 $A$ 에서 $\dot x = 0$: $E = \frac{\omega_0^2 A^2}{2} + \frac{\lambda A^4}{4}$.

주기:
$$T = 4\int_0^A \frac{dx}{\sqrt{2(E-V(x))}} = \frac{4}{\sqrt{\lambda}} \int_0^1 \frac{du}{\sqrt{(A^2-\omega_0^2 A^2 u^2/\lambda - u^4 A^4/2)/(2/\lambda)}}$$

이를 $\lambda A^2/\omega_0^2 \ll 1$ 로 전개하면:
$$T = \frac{2\pi}{\omega_0}\left(1 - \frac{3\lambda A^2}{4\omega_0^2} + O(\lambda^2)\right)$$

따라서 $\omega = 2\pi/T \approx \omega_0\left(1 + \frac{3\lambda A^2}{4\omega_0^2}\right)$. $\square$

비선형은 퍼텐셜 우물을 조화 우물에서 변형시키고, 그 기하학적 변형이 진동 주기를 바꾼다. 이것이 진동수 이동의 가장 직접적인 기하학적 창발이다.

## 📐 예측·반증

1. **주기-진폭 관계**: $T(A) = T_0(1 + c_1 A^2 + c_2 A^4 + \cdots)$ 에서 계수 $c_1 = -3\epsilon/(8\omega_0^2)$. 진자에서 $c_1 = -1/16$ 을 측정 가능.
2. **3차 조화파 생성**: 비선형 해 $x \approx A\cos\omega t + \frac{\epsilon A^3}{32}\cos 3\omega t$ 에서 기본 진동수의 3배 성분이 나타난다. 진폭비 $x_3/x_1 \approx \epsilon A^2/32$ 측정 가능.
3. **MEMS 측정**: 진동 진폭 $A$ 의 함수로 공진 진동수를 측정하면 $\Delta\omega \propto A^2$ 선형 관계가 성립해야 한다.
4. **반증 조건**: 진폭 의존 진동수가 관측되지 않는다면, 계가 순수 조화(비선형 항 없음)이거나, 비선형 항이 대칭성에 의해 사라지는 경우(예: 홀수 비선형이 없는 짝함수 퍼텐셜).

## 🤔 다음 질문

- 진동수 이동이 충분히 커지면 어떤 일이 생기는가? 이것이 어떻게 KAM 구조 파괴와 연결되는가? (→ `03-perturbation-kam.md`)
- 강제 비선형 진동에서 히스테리시스와 준주기 운동이 어떻게 나타나는가? (→ L3)
- 여러 자유도의 비선형 진동에서 내부 공명과 에너지 교환이 어떻게 일어나는가? (→ L3, 모드 결합)
- 세 형식(뉴턴, 라그랑주, 해밀턴)에서 비선형 진동이 각각 어떻게 기술되는가? (→ `../ch7-synthesis/01-three-formalisms-compared.md`)

---

```
원리: 약한 비선형 진동자 ẍ + x + εx³ = 0 의 해는 다중 스케일 분석으로
      ω(A) = 1 + (3ε/8)A² + O(ε²) 를 준다. 진동수가 진폭에 의존하며,
      나이브 섭동론의 영년항은 이 진동수 이동을 올바르게 처리함으로써 제거된다.
      ε > 0: 경화(stiffening), ε < 0: 연화(softening).

경계: εA² ≪ 1 조건, 공명 근처(히스테리시스), 소산 계(이상 어트랙터),
      다자유도 내부 공명.

창발: 퍼텐셜 우물의 기하학적 변형(비조화성)으로부터 진동수 이동이 창발.
      KAM 비퇴화 조건(∂²H/∂I² ≠ 0)의 미시적 기원이 이 비선형 보정이다.
```

---

```
🧩 Principle — Duffing 방정식 $\ddot x + x + \epsilon x^3 = 0$을 다중 스케일(Lindstedt–Poincaré) 분석하면 영년항이 제거되고 진폭 의존 진동수 $\omega(A)=1+\tfrac{3\epsilon}{8}A^2+O(\epsilon^2)$가 얻어진다; $\epsilon>0$은 경화(stiffening), $\epsilon<0$은 연화(softening).
🔬 Boundary  — $\epsilon A^2\gg 1$이면 섭동 전개 붕괴; 강제 공명 근처에서 히스테리시스·다중 안정·준주기 운동 출현; 다자유도 내부 공명($\omega_2\approx 3\omega_1$ 등)에서 단일 모드 분석 불충분.
🪜 Emergence — 퍼텐셜 우물의 비조화 변형(기하학적 비선형)으로부터 진동수 이동이 창발 → KAM 비퇴화 조건 $\det(\partial^2 H/\partial I^2)\neq 0$의 미시적 기원(→ `03-perturbation-kam`) → 양자 비조화 보정 $E_n\propto n+\alpha n^2$(→ L3).
```

---

## 📝 연습문제

**문제 1 (기초)** 연화 용수철 Duffing 방정식 $\ddot x + x - \epsilon x^3 = 0$ ($\epsilon > 0$, $x(0) = A$, $\dot x(0) = 0$) 에서 Lindstedt–Poincaré 방법을 적용하여 1차 진동수 보정을 구하라. 경화 용수철($+\epsilon x^3$)과 부호를 비교하고, 진폭이 커질 때 단진자의 행동이 연화 용수철과 일치하는지 확인하라.

<details>
<summary>해설</summary>

$x = x_0 + \epsilon x_1 + \cdots$, $\omega = 1 + \epsilon\omega_2 + \cdots$, $\tau = \omega t$.

0차: $x_0 = A\cos\tau$.

1차 우변: $-(-x_0^3) - \omega_2 x_0'' = A^3\cos^3\tau + \omega_2 A\cos\tau$
$= \frac{3A^3}{4}\cos\tau + \frac{A^3}{4}\cos 3\tau + \omega_2 A\cos\tau$

영년항 제거: $\omega_2 A + \frac{3A^3}{4} = 0 \Rightarrow \omega_2 = -\frac{3A^2}{4}$

$$\omega = 1 - \frac{3\epsilon A^2}{8} + O(\epsilon^2)$$

연화: $\epsilon > 0$ 이면 $\omega < 1$ — 진폭이 커질수록 느려진다. 단진자: $\sin\theta \approx \theta - \theta^3/6$ 에서 $\epsilon = 1/6$, 따라서 $\omega \approx 1 - A^2/16$. 진폭이 클수록 주기가 길어지는 것과 일치.
</details>

**문제 2 (심화)** 다중 스케일 분석을 이용하여 감쇠 비선형 진동자 $\ddot x + 2\gamma\dot x + x + \epsilon x^3 = 0$ ($\gamma \ll 1$, $\epsilon \ll 1$) 의 진폭 방정식을 유도하라. 진폭이 시간에 따라 어떻게 변하는지, 그리고 $\epsilon = 0$ 일 때의 결과와 어떻게 연결되는지를 설명하라.

<details>
<summary>해설</summary>

$T_0 = t$, $T_1 = \epsilon t$ (또는 $\gamma t$ — 두 척도 중 느린 것). $x = x_0 + \epsilon x_1 + \cdots$.

0차: $x_0 = a(T_1)e^{iT_0} + \text{c.c.}$

1차 영년항 조건 ($e^{iT_0}$ 계수 = 0):
$$2i\frac{\partial A}{\partial T_1} + 2i\gamma A + 3|A|^2 A = 0$$

$A = \frac{a}{2}e^{i\psi}$ 로 쓰면:
$$\frac{da}{dT_1} = -\gamma a \Rightarrow a(T_1) = a_0 e^{-\gamma T_1} = a_0 e^{-\gamma\epsilon t}$$

진폭의 느린 지수적 감쇠.

$$\frac{d\psi}{dT_1} = \frac{3a^2}{8} \Rightarrow \psi = \frac{3}{8}\int_0^{T_1} a_0^2 e^{-2\gamma T_1'} dT_1' = \frac{3a_0^2}{16\gamma}(1-e^{-2\gamma T_1})$$

진동수: $\omega(t) = 1 + \epsilon\frac{d\psi}{dT_1} = 1 + \frac{3\epsilon a^2(t)}{8}$ — 진폭이 감소하면서 진동수가 선형 값($\omega=1$)으로 복귀.

$\epsilon = 0$: $\psi = 0$, $a \propto e^{-\gamma t}$ — 표준 감쇠 조화 진동자.
</details>

**문제 3 (논문 비평)** Nayfeh & Mook 『Nonlinear Oscillations』(Wiley, 1979) 제3장과 Jordan & Smith 『Nonlinear Ordinary Differential Equations』 제5장을 비교하라. Lindstedt–Poincaré 방법, 다중 스케일 방법, 평균화(averaging) 방법이 각각 어떤 조건에서 더 유리한가? 이 세 방법이 Duffing 방정식에 적용될 때 동일한 결과를 주는지 확인하고, 더 높은 차수 계산에서 어떤 방법이 더 효율적인지를 논하라.

<details>
<summary>해설</summary>

세 방법 비교:

**Lindstedt–Poincaré**: 주기적 해를 직접 구성. 진동수 보정을 가장 자연스럽게 처리. 단점: 감쇠계나 비주기적 천이 현상 다루기 어려움. 모든 계산이 $\tau = \omega t$ 로 균일화된 시간에서 이루어져 구현이 명확.

**다중 스케일**: 진폭과 위상의 느린 진화를 명시적으로 추적. 감쇠, 변조, 과도 현상에 유리. 단점: 여러 시간 척도 정의가 복잡해질 수 있음.

**평균화 (Krylov–Bogoliubov)**: 빠른 진동을 먼저 평균. 물리적으로 직관적. 수렴 증명이 엄밀함(Bogoliubov–Mitropolski). 단점: 고차로 가면 평균화 절차가 번거로움.

Duffing에서 1차 결과: 세 방법 모두 $\omega = 1 + \frac{3\epsilon A^2}{8}$ 동일.

고차 계산 효율: 다중 스케일이 일반적으로 더 체계적 (특히 2차 이상에서 평균화보다 명확한 계층 구조). 재규격화군(RG) 방법이 가장 체계적이지만 물리적 직관이 가장 약함.
</details>

## 🧮 수치 실험

### 실험 1 — Duffing 방정식: 진폭 의존 진동수 측정

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from scipy.fft import fft, fftfreq

def duffing_frequency_shift(epsilon_values=[0.1, 0.3, 0.5], A_values=None):
    """
    Duffing 방정식 ẍ + x + ε x³ = 0 에서
    진폭 A에 따른 진동수 ω(A)를 수치 계산하고 이론과 비교.
    """
    if A_values is None:
        A_values = np.linspace(0.1, 1.5, 20)
    
    fig, axes = plt.subplots(1, 2, figsize=(13, 5))
    
    for eps in epsilon_values:
        omega_numerical = []
        omega_theory = []
        
        for A in A_values:
            # Duffing 방정식 적분
            def rhs(t, y):
                x, v = y
                return [v, -x - eps*x**3]
            
            # 충분히 긴 시간 적분 후 진동수 추출
            t_max = 200.0
            n_pts = 50000
            sol = solve_ivp(rhs, [0, t_max], [A, 0.0],
                           t_eval=np.linspace(0, t_max, n_pts),
                           method='DOP853', rtol=1e-12, atol=1e-14)
            
            x = sol.y[0]
            t = sol.t
            
            # FFT로 주요 진동수 추출
            N = len(x)
            dt = t[1] - t[0]
            X = np.abs(fft(x[:N]))[:N//2]
            freqs = fftfreq(N, dt)[:N//2]
            
            # 가장 강한 스펙트럼 성분 (기본 진동수)
            # 낮은 주파수 대역만 탐색 (0.5 ~ 2.0 Hz)
            mask = (freqs > 0.5/(2*np.pi)) & (freqs < 2.0/(2*np.pi))
            if np.sum(mask) == 0:
                mask = (freqs > 0.01) & (freqs < 0.5)
            
            peak_idx = np.argmax(X[mask])
            omega_num = 2*np.pi * freqs[mask][peak_idx]
            omega_numerical.append(omega_num)
            
            # 이론값
            omega_th = 1 + 3*eps*A**2/8
            omega_theory.append(omega_th)
        
        axes[0].plot(A_values, omega_numerical, 'o-', ms=4, lw=1.5, 
                    label=f'수치 ($\epsilon={eps}$)')
        axes[0].plot(A_values, omega_theory, '--', lw=1.2, 
                    alpha=0.7, label=f'이론 $1+\\frac{{3\\epsilon}}{{8}}A^2$ ($\epsilon={eps}$)')
    
    axes[0].set_xlabel('진폭 $A$')
    axes[0].set_ylabel(r'진동수 $\omega(A)$')
    axes[0].set_title(r'Duffing 진동수: $\omega(A) = 1 + \frac{3\epsilon}{8}A^2$')
    axes[0].legend(fontsize=8)
    axes[0].grid(True, alpha=0.3)
    
    # 파형 비교: 선형 vs 비선형
    eps_demo = 0.3
    A_demo = 1.0
    t_eval = np.linspace(0, 4*np.pi, 1000)
    
    sol_nl = solve_ivp(lambda t, y: [y[1], -y[0] - eps_demo*y[0]**3],
                       [0, 4*np.pi], [A_demo, 0.0], t_eval=t_eval,
                       method='DOP853', rtol=1e-12, atol=1e-14)
    
    omega_nl = 1 + 3*eps_demo*A_demo**2/8
    x_linear = A_demo * np.cos(t_eval)
    x_theory = A_demo * np.cos(omega_nl * t_eval)
    x_theory_with_3rd = (A_demo * np.cos(omega_nl * t_eval) 
                         + eps_demo * A_demo**3/32 * (np.cos(3*omega_nl*t_eval) 
                                                       - np.cos(omega_nl*t_eval)))
    
    axes[1].plot(t_eval, sol_nl.y[0], 'b-', lw=2, label='수치 (비선형)')
    axes[1].plot(t_eval, x_linear, 'r--', lw=1.5, label='선형 $A\cos t$')
    axes[1].plot(t_eval, x_theory, 'g:', lw=1.5, label=f'Lindstedt $A\cos(\omega t)$')
    axes[1].set_xlabel('시간 $t$')
    axes[1].set_ylabel('$x(t)$')
    axes[1].set_title(f'파형 비교 ($\epsilon={eps_demo}$, $A={A_demo}$)')
    axes[1].legend()
    axes[1].grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.savefig('duffing_frequency_shift.png', dpi=150)
    plt.show()

duffing_frequency_shift()
```

### 실험 2 — 영년항 성장과 다중 스케일 해의 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def secular_term_comparison(epsilon=0.1, A=1.0, t_max=80.0):
    """
    나이브 섭동론의 영년항 vs 다중 스케일 해 vs 수치 해 비교.
    t ~ 1/epsilon 에서 영년항이 0차항과 비슷해짐을 시각화.
    """
    def rhs(t, y):
        x, v = y
        return [v, -x - epsilon*x**3]
    
    n_pts = int(t_max * 200)
    t_eval = np.linspace(0, t_max, n_pts)
    sol = solve_ivp(rhs, [0, t_max], [A, 0.0], t_eval=t_eval,
                   method='DOP853', rtol=1e-12, atol=1e-14)
    x_num = sol.y[0]
    t = sol.t
    
    # 나이브 1차 섭동론 (영년항 포함)
    x_naive = A*np.cos(t) + epsilon*(3*A**3/8*t*np.sin(t) - A**3/32*np.cos(3*t))
    
    # Lindstedt-Poincaré 1차 해
    omega_lp = 1 + 3*epsilon*A**2/8
    tau = omega_lp * t
    x_lp = A*np.cos(tau) + epsilon*A**3/32*(np.cos(3*tau) - np.cos(tau))
    
    # 선형 근사
    x_linear = A * np.cos(t)
    
    t_secular = 1.0 / (epsilon * A**2)  # 영년항이 0차와 같아지는 시간
    
    fig, axes = plt.subplots(2, 1, figsize=(12, 8))
    
    axes[0].plot(t, x_num, 'k-', lw=2, label='수치 해', zorder=5)
    axes[0].plot(t, x_linear, 'b--', lw=1.2, alpha=0.7, label='선형 $A\cos t$')
    axes[0].plot(t, x_lp, 'r-', lw=1.5, alpha=0.8, label='Lindstedt 1차')
    axes[0].plot(t, x_naive, 'g:', lw=1.2, alpha=0.7, label='나이브 섭동론 (영년항)')
    axes[0].axvline(t_secular, color='orange', ls='--', lw=1.5, 
                   label=f'영년항 발산 $t\sim 1/\epsilon={t_secular:.1f}$')
    axes[0].set_xlabel('시간 $t$')
    axes[0].set_ylabel('$x(t)$')
    axes[0].set_title(f'섭동 방법 비교 ($\epsilon={epsilon}$, $A={A}$)')
    axes[0].legend(fontsize=9)
    axes[0].set_ylim([-3, 3])
    axes[0].grid(True, alpha=0.3)
    
    # 오차 비교
    err_linear = np.abs(x_num - x_linear)
    err_naive = np.abs(x_num - x_naive)
    err_lp = np.abs(x_num - x_lp)
    
    axes[1].semilogy(t, err_linear + 1e-15, 'b-', lw=1.2, alpha=0.8, label='선형 오차')
    axes[1].semilogy(t, err_naive + 1e-15, 'g-', lw=1.2, alpha=0.8, label='나이브 섭동 오차')
    axes[1].semilogy(t, err_lp + 1e-15, 'r-', lw=1.5, label='Lindstedt 오차')
    axes[1].axvline(t_secular, color='orange', ls='--', lw=1.5)
    axes[1].set_xlabel('시간 $t$')
    axes[1].set_ylabel('절대 오차 $|x_{\rm num} - x_{\rm approx}|$')
    axes[1].set_title('각 근사법의 정확도 (수치 해 대비)')
    axes[1].legend()
    axes[1].grid(True, which='both', alpha=0.3)
    axes[1].set_ylim([1e-6, 10])
    
    plt.tight_layout()
    plt.savefig('secular_term_comparison.png', dpi=150)
    plt.show()
    
    print(f"영년항 발산 시간: t* ≈ {t_secular:.1f}")
    print(f"t={t_secular:.0f} 에서 Lindstedt 오차: {err_lp[np.argmin(np.abs(t-t_secular))]:.4f}")
    print(f"t={t_secular:.0f} 에서 나이브 오차: {err_naive[np.argmin(np.abs(t-t_secular))]:.4f}")

secular_term_comparison(epsilon=0.1, A=1.0, t_max=100.0)
```

### 실험 3 — 단진자의 비선형 주기: 해석 vs 타원 적분

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp, quad
from scipy.special import ellipk

def pendulum_period_nonlinear():
    """
    단진자 주기의 정확한 비선형 계산(타원 적분) vs
    다중 스케일 근사 vs 수치 적분 비교.
    """
    A_values = np.linspace(0.01, np.pi * 0.99, 50)
    T_linear = 2 * np.pi  # g=l=1
    T_elliptic = []
    T_numerical = []
    T_perturbation = []
    
    for A in A_values:
        # 타원 적분 (정확)
        k = np.sin(A/2)
        T_ell = 4 * ellipk(k**2)  # g=l=1
        T_elliptic.append(T_ell)
        
        # 다중 스케일 근사 ω ≈ 1 - A²/16
        omega_approx = 1 - A**2/16
        T_perturb = 2*np.pi / omega_approx
        T_perturbation.append(T_perturb)
        
        # 수치 적분
        def rhs(t, y):
            th, dth = y
            return [dth, -np.sin(th)]
        
        # 반주기 계산 (0 → A → 0)
        t_est = T_ell
        sol = solve_ivp(rhs, [0, 2*t_est], [A, 0.0],
                       events=lambda t, y: y[0],  # theta = 0 교차
                       dense_output=True, rtol=1e-12, atol=1e-14)
        
        # 처음 영점 찾기 (반주기)
        if sol.t_events[0].size > 0:
            T_half = sol.t_events[0][0]
            T_numerical.append(2 * T_half)
        else:
            T_numerical.append(np.nan)
    
    A_deg = np.degrees(A_values)
    T_elliptic = np.array(T_elliptic)
    T_numerical = np.array(T_numerical)
    T_perturbation = np.array(T_perturbation)
    
    fig, axes = plt.subplots(1, 2, figsize=(12, 5))
    
    axes[0].plot(A_deg, T_elliptic / T_linear, 'k-', lw=2, label='정확 (타원 적분)')
    axes[0].plot(A_deg, T_numerical / T_linear, 'b.', ms=4, label='수치 적분')
    axes[0].plot(A_deg, T_perturbation / T_linear, 'r--', lw=1.5, 
                label=r'섭동 $1 + A^2/16$')
    axes[0].axhline(1.0, color='gray', ls=':', lw=1)
    axes[0].set_xlabel('진폭 $A$ [도]')
    axes[0].set_ylabel(r'$T / T_{\rm linear}$')
    axes[0].set_title('단진자 주기의 진폭 의존성')
    axes[0].legend()
    axes[0].grid(True, alpha=0.3)
    
    # 상대 오차
    err_perturb = np.abs(T_perturbation - T_elliptic) / T_elliptic * 100
    err_linear = np.abs(T_linear - T_elliptic) / T_elliptic * 100
    
    axes[1].semilogy(A_deg, err_linear, 'b-', lw=1.5, label='선형 근사 오차 (%)')
    axes[1].semilogy(A_deg, err_perturb + 1e-10, 'r-', lw=1.5, label='섭동 근사 오차 (%)')
    axes[1].set_xlabel('진폭 $A$ [도]')
    axes[1].set_ylabel('상대 오차 [%]')
    axes[1].set_title('근사 방법의 정확도 비교')
    axes[1].legend()
    axes[1].grid(True, which='both', alpha=0.3)
    axes[1].axvline(30, color='orange', ls='--', label='30° (오차 ~1%)')
    
    plt.tight_layout()
    plt.savefig('pendulum_period_nonlinear.png', dpi=150)
    plt.show()
    
    print("진폭별 주기 보정 (정확/선형):")
    for deg in [10, 30, 60, 90, 120, 150]:
        idx = np.argmin(np.abs(A_deg - deg))
        if idx < len(T_elliptic):
            print(f"  A={deg}°: T/T₀ = {T_elliptic[idx]/T_linear:.5f}, "
                  f"섭동 오차 = {err_perturb[idx]:.3f}%")

pendulum_period_nonlinear()
```

---

<div align="center">

[◀ 이전: 카오스의 문턱](./04-threshold-of-chaos.md) · [🏠 README](../README.md) · [다음: 세 형식의 비교 ▶](../ch7-synthesis/01-three-formalisms-compared.md)

</div>
