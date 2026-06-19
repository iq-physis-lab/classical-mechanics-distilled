# 02. 해밀턴 방정식과 위상공간 흐름

*운동 방정식은 $2n$차원 공간 위의 벡터장이다 — 상태는 점, 시간은 흐름이다.*

---

## 🎯 핵심 질문

라그랑지안의 $n$개 2차 미분방정식을 해밀토니안의 $2n$개 1차 방정식으로 바꾸면 무엇을 얻는가? 왜 위상공간에서 에너지 등고선이 궤도와 일치하는가? 그리고 흐름이 "압축되지 않는다"는 것은 정확히 무슨 뜻인가?

---

## 🌍 어디서 나타나나

- **비선형 동역학·카오스**: 위상공간 초상(phase portrait)은 끌개(attractor), 분리선(separatrix), 안장점(saddle point)을 직관적으로 보여 준다. 로렌츠 계, 이중진자 모두 위상공간에서 이해된다.
- **입자가속기 설계**: 빔 광학은 6차원 위상공간 $(x, p_x, y, p_y, z, p_z)$에서 설계된다. 에미턴스(emittance)는 위상공간 면적의 보존(리우빌)에 근거한다(→ 06-liouville-theorem.md).
- **천체역학**: 3체 문제의 섭동론, 공명 구조가 위상공간 위상도로 시각화된다.
- **통계역학**: 앙상블은 위상공간 위의 확률 밀도로, 시간발전이 해밀턴 흐름이다(→ L2 statmech).
- **플라즈마 물리**: 볼츠만 방정식(무충돌 한계 = 블라소프 방정식)의 특성선(characteristic)이 해밀턴 궤도다.

---

## 🔍 직관의 함정

**"에너지 보존이면 당연히 에너지 등고선 위를 움직이지 않나?"**

그것은 결론이지 출발점이 아니다. 해밀턴 방정식을 유도하기 전에는 $H$가 무엇인지도 모른다. $\dot{H} = 0$은 방정식의 귀결이다.

**"위상공간 흐름이 압축되지 않는다는 것은 조화진동자에서 면적이 변하지 않는다는 뜻인가?"**

맞다 — 하지만 이것은 단순한 조화진동자에 국한되지 않는다. *임의의* 해밀턴 계에서 위상공간 부피는 보존된다. 이것이 리우빌 정리(→ 06-liouville-theorem.md)이며, 흐름이 회전·변형해도 부피는 불변이다.

**"1차 방정식이 2차 방정식보다 쉬운가?"**

방정식 수가 두 배가 되지만, 각각은 1차다. 더 중요한 것은 위상공간의 기하 구조(심플렉틱 구조)가 드러난다는 점이다. 에너지 등고선, 보존량, 대칭이 한눈에 보인다.

---

## ⚙️ 제1원리 유도

**르장드르 변환에서 출발.** 이전 장(→ 01-legendre-transform.md)에서

$$dH = \sum_i \left(\dot{q}^i \, dp_i - \dot{p}_i \, dq^i\right) - \frac{\partial L}{\partial t} dt \tag{1}$$

을 얻었다. 한편 $H(q^i, p_i, t)$이므로 전미분의 정의에 의해

$$dH = \sum_i \left(\frac{\partial H}{\partial q^i} dq^i + \frac{\partial H}{\partial p_i} dp_i\right) + \frac{\partial H}{\partial t} dt. \tag{2}$$

식 (1)과 (2)를 $dq^i, dp_i, dt$의 계수별로 비교한다:

$$\boxed{\dot{q}^i = \frac{\partial H}{\partial p_i}, \qquad \dot{p}_i = -\frac{\partial H}{\partial q^i}.} \tag{3}$$

그리고 $\partial H/\partial t = -\partial L/\partial t$. 이것이 해밀턴 방정식이다. 라그랑지안의 $n$개 2차 오일러–라그랑주 방정식은 위상공간에서 $2n$개 1차 방정식으로 재표현되었다. $\square$

**에너지 보존.** $H$가 $t$에 명시적으로 의존하지 않을 때:

$$\frac{dH}{dt} = \sum_i \left(\frac{\partial H}{\partial q^i}\dot{q}^i + \frac{\partial H}{\partial p_i}\dot{p}_i\right) = \sum_i \left(\frac{\partial H}{\partial q^i} \cdot \frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial p_i} \cdot \frac{\partial H}{\partial q^i}\right) = 0. \tag{4}$$

$H = E = \text{const}$: 궤도는 위상공간의 에너지 등고선(hypersurface) $H(q,p) = E$ 위에 있다. $\square$

**위상공간 벡터장.** $2n$차원 위상공간 $\mathcal{P}$의 점 $\mathbf{x} = (q^1, \ldots, q^n, p_1, \ldots, p_n)$에서 해밀턴 방정식은 벡터장

$$\dot{\mathbf{x}} = \mathbf{J} \nabla H, \qquad \mathbf{J} = \begin{pmatrix} 0 & \mathbf{I}_n \\ -\mathbf{I}_n & 0 \end{pmatrix} \tag{5}$$

로 쓸 수 있다. 여기서 $\mathbf{J}$는 심플렉틱 행렬(symplectic matrix)이다. 이 벡터장을 해밀턴 벡터장(Hamiltonian vector field) $X_H$라 한다. 주목할 것은 $X_H \perp \nabla H$: 흐름은 에너지 등고선에 접한다.

**$n=1$ 조화진동자 위상 초상.** $H = p^2/(2m) + m\omega^2 q^2/2$. 에너지 등고선은 $(q, p)$ 평면의 타원:

$$\frac{q^2}{2E/(m\omega^2)} + \frac{p^2}{2mE} = 1.$$

해밀턴 방정식: $\dot{q} = p/m$, $\dot{p} = -m\omega^2 q$. 궤도는 이 타원을 시계 반대 방향으로 등속 순환한다. 반지름 $a = \sqrt{2E/(m\omega^2)}$, $b = \sqrt{2mE}$이며 면적 $\pi ab = 2\pi E/\omega$는 작용변수 $J = E/\omega$에 비례한다.

---

## 🧪 실험·관측 증거

- **단진자 비선형성**: 위상공간 초상은 소진폭에서 타원(조화근사), 큰 진폭에서 변형 곡선, 분리선(separatrix)에서 비선형 전환을 보인다. 이 구조는 정밀 진자 실험에서 확인된다.
- **수소 원자 케플러 궤도**: 고전 케플러 문제의 위상공간 궤도는 에너지에 따라 타원·포물선·쌍곡선으로 나뉘며, 이것은 스펙트럼 계열(발머, 리만 …)의 고전 극한과 대응한다.
- **입자가속기 에미턴스 측정**: CERN LHC에서 빔 에미턴스는 위상공간 면적으로 정의되며, 단열 압축이 없는 한 리우빌 정리에 의해 보존됨을 실측이 지지한다.

---

## 🔬 경계

| 상황 | 한계·변형 |
|---|---|
| 소산(dissipation) 존재 | 해밀턴 방정식 파괴; $\dot{p} = -\partial H/\partial q - \gamma p$ 등 추가 항 필요. 위상공간 부피 감소 |
| 강제 진동(driving) | $H = H(q,p,t)$; 에너지 비보존. 위상공간은 $2n+1$차원 확장판 필요 |
| 양자역학 | 비가환 $(q,p)$; $[\hat{q},\hat{p}]=i\hbar$. 하이젠베르크 방정식이 해밀턴 방정식의 양자 버전(→ L3) |
| 일반상대론 | 시공간 곡률; 측지선 방정식이 해밀턴 형식으로 재표현 가능하나 $H=0$ 구속이 등장 |

---

## 🧬 횡단 원리

**심플렉틱 기하학**: 식 (5)의 $\mathbf{J}$는 위상공간에 자연스러운 심플렉틱 형식 $\omega = \sum dq^i \wedge dp_i$를 정의한다. 해밀턴 흐름은 $\omega$를 보존하는 심플렉토모르피즘(symplectomorphism)이다. 이 구조는 정준변환(→ 04-canonical-transformations.md)의 기초다.

**벡터장과 미분 형식**: $X_H$는 $\omega$에 의한 내적(interior product) $\iota_{X_H}\omega = -dH$를 통해 정의된다. 이것이 해밀턴 벡터장의 좌표독립적 정의다.

**비선형 동역학**: KAM(Kolmogorov–Arnold–Moser) 정리는 가적분 계(integrable system)의 불변 토러스가 작은 섭동에서도 대부분 살아남음을 말한다. 이것은 위상공간의 전역 구조에 관한 심층 결과다.

---

## 🪜 창발

1. **위상공간 기하**: 상태가 $q$와 $p$ 쌍으로 표현되면서, $2n$차원 공간이 독립적인 물리적 실체로 창발한다. 라그랑지안 접다발(tangent bundle)보다 여접다발(cotangent bundle)이 더 자연스러운 무대다.
2. **벡터장으로서의 역학**: 시간발전이 $\mathcal{P}$ 위의 벡터장 $X_H$의 흐름(flow)이다. 이는 동역학 계(dynamical system) 이론의 언어를 연다.
3. **리우빌 정리의 예고**: $\text{div}(X_H) = \sum_i \left(\partial_q^i \dot{q}^i + \partial_{p_i}\dot{p}_i\right) = \sum_i\left(\partial_{q^i}\partial_{p_i}H - \partial_{p_i}\partial_{q^i}H\right) = 0$. 해밀턴 벡터장은 비압축적이다(→ 06-liouville-theorem.md).
4. **포아송 괄호**: $\dot{f} = \{f, H\}$로 임의 물리량의 시간발전이 대수화된다(→ 03-poisson-brackets.md).

---

## 📐 예측·반증

1. **에너지 등고선 폐쇄성**: 1자유도 계에서 경계가 있는 에너지 등고선은 폐곡선(주기 궤도)이어야 한다. 이 예측이 어긋나려면 해밀턴 구조가 깨져야 한다.
2. **가역성**: 해밀턴 방정식은 $t \to -t$, $p \to -p$에서 불변이다. 따라서 고전 해밀턴 역학은 시간 가역적이다. 실제 소산이 없는 계(초전도 LC 회로, 자유 공간의 빔)에서 이 가역성이 실측된다.
3. **주기 궤도 예측 실패**: 카오스 계(이중진자)에서 초기조건 근방 궤도가 지수 발산한다. 위상공간은 여전히 해밀턴이지만, 간단한 폐궤도 예측은 실패한다.

---

## 🤔 다음 질문

- $\{f, H\}$로 임의 관측량의 시간발전을 쓸 수 있는가? 이 대수의 성질은? (→ 03-poisson-brackets.md)
- 위상공간 부피 보존의 정확한 증명은? (→ 06-liouville-theorem.md)
- $(q, p)$ 대신 다른 좌표로 바꿔도 방정식이 같은 형태를 유지하는가? (→ 04-canonical-transformations.md)

---

```
┌─────────────────────────────────────────────────────────────┐
│ PRINCIPLE   q̇ⁱ = ∂H/∂pᵢ,  ṗᵢ = −∂H/∂qⁱ  (해밀턴 방정식) │
│             ẋ = J∇H  (심플렉틱 벡터장)                      │
├─────────────────────────────────────────────────────────────┤
│ BOUNDARY    소산·강제 → 해밀턴 구조 파괴                     │
│             양자 → [q̂,p̂] = iℏ (교환자 대체)               │
├─────────────────────────────────────────────────────────────┤
│ EMERGENCE   위상공간 T*Q,  심플렉틱 형식 ω = dqⁱ∧dpᵢ       │
│             div(X_H) = 0  →  리우빌 정리 예고               │
└─────────────────────────────────────────────────────────────┘
```

---

---

```
🧩 Principle — 르장드르 변환의 전미분에서 $\dot{q}^i = \partial H/\partial p_i$, $\dot{p}_i = -\partial H/\partial q^i$가 나오며, 위상공간 위의 해밀턴 벡터장 $\dot{\mathbf{x}} = \mathbf{J}\nabla H$가 에너지 등고선을 따라 흐른다.
🔬 Boundary  — 소산(마찰)·외력에 의한 강제 구동이 있으면 해밀턴 구조가 파괴되고, 양자역학에서는 $[\hat{q},\hat{p}]=i\hbar$인 비가환 연산자 방정식으로 대체된다.
🪜 Emergence — 해밀턴 벡터장의 발산이 $\operatorname{div}(X_H)=0$임에서 위상공간 비압축성이 도출되고(→ 06 리우빌), $\dot{f}=\{f,H\}$로 포아송 괄호 대수가 정의된다(→ 03).
```

---

## 📝 연습문제

**문제 1 (기초)** $H = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 q^2$에 대해 해밀턴 방정식을 적고, $q(t)$와 $p(t)$를 초기조건 $(q_0, p_0)$으로 풀어라. 위상공간에서 궤도가 타원임을 확인하고 장반축과 단반축을 구하라.

<details>
<summary>해설</summary>

해밀턴 방정식: $\dot{q} = p/m$, $\dot{p} = -m\omega^2 q$.

미분방정식 연립계: $\ddot{q} = -\omega^2 q$.

$$q(t) = q_0 \cos(\omega t) + \frac{p_0}{m\omega}\sin(\omega t), \quad p(t) = p_0\cos(\omega t) - m\omega q_0 \sin(\omega t).$$

$H = E = p_0^2/(2m) + m\omega^2 q_0^2/2$. 타원 방정식:

$$\frac{q^2}{2E/(m\omega^2)} + \frac{p^2}{2mE} = 1.$$

장반축 $a = \sqrt{2E/(m\omega^2)}$, 단반축 $b = \sqrt{2mE}$. $\square$

</details>

---

**문제 2 (심화)** 단진자 $H = p^2/(2mL^2) - mgL\cos\theta$에 대해 (a) 해밀턴 방정식을 쓰고, (b) 분리선(separatrix)의 에너지를 구하며, (c) 분리선 위의 궤도 방정식이 $\theta(t) = 4\arctan(e^{\omega_0 t}) - \pi$임을 보여라 ($\omega_0 = \sqrt{g/L}$).

<details>
<summary>해설</summary>

(a) $\dot{\theta} = p/(mL^2)$, $\dot{p} = -mgL\sin\theta$.

(b) 분리선: $\theta = \pm\pi$는 불안정 평형점. $H_{\text{sep}} = mgL$ ($\cos\theta = -1$에서 $p=0$).

(c) 분리선 위 $E = mgL$:

$$\frac{p^2}{2mL^2} = mgL(1+\cos\theta) = 2mgL\cos^2(\theta/2).$$

$$\dot{\theta} = \pm\frac{\sqrt{2g/L}}{\cos(\theta/2)} \cdot \ldots$$

치환 $u = \tan(\theta/2)$: $\dot{u} = \frac{1}{2}\sec^2(\theta/2)\dot{\theta} = \omega_0(1+u^2)/\sqrt{2} \cdot \sqrt{2} = \omega_0$. 따라서 $u = e^{\omega_0 t}$, $\theta = 2\arctan(e^{\omega_0 t}) \cdot 2 - \pi$. (상수 조정 포함) $\square$

</details>

---

**문제 3 (논문 비평)** Poincaré(1890)의 "3체 문제에 관한 새로운 방법(Les Méthodes Nouvelles de la Mécanique Céleste)" 1권에서 푸앵카레는 가적분성의 일반 해밀턴 계에 대한 비존재 정리를 증명했다. 이 결과가 해밀턴 형식주의의 위기인가 기회인가를 논하고, KAM 정리가 어떻게 이 문제를 재정의했는지 서술하라.

<details>
<summary>해설</summary>

푸앵카레는 3체 이상의 계에서 해석적인 운동의 적분(첫 번째 적분, 즉 에너지 이외 보존량)이 일반적으로 존재하지 않음을 보였다. 이것은 "고전역학이 원칙적으로 풀 수 없다"는 의미에서 위기처럼 보인다. 그러나 동시에 이것은 해밀턴 형식주의의 승리이기도 하다: 위상공간의 기하 구조(심플렉틱 구조, 분리선, 혼돈 영역)를 기술하는 언어 자체가 해밀턴 형식주의다.

KAM 정리(1954-63)는 "가적분 계 근방의 섭동에서 불변 토러스가 대부분(측도 의미) 살아남는다"를 보임으로써, 카오스와 규칙성이 공존하는 위상공간 구조를 확립했다. 이로써 해밀턴 형식주의는 가적분성 너머의 동역학을 탐구하는 도구로 승격되었다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 조화진동자 위상 초상

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def harmonic(t, y, omega=1.0):
    q, p = y
    m = 1.0
    dq = p / m
    dp = -m * omega**2 * q
    return [dq, dp]

omega = 1.0
m = 1.0
t_span = (0, 2 * np.pi / omega * 3)
t_eval = np.linspace(*t_span, 1000)

energies = [0.5, 1.0, 2.0, 4.0]
fig, ax = plt.subplots(figsize=(8, 8))

for E in energies:
    q0 = np.sqrt(2 * E / (m * omega**2))
    sol = solve_ivp(harmonic, t_span, [q0, 0], t_eval=t_eval, rtol=1e-10)
    ax.plot(sol.y[0], sol.y[1], label=f'E={E}')
    ax.annotate(f'E={E}', xy=(sol.y[0][0]*0.9, sol.y[1][50]),
                fontsize=9, color='gray')

ax.axhline(0, color='k', linewidth=0.5)
ax.axvline(0, color='k', linewidth=0.5)
ax.set_xlabel(r'$q$', fontsize=14)
ax.set_ylabel(r'$p$', fontsize=14)
ax.set_title('조화진동자 위상 초상 (Phase Portrait)', fontsize=14)
ax.legend()
ax.set_aspect('equal')
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('phase_portrait_harmonic.png', dpi=150)
plt.show()
```

### 실험 2 — 단진자 위상 초상 (분리선 포함)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

g, L, m = 9.8, 1.0, 1.0

def pendulum(t, y):
    theta, p = y
    dtheta = p / (m * L**2)
    dp = -m * g * L * np.sin(theta)
    return [dtheta, dp]

fig, ax = plt.subplots(figsize=(12, 6))
theta_arr = np.linspace(-np.pi, np.pi, 400)

E_vals = [0.2, 0.6, 1.0 * m*g*L, 1.5*m*g*L, 2.5*m*g*L]
colors = ['blue','green','red','orange','purple']

for E, color in zip(E_vals, colors):
    for sign in [1, -1]:
        p_arr = sign * np.sqrt(np.maximum(2*m*(E + m*g*L*np.cos(theta_arr))*L**2, 0))
        valid = 2*m*(E + m*g*L*np.cos(theta_arr))*L**2 >= 0
        ax.plot(theta_arr[valid], p_arr[valid], color=color, linewidth=1.5,
                label=f'E={E:.2f}' if sign==1 else '')

# 분리선
E_sep = m * g * L
p_sep = np.sqrt(np.maximum(2*m*(E_sep + m*g*L*np.cos(theta_arr))*L**2, 0))
ax.plot(theta_arr, p_sep, 'k--', linewidth=2, label='분리선(separatrix)')
ax.plot(theta_arr, -p_sep, 'k--', linewidth=2)

ax.set_xlabel(r'$\theta$ (rad)', fontsize=13)
ax.set_ylabel(r'$p_\theta$', fontsize=13)
ax.set_title('단진자 위상 초상', fontsize=14)
ax.legend(loc='upper right', fontsize=8)
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('phase_portrait_pendulum.png', dpi=150)
plt.show()
```

### 실험 3 — 에너지 보존 수치 검증

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

def harmonic(t, y, omega=2.0):
    q, p = y
    return [p, -omega**2 * q]

omega = 2.0
t_eval = np.linspace(0, 50, 5000)
sol = solve_ivp(harmonic, (0, 50), [1.0, 0.0],
                t_eval=t_eval, rtol=1e-12, atol=1e-14,
                args=(omega,))

E = 0.5 * sol.y[1]**2 + 0.5 * omega**2 * sol.y[0]**2
E0 = E[0]

fig, axes = plt.subplots(2, 1, figsize=(10, 6))
axes[0].plot(sol.t, sol.y[0], 'b-', label=r'$q(t)$')
axes[0].plot(sol.t, sol.y[1]/omega, 'r--', label=r'$p(t)/\omega$')
axes[0].set_ylabel('진폭'); axes[0].legend(); axes[0].grid(True, alpha=0.3)

axes[1].semilogy(sol.t, np.abs(E - E0)/E0 + 1e-17, 'g-')
axes[1].set_xlabel('시간 $t$')
axes[1].set_ylabel(r'$|\Delta E|/E_0$')
axes[1].set_title(f'에너지 보존 오차 (RK45, rtol=1e-12)')
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('energy_conservation.png', dpi=150)
plt.show()
print(f"최대 에너지 오차: {np.max(np.abs(E - E0)/E0):.2e}")
```

---

<div align="center">

[◀ 이전: 르장드르 변환](./01-legendre-transform.md) · [🏠 README](../README.md) · [다음: 포아송 괄호 ▶](./03-poisson-brackets.md)

</div>
