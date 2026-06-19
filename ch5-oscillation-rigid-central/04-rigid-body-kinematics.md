# 04. 강체 운동학

*강체의 방향을 기술하는 세 각도, 회전을 운반하는 각속도 벡터, 그리고 질량 분포가 응결된 관성텐서의 구조.*

---

## 🎯 핵심 질문

강체의 순간적 배향(orientation)을 어떻게 좌표로 표현하는가? 그리고 배향의 시간 변화율인 **각속도 벡터** $\vec\omega$는 오일러 각과 어떤 관계를 갖는가? 마지막으로, 강체의 회전 관성을 완전히 기술하는 **관성텐서** $I_{ij}$는 어떻게 정의되고, 왜 텐서 대각화로 "주축(principal axes)"을 찾아야 하는가?

---

## 🌍 어디서 나타나나

- **우주 탐사선 자세 제어**: 보이저, 하야부사 등 탐사선의 방향을 오일러 각 또는 사원수(quaternion)로 기술하고, 반응 휠(reaction wheel)로 제어한다.
- **컴퓨터 그래픽·게임 물리**: 3D 물체의 방향 표현에 사원수 또는 회전 행렬 사용. 짐벌 잠금(gimbal lock)을 피하기 위해 오일러 각 대신 사원수를 선호한다.
- **분자 물리**: 비선형 분자의 회전 스펙트럼은 관성 텐서 주성분(주관성모멘트)으로 결정된다. 대칭 팽이(symmetric top)와 비대칭 팽이의 스펙트럼이 다르다.
- **지구과학**: 지구의 세차와 장동은 관성텐서의 비구형 성분($I_3 \neq I_1$)에서 비롯된다. 钱德勒(Chandler) 요동은 자유 오일러 방정식의 결과다(→ 05-rigid-body-dynamics.md).
- **의공학**: 인체 관절의 회전 운동, 수술 로봇의 관절 제어, MRI 장치의 회전 코일 — 모두 강체 운동학이다.

---

## 🔍 직관의 함정

**함정 1 — 회전의 순서가 중요하다.** 회전은 교환 법칙이 성립하지 않는다. x축 90° 후 z축 90°와 z축 90° 후 x축 90°는 다른 결과를 낳는다. 이것이 $SO(3)$이 비가환군인 이유다.

**함정 2 — 오일러 각 $(\phi, \theta, \psi)$는 유일하지 않다.** $\theta = 0$ 또는 $\pi$에서 $\phi$와 $\psi$가 같은 역할을 해 자유도가 하나 사라진다("짐벌 잠금"). 이는 오일러 각의 좌표 특이점이지 물리적 특이점이 아니다.

**함정 3 — $\vec\omega$는 오일러 각의 시간 미분이 아니다.** $\dot\phi$, $\dot\theta$, $\dot\psi$는 각각 다른 축을 중심으로 한 회전률이다. $\vec\omega = \dot\phi\hat e_\phi + \dot\theta\hat e_\theta + \psi\hat e_\psi$지만, $\hat e_\phi$, $\hat e_\theta$, $\hat e_\psi$가 직교 좌표가 아니기 때문에 $\vec\omega$는 오일러 각 미분의 단순한 합이 아니다.

**함정 4 — 관성텐서는 물체에 고정된 양이 아니다.** 공간틀(space frame)에서 관성텐서는 물체가 회전할 때마다 바뀐다. 반면 몸체틀(body frame)에서는 상수다. 주관성모멘트는 몸체틀에서 대각화한 고유값이다.

---

## ⚙️ 제1원리 유도

### 강체의 자유도

강체의 구성점들은 $|\vec r_i - \vec r_j| = \text{const}$ 조건을 만족한다. $N$개 입자의 $3N$ 자유도에서 이 제약 조건이 $3N - 6$ 자유도(세 병진 + 세 회전)를 남긴다. 질량 중심의 병진 3자유도를 분리하면 순수 회전 3자유도가 남는다. 이 3자유도를 기술하는 좌표가 **오일러 각**이다.

### 오일러 각의 정의

공간틀 $\{X, Y, Z\}$에서 몸체틀 $\{x, y, z\}$로의 변환을 세 순차 회전으로 분해한다(Z-X-Z 규약):

1. Z축 주위 각도 $\phi$ 회전 → 중간 틀 $\{X', Y', Z\}$
2. X'축(절선, line of nodes) 주위 각도 $\theta$ 회전 → 중간 틀 $\{X'', Y', z\}$
3. z축 주위 각도 $\psi$ 회전 → 몸체틀 $\{x, y, z\}$

전체 회전 행렬 $R = R_z(\psi)R_x(\theta)R_z(\phi)$:

$$R = \begin{pmatrix}
\cos\psi\cos\phi - \sin\psi\cos\theta\sin\phi & \cos\psi\sin\phi + \sin\psi\cos\theta\cos\phi & \sin\psi\sin\theta \\
-\sin\psi\cos\phi - \cos\psi\cos\theta\sin\phi & -\sin\psi\sin\phi + \cos\psi\cos\theta\cos\phi & \cos\psi\sin\theta \\
\sin\theta\sin\phi & -\sin\theta\cos\phi & \cos\theta
\end{pmatrix}$$

범위: $0 \le \phi < 2\pi$, $0 \le \theta \le \pi$, $0 \le \psi < 2\pi$.

### 각속도 벡터와 오일러 각의 관계

각 회전의 기여를 공간틀 또는 몸체틀 성분으로 표현한다.

$\phi$ 회전: Z축 방향, $\hat e_Z = (0,0,1)_{\rm space}$  
$\theta$ 회전: 절선 방향 $\hat e_{\rm node} = (\cos\phi, \sin\phi, 0)_{\rm space}$  
$\psi$ 회전: z축(몸체), $\hat e_z = (\sin\theta\sin\phi, -\sin\theta\cos\phi, \cos\theta)_{\rm space}$

$$\vec\omega = \dot\phi\hat Z + \dot\theta\hat e_{\rm node} + \dot\psi\hat z$$

**몸체틀 성분**으로 변환하면:

$$\omega_x = \dot\phi\sin\theta\sin\psi + \dot\theta\cos\psi$$
$$\omega_y = \dot\phi\sin\theta\cos\psi - \dot\theta\sin\psi$$
$$\omega_z = \dot\phi\cos\theta + \dot\psi$$

이 관계식이 오일러 방정식(→ 05-rigid-body-dynamics.md)을 적분해 오일러 각을 얻을 때 사용된다.

### 관성텐서 정의 및 유도

회전 운동 에너지:

$$T_{\rm rot} = \frac{1}{2}\int\rho(\vec r)\,|\vec\omega\times\vec r|^2\,dV$$

$|\vec\omega\times\vec r|^2 = \omega^2r^2 - (\vec\omega\cdot\vec r)^2$를 이용:

$$T_{\rm rot} = \frac{1}{2}\sum_{i,j}\omega_i\underbrace{\int\rho(r^2\delta_{ij} - x_ix_j)\,dV}_{I_{ij}}\omega_j = \frac{1}{2}\vec\omega^{\!\top}\mathbf{I}\,\vec\omega$$

**관성텐서**:

$$\boxed{I_{ij} = \int\rho(\vec r)(r^2\delta_{ij} - x_ix_j)\,dV}$$

성분 해석:
- 대각성분 $I_{xx} = \int\rho(y^2+z^2)dV$: $x$축 관성모멘트 (다른 두 좌표의 기여)
- 비대각성분 $I_{xy} = -\int\rho\, xy\,dV$: 관성적(inertia products)

각운동량:

$$\vec L = \mathbf{I}\,\vec\omega$$

**이것이 핵심**: $\vec L$은 $\vec\omega$와 일반적으로 평행하지 않다.

### 주축 대각화

$\mathbf{I}$는 실대칭 행렬이므로 직교 고유벡터와 실 고유값을 가진다.

$$\mathbf{I}\,\hat e_k = I_k\,\hat e_k, \quad k = 1, 2, 3$$

주관성모멘트 $I_1, I_2, I_3$은 항상 0 이상이고, $I_i \le I_j + I_k$ (삼각 부등식). 주축 몸체틀에서:

$$\mathbf{I}_{\rm diag} = \begin{pmatrix}I_1&0&0\\0&I_2&0\\0&0&I_3\end{pmatrix}$$

이때 $T_{\rm rot} = \frac{1}{2}(I_1\omega_1^2 + I_2\omega_2^2 + I_3\omega_3^2)$. $\square$

### 平行 이동 정리(Parallel Axis Theorem)

무게 중심에서 관성텐서 $I_{ij}^{\rm cm}$을 알면, 질량 중심에서 $\vec d$ 떨어진 평행 축에 대한 관성텐서:

$$I_{ij} = I_{ij}^{\rm cm} + M(d^2\delta_{ij} - d_id_j)$$

### 관성 타원체

에너지 일정 조건 $T = \frac{1}{2}\vec\omega^{\!\top}\mathbf{I}\vec\omega = \text{const}$는 $\vec\omega$ 공간에서 **관성 타원체(inertia ellipsoid)**를 정의한다. 주축이 타원체의 축이며, 그 반길이가 $1/\sqrt{I_k}$에 비례한다.

---

## 🧪 실험·관측 증거

- **분자 마이크로파 스펙트럼**: 물(H₂O)의 세 주관성모멘트 $I_A = 1.022$, $I_B = 1.921$, $I_C = 3.143$ (단위 $10^{-47}$ kg·m²)을 마이크로파 분광법으로 측정. 이론 계산(원자 간 거리에서)과 0.1% 이내로 일치.
- **찬들러 요동**: 지구 자전축이 지구 표면에 대해 ~435일 주기로 흔들린다. 순수 오일러 방정식 예측 주기(약 305일)와 차이는 지구의 탄성 때문이다.
- **탐사선 텀블링**: 소행성 탐사선 방류(Hayabusa2) 귀환 캡슐 낙하 영상에서 회전 운동이 이론적 자유 팽이 운동과 정확히 일치하는 것이 관측됐다.
- **짐벌 잠금 사고**: 아폴로 11호에서 오일러 각 $\theta \to 0$에서 짐벌 잠금이 발생할 뻔한 사고가 있었다. 실제 우주선 자세 제어에서 이를 피하는 방법(사원수, 짐벌 추가)이 필요함을 보여준다.

---

## 🔬 경계

| 상황 | 강체 가정의 한계 |
|---|---|
| 빠른 회전 | 원심력으로 변형 → 관성텐서 변화 |
| 진동하는 물체 | 강체 내부 자유도 활성화 |
| 유체 내부를 가진 물체 | 로켓, 행성의 액체 핵 → 슬로싱(sloshing) |
| 고속 충격 | 탄성파, 소성 변형 |
| 상대론적 회전 | 렌스-티링(Lense-Thirring) 효과 |

---

## 🧬 횡단 원리

- **군론**: $SO(3)$은 3차원 회전군이다. 오일러 각은 이 군의 좌표다. 리 대수 $\mathfrak{so}(3) \cong \mathfrak{su}(2)$는 각운동량 교환자 관계와 동일하다(→ L0 symmetry, → L4).
- **텐서 대수**: 관성텐서는 랭크-2 대칭 텐서다. 주축 대각화는 텐서를 "자연 기저"에서 보는 것이다. 같은 구조가 응력 텐서, 유전율 텐서, 확산 텐서에도 나타난다(→ L3).
- **사원수와 컴퓨터**: 해밀턴의 사원수 $q = q_0 + q_1\mathbf{i} + q_2\mathbf{j} + q_3\mathbf{k}$는 $SO(3)$의 이중 피복 $SU(2)$를 이용해 짐벌 잠금 없이 회전을 표현한다. 현대 게임 물리 엔진의 표준이다.
- **분광학 선택 규칙**: 대칭 팽이($I_1 = I_2 \neq I_3$)의 회전 스펙트럼은 $J$와 $K$ 두 양자수로 기술된다. 비대칭 팽이는 완전히 수치적으로만 풀 수 있다(→ L4).

---

## 🪜 창발

관성텐서의 대각화에서 창발하는 것들:

1. **주축의 물리적 실재**: 수학적 고유값 문제의 해가 물리적으로 특별한 "자연 회전축"을 드러낸다. 회전 불안정성의 중간 주축이 이것이다(→ 05-rigid-body-dynamics.md).

2. **분자의 기하학적 분류**: 세 주관성모멘트가 같으면 구형 팽이(구, 정사면체), 둘이 같으면 대칭 팽이(원통, 피라미드), 모두 다르면 비대칭 팽이. 이 분류가 스펙트럼 구조를 결정한다.

3. **거시적 안정성**: 주축 방향의 회전은 안정하거나 불안정한 고유 방향이 된다. 미시적 질량 분포가 거시적 동역학 안정성을 결정한다.

---

## 📐 예측·반증

1. **주관성모멘트 측정**: 균일한 구의 $I = 2MR^2/5$, 얇은 원판의 $I_z = MR^2/2$. 이것을 실험실에서 비틀림 진자로 측정해 이론과 비교 가능.
2. **평행 이동 정리**: 축을 평행 이동하면 $I = I_{\rm cm} + Md^2$. 이것을 여러 $d$ 값에서 확인하면 $I$ vs $d^2$이 선형이어야 한다.
3. **관성 타원체**: 관성 타원체의 주축이 물체의 기하학적 대칭축과 일치해야 한다. 고대칭 물체(정육면체, 구)에서는 모든 대칭축이 주축이다.

---

## 🤔 다음 질문

- 주축 방향의 회전이 안정한지 불안정한지는 어떻게 결정하는가? → 05-rigid-body-dynamics.md (중간 주축 정리).
- 사원수로 오일러 방정식을 어떻게 표현하며, 짐벌 잠금을 어떻게 피하는가?
- 비강체(탄성체)의 회전 운동에서 관성텐서가 어떻게 시간에 따라 변화하는가?
- 양자역학에서 관성텐서 고유값이 회전 스펙트럼을 어떻게 결정하는가?(→ L4)

---

```
원리 요약
─────────
• 오일러 각 (φ,θ,ψ)은 강체의 방향을 기술하는 3자유도 좌표다.
• 각속도 ω⃗ = φ̇ ẑ + θ̇ ê_node + ψ̇ ê_z 이며, 몸체틀 성분이 오일러 방정식에 쓰인다.
• 관성텐서 I_{ij} = ∫ρ(r²δ_{ij} − x_ix_j)dV 는 회전 운동 에너지와 각운동량을 연결한다.
• 실대칭 행렬 I의 대각화로 주축과 주관성모멘트 I₁, I₂, I₃ 를 얻는다.

경계 요약
─────────
• 변형, 유체 내부, 상대론 등 비강체 효과가 있을 때 관성텐서가 시간에 따라 변한다.

창발 요약
─────────
• 미시적 질량 분포가 주축이라는 거시적 구조를 낳고, 이것이 회전 안정성과 스펙트럼을 결정한다.
```

---

---

```
🧩 Principle — 강체의 방향은 오일러 각 $(\phi,\theta,\psi)$로 기술되고, 각속도 $\vec{\omega} = \dot{\phi}\hat{Z} + \dot{\theta}\hat{e}_{\rm node} + \dot{\psi}\hat{z}$는 몸체틀에서 관성텐서 $I_{ij} = \int\rho(r^2\delta_{ij}-x_ix_j)\,dV$를 통해 각운동량 $\vec{L} = \mathbf{I}\vec{\omega}$를 결정한다.
🔬 Boundary  — 빠른 회전에 의한 탄성 변형, 유체 내부(슬로싱), 상대론적 회전(렌스-티링 효과) 등에서 관성텐서가 시간 의존적으로 변해 강체 가정이 무너진다.
🪜 Emergence — 미시적 질량 분포에서 주축이라는 거시적 구조가 창발하고, 주관성모멘트 분류가 분자 회전 스펙트럼과 회전 안정성을 결정한다(→ 05-rigid-body-dynamics.md, → L4 분광학).
```

---

## 📝 연습문제

**문제 1 (기초)** 변의 길이 $a, b, c$인 직육면체(질량 $M$, 균일한 밀도)의 중심에 대한 관성텐서를 계산하고 주관성모멘트를 구하라.

<details>
<summary>해설</summary>

좌표 원점을 직육면체의 중심에, 축을 모서리 방향으로 잡는다. $\rho = M/(abc)$.

$$I_{xx} = \int_{-a/2}^{a/2}\int_{-b/2}^{b/2}\int_{-c/2}^{c/2}\rho(y^2+z^2)dx\,dy\,dz$$

$x$ 적분: $a$, $y$ 적분: $b^3/12$, $z$ 적분: $c$. 따라서:

$$I_{xx} = \rho \cdot a \cdot \frac{b^3}{12} \cdot c + \rho \cdot a \cdot b \cdot \frac{c^3}{12} = \frac{M}{12}(b^2+c^2)$$

마찬가지로 $I_{yy} = M(a^2+c^2)/12$, $I_{zz} = M(a^2+b^2)/12$.

비대각성분: $I_{xy} = -\rho\int xy\,dV = 0$ (홀함수 적분).

따라서 좌표축이 이미 주축이고, 주관성모멘트는 $I_1 = M(b^2+c^2)/12$, $I_2 = M(a^2+c^2)/12$, $I_3 = M(a^2+b^2)/12$. 정육면체($a=b=c$)에서는 세 값이 같다 $= Ma^2/6$.

</details>

---

**문제 2 (심화)** 관성텐서의 비대각성분이 영이 아닌 예를 구성하라: 균일한 밀도의 얇은 직사각형 판(변 $2a \times 2b$)이 xy 평면에 있되, x축과 30° 기울어진 경우. 이 판의 원점(한 꼭짓점)에 대한 관성텐서를 구하고, 주관성모멘트를 구하라.

<details>
<summary>해설</summary>

판이 기울어져 있으면 비대각성분이 생긴다. 먼저 판의 고유축(판에 수직인 축, 판의 면에 평행한 두 대칭축)에서 관성텐서를 구한 다음, 회전 변환으로 원하는 좌표계로 변환한다.

고유축계에서 판(두께 무시, $M = \rho\cdot 2a\cdot 2b\cdot t$, $t\to 0$):
$I_1' = M b^2/3$ (단변 축), $I_2' = M a^2/3$ (장변 축), $I_3' = M(a^2+b^2)/3$ (판에 수직).

변환 행렬(x축 30° 회전): $R = \begin{pmatrix}\cos 30° & -\sin 30° \\ \sin 30° & \cos 30°\end{pmatrix}$.

$\mathbf{I}_{\rm lab} = R^{\!\top}\mathbf{I'}_{\rm diag}R$로 구하면 비대각성분이 생긴다.
$I_{xy} = (I_1'-I_2')\sin 30°\cos 30° = \frac{\sqrt{3}}{4}M(b^2-a^2)$.

주관성모멘트는 $\mathbf{I}_{\rm lab}$ 고유값으로 $I_{1,2} = \frac{M}{2}\left[\frac{a^2+b^2}{3} \pm \frac{(a^2-b^2)}{3}\right]$으로 회전각에 무관하게 고유값이 복원됨을 확인할 수 있다(텐서는 기저에 무관한 고유값을 가짐).

</details>

---

**문제 3 (논문 비평)** 사원수(quaternion)는 $SO(3)$의 이중 피복 $SU(2)$를 이용해 회전을 표현한다. 오일러 각이 가진 "짐벌 잠금" 문제를 사원수가 어떻게 해결하는지 설명하고, 현대 항법 시스템(INS)과 게임 물리에서 사원수가 표준이 된 이유를 논하라. 아울러, 사원수가 수학적으로 더 우아하지만 실제 각도 해석이 어렵다는 단점을 어떻게 실용적으로 처리하는지 서술하라.

<details>
<summary>해설</summary>

짐벌 잠금 문제: 오일러 각의 $\theta = 0$ 특이점에서 $\phi$와 $\psi$가 동일한 물리적 효과를 가져 한 자유도가 잠긴다. 이는 $SO(3)$을 3개의 숫자로 매끄럽게 매핑할 수 없다는 위상수학적 사실(하이어 호모토피군 $\pi_1(SO(3)) = \mathbb{Z}_2$)에서 비롯된다.

사원수 해결: 단위 사원수 $q = \cos(\alpha/2) + \sin(\alpha/2)(n_x\mathbf{i}+n_y\mathbf{j}+n_z\mathbf{k})$은 $\hat n$ 축 주위 $\alpha$ 회전을 표현하며, $S^3$ 위를 덮는다. $S^3$은 매끄럽고 특이점이 없다. 곱셈이 회전 합성에 대응하며 수치적으로 안정하다.

실용적 처리: (1) INS에서는 사원수로 통합하고 디스플레이할 때만 오일러 각으로 변환. (2) 게임 엔진(Unity, Unreal)은 내부적으로 사원수를 사용하지만 사용자 인터페이스는 오일러 각으로 노출. (3) 사원수 보간(SLERP: Spherical Linear Interpolation)이 오일러 각 보간보다 자연스러운 회전 경로를 만든다. (4) 수치 통합 후 $|q|=1$ 정규화를 주기적으로 수행해 드리프트를 방지한다.

단점: 물리적 각도 의미가 직관적이지 않다. 기호 비일관성(짐벌 각 부호 등) 문제. 해법: Tait-Bryan 각(항공 관습: roll-pitch-yaw)으로 변환 함수를 라이브러리화.

</details>

---

## 🧮 수치 실험

### 실험 1 — 관성텐서 수치 계산 및 주축 시각화

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

def inertia_tensor_discrete(positions, masses):
    """이산 질점들의 관성텐서 계산"""
    I = np.zeros((3,3))
    for r, m in zip(positions, masses):
        I += m * (np.dot(r,r)*np.eye(3) - np.outer(r,r))
    return I

# 예시: 균일한 직육면체 분포
a, b, c = 2.0, 1.0, 0.5
N = 20  # 각 방향 격자 수
M = 1.0
m_per_point = M / N**3

pos = []
for i in np.linspace(-a/2, a/2, N):
    for j in np.linspace(-b/2, b/2, N):
        for k in np.linspace(-c/2, c/2, N):
            pos.append([i, j, k])
pos = np.array(pos)
masses = np.full(len(pos), m_per_point)

I = inertia_tensor_discrete(pos, masses)
print("관성텐서:\n", np.round(I, 4))

# 이론값
I_theory = np.diag([M*(b**2+c**2)/12, M*(a**2+c**2)/12, M*(a**2+b**2)/12])
print("이론값:\n", np.round(I_theory, 4))

# 주축 대각화
eigvals, eigvecs = np.linalg.eigh(I)
print(f"\n주관성모멘트: {eigvals}")
print(f"이론: {np.diag(I_theory)}")

# 시각화
fig = plt.figure(figsize=(12, 5))

ax1 = fig.add_subplot(121, projection='3d')
# 직육면체 질점들 (서브샘플링)
idx = np.random.choice(len(pos), 500, replace=False)
ax1.scatter(pos[idx,0], pos[idx,1], pos[idx,2], s=1, alpha=0.3, c='C0')
# 주축 표시
origin = np.zeros(3)
colors = ['red', 'green', 'blue']
labels = [f'$I_1$={eigvals[0]:.3f}', f'$I_2$={eigvals[1]:.3f}', f'$I_3$={eigvals[2]:.3f}']
scale = [0.8/np.sqrt(v) for v in eigvals]
for k in range(3):
    ax1.quiver(*origin, *eigvecs[:,k]*scale[k],
               color=colors[k], lw=2, label=labels[k])
ax1.set_title('직육면체 주축')
ax1.legend(fontsize=8)

# 관성 타원체
ax2 = fig.add_subplot(122, projection='3d')
u = np.linspace(0, 2*np.pi, 50)
v = np.linspace(0, np.pi, 30)
# 주관성모멘트로 반길이 결정 (1/sqrt(I))
r = 1/np.sqrt(eigvals)
x_e = r[0]*np.outer(np.cos(u), np.sin(v))
y_e = r[1]*np.outer(np.sin(u), np.sin(v))
z_e = r[2]*np.outer(np.ones_like(u), np.cos(v))
ax2.plot_surface(x_e, y_e, z_e, alpha=0.3, color='C2')
ax2.set_title('관성 타원체')

plt.tight_layout()
plt.savefig('inertia_tensor_principal_axes.png', dpi=150)
plt.show()
```

### 실험 2 — 오일러 각에서 각속도 벡터 계산

```python
import numpy as np
import matplotlib.pyplot as plt

def euler_to_omega_body(phi, theta, psi, dphi, dtheta, dpsi):
    """오일러 각과 그 시간 미분에서 몸체틀 각속도 계산"""
    wx = dphi*np.sin(theta)*np.sin(psi) + dtheta*np.cos(psi)
    wy = dphi*np.sin(theta)*np.cos(psi) - dtheta*np.sin(psi)
    wz = dphi*np.cos(theta) + dpsi
    return np.array([wx, wy, wz])

# 오일러 각이 시간에 따라 변할 때 각속도 추적
t = np.linspace(0, 4*np.pi, 1000)
phi   = 2*t
theta = np.pi/3 + 0.3*np.sin(t)
psi   = t/2

# 수치 미분
dt_arr = t[1]-t[0]
dphi   = np.gradient(phi,   dt_arr)
dtheta = np.gradient(theta, dt_arr)
dpsi   = np.gradient(psi,   dt_arr)

omega_body = np.array([
    euler_to_omega_body(phi[i], theta[i], psi[i],
                        dphi[i], dtheta[i], dpsi[i])
    for i in range(len(t))
])

fig, axes = plt.subplots(2, 2, figsize=(12, 8))
for k, (comp, label) in enumerate(zip(omega_body.T, ['$\\omega_x$','$\\omega_y$','$\\omega_z$'])):
    ax = axes[k//2][k%2]
    ax.plot(t, comp, label=label)
    ax.set_xlabel('시간')
    ax.set_ylabel(label)
    ax.set_title(f'몸체틀 각속도 {label}')

axes[1][1].plot(t, np.linalg.norm(omega_body, axis=1), color='C3')
axes[1][1].set_xlabel('시간')
axes[1][1].set_ylabel('$|\\vec\\omega|$')
axes[1][1].set_title('각속도 크기')

plt.tight_layout()
plt.savefig('euler_angles_angular_velocity.png', dpi=150)
plt.show()
```

### 실험 3 — 사원수 vs 오일러 각 짐벌 잠금 시연

```python
import numpy as np
import matplotlib.pyplot as plt

def euler_to_R(phi, theta, psi):
    """Z-X-Z 오일러 각 → 회전 행렬"""
    Rz_phi = np.array([[np.cos(phi),-np.sin(phi),0],
                       [np.sin(phi), np.cos(phi),0],[0,0,1]])
    Rx_theta = np.array([[1,0,0],
                         [0,np.cos(theta),-np.sin(theta)],
                         [0,np.sin(theta), np.cos(theta)]])
    Rz_psi = np.array([[np.cos(psi),-np.sin(psi),0],
                       [np.sin(psi), np.cos(psi),0],[0,0,1]])
    return Rz_psi @ Rx_theta @ Rz_phi

# 짐벌 잠금 시연: theta→0 근방
theta_vals = np.linspace(0.01, np.pi, 200)
# phi=1, psi=0 고정, theta 변화
phi_fixed, psi_fixed = 1.0, 0.0

# 같은 최종 방향을 다른 phi, psi로 표현
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

v_test = np.array([1.0, 0.0, 0.0])  # 테스트 벡터
v_rotated = []
for theta in theta_vals:
    R = euler_to_R(phi_fixed, theta, psi_fixed)
    v_rotated.append(R @ v_test)
v_rotated = np.array(v_rotated)

for k, label in enumerate(['x','y','z']):
    axes[0].plot(theta_vals, v_rotated[:,k], label=f'$v_{label}$')
axes[0].axvline(0, color='red', ls='--', label='$\\theta=0$ (짐벌 잠금)')
axes[0].set_xlabel('$\\theta$ (rad)')
axes[0].set_ylabel('회전된 벡터 성분')
axes[0].set_title('오일러 각: $\\theta\\to 0$ 근방 거동')
axes[0].legend()

# 자코비안 행렬식: theta→0 근방에서 발산
# 오일러 각 → 각속도 변환 행렬의 det
dets = []
for theta in theta_vals:
    # W 행렬 (오일러 각 미분 → 각속도 몸체틀)
    s, c = np.sin(theta), np.cos(theta)
    # 행렬 det ∝ sin(theta)
    dets.append(abs(s) if abs(s) > 1e-10 else 1e-10)

axes[1].semilogy(theta_vals, dets, color='C1')
axes[1].axvline(0, color='red', ls='--')
axes[1].set_xlabel('$\\theta$ (rad)')
axes[1].set_ylabel('$|\\sin\\theta|$ (변환 행렬 행렬식 비례)')
axes[1].set_title('짐벌 잠금: $\\theta=0$에서 행렬식 → 0')

plt.tight_layout()
plt.savefig('gimbal_lock_demo.png', dpi=150)
plt.show()
print("결론: θ=0 근방에서 오일러 각 변환이 특이해짐 (짐벌 잠금)")
```

---

<div align="center">

[◀ 이전: 케플러와 룽게–렌츠](./03-kepler-runge-lenz.md) · [🏠 README](../README.md) · [다음: 강체 동역학 ▶](./05-rigid-body-dynamics.md)

</div>
