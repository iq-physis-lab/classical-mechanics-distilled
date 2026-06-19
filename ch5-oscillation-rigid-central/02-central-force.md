# 02. 중심력 문제

*이체 문제가 환산질량 하나의 일체 문제로 붕괴하고, 각운동량 보존이 운동을 영원히 평면에 가두는 방식.*

---

## 🎯 핵심 질문

두 물체가 질량 중심을 잇는 방향으로만 힘을 주고받을 때(중심력), 계의 운동은 어떻게 완전히 풀리는가? 특히 **비네 방정식(Binet equation)**이 어떻게 임의의 중심력 법칙에 대한 궤도 방정식으로 기능하는가?

---

## 🌍 어디서 나타나나

- **천체역학**: 행성-태양, 달-지구, 이중성(binary star) 계. 케플러 법칙의 수학적 기반.
- **원자물리**: 수소 원자의 보어 모델과 슈뢰딩거 방정식 모두 중심력 환경에서 출발한다. 각운동량 양자수 $l$은 고전 $L$의 직접 대응물이다(→ L4).
- **입자 물리**: 러더퍼드 산란 실험(→ 06-scattering.md)은 쿨롱 중심력의 고전적 분석으로 핵의 존재를 발견했다.
- **분자 결합**: 이원자 분자의 회전–진동 스펙트럼은 환산질량을 사용한 중심력 모델에서 이해된다(→ 01-small-oscillations-normal-modes.md).
- **은하 역학**: 구형 대칭 은하 퍼텐셜 안의 별의 궤도는 유효 퍼텐셜 방법으로 분류된다(→ L3).

---

## 🔍 직관의 함정

**함정 1 — 이체 문제가 일체 문제다.** 두 물체가 상호작용하므로 6개의 자유도가 필요해 보인다. 그러나 질량 중심의 등속 운동 3자유도를 제거하면, 실제로는 환산질량 $\mu$의 단일 입자 문제 3개의 자유도만 남는다.

**함정 2 — 퍼텐셜이 $r$에만 의존하면 자동으로 평면 운동이다.** $\vec L = \vec r \times \vec p$가 보존되고 $\vec r \cdot \vec L = 0$이므로 $\vec r$은 $\vec L$에 수직인 고정 평면에 있다. 3D 문제가 2D로 줄어든다.

**함정 3 — 유효 퍼텐셜의 원심력 항은 실제 힘이 아니다.** $L^2/(2\mu r^2)$는 회전 좌표계에서 보이는 원심력 퍼텐셜로, 비관성 좌표계의 허구적 기여다. 그러나 $r$ 방향 에너지 보존 방정식에서 실제 퍼텐셜과 동일하게 취급된다.

**함정 4 — 원형 궤도가 안정적이라고 보장되지 않는다.** 원형 궤도는 $dV_{\rm eff}/dr = 0$의 해이지만, 안정성은 $d^2V_{\rm eff}/dr^2 > 0$을 별도로 확인해야 한다. 이것이 베르트랑 정리의 핵심 문제다(→ 03-kepler-runge-lenz.md).

---

## ⚙️ 제1원리 유도

### 이체 → 일체 환산

질량 $m_1$, $m_2$의 두 물체, 위치 $\vec r_1$, $\vec r_2$. 라그랑지안:

$$L = \frac{1}{2}m_1\dot{\vec r}_1^2 + \frac{1}{2}m_2\dot{\vec r}_2^2 - V(|\vec r_1 - \vec r_2|)$$

질량 중심 $\vec R = (m_1\vec r_1 + m_2\vec r_2)/M$ $(M = m_1 + m_2)$와 상대 좌표 $\vec r = \vec r_1 - \vec r_2$로 변환하면:

$$L = \underbrace{\frac{1}{2}M\dot{\vec R}^2}_{\text{CM 자유 운동}} + \underbrace{\frac{1}{2}\mu\dot{\vec r}^2 - V(r)}_{\text{상대 운동}}$$

여기서 **환산질량(reduced mass)**:

$$\mu = \frac{m_1 m_2}{m_1 + m_2}$$

CM 좌표 $\vec R$은 자유 입자이므로 무시. 이후 $\mu$를 "질량"으로 가진 단일 입자 문제를 풀면 된다. $\square$

### 각운동량 보존과 평면 운동

$$\vec\tau = \vec r \times \vec F = \vec r \times f(r)\hat r = 0$$

따라서 $\dot{\vec L} = 0$, 즉 $\vec L = \vec r \times \mu\dot{\vec r} = \text{const}$. $\vec r \perp \vec L$이므로 $\vec r$은 $\vec L$에 수직인 고정 평면에 한정된다.

극좌표 $(r, \theta)$를 이 평면에 도입하면:

$$L = \frac{1}{2}\mu(\dot r^2 + r^2\dot\theta^2) - V(r)$$

$\theta$는 무시 좌표(cyclic coordinate)이므로 켤레 운동량 $L \equiv \mu r^2\dot\theta$가 보존된다(**면적 속도 보존** = 케플러 제2법칙).

### 유효 퍼텐셜

에너지 보존:

$$E = \frac{1}{2}\mu\dot r^2 + \underbrace{\frac{L^2}{2\mu r^2} + V(r)}_{V_{\rm eff}(r)}$$

**유효 퍼텐셜**:

$$\boxed{V_{\rm eff}(r) = V(r) + \frac{L^2}{2\mu r^2}}$$

이를 통해 3D 중심력 문제가 1D 포텐셜 우물 문제로 환원된다. 전환점 $r_{\rm min}$, $r_{\rm max}$는 $E = V_{\rm eff}(r)$의 해이다.

### 비네 방정식 유도

$u \equiv 1/r$, $L = \mu r^2\dot\theta$에서 $\dot\theta = Lu^2/\mu$. 시간 미분과 $\theta$ 미분의 관계:

$$\dot r = \frac{dr}{dt} = \frac{dr}{d\theta}\dot\theta = -\frac{1}{u^2}\frac{du}{d\theta}\cdot\frac{Lu^2}{\mu} = -\frac{L}{\mu}\frac{du}{d\theta}$$

$$\ddot r = -\frac{L}{\mu}\frac{d^2u}{d\theta^2}\dot\theta = -\frac{L^2u^2}{\mu^2}\frac{d^2u}{d\theta^2}$$

반지름 방향 운동 방정식 $\mu(\ddot r - r\dot\theta^2) = F(r)$에 대입:

$$\mu\left(-\frac{L^2u^2}{\mu^2}\frac{d^2u}{d\theta^2} - \frac{1}{u}\cdot\frac{L^2u^4}{\mu^2}\right) = F(1/u)$$

정리하면:

$$\boxed{\frac{d^2u}{d\theta^2} + u = -\frac{\mu}{L^2u^2}F(1/u)}$$

이것이 **비네 방정식**이다. $F$를 알면 $u(\theta)$로부터 직접 궤도를 얻는다. $\square$

### 케플러 문제: 중력 해

$F(r) = -k/r^2$, 즉 $F(1/u) = -ku^2$ ($k = Gm_1m_2$). 비네 방정식:

$$\frac{d^2u}{d\theta^2} + u = \frac{\mu k}{L^2} \equiv A$$

이는 상수 강제항이 있는 단순 조화진동자다. 일반해:

$$u = A + B\cos(\theta - \theta_0)$$

즉:

$$\frac{1}{r} = \frac{\mu k}{L^2}\left(1 + e\cos\theta\right) \quad \Rightarrow \quad r = \frac{p}{1 + e\cos\theta}$$

반직통(semi-latus rectum) $p = L^2/(\mu k)$, 이심률 $e = BL^2/(\mu k)$.

- $e < 1$: 타원 (속박 궤도, $E < 0$)
- $e = 1$: 포물선 ($E = 0$)
- $e > 1$: 쌍곡선 ($E > 0$)

이것이 **케플러 제1법칙**이다. 이심률과 에너지의 관계:

$$e = \sqrt{1 + \frac{2EL^2}{\mu k^2}}$$

---

## 🧪 실험·관측 증거

- **케플러 법칙**: 화성 궤도의 이심률 $e = 0.093$, 주기 686.97일. 뉴턴 중력 이론 예측과 수백년 간 일치.
- **수성 세차**: 뉴턴 중심력 이론은 100년당 531″의 세차를 예측하지만, 관측은 574″다. 43″의 차이는 일반 상대론으로 설명된다 — 중심력 이론의 정밀 경계를 보여준다.
- **이중성 주기 측정**: 쌍성계 PSR B1913+16의 궤도 주기 감소(7.75시간 → 중력파 방출)는 케플러 역학 + 일반 상대론으로 정확히 예측된다. 헐스-테일러 노벨상(1993).
- **보이저 플라이바이**: 나사의 행성 비행 경로 계산은 수치 $N$-체 중심력 적분에 기반하며, 오차는 수천 km 여행에서 수십 km 이내다.

---

## 🔬 경계

| 상황 | 중심력 적용 한계 |
|---|---|
| 3체 이상 | 일반적으로 해석해 없음(카오스 가능). 섭동론 적용 |
| 상대론적 속도 | 중력은 슈바르츠실트 기하로 대체; $F \propto 1/r^2$ 수정 |
| 확장 물체 | 쌍극·사중극 모멘트 → 비중심력 항 추가 |
| 양자 영역 | 퍼텐셜은 같지만 파동함수 해석 필요(→ L4) |

---

## 🧬 횡단 원리

- **대칭 → 보존법칙**: 회전 대칭(SO(3)) → 각운동량 보존. 뇌터 정리의 직접 적용(→ L0 symmetry).
- **유효 퍼텐셜 방법**: 동일한 기법이 블랙홀 주변 광자 궤도($V_{\rm eff}$ 최대값에서 광자구), 핵 퍼텐셜의 bound state 분석에 쓰인다(→ L3, L4).
- **면적 속도**: 중심력의 면적 속도 보존 ↔ 단순히 각운동량 보존의 기하학적 표현이다.
- **비네 방정식**: 역 제곱 법칙이 아닌 임의의 $F(r)$에도 적용 가능. 예: $F \propto r$이면 타원이지만 초점이 다른 위치에 있다(조화진동자 → 타원, 닫힌 궤도: 베르트랑 정리의 두 번째 경우).

---

## 🪜 창발

이체 문제에서 창발하는 구조:

1. **원뿔곡선의 보편성**: 중력이라는 물리 법칙 하나에서 타원·포물선·쌍곡선이라는 세 가지 기하학적 구조가 에너지에 따라 자연히 분기한다.
2. **안정적 속박 궤도**: 음의 에너지 + $1/r^2$ 힘이라는 두 조건만으로 수십억 년 동안 지속되는 행성 궤도가 가능해진다.
3. **천문학적 시계**: 케플러 주기 $T^2 \propto a^3$은 중력 법칙에서 창발하는 천체역학적 규칙성이다.

---

## 📐 예측·반증

1. **케플러 제3법칙**: 태양계 모든 행성에 대해 $T^2/a^3 = 4\pi^2/(GM_\odot)$. 이심률에 무관하게 성립해야 한다. 어긋나면 $F \propto 1/r^2$이 아니다.
2. **이심률과 에너지**: $e = \sqrt{1 + 2EL^2/(\mu k^2)}$이므로 $E$, $L$, $e$를 독립적으로 측정해 일치를 확인할 수 있다.
3. **수치 비행 경로**: 뉴턴 중심력 시뮬레이션으로 예측한 카시니 탐사선 토성 도착 시각과 실제 도착 시각의 차이 → 이론 검증의 최고 정밀도 시험.

---

## 🤔 다음 질문

- $1/r^2$ 힘만이 닫힌 궤도를 주는가? → 베르트랑 정리(→ 03-kepler-runge-lenz.md).
- 룽게–렌츠 벡터는 왜 보존되며, 타원 궤도의 닫힘과 어떻게 연결되는가?
- 섭동이 가해지면(예: 달에 의한 지구 궤도 교란) 오차는 어떻게 누적되는가? → 천체역학 섭동론.
- $V_{\rm eff}$의 최솟값이 없는 중심력(예: 인력 $1/r^3$)에서는 어떤 일이 벌어지는가? → 나선형 추락(spiral infall).

---

```
원리 요약
─────────
• 이체 중심력 문제는 환산질량 μ = m₁m₂/(m₁+m₂)의 일체 문제로 정확히 환원된다.
• 각운동량 보존이 운동을 고정 평면으로 제한하고, 유효 퍼텐셜 Veff = V(r) + L²/(2μr²)이 
  반지름 방향 운동을 지배한다.
• 비네 방정식 d²u/dθ² + u = −μF(1/u)/(L²u²)은 임의의 중심력에 대한 궤도 방정식이다.
• F = −k/r²(중력)에서 해는 원뿔곡선이고, 에너지가 이심률을 결정한다.

경계 요약
─────────
• 3체 이상, 상대론적 속도, 비구형 물체, 양자 영역에서는 단순 중심력 분석이 수정된다.

창발 요약
─────────
• 단순한 힘 법칙 하나에서 행성 궤도의 기하학(타원)과 천문학적 규칙성(케플러 법칙)이 창발한다.
```

---

---

```
🧩 Principle — 이체 중심력 문제는 환산질량 $\mu = m_1m_2/(m_1+m_2)$의 일체 문제로 정확히 환원되고, 각운동량 보존이 운동을 고정 평면으로 제한하며 비네 방정식 $\frac{d^2u}{d\theta^2} + u = -\frac{\mu}{L^2u^2}F(1/u)$이 임의의 궤도를 결정한다.
🔬 Boundary  — 3체 이상, 상대론적 속도($v \sim c$), 비구형 질량 분포, 또는 양자 영역($\lambda_{dB} \sim r$)에서 순수 중심력 분석은 수정되거나 붕괴한다.
🪜 Emergence — 단순한 $F \propto 1/r^2$ 법칙에서 타원·포물선·쌍곡선이라는 기하학적 구조와 케플러 제3법칙 $T^2 \propto a^3$이라는 천문학적 규칙성이 창발한다(→ 03-kepler-runge-lenz.md, → L4 원자구조).
```

---

## 📝 연습문제

**문제 1 (기초)** 원형 궤도의 안정성 조건을 유효 퍼텐셜로부터 유도하고, 멱함수 퍼텐셜 $V(r) = -k/r^n$에 대해 안정 원형 궤도가 존재하는 $n$의 범위를 구하라.

<details>
<summary>해설</summary>

원형 궤도 반지름 $r_0$는 $V'_{\rm eff}(r_0) = 0$으로 결정된다:
$$V'(r_0) = \frac{L^2}{\mu r_0^3}$$
$V = -k/r^n$이면 $nk/r_0^{n+1} = L^2/(\mu r_0^3)$이므로 $r_0 = (n\mu k/L^2)^{1/(2-n)}$ ($n \neq 2$).

안정성: $V''_{\rm eff}(r_0) > 0$이어야 한다. $V''_{\rm eff} = V'' + 3L^2/(\mu r^4)$를 계산하면 안정 조건은 $n < 2$다. 즉 $n = 1$(중력, 쿨롱)과 $n = -1$(선형 회복력) 등에서 원형 궤도가 안정하다. $n \geq 2$이면 불안정 — 특히 $n = 3$이면 나선형 추락이 발생한다.

</details>

---

**문제 2 (심화)** 지구-달 계에서 지구를 균일한 구로 근사하고, 달의 궤도를 타원으로 취급하라. (a) 달의 이심률 $e = 0.0549$와 장반축 $a = 3.844 \times 10^8$ m로부터 환산질량 계산 없이 케플러 제3법칙을 이용해 달의 공전 주기를 예측하고 실제 값 27.32일과 비교하라. (b) 면적 속도가 일정하다는 사실로부터 달이 근지점과 원지점에서의 속도 비를 구하라.

<details>
<summary>해설</summary>

(a) $T^2 = 4\pi^2 a^3/(GM_E)$, $GM_E = 3.986 \times 10^{14}$ m³/s²:
$$T = 2\pi\sqrt{\frac{(3.844\times10^8)^3}{3.986\times10^{14}}} = 2.36\times10^6 \text{ s} \approx 27.3 \text{ d}$$
실제 값 27.32일과 0.07% 이내로 일치.

(b) 면적 속도 보존: $r_{\rm min}v_{\rm max} = r_{\rm max}v_{\rm min}$ (각운동량 = $\mu r v_\perp$ = const, 전환점에서 $v_r = 0$이므로 $v = v_\perp$). $r_{\rm min} = a(1-e)$, $r_{\rm max} = a(1+e)$이므로:
$$\frac{v_{\rm max}}{v_{\rm min}} = \frac{r_{\rm max}}{r_{\rm min}} = \frac{1+e}{1-e} = \frac{1.0549}{0.9451} \approx 1.116$$
달은 근지점에서 원지점보다 약 11.6% 빠르게 움직인다.

</details>

---

**문제 3 (논문 비평)** 수성의 근일점 세차는 고전 중심력 이론으로 100년당 531″를 예측하지만 관측값은 574″다. 43″의 잉여 세차를 설명하기 위해 르베리에는 19세기에 태양과 수성 사이에 "불칸(Vulcan)"이라는 행성의 존재를 제안했다. 이 제안이 왜 과학적으로 합리적이었는지, 그리고 아인슈타인의 일반 상대론이 어떻게 불칸 없이도 이를 설명하는지 서술하라. 또한 이 사례가 "이론의 예측 실패 → 새 물체 제안 vs. 이론 자체 수정" 사이의 과학철학적 선택을 어떻게 예시하는지 논하라.

<details>
<summary>해설</summary>

합리성: 르베리에는 이미 천왕성 궤도 이상으로부터 해왕성의 위치를 정확히 예측(1846)했다. 같은 방법을 수성에 적용해 섭동 행성을 가정하는 것은 방법론적으로 일관성이 있었다.

일반 상대론적 설명: 슈바르츠실트 기하에서 $F_{\rm eff} \approx -k/r^2[1 + (2k/c^2r) + \cdots]$로 보정된다. 이 추가항이 준방사 방향 운동 방정식에서 비네 방정식을 수정해 궤도가 완전히 닫히지 않고 한 공전마다 $\Delta\phi_{\rm GR} = 6\pi GM/(c^2 a(1-e^2))$만큼 세차한다. 수성에 대해 계산하면 43.0″/100년으로 정확히 일치.

철학적 논점: 라카토슈의 '과학 연구 프로그램' 관점에서, 뉴턴 역학의 "딱딱한 핵(hard core)"(역제곱 법칙 + 만유인력)을 지키기 위해 보조 가설(불칸)을 도입하는 것은 "퇴행적(degenerating)" 프로그램의 특징이다. 반면 아인슈타인은 핵 자체를 교체했다. 새 이론이 구 이론의 성공을 모두 설명하면서 추가 현상도 예측하면(수성 세차 + 빛의 굴절 등) "진보적(progressive)" 프로그램으로 평가된다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 유효 퍼텐셜과 궤도 분류

```python
import numpy as np
import matplotlib.pyplot as plt

mu = 1.0
k  = 1.0   # F = -k/r^2
L  = 1.0   # 각운동량

r = np.linspace(0.1, 5.0, 500)
V_grav  = -k / r
V_cent  = L**2 / (2 * mu * r**2)
V_eff   = V_grav + V_cent

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

ax = axes[0]
ax.plot(r, V_grav, label='$-k/r$ (중력)', ls='--')
ax.plot(r, V_cent, label='$L^2/(2\\mu r^2)$ (원심력)', ls='-.')
ax.plot(r, V_eff,  label='$V_{\\rm eff}$', lw=2)
for E, label in [(-0.5, '$E < 0$ (속박, 타원)'),
                 (0.0,  '$E = 0$ (포물선)'),
                 (0.3,  '$E > 0$ (쌍곡선)')]:
    ax.axhline(E, ls=':', alpha=0.7, label=label)
ax.set_ylim(-2, 2)
ax.set_xlabel('r')
ax.set_ylabel('에너지')
ax.set_title('유효 퍼텐셜과 궤도 분류')
ax.legend(fontsize=8)
ax.grid(True, alpha=0.3)

# 실제 궤도 그리기
ax2 = axes[1]
theta = np.linspace(0, 2*np.pi, 1000)
p = L**2 / (mu * k)
for E, color, label in [(-0.5, 'C0', '타원 e=0.5'),
                         (0.0,  'C1', '포물선 e=1'),
                         (0.5,  'C2', '쌍곡선 e≈1.4')]:
    e = np.sqrt(1 + 2*E*L**2 / (mu * k**2))
    # 속박 궤도는 전체 원, 그 외는 일부
    if e < 1:
        th = theta
    else:
        # 쌍곡선: cos(theta) < 1/e인 범위만
        th = theta[np.abs(np.cos(theta)) < 0.99/e]
    r_orb = p / (1 + e * np.cos(th))
    x = r_orb * np.cos(th)
    y = r_orb * np.sin(th)
    ax2.plot(x, y, color=color, label=f'{label} ($e$={e:.2f})', lw=2)
ax2.plot(0, 0, 'ko', ms=8, label='중심력 중심')
ax2.set_aspect('equal')
ax2.set_xlim(-3, 5); ax2.set_ylim(-4, 4)
ax2.set_title('케플러 궤도: 원뿔곡선')
ax2.legend(fontsize=8)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('central_force_orbits.png', dpi=150)
plt.show()
```

### 실험 2 — 비네 방정식 수치 적분: 임의의 중심력

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

mu = 1.0
L  = 1.0

def binet_rhs(u_state, theta, n):
    """비네 방정식 우변: F(r) = -k/r^n"""
    u, du = u_state
    k = 1.0
    # F(1/u) = -k * u^n
    rhs = mu * k * u**n / L**2
    return [du, rhs - u]

theta = np.linspace(0, 8*np.pi, 5000)
u0 = [1.0, 0.0]  # 초기 r=1, dr/dθ=0

fig, axes = plt.subplots(1, 3, figsize=(15, 5), subplot_kw={'projection': 'polar'})
for ax, n, title in zip(axes, [2, 1, 3],
                         ['$F\\propto 1/r^2$ (케플러)', '$F\\propto 1/r$ (로그?)', '$F\\propto 1/r^3$ (불안정)']):
    sol = odeint(binet_rhs, u0, theta, args=(n,))
    u_sol = sol[:, 0]
    valid = u_sol > 0
    r_sol = np.where(valid, 1.0/u_sol, np.nan)
    ax.plot(theta, r_sol, lw=1)
    ax.set_title(title, pad=15)
    ax.set_ylim(0, min(10, np.nanmax(r_sol)*1.2))

plt.suptitle('비네 방정식: 다양한 중심력의 궤도', y=1.02)
plt.tight_layout()
plt.savefig('binet_equation_orbits.png', dpi=150)
plt.show()
```

### 실험 3 — 면적 속도 보존 검증

```python
import numpy as np
import matplotlib.pyplot as plt

# 4차 룽게-쿠타로 케플러 문제 수치 적분
def kepler_rhs(state, GM=1.0):
    x, y, vx, vy = state
    r = np.sqrt(x**2 + y**2)
    ax = -GM * x / r**3
    ay = -GM * y / r**3
    return np.array([vx, vy, ax, ay])

def rk4_step(state, dt, **kwargs):
    k1 = kepler_rhs(state, **kwargs)
    k2 = kepler_rhs(state + 0.5*dt*k1, **kwargs)
    k3 = kepler_rhs(state + 0.5*dt*k2, **kwargs)
    k4 = kepler_rhs(state + dt*k3, **kwargs)
    return state + dt*(k1 + 2*k2 + 2*k3 + k4)/6

# 타원 궤도: e=0.5, a=1
e = 0.5
state = np.array([1 - e, 0.0, 0.0, np.sqrt((1+e)/(1-e))])
dt = 0.001
N_steps = int(2*np.pi / dt * 1.5)

states = [state]
for _ in range(N_steps):
    state = rk4_step(state, dt)
    states.append(state)

states = np.array(states)
x, y = states[:,0], states[:,1]
vx, vy = states[:,2], states[:,3]

# 면적 속도 L/2 = (r × v)/2
Lz = x*vy - y*vx  # z 성분 각운동량 (단위 질량)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))
t_arr = np.arange(len(x)) * dt
axes[0].plot(x, y, lw=0.5)
axes[0].plot(0, 0, 'ko', ms=8)
axes[0].set_aspect('equal')
axes[0].set_title('케플러 타원 궤도 ($e=0.5$)')
axes[0].set_xlabel('x'); axes[0].set_ylabel('y')

axes[1].plot(t_arr, Lz, lw=1, color='C2')
axes[1].axhline(Lz[0], color='red', ls='--', label=f'초기값 $L_z$ = {Lz[0]:.6f}')
axes[1].set_ylim(Lz[0]*0.999, Lz[0]*1.001)
axes[1].set_xlabel('시간')
axes[1].set_ylabel('각운동량 $L_z$')
axes[1].set_title(f'각운동량 보존 검증 (편차 {(Lz.std()/Lz.mean()*100):.2e}%)')
axes[1].legend()
plt.tight_layout()
plt.savefig('angular_momentum_conservation.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 작은 진동과 정규모드](./01-small-oscillations-normal-modes.md) · [🏠 README](../README.md) · [다음: 케플러와 룽게–렌츠 ▶](./03-kepler-runge-lenz.md)

</div>
