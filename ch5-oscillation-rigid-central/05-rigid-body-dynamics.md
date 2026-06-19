# 05. 강체 동역학

*오일러 방정식이 지배하는 강체의 자유 회전 — 중간 주축의 불안정성과 팽이의 세차·장동.*

---

## 🎯 핵심 질문

외력 없는 강체의 회전 운동은 어떤 방정식을 따르는가? **오일러 방정식**을 유도하고, 자유 회전에서 어떤 주축이 안정하고 어떤 주축이 불안정한지를 선형 안정성 분석으로 증명하라. 또한 외력이 있을 때 팽이의 **세차(precession)**와 **장동(nutation)**이 어떻게 나타나는가?

---

## 🌍 어디서 나타나나

- **테니스 라켓 정리(중간 주축 정리)**: 중간 주관성모멘트 축 주위 회전은 불안정하다. 국제 우주 정거장에서 실험적으로 확인됐으며, 이를 "드잔코프 효과" 또는 "테니스 라켓 효과"라 한다.
- **팽이·자이로스코프**: 자전거 바퀴, 항법 자이로스코프, 지자기 이용 나침반. 각운동량 보존이 방향을 유지하는 원리다.
- **찬들러 요동**: 지구의 자전축이 지구 자체에 대해 약 430일 주기로 진동. 자유 오일러 운동(장동)의 지구 규모 예시.
- **우주선 안정화**: 탐사선을 스핀 안정화(spin-stabilized)하면 최대 주관성모멘트 축 주위 회전이 안정하다는 원리를 이용한다.
- **양자 NMR/MRI**: 핵 자기 스핀의 세차(라모어 세차)는 오일러 방정식의 양자 아날로그다(→ L4).

---

## 🔍 직관의 함정

**함정 1 — "자유롭게 돌면 계속 같은 방향으로 돈다."** 틀렸다. 외력(토크)이 없어도 $I_1 \neq I_2 \neq I_3$이면 $\vec\omega$의 방향이 시간에 따라 복잡하게 변한다. 공간에서 $\vec L$은 고정되지만 몸체틀 $\vec\omega$는 원뿔 운동을 한다.

**함정 2 — 세차는 팽이가 기울어지기 때문이다.** 오히려 팽이가 기울어진 상태에서도 떨어지지 않는 것이 각운동량 때문이다. 세차는 중력 토크가 $\vec L$을 수평 방향으로 돌리는 결과다.

**함정 3 — 안정 주축과 불안정 주축이 하나씩이다.** 실제로는 최대($I_3$)와 최소($I_1$) 주축 주위 회전이 안정하고, 중간($I_2$) 주축만 불안정하다.

**함정 4 — 에너지가 보존되면 안정하다.** 에너지 보존만으로는 안정성을 판단할 수 없다. 에너지 면 위의 운동도 특정 방향이 불안정할 수 있다. 선형 안정성 분석이 필요하다.

---

## ⚙️ 제1원리 유도

### 각운동량 정리 (공간틀 vs 몸체틀)

공간틀에서 각운동량 정리:

$$\frac{d\vec L}{dt}\bigg|_{\rm space} = \vec N$$

몸체틀에서 임의의 벡터 $\vec A$의 시간 미분:

$$\frac{d\vec A}{dt}\bigg|_{\rm space} = \frac{d\vec A}{dt}\bigg|_{\rm body} + \vec\omega\times\vec A$$

$\vec L = \mathbf{I}\vec\omega$ (주축 몸체틀에서 $\mathbf{I}$는 상수)이므로:

$$\vec N = \frac{d\vec L}{dt}\bigg|_{\rm space} = \frac{d(\mathbf{I}\vec\omega)}{dt}\bigg|_{\rm body} + \vec\omega\times(\mathbf{I}\vec\omega)$$

$$= \mathbf{I}\dot{\vec\omega} + \vec\omega\times\mathbf{I}\vec\omega$$

주축 성분으로:

$$\boxed{I_i\dot\omega_i + \epsilon_{ijk}I_j\omega_j(I_k\omega_k) = N_i}$$

또는 명시적으로 ($I_1, I_2, I_3$ 주축):

$$I_1\dot\omega_1 - (I_2-I_3)\omega_2\omega_3 = N_1$$
$$I_2\dot\omega_2 - (I_3-I_1)\omega_3\omega_1 = N_2$$
$$I_3\dot\omega_3 - (I_1-I_2)\omega_1\omega_2 = N_3$$

이것이 **오일러 방정식**이다. $\square$

### 중간 주축 불안정성: 선형 안정성 분석

$N_i = 0$ (자유 회전), $I_1 < I_2 < I_3$ 가정. 2번 주축($I_2$) 주위 회전 $\vec\omega^{(0)} = (0, \Omega, 0)$에 미소 섭동 $(\xi_1, \Omega + \xi_2, \xi_3)$을 가한다.

오일러 방정식을 섭동에 대해 선형화(2차 이상 제거):

$$I_1\dot\xi_1 = (I_2-I_3)\Omega\xi_3$$
$$I_2\dot\xi_2 = 0 \quad (\xi_2 \text{는 독립, 작은 값 유지})$$
$$I_3\dot\xi_3 = (I_1-I_2)\Omega\xi_1$$

$\xi_1$과 $\xi_3$의 연립 방정식에서 $e^{\lambda t}$ 해를 시도:

$$\lambda^2 = \frac{(I_2-I_3)(I_1-I_2)}{I_1 I_3}\Omega^2$$

$I_1 < I_2 < I_3$이면 $(I_2-I_3) < 0$이고 $(I_1-I_2) < 0$이므로:

$$\lambda^2 = \frac{(I_2-I_3)(I_1-I_2)}{I_1 I_3}\Omega^2 > 0$$

따라서 $\lambda$가 실수 양수를 가져 **지수 성장** → **불안정**. $\square$

반면 1번 주축($I_1$, 최소) 주위 회전에서:

$$\lambda^2 = \frac{(I_1-I_2)(I_1-I_3)}{I_2 I_3}\Omega^2 < 0 \quad (I_1 < I_2, I_1 < I_3)$$

$\lambda$가 순허수 → **안정적 진동**. 3번 주축($I_3$, 최대) 주위도 같은 방법으로 안정함을 보일 수 있다. $\square$

**테니스 라켓 정리(중간 주축 정리)**: $I_1 < I_2 < I_3$에서 $I_2$ 주축 회전만 불안정하다.

### 오일러 방정식의 보존량

자유 회전($N_i = 0$)에서 두 보존량:

1. **에너지**: $E = \frac{1}{2}(I_1\omega_1^2 + I_2\omega_2^2 + I_3\omega_3^2) = \text{const}$  
   → $\vec\omega$ 공간에서 타원체 (에너지 타원체)

2. **각운동량 크기**: $L^2 = I_1^2\omega_1^2 + I_2^2\omega_2^2 + I_3^2\omega_3^2 = \text{const}$  
   → $\vec\omega$ 공간에서 또 다른 타원체 (운동량 타원체)

$\vec\omega$는 두 타원체의 교선을 따라 움직인다(**폴호드(polhode)**). 이 운동은 타원 적분으로 정확히 풀 수 있다(야코비 타원 함수).

### 공간 여파원(Herpolhode)과 폴호드 관계

몸체틀에서 $\vec\omega$가 그리는 곡선이 폴호드, 공간틀에서 $\vec L$ 주위를 $\vec\omega$가 그리는 곡선이 **여파원(herpolhode)**이다. 대칭 팽이($I_1 = I_2 \neq I_3$)에서 폴호드와 여파원이 모두 원이 된다.

### 대칭 팽이의 세차와 장동

$I_1 = I_2 \equiv I_\perp \neq I_3$(대칭 팽이), 자유 회전:

$$\dot\omega_1 = \frac{I_\perp - I_3}{I_\perp}\omega_3\omega_2 \equiv \Omega_{\rm body}\omega_2$$
$$\dot\omega_2 = -\Omega_{\rm body}\omega_1$$
$$\dot\omega_3 = 0$$

$\omega_3 = \text{const}$, 그리고 $(\omega_1, \omega_2)$가 진동수 $\Omega_{\rm body} = \frac{(I_3-I_\perp)}{I_\perp}\omega_3$으로 원 운동 → **몸체틀에서의 장동(body frame nutation)**.

**세차 운동(중력 하에서)**: 팽이가 수직에서 기울어져 있을 때, 중력 토크 $\vec N = Mg(\hat z \times \hat n_3)l$ ($l$: 받침점에서 무게중심까지). $|\vec L| = I_3\omega_{\rm spin}$이 크면:

$$\dot\phi_{\rm prec} = \frac{Mgl}{L} = \frac{Mgl}{I_3\omega_{\rm spin}}$$

세차 속도는 스핀 각속도에 반비례한다.

---

## 🧪 실험·관측 증거

- **ISS 테니스 라켓 실험(2019)**: 우주비행사가 손잡이를 던졌을 때 중간 주축 주위 회전이 180° 뒤집힌 후 다시 180° 뒤집히는("드잔코프 효과") 운동을 ISS 미시중력 환경에서 완벽하게 재현했다.
- **찬들러 요동(1891)**: 세스 찬들러가 측성학 자료에서 지구 자전축의 ~435일 요동을 발견. 오일러 예측 305일과 다름 → 지구의 탄성 때문. 오늘날 GPS 네트워크로 수 cm 정밀도로 모니터링.
- **자이로스코프 나침반**: 오일러 방정식과 지구 자전을 결합해 진북을 찾는다. 선박 항법에서 자기 나침반보다 정확하다(자기 이상에 무관).
- **파이오니아 이상(Pioneer Anomaly)**: 파이오니아 10, 11호의 예측과 다른 감속은 처음에 새 물리로 해석됐으나, 나중에 복사압과 정교한 강체 동역학 계산으로 설명됐다. 강체 동역학의 정밀도를 보여주는 사례.

---

## 🔬 경계

| 상황 | 오일러 방정식의 한계 |
|---|---|
| 탄성 변형 | 관성텐서가 시간 의존적이 됨 |
| 유체 포함 | 내부 유체의 슬로싱이 각운동량 재분배 |
| 에너지 소산 | 비강체 감쇠로 최대 $I$ 축으로 수렴 |
| 일반 상대론 | 자이로스코프 세차(측지 세차, LT 세차) |
| 다체 결합 | 연결된 강체들의 관절 역학 |

---

## 🧬 횡단 원리

- **리아푸노프 안정성**: 중간 주축의 불안정성은 $\lambda > 0$ 고유값으로 나타난다. 동일한 선형 안정성 분석이 유체역학, 레이저 모드 선택, 생태계 평형 분석에 쓰인다(→ L3).
- **해밀토니안 구조**: 자유 강체의 오일러 방정식은 $\{L_i, L_j\} = \epsilon_{ijk}L_k$의 포아송 구조를 가진다. 이는 $\mathfrak{so}(3)$ 대수이며, 각운동량 대수의 고전 버전이다(→ L0 symmetry, → L4).
- **타원 함수**: 폴호드는 야코비 타원 함수로 정확히 기술된다. 같은 수학이 단진자의 정확 해, KdV 솔리톤, 그리고 비대칭 팽이에 등장한다.
- **에너지 면의 기하학**: 각운동량 구면과 에너지 타원체의 교선이 상 공간 궤적이다. 이 기하학적 관점은 해밀토니안 역학의 전형적 사고법이다(→ ch4-hamiltonian).

---

## 🪜 창발

오일러 방정식에서 창발하는 현상들:

1. **회전 안정성의 계층**: 세 주축 중 두 개(최대, 최소)는 안정하고 하나(중간)는 불안정하다. 단순한 부등식 $I_1 < I_2 < I_3$만으로 안정성 구조가 완전히 결정된다.

2. **에너지 감소의 자발적 종착점**: 실제 물체는 미세 진동으로 에너지를 조금씩 잃는다. 각운동량은 보존하면서 에너지를 최소화하면 $L^2/(2I)$를 최소화해야 하므로, $I$가 최대인 주축 회전으로 수렴한다. 위성의 "자연적 안정화"가 이것이다.

3. **세차의 보편성**: 각운동량을 가진 물체(팽이, 전자 스핀, 핵 자기 모멘트)에 토크가 가해지면 세차가 나타난다. 오일러 방정식이 지배하는 이 패턴은 고전에서 양자까지 동일하다.

---

## 📐 예측·반증

1. **중간 주축 불안정 시간 척도**: $\tau \sim I_\perp / [(I_2-I_3)(I_2-I_1)]^{1/2}\Omega^{-1}$. 이 시간이 지나면 텀블링이 시작된다. ISS 실험과 비교 가능.
2. **세차 속도-스핀 역관계**: $\dot\phi_{\rm prec} \propto 1/\omega_{\rm spin}$. 팽이 실험에서 스핀을 2배 빠르게 하면 세차 속도가 절반이 되어야 한다.
3. **에너지 소산 후 최종 상태**: 처음에 어떤 방향으로 회전해도 에너지 소산 후 최대 $I$ 주축 주위 회전으로 수렴해야 한다. 위성 관측으로 확인 가능.

---

## 🤔 다음 질문

- 비대칭 팽이($I_1 \neq I_2 \neq I_3$)의 자유 회전을 야코비 타원 함수로 정확히 풀어라.
- 중력 하에서 팽이의 장동 주파수는 얼마인가? 장동 운동의 정확 해(정확한 의미의 "불규칙 팽이")를 구할 수 있는가?
- 강체 역학을 해밀토니안 형식으로 표현할 때 위상 공간은 무엇인가? ($SO(3) \times \mathbb{R}^3$ 위의 코탕겐트 다발)
- 전자 스핀의 세차(라모어 세차)를 오일러 방정식의 어떤 양자 아날로그로 이해하는가?(→ L4)

---

```
원리 요약
─────────
• 오일러 방정식 Iᵢω̇ᵢ + (Iₖ−Iⱼ)ωⱼωₖ = Nᵢ 는 몸체틀에서 강체 회전을 지배한다.
• 선형 안정성 분석에서 λ² = (I₂−I₃)(I₁−I₂)Ω²/(I₁I₃): 
  I₁<I₂<I₃이면 중간(I₂) 주축 회전만 불안정(λ 실수)하다.
• 에너지 소산이 있으면 회전은 최대 주관성모멘트 주축으로 수렴한다.
• 세차 속도: φ̇_prec = Mgl/(I₃ω_spin).

경계 요약
─────────
• 탄성 변형, 유체 내부, 에너지 소산, 상대론적 효과에서 오일러 방정식이 수정된다.

창발 요약
─────────
• 주관성모멘트의 부등식 관계만으로 회전 안정성 계층과 에너지 수렴 방향이 창발한다.
```

---

---

```
🧩 Principle — 오일러 방정식 $I_i\dot{\omega}_i - (I_j - I_k)\omega_j\omega_k = N_i$에서 선형 안정성 분석은 $\lambda^2 = \frac{(I_2-I_3)(I_1-I_2)}{I_1I_3}\Omega^2$를 낳아, $I_1 < I_2 < I_3$일 때 오직 중간 주축($I_2$)만 지수 성장 불안정($\lambda$ 실수)임을 증명한다.
🔬 Boundary  — 탄성 변형, 유체 슬로싱, 에너지 소산, 일반 상대론적 자이로 세차(측지 세차, 렌스-티링)에서 자유 오일러 방정식의 예측이 정량적으로 수정된다.
🪜 Emergence — 부등식 $I_1 < I_2 < I_3$만으로 회전 안정성 계층이 창발하고, 에너지 소산 시 최대 $I$ 주축 수렴(위성 자연 안정화) 및 세차·장동 패턴이 고전에서 양자(라모어 세차)까지 보편적으로 나타난다(→ L4).
```

---

## 📝 연습문제

**문제 1 (기초)** 자유 대칭 팽이($I_1 = I_2 = I_\perp$, $I_3$)에서 오일러 방정식을 풀고, 몸체틀 내 각속도 $\vec\omega$의 운동을 기술하라. 장동 주파수 $\Omega_{\rm body} = (I_3-I_\perp)\omega_3/I_\perp$를 유도하라.

<details>
<summary>해설</summary>

$I_1 = I_2 = I_\perp$인 경우 오일러 방정식:
$$I_\perp\dot\omega_1 = (I_\perp - I_3)\omega_3\omega_2$$
$$I_\perp\dot\omega_2 = -(I_\perp - I_3)\omega_3\omega_1$$
$$I_3\dot\omega_3 = 0 \Rightarrow \omega_3 = \text{const}$$

$\Omega_{\rm body} \equiv \frac{(I_3-I_\perp)}{I_\perp}\omega_3$으로 정의하면:

$$\dot\omega_1 = -\Omega_{\rm body}\omega_2, \quad \dot\omega_2 = \Omega_{\rm body}\omega_1$$

복소 변수 $\eta = \omega_1 + i\omega_2$로:
$$\dot\eta = i\Omega_{\rm body}\eta \Rightarrow \eta(t) = \eta_0 e^{i\Omega_{\rm body}t}$$

즉 $(\omega_1, \omega_2)$가 각진동수 $\Omega_{\rm body}$로 원 운동한다. 몸체틀에서 $\vec\omega$는 대칭 팽이의 3축 주위를 원뿔 운동한다(장동). $\square$

</details>

---

**문제 2 (심화)** 비대칭 자유 팽이($I_1 < I_2 < I_3$)에서 오일러 방정식의 두 보존량을 이용해 $\omega_2(\omega_1)$ 곡선이 타원임을 보이고, 1번 주축과 3번 주축 근방 운동의 특성 주파수(소진동 주파수)를 구하라.

<details>
<summary>해설</summary>

에너지와 각운동량 보존:
$$2E = I_1\omega_1^2 + I_2\omega_2^2 + I_3\omega_3^2$$
$$L^2 = I_1^2\omega_1^2 + I_2^2\omega_2^2 + I_3^2\omega_3^2$$

이 두 방정식에서 $\omega_3$를 소거하면 $\omega_1$-$\omega_2$ 평면에서 타원 방정식이 나온다. 구체적으로:

$$\omega_2^2\frac{I_2(I_3-I_2)}{I_3-I_2\text{ coeff}} + \omega_1^2\frac{I_1(I_3-I_1)}{...} = \text{const}$$

1번 주축 근방 소진동: $\omega^{(0)} = (\Omega,0,0)$, 섭동 $(\Omega,\xi_2,\xi_3)$. 선형화된 방정식에서:

$$I_1\dot\xi_1 \approx 0, \quad I_2\dot\xi_2 = (I_1-I_3)\Omega\xi_3, \quad I_3\dot\xi_3 = (I_2-I_1)\Omega\xi_2$$

$$\lambda^2 = \frac{(I_1-I_3)(I_2-I_1)}{I_2I_3}\Omega^2 < 0 \quad (\text{안정})$$

소진동 주파수: $\omega_{\rm osc,1} = \Omega\sqrt{\frac{(I_3-I_1)(I_2-I_1)}{I_2I_3}}$

3번 주축 근방: $\omega_{\rm osc,3} = \Omega\sqrt{\frac{(I_3-I_1)(I_3-I_2)}{I_1I_2}}$

</details>

---

**문제 3 (논문 비평)** 드잔코프(Dzhanibekov) 효과는 1985년 소련 우주비행사 드잔코프가 우주 정거장에서 윙너트를 던졌을 때 발견됐다. 이 효과가 고전 역학의 예측과 완전히 일치하면서도 많은 물리학자들이 직관에 반한다고 느끼는 이유를 논하라. 또한 이 효과가 에너지와 각운동량이 모두 보존됨에도 불구하고 운동이 "이상하게" 보이는 것이 왜인지 위상 공간 관점에서 설명하라.

<details>
<summary>해설</summary>

직관의 이유: 일상 생활에서 물체를 던지면 안정적으로 돈다고 경험한다. 책, 스마트폰 등을 던질 때 실제로는 중간 주축(일반적으로 가장 넓은 면에 수직)으로 던지지 않기 때문이다. 또한 지구 환경에서는 공기저항이 빠르게 감쇠시켜 불안정성이 드러나지 않는다.

이론적 이유: 중간 주축($I_2$) 근방 폴호드가 두 개의 특이점(분리점, separatrix)을 가진다. 에너지 타원체와 $L^2$ 구면의 교선이 분리자 근방에서 "$\infty$" 모양(렘니스케이트)을 이룬다. 이 곡선을 따라가면 $\vec\omega$가 +$\hat e_2$에서 −$\hat e_2$로 "점프"하는 것처럼 보인다.

위상 공간 관점: $\vec\omega$ 공간에서 두 타원체의 교선을 그리면, 최대·최소 주축 근방의 교선은 닫힌 타원, 중간 주축 근방의 교선은 두 이상 점(heteroclinic orbit)을 연결하는 분리선이다. 실제 계는 분리자 근방에서 천천히(로그 시간) 움직이므로 분리자를 "가로지르는" 것처럼 보이지만, 실제로는 유한 시간에 분리자를 통과하지 않는다. 섭동이 있으면(미세 탄성 등) 분리자 근방 궤적이 전환되어 실질적 "뒤집힘"이 발생한다. 에너지·각운동량이 둘 다 보존되면서도 방향이 바뀌는 것은 $S^2$ 위 비선형 동역학의 특성이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 오일러 방정식 수치 적분: 드잔코프 효과

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

# 주관성모멘트 (I1 < I2 < I3)
I1, I2, I3 = 1.0, 2.0, 3.0

def euler_eqs(w, t, I1, I2, I3):
    w1, w2, w3 = w
    dw1 = (I2 - I3) * w2 * w3 / I1
    dw2 = (I3 - I1) * w3 * w1 / I2
    dw3 = (I1 - I2) * w1 * w2 / I3
    return [dw1, dw2, dw3]

t = np.linspace(0, 40, 10000)

fig, axes = plt.subplots(2, 3, figsize=(15, 8))

# 세 가지 초기 조건: 각 주축 근방
cases = [
    ([1.0, 0.01, 0.01], '최소 주축($I_1$) 근방 — 안정', 'C0'),
    ([0.01, 1.0, 0.01], '중간 주축($I_2$) 근방 — 불안정 (드잔코프)', 'C1'),
    ([0.01, 0.01, 1.0], '최대 주축($I_3$) 근방 — 안정', 'C2'),
]

for col, (w0, title, color) in enumerate(cases):
    sol = odeint(euler_eqs, w0, t, args=(I1, I2, I3))
    w1, w2, w3 = sol[:,0], sol[:,1], sol[:,2]

    # 에너지·각운동량 보존 확인
    E = 0.5*(I1*w1**2 + I2*w2**2 + I3*w3**2)
    L2 = I1**2*w1**2 + I2**2*w2**2 + I3**2*w3**2

    ax_top = axes[0][col]
    ax_top.plot(t, w1, label='$\\omega_1$', lw=0.8)
    ax_top.plot(t, w2, label='$\\omega_2$', lw=0.8, ls='--')
    ax_top.plot(t, w3, label='$\\omega_3$', lw=0.8, ls=':')
    ax_top.set_title(title, fontsize=9)
    ax_top.set_xlabel('시간')
    ax_top.set_ylabel('$\\omega_i$')
    ax_top.legend(fontsize=7)

    ax_bot = axes[1][col]
    ax_bot.plot(t, (E - E[0])/E[0]*100, label='에너지 편차 (%)', color='C3')
    ax_bot.plot(t, (L2 - L2[0])/L2[0]*100, label='$L^2$ 편차 (%)', color='C4', ls='--')
    ax_bot.set_xlabel('시간')
    ax_bot.set_ylabel('상대 오차 (%)')
    ax_bot.legend(fontsize=7)
    ax_bot.set_title('보존량 검증')

plt.suptitle('오일러 방정식: 세 주축 근방 안정성', fontsize=12)
plt.tight_layout()
plt.savefig('euler_equations_stability.png', dpi=150)
plt.show()
```

### 실험 2 — 폴호드: 위상 공간 궤적

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
from mpl_toolkits.mplot3d import Axes3D

I1, I2, I3 = 1.0, 2.0, 3.0

def euler_eqs(w, t):
    w1, w2, w3 = w
    return [(I2-I3)*w2*w3/I1, (I3-I1)*w3*w1/I2, (I1-I2)*w1*w2/I3]

t = np.linspace(0, 60, 50000)

fig = plt.figure(figsize=(15, 5))

# 다양한 초기 조건으로 폴호드 그리기
init_conds = [
    [1.0, 0.0, 0.0],   # I1 주축
    [0.0, 1.0, 0.0],   # I2 주축
    [0.0, 0.0, 1.0],   # I3 주축
    [0.8, 0.1, 0.6],   # 일반 위치
    [0.01, 1.0, 0.01], # 중간 주축 근방
]

ax = fig.add_subplot(131, projection='3d')
colors = ['C0','C1','C2','C3','C4']
for w0, color in zip(init_conds, colors):
    sol = odeint(euler_eqs, w0, t)
    ax.plot(sol[:,0], sol[:,1], sol[:,2], color=color, lw=0.3, alpha=0.8)
ax.set_xlabel('$\\omega_1$'); ax.set_ylabel('$\\omega_2$'); ax.set_zlabel('$\\omega_3$')
ax.set_title('폴호드 ($\\omega$ 공간 궤적)')

# 에너지 타원체와 L^2 구면 시각화
ax2 = fig.add_subplot(132)
# w1-w2 평면 단면
w0_list = np.linspace(-1.5, 1.5, 100)
w1g, w2g = np.meshgrid(w0_list, w0_list)
E_ref = 0.5*(I1*0.5**2 + I2*0.7**2 + I3*0.51**2)
L2_ref = I1**2*0.5**2 + I2**2*0.7**2 + I3**2*0.51**2
# w3 실수 조건만 체크
w3_sq_E  = (2*E_ref  - I1*w1g**2 - I2*w2g**2) / I3
w3_sq_L2 = (L2_ref   - I1**2*w1g**2 - I2**2*w2g**2) / I3**2
ax2.contour(w1g, w2g, w3_sq_E,  levels=[0], colors=['C0'], linewidths=2)
ax2.contour(w1g, w2g, w3_sq_L2, levels=[0], colors=['C2'], linewidths=2)
ax2.set_xlabel('$\\omega_1$'); ax2.set_ylabel('$\\omega_2$')
ax2.set_title('$w_1$–$w_2$ 평면: 에너지(파랑)·각운동량(초록) 교선')

# 중간 주축 근방 확대
ax3 = fig.add_subplot(133)
w0_close = [0.01, 1.0, 0.01]
sol_close = odeint(euler_eqs, w0_close, t)
ax3.plot(t[:5000], sol_close[:5000,1], lw=0.8, color='C1')
ax3.axhline(0, color='red', ls='--', lw=0.5)
ax3.set_xlabel('시간')
ax3.set_ylabel('$\\omega_2$')
ax3.set_title('중간 주축 근방: 뒤집힘 관찰')

plt.tight_layout()
plt.savefig('polhode_phase_space.png', dpi=150)
plt.show()
```

### 실험 3 — 세차 운동: 팽이 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

# 대칭 팽이 (I1=I2=I_perp, I3) 중력 하에서
I_perp = 1.0
I3 = 3.0
M = 1.0
g = 9.8
l = 0.5  # 받침점에서 무게중심까지

# 오일러 방정식 + 중력 토크 (오일러 각 방정식)
def gyroscope_ode(state, t):
    phi, theta, psi, dphi, dtheta, dpsi = state
    # 몸체틀 각속도
    wx = dphi*np.sin(theta)*np.sin(psi) + dtheta*np.cos(psi)
    wy = dphi*np.sin(theta)*np.cos(psi) - dtheta*np.sin(psi)
    wz = dphi*np.cos(theta) + dpsi

    # 중력 토크 (몸체틀에서)
    Nx =  M*g*l*np.sin(theta)*np.cos(psi)*0  # 간략화: 몸체틀
    Ny =  M*g*l*np.sin(theta)  # 대략적 추정
    Nz = 0.0

    # 오일러 방정식
    dwx = ((I_perp - I3)*wy*wz + Nx) / I_perp
    dwy = ((I3 - I_perp)*wz*wx + Ny) / I_perp
    dwz = Nz / I3

    # 각속도 → 오일러 각 미분 (역변환)
    if abs(np.sin(theta)) < 1e-10:
        return [dphi, dtheta, dpsi, 0, 0, 0]
    d2phi   = (dwx*np.sin(psi) + dwy*np.cos(psi)) / np.sin(theta)
    d2theta =  dwx*np.cos(psi) - dwy*np.sin(psi)
    d2psi   =  dwz - d2phi*np.cos(theta)
    return [dphi, dtheta, dpsi, d2phi, d2theta, d2psi]

# 초기 조건: 30도 기울어진 빠른 팽이
phi0, theta0, psi0 = 0.0, np.pi/6, 0.0
dphi0 = 0.0  # 처음 세차 없음
dtheta0 = 0.0
dpsi0 = 20.0  # 빠른 스핀

state0 = [phi0, theta0, psi0, dphi0, dtheta0, dpsi0]
t = np.linspace(0, 5, 5000)
sol = odeint(gyroscope_ode, state0, t, rtol=1e-8)

phi_t = sol[:,0]
theta_t = sol[:,1]
dphi_t = sol[:,3]

# 이론 세차 속도
omega_spin = dpsi0
prec_theory = M*g*l / (I3*omega_spin)
print(f"세차 이론값: {prec_theory:.4f} rad/s")
print(f"수치 세차값: {np.mean(dphi_t[500:]):.4f} rad/s")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))
axes[0].plot(t, np.degrees(phi_t), label='$\\phi$ (방위각)')
axes[0].plot(t, np.degrees(theta_t), label='$\\theta$ (기울기 각)')
axes[0].set_xlabel('시간 (s)')
axes[0].set_ylabel('각도 (도)')
axes[0].set_title('팽이의 세차와 장동')
axes[0].legend()

axes[1].plot(t[100:], dphi_t[100:], lw=0.8, color='C2')
axes[1].axhline(prec_theory, color='red', ls='--', label=f'이론 세차속도 {prec_theory:.3f} rad/s')
axes[1].set_xlabel('시간 (s)')
axes[1].set_ylabel('$\\dot\\phi$ (rad/s)')
axes[1].set_title('세차 속도')
axes[1].legend()

plt.tight_layout()
plt.savefig('gyroscope_precession.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 강체 운동학](./04-rigid-body-kinematics.md) · [🏠 README](../README.md) · [다음: 산란 ▶](./06-scattering.md)

</div>
