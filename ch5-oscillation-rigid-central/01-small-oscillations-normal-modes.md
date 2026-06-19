# 01. 작은 진동과 정규모드

*평형점 근방의 2차 전개가 어떻게 복잡한 다자유도 계를 독립 진동자의 합창으로 분해하는가.*

---

## 🎯 핵심 질문

계가 안정 평형 $q_i^{(0)}$ 근방에서 미소 변위 $\eta_i = q_i - q_i^{(0)}$를 겪을 때, 운동은 어떤 구조를 갖는가? 특히 **정규모드(normal mode)**란 무엇이며, 왜 임의의 운동은 그 선형 결합으로 표현되는가?

이 질문은 단순히 "작으니까 선형화한다"는 근사에 머물지 않는다. 그 배후에는 일반화 고유값 문제라는 대수 구조와, 에너지 이차형식(quadratic form)의 동시 대각화라는 기하학적 사실이 있다.

---

## 🌍 어디서 나타나나

- **분자 진동**: 물 분자 H₂O의 3N−6 = 3개 진동 모드(대칭 신축, 비대칭 신축, 굽힘)는 정규모드 분석의 직접 결과다. IR·Raman 스펙트럼이 이 진동수를 측정한다.
- **결정 격자**: 포논(phonon)은 고체 격자의 정규모드다(→ L3 통계역학 심화). 디바이 모델이 열용량을 설명하는 것도 여기서 시작한다.
- **구조 공학**: 건물·교량의 고유진동수를 계산해 공진에 의한 붕괴를 방지한다. 타코마 다리 붕괴(1940)는 외부 가진이 정규모드 진동수와 일치했을 때의 참사다.
- **전기 회로**: 결합된 LC 회로망은 동일한 수학 구조 — 질량 행렬 $T$ 대신 인덕턴스 행렬, 강성 행렬 $V$ 대신 커패시턴스 역행렬 — 를 갖는다(→ oscillations-waves).
- **양자역학**: 조화 포텐셜 근방의 양자화는 정규모드마다 독립적인 양자 조화진동자를 낳는다. 이것이 장 양자화(QFT)의 출발점이다(→ L4).

---

## 🔍 직관의 함정

**함정 1 — "작으니까 선형이다"의 과잉 믿음.** 평형점이 *안정* 평형임을 먼저 확인해야 한다. 불안정 평형(예: 뒤집힌 진자의 꼭대기)에서는 $V$ 행렬이 음의 고유값을 가져 진동이 아니라 지수 발산이 나온다.

**함정 2 — 정규모드 = 각 입자의 운동.** 정규모드는 *전체 계*의 집단 운동 패턴이다. 이중 용수철에서 "두 질량이 같은 위상으로 움직이는 모드"는 어느 한 입자만의 성질이 아니다.

**함정 3 — 정규좌표는 물리적 좌표다.** 정규좌표 $Q_k$는 수학적 편의를 위한 변수 변환이지, 직접 측정 가능한 물리량이 아닐 수 있다. 단, 에너지는 $E = \sum_k \frac12(\dot Q_k^2 + \omega_k^2 Q_k^2)$로 깔끔하게 분리된다.

**함정 4 — 축퇴(degenerate)가 없으면 모드는 유일하다.** 축퇴가 있을 때(두 고유값이 같을 때)는 해당 부분공간 안에서 고유벡터 선택이 자유롭다. 이때 대칭성이 올바른 기저를 골라주는 물리적 원리가 된다(→ L0 symmetry).

---

## ⚙️ 제1원리 유도

### 2차 전개

라그랑지안 $L = T - V$에서, 안정 평형 $q_i^{(0)}$ 근방에서 $\eta_i = q_i - q_i^{(0)}$로 전개한다.

운동에너지는 $\dot q$의 이차식이므로:

$$T = \frac{1}{2} \sum_{i,j} T_{ij}(q)\,\dot q_i \dot q_j \approx \frac{1}{2} \sum_{i,j} T_{ij}^{(0)}\,\dot\eta_i \dot\eta_j = \frac{1}{2}\,\dot{\boldsymbol\eta}^{\!\top} \mathbf{T}\,\dot{\boldsymbol\eta}$$

여기서 $\mathbf{T}$는 평형점에서 계산한 **질량 행렬(mass matrix)**로, 양정치(positive-definite)이다.

퍼텐셜에너지는 평형 조건 $\partial V/\partial q_i\big|_0 = 0$으로 인해 1차항이 없어:

$$V \approx V_0 + \frac{1}{2}\sum_{i,j}\frac{\partial^2 V}{\partial q_i \partial q_j}\bigg|_0 \eta_i\eta_j = V_0 + \frac{1}{2}\,\boldsymbol\eta^{\!\top}\mathbf{V}\,\boldsymbol\eta$$

$V_0$는 상수이므로 버리면, 근사 라그랑지안은:

$$\boxed{L \approx \frac{1}{2}\,\dot{\boldsymbol\eta}^{\!\top}\mathbf{T}\,\dot{\boldsymbol\eta} - \frac{1}{2}\,\boldsymbol\eta^{\!\top}\mathbf{V}\,\boldsymbol\eta}$$

### 오일러–라그랑주 방정식

$$\mathbf{T}\,\ddot{\boldsymbol\eta} + \mathbf{V}\,\boldsymbol\eta = \mathbf{0}$$

이것은 $n$개 연립 2계 ODE다. 조화 해 $\boldsymbol\eta = \mathbf{a}\,e^{i\omega t}$를 대입하면:

$$\mathbf{V}\,\mathbf{a} = \omega^2\,\mathbf{T}\,\mathbf{a} \tag{1}$$

이것이 **일반화 고유값 문제(generalized eigenvalue problem)**다.

### 일반화 고유값 문제의 해

$\mathbf{T}$는 양정치이므로 $\mathbf{T} = \mathbf{L}\mathbf{L}^\top$ (촐레스키 분해). $\tilde{\mathbf{a}} = \mathbf{L}^\top \mathbf{a}$로 치환하면 (1)은 표준 고유값 문제

$$\underbrace{(\mathbf{L}^{-1}\mathbf{V}\mathbf{L}^{-\top})}_{\tilde{\mathbf{V}}}\,\tilde{\mathbf{a}} = \omega^2\,\tilde{\mathbf{a}}$$

가 된다. $\tilde{\mathbf{V}}$는 실대칭 행렬이므로 고유값은 모두 실수이고, 고유벡터는 직교 기저를 이룬다. 안정 평형에서는 $\mathbf{V}$도 양정치이므로 $\omega^2 > 0$, 즉 모든 진동수가 실수다. $\square$

### 정규모드와 정규좌표

$k$번째 고유값·고유벡터 쌍 $(\omega_k^2, \mathbf{a}^{(k)})$로부터 **정규모드**는 $\boldsymbol\eta^{(k)}(t) = \mathbf{a}^{(k)}\cos(\omega_k t + \phi_k)$.

일반 해는 중첩:

$$\boldsymbol\eta(t) = \sum_{k=1}^n c_k\,\mathbf{a}^{(k)}\cos(\omega_k t + \phi_k)$$

정규좌표 $Q_k$를 $\boldsymbol\eta = \sum_k Q_k\,\mathbf{a}^{(k)}$로 정의하면, $\mathbf{T}$-직교성 $(\mathbf{a}^{(j)})^\top \mathbf{T}\,\mathbf{a}^{(k)} = \delta_{jk}$(정규화 후)에 의해:

$$L = \frac{1}{2}\sum_k\bigl(\dot Q_k^2 - \omega_k^2 Q_k^2\bigr)$$

즉, 라그랑지안이 $n$개 독립 조화진동자로 **완전히 분리**된다. $\square$

### 예시: 이중 용수철(연성 진동)

동일 질량 $m$, 두 용수철 상수 $k$(바깥)와 $\kappa$(연결):

$$\mathbf{T} = m\begin{pmatrix}1&0\\0&1\end{pmatrix},\quad \mathbf{V} = \begin{pmatrix}k+\kappa & -\kappa \\ -\kappa & k+\kappa\end{pmatrix}$$

고유값 방정식 $\det(\mathbf{V}-\omega^2\mathbf{T})=0$:

$$\omega_-^2 = k/m \quad(\text{동위상 모드}),\qquad \omega_+^2 = (k+2\kappa)/m \quad(\text{역위상 모드})$$

동위상 모드에서 연결 용수철은 늘어나지 않으므로 $\kappa$에 무관하다는 것이 물리적으로 명확하다.

---

## 🧪 실험·관측 증거

- **분자 분광학**: HCN 선형 분자의 3개 정규모드(대칭 신축 2094 cm⁻¹, 굽힘 712 cm⁻¹, 비대칭 신축 3312 cm⁻¹)는 이론 예측과 0.1% 이내로 일치한다.
- **MEMs 공진기**: 마이크로 전자기계 시스템에서 nm 스케일 진동의 정규모드를 광학적으로 측정하며, 품질 인자 $Q > 10^6$도 달성된다.
- **지진파**: 지구 자유 진동(0S2 모드 약 54분 주기)는 큰 지진 후 VLBI로 측정되며, 내부 구조 역산에 사용된다.

---

## 🔬 경계

| 조건 | 한계 |
|---|---|
| 변위가 클 때 | 3차 이상 항이 중요해져 비선형 효과(카오스, 솔리톤) 등장 |
| 감쇠가 있을 때 | 정규모드는 복소 진동수를 가짐; 모드 결합이 발생 |
| 열잡음 | $k_BT \sim \hbar\omega$ 이상에서 양자 효과 |
| 연속 매질 | 모드 수가 무한; 적분 스펙트럼(→ oscillations-waves) |

---

## 🧬 횡단 원리

- **선형 대수**: 이차형식의 동시 대각화는 선형 ODE의 핵심 기법이며, 주성분 분석(PCA)과 동일한 수학 구조다.
- **양자역학**: 에너지 고유상태 = 양자 정규모드. 기저 변환으로 해밀토니안을 대각화하는 것이 그대로 대응된다(→ L4).
- **열역학**: 에너지 등분배 정리는 각 정규모드가 $k_BT/2$의 에너지를 갖는다고 말한다. 포논 열용량이 그 귀결이다(→ L3).
- **신호처리**: 정규좌표 변환 ↔ 푸리에 변환. 시간 불변 계에서는 정규모드가 sin/cos이 된다(→ oscillations-waves).

---

## 🪜 창발

작은 진동 분석은 개별 원자의 복잡한 상호작용에서 **집단적 진동 패턴**을 추출한다. 이 창발적 모드는:

1. **포논 → 열전도**: 고체의 열을 나르는 것은 원자가 아니라 정규모드(포논)다.
2. **안정성 예측**: 고유값의 부호가 평형의 성격(안정/불안정/중립)을 결정한다. 미시 구조를 몰라도 거시 안정성을 예측할 수 있다.
3. **스펙트럼 지문**: 분자의 정규모드 진동수 집합이 "분자 지문"이 되어 원격 화학 분석에 쓰인다.

---

## 📐 예측·반증

1. **진동수 이동**: 동위원소 치환 시 $\omega \propto m^{-1/2}$이므로 $^{12}$C→$^{13}$C 치환은 C-H 신축 모드를 약 2% 낮춘다. 분광학으로 검증 가능.
2. **모드 수**: $N$자유도 계는 정확히 $N$개의 정규모드를 가져야 한다. 이 수를 실험적으로 세어 모델 자유도를 확인할 수 있다.
3. **공진 증폭**: 외부 구동 진동수 $\Omega \to \omega_k$이면 $k$번째 모드만 선택적으로 증폭된다. 다른 모드의 진폭은 작게 유지된다.

---

## 🤔 다음 질문

- 비선형 항($\eta^3$)이 있을 때 정규모드 사이에 에너지 교환이 일어나는가? → 페르미–파스타–울람–칙 문제.
- 감쇠가 추가되면 정규모드가 어떻게 변형되는가? 비정규(non-normal) 모드는 무엇인가?
- 무한 자유도(연속체)로 가면? → 파동 방정식, 분산 관계(→ oscillations-waves).
- 정규모드 기저 변환과 양자역학의 유니타리 변환은 어떻게 대응하는가?(→ L4)

---

```
원리 요약
─────────
• 안정 평형 근방의 라그랑지안은 이차형식 L ≈ ½η̇ᵀTη̇ − ½ηᵀVη로 근사된다.
• 조화 해를 대입하면 일반화 고유값 문제 Va = ω²Ta가 나온다.
• T의 양정치성이 ω²의 실수성을, V의 양정치성이 ω²의 양수성(진동)을 보장한다.

경계 요약
─────────
• 변위가 작을 때(|η| ≪ 평형 곡률 척도)에서만 유효하다.
• 감쇠·비선형성이 있으면 정규모드는 근사적 개념으로 격하된다.

창발 요약
─────────
• 미시 상호작용(스프링 상수)에서 거시적 집단 진동 패턴(정규모드)이 창발한다.
• 이 패턴은 포논, 분자 스펙트럼, 구조 공진 등 다양한 층위의 현상으로 이어진다.
```

---

---

```
🧩 Principle — 안정 평형 근방의 라그랑지안을 이차형식으로 전개하면, 일반화 고유값 문제 $\mathbf{V}\mathbf{a} = \omega^2\mathbf{T}\mathbf{a}$가 계를 $n$개 독립 조화진동자로 완전히 분해한다.
🔬 Boundary  — 변위가 커서 3차 이상 비선형 항이 중요해지거나 감쇠가 도입되면 정규모드는 결합되고 고유진동수는 복소수가 된다.
🪜 Emergence — 정규모드는 포논(결정 열용량), 분자 IR/Raman 지문, 파동 분산 관계로 창발한다(→ oscillations-waves, → L3 통계역학).
```

---

## 📝 연습문제

**문제 1 (기초)** 세 질량 $m$이 두 용수철 $k$로 연결된 일렬 계(양끝 고정)의 정규모드 진동수와 모드 형태를 구하라.

<details>
<summary>해설</summary>

$\mathbf{T} = m\,\mathbf{I}_3$, $\mathbf{V} = k\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}$. 고유값 방정식 $\det(\mathbf{V}-\lambda\mathbf{I})=0$을 풀면 $\lambda_j = 2k\bigl(1-\cos\frac{j\pi}{4}\bigr)$, $j=1,2,3$. 즉 $\omega_j = 2\sqrt{k/m}\sin\frac{j\pi}{8}$. 모드 벡터는 $a_i^{(j)} \propto \sin\frac{ij\pi}{4}$로 이산 사인 변환을 이룬다. 이것은 $N$개 일렬 계의 일반 결과 $\omega_j = 2\sqrt{k/m}\sin\frac{j\pi}{2(N+1)}$의 $N=3$ 경우다.

</details>

---

**문제 2 (심화)** 질량이 다른 두 진자($m_1 \neq m_2$, 길이 $l$)를 약한 용수철 $\kappa$로 연결했다. $\kappa \ll m_i g/l$일 때 고유진동수를 1차까지 구하고, "맥놀이(beating)" 현상이 나타나는 조건을 분석하라.

<details>
<summary>해설</summary>

$T_{11}=m_1l^2$, $T_{22}=m_2l^2$, $T_{12}=0$. $V_{11}=m_1gl+\kappa l^2$, $V_{22}=m_2gl+\kappa l^2$, $V_{12}=-\kappa l^2$. 섭동론($\kappa$를 작은 매개변수로)을 쓰면 $\omega_\pm^2 \approx \bar\omega^2 \pm \sqrt{\delta^2 + (\kappa l/\bar\mu)^2}$, 여기서 $\bar\omega^2 = g/l$, $\delta = (m_1-m_2)g/(2\bar\mu l)$. $m_1 = m_2$이면 두 진동수가 $\kappa$에 의해 분리되며, 이때 에너지가 두 진자 사이를 주기 $T_{\rm beat} = 2\pi/(\omega_+ - \omega_-)$로 완전히 교환된다(맥놀이). $m_1 \neq m_2$이면 에너지 교환이 불완전해진다.

</details>

---

**문제 3 (논문 비평)** Fermi, Pasta, Ulam, Tsingou(1955)의 수치 실험은 비선형 격자에서 에너지가 정규모드 사이를 열화(thermalization) 없이 재귀(recurrence)한다는 놀라운 결과를 보였다. 이 결과의 어떤 측면이 당시 열역학적 등분배 기대에 도전했으며, KAM 정리(→ L0 symmetry)가 이를 어떻게 설명하는지 서술하라.

<details>
<summary>해설</summary>

당시 기대: 비선형 상호작용이 에너지를 모든 정규모드에 고르게 분배(등분배)해 열평형을 이룰 것. 실제 결과: 에너지가 초기 여기된 저차 모드로 주기적으로 되돌아옴(FPU 재귀). 도전점: 에르고딕 가설, 볼츠만의 열화 기대와 정면 충돌. KAM 정리적 설명: 비선형 항이 작으면 적분가능한 계의 불변 토러스가 대부분 생존한다. 따라서 위상 궤적이 에너지 면 전체를 채우지 못하고 KAM 토러스에 갇혀 재귀가 일어난다. 비선형성이 충분히 강해지면(KAM 임계값 초과) 카오스와 열화가 비로소 나타난다. 이 발견은 비선형 동역학·카오스 이론·솔리톤 물리학의 출발점이 됐다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 이중 용수철의 정규모드 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

# 파라미터
m = 1.0
k = 1.0
kappa = 0.3
dt = 0.01
t_end = 60.0

# 행렬 설정
T_mat = m * np.eye(2)
V_mat = np.array([[k + kappa, -kappa],
                  [-kappa,    k + kappa]])

# 일반화 고유값 문제 → 표준 고유값
import scipy.linalg as la
eigvals, eigvecs = la.eigh(V_mat, T_mat)
omega = np.sqrt(eigvals)
print(f"정규 진동수: ω₋ = {omega[0]:.4f}, ω₊ = {omega[1]:.4f}")
print(f"이론값:      ω₋ = {np.sqrt(k/m):.4f}, ω₊ = {np.sqrt((k+2*kappa)/m):.4f}")

# 수치 시뮬레이션 (Verlet)
t = np.arange(0, t_end, dt)
eta = np.zeros((len(t), 2))
v   = np.zeros((len(t), 2))
# 초기 조건: 질량 1만 변위
eta[0] = [1.0, 0.0]
v[0]   = [0.0, 0.0]

V_inv_T = -la.solve(T_mat, V_mat)
for i in range(len(t) - 1):
    a_i = V_inv_T @ eta[i]
    eta[i+1] = eta[i] + v[i]*dt + 0.5*a_i*dt**2
    a_next = V_inv_T @ eta[i+1]
    v[i+1] = v[i] + 0.5*(a_i + a_next)*dt

# 정규좌표 투영
Q = eta @ eigvecs

fig, axes = plt.subplots(3, 1, figsize=(10, 8))
axes[0].plot(t, eta[:, 0], label='$\\eta_1$')
axes[0].plot(t, eta[:, 1], label='$\\eta_2$', ls='--')
axes[0].set_ylabel('변위')
axes[0].legend(); axes[0].set_title('물리 좌표')

axes[1].plot(t, Q[:, 0], label='$Q_-$ (동위상 모드)', color='C2')
axes[1].set_ylabel('정규좌표')
axes[1].legend(); axes[1].set_title('정규 좌표 — 모드 분리 확인')

axes[2].plot(t, Q[:, 1], label='$Q_+$ (역위상 모드)', color='C3')
axes[2].set_xlabel('시간 (s)')
axes[2].set_ylabel('정규좌표')
axes[2].legend()

plt.tight_layout()
plt.savefig('coupled_oscillator_normal_modes.png', dpi=150)
plt.show()
```

### 실험 2 — 맥놀이(Beating) 현상 관찰

```python
import numpy as np
import matplotlib.pyplot as plt

# 두 진동수가 가까울 때 맥놀이
omega1 = 1.00
omega2 = 1.05
t = np.linspace(0, 200, 10000)

# 동일 진폭 초기 조건: 첫 번째 모드만 여기
x1 = np.cos(omega1 * t) + np.cos(omega2 * t)
x2 = np.cos(omega1 * t) - np.cos(omega2 * t)

T_beat = 2 * np.pi / abs(omega2 - omega1)
print(f"맥놀이 주기 이론값: {T_beat:.2f} s")

fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 6))
ax1.plot(t, x1 / 2, color='C0')
ax1.set_ylabel('$\\eta_1$')
ax1.axvline(T_beat, color='red', ls=':', label=f'맥놀이 주기 = {T_beat:.1f}')
ax1.legend()
ax2.plot(t, x2 / 2, color='C1')
ax2.set_ylabel('$\\eta_2$')
ax2.set_xlabel('시간')
plt.suptitle('정규모드 중첩에 의한 맥놀이')
plt.tight_layout()
plt.savefig('beating_normal_modes.png', dpi=150)
plt.show()
```

### 실험 3 — 고유진동수 스펙트럼 분석

```python
import numpy as np
import matplotlib.pyplot as plt

# N개 질량 일렬 계의 고유진동수
N_list = [3, 5, 10, 20]
k, m = 1.0, 1.0

fig, ax = plt.subplots(figsize=(10, 5))
for N in N_list:
    # 삼대각 행렬
    V = 2 * k * np.eye(N) - k * np.diag(np.ones(N-1), 1) - k * np.diag(np.ones(N-1), -1)
    T = m * np.eye(N)
    import scipy.linalg as la
    eigvals, _ = la.eigh(V, T)
    omega = np.sqrt(eigvals)
    # 이론: ω_j = 2√(k/m) sin(jπ/2(N+1))
    j = np.arange(1, N+1)
    omega_theory = 2 * np.sqrt(k/m) * np.sin(j * np.pi / (2*(N+1)))
    ax.plot(j, omega, 'o', label=f'N={N} (수치)')
    ax.plot(j, omega_theory, '-', alpha=0.4)

ax.set_xlabel('모드 번호 j')
ax.set_ylabel('$\\omega_j / \\sqrt{k/m}$')
ax.set_title('일렬 격자의 분산 관계: 수치 vs 이론')
ax.legend()
plt.tight_layout()
plt.savefig('dispersion_chain.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 리우빌 정리](../ch4-hamiltonian/06-liouville-theorem.md) · [🏠 README](../README.md) · [다음: 중심력 문제 ▶](./02-central-force.md)

</div>
