# 06. 리우빌 정리

*위상공간의 흐름은 압축되지 않는다 — 모양은 변해도 부피는 영원히 불변이다.*

---

## 🎯 핵심 질문

해밀턴 역학에서 위상공간 흐름이 비압축성(incompressible)이라는 것은 무슨 뜻인가? 점들의 구름이 시간에 따라 변형될 때 왜 부피는 보존되는가? 이것이 통계역학의 앙상블 이론과 어떻게 연결되며, 열역학적 비가역성(시간의 화살)과는 어떤 긴장을 이루는가?

---

## 🌍 어디서 나타나나

- **통계역학·앙상블 이론**: 미시 상태의 앙상블이 위상공간 밀도 $\rho(q,p,t)$로 기술된다. 리우빌 방정식 $d\rho/dt = 0$은 볼츠만 $H$-정리와 함께 통계역학의 기초를 이룬다(→ L2 statmech).
- **비선형 동역학·카오스**: 해밀턴 카오스에서도 위상공간 부피는 보존된다. 단 부피는 얇고 구불구불한 필라멘트로 늘어난다 — 이것이 혼합(mixing)이다.
- **입자가속기 빔 역학**: 에미턴스(emittance)는 빔 위상공간 면적이며 리우빌 정리에 의해 보존된다. 빔 냉각(beam cooling)은 비해밀턴 항(방사 감쇠 등)을 통해서만 가능하다.
- **플라즈마 물리**: 무충돌 플라즈마의 블라소프(Vlasov) 방정식은 리우빌 방정식의 6차원($\mathbf{r}, \mathbf{v}$) 버전이다.
- **양자 정보**: 유니터리 진화가 힐베르트 공간 부피(=노름)를 보존하는 것이 리우빌 정리의 양자 아날로그다.

---

## 🔍 직관의 함정

**"위상공간 부피가 보존된다면 카오스 계에서도 예측이 가능한가?"**

부피 보존과 예측 가능성은 다른 개념이다. 카오스 계에서 부피는 보존되지만, 모양이 지수적으로 늘어나고 구불구불해진다. 초기 조건의 미세한 불확실성(작은 구)이 시간이 지나면서 길고 얇은 실 모양으로 변형된다. 부피는 같아도 실제 위치를 아는 데 필요한 정보가 폭발적으로 증가한다.

**"소산 계(dissipative system)에서는 위상공간이 수축하는데, 이는 리우빌 정리와 모순인가?"**

아니다. 리우빌 정리는 해밀턴 계에만 적용된다. 소산이 있으면 방정식이 해밀턴 형태가 아니므로 정리가 적용되지 않는다. 로렌츠 끌개(Lorenz attractor)가 위상공간 부피를 수축시키는 것은 비해밀턴 동역학의 증거다.

**"리우빌 정리가 열역학 제2법칙(엔트로피 증가)과 어떻게 공존하는가?"**

이것이 볼츠만의 "역설"이다: 미시적으로는 위상공간 부피가 보존(리우빌)되고 시간 가역적인데, 거시적으로는 엔트로피가 증가한다. 해답의 핵심은 **코스 그레이닝(coarse-graining)**: 거시적으로 구별할 수 없는 미시 상태들을 하나의 거시 상태로 묶으면, 이 "거시 부피"는 증가한다. 미시 부피(리우빌) ≠ 거시 부피(볼츠만 엔트로피).

---

## ⚙️ 제1원리 유도

**벡터장 발산 계산.** 위상공간 $\mathcal{P}$의 점 $\mathbf{x} = (q^1, \ldots, q^n, p_1, \ldots, p_n)$에서 해밀턴 벡터장 $\dot{\mathbf{x}} = (\dot{q}^i, \dot{p}_i)$의 발산을 계산한다:

$$\text{div}(\dot{\mathbf{x}}) = \sum_{i=1}^n \left(\frac{\partial \dot{q}^i}{\partial q^i} + \frac{\partial \dot{p}_i}{\partial p_i}\right) = \sum_{i=1}^n \left(\frac{\partial^2 H}{\partial q^i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q^i}\right) = 0. \tag{1}$$

혼합편미분의 상등에 의해 발산이 정확히 0이다. $\square$

**위상공간 부피 보존.** 위상공간의 임의의 영역 $\Omega(t)$가 해밀턴 흐름을 따라 이동한다고 하자. 유체역학의 레이놀즈 수송 정리에 의해

$$\frac{d}{dt}\text{Vol}[\Omega(t)] = \int_{\Omega(t)} \text{div}(\dot{\mathbf{x}})\, d^{2n}x = 0. \tag{2}$$

따라서 위상공간 부피는 보존된다. $\square$

**심플렉틱 형식에 의한 증명.** 위상공간 부피는 $\omega^n = \omega \wedge \omega \wedge \cdots \wedge \omega$ ($n$번)에 비례한다. 해밀턴 흐름 $\varphi_t$는 $\omega$를 보존한다($\varphi_t^*\omega = \omega$, 정준성의 정의). 따라서 $\varphi_t^*\omega^n = \omega^n$이 보존된다. $\square$

**리우빌 방정식 유도.** 위상공간 위의 밀도 함수 $\rho(q, p, t)$가 확률(또는 앙상블) 밀도라 하자. 연속 방정식(continuity equation):

$$\frac{\partial \rho}{\partial t} + \text{div}(\rho \dot{\mathbf{x}}) = 0. \tag{3}$$

$\text{div}(\rho\dot{\mathbf{x}}) = \rho\,\text{div}(\dot{\mathbf{x}}) + \dot{\mathbf{x}} \cdot \nabla\rho = 0 + \dot{\mathbf{x}} \cdot \nabla\rho$이므로

$$\frac{\partial \rho}{\partial t} + \sum_i\left(\dot{q}^i \frac{\partial\rho}{\partial q^i} + \dot{p}_i\frac{\partial\rho}{\partial p_i}\right) = 0.$$

이것은 $\rho$의 전미분이 0임을 뜻한다:

$$\frac{d\rho}{dt} = \frac{\partial\rho}{\partial t} + \{{\rho}, H\} = 0. \tag{4}$$

여기서 포아송 괄호를 이용하면 $\{{\rho}, H\} = \sum_i(\partial_{q^i}\rho \cdot \partial_{p_i}H - \partial_{p_i}\rho \cdot \partial_{q^i}H)$이다. 이것이 **리우빌 방정식**이다. $\square$

**해석**: 유체 요소를 따라 이동할 때($d/dt$, 라그랑지안 미분) 밀도 $\rho$는 변하지 않는다. 앙상블 점들이 위상공간에서 비압축 유체처럼 흐른다.

**좌표독립적 형식.** 리우빌 방정식은

$$\mathcal{L}_{X_H}\rho = 0 \tag{5}$$

으로 쓸 수 있다. $\mathcal{L}_{X_H}$는 $X_H$ 방향의 리 미분이다. 이것은 $\rho$가 해밀턴 흐름의 불변 측도(invariant measure)임을 뜻한다.

**푸앵카레 재귀 정리 (Poincaré Recurrence Theorem).** 위상공간 부피가 유한하고 흐름이 부피를 보존한다면, 임의의 점은 임의의 작은 근방으로 무한히 자주 돌아온다. 증명: 반복되지 않는 점의 집합이 유한 부피를 가져야 하지만, 리우빌에 의해 부피 보존이 이를 모순이게 한다. $\square$

---

## 🧪 실험·관측 증거

- **입자가속기 에미턴스 측정**: CERN LHC, KEK B팩토리 등에서 빔 에미턴스가 (방사 감쇠 없는 구간에서) 보존됨이 정밀 측정으로 확인된다. 방사 감쇠를 통한 빔 냉각은 비해밀턴 항을 인위적으로 도입한다.
- **볼츠만 $H$-정리와의 비교**: 기체의 압력-부피 측정은 거시 엔트로피 증가와 일치하지만, 단일 분자의 위상공간 궤적은 리우빌 정리를 만족한다.
- **양자 버전 확인**: 유니터리 진화 $\hat{U}(t)|\psi\rangle$에서 노름 $\langle\psi|\psi\rangle$이 보존되는 것이 리우빌 정리의 양자 아날로그이며, 이것은 양자 간섭 실험에서 직접 확인된다.

---

## 🔬 경계

| 상황 | 한계 |
|---|---|
| 소산 계 | 위상공간 부피 수축; $\text{div}(\dot{\mathbf{x}}) < 0$; 끌개(attractor) 등장 |
| 코스 그레이닝 | 거시 엔트로피 증가; 미시 리우빌과 공존 가능 |
| 양자역학 | 힐베르트 공간 노름 보존; 위그너 함수(Wigner function)가 리우빌 방정식 만족(→ L3) |
| 개방 계(open systems) | 환경과의 결합이 비해밀턴 항 도입; 린드블라드 방정식(→ L3) |
| 일반상대론 | 유한 위상공간 가정이 깨질 수 있음; 블랙홀 정보 역설 |

---

## 🧬 횡단 원리

**에르고딕 이론(Ergodic theory)**: 리우빌 측도를 불변으로 하는 흐름이 에르고딕(ergodic)이면 시간평균 = 앙상블 평균이 된다. 이것이 통계역학에서 앙상블을 쓸 수 있는 근거다.

**볼츠만 방정식과의 연결**: 충돌이 없는 극한(블라소프 방정식)은 6차원 리우빌 방정식이다. 충돌 항의 도입이 리우빌 대칭 파괴이며, 이를 통해 엔트로피 증가가 나타난다(볼츠만 $H$-정리).

**폴링-영 법칙과 정보 이론**: 리우빌 정리는 정보 이론적으로 "해밀턴 흐름 아래서 정보가 생성되거나 소멸되지 않는다"고 해석된다. 이것은 $d S_\text{Boltzmann}/dt \geq 0$과 표면적 모순이지만, 정보의 접근 가능성(accessibility)이 감소하는 것이다.

**심플렉틱 위상(symplectic topology)**: 리우빌 정리의 강화인 그로모프 비압착 정리(Gromov non-squeezing theorem)는 위상공간의 구를 더 좁은 원통에 집어넣을 수 없음을 말한다. 이것은 리우빌이 측도가 아니라 심플렉틱 위상을 보호함을 보인다(→ L2 symplectic topology).

---

## 🪜 창발

1. **앙상블 역학**: 단일 궤도 대신 앙상블 밀도 $\rho$의 시간발전을 기술하는 리우빌 방정식은 통계역학의 운동론적 기초를 제공한다. 볼츠만 분포 $\rho \propto e^{-\beta H}$가 리우빌 방정식의 정상해다.
2. **푸앵카레 재귀**: 리우빌 정리의 귀결로, 해밀턴 계는 충분히 긴 시간이 지나면 초기 상태 근처로 돌아온다. 이것은 통계역학의 단순 엔트로피 증가 그림을 복잡하게 만든다.
3. **혼합(Mixing)과 에르고딕성**: 위상공간 부피는 보존되지만 혼합이 일어나면 밀도가 점점 균일해진다(거친 척도에서). 이것이 열역학적 평형을 향한 이완의 미시적 메커니즘이다.

---

## 📐 예측·반증

1. **에미턴스 보존 예측**: 비소산 선형 빔 광학에서 위상공간 면적이 보존된다고 예측하며, 가속기 측정이 이를 지지한다. 비선형 오차(sextupole, octupole 등)가 빔을 변형하지만 부피를 유지한다.
2. **푸앵카레 재귀 반증 시도**: 열역학 제2법칙에 따르면 엔트로피는 단조 증가해야 한다. 그러나 리우빌+푸앵카레는 재귀를 요구한다. 이 역설은 "코스 그레이닝"으로 해소되며, 재귀 시간이 우주의 나이보다 훨씬 길어 관측 불가능하다.
3. **블랙홀 정보 역설**: 블랙홀 증발(호킹 복사)이 리우빌 정리를 위반하는가? 만약 정보가 블랙홀에서 소멸된다면 리우빌 정리가 파괴된다. 이것은 현재 미해결 문제이며, 홀로그래픽 원리(AdS/CFT)가 정보 보존을 제안한다(→ L3).

---

## 🤔 다음 질문

- 소진동·정규 모드 계에서 리우빌 정리는 어떻게 나타나는가? (→ ch5-oscillation-rigid-central/01-small-oscillations-normal-modes.md)
- 볼츠만 $H$-정리는 리우빌 정리와 어떻게 공존하는가? 정밀한 의미에서의 코스 그레이닝은 무엇인가? (→ L2 statmech)
- 리우빌 정리의 양자 버전(유니터리 진화)이 측정(measurement) 과정에서 어떻게 깨지는가? (→ L3 quantum measurement)

---

```
┌──────────────────────────────────────────────────────────────────┐
│ PRINCIPLE   div(ẋ) = 0  (해밀턴 벡터장 비압축)                  │
│             dρ/dt = ∂ρ/∂t + {ρ,H} = 0  (리우빌 방정식)         │
│             Vol[Ω(t)] = const  (위상공간 부피 보존)              │
├──────────────────────────────────────────────────────────────────┤
│ BOUNDARY    소산 계: div < 0, 끌개 창발                          │
│             코스 그레이닝: 거시 엔트로피 증가와 공존             │
├──────────────────────────────────────────────────────────────────┤
│ EMERGENCE   앙상블 역학, 에르고딕 이론                           │
│             혼합 → 열역학적 이완, 평형 통계역학                  │
└──────────────────────────────────────────────────────────────────┘
```

---

---

```
🧩 Principle — 해밀턴 벡터장의 발산 $\operatorname{div}(\dot{\mathbf{x}})=\sum_i(\partial_{q^i}\partial_{p_i}H-\partial_{p_i}\partial_{q^i}H)=0$으로부터 위상공간 부피와 앙상블 밀도가 흐름을 따라 보존된다($d\rho/dt=\partial_t\rho+\{\rho,H\}=0$).
🔬 Boundary  — 소산 계에서는 $\operatorname{div}(\dot{\mathbf{x}})<0$이 되어 위상공간이 수축하고 끌개(attractor)가 창발하며, 거시 코스 그레이닝은 깁스 엔트로피를 보존하는 미시 리우빌과 공존하면서 볼츠만 $H$-정리의 엔트로피 증가를 낳는다.
🪜 Emergence — 에르고딕성 조건 아래 시간평균 = 앙상블 평균이 성립하여 통계역학의 앙상블 이론이 정초되고(→ L2 statmech), 그로모프 비압착 정리가 심플렉틱 위상 불변량을 보호하며, 유니터리 진화에 의한 힐베르트 노름 보존이 양자 버전이다(→ L3).
```

---

## 📝 연습문제

**문제 1 (기초)** 2차원 위상공간 $(q, p)$에서 조화진동자 $H = p^2/2 + q^2/2$ ($m = \omega = 1$)의 해밀턴 벡터장 $(\dot{q}, \dot{p}) = (p, -q)$에 대해 발산 $\partial\dot{q}/\partial q + \partial\dot{p}/\partial p$를 계산하라. 초기 조건 $(q_0, p_0) \in [-1,1]^2$의 정사각형 구름이 시간 $t$에서 어떤 모양이 되는지 기술하고 면적이 보존됨을 확인하라.

<details>
<summary>해설</summary>

$$\frac{\partial \dot{q}}{\partial q} + \frac{\partial \dot{p}}{\partial p} = \frac{\partial p}{\partial q} + \frac{\partial(-q)}{\partial p} = 0 + 0 = 0. \quad \checkmark$$

시간발전: $q(t) = q_0\cos t + p_0\sin t$, $p(t) = -q_0\sin t + p_0\cos t$.

야코비 행렬: $M = \begin{pmatrix}\cos t & \sin t \\ -\sin t & \cos t\end{pmatrix}$, $\det M = \cos^2 t + \sin^2 t = 1$.

정사각형 구름은 같은 면적의 기울어진 사각형(전단된 형태)으로 변형된다. 구체적으로, 조화진동자에서는 위상공간 회전이므로 정사각형이 회전되어 평행사변형이 된다. 면적(야코비안)은 $|\det M| = 1$로 보존. $\square$

</details>

---

**문제 2 (심화)** 리우빌 방정식 $\partial\rho/\partial t + \{{\rho, H}\} = 0$에서 볼츠만 분포 $\rho_{\text{eq}} = Z^{-1}e^{-\beta H}$가 정상 해임을 확인하라. 여기서 $Z = \int e^{-\beta H} d^{2n}x$는 분배함수다. 또 $\rho = \rho(H)$ 형태의 임의의 함수도 정상 해임을 보여라.

<details>
<summary>해설</summary>

**볼츠만 분포**: $\rho = Z^{-1}e^{-\beta H}$. $\partial\rho/\partial t = 0$이고,

$$\{{\rho, H}\} = \frac{\partial\rho}{\partial H}\{H, H\} = \frac{\partial\rho}{\partial H} \cdot 0 = 0.$$

따라서 리우빌 방정식 좌변 $= 0$. $\square$

**임의의 $\rho(H)$**:

$$\{{\rho(H), H}\} = \rho'(H)\{H, H\} = 0.$$

이는 $\rho$가 $H$의 임의의 함수이면 정상 해임을 의미한다. 물리적으로: 에너지 등고선 위에서 균일한 밀도는 해밀턴 흐름에 의해 변하지 않는다. 이것이 미시정준(microcanonical), 정준(canonical), 대정준(grand canonical) 앙상블의 공통 구조다. $\square$

</details>

---

**문제 3 (논문 비평)** 볼츠만(1872)의 $H$-정리는 "기체의 거시 엔트로피가 단조 증가한다"를 주장한다. 로슈미트(Loschmidt, 1876)는 "역학 법칙의 시간 가역성과 충돌한다"는 역설을 제기했다. 리우빌 정리를 이용해 이 역설을 현대적으로 해석하고, 코스 그레이닝의 역할을 정확히 서술하라.

<details>
<summary>해설</summary>

**역설의 핵심**: 리우빌 정리에 의해 위상공간 밀도 $\rho$는 해밀턴 흐름에서 보존된다. 따라서 깁스 엔트로피 $S_\text{Gibbs} = -k_B\int\rho\ln\rho\,d^{2n}x$도 보존된다. 그런데 볼츠만 $H$-정리는 거시 엔트로피 증가를 주장한다.

**코스 그레이닝의 역할**: 거시적으로 구별할 수 없는 미시 상태들을 하나의 "셀"로 묶는 과정이 코스 그레이닝이다. 코스 그레이닝된 밀도 $\bar\rho$는 이렇게 정의된다:

$$\bar\rho(\Gamma) = \frac{1}{|\Delta\Gamma|}\int_{\Delta\Gamma}\rho(\Gamma')\,d^{2n}\Gamma'.$$

코스 그레이닝 엔트로피 $S_\text{coarse} = -k_B\int\bar\rho\ln\bar\rho\,d^{2n}x$는 $S_\text{coarse} \geq S_\text{Gibbs}$ (Jensen 부등식)이며, 혼합(mixing)이 일어날 때 증가한다. 

미시 밀도 $\rho$는 점점 얇고 구불구불한 필라멘트 구조를 가지게 되어 "거시적으로는" 더 균일해 보인다. 이것이 코스 그레이닝 엔트로피 증가의 원인이다.

**로슈미트 역설 해소**: 시간 역전 상태는 미시적으로 존재하지만, 정밀하게 제어된 초기 조건이 필요하며 이를 준비하는 것이 사실상 불가능하다. "전형적인(typical)" 초기 조건에서 혼합이 일어나 코스 그레이닝 엔트로피가 증가하는 방향으로 진화한다. 이것이 시간의 비대칭성(화살)의 통계역학적 기원이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 위상공간 점 구름의 변형 (부피 보존 시각화)

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
from matplotlib.patches import FancyArrowPatch

def harmonic_2d(t, y, omega=1.0):
    """2D 조화진동자 해밀턴 방정식"""
    q, p = y
    return [p, -omega**2 * q]

omega = 1.0
N = 200  # 점의 수
np.random.seed(42)

# 초기 점 구름: 정사각형 [0.5, 1.5] x [-0.5, 0.5]
q0_arr = np.random.uniform(0.5, 1.5, N)
p0_arr = np.random.uniform(-0.5, 0.5, N)

t_snapshots = [0, np.pi/4, np.pi/2, 3*np.pi/4, np.pi]
colors = plt.cm.viridis(np.linspace(0, 1, len(t_snapshots)))

fig, axes = plt.subplots(1, len(t_snapshots), figsize=(16, 4))

initial_area = (1.5-0.5) * (0.5-(-0.5))  # = 1.0

for idx, t_end in enumerate(t_snapshots):
    q_t = np.zeros(N)
    p_t = np.zeros(N)
    for i in range(N):
        if t_end == 0:
            q_t[i], p_t[i] = q0_arr[i], p0_arr[i]
        else:
            sol = solve_ivp(harmonic_2d, (0, t_end), [q0_arr[i], p0_arr[i]],
                          rtol=1e-10, atol=1e-12)
            q_t[i], p_t[i] = sol.y[0,-1], sol.y[1,-1]
    
    # 볼록 포각(convex hull)으로 면적 추정
    from scipy.spatial import ConvexHull
    points = np.column_stack([q_t, p_t])
    hull = ConvexHull(points)
    area = hull.volume  # 2D에서 volume = 면적
    
    axes[idx].scatter(q_t, p_t, s=5, color=colors[idx], alpha=0.7)
    axes[idx].set_title(f't={t_end:.2f}\n면적≈{area:.3f}')
    axes[idx].set_xlabel('q')
    axes[idx].set_ylabel('p' if idx == 0 else '')
    axes[idx].set_xlim(-2.5, 2.5)
    axes[idx].set_ylim(-2.5, 2.5)
    axes[idx].set_aspect('equal')
    axes[idx].grid(True, alpha=0.3)

plt.suptitle('리우빌 정리: 위상공간 점 구름의 변형 (면적 보존)', fontsize=13)
plt.tight_layout()
plt.savefig('liouville_cloud.png', dpi=150)
plt.show()
```

### 실험 2 — 단진자에서의 위상공간 부피 보존

```python
import numpy as np
from scipy.integrate import solve_ivp
from scipy.spatial import ConvexHull
import matplotlib.pyplot as plt

g, L, m = 9.8, 1.0, 1.0

def pendulum(t, y):
    theta, p = y
    return [p / (m*L**2), -m*g*L*np.sin(theta)]

# 분리선 아래 (진동 영역) 초기 구름
N = 300
np.random.seed(0)
theta0 = np.random.uniform(-0.3, 0.3, N)
p0 = np.random.uniform(-0.5, 0.5, N)

t_vals = np.linspace(0, 6*np.pi, 8)
areas = []

fig, axes = plt.subplots(2, 4, figsize=(16, 8))
axes = axes.flatten()

for idx, t_end in enumerate(t_vals):
    q_t = np.zeros(N)
    p_t = np.zeros(N)
    for i in range(N):
        if t_end < 1e-10:
            q_t[i], p_t[i] = theta0[i], p0[i]
        else:
            sol = solve_ivp(pendulum, (0, t_end), [theta0[i], p0[i]],
                          rtol=1e-10, atol=1e-12)
            q_t[i], p_t[i] = sol.y[0,-1], sol.y[1,-1]
    
    points = np.column_stack([q_t, p_t])
    hull = ConvexHull(points)
    area = hull.volume
    areas.append(area)
    
    axes[idx].scatter(q_t, p_t, s=5, alpha=0.6, color='steelblue')
    axes[idx].set_title(f't={t_end:.1f}\n볼록 포각 면적={area:.4f}')
    axes[idx].set_xlabel(r'$\theta$', fontsize=10)
    axes[idx].set_ylabel(r'$p_\theta$', fontsize=10)
    axes[idx].grid(True, alpha=0.3)

plt.suptitle('단진자 위상공간 구름 변형 (리우빌 정리 검증)', fontsize=12)
plt.tight_layout()
plt.savefig('liouville_pendulum.png', dpi=150)
plt.show()

print("\n볼록 포각 면적의 시간 변화 (리우빌 → 상수):")
for t, a in zip(t_vals, areas):
    print(f"  t={t:.2f}: 면적={a:.4f}  (초기 대비 {a/areas[0]:.4f})")
```

### 실험 3 — 리우빌 방정식의 수치 해: 조화진동자 밀도 진화

```python
import numpy as np
import matplotlib.pyplot as plt

# 2D 위상공간 격자 위에서 밀도 ρ(q,p,t)를 추적
# 해밀턴 흐름: q(t) = q0 cos(ωt) + p0 sin(ωt), p(t) = -q0 sin(ωt) + p0 cos(ωt)

omega = 1.0
N_grid = 100
q_arr = np.linspace(-3, 3, N_grid)
p_arr = np.linspace(-3, 3, N_grid)
Q, P = np.meshgrid(q_arr, p_arr)

def gaussian_density(q, p, q_c, p_c, sigma):
    return np.exp(-((q-q_c)**2 + (p-p_c)**2)/(2*sigma**2))

sigma = 0.4
q_c0, p_c0 = 1.5, 0.0

fig, axes = plt.subplots(1, 4, figsize=(16, 4))
t_snapshots = [0, np.pi/4, np.pi/2, np.pi]

for idx, t in enumerate(t_snapshots):
    # 역방향 추적: 시각 t의 격자점 (Q,P)에서 초기 위치 구하기
    Q0 = Q * np.cos(omega*t) - P * np.sin(omega*t)
    P0 = Q * np.sin(omega*t) + P * np.cos(omega*t)
    
    # 리우빌: ρ(q,p,t) = ρ₀(q₀(q,p,t), p₀(q,p,t))
    rho = gaussian_density(Q0, P0, q_c0, p_c0, sigma)
    
    im = axes[idx].contourf(Q, P, rho, levels=20, cmap='hot_r')
    axes[idx].set_title(f't = {t:.2f}')
    axes[idx].set_xlabel('q')
    axes[idx].set_ylabel('p' if idx == 0 else '')
    axes[idx].set_aspect('equal')
    plt.colorbar(im, ax=axes[idx], shrink=0.8)

plt.suptitle(r'리우빌 방정식 해: 조화진동자 밀도 $\rho(q,p,t)$ (모양 변형, 정보량 보존)', fontsize=11)
plt.tight_layout()
plt.savefig('liouville_density_evolution.png', dpi=150)
plt.show()

# 깁스 엔트로피 계산 (보존 확인)
entropies = []
for t in np.linspace(0, 2*np.pi, 50):
    Q0 = Q * np.cos(omega*t) - P * np.sin(omega*t)
    P0 = Q * np.sin(omega*t) + P * np.cos(omega*t)
    rho = gaussian_density(Q0, P0, q_c0, p_c0, sigma)
    rho_norm = rho / (rho.sum() + 1e-30)
    S_gibbs = -np.sum(rho_norm * np.log(rho_norm + 1e-30))
    entropies.append(S_gibbs)

print(f"깁스 엔트로피 변동: 최대={max(entropies):.4f}, 최소={min(entropies):.4f}")
print(f"상대 변동: {(max(entropies)-min(entropies))/np.mean(entropies):.2e} (≈0 이면 보존)")
```

---

<div align="center">

[◀ 이전: 해밀턴–야코비 이론](./05-hamilton-jacobi.md) · [🏠 README](../README.md) · [다음: 작은 진동과 정규모드 ▶](../ch5-oscillation-rigid-central/01-small-oscillations-normal-modes.md)

</div>
