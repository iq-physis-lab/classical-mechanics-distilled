# 01. 르장드르 변환

*라그랑지안에서 해밀토니안으로 — 변수의 언어를 바꾸되 정보는 한 비트도 잃지 않는다.*

---

## 🎯 핵심 질문

라그랑지안 $L(q, \dot{q}, t)$는 **위치와 속도**의 함수다. 그런데 운동량 $p = \partial L / \partial \dot{q}$를 새 변수로 삼으면 어떤 일이 벌어지는가? 단순히 변수를 치환하는 것 이상으로, 기하학적으로 **접선(tangent)의 언어를 점(point)의 언어로** 전환하는 르장드르 변환이 그 답이다. 이 변환은 왜 가역적이며, 언제 가역성이 깨지는가?

---

## 🌍 어디서 나타나나

르장드르 변환은 고전역학을 훨씬 넘어선 영역에서 등장한다.

- **열역학**: 내부에너지 $U(S,V)$에서 헬름홀츠 자유에너지 $F(T,V)$, 깁스 에너지 $G(T,P)$ 등 모든 열역학 퍼텐셜이 르장드르 변환으로 연결된다. 자연 변수를 바꿀 때마다 물리적 상황(등온, 등압 …)에 맞는 퍼텐셜이 선택된다.
- **볼록 최적화·경제학**: 비용함수의 켤레(conjugate)가 르장드르 변환이다. 공급-수요 쌍대가 이 구조를 공유한다.
- **광학**: 에이코날 방정식은 해밀턴–야코비 이론의 빛 버전이며, 르장드르 변환이 파면과 광선을 연결한다(→ 05-hamilton-jacobi.md).
- **양자장론**: 1PI(일입자비환원) 유효작용은 고전작용의 르장드르 변환이다(→ L3 quantum field theory).

---

## 🔍 직관의 함정

**"그냥 $\dot{q}$를 $p$로 치환하면 되지 않나?"**

아니다. $L$에서 $\dot{q}$를 $p$의 식으로 쓰고 단순 대입하면 *같은 정보를 다른 좌표로 표현*한 것에 불과하다. 르장드르 변환은 함수 자체를 바꾼다: $H = p\dot{q} - L$. 이 $H$는 $(\dot{q}, L)$ 쌍 대신 $(p, H)$ 쌍이 같은 볼록 곡면을 **기울기-절편(slope-intercept)** 방식으로 기술한다.

**"볼록성이 왜 필요한가?"**

$p = \partial L / \partial \dot{q}$의 역함수 $\dot{q}(q, p)$가 유일하게 존재하려면 이 사상이 전단사여야 한다. 이는 헤시안 $\partial^2 L / \partial \dot{q}^i \partial \dot{q}^j$가 비특이(non-singular), 즉 $\det(\partial^2 L / \partial \dot{q}^2) \neq 0$임을 요구한다. 볼록 함수는 이 조건을 전역적으로 보장한다. 헤시안이 특이해지면(예: 속도가 광속에 근접하는 특수상대론의 일부 경우, 또는 구속이 있는 계) 르장드르 변환이 실패하고 디락(Dirac)의 구속 형식주의가 필요하다.

---

## ⚙️ 제1원리 유도

**켤레 운동량 정의.** $n$자유도 계의 라그랑지안 $L(q^i, \dot{q}^i, t)$에 대해

$$p_i \equiv \frac{\partial L}{\partial \dot{q}^i}. \tag{1}$$

이것이 $\dot{q}^i \mapsto p_i$의 사상을 정의한다. 이 사상이 가역이기 위한 조건은 야코비 행렬

$$\frac{\partial p_i}{\partial \dot{q}^j} = \frac{\partial^2 L}{\partial \dot{q}^i \partial \dot{q}^j} \equiv W_{ij}$$

이 비특이(non-singular)인 것, 즉 $\det W \neq 0$이다. 이때 $\dot{q}^i = \dot{q}^i(q, p, t)$로 역치환이 가능하다.

**해밀토니안 정의.** 헤시안 $W$가 비특이라면,

$$H(q^i, p_i, t) \equiv \sum_i p_i \dot{q}^i(q, p, t) - L\bigl(q^i, \dot{q}^i(q, p, t), t\bigr). \tag{2}$$

**전미분 검증.** $H$의 전미분을 취한다:

$$dH = \sum_i \left(\dot{q}^i \, dp_i + p_i \, d\dot{q}^i - \frac{\partial L}{\partial q^i} dq^i - \frac{\partial L}{\partial \dot{q}^i} d\dot{q}^i - \frac{\partial L}{\partial t} dt \right).$$

식 (1)에 의해 $p_i d\dot{q}^i - \frac{\partial L}{\partial \dot{q}^i} d\dot{q}^i = 0$이 되어,

$$dH = \sum_i \dot{q}^i \, dp_i - \sum_i \frac{\partial L}{\partial q^i} dq^i - \frac{\partial L}{\partial t} dt. \tag{3}$$

한편 오일러–라그랑주 방정식 $\dot{p}_i = \partial L / \partial q^i$를 이용하면

$$dH = \sum_i \left(\dot{q}^i \, dp_i - \dot{p}_i \, dq^i\right) - \frac{\partial L}{\partial t} dt. \tag{4}$$

이것은 $H$가 $(q^i, p_i, t)$의 함수임을 확인한다. 다음 절에서 이 구조로부터 해밀턴 방정식이 직접 나온다(→ 02-hamilton-equations-phase-flow.md). $\square$

**기하학적 해석.** $n = 1$인 경우 $L(\dot{q})$를 볼록 곡선으로 그린다. 점 $\dot{q}_0$에서의 접선은 기울기 $p_0 = L'(\dot{q}_0)$와 $\dot{q}$축 절편을 갖는다. $H(p_0)$는 이 접선이 $L$-축을 자르는 절편의 음수다: 모든 접선을 모으면 볼록 쌍대(convex conjugate) $H$가 결정된다. 즉 $L$이 볼록 곡선이라면 $H$도 볼록 곡선이며 $(L^*)^* = L$이 성립한다.

**쌍대성의 대칭.** 변환을 두 번 적용하면 원래 함수로 돌아온다:

$$\text{Legendre}[H](q, \dot{q}) = L(q, \dot{q}).$$

이 성질이 "정보 손실 없는 쌍대"의 핵심이다. $L$과 $H$는 동일한 물리계의 두 가지 서술이다.

---

## 🧪 실험·관측 증거

르장드르 변환 자체는 수학적 항등식이므로 직접 실험으로 검증되지 않는다. 그러나 이를 통해 도출된 해밀턴 방정식—그리고 그 귀결인 에너지 보존, 위상공간 부피 보존(리우빌 정리)—은 수많은 실험에서 확인되었다.

- **행성 궤도**: 케플러 문제의 해밀토니안 $H = p^2/(2m) - k/r$에서 유도되는 타원 궤도는 뉴턴 이래 수백 년간 정밀 확인되었다.
- **열역학 상태방정식**: 깁스 에너지 $G(T,P)$가 르장드르 변환의 열역학 버전이며, 증기압 곡선, 상전이 등 수많은 측정이 이 구조 위에서 해석된다.

---

## 🔬 경계

| 조건 | 상황 |
|---|---|
| $\det W \neq 0$ | 르장드르 변환 가역, 라그랑주 ↔ 해밀턴 등가 |
| $\det W = 0$ | 구속 계(constrained system); Dirac 형식주의 필요 |
| $L$이 비볼록 | 켤레 $H$가 볼록 포락(convex hull)로 치환됨 — 물리적으로는 상전이·불안정 |
| 속도 의존 퍼텐셜 | $p \neq m\dot{q}$; 전자기 상호작용 $L = \frac{1}{2}m\dot{q}^2 - V + q A_\mu \dot{x}^\mu$ |

특수상대론적 자유입자 $L = -mc^2\sqrt{1 - v^2/c^2}$는 볼록이므로 르장드르 변환이 유효하며, $H = \sqrt{(pc)^2 + (mc^2)^2}$를 준다.

---

## 🧬 횡단 원리

**볼록 쌍대성(convex duality)**: 함수해석학의 펜첼–르장드르 변환(Fenchel–Legendre transform)은 임의의 볼록 함수로 개념을 확장한다. 최적 수송(optimal transport)이나 정보기하(information geometry)에서 쌍대 구조가 같은 방식으로 나타난다.

**심플렉틱 구조와의 연결**: $(q, \dot{q})$ 접다발(tangent bundle) $TQ$에서 $(q, p)$ 여접다발(cotangent bundle) $T^*Q$으로의 이행이 르장드르 변환이다. $T^*Q$는 자연스러운 심플렉틱 구조 $\omega = dq^i \wedge dp_i$를 가지며, 이것이 해밀턴 역학의 기하학적 토대다(→ 04-canonical-transformations.md).

**열역학과의 유비**: 온도 $T$와 엔트로피 $S$는 $(p, \dot{q})$와 같은 역할을 한다. $F = U - TS$는 $H = p\dot{q} - L$의 열역학 번역이다.

---

## 🪜 창발

라그랑지안 형식주의(→ L0 variational)에서 해밀턴 형식주의로의 이행은 단순한 재서술이 아니다. 더 높은 구조가 나타난다.

1. **위상공간**이 창발한다: $(q, p)$ 쌍이 동등한 지위를 가지며, 시간발전이 $2n$차원 공간 위의 벡터장이 된다.
2. **심플렉틱 기하학**이 창발한다: $\omega = \sum dq^i \wedge dp_i$는 표준형(canonical form)을 가지며, 다르부 정리에 의해 국소적으로 항상 이 형태다.
3. **보존법칙의 대수 구조**가 명시화된다: 포아송 괄호(→ 03-poisson-brackets.md)가 보존량의 리 대수를 드러낸다.
4. **경로적분 양자화**(→ L3)의 출발점이 된다: $e^{iS/\hbar}$에서 $S$가 라그랑지안 작용이지만, 해밀턴 형식은 $\int (p\dot{q} - H) dt$로 위상공간 경로적분의 자연스러운 형태를 준다.

---

## 📐 예측·반증

1. **에너지 보존 예측**: 라그랑지안이 시간에 명시적으로 의존하지 않을 때 $H$는 운동의 상수다. 조화진동자, 케플러 문제 등에서 수치적으로, 그리고 실험적으로 확인된다.
2. **상태방정식 반증 가능성**: 만약 르장드르 변환이 올바른 열역학 쌍대를 주지 않는다면 반데르발스 방정식의 맥스웰 구성(Maxwell construction)이 틀려야 하지만, 그것은 실험과 일치한다.
3. **비볼록 실패 예측**: $\det W = 0$인 계에서 해밀토니안이 $\dot{q}$와 독립적인 자유도를 남기리라 예측된다 — 이것이 게이지 이론의 구속(constraint)이며, 디락 형식주의로 처리된다.

---

## 🤔 다음 질문

- $H$의 전미분(4)에서 $\dot{q}^i = \partial H/\partial p_i$와 $\dot{p}_i = -\partial H/\partial q^i$가 바로 나온다 — 해밀턴 방정식은 어떤 기하를 가지는가? (→ 02-hamilton-equations-phase-flow.md)
- 포아송 괄호는 왜 리 대수인가? (→ 03-poisson-brackets.md)
- 변환의 쌍대성은 양자역학에서 어떻게 살아남는가? ($S \to -i\hbar \ln\psi$, → L3)

---

```
┌─────────────────────────────────────────────────────────┐
│ PRINCIPLE   H = Σ pᵢq̇ⁱ − L  (르장드르 변환)           │
│             가역 조건: det(∂²L/∂q̇ⁱ∂q̇ʲ) ≠ 0           │
├─────────────────────────────────────────────────────────┤
│ BOUNDARY    헤시안 특이 → Dirac 구속 형식주의            │
│             비볼록 L → 상전이·불안정 영역                │
├─────────────────────────────────────────────────────────┤
│ EMERGENCE   접다발 TQ → 여접다발 T*Q                    │
│             심플렉틱 구조 ω = dqⁱ∧dpᵢ 창발             │
└─────────────────────────────────────────────────────────┘
```

---

---

```
🧩 Principle — 라그랑지안의 볼록성이 보장하는 헤시안 비특이성($\det W \neq 0$)이 접다발 $TQ$에서 여접다발 $T^*Q$로의 가역 변환 $H = p\dot{q} - L$을 낳는다.
🔬 Boundary  — 헤시안이 특이($\det W = 0$)하거나 $L$이 비볼록이면 역치환이 불가능해져 디락(Dirac) 구속 형식주의가 필요하다.
🪜 Emergence — 여접다발 위에 심플렉틱 형식 $\omega = dq^i \wedge dp_i$가 자연스럽게 창발하고, 이것이 해밀턴 방정식·포아송 괄호·정준변환(→ L1 02–04)의 기하학적 토대가 된다.
```

---

## 📝 연습문제

**문제 1 (기초)** 조화진동자 $L = \frac{1}{2}m\dot{q}^2 - \frac{1}{2}k q^2$에 대해 켤레 운동량 $p$를 구하고, 르장드르 변환으로 $H(q,p)$를 유도하라. 헤시안을 계산하여 변환이 가역임을 확인하라.

<details>
<summary>해설</summary>

$p = \partial L/\partial \dot{q} = m\dot{q}$이므로 $\dot{q} = p/m$.

$$H = p\dot{q} - L = p \cdot \frac{p}{m} - \frac{1}{2}m\left(\frac{p}{m}\right)^2 + \frac{1}{2}kq^2 = \frac{p^2}{2m} + \frac{1}{2}kq^2.$$

헤시안: $W = \partial^2 L/\partial \dot{q}^2 = m \neq 0$. 따라서 변환은 가역. $\square$

</details>

---

**문제 2 (심화)** 특수상대론적 자유입자의 라그랑지안 $L = -mc^2\sqrt{1 - \dot{q}^2/c^2}$에 대해 켤레 운동량과 해밀토니안을 구하라. $v \to 0$ 극한에서 비상대론적 결과로 환원됨을 확인하라. 헤시안을 계산하고 볼록성을 논하라.

<details>
<summary>해설</summary>

$$p = \frac{m\dot{q}}{\sqrt{1 - \dot{q}^2/c^2}} \implies \dot{q} = \frac{pc}{\sqrt{p^2 + m^2c^2}}.$$

$$H = p\dot{q} - L = \frac{p^2 c}{\sqrt{p^2+m^2c^2}} + mc^2\sqrt{1 - \frac{p^2c^2}{(p^2+m^2c^2)c^2}} = \sqrt{p^2c^2 + m^2c^4}.$$

$v \to 0$: $H \approx mc^2 + p^2/(2m)$ (정지에너지 + 비상대론적 운동에너지).

헤시안: $W = \partial^2 L/\partial \dot{q}^2 = m(1-v^2/c^2)^{-3/2}/c^2 > 0$ for $v < c$. 볼록. $\square$

</details>

---

**문제 3 (논문 비평)** Dirac(1950)의 구속 해밀턴 형식주의 논문("Generalized Hamiltonian Dynamics")은 $\det W = 0$인 계를 다룬다. 이 논문이 도입한 "1차 구속(first-class constraint)"과 "2차 구속(second-class constraint)"의 차이를 르장드르 변환의 관점에서 서술하고, 전자기장의 게이지 자유도가 왜 1차 구속으로 나타나는지 논하라.

<details>
<summary>해설</summary>

$\det W = 0$이면 $\dot{q} \to p$ 사상이 전사적이지 않아 위상공간에 구속 곡면이 생긴다. Dirac은 구속 $\phi_m(q,p) \approx 0$을 분류했다: **1차 구속**은 포아송 괄호 $\{\phi_m, \phi_n\} \approx 0$ (구속면 위에서), **2차 구속**은 그렇지 않다. 전자기장에서 $A_0$은 속도 $\dot{A}_0$을 갖지 않으므로 켤레 운동량 $\pi^0 = 0$이 구속이다. 이것은 게이지 변환 생성자이며 1차 구속이다 — 물리량은 이 구속의 궤도(gauge orbit)에 무관해야 한다. 2차 구속은 독립 자유도를 줄이며 디락 괄호(Dirac bracket)로 처리된다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 르장드르 변환의 볼록 쌍대 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

# L(v) = (1/2)m v^2 (조화진동자)
m = 1.0
v_arr = np.linspace(-3, 3, 400)
L_arr = 0.5 * m * v_arr**2

# 켤레 운동량 p = dL/dv = mv
p_arr = m * v_arr

# H(p) = p^2 / (2m)
p_plot = np.linspace(-3, 3, 400)
H_arr = p_plot**2 / (2 * m)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(v_arr, L_arr, 'b-', linewidth=2, label=r'$L(\dot{q}) = \frac{1}{2}m\dot{q}^2$')
# 몇 개 점에서 접선 그리기
for v0 in [-2, -1, 0, 1, 2]:
    p0 = m * v0
    L0 = 0.5 * m * v0**2
    tangent = L0 + p0 * (v_arr - v0)
    axes[0].plot(v_arr, tangent, 'r--', alpha=0.4, linewidth=1)
    axes[0].plot(v0, L0, 'ro', markersize=5)
axes[0].set_xlabel(r'$\dot{q}$')
axes[0].set_ylabel(r'$L$')
axes[0].set_ylim(-1, 5)
axes[0].set_title('라그랑지안과 접선족')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

axes[1].plot(p_plot, H_arr, 'g-', linewidth=2, label=r'$H(p) = \frac{p^2}{2m}$')
axes[1].set_xlabel(r'$p$')
axes[1].set_ylabel(r'$H$')
axes[1].set_title('해밀토니안 (르장드르 쌍대)')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('legendre_transform.png', dpi=150)
plt.show()
print("볼록 쌍대: L과 H는 동일한 볼록 구조의 두 서술")
```

### 실험 2 — 특수상대론적 르장드르 변환

```python
import numpy as np
import matplotlib.pyplot as plt

c = 1.0
m = 1.0

# v/c 범위 (v < c)
beta = np.linspace(0, 0.99, 500)
v = beta * c

# 상대론적 L
L_rel = -m * c**2 * np.sqrt(1 - beta**2)

# 켤레 운동량
p = m * v / np.sqrt(1 - beta**2)

# 해밀토니안
H_rel = np.sqrt(p**2 * c**2 + m**2 * c**4)
H_nr = m * c**2 + 0.5 * m * v**2  # 비상대론적 근사

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(beta, p, 'b-', label=r'$p = m\gamma v$')
axes[0].set_xlabel(r'$v/c$')
axes[0].set_ylabel(r'$p / mc$')
axes[0].set_title('상대론적 켤레 운동량')
axes[0].legend(); axes[0].grid(True, alpha=0.3)

axes[1].plot(p, H_rel, 'r-', label=r'$H = \sqrt{p^2c^2+m^2c^4}$')
axes[1].plot(p[:200], H_nr[:200], 'b--', label=r'$H \approx mc^2 + p^2/2m$')
axes[1].set_xlabel(r'$p / mc$')
axes[1].set_ylabel(r'$H / mc^2$')
axes[1].set_title('상대론적 해밀토니안')
axes[1].legend(); axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('relativistic_legendre.png', dpi=150)
plt.show()
```

### 실험 3 — 헤시안 비특이성 검증

```python
import sympy as sp

q, v, p, m, k = sp.symbols('q v p m k', positive=True)

# 조화진동자
L_ho = sp.Rational(1,2)*m*v**2 - sp.Rational(1,2)*k*q**2
W_ho = sp.diff(L_ho, v, 2)
print(f"조화진동자 헤시안: W = {W_ho}  →  {'비특이 ✓' if W_ho != 0 else '특이 ✗'}")

# 특수상대론적
L_sr = -m * sp.sqrt(1 - v**2)  # c=1
W_sr = sp.diff(L_sr, v, 2)
W_sr_simplified = sp.simplify(W_sr)
print(f"상대론적 헤시안: W = {W_sr_simplified}  →  {'비특이 ✓' if W_sr_simplified != 0 else '특이 ✗'}")

# L = v (선형 — 비볼록)
L_lin = v
W_lin = sp.diff(L_lin, v, 2)
print(f"선형 L 헤시안: W = {W_lin}  →  {'비특이 ✓' if W_lin != 0 else '특이 — 르장드르 변환 실패 ✗'}")
```

---

<div align="center">

[◀ 이전: 스케일링 대칭과 비리얼 정리](../ch3-symmetry/05-scaling-virial.md) · [🏠 README](../README.md) · [다음: 해밀턴 방정식과 위상공간 흐름 ▶](./02-hamilton-equations-phase-flow.md)

</div>
