# 03. 케플러와 룽게–렌츠

*타원이 왜 닫히는가 — 숨겨진 보존 벡터가 드러내는 $1/r^2$ 퍼텐셜의 특별한 대칭.*

---

## 🎯 핵심 질문

중력 퍼텐셜 $V = -k/r$에서 케플러 궤도는 닫힌 타원이다. 이것은 우연인가, 아니면 어떤 깊은 대칭의 결과인가? **룽게–렌츠(Runge–Lenz) 벡터** $\vec A$는 무엇이며, 왜 오직 $1/r^2$ 힘에서만 보존되는가? 그리고 이 추가 보존량이 숨겨진 대칭 $SO(4)$와 어떻게 연결되는가?

---

## 🌍 어디서 나타나나

- **케플러 궤도의 비세차**: 순수 중력 이점 문제에서 궤도 타원의 긴 축은 공간에서 고정된다. 이것이 룽게–렌츠 보존의 직접 결과다.
- **수소 원자의 축퇴**: 양자 수소 원자에서 에너지가 주양자수 $n$에만 의존하고 각운동량 양자수 $l$에 무관한 것은 $SO(4)$ 대칭 때문이다(→ L4).
- **수성 세차**: 태양계의 다른 행성들이 만드는 섭동이 룽게–렌츠 보존을 깨뜨려 수성 궤도가 세차한다. GR 효과는 추가 세차를 더한다(→ 02-central-force.md).
- **고에너지 물리**: 쿨롱 퍼텐셜에서의 산란(러더퍼드)은 동일한 $SO(4)$ 대칭을 가지며, 이것이 산란 단면적 계산을 대수적으로 단순화한다(→ 06-scattering.md).

---

## 🔍 직관의 함정

**함정 1 — 에너지와 각운동량이면 충분하지 않은가?** $E$와 $\vec L$만으로는 궤도의 이심률 크기는 결정되지만 타원의 방향(긴 축 방향)은 결정되지 않는다. 룽게–렌츠 벡터 $\vec A$가 긴 축 방향을 근일점 쪽으로 가리킨다.

**함정 2 — 보존량이 많으면 좋은 것 아닌가?** 맞다. 하지만 보존량이 독립적이어야 한다. $n$자유도 계에서 $2n-1$개를 넘는 독립 보존량은 과도하며, 이는 계가 *추가 대칭*을 가짐을 의미한다. 이것이 "숨겨진 대칭"이다.

**함정 3 — $SO(4)$는 4차원 공간의 회전이다.** 속박 케플러 문제는 3D 공간에서 일어나지만, 운동량 공간에서 보면 에너지가 일정한 면 위의 궤적이 정확히 $S^3$(4차원 구면) 위에 있다. $SO(4)$는 이 구면의 회전 대칭이다.

**함정 4 — 베르트랑 정리가 닫힌 궤도를 보장하는 두 경우는 단지 우연이 아니다.** $V \propto r^2$(조화진동자)와 $V \propto -1/r$(중력)만이 **모든** 속박 궤도를 닫히게 만든다. 이 두 경우는 정확히 숨겨진 대칭(각각 $SU(3)$, $SO(4)$)을 가지는 두 경우다.

---

## ⚙️ 제1원리 유도

### 룽게–렌츠 벡터의 정의

$$\boxed{\vec A = \vec p \times \vec L - \mu k\,\hat r}$$

여기서 $\vec p = \mu\dot{\vec r}$, $\vec L = \vec r \times \vec p$, $k = Gm_1m_2$, $\hat r = \vec r/r$.

### $d\vec A/dt = 0$ 증명 ($1/r^2$ 힘에서만)

$$\frac{d\vec A}{dt} = \dot{\vec p} \times \vec L + \vec p \times \dot{\vec L} - \mu k\frac{d\hat r}{dt}$$

중심력이므로 $\dot{\vec L} = 0$, 따라서 두 번째 항이 사라진다. 운동 방정식 $\dot{\vec p} = -\frac{\mu k}{r^2}\hat r$를 대입:

$$\frac{d\vec A}{dt} = -\frac{\mu k}{r^2}\hat r \times \vec L - \mu k\frac{d\hat r}{dt}$$

$\frac{d\hat r}{dt}$를 계산한다. $\hat r = \vec r/r$이므로:

$$\frac{d\hat r}{dt} = \frac{\dot{\vec r}}{r} - \frac{\vec r\dot r}{r^2} = \frac{\dot{\vec r}}{r} - \frac{\hat r \dot r}{r}$$

$\vec p = \mu\dot{\vec r}$이고 $\vec L = \vec r \times \vec p$, $r^2\dot\theta = L/\mu$를 이용하면:

$$\hat r \times \vec L = \hat r \times (\vec r \times \vec p) = \vec r(\hat r \cdot \vec p) - \vec p(\hat r \cdot \vec r)$$

$\hat r \cdot \vec r = r$이고 $\hat r \cdot \vec p = \mu\dot r$이므로:

$$\hat r \times \vec L = \mu r\dot r\,\hat r - r\vec p$$

따라서:

$$-\frac{\mu k}{r^2}(\hat r \times \vec L) = -\frac{\mu^2 k\dot r}{r}\hat r + \frac{\mu k}{r}\vec p$$

한편:

$$-\mu k\frac{d\hat r}{dt} = -\frac{\mu k\dot{\vec r}}{r} + \frac{\mu k\dot r}{r}\hat r$$

$= -\frac{\mu k\vec p}{\mu r} + \frac{\mu k\dot r}{r}\hat r = -\frac{k\vec p}{r} + \frac{\mu k\dot r}{r}\hat r$

두 항을 더하면:

$$\frac{d\vec A}{dt} = \left(-\frac{\mu^2 k\dot r}{r} + \frac{\mu k\dot r}{r}\right)\hat r + \left(\frac{\mu k}{r} - \frac{k}{r}\right)\vec p$$

$= \frac{k\dot r}{r}(\mu - \mu)\hat r + \frac{k}{r}(\mu - 1)\vec p$

잠깐, 이 계산에서 일관된 단위/정의를 다시 확인하자. 표준 증명을 직접 적용한다.

**간결한 증명**: $\vec L = \mu\vec r \times \dot{\vec r}$로 정의할 때:

$$\frac{d}{dt}(\vec p \times \vec L) = \dot{\vec p} \times \vec L = \left(-\frac{\mu k}{r^3}\vec r\right) \times (\mu\vec r \times \dot{\vec r})$$

벡터 삼중적 $\vec a \times (\vec b \times \vec c) = \vec b(\vec a\cdot\vec c) - \vec c(\vec a\cdot\vec b)$를 이용:

$$= -\frac{\mu^2 k}{r^3}\left[\vec r(\vec r\cdot\dot{\vec r}) - \dot{\vec r}(\vec r\cdot\vec r)\right] = -\frac{\mu^2 k}{r^3}\left[r\dot r\,\vec r - r^2\dot{\vec r}\right]$$

$$= \mu^2 k\left[\frac{\dot{\vec r}}{r} - \frac{\dot r\,\vec r}{r^2}\right] = \mu^2 k\frac{d}{dt}\left(\frac{\vec r}{r}\right) = \mu k\frac{d}{dt}(\mu\hat r)$$

따라서:

$$\frac{d\vec A}{dt} = \frac{d}{dt}(\vec p \times \vec L) - \mu k\frac{d\hat r}{dt} = \mu k\frac{d\hat r}{dt} - \mu k\frac{d\hat r}{dt} = 0 \quad\square$$

이 소거는 오직 $F \propto 1/r^2$일 때만 성립한다. 다른 힘 법칙에서는 $\dot{\vec p} \times \vec L$의 계산이 달라져 소거가 이루어지지 않는다.

### 보존량의 대수 구조

$\vec A$, $\vec L$, $E$의 관계:

$$\vec A \cdot \vec L = 0 \quad (\vec A \perp \vec L)$$

$$|\vec A|^2 = \mu^2k^2 + 2\mu E L^2$$

독립 보존량: $E$(1개), $\vec L$(3개, 단 $L_z$가 보통 보존), $\vec A$(2개 독립 - $\vec A \cdot \vec L = 0$으로 하나 감소, $|\vec A|^2$은 $E, L$의 함수). 속박 케플러 문제의 상 공간은 5차원이고(에너지 곡면), 독립 보존량이 4+1 = 5개 → **완전 적분 가능**이고 심지어 과잉 대칭이다.

### $SO(4)$ 대칭과 타원이 닫히는 이유

스케일된 룽게–렌츠 벡터 $\vec M = \vec A / \sqrt{-2\mu E}$ (속박 상태 $E < 0$)를 도입하면, 포아송 괄호 관계는:

$$\{L_i, L_j\} = \epsilon_{ijk}L_k, \quad \{L_i, M_j\} = \epsilon_{ijk}M_k, \quad \{M_i, M_j\} = \epsilon_{ijk}L_k$$

이것은 정확히 $SO(4)$ 대수 $\mathfrak{so}(4) \cong \mathfrak{su}(2) \oplus \mathfrak{su}(2)$다. 따라서 케플러 문제의 대칭군은 실제로 $SO(4)$이며, $SO(3)$이 아니다. 이 여분 대칭이 타원의 긴 축 방향을 고정하고 세차를 막는다. $\square$

### $\vec A$와 타원 기하의 연결

근일점에서 $\vec r = r_{\rm min}\hat r$, $\vec p \perp \hat r$이므로:

$$\vec A = \vec p \times \vec L - \mu k\hat r = pL\hat r - \mu k\hat r = (pL - \mu k)\hat r$$

$\vec A$는 근일점 방향을 가리키고, $|\vec A| = \mu k e$ (이심률 $e$). 따라서 $e = |\vec A|/(\mu k)$.

### 베르트랑 정리

**정리**: 모든 속박 궤도가 닫히는 중심력은 $F \propto r$(조화진동자)와 $F \propto 1/r^2$(역제곱법칙) 두 경우뿐이다.

증명 개요: 원형 궤도 근방의 미소 요동이 주기 $T_r$(반지름 방향)와 $T_\theta$(각도 방향)를 갖는다. 궤도가 닫히려면 $T_r/T_\theta$가 유리수여야 한다. $F = -kr^{n-1}$ 근방 선형화에서 $T_r/T_\theta = 1/\sqrt{n+2}$. 이것이 **모든** 에너지에서 동일한 유리수여야 하는 조건이 $n = 1$(조화) 또는 $n = -2$(역제곱)만을 허용한다. 이 두 경우만이 추가 보존량(룽게–렌츠 또는 이와 유사한 벡터)을 가진다(→ L0 symmetry 심화).

---

## 🧪 실험·관측 증거

- **궤도 비세차**: GPS 위성 궤도는 수년간 동일한 타원을 그린다(다른 위성의 섭동이 없을 때). 룽게–렌츠 보존의 직접 관측.
- **수소 원자 스펙트럼**: 발머 계열의 에너지 준위가 $E_n = -13.6/n^2$ eV로 $l$에 무관한 것은 $SO(4)$ 대칭의 양자역학적 결과. 헬륨 이온 He⁺에서도 동일하게 성립.
- **파울리의 대수적 해**: 파울리(1926)는 슈뢰딩거 방정식을 풀기 전에 룽게–렌츠 연산자의 대수만으로 수소 원자 스펙트럼을 완전히 도출했다. 이것이 수소 문제에 $SO(4)$ 대칭이 있다는 첫 번째 명시적 증거다.
- **수성 세차 정밀 측정**: 현대 레이더 관측으로 수성 세차를 100년당 0.001″ 정밀도로 측정. 뉴턴 섭동(531.63″) + GR(42.98″) = 574.61″. 관측: 574.64 ± 0.25″.

---

## 🔬 경계

| 상황 | 룽게–렌츠 보존 파괴 |
|---|---|
| 다체 섭동 | 다른 행성들의 중력 → 타원 세차 |
| 편평한 물체 | 지구 적도 팽대부 → 위성 궤도 세차 |
| 일반 상대론 | 슈바르츠실트 보정 → 수성 43″/100년 |
| 양자 스핀 | 스핀-궤도 결합이 $l$ 축퇴를 깨뜨림 (미세 구조) |
| 정전기적 가림 | 다전자 원자의 유효 퍼텐셜은 정확히 $1/r$가 아님 |

---

## 🧬 횡단 원리

- **뇌터 정리**: $SO(4)$ 대칭 → 룽게–렌츠 벡터 보존. 이것이 뇌터 대응의 비자명한(non-obvious) 예다. 대칭이 시공간 대칭이 아닌 위상 공간 대칭이기 때문이다(→ L0 symmetry).
- **대수와 스펙트럼**: 파울리의 대수적 방법은 리 대수의 표현론으로 스펙트럼을 결정하는 방법의 원형이다. 각운동량 더하기, 딸림 표현(adjoint representation) 등이 모두 같은 맥락이다(→ L4).
- **포획 단면적**: 쌍곡선 궤도($E > 0$)에서의 룽게–렌츠 벡터는 $\vec A^2 = \mu^2k^2 + 2\mu E L^2 > \mu^2k^2$이며, 이것이 러더퍼드 산란 공식 유도에 활용된다(→ 06-scattering.md).
- **적분가능성**: 룽게–렌츠 보존은 케플러 문제를 *완전 적분가능*(completely integrable) 계로 만든다. 이것은 KAM 이론에서 가장 강한 안정성을 갖는 계다(→ ch6-integrability).

---

## 🪜 창발

룽게–렌츠 벡터는 두 가지 창발적 의미를 가진다.

1. **궤도 형태의 창발**: 3D 공간에서 $1/r^2$ 힘을 받는 입자의 3D 궤적이 평면 내 완벽한 타원으로 창발한다. 이는 단순히 닫힌 곡선이 아니라 이심률과 방향까지 보존되는 기하학적 구조다.

2. **원자 구조의 창발**: 수소 원자 에너지 준위의 $l$-독립성은 원자 스펙트럼의 규칙성(발머 계열의 정수 패턴)을 낳는다. 이 규칙성은 고전 룽게–렌츠 대칭의 양자역학적 창발이다.

---

## 📐 예측·반증

1. **이심률 벡터 방향**: 룽게–렌츠 벡터가 근일점을 향하므로, 이중성 관측에서 두 성분의 속도 곡선(radial velocity curve)이 비대칭이면 $\vec A$의 방향 변화, 즉 궤도 세차를 의미한다.
2. **수소 미세 구조 없는 축퇴**: $SO(4)$ 대칭이 깨지지 않으면 $2l+1$의 자기 준위 외에 $l$에 관한 추가 축퇴도 있어야 한다. 이것이 스핀-궤도 결합(미세 구조)을 무시한 수소 원자에서 정확히 관측된다.
3. **비인력 섭동 측정**: 한 별 주위를 도는 외계 행성 궤도의 타원 방향이 수천 년 동안 일정해야 한다. 다른 행성이 없는 단독 항성-행성 계에서 이것을 고정밀 측성(astrometry)으로 검증할 수 있다.

---

## 🤔 다음 질문

- 조화진동자 $V \propto r^2$의 숨겨진 대칭은 무엇인가? ($SU(3)$임을 보여라)
- $SO(4)$ 대칭을 명시적으로 4차원 공간의 각운동량으로 표현할 수 있는가? → 포앙카레 구면 위의 케플러 운동.
- 쌍곡선 케플러 문제($E > 0$)의 대칭군은 $SO(3,1)$이다. 이것이 러더퍼드 산란과 어떻게 연결되는가?
- 룽게–렌츠 벡터의 양자역학적 연산자는 무엇이며, 파울리는 이를 어떻게 이용했는가?(→ L4)

---

```
원리 요약
─────────
• 룽게–렌츠 벡터 A⃗ = p⃗ × L⃗ − μk r̂ 은 오직 F ∝ 1/r² 힘에서만 보존된다.
• A⃗의 보존은 케플러 궤도 타원의 방향(근일점 방향)이 고정됨을 의미하며,
  세차가 없는 닫힌 타원의 원인이다.
• 이 추가 보존량은 케플러 문제의 숨겨진 대칭 SO(4)를 반영한다.
• 베르트랑 정리에 의해 닫힌 궤도는 V ∝ r² 과 V ∝ −1/r 두 경우에만 존재한다.

경계 요약
─────────
• 다체 섭동, GR 보정, 양자 스핀 효과가 모두 SO(4) 대칭을 깨뜨린다.

창발 요약
─────────
• 미시적 1/r² 법칙에서 궤도의 기하학(완벽한 타원)과 원자 스펙트럼의 규칙성이 창발한다.
```

---

---

```
🧩 Principle — 룽게–렌츠 벡터 $\vec{A} = \vec{p}\times\vec{L} - \mu k\hat{r}$은 오직 $F \propto 1/r^2$ 힘에서만 보존되며, 그 대수 구조 $\{L_i, M_j\} = \epsilon_{ijk}M_k$, $\{M_i, M_j\} = \epsilon_{ijk}L_k$는 숨겨진 대칭군 $SO(4)$를 드러낸다.
🔬 Boundary  — 다체 섭동, 일반 상대론적 보정($\propto 1/r^3$ 항), 양자 스핀–궤도 결합, 다전자 원자의 가림 퍼텐셜 등 어떤 수정도 $SO(4)$ 대칭을 깨뜨려 타원 세차와 $l$-축퇴 해소를 낳는다.
🪜 Emergence — $1/r^2$ 법칙에서 닫힌 타원 궤도라는 기하학적 구조와 수소 원자 에너지 준위의 $l$-독립 축퇴(발머 계열의 정수 패턴)가 창발한다(→ L4 양자역학, → 06-scattering.md).
```

---

## 📝 연습문제

**문제 1 (기초)** 룽게–렌츠 벡터 $\vec A = \vec p \times \vec L - \mu k\hat r$에 대해 (a) $\vec A \cdot \vec L = 0$을 증명하라. (b) $|\vec A|^2 = \mu^2k^2 + 2\mu E L^2$을 유도하라.

<details>
<summary>해설</summary>

(a) $\vec A \cdot \vec L = (\vec p \times \vec L)\cdot\vec L - \mu k\hat r\cdot\vec L$. 스칼라 삼중적 $(\vec p \times \vec L)\cdot\vec L = \vec p\cdot(\vec L \times \vec L) = 0$. 또한 $\hat r \cdot \vec L = (\vec r/r)\cdot(\vec r \times \vec p) = 0$ (스칼라 삼중적에서 두 벡터가 같으면 0). 따라서 $\vec A \cdot \vec L = 0$. $\square$

(b) $|\vec A|^2 = |\vec p \times \vec L|^2 - 2\mu k\hat r\cdot(\vec p \times \vec L) + \mu^2k^2$.

$|\vec p \times \vec L|^2 = p^2L^2 - (\vec p\cdot\vec L)^2 = p^2L^2$ (왜냐하면 $\vec p\cdot\vec L = 0$, 중심력에서 $\vec p$는 궤도면에 있고 $\vec L$은 수직).

$\hat r\cdot(\vec p \times \vec L) = (\hat r \times \vec p)\cdot\vec L = \frac{1}{r}(\vec r \times \vec p)\cdot\vec L = \frac{L^2}{r}$.

따라서 $|\vec A|^2 = p^2L^2 - \frac{2\mu k L^2}{r} + \mu^2k^2 = L^2\left(\frac{p^2}{\mu} - \frac{2\mu k}{r}\cdot\frac{\mu}{\mu}\right)\cdot\mu + \mu^2k^2$.

더 직접적으로: $p^2L^2 = 2\mu L^2\left(\frac{p^2}{2\mu}\right) = 2\mu L^2\left(E + \frac{k}{r}\right)$이므로:
$|\vec A|^2 = 2\mu E L^2 + \frac{2\mu k L^2}{r} - \frac{2\mu k L^2}{r} + \mu^2k^2 = 2\mu E L^2 + \mu^2k^2$. $\square$

</details>

---

**문제 2 (심화)** 룽게–렌츠 벡터로부터 케플러 궤도 방정식 $r = p/(1+e\cos\theta)$를 유도하라. 여기서 $p = L^2/(\mu k)$, $e = |\vec A|/(\mu k)$.

<details>
<summary>해설</summary>

$\vec A \cdot \vec r = |\vec A|r\cos\theta$ (각도 $\theta$는 $\vec A$와 $\vec r$ 사이각).

한편 $\vec A \cdot \vec r = (\vec p \times \vec L - \mu k\hat r)\cdot\vec r = (\vec p \times \vec L)\cdot\vec r - \mu kr$.

$(\vec p \times \vec L)\cdot\vec r = \vec p\cdot(\vec L \times \vec r) = \vec p\cdot(-\vec r \times \vec L) = -\vec p\cdot(\vec r \times \vec L)$.

$\vec r \times \vec L = \vec r \times (\vec r \times \vec p) = \vec r(\vec r\cdot\vec p) - \vec p r^2$.

$\vec p \cdot (\vec r \times \vec L) = \vec p\cdot\vec r(\vec r\cdot\vec p) - p^2r^2$.

이 접근은 복잡하다. 더 직접적으로:

$(\vec p \times \vec L)\cdot\vec r = \det(\vec p,\vec L,\vec r) = \vec L\cdot(\vec r \times \vec p) = L^2$.

따라서 $\vec A\cdot\vec r = L^2 - \mu kr$이고:

$|\vec A|r\cos\theta = L^2 - \mu kr$

$r(\mu k + |\vec A|\cos\theta) = L^2$

$r = \frac{L^2/(\mu k)}{1 + (|\vec A|/\mu k)\cos\theta} = \frac{p}{1 + e\cos\theta}$ $\square$

</details>

---

**문제 3 (논문 비평)** 파울리(1926)는 행렬역학(하이젠베르크 공식화)을 이용해 슈뢰딩거 방정식 없이 수소 원자의 에너지 준위를 유도했다. 이 접근의 핵심 아이디어는 룽게–렌츠 연산자 $\hat{\vec M} = \frac{1}{2\mu}(\hat{\vec p}\times\hat{\vec L} - \hat{\vec L}\times\hat{\vec p}) - k\hat r^{-1}\hat{\vec r}$의 대수 관계를 이용하는 것이다. 이 역사적 성취의 물리적 의미와 방법론적 중요성을 논하라.

<details>
<summary>해설</summary>

물리적 의미: 파울리는 좌표 표현(파동함수)이 아닌 순수 대수(교환자 관계)만으로 양자계의 스펙트럼을 결정했다. 이는 관측 가능량(행렬)의 대수 구조가 스펙트럼 정보를 완전히 담고 있음을 보인 것이다. 구체적으로, $[\hat L_i, \hat M_j] = i\hbar\epsilon_{ijk}\hat M_k$와 $[\hat M_i, \hat M_j] = -i\hbar\frac{2H}{\mu}\epsilon_{ijk}\hat L_k$에서, 에너지 곡면 위에서 $\hat N_i^\pm = (\hat L_i \pm \hat M_i\sqrt{-\mu/(2H)})/2$로 정의하면 두 독립적인 $SU(2)$ 대수를 얻는다. 각 $SU(2)$의 카시미르(Casimir)에서 $E_n = -\mu k^2/(2\hbar^2 n^2)$.

방법론적 중요성: (1) 대칭 대수로 스펙트럼 결정 — 이후 입자 물리에서 표준이 된 방법의 원형. (2) 좌표 표현 불필요 — 힐베르트 공간 구조를 추상적으로 다룰 수 있음을 최초로 보임. (3) 고전-양자 대응의 구체적 예 — 고전 룽게–렌츠 벡터의 양자화가 직접적으로 의미 있음. (4) 리 대수 표현론의 물리 응용 — 후에 겔만의 팔중도(Eightfold Way)로 이어진 방법론의 출발점.

</details>

---

## 🧮 수치 실험

### 실험 1 — 룽게–렌츠 벡터 보존 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt

def kepler_rhs(state, GM=1.0):
    x, y, vx, vy = state
    r = np.sqrt(x**2 + y**2)
    return np.array([vx, vy, -GM*x/r**3, -GM*y/r**3])

def rk4(state, dt, **kwargs):
    k1 = kepler_rhs(state, **kwargs)
    k2 = kepler_rhs(state + 0.5*dt*k1, **kwargs)
    k3 = kepler_rhs(state + 0.5*dt*k2, **kwargs)
    k4 = kepler_rhs(state + dt*k3, **kwargs)
    return state + dt*(k1 + 2*k2 + 2*k3 + k4)/6

# 타원 궤도 초기 조건 (e=0.6)
mu = 1.0; k = 1.0; e = 0.6
r0 = 1 - e  # 근일점
v0 = np.sqrt(k*(1+e)/(mu*r0*(1-e+e)))  # 근일점 속도 수정
# 더 정확한 근일점 속도: v = sqrt(k(1+e)/(mu*r0)) 는 잘못됨
# 올바른 공식: v_peri = L/r_min, L = sqrt(mu*k*p), p = a(1-e²)
# E = -k/(2a), a = ?
# 간단히: 단위 체계에서 a=1, k=mu=1로 설정
a = 1.0
r_peri = a*(1 - e)
r_apo  = a*(1 + e)
# 비리알 정리: E = -1/(2a) = -k/(2a)
E = -k/(2*a)
# L² = mu*k*a*(1-e²)
L = np.sqrt(mu*k*a*(1-e**2))
v_peri = L / (mu * r_peri)

state = np.array([r_peri, 0.0, 0.0, v_peri])
dt = 1e-3
N = int(100 / dt)

traj = np.zeros((N, 4))
traj[0] = state
for i in range(N-1):
    traj[i+1] = rk4(traj[i], dt)

x, y, vx, vy = traj[:,0], traj[:,1], traj[:,2], traj[:,3]

# 룽게-렌츠 벡터: A = p × L - μk r̂
# 2D에서 L = μ(x*vy - y*vx)ẑ
Lz = mu*(x*vy - y*vx)
r  = np.sqrt(x**2 + y**2)
# p × L (2D, L=Lzẑ): (px,py) × (0,0,Lz) = (py*Lz, -px*Lz)
px, py = mu*vx, mu*vy
Ax = py*Lz - mu*k*(x/r)
Ay = -px*Lz - mu*k*(y/r)

t = np.arange(N)*dt
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

axes[0].plot(x, y, lw=0.5)
axes[0].plot(0,0,'ko',ms=6)
quiver_idx = [0, N//4, N//2, 3*N//4]
for qi in quiver_idx:
    axes[0].annotate('', xy=(x[qi]+Ax[qi]*0.3, y[qi]+Ay[qi]*0.3),
                     xytext=(x[qi],y[qi]),
                     arrowprops=dict(arrowstyle='->', color='red', lw=1.5))
axes[0].set_aspect('equal')
axes[0].set_title('궤도와 룽게–렌츠 벡터 방향')

axes[1].plot(t, Ax, label='$A_x$')
axes[1].plot(t, Ay, label='$A_y$', ls='--')
axes[1].set_xlabel('시간')
axes[1].set_ylabel('$A$ 성분')
axes[1].set_title(f'룽게–렌츠 성분 (편차: {Ax.std():.2e})')
axes[1].legend()

A_mag = np.sqrt(Ax**2 + Ay**2)
axes[2].plot(t, A_mag)
axes[2].axhline(mu*k*e, color='red', ls='--', label=f'이론값 $\\mu k e$ = {mu*k*e:.4f}')
axes[2].set_xlabel('시간')
axes[2].set_ylabel('$|\\vec A|$')
axes[2].set_title('룽게–렌츠 크기 보존')
axes[2].legend()

plt.tight_layout()
plt.savefig('runge_lenz_conservation.png', dpi=150)
plt.show()
```

### 실험 2 — 섭동에 의한 세차와 룽게–렌츠 파괴

```python
import numpy as np
import matplotlib.pyplot as plt

def pert_kepler_rhs(state, GM=1.0, eps=0.01):
    """F = -GM/r² + eps/r³ 섭동 (GR 근사)"""
    x, y, vx, vy = state
    r = np.sqrt(x**2 + y**2)
    F_r = -GM/r**2 + eps/r**3
    ax = F_r * x/r
    ay = F_r * y/r
    return np.array([vx, vy, ax, ay])

def rk4_pert(state, dt, eps):
    k1 = pert_kepler_rhs(state, eps=eps)
    k2 = pert_kepler_rhs(state + 0.5*dt*k1, eps=eps)
    k3 = pert_kepler_rhs(state + 0.5*dt*k2, eps=eps)
    k4 = pert_kepler_rhs(state + dt*k3, eps=eps)
    return state + dt*(k1 + 2*k2 + 2*k3 + k4)/6

e = 0.5; a = 1.0; mu = 1.0; k = 1.0
r_peri = a*(1-e)
L = np.sqrt(mu*k*a*(1-e**2))
v_peri = L/(mu*r_peri)
state0 = np.array([r_peri, 0.0, 0.0, v_peri])

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

for eps, color, label in [(0.0, 'C0', '순수 케플러 ($\\epsilon=0$)'),
                           (0.05, 'C1', '섭동 ($\\epsilon=0.05$)')]:
    state = state0.copy()
    dt = 1e-3
    N = int(50/dt)
    xs, ys = [state[0]], [state[1]]
    for _ in range(N):
        state = rk4_pert(state, dt, eps)
        xs.append(state[0]); ys.append(state[1])
    axes[0].plot(xs, ys, color=color, lw=0.3, label=label)

axes[0].plot(0,0,'ko',ms=6)
axes[0].set_aspect('equal')
axes[0].set_xlim(-2,2); axes[0].set_ylim(-2,2)
axes[0].set_title('섭동에 의한 궤도 세차')
axes[0].legend()

# 룽게-렌츠 방향 추적
state = state0.copy()
dt = 1e-3
N = int(100/dt)
A_angle = []
t_arr = []
for i in range(N):
    x, y, vx, vy = state
    r = np.sqrt(x**2+y**2)
    Lz = mu*(x*vy - y*vx)
    px, py = mu*vx, mu*vy
    Ax = py*Lz - mu*k*(x/r)
    Ay = -px*Lz - mu*k*(y/r)
    A_angle.append(np.arctan2(Ay, Ax)*180/np.pi)
    t_arr.append(i*dt)
    state = rk4_pert(state, dt, eps=0.05)

axes[1].plot(t_arr, A_angle, lw=0.5, color='C1')
axes[1].set_xlabel('시간')
axes[1].set_ylabel('$\\vec A$ 방향 (도)')
axes[1].set_title('룽게–렌츠 벡터 방향: 세차 측정')
plt.tight_layout()
plt.savefig('precession_runge_lenz.png', dpi=150)
plt.show()
```

### 실험 3 — 베르트랑 정리: 멱함수 힘의 궤도 닫힘 여부

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

mu = 1.0; L = 1.0; k = 1.0

def binet(y, theta, n):
    u, du = y
    # F = -k/r^n = -k u^n (n>0: 인력)
    rhs = mu*k*u**(n-2)/L**2
    return [du, rhs - u]

theta = np.linspace(0, 20*np.pi, 20000)
y0 = [1.0, 0.0]

fig, axes = plt.subplots(1, 4, figsize=(16, 4), subplot_kw={'projection':'polar'})
cases = [(2, '역제곱 $n=2$\n닫힌 타원'), (1, 'n=1\n닫히지 않음'),
         (3, 'n=3\n발산'), (-1, 'n=−1 (조화)\n닫힌 타원')]

for ax, (n, title) in zip(axes, cases):
    try:
        sol = odeint(binet, y0, theta, args=(n,), rtol=1e-8)
        u_sol = sol[:, 0]
        mask = (u_sol > 0) & (u_sol < 20)
        r_sol = np.where(mask, 1.0/u_sol, np.nan)
        ax.plot(theta, r_sol, lw=0.5)
    except:
        ax.text(0.5, 0.5, '발산', transform=ax.transAxes, ha='center')
    ax.set_title(title, pad=10, fontsize=9)

plt.suptitle('베르트랑 정리: $n=2$와 $n=-1$만 닫힌 궤도', y=1.02)
plt.tight_layout()
plt.savefig('bertrand_theorem.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 중심력 문제](./02-central-force.md) · [🏠 README](../README.md) · [다음: 강체 운동학 ▶](./04-rigid-body-kinematics.md)

</div>
