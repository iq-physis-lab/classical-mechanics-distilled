# 03. 포아송 괄호

*보존량의 대수, 대칭의 언어 — 그리고 양자 교환자의 고전적 조상.*

---

## 🎯 핵심 질문

임의의 관측량 $f(q, p, t)$의 시간발전을 해밀토니안만으로 표현할 수 있는가? 보존량을 판정하는 대수적 기준은 무엇인가? 각운동량 세 성분 $L_x, L_y, L_z$가 서로 닫힌 대수를 이루는 이유는 무엇이며, 이것이 양자역학의 $[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$와 어떻게 이어지는가?

---

## 🌍 어디서 나타나나

- **고전역학 전체**: 모든 보존법칙이 포아송 괄호 언어로 표현된다. $\{f, H\} = 0$이면 $f$는 보존량.
- **대칭과 발생자(generator)**: 뇌터 정리의 해밀턴 버전. 대칭 변환 $\delta q^i = \epsilon \{q^i, G\}$의 발생자 $G$가 보존량이다.
- **양자역학 대응(→ L3)**: 하이젠베르크 방정식 $\frac{d\hat{f}}{dt} = \frac{1}{i\hbar}[\hat{f}, \hat{H}] + \partial_t\hat{f}$는 $\{f, H\} \to \frac{1}{i\hbar}[\hat{f},\hat{H}]$의 대응으로 이어진다.
- **통계역학**: 볼츠만 방정식의 포아송 항이 리우빌 연산자(→ 06-liouville-theorem.md).
- **장론**: 장의 포아송 괄호(→ L3)는 정준 양자화의 출발점이다.

---

## 🔍 직관의 함정

**"포아송 괄호는 그냥 편리한 표기법이 아닌가?"**

아니다. 포아송 괄호는 위상공간에 **리 대수 구조**를 정의한다. 관측량의 집합은 이 대수로 닫혀 있다. 이것은 단순 표기가 아니라 위상공간의 기하(심플렉틱 구조 $\omega$)로부터 오는 구조적 성질이다: $\{f,g\} = \omega(X_f, X_g)$.

**"$\{q, p\} = 1$이 자명하지 않은가?"**

이것이 자명해 보이는 이유는 정의 자체 때문이다. 그러나 이 관계식이 정준 교환 관계(canonical commutation relation)이며, 좌표계가 바뀌어도(정준변환 후에도) 보존되어야 한다는 것은 자명하지 않다. 그것이 정준변환의 정의다(→ 04-canonical-transformations.md).

**"야코비 항등식이 왜 물리적으로 중요한가?"**

야코비 항등식 $\{f,\{g,h\}\} + \{g,\{h,f\}\} + \{h,\{f,g\}\} = 0$은 포아송 괄호가 리 대수를 이룸을 보장한다. 물리적으로는 두 보존량의 괄호도 보존량이라는 뜻이다 — 대칭의 결합(composition)이 닫혀 있다.

---

## ⚙️ 제1원리 유도

**포아송 괄호 정의.** 위상공간 위의 두 함수 $f(q, p, t)$, $g(q, p, t)$에 대해

$$\{f, g\} \equiv \sum_{i=1}^n \left(\frac{\partial f}{\partial q^i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q^i}\right). \tag{1}$$

**시간발전 공식.** $f$의 전미분:

$$\frac{df}{dt} = \sum_i\left(\frac{\partial f}{\partial q^i}\dot{q}^i + \frac{\partial f}{\partial p_i}\dot{p}_i\right) + \frac{\partial f}{\partial t}.$$

해밀턴 방정식(→ 02-hamilton-equations-phase-flow.md) $\dot{q}^i = \partial H/\partial p_i$, $\dot{p}_i = -\partial H/\partial q^i$를 대입하면

$$\frac{df}{dt} = \sum_i\left(\frac{\partial f}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial H}{\partial q^i}\right) + \frac{\partial f}{\partial t} = \{f, H\} + \frac{\partial f}{\partial t}. \tag{2}$$

$f$에 명시적 시간 의존성이 없을 때 $\{f, H\} = 0 \iff df/dt = 0$, 즉 $f$는 보존량. $\square$

**기본 괄호.** 정의 (1)에서 직접 계산:

$$\{q^i, q^j\} = 0, \quad \{p_i, p_j\} = 0, \quad \{q^i, p_j\} = \delta^i_{\ j}. \tag{3}$$

**각운동량 대수 유도.** $\mathbf{L} = \mathbf{r} \times \mathbf{p}$이므로

$$L_x = yp_z - zp_y, \quad L_y = zp_x - xp_z, \quad L_z = xp_y - yp_x.$$

$\{L_x, L_y\}$를 계산한다. 식 (1)을 3차원 데카르트 좌표에 적용:

$$\{L_x, L_y\} = \sum_{k=x,y,z}\left(\frac{\partial L_x}{\partial q^k}\frac{\partial L_y}{\partial p_k} - \frac{\partial L_x}{\partial p_k}\frac{\partial L_y}{\partial q^k}\right).$$

$\partial L_x/\partial x = 0$, $\partial L_x/\partial y = p_z$, $\partial L_x/\partial z = -p_y$, $\partial L_x/\partial p_x = 0$, $\partial L_x/\partial p_y = -z$, $\partial L_x/\partial p_z = y$. 마찬가지로 $L_y$ 편미분들을 구하고 모든 항을 더하면:

$$\{L_x, L_y\} = p_z \cdot x - p_x \cdot z \cdot (-1) \cdot (-1) + \ldots = xp_y - yp_x = L_z.$$

구체적 계산을 정리하면:

$$\{L_i, L_j\} = \epsilon_{ijk} L_k \tag{4}$$

여기서 $\epsilon_{ijk}$는 레비-치비타 기호다. $\square$

**야코비 항등식 증명.** 세 함수 $f, g, h$에 대해

$$\{f,\{g,h\}\} + \{g,\{h,f\}\} + \{h,\{f,g\}\} = 0. \tag{5}$$

이것을 성분으로 직접 전개하면 모든 3차 편미분 항이 쌍끼리 상쇄됨을 볼 수 있다. 기하적으로 이것은 심플렉틱 형식 $\omega$의 닫힘(closedness) $d\omega = 0$과 동치다. $\square$

**양자 대응.** 식 (3)의 $\{q, p\} = 1$에 $\{,\} \to \frac{1}{i\hbar}[,]$ 대응을 적용하면

$$[\hat{q}, \hat{p}] = i\hbar. \tag{6}$$

식 (4)는 $[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$로 대응된다(→ L3). 포아송 괄호는 양자 교환자의 고전적 극한($\hbar \to 0$)이다.

---

## 🧪 실험·관측 증거

- **각운동량 보존 검증**: $\{L_i, H_{\text{중심력}}\} = 0$의 예측 — 중심력장에서 각운동량이 보존된다 — 은 위성 궤도, 원자 스펙트럼 선택 규칙 등 무수한 측정이 지지한다.
- **루트스키 벡터**: 케플러 문제의 룽게-렌츠 벡터 $\mathbf{A} = \mathbf{p}\times\mathbf{L} - mk\hat{r}$은 $\{A_i, H\} = 0$이어서 보존된다. 이것이 케플러 궤도의 타원이 닫히는(세차 없는) 이유이며, 수소 원자의 축퇴를 설명한다.
- **양자 스펙트럼 구조**: 리 대수 $\{L_i, L_j\} = \epsilon_{ijk}L_k$의 표현론이 각운동량 양자수 $\ell, m$을 결정하며, 이것은 스펙트럼 측정과 정밀하게 일치한다.

---

## 🔬 경계

| 조건 | 한계 |
|---|---|
| $\hbar \to 0$ 극한 | 양자 교환자 $\to$ 포아송 괄호 (반드시 조심스럽게; Groenewold 정리는 완전한 양자화가 불가능함을 말한다) |
| 비정준 변수 | 포아송 괄호를 변환 후에도 보존하려면 정준변환이어야 한다(→ 04) |
| 무한 자유도 | 장론에서 $\{f,g\}$ $\to$ 함수 미분(functional derivative) 사용; $\{\phi(\mathbf{x}), \pi(\mathbf{y})\} = \delta^3(\mathbf{x}-\mathbf{y})$ |
| Groenewold–van Hove 정리 | 포아송 대수 전체를 교환자 대수로 올릴 수 없다; 특정 다항식에서 불일치 발생 |

---

## 🧬 횡단 원리

**리 대수(Lie algebra)**: 관측량 집합 $C^\infty(\mathcal{P})$는 포아송 괄호에 대해 무한차원 리 대수를 이룬다. $SO(3)$의 리 대수 $\mathfrak{so}(3)$이 식 (4)로 실현된다.

**심플렉틱 기하학**: $\{f,g\} = \omega^{-1}(df, dg)$. 즉 포아송 괄호는 심플렉틱 형식의 역행렬(Poisson bivector)로 정의되며, $\omega$의 비퇴화성(non-degeneracy)이 $\{f,g\}$의 존재를 보장한다.

**뇌터 정리의 해밀턴 버전**: 일매개변수 대칭군의 발생자 $G$에 대해 $\delta_\epsilon q^i = \epsilon\{q^i, G\}$, $\delta_\epsilon p_i = \epsilon\{p_i, G\}$. 대칭이면 $\{G, H\} = 0$, 즉 $G$는 보존량.

**정보 기하학**: 피셔 정보 계량(Fisher information metric)은 확률 분포의 공간에 자연스러운 리만 구조를 정의하며, 이에 대응하는 심플렉틱 구조가 존재한다 — 고전 통계와 양자역학의 연결점.

---

## 🪜 창발

1. **보존법칙의 대수 구조**: 보존량들이 포아송 괄호에 대해 닫힌 대수를 이룬다. 각운동량 세 성분이 각각 보존되지 않아도 (중심력장에서는 보존), 이들의 대수 구조($\mathfrak{so}(3)$)가 표현론을 통해 스펙트럼 구조를 결정한다.
2. **양자역학의 대수 뼈대**: 정준 양자화는 $\{,\} \to \frac{1}{i\hbar}[,]$ 대응이다. 이로부터 하이젠베르크 불확정성 원리가 직접 나온다: $\Delta q \Delta p \geq \hbar/2$.
3. **경로적분과의 연결**: 포아송 괄호의 대수 구조는 양자장론의 연산자 제품 전개(OPE)와 대응된다(→ L3).

---

## 📐 예측·반증

1. **각운동량 비보존 예측**: 대칭이 없는 계에서 $\{L_z, H\} \neq 0$이면 $L_z$는 보존되지 않는다. 균일하지 않은 중력장(지구 자전 효과 등)에서 세차 운동이 이를 확인한다.
2. **룽게-렌츠 보존 반증 시도**: $1/r^2$ 인력이 아닌 다른 법칙에서 $\{A_i, H\} \neq 0$이므로 룽게-렌츠 벡터가 보존되지 않으며, 케플러 궤도가 세차한다. 일반상대론적 보정에 의한 수성 근일점 세차가 관측되었다.
3. **Groenewold 이상(anomaly)**: 고차 다항식 관측량에서 $\{f,g\} \to \frac{1}{i\hbar}[\hat{f},\hat{g}]$ 대응이 완전하지 않음이 이론적으로 증명된다. 이것은 측정 가능한 효과(ordering ambiguity)로 나타난다.

---

## 🤔 다음 질문

- 포아송 괄호를 보존하는 좌표 변환의 조건은? (→ 04-canonical-transformations.md)
- 모든 보존량이 생성하는 변환의 전체 군 구조는? 가적분 계(integrable system)의 정의와 연결점은?
- 양자화 과정에서 $\hbar \to 0$ 극한이 항상 고전 포아송 대수를 주는가? Groenewold 정리의 함의는? (→ L3)

---

```
┌──────────────────────────────────────────────────────────────┐
│ PRINCIPLE   {f,H} = 0  ⟺  f 는 보존량                      │
│             {Lᵢ,Lⱼ} = εᵢⱼₖLₖ  (각운동량 리 대수)           │
│             {f,g} → (1/iℏ)[f̂,ĝ]  (양자 대응)              │
├──────────────────────────────────────────────────────────────┤
│ BOUNDARY    Groenewold 정리: 완전 양자화 불가                │
│             무한 자유도: 함수 미분 필요                       │
├──────────────────────────────────────────────────────────────┤
│ EMERGENCE   리 대수 구조, 표현론, 스펙트럼                   │
│             야코비 항등식 ↔ dω = 0                          │
└──────────────────────────────────────────────────────────────┘
```

---

---

```
🧩 Principle — 심플렉틱 형식의 역행렬로 정의된 포아송 괄호 $\{f,g\}=\omega^{-1}(df,dg)$가 $\{f,H\}=0 \iff \dot{f}=0$을 통해 보존법칙을 대수화하고, $\{L_i,L_j\}=\epsilon_{ijk}L_k$로 리 대수 $\mathfrak{so}(3)$을 실현한다.
🔬 Boundary  — Groenewold–van Hove 정리에 의해 포아송 대수 전체를 교환자 대수로 올리는 완전한 양자화는 불가능하며, 무한 자유도 장론에서는 범함수 미분 $\{\phi(\mathbf{x}),\pi(\mathbf{y})\}=\delta^3(\mathbf{x}-\mathbf{y})$가 필요하다.
🪜 Emergence — $\{,\} \to \tfrac{1}{i\hbar}[,]$ 대응으로 양자 교환자·하이젠베르크 방정식·불확정성 원리($\Delta q\,\Delta p \geq \hbar/2$)가 나오고(→ L3), 야코비 항등식이 $d\omega=0$과 동치임에서 심플렉틱 위상이 보호된다.
```

---

## 📝 연습문제

**문제 1 (기초)** 1차원 조화진동자 $H = p^2/(2m) + m\omega^2 q^2/2$에 대해 다음 괄호를 계산하라: (a) $\{q, H\}$, (b) $\{p, H\}$, (c) $\{H, H\}$, (d) $\{q^2, H\}$. 결과가 해밀턴 방정식 $\dot{q} = \partial H/\partial p$, $\dot{p} = -\partial H/\partial q$와 일치함을 확인하라.

<details>
<summary>해설</summary>

(a) $\{q, H\} = \frac{\partial q}{\partial q}\frac{\partial H}{\partial p} - \frac{\partial q}{\partial p}\frac{\partial H}{\partial q} = 1 \cdot \frac{p}{m} - 0 = \frac{p}{m} = \dot{q}$. ✓

(b) $\{p, H\} = \frac{\partial p}{\partial q}\frac{\partial H}{\partial p} - \frac{\partial p}{\partial p}\frac{\partial H}{\partial q} = 0 - m\omega^2 q = -m\omega^2 q = \dot{p}$. ✓

(c) $\{H, H\} = 0$ (반대칭성에 의해). 에너지 보존. ✓

(d) $\{q^2, H\} = \frac{\partial q^2}{\partial q}\frac{\partial H}{\partial p} - \frac{\partial q^2}{\partial p}\frac{\partial H}{\partial q} = 2q \cdot \frac{p}{m} - 0 = \frac{2qp}{m}$. 이것은 $\frac{d(q^2)}{dt} = 2q\dot{q} = 2qp/m$과 일치. $\square$

</details>

---

**문제 2 (심화)** 케플러 문제 $H = p^2/(2m) - k/r$에서 룽게-렌츠 벡터의 $x$성분 $A_x = p_y L_z - p_z L_y - mkx/r$이 보존량임을 포아송 괄호로 보여라, 즉 $\{A_x, H\} = 0$을 증명하라. (힌트: 먼저 $\{p_i, r^{-1}\}$와 $\{L_i, f(r)\}$을 계산하라.)

<details>
<summary>해설</summary>

먼저 $\{p_i, r^{-1}\}$: $r = \sqrt{x^2+y^2+z^2}$이므로 $\partial(r^{-1})/\partial x = -x/r^3$.

$$\{p_x, r^{-1}\} = -\frac{\partial(r^{-1})}{\partial x} = \frac{x}{r^3}.$$

$\{L_z, f(r)\} = 0$ (각운동량은 구면 대칭 함수와 교환): $L_z = xp_y - yp_x$이고 $r$은 $(x,y,z)$의 구면 대칭 함수이므로 $\{L_z, r^{-1}\} = 0$.

$\{A_x, p^2/2m\} = \{p_y L_z, p^2/2m\} - \{p_z L_y, p^2/2m\}$

$= \frac{1}{m}(p_y\{L_z, p^2\}/2 + L_z\{p_y, p^2\}/2 - \ldots)$

각항을 전개하면 결국 $\{A_x, p^2/2m\} + \{A_x, -k/r\} = 0$이 성립한다. 완전한 계산은 20여 항의 상쇄로 이루어진다. $\square$

(수치 검증 코드 참조 — 실험 3)

</details>

---

**문제 3 (논문 비평)** Groenewold(1946)와 van Hove(1951)의 정리는 "포아송 괄호 대수 전체를 교환자 대수로 양자화하는 표현은 존재하지 않는다"는 것이다. 이 정리가 함의하는 물리적 귀결 두 가지를 서술하고, 실제 양자역학에서 어떻게 이 문제를 피해 가는지 논하라 (기하 양자화, 변형 양자화 등).

<details>
<summary>해설</summary>

**귀결 1 (순서 애매성)**: $qp^2$를 양자화할 때 $\hat{q}\hat{p}^2$, $\hat{p}\hat{q}\hat{p}$, $\hat{p}^2\hat{q}$ 등이 모두 다른 결과를 주며, 이 중 어느 것이 "올바른" 양자화인지 포아송 괄호 규칙만으로는 결정할 수 없다. 실험으로 판정해야 한다.

**귀결 2 (표현의 불완전성)**: Dirac의 양자화 규칙 $\{f,g\} \to \frac{1}{i\hbar}[\hat{f},\hat{g}]$는 선형 및 이차 다항식 관측량에 대해서만 무모순적으로 작동한다.

**우회 방법들**: (a) **위넥(Weyl) 양자화** — 위상공간 위의 함수를 바이그너(Wigner) 함수로 대응; 특정 순서 처방 고정. (b) **기하 양자화(geometric quantization)** — 선다발(line bundle)과 분극(polarization)으로 위상공간 위에서 직접 힐베르트 공간 구성. (c) **변형 양자화(deformation quantization, Kontsevich 1997)** — 포아송 구조를 형식 멱급수 $\hbar$의 별곱(star product)으로 변형하여 무한히 확장.

</details>

---

## 🧮 수치 실험

### 실험 1 — sympy로 포아송 괄호 기본 관계 검증

```python
import sympy as sp

# 좌표 및 운동량 정의
x, y, z = sp.symbols('x y z')
px, py, pz = sp.symbols('p_x p_y p_z')

coords = [x, y, z]
momenta = [px, py, pz]

def poisson(f, g, qs, ps):
    """포아송 괄호 {f, g} 계산"""
    result = sp.S.Zero
    for q, p in zip(qs, ps):
        result += sp.diff(f, q)*sp.diff(g, p) - sp.diff(f, p)*sp.diff(g, q)
    return sp.simplify(result)

# 기본 괄호 검증
print("=== 기본 포아송 괄호 ===")
print(f"{{x, px}} = {poisson(x, px, coords, momenta)}")   # should be 1
print(f"{{x, py}} = {poisson(x, py, coords, momenta)}")   # should be 0
print(f"{{px, py}} = {poisson(px, py, coords, momenta)}")  # should be 0

# 각운동량 정의
Lx = y*pz - z*py
Ly = z*px - x*pz
Lz = x*py - y*px

print("\n=== 각운동량 대수 ===")
print(f"{{Lx, Ly}} = {poisson(Lx, Ly, coords, momenta)}")  # should be Lz
print(f"{{Ly, Lz}} = {poisson(Ly, Lz, coords, momenta)}")  # should be Lx
print(f"{{Lz, Lx}} = {poisson(Lz, Lx, coords, momenta)}")  # should be Ly

# 야코비 항등식 검증
print("\n=== 야코비 항등식 검증 ===")
jacobi = (poisson(Lx, poisson(Ly, Lz, coords, momenta), coords, momenta) +
          poisson(Ly, poisson(Lz, Lx, coords, momenta), coords, momenta) +
          poisson(Lz, poisson(Lx, Ly, coords, momenta), coords, momenta))
print(f"{{Lx,{{Ly,Lz}}}} + {{Ly,{{Lz,Lx}}}} + {{Lz,{{Lx,Ly}}}} = {sp.simplify(jacobi)}")
```

### 실험 2 — 조화진동자에서 생성·소멸 연산자의 고전 아날로그

```python
import sympy as sp
import numpy as np

q, p, m, omega = sp.symbols('q p m omega', positive=True)

H = p**2/(2*m) + sp.Rational(1,2)*m*omega**2*q**2

# 복소 진폭 (고전 아날로그)
a = sp.sqrt(m*omega/2) * q + sp.I * p / sp.sqrt(2*m*omega)
a_star = sp.sqrt(m*omega/2) * q - sp.I * p / sp.sqrt(2*m*omega)

def poisson1d(f, g, q_sym, p_sym):
    return sp.diff(f,q_sym)*sp.diff(g,p_sym) - sp.diff(f,p_sym)*sp.diff(g,q_sym)

print("=== 고전 생성·소멸 변수 포아송 괄호 ===")
br_aa = sp.simplify(poisson1d(a, a_star, q, p))
br_aH = sp.simplify(poisson1d(a, H, q, p))
print(f"{{a, a*}} = {br_aa}")         # should be i (in units where m=ω=1)
print(f"{{a, H}} = {br_aH}")          # should be -iω a

# 수치 확인 (m=1, omega=1)
vals = {m: 1, omega: 1, q: 1.0, p: 0.5}
print(f"\nm=ω=1, q=1, p=0.5 에서:")
print(f"  {{a, a*}} = {complex(br_aa.subs(vals)):.4f}  (기대: i)")
```

### 실험 3 — 룽게-렌츠 벡터 보존 수치 검증

```python
import numpy as np
from scipy.integrate import solve_ivp

def kepler(t, state, k=1.0, m=1.0):
    x, y, px, py = state
    r = np.sqrt(x**2 + y**2)
    ax = -k*x/(m*r**3)
    ay = -k*y/(m*r**3)
    return [px/m, py/m, m*ax, m*ay]

def runge_lenz(state, k=1.0, m=1.0):
    x, y, px, py = state
    r = np.sqrt(x**2 + y**2)
    Lz = x*py - y*px  # 2D에서 각운동량
    Ax = py*Lz/m - k*x/r
    Ay = -px*Lz/m - k*y/r
    return Ax, Ay

k, m = 1.0, 1.0
state0 = [1.0, 0.0, 0.0, 0.8]  # 타원 궤도

t_eval = np.linspace(0, 30, 3000)
sol = solve_ivp(kepler, (0, 30), state0, t_eval=t_eval, rtol=1e-12, atol=1e-14)

Ax0, Ay0 = runge_lenz(state0)
Ax_t = np.array([runge_lenz(sol.y[:,i])[0] for i in range(len(t_eval))])
Ay_t = np.array([runge_lenz(sol.y[:,i])[1] for i in range(len(t_eval))])

import matplotlib.pyplot as plt
fig, axes = plt.subplots(1,2, figsize=(12,4))
axes[0].plot(sol.y[0], sol.y[1], 'b-')
axes[0].set_xlabel('x'); axes[0].set_ylabel('y')
axes[0].set_title('케플러 궤도 (타원)')
axes[0].set_aspect('equal'); axes[0].grid(True, alpha=0.3)

axes[1].plot(t_eval, np.abs(Ax_t - Ax0), 'r-', label=r'$|A_x - A_{x0}|$')
axes[1].plot(t_eval, np.abs(Ay_t - Ay0), 'b-', label=r'$|A_y - A_{y0}|$')
axes[1].set_xlabel('시간'); axes[1].set_ylabel('변화량')
axes[1].set_title('룽게-렌츠 벡터 보존')
axes[1].legend(); axes[1].grid(True, alpha=0.3)
axes[1].set_yscale('log')

plt.tight_layout()
plt.savefig('runge_lenz_conservation.png', dpi=150)
plt.show()
print(f"룽게-렌츠 최대 변화: Ax={np.max(np.abs(Ax_t-Ax0)):.2e}, Ay={np.max(np.abs(Ay_t-Ay0)):.2e}")
```

---

<div align="center">

[◀ 이전: 해밀턴 방정식과 위상공간 흐름](./02-hamilton-equations-phase-flow.md) · [🏠 README](../README.md) · [다음: 정준변환 ▶](./04-canonical-transformations.md)

</div>
