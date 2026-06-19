# 03. N체 시뮬레이션

*중력의 N체 문제 — 보존량으로 진단하고, 랴푸노프 지수로 카오스를 측정한다.*

---

## 🎯 핵심 질문

$N$개 질점이 상호 중력으로 이루어진 계에서, 심플렉틱 적분기는 총에너지·총선운동량·총각운동량을 얼마나 잘 보존하는가? 그리고 궤도가 카오스인지 규칙적인지를 **최대 랴푸노프 지수(MLE)**로 어떻게 정량화하는가?

---

## 🌍 어디서 나타나나

- **태양계 역학**: 행성 장기 안정성(라플라스-라그랑주 세속 이론, Wisdom-Holman 지도).
- **성단·은하**: 구상성단 $N$체 코드(NBODY6, GADGET), 암흑물질 헤일로 성장.
- **소행성군**: 트로이 소행성, 커크우드 간극 — 혼합 카오스/규칙 궤도 공존.
- **우주론 시뮬레이션**: Millennium Simulation ($N \sim 10^{10}$) — 입자당 힘은 트리-코드(Barnes-Hut).
- **분자동역학**: 쿨롱 포텐셜 $N$체와 구조적으로 동일.

---

## 🔍 직관의 함정

**함정 1.** "3체 문제도 해석적으로 풀 수 있다." — 일반 3체는 비적분가능하다(푸앵카레). 특수 경우(라그랑주 삼각점, 오일러 직선 해)만 존재. → ch6 적분가능성.

**함정 2.** "보존량이 보존되면 궤도가 맞다." — 보존량은 필요 조건이지 충분 조건이 아니다. 두 다른 물리 궤도가 같은 에너지·운동량을 가질 수 있다. 그러나 에너지 드리프트는 물리 위반의 직접 증거다.

**함정 3.** "소프트닝(softening) 파라미터 $\epsilon$은 아무 값이나 써도 된다." — $\epsilon$이 너무 작으면 근접조우 시 수치 에러 폭발, 너무 크면 단거리 물리 손실. 실제 $N$체 코드는 $\epsilon$을 미세하게 조율한다.

**함정 4.** "양수 랴푸노프 지수 = 카오스." — 맞지만, 유한 시간 MLE는 초기 조건에 크게 의존한다. 점근값($t\to\infty$)이 진정한 지수다.

---

## ⚙️ 제1원리 유도

### 중력 $N$체 방정식

$N$개 질점, 질량 $m_i$, 위치 $\mathbf{r}_i$:

$$\ddot{\mathbf{r}}_i = -G\sum_{j\neq i} m_j \frac{\mathbf{r}_i - \mathbf{r}_j}{|\mathbf{r}_i - \mathbf{r}_j|^3}$$

해밀토니안(소프트닝 $\epsilon$ 포함):
$$H = \sum_i \frac{\mathbf{p}_i^2}{2m_i} - G\sum_{i<j} \frac{m_i m_j}{\sqrt{|\mathbf{r}_i - \mathbf{r}_j|^2 + \epsilon^2}}$$

---

### 보존량

**총에너지**: $E = H$ — 외력 없으면 시간 불변.

**총선운동량**: $\mathbf{P} = \sum_i m_i\dot{\mathbf{r}}_i$ — 뉴턴 제3법칙으로 보존.
$$\dot{\mathbf{P}} = \sum_i m_i\ddot{\mathbf{r}}_i = -G\sum_{i\neq j} m_i m_j \frac{\mathbf{r}_i-\mathbf{r}_j}{|\mathbf{r}_{ij}|^3} = 0$$
(쌍마다 상쇄). $\square$

**총각운동량**: $\mathbf{L} = \sum_i m_i(\mathbf{r}_i \times \dot{\mathbf{r}}_i)$ — 중심력이므로 보존.
$$\dot{\mathbf{L}} = \sum_i m_i(\mathbf{r}_i \times \ddot{\mathbf{r}}_i) = -G\sum_{i\neq j} m_i m_j \frac{\mathbf{r}_i \times (\mathbf{r}_i-\mathbf{r}_j)}{|\mathbf{r}_{ij}|^3} = 0$$
($\mathbf{r}_i \times \mathbf{r}_i = 0$이고 쌍마다 상쇄). $\square$

---

### 리프로그 $N$체 적분

힘 계산:
$$\mathbf{F}_i = -\nabla_{\mathbf{r}_i} H = G\sum_{j\neq i} m_i m_j \frac{\mathbf{r}_j - \mathbf{r}_i}{(|\mathbf{r}_{ij}|^2+\epsilon^2)^{3/2}}$$

리프로그 업데이트 ($\mathbf{v}_i = \dot{\mathbf{r}}_i$):
$$\mathbf{v}_i^{n+1/2} = \mathbf{v}_i^n + \frac{h}{2}\frac{\mathbf{F}_i^n}{m_i}$$
$$\mathbf{r}_i^{n+1} = \mathbf{r}_i^n + h\,\mathbf{v}_i^{n+1/2}$$
$$\mathbf{v}_i^{n+1} = \mathbf{v}_i^{n+1/2} + \frac{h}{2}\frac{\mathbf{F}_i^{n+1}}{m_i}$$

심플렉틱 → 에너지 오차 유계. $\square$

---

### 최대 랴푸노프 지수

인접 궤도 분리 $\delta\mathbf{z}(t)$의 진화:
$$\dot{\delta\mathbf{z}} = D\mathbf{F}(\mathbf{z})\,\delta\mathbf{z}$$

MLE:
$$\lambda_{\max} = \lim_{t\to\infty}\frac{1}{t}\ln\frac{|\delta\mathbf{z}(t)|}{|\delta\mathbf{z}(0)|}$$

실제 계산: Benettin 알고리즘 — 주기적으로 편차 벡터를 재정규화하여 수치 발산 방지.

$$\lambda_{\max} \approx \frac{1}{t_f}\sum_{k=1}^{M}\ln\frac{|\delta\mathbf{z}(t_k)|}{|\delta\mathbf{z}(t_{k-1})|}$$

$\lambda_{\max} > 0$: 카오스, $\lambda_{\max} \to 0$: 규칙적(준주기). $\square$

---

### 계층적 3체 안정성

야코비 적분 $C_J = 2\Omega^2(x^2+y^2)/2 + 2(U/\mu) - v^2$(제한된 3체에서)로 힐 안정성 조건 분석. 계층적 3체(태양-행성-위성)에서 야코비 상수가 힐 구(sphere)를 제한하면 이온화(탈출)를 막는다. → L6 안정성 원리.

---

## 🧪 실험·관측 증거

- **Plummer 구상성단**: NBODY6으로 $N=10^4$체 시뮬레이션, 에너지 보존 $\Delta E/E < 10^{-5}$ per 교차 시간.
- **태양-목성-토성**: JPL DE440에서 1 Myr 시뮬레이션, 에너지 드리프트 $\sim 10^{-11}$.
- **커크우드 간극**: 목성과 공명 소행성의 MLE $\sim 10^{-5}$ yr$^{-1}$ (카오스), 비공명 $\lambda \to 0$ (규칙).
- **쌍성 조우**: $N=3$ 근접조우 후 MLE 급상승 관측 → 동역학적 이탈 예측.

---

## 🔬 경계

- **$N \to \infty$ 연속 극한**: Vlasov-포아송 방정식. 개별 입자 궤적 카오스가 분포 함수 규칙성과 공존. → L4 통계역학.
- **근접조우(close encounter)**: 소프트닝 없이는 힘이 발산, 수치 적분 파탄. 실제 별-별 충돌은 특수 처리(KS 정규화, Ahmad-Cohen 계층 적분).
- **일반 상대론 보정**: 강한 중력장(블랙홀 근방)에서 포스트-뉴턴 항 또는 완전 GR 필요.
- **은하 중심 블랙홀**: 단일 massive 입자 처리. 결조력 → 랴푸노프 지수 폭발.

---

## 🧬 횡단 원리

**뇌터 정리** — 공간 평행이동 대칭 → $\mathbf{P}$ 보존, 회전 대칭 → $\mathbf{L}$ 보존. → ch4.

**리우빌 정리** — 심플렉틱 $N$체 적분에서 위상공간 밀도 불변. → ch5.

**카오스·혼돈 확산** — $\lambda_{\max} > 0$이면 정보가 지수적으로 손실 → 통계적 기술 필요. → ch6, → L4.

**스케일 불변성** — 중력은 척도 자유(scale-free). $r \to \lambda r$, $t \to \lambda^{3/2}t$는 방정식 불변(케플러 제3법칙). → L6 스케일링 원리.

---

## 🪜 창발

개별 궤도 카오스에서 집단 통계 법칙이 창발한다: 속도 분산 $\langle v^2 \rangle$은 비리얼 정리($2\langle T\rangle + \langle V\rangle = 0$)를 만족하며, 이것이 성단의 "온도"를 정의한다. $N \to \infty$ 극한에서 카오스 궤도들의 집합이 통계 평형(열역학)으로 창발. → L4.

---

## 📐 예측·반증

1. **에너지 보존**: 리프로그 $N$체에서 $|\Delta E/E| < C h^2$ 예측 (상수 $C$는 계 의존). 스텝 절반 → 오차 $1/4$.
2. **카오스 지수**: 목성-소행성 7:3 공명에서 $\lambda_{\max} \approx 10^{-5}$ yr$^{-1}$ (관측과 일치).
3. **각운동량 보존**: 소프트닝 구에서 대칭이 보존되면 $|\Delta L/L| \lesssim 10^{-12}$ (부동소수점 정밀도 한계).

---

## 🤔 다음 질문

- 해밀턴 역학의 포아송 괄호 구조가 양자 역학의 교환자와 어떻게 연결되는가? → 04 고전 → 양자 다리.
- 심플렉틱 구조는 양자화 과정에서도 살아남는가? → L3, → 04.

---

```
원리:  중력 N체는 에너지·선운동량·각운동량이 보존된다(뉴턴 제3법칙 + 중심력).
       심플렉틱 적분기가 이 보존량을 기계 정밀도로 유지한다.

경계:  근접조우, GR 보정, N→∞ 연속 극한에서 표준 N체 틀이 무너진다.

창발:  개별 궤도 카오스 → 집합적 통계 평형 (비리얼 정리, 열역학).
```

---

---

```
🧩 Principle — 뉴턴 제3법칙(쌍별 상쇄)과 중심력 대칭으로 총에너지 $E$, 선운동량 $\mathbf{P}$, 각운동량 $\mathbf{L}$ 이 엄밀히 보존되고, 심플렉틱 리프로그가 이를 기계 정밀도로 유지한다.
🔬 Boundary  — 근접조우(소프트닝 없이 $r_{ij}\to0$), 포스트-뉴턴 중력(블랙홀 근방), $N\to\infty$ 연속 극한(Vlasov-포아송)에서 표준 $N$체 틀이 무너진다.
🪜 Emergence — 개별 궤도 카오스($\lambda_{\max}>0$) → 집합적 비리얼 평형 $2\langle T\rangle+\langle V\rangle=0$ → L4 통계역학(성단 "온도", 볼츠만 분포).
```

---

## 📝 연습문제

**문제 1 (기초)** 2체 케플러 계($m_1=1$, $m_2=0.001$, $G=1$, 원 궤도 $r=1$)를 리프로그로 10 공전 주기 적분하여 에너지, 각운동량 보존을 확인하라.

<details>
<summary>해설 보기</summary>

원 궤도 속도 $v = \sqrt{G m_1/r} = 1$. 초기조건 $\mathbf{r}_2 = (1,0)$, $\mathbf{v}_2 = (0,1)$, $\mathbf{r}_1=\mathbf{v}_1=0$ (질량 중심 정지).
리프로그로 적분 후 $E$와 $L_z = \mathbf{r}\times\mathbf{p}$의 최대 편차가 $\mathcal{O}(h^2)$임을 확인.
</details>

---

**문제 2 (심화)** 등변 삼각형 라그랑주 점(L4)에 세 번째 질점을 놓고 MLE를 계산하라. 안정한 라그랑주 점($m_2/m_1 < 0.0385$)에서 $\lambda_{\max} \to 0$임을 수치로 보여라.

<details>
<summary>해설 보기</summary>

제한 3체에서 L4/L5는 질량비 조건을 만족하면 선형 안정. 작은 초기 편차의 MLE를 Benettin 알고리즘으로 계산하면 $\lambda_{\max}$가 0에 수렴. 조건 위반 시(예: 목성-태양 질량비) 불안정 → $\lambda_{\max} > 0$.
</details>

---

**문제 3 (논문 비평)** N체 논문이 "RK45 적응 스텝 적분기로 10 Gyr 은하 시뮬레이션을 수행하여 에너지 보존 $\Delta E/E < 10^{-6}$을 달성했다"고 보고한다. 어떤 문제가 있는가?

<details>
<summary>해설 보기</summary>

RK45는 비심플렉틱이다. 에너지 보존이 순간적으로 좋아 보여도 장기적으로 드리프트할 수 있다. 적응 스텝은 오차를 국소적으로 제어하나 글로벌 구조(심플렉틱)를 보장하지 않는다. 10 Gyr 시뮬레이션에서는 에너지가 누적 드리프트하여 물리적으로 의심스러운 결과를 줄 수 있다. 심플렉틱 적분기(예: Wisdom-Holman)를 쓰거나, 최소한 장기 에너지 표류 추세를 별도 보고해야 한다.
</details>

---

## 🧮 수치 실험

### 실험 1 — N체 보존량 추적

```python
import numpy as np
import matplotlib.pyplot as plt

# ------ N체 파라미터 ------
G = 1.0
N = 5
eps = 0.05          # 소프트닝
h   = 0.01
n_steps = 5000
np.random.seed(42)

# 무작위 초기조건 (질량 중심 정지)
mass = np.ones(N)
pos  = np.random.randn(N, 2)
vel  = np.random.randn(N, 2)
pos -= np.average(pos, weights=mass, axis=0)
vel -= np.average(vel, weights=mass, axis=0)

def forces(pos):
    F = np.zeros_like(pos)
    for i in range(N):
        for j in range(N):
            if i == j: continue
            dr = pos[j] - pos[i]
            r  = np.sqrt(np.dot(dr,dr) + eps**2)
            F[i] += G * mass[i] * mass[j] * dr / r**3
    return F

def energy(pos, vel):
    KE = sum(0.5*mass[i]*np.dot(vel[i],vel[i]) for i in range(N))
    PE = 0.0
    for i in range(N):
        for j in range(i+1, N):
            dr = pos[i]-pos[j]
            r  = np.sqrt(np.dot(dr,dr)+eps**2)
            PE -= G*mass[i]*mass[j]/r
    return KE+PE

def momentum(vel):
    return sum(mass[i]*vel[i] for i in range(N))

def ang_momentum(pos, vel):
    L = 0.0
    for i in range(N):
        L += mass[i]*(pos[i,0]*vel[i,1] - pos[i,1]*vel[i,0])
    return L

# ------ 리프로그 적분 ------
E_arr  = np.zeros(n_steps)
Px_arr = np.zeros(n_steps)
L_arr  = np.zeros(n_steps)

F = forces(pos)
for step in range(n_steps):
    E_arr[step]  = energy(pos, vel)
    P = momentum(vel)
    Px_arr[step] = P[0]
    L_arr[step]  = ang_momentum(pos, vel)

    vel += 0.5*h * (F / mass[:,None])
    pos += h * vel
    F    = forces(pos)
    vel += 0.5*h * (F / mass[:,None])

t = np.arange(n_steps)*h
E0, P0, L0 = E_arr[0], Px_arr[0], L_arr[0]

fig, axes = plt.subplots(3, 1, figsize=(10, 10))
axes[0].plot(t, (E_arr-E0)/abs(E0))
axes[0].set_ylabel('ΔE/|E₀|'); axes[0].set_title('총에너지 보존')
axes[1].plot(t, Px_arr-P0)
axes[1].set_ylabel('ΔP_x'); axes[1].set_title('총선운동량 보존')
axes[2].plot(t, L_arr-L0)
axes[2].set_ylabel('ΔL_z'); axes[2].set_title('총각운동량 보존')
for ax in axes: ax.set_xlabel('시간')
plt.tight_layout()
plt.savefig('nbody_conservation.png', dpi=150)
plt.show()
```

### 실험 2 — 최대 랴푸노프 지수 (Benettin 알고리즘)

```python
import numpy as np
import matplotlib.pyplot as plt

G   = 1.0
N   = 3
eps = 0.05
h   = 0.005
np.random.seed(7)
mass = np.array([1.0, 1.0, 1.0])

# 초기 조건
pos0 = np.array([[0.5,0.0],[-0.5,0.0],[0.0,0.5]])
vel0 = np.array([[0.0,0.5],[0.0,-0.5],[0.5,0.0]])
# 질량 중심 보정
vel0 -= np.average(vel0, weights=mass, axis=0)

def forces(pos):
    F = np.zeros_like(pos)
    for i in range(N):
        for j in range(N):
            if i==j: continue
            dr = pos[j]-pos[i]
            r  = np.sqrt(np.dot(dr,dr)+eps**2)
            F[i] += G*mass[i]*mass[j]*dr/r**3
    return F

def leapfrog_step(pos, vel, F):
    vel2 = vel + 0.5*h*(F/mass[:,None])
    pos2 = pos + h*vel2
    F2   = forces(pos2)
    vel2 = vel2 + 0.5*h*(F2/mass[:,None])
    return pos2, vel2, F2

# Benettin 알고리즘
d0    = 1e-8        # 초기 편차 크기
n_renorm = 500
n_total  = 200

pos1, vel1 = pos0.copy(), vel0.copy()
F1 = forces(pos1)

# 섭동 궤도
dpos = np.random.randn(*pos0.shape); dpos *= d0/np.linalg.norm(dpos)
dvel = np.zeros_like(vel0)
pos2, vel2 = pos0+dpos, vel0+dvel
F2 = forces(pos2)

lce_sum = 0.0
lce_t   = []

for k in range(n_total):
    for _ in range(n_renorm):
        pos1,vel1,F1 = leapfrog_step(pos1,vel1,F1)
        pos2,vel2,F2 = leapfrog_step(pos2,vel2,F2)

    dpos = pos2-pos1; dvel = vel2-vel1
    d    = np.linalg.norm(np.concatenate([dpos.ravel(), dvel.ravel()]))
    lce_sum += np.log(d/d0)
    T = (k+1)*n_renorm*h
    lce_t.append((T, lce_sum/T))

    # 재정규화
    scale = d0/d
    pos2  = pos1 + dpos*scale
    vel2  = vel1 + dvel*scale
    F2    = forces(pos2)

times = [x[0] for x in lce_t]
mles  = [x[1] for x in lce_t]

plt.figure(figsize=(8,4))
plt.plot(times, mles, color='darkred')
plt.xlabel('시간'); plt.ylabel('MLE 추정값 λ')
plt.title('3체 최대 랴푸노프 지수 (Benettin)')
plt.axhline(mles[-1], ls='--', color='gray', label=f'λ ≈ {mles[-1]:.3f}')
plt.legend(); plt.tight_layout()
plt.savefig('nbody_lyapunov.png', dpi=150)
plt.show()
print(f"최종 MLE 추정: {mles[-1]:.4f}")
```

---

<div align="center">

[◀ 이전: 심플렉틱 적분기](./02-symplectic-integrators.md) · [🏠 README](../README.md) · [다음: 고전 → 양자 다리 ▶](./04-classical-to-quantum.md)

</div>
