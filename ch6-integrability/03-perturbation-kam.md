# 03. 섭동과 KAM 정리

*작은 분모의 발산, 공명 토러스의 파괴, 그리고 무리수 진동수가 살아남는 이유*

## 🎯 핵심 질문

적분가능 해밀턴 계 $H_0(I)$ 에 작은 섭동 $\epsilon H_1(I, \theta)$ 를 가하면 무슨 일이 생기는가?

$$H = H_0(I) + \epsilon H_1(I, \theta), \quad \epsilon \ll 1$$

직관적으로는 "작은 섭동이니 거의 변하지 않겠지"라고 생각하기 쉽다. 그러나 정준 섭동론(canonical perturbation theory)을 전개하면 **작은 분모(small denominator)** $1/(\vec{k}\cdot\vec\omega)$ 가 등장하고, 진동수 $\vec\omega$ 들 사이에 **유리수 관계(공명)** 가 있을 때마다 이 분모가 0에 접근하여 섭동 전개가 발산한다.

KAM 정리(Kolmogorov–Arnold–Moser, 1954–63)는 이 겉보기 재앙에 대한 심오한 답을 준다: **충분히 "무리수적인"(디오판토스 조건을 만족하는) 진동수를 가진 토러스는 작은 섭동에서 살아남는다.** 공명 토러스는 파괴되지만, 그 사이의 무리수 토러스들은 변형된 채로 존속한다.

## 🌍 어디서 나타나나

KAM 이론은 동역학계 전반에 걸쳐 나타난다.

- **태양계 안정성**: 행성 궤도의 장기 안정성 문제. 작은 행성 간 중력 섭동에도 불구하고 태양계가 수십억 년 동안 안정한 이유가 KAM 정리로 부분적으로 설명된다. 그러나 수성 궤도의 장기 카오스가 발견되어 완전한 KAM 안정성은 아님을 알게 됐다.
- **입자 가속기**: 빔 광학에서 비선형 자기 편향기에 의한 섭동. 베타트론 진동수의 공명비 $q_x/q_y = p/q$ (유리수) 근처에서 빔 불안정성 발생 — KAM 공명의 직접 응용.
- **플라즈마 물리**: 토카막의 자기 섬(magnetic island) — 공명 플럭스 면의 파괴가 KAM 이론으로 기술된다.
- **분자 역학**: 두 진동 모드 간 공명(페르미 공명) 에서 에너지 교환이 증가하고 단열 불변량이 파괴된다 (→ `02-adiabatic-invariants.md`).
- **소행성 커크우드 간격(Kirkwood gaps)**: 목성과의 공명 궤도($n:m$ 비율)에서 소행성이 없는 간격. 섭동에 의한 공명 토러스 파괴의 관측 증거.

## 🔍 직관의 함정

**"섭동이 작으면 결과도 작다"는 선형적 직관.** 작은 분모 때문에 아무리 $\epsilon$ 이 작아도 공명 근처에서는 섭동 효과가 크다. 이것이 비선형 동역학의 근본적 특성이다 (→ L0 근사).

**"공명이 있으면 항상 파괴된다"는 과도한 비관.** KAM 정리는 공명 토러스가 파괴되더라도 그 주변의 무리수 토러스들은 살아남음을 보인다. 파괴는 국소적이다.

**"KAM 정리는 모든 해밀턴계의 안정성을 보장한다"는 과도한 낙관.** KAM 정리는 $\epsilon$ 이 충분히 작고, 진동수가 충분히 무리수적일 때만 성립한다. 1자유도에서는 완전한 토러스 구조가 남지만, $N \geq 2.5$ 자유도(즉 2자유도 비자율계 또는 3자유도)에서는 KAM 토러스가 위상 공간을 나누지 않아 **아놀트 확산(Arnold diffusion)** 이 가능하다.

## ⚙️ 제1원리 유도

### 정준 섭동론과 작은 분모

**목표**: 생성 함수 $S(I', \theta)$ 를 찾아 새 작용–각 변수 $(I', \theta')$ 에서 $H$ 가 $\theta'$ 에 의존하지 않게 만든다.

생성 함수를 $S(I', \theta) = I' \cdot \theta + \epsilon S_1(I', \theta) + \cdots$ 로 쓰면 (동일 변환에서 작은 수정), 새 변수:
$$I = \frac{\partial S}{\partial \theta} = I' + \epsilon \frac{\partial S_1}{\partial \theta}, \quad \theta' = \frac{\partial S}{\partial I'} = \theta + \epsilon \frac{\partial S_1}{\partial I'}$$

새 해밀턴 함수:
$$H' = H_0(I' + \epsilon\partial_\theta S_1) + \epsilon H_1(I', \theta) + O(\epsilon^2)$$
$$\approx H_0(I') + \epsilon\left[\vec\omega(I') \cdot \frac{\partial S_1}{\partial \theta} + H_1(I', \theta)\right] + O(\epsilon^2)$$

여기서 $\vec\omega = \partial H_0/\partial I'$.

$H'$ 이 $\theta'$ 에 독립이 되려면 괄호 안의 항이 $\theta$ 에 독립이어야 한다. $H_1$ 을 푸리에 전개:
$$H_1(I', \theta) = \sum_{\vec k} \hat H_{\vec k}(I') e^{i\vec k \cdot \theta}$$

그러면:
$$\vec\omega \cdot \frac{\partial S_1}{\partial \theta} = -H_1 + \langle H_1 \rangle_\theta$$

$S_1$ 을 푸리에로 전개하면:
$$i(\vec k \cdot \vec\omega) \hat S_{\vec k} = -\hat H_{\vec k}$$

$$\hat S_{\vec k} = \frac{i\hat H_{\vec k}}{\vec k \cdot \vec\omega} \quad (\vec k \neq 0)$$

**작은 분모**: $\vec k \cdot \vec\omega = 0$ 일 때 발산. 진동수비가 유리수, 즉 $k_1 \omega_1 + k_2 \omega_2 = 0$ ($k_1, k_2 \in \mathbb{Z}$)인 공명 조건에서 $S_1$ 이 발산한다.

이것이 **포앙카레의 비존재 정리(Poincaré non-integrability theorem, 1892)** 의 핵심: 일반적 섭동에서 수렴하는 섭동 전개는 존재하지 않는다. $\square$

### KAM 정리: 무리수 토러스의 생존

**디오판토스 조건**: 진동수 벡터 $\vec\omega$ 가 다음을 만족하면 **디오판토스(Diophantine)** 라 한다:
$$|\vec k \cdot \vec\omega| \geq \frac{\gamma}{|\vec k|^\tau} \quad \forall \vec k \in \mathbb{Z}^N \setminus \{0\}$$

여기서 $\gamma > 0$, $\tau > N-1$ 은 상수. 이 조건은 $\vec\omega$ 가 "충분히 무리수적"임을 의미하며, 유리수 근사가 너무 좋지 않음을 보장한다.

**KAM 정리 (비공식 서술)**: $H_0$ 가 비퇴화(non-degenerate, $\det \partial^2 H_0/\partial I^2 \neq 0$)이고, $\vec\omega_0 = \partial H_0/\partial I_0$ 가 디오판토스 조건을 만족하면, $\epsilon$ 이 충분히 작을 때 섭동된 계 $H = H_0 + \epsilon H_1$ 에도 $\vec\omega_0$ 에 가까운 진동수를 가진 불변 토러스가 존재한다.

**KAM 이탈 스케일**: 공명 $\vec k \cdot \vec\omega = 0$ 로부터 거리 $\delta\omega \sim \gamma/|\vec k|^\tau$ 이내의 토러스들은 폭 $\sim \sqrt{\epsilon}$ 의 공명 영역에서 파괴된다. 공명 영역의 총 폭은:
$$\sum_{\vec k} |\vec k|^{-\tau/2} \sqrt{\epsilon} \sim \text{const} \cdot \sqrt{\epsilon}$$

따라서 $\epsilon \to 0$ 이면 살아남는 토러스의 측도(measure)가 1에 수렴한다. $\square$

### 2자유도 구체적 예시: 표준 사상

표준 사상(Chirikov standard map):
$$I_{n+1} = I_n + K\sin\theta_n, \quad \theta_{n+1} = \theta_n + I_{n+1} \pmod{2\pi}$$

$K \ll 1$: 거의 모든 궤도가 KAM 토러스 위에 있다.
$K \approx 0.9716$: 마지막 KAM 곡선(황금비 진동수 $\omega = (\sqrt5-1)/2$)이 파괴되는 임계값.
$K > K_c$: 전 위상 공간에 확산 가능 → 전역 카오스.

황금비 $\phi = (\sqrt5-1)/2 = [0;1,1,1,\ldots]$ 가 마지막으로 파괴되는 이유: 연분수 전개에서 1만 나타나는 황금비가 유리수 근사에서 가장 "무리수적"이기 때문이다. $\square$

## 🧪 실험·관측 증거

- **커크우드 간격**: 소행성대에서 목성과 $1:3$, $2:5$, $3:7$ 등 공명 궤도에 소행성이 없는 간격. Wisdom(1982)이 KAM 이론 + 카오스로 설명.
- **토카막 자기 섬**: 플라즈마 실험에서 $q$-값(안전 인수)이 유리수일 때 자기 섬 형성 직접 관측.
- **표준 사상 임계값**: 컴퓨터 실험으로 $K_c \approx 0.9716$ 이 정밀하게 확인됨(Greene, 1979).
- **수은의 장기 카오스**: 태양계 N-체 수치 시뮬레이션에서 수성 이심률이 카오스적으로 변하며 ~1% 확률로 행성 충돌 궤도에 진입함이 발견(Laskar, 2009). KAM 안정성의 한계를 실제로 보여준다.

## 🔬 경계

KAM 정리가 적용되지 않는 상황:

- **충분히 크지 않은 무리수성**: $\gamma$ 가 너무 작거나 $\tau$ 가 경계에 있으면 정리 성립 불확실.
- **$N \geq 3$ 자유도 (아놀트 확산)**: 2자유도에서 KAM 토러스는 위상 공간($4$-dim)을 2-dim 면으로 나눠 확산을 막는다. 3자유도에서 3-dim 토러스는 6-dim 공간을 나누지 못해 아놀트 확산이 가능하다. 태양계 장기 불안정성의 근원.
- **섭동의 크기**: $\epsilon$ 이 임계값을 넘으면 모든 토러스가 파괴된다 ($K > K_c$).
- **퇴화 해밀턴 ($\det\partial^2 H_0/\partial I^2 = 0$)**: 표준 KAM 정리 적용 불가. 아이소에너제틱(isoenergetic) KAM 등 변형 필요.
- **해석성(analyticity)**: 원래 KAM 정리는 $H$ 의 해석성 요구. 유한 번 미분가능성으로 확장한 버전도 있지만 결과가 약해진다.

## 🧬 횡단 원리

- **정수론**: 디오판토스 조건은 정수론의 무리수 근사 이론(후르비츠 정리, 로트 정리)과 직결. 황금비가 "가장 무리수적"이라는 사실이 KAM 임계 진동수를 결정.
- **양자 카오스**: 양자 역학에서 에너지 준위 통계(GOE/GUE 앙상블)가 고전 카오스/적분가능성에 대응. 배리–타봄(Berry–Tabor) 추측: 고전 적분가능 → 포아송 준위 통계; 고전 카오스 → 랜덤 행렬 통계.
- **KAM과 장 이론**: 1+1차원 솔리톤 계의 섭동 안정성이 무한 차원 KAM으로 확장된다(Craig–Wayne 정리) (→ L3).
- **리만 기하학**: KAM 토러스의 존속이 위상 공간의 라그랑주 부분다양체의 보존으로 해석된다 (심플렉틱 위상수학).

## 🪜 창발

KAM 이론에서 드러나는 창발 구조:

**칸토어 집합 위상**: 살아남는 KAM 토러스들의 집합은 위상 공간에서 칸토어 집합(Cantor set) 구조를 가진다 — 중간에 공명 간격들이 뚫려 있는 프랙탈 집합. 이것은 복잡한 국소적 구조에서 창발하는 전역적 위상수학적 패턴이다.

**보편성**: 표준 사상의 임계값 $K_c$ 는 보편적이다 — 특정 모형에 의존하지 않는 보편 수 (그린 함수 방법으로 정확히 계산 가능). 이는 상전이의 보편 지수와 유사하며, 미시적 세부 사항과 무관한 거시적 행동의 창발을 보여준다.

**작은 분모로부터 프랙탈**: 정수 벡터 $\vec k$ 에 의한 공명들의 계층 구조가 자기 유사(self-similar) 구조를 만들어 위상 공간에 프랙탈 패턴을 창출한다. $\square$

## 📐 예측·반증

1. **공명 폭의 $\sqrt\epsilon$ 스케일링**: 섭동 강도 $\epsilon$ 을 두 배로 늘리면 공명 영역 폭이 $\sqrt2$ 배 증가해야 한다. 표준 사상 수치 실험으로 직접 확인 가능.
2. **황금비 최후 생존**: 2자유도 계에서 마지막으로 파괴되는 토러스의 진동수비가 $(\sqrt5-1)/2$ 이어야 한다. 표준 사상에서 $K_c \approx 0.9716$ 에서 황금비 곡선이 마지막 생존 KAM 곡선임이 수치로 확인됨.
3. **아놀트 확산 속도**: $N=3$ 자유도에서 확산 속도가 $O(e^{-c/\sqrt\epsilon})$ 으로 지수적으로 느려야 한다. 장기 수치 실험으로 확인.
4. **반증 조건**: KAM 정리가 성립해야 할 조건에서 완전한 확산이 나타나거나, 마지막 생존 진동수비가 황금비가 아니라면 이론에 문제가 있다.

## 🤔 다음 질문

- 공명 토러스가 파괴된 영역에서는 어떤 일이 일어나는가? 카오스는 어떻게 진단하는가? (→ `04-threshold-of-chaos.md`)
- $\epsilon$ 을 늘릴 때 카오스 영역이 어떻게 성장하는가? (→ `04-threshold-of-chaos.md`)
- 비선형성이 어떻게 공명 진동수 이동으로 나타나는가? (→ `05-nonlinear-oscillations.md`)
- KAM의 양자 대응물(양자 카오스, 에너지 준위 통계)은 무엇인가? (→ L3)

---

```
원리: H = H₀(I) + εH₁(I,θ) 에서 정준 섭동론은 작은 분모 1/(k⃗·ω⃗) 때문에
      공명(k⃗·ω⃗=0) 근처에서 발산한다. KAM 정리: 디오판토스 조건을 만족하는
      (충분히 무리수적인) 진동수 토러스는 ε이 충분히 작으면 살아남는다.
      공명 토러스는 파괴되고, 주변에 칸토어 집합 구조의 혼재 영역을 만든다.

경계: N≥3 자유도에서 아놀트 확산(토러스가 위상 공간을 가두지 못함),
      ε>ε_c 이상에서 전역 카오스, 퇴화 해밀턴에서 표준 이론 불가.

창발: 정수 공명의 계층 구조로부터 칸토어 집합 위상과 프랙탈 패턴이 창발.
      황금비가 가장 늦게 파괴되는 것은 정수론적 무리수 근사의 보편성이다.
```

---

```
🧩 Principle — 섭동 $\epsilon H_1$의 정준 변환을 구하면 작은 분모 $1/(\vec{k}\cdot\vec\omega)$가 나타나며, 포앵카레 비존재 정리로 일반적 수렴은 없다. KAM 정리: 디오판토스 조건 $|\vec{k}\cdot\vec\omega|\geq\gamma/|\vec{k}|^\tau$를 만족하는 진동수 토러스는 $\epsilon$이 충분히 작으면 변형된 채 살아남는다.
🔬 Boundary  — $N\geq 3$ 자유도에서 KAM 토러스가 위상 공간을 가두지 못해 아놀트 확산이 가능하며, $\epsilon>\epsilon_c$(표준 사상에서 $K_c\approx 0.9716$)이면 모든 토러스가 파괴되어 전역 카오스로 전이한다.
🪜 Emergence — 정수 공명 벡터 $\vec k$의 계층 구조로부터 칸토어 집합 위상과 프랙탈 공명 섬이 창발 → 공명 파괴 영역에서 호모클리닉 얽힘 → 카오스(→ `04-threshold-of-chaos`).
```

---

## 📝 연습문제

**문제 1 (기초)** 표준 사상(Chirikov standard map)
$$I_{n+1} = I_n + K\sin\theta_n, \quad \theta_{n+1} = \theta_n + I_{n+1}$$
에서 $K = 0$ 일 때의 불변 곡선이 무엇인지 쓰고, $K$ 가 증가할 때 어떤 불변 곡선이 먼저 파괴되는지(공명 곡선 vs. 무리수 곡선) 설명하라. $K = 0.5$ 와 $K = 1.5$ 에서의 정성적 차이를 예측하라.

<details>
<summary>해설</summary>

$K=0$: $I_n = $ const (모든 수평선이 불변 곡선). 진동수 $\omega = I/(2\pi)$.

$K$ 증가 시: 공명 곡선 $I = 2\pi p/q$ (유리수 진동수)가 먼저 파괴됨. 포앵카레–비르크호프 정리: $p/q$ 공명 근처의 토러스가 타원형 주기 궤도(안정)와 쌍곡형 주기 궤도(불안정)로 분리되고, 그 사이에 카오스 레이어 형성.

$K=0.5$: 대부분 KAM 곡선 생존, 공명 근처에만 작은 카오스 섬.
$K=1.5 > K_c$: 마지막 KAM 곡선(황금비) 파괴, $I$ 방향으로 전역 확산 가능. 위상 공간이 카오스 바다로 채워짐.
</details>

**문제 2 (심화)** 2자유도 비결합 진동자 $H_0 = \omega_1 I_1 + \omega_2 I_2$ 에 섭동 $\epsilon H_1 = \epsilon \cos(\theta_1 - \theta_2)$ 를 가할 때, 1차 섭동론으로 생성 함수 $S_1$ 을 구하고, $\omega_1 = \omega_2$ (공명) 에서 무슨 일이 일어나는지 분석하라. 공명에서의 유효 해밀턴 함수를 유도하라.

<details>
<summary>해설</summary>

$H_1 = \cos(\theta_1 - \theta_2) = \frac{1}{2}(e^{i(\theta_1-\theta_2)} + e^{-i(\theta_1-\theta_2)})$.

섭동론에서 $\hat S_{\vec k} = \frac{i\hat H_{\vec k}}{\vec k \cdot \vec\omega}$:

$\vec k = (1,-1)$: $S_1 \sim \frac{i e^{i(\theta_1-\theta_2)}}{(\omega_1-\omega_2)} + c.c.$

$\omega_1 = \omega_2$: $\omega_1 - \omega_2 = 0$ → 발산.

공명 섭동론: 공명각 $\phi = \theta_1 - \theta_2$ 와 느린 작용 $J = (I_1 - I_2)/2$ 를 사용. 평균화(averaging) 후 유효 해밀턴:
$$H_{\rm eff} = (\omega_1 - \omega_2)J + \epsilon\cos\phi$$

$\omega_1 = \omega_2$: $H_{\rm eff} = \epsilon\cos\phi$ — 단진자 형태. 진자의 분리점(separatrix) 근처에서 카오스 발생.

공명 폭: $\Delta I \sim \sqrt{\epsilon/|\partial^2 H_0/\partial I^2|}$.
</details>

**문제 3 (논문 비평)** Greene(1979)의 "A method for determining a stochastic transition"을 읽고, 마지막 KAM 곡선이 $K_c \approx 0.9716$ 에서 파괴됨을 수치적으로 확인한 방법을 설명하라. 특히 "잔류(residue)" 방법이 무엇이며, 왜 황금비 진동수가 마지막으로 파괴되는지를 논하라.

<details>
<summary>해설</summary>

그린의 잔류 방법: 황금비 $\phi = (\sqrt5-1)/2 = [0;1,1,1,\ldots]$ 의 유리수 근사 $F_{n-1}/F_n$ ($F_n$: 피보나치 수)에 해당하는 주기 궤도의 안정성을 모아비우스 변환의 잔류(residue) $R$ 로 측정.

$R < 1$: 안정(타원형) — 불변 곡선 존재 가능.
$R = 1$: 파국 임계 — KAM 곡선 파괴.

$F_{n-1}/F_n$ 수열에서 $R \to 1$ 이 되는 $K$ 를 외삽하면 $K_c \approx 0.9716$.

황금비가 마지막인 이유: $\phi = [0;1,1,1,\ldots]$ 는 연분수 계수가 가장 작아 유리수로 근사하기 가장 어렵다. 후르비츠 정리: 임의의 무리수 중 황금비가 $|x - p/q| < 1/(\sqrt5 q^2)$ 의 근사 한계를 가장 늦게 달성하지 못한다. 즉 가장 작은 디오판토스 상수 $\gamma$ 를 가진다.
</details>

## 🧮 수치 실험

### 실험 1 — 표준 사상 푸앵카레 단면: KAM 토러스 시각화

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import ListedColormap

def standard_map(K, n_orbits=80, n_steps=2000, seed=42):
    """
    Chirikov 표준 사상의 푸앵카레 단면.
    각 K 값에서 KAM 토러스(곡선)와 카오스(점) 구별.
    """
    np.random.seed(seed)
    fig, axes = plt.subplots(1, 3, figsize=(15, 5))
    K_values = [0.5, 0.9716, 1.5]
    
    for ax, K_val in zip(axes, K_values):
        for _ in range(n_orbits):
            # 무작위 초기 조건
            theta = np.random.uniform(0, 2*np.pi)
            I = np.random.uniform(-np.pi, np.pi)
            
            thetas = []
            Is = []
            for _ in range(n_steps):
                I = (I + K_val * np.sin(theta)) % (2*np.pi)
                # I를 [-π, π] 로 접기
                if I > np.pi:
                    I -= 2*np.pi
                theta = (theta + I) % (2*np.pi)
                thetas.append(theta)
                Is.append(I)
            
            # 점의 분산으로 카오스 여부 색상 구분
            std_I = np.std(Is)
            color = 'red' if std_I > 0.3 else 'blue'
            ms = 0.1 if std_I > 0.3 else 0.3
            ax.plot(thetas, Is, ',', color=color, markersize=ms, alpha=0.6)
        
        ax.set_xlim([0, 2*np.pi])
        ax.set_ylim([-np.pi, np.pi])
        ax.set_xlabel(r'$\theta$')
        ax.set_ylabel(r'$I$')
        title = f'$K = {K_val}$'
        if K_val < 0.9716:
            title += ' (KAM 토러스 우세)'
        elif abs(K_val - 0.9716) < 0.01:
            title += ' (임계: 마지막 KAM)'
        else:
            title += ' (전역 카오스)'
        ax.set_title(title)
        ax.set_xticks([0, np.pi, 2*np.pi])
        ax.set_xticklabels(['0', r'$\pi$', r'$2\pi$'])
    
    plt.suptitle('표준 사상 푸앵카레 단면\n(파란색: KAM 토러스, 빨간색: 카오스 궤도)', 
                 fontsize=12)
    plt.tight_layout()
    plt.savefig('standard_map_poincare.png', dpi=150)
    plt.show()

standard_map(0.9716)
```

### 실험 2 — 공명 폭의 $\sqrt\epsilon$ 스케일링 검증

```python
import numpy as np
import matplotlib.pyplot as plt

def resonance_width_scaling():
    """
    공명 폭이 섭동 강도 K의 제곱근에 비례함을 검증.
    1:1 공명 근처에서 카오스 영역 폭 측정.
    """
    K_values = np.linspace(0.1, 0.9, 20)
    widths = []
    
    for K in K_values:
        # I=0 (1:1 공명) 근처에서 카오스 궤도 탐지
        n_test = 50
        n_steps = 5000
        
        chaos_Is = []
        for I0 in np.linspace(-0.5, 0.5, n_test):
            theta = 0.0
            I = I0
            Is_traj = []
            for _ in range(n_steps):
                I = (I + K * np.sin(theta))
                # 주기 경계 없이 I 추적
                theta = (theta + I) % (2*np.pi)
                Is_traj.append(I)
            
            std = np.std(Is_traj)
            if std > 0.15:  # 카오스 판정 기준
                chaos_Is.append(I0)
        
        if len(chaos_Is) > 2:
            widths.append(max(chaos_Is) - min(chaos_Is))
        else:
            widths.append(0.0)
    
    K_values = np.array(K_values)
    widths = np.array(widths)
    
    # sqrt(K) 피팅
    valid = widths > 0
    if np.sum(valid) > 3:
        from numpy.polynomial import polynomial as P
        log_K = np.log(K_values[valid])
        log_w = np.log(widths[valid])
        coeffs = np.polyfit(log_K, log_w, 1)
        print(f"스케일링 지수: {coeffs[0]:.3f} (이론: 0.5)")
    
    fig, ax = plt.subplots(figsize=(8, 5))
    ax.plot(K_values, widths, 'bo-', ms=6, lw=1.5, label='수치 측정 공명 폭')
    K_fine = np.linspace(0.1, 0.9, 100)
    ax.plot(K_fine, 2.5*np.sqrt(K_fine), 'r--', lw=1.5, label=r'$\propto\sqrt{K}$ 이론')
    ax.set_xlabel('섭동 강도 $K$')
    ax.set_ylabel('공명 폭 $\\Delta I$')
    ax.set_title(r'공명 폭의 $\sqrt{K}$ 스케일링')
    ax.legend()
    ax.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig('resonance_width_scaling.png', dpi=150)
    plt.show()

resonance_width_scaling()
```

### 실험 3 — 황금비 KAM 곡선의 최후 생존 확인

```python
import numpy as np
import matplotlib.pyplot as plt

def golden_ratio_last_survivor():
    """
    표준 사상에서 황금비 진동수 곡선이 마지막으로 파괴됨을 확인.
    진동수 ω의 KAM 곡선 생존 여부를 K의 함수로 측정.
    """
    phi = (np.sqrt(5) - 1) / 2  # 황금비
    
    # 다양한 진동수 테스트
    test_omegas = {
        '황금비 φ': phi,
        '√2 - 1': np.sqrt(2) - 1,
        '1/3 (공명)': 1/3,
        '1/π': 1/np.pi,
    }
    
    K_values = np.linspace(0.1, 1.2, 30)
    
    def is_kam_survivor(omega, K, n_steps=10000, n_starts=5):
        """KAM 곡선 생존 여부: 초기 조건을 ω 근처에서 시작해 확산 여부 체크."""
        I_target = omega * 2 * np.pi
        max_drift = 0.0
        for _ in range(n_starts):
            I = I_target + np.random.uniform(-0.01, 0.01)
            theta = np.random.uniform(0, 2*np.pi)
            Is = []
            for _ in range(n_steps):
                I = I + K * np.sin(theta)
                theta = (theta + I) % (2*np.pi)
                Is.append(I)
            drift = np.std(Is)
            max_drift = max(max_drift, drift)
        return max_drift < 0.1  # 작은 분산 = 토러스 생존
    
    fig, ax = plt.subplots(figsize=(10, 6))
    
    for label, omega in test_omegas.items():
        survivors = [is_kam_survivor(omega, K) for K in K_values]
        # 마지막 생존 K 찾기
        last_K = 0.0
        for K, s in zip(K_values, survivors):
            if s:
                last_K = K
        
        survival_num = np.array(survivors, dtype=float)
        ax.plot(K_values, survival_num + list(test_omegas.keys()).index(label)*0.05,
                'o-', ms=4, lw=1, label=f'{label} (마지막 생존 K≈{last_K:.2f})')
    
    ax.axvline(0.9716, color='k', ls='--', lw=2, label='$K_c ≈ 0.9716$')
    ax.set_xlabel('섭동 강도 $K$')
    ax.set_ylabel('토러스 생존 (1=생존, 0=파괴) + 오프셋')
    ax.set_title('진동수별 KAM 토러스 생존 곡선\n황금비가 가장 늦게 파괴됨')
    ax.legend(loc='lower left', fontsize=9)
    ax.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig('golden_ratio_kam.png', dpi=150)
    plt.show()

np.random.seed(42)
golden_ratio_last_survivor()
```

---

<div align="center">

[◀ 이전: 단열 불변량](./02-adiabatic-invariants.md) · [🏠 README](../README.md) · [다음: 카오스의 문턱 ▶](./04-threshold-of-chaos.md)

</div>
