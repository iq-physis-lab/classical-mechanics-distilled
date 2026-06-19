# 06. 산란

*충격변수에서 산란각까지, 미분 단면적의 기하학 — 미시 상호작용이 거시 측정으로 변환되는 방식.*

---

## 🎯 핵심 질문

두 입자가 충돌할 때 "얼마나 많이 휘는가"를 어떻게 정량화하는가? **미분 단면적** $d\sigma/d\Omega$는 무엇이며, 충격변수 $b$와 산란각 $\theta(b)$의 관계에서 어떻게 유도되는가? 특히 쿨롱 퍼텐셜에서의 **러더퍼드 산란 공식**을 완전히 유도하고, 이것이 핵의 존재를 어떻게 드러냈는지 이해하라.

---

## 🌍 어디서 나타나나

- **핵물리 실험**: 러더퍼드의 금박 실험(1909-1911)은 $\alpha$ 입자의 대각도 산란이 예상보다 훨씬 많이 나타남을 보여, 양전하가 작은 핵에 집중됨을 발견했다.
- **입자 물리 가속기**: LHC에서 양성자-양성자 산란 단면적 측정으로 쿼크 구조, 힉스 보손 등을 탐색한다(→ L4). 고에너지 산란 단면적이 새로운 상호작용을 드러낸다.
- **원자 분자 충돌**: 분자 빔 산란 실험은 원자 간 퍼텐셜(레너드-존스 등)을 측정한다. 화학 반응 메커니즘 연구의 기초.
- **우주선(cosmic ray)**: 대기권에서 우주선 입자의 산란·흡수 단면적이 검출기 설계와 차폐 계산에 쓰인다(→ L3).
- **의학 방사선**: X선 컴프턴 산란, 전자 충돌 단면적이 방사선 흡수선량 계산에 사용된다.

---

## 🔍 직관의 함정

**함정 1 — 산란각이 클수록 단면적이 작다.** 반드시 그런 것은 아니다. 러더퍼드 산란에서 $\theta \to 0$(전방 산란)으로 $b \to \infty$이며 $d\sigma/d\Omega \to \infty$다. 단면적은 $\theta = 0$ 방향에서 발산한다.

**함정 2 — 단면적은 물리적 충돌 면적이다.** 미분 단면적 $d\sigma/d\Omega$는 빔 입자 하나당 단위 입체각으로 산란되는 확률의 빔 선속 대비 비율이다. 차원이 넓이이지만 형상 의존적이다.

**함정 3 — $b \to \theta$ 변환이 단사(injective)다.** 일반적으로 다른 $b$ 값이 같은 $\theta$를 줄 수 있다(레인보우 산란). 이때 $d\sigma/d\Omega = \sum_i b_i/|\sin\theta\,d\theta/db_i|$로 합산해야 한다.

**함정 4 — 고전 산란으로 핵 구조를 완전히 알 수 있다.** 러더퍼드 공식은 순수 고전 역학이며 점전하를 가정한다. 핵 반경 이하($b \lesssim R_{\rm nucl}$)에서는 강한 핵력이 개입하고 러더퍼드 공식이 깨진다. 이 이탈점이 핵 반경 측정에 이용된다.

---

## ⚙️ 제1원리 유도

### 산란 기하학

표적 입자(질량 $M$)가 고정되어 있고, 입사 입자(질량 $m$, 에너지 $E$)가 충격변수 $b$ (입사 방향과 표적 사이 수직 거리)로 접근한다. (이체 문제는 환산질량 $\mu$로 환원된다. 이하 $\mu \to m$ 단일 입자 분석.)

입사 방향과의 산란각을 $\theta$라 하자.

### 미분 단면적 공식 유도

입사 빔은 균일하고 단위 넓이당 $n$개의 입자가 있다. 충격변수 $b$에서 $b + db$ 사이의 환형 빔 면적:

$$d\sigma = 2\pi b\,|db|$$

이 환형 빔이 산란각 $\theta$에서 $\theta + d\theta$ 사이 입체각 링으로 산란된다:

$$d\Omega = 2\pi\sin\theta\,|d\theta|$$

따라서 **미분 단면적**:

$$\boxed{\frac{d\sigma}{d\Omega} = \frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right|}$$

이 식은 $b(\theta)$ 관계만 알면 $d\sigma/d\Omega$를 준다. 중심력 문제에서 $\theta(b)$는 비네 방정식 또는 궤도 적분으로 결정된다. $\square$

### 일반 중심력에서의 산란각

에너지 보존: $E = \frac{1}{2}\mu\dot r^2 + V_{\rm eff}(r) = \frac{1}{2}\mu\dot r^2 + \frac{L^2}{2\mu r^2} + V(r)$

각운동량: $L = \mu b v_\infty = b\sqrt{2\mu E}$ ($v_\infty$: 무한 거리 속도)

가장 가까운 접근 거리 $r_{\rm min}$: $E = V_{\rm eff}(r_{\rm min})$의 해.

궤도 적분에서 전체 편향각:

$$\Delta\phi = 2\int_{r_{\rm min}}^\infty \frac{(L/r^2)\,dr}{\sqrt{2\mu[E-V_{\rm eff}(r)]}}$$

산란각 $\theta = |\pi - \Delta\phi|$.

### 쿨롱(러더퍼드) 산란 유도

$V(r) = k/r$ (양전하 간 반발, $k = Z_1Z_2e^2/(4\pi\epsilon_0)$). 이것은 케플러 문제의 $k \to -k$ 치환이므로 궤도가 쌍곡선이다.

쌍곡선 궤도에서 무한대에서의 점근선 방향은 쌍곡선 꼭짓점을 중심으로 점근각 $\alpha$를 이루며, $e = 1/\sin\alpha$ ($e > 1$: 쌍곡선). 산란각:

$$\theta = \pi - 2\alpha \quad \Rightarrow \quad \alpha = \frac{\pi - \theta}{2} \quad \Rightarrow \quad \sin\alpha = \cos(\theta/2)$$

쌍곡선의 기하학에서 $b$와 이심률의 관계: $b = a\sqrt{e^2-1}$ 여기서 $a = k/(2E)$ (쌍곡선 반정현). 이심률:

$$e = \frac{1}{\sin\alpha} = \frac{1}{\cos(\theta/2)}$$

$b = a\sqrt{e^2-1} = \frac{k}{2E}\sqrt{\frac{1}{\cos^2(\theta/2)}-1} = \frac{k}{2E}\frac{\sin(\theta/2)}{\cos(\theta/2)} = \frac{k}{2E}\cot(\theta/2)$

따라서:

$$b = \frac{k}{2E}\cot\frac{\theta}{2}$$

$$\frac{db}{d\theta} = -\frac{k}{4E}\csc^2\frac{\theta}{2}$$

미분 단면적:

$$\frac{d\sigma}{d\Omega} = \frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right| = \frac{\frac{k}{2E}\cot(\theta/2)}{\sin\theta}\cdot\frac{k}{4E}\csc^2\frac{\theta}{2}$$

$\sin\theta = 2\sin(\theta/2)\cos(\theta/2)$, $\cot(\theta/2) = \cos(\theta/2)/\sin(\theta/2)$을 대입:

$$= \frac{k^2}{8E^2}\cdot\frac{\cos(\theta/2)}{\sin(\theta/2)} \cdot \frac{1}{2\sin(\theta/2)\cos(\theta/2)}\cdot\frac{1}{\sin^2(\theta/2)}$$

$$= \frac{k^2}{16E^2\sin^4(\theta/2)}$$

$$\boxed{\frac{d\sigma}{d\Omega} = \left(\frac{k}{4E}\right)^2\csc^4\frac{\theta}{2} = \left(\frac{Z_1Z_2e^2}{4E}\right)^2\frac{1}{\sin^4(\theta/2)}}$$

이것이 **러더퍼드 산란 공식**이다. $\square$

### 전체 단면적과 발산

$$\sigma_{\rm total} = \int\frac{d\sigma}{d\Omega}d\Omega = 2\pi\int_0^\pi\frac{d\sigma}{d\Omega}\sin\theta\,d\theta$$

$\theta \to 0$에서 $d\sigma/d\Omega \propto \theta^{-4}$이므로 전체 단면적이 발산한다. 물리적으로, 쿨롱 퍼텐셜은 무한 범위를 가지므로 아무리 큰 $b$의 입자도 조금씩 휜다. 실제 실험에서는 전자에 의한 가림(screening)이 작은 각도 산란을 차단한다.

### 핵 유한 크기 효과

$b \lesssim R_{\rm nucl}$에서 강한 핵력이 작용해 러더퍼드 공식에서 이탈(deviation)한다. 이 이탈이 시작하는 에너지 $E_{\rm coulomb\ barrier} = k/R_{\rm nucl}$에서 핵 반경을 측정한다.

---

## 🧪 실험·관측 증거

- **러더퍼드 실험(1909-1911)**: 가이거·마즈던이 금박에 $\alpha$선을 쏘아 측정한 각도별 산란율이 $\csc^4(\theta/2)$ 의존성을 정확히 따랐다. 이것이 원자 핵 발견의 증거다.
- **핵 반경 측정**: 고에너지 전자 산란 실험(호프스태터, 1950년대 노벨상)에서 러더퍼드 공식 이탈점으로 핵의 전하 반경을 측정. 양성자 반경 $\approx 0.87$ fm.
- **컴프턴 산란**: X선의 전자 산란에서 Klein-Nishina 공식은 양자 수정을 포함한 미분 단면적을 준다. 저에너지 극한에서 고전 톰슨 산란으로 수렴한다.
- **LHC 총 단면적**: 양성자-양성자 총 단면적이 에너지 $\sqrt{s} = 7$ TeV에서 $\approx 95$ mb. 이 측정이 QCD 및 Regge 이론을 검증한다.

---

## 🔬 경계

| 상황 | 고전 산란 이론의 한계 |
|---|---|
| 파장 $\lambda_{dB} \sim b$ | 회절 효과 → 광학 정리, 보른 근사 필요 |
| 동일 입자 | 양자 교환 대칭 → 목삐 충돌(Mott scattering) |
| 상대론적 에너지 | 디랙 방정식, 클라인-니시나 공식 |
| 핵 내부 | 강한 핵력, QCD 효과 |
| 다체 산란 | 다중 산란, 충격파 이론 |

---

## 🧬 횡단 원리

- **케플러 문제의 쌍대성**: 러더퍼드 산란은 케플러 문제의 $E > 0$, $k > 0$(반발) 경우다. 동일한 비네 방정식과 원뿔곡선 해석. 룽게–렌츠 벡터가 쌍곡선의 꼭짓점 방향을 가리킨다(→ 03-kepler-runge-lenz.md).
- **광학 정리**: 총 단면적은 전방 산란 진폭의 허수부에 비례한다 $\sigma_{\rm tot} = (4\pi/k)\,\text{Im}\,f(\theta=0)$. 이 관계가 고전-양자 단면적의 연결이다(→ L4).
- **역산 문제**: $d\sigma/d\Omega$를 측정해서 $V(r)$을 결정하는 역산(inverse scattering)은 KdV 방정식의 솔리톤 이론과 수학적으로 동일한 구조를 가진다(→ ch6-integrability).
- **상전이와 단면적**: 소립자 충돌 에너지에서 단면적의 급격한 변화(공명)는 새로운 입자의 존재를 알린다 — 히트 분포의 과소성보다 미분 단면적의 극값이 더 민감하다(→ L4).

---

## 🪜 창발

산란 이론에서 창발하는 인식:

1. **구조의 발견**: 미시 구조(핵, 쿼크)는 직접 볼 수 없지만, 산란 단면적의 각도 의존성에서 간접적으로 드러난다. 이것이 "산란 실험으로 물질 구조를 탐색"하는 패러다임의 본질이다.

2. **퍼텐셜 → 관측**: 미시 상호작용 퍼텐셜 $V(r)$이 거시 관측량 $d\sigma/d\Omega(\theta)$로 변환된다. 이 변환이 역전 가능할 때 역산 문제가 성립한다(→ L3, L4).

3. **보편적 행동**: 쿨롱 퍼텐셜이라는 특수한 경우에서 $\csc^4(\theta/2)$의 보편적 패턴이 창발하며, 이것이 원자 구조 발견의 결정적 단서가 됐다.

---

## 📐 예측·반증

1. **러더퍼드 $\csc^4$ 법칙**: $d\sigma/d\Omega \propto E^{-2}\csc^4(\theta/2)$. 에너지가 2배이면 단면적이 4배 줄어야 한다. 에너지 의존성이 이탈하면 새 상호작용이 있음을 의미한다.
2. **이탈 에너지 → 핵 반경**: 러더퍼드 공식에서 이탈이 시작하는 에너지 $E_{\rm dev}$에서 $R_{\rm nucl} \approx k/E_{\rm dev}$. 이 반경이 $R \approx 1.2\,A^{1/3}$ fm 스케일 법칙(핵밀도 일정)과 일치해야 한다.
3. **동일 입자 효과**: $\alpha$-$\alpha$ 산란에서 $\theta = 90°$에 보존/반보존 간섭 효과(Mott 인자)가 나타나야 한다. $d\sigma/d\Omega|_{90°}$가 고전값의 2배 또는 0.

---

## 🤔 다음 질문

- 중심력이 아닌 퍼텐셜(예: 사중극 퍼텐셜)에서는 미분 단면적이 어떻게 달라지는가?
- 양자역학에서 보른 근사(Born approximation)로 미분 단면적을 계산하면 고전 결과와 어떻게 비교되는가?(→ L4)
- 역산(inverse scattering) 문제: $d\sigma/d\Omega(\theta)$에서 $V(r)$을 어떻게 재구성하는가?
- 레인보우 산란(rainbow scattering)에서 $d\sigma/d\Omega$가 발산하는 것이 대기 무지개와 어떻게 연결되는가?

---

```
원리 요약
─────────
• 미분 단면적 dσ/dΩ = (b/sinθ)|db/dθ| 는 충격변수와 산란각의 기하학적 관계에서 유도된다.
• 러더퍼드 산란: dσ/dΩ = (k/4E)²csc⁴(θ/2), 쿨롱 반발 쌍곡선 궤도의 결과.
• 전체 단면적은 쿨롱 퍼텐셜의 무한 범위로 인해 발산한다.
• 러더퍼드 공식 이탈점에서 강한 핵력과 핵 반경이 드러난다.

경계 요약
─────────
• 파장 ~ 충격변수, 동일 입자, 상대론, 강한 핵력에서 고전 결과가 수정된다.

창발 요약
─────────
• 미시 상호작용 퍼텐셜에서 각도 의존 단면적이라는 거시 관측량이 창발하고,
  이것이 핵·쿼크 구조 발견의 역사적 도구가 됐다(→ L3, L4).
```

---

---

```
🧩 Principle — 미분 단면적 $\frac{d\sigma}{d\Omega} = \frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right|$은 충격변수-산란각 기하학에서 유도되고, 쿨롱 반발 쌍곡선 궤도에서 러더퍼드 공식 $\frac{d\sigma}{d\Omega} = \left(\frac{k}{4E}\right)^2\csc^4\!\frac{\theta}{2}$가 따라온다.
🔬 Boundary  — 드브로이 파장 $\lambda_{dB} \sim b$이면 회절(보른 근사 필요), 동일 입자이면 교환 대칭(목삐 산란), 핵 내부($b \lesssim R_{\rm nucl}$)이면 강한 핵력이 개입해 고전 러더퍼드 공식이 이탈한다.
🪜 Emergence — 미시 상호작용 퍼텐셜에서 각도 의존 단면적 $\csc^4(\theta/2)$이 창발하고, 이 패턴이 핵·쿼크 구조 탐색의 실험 패러다임(산란으로 물질 구조 해독)을 낳았다(→ L3, → L4 QCD).
```

---

## 📝 연습문제

**문제 1 (기초)** 러더퍼드 공식 $d\sigma/d\Omega = (k/4E)^2\csc^4(\theta/2)$에서 $\theta_{\rm min} = 1°$에서 $\theta_{\rm max} = 180°$까지 적분해 부분 단면적을 구하고, $\theta_{\rm min}$에 대한 민감도를 분석하라.

<details>
<summary>해설</summary>

$$\sigma(\theta_{\rm min}) = \int_{\theta_{\rm min}}^\pi \frac{d\sigma}{d\Omega}2\pi\sin\theta\,d\theta = 2\pi\left(\frac{k}{4E}\right)^2\int_{\theta_{\rm min}}^\pi\frac{\sin\theta}{\sin^4(\theta/2)}d\theta$$

$\sin\theta = 2\sin(\theta/2)\cos(\theta/2)$ 대입, $u = \cos(\theta/2)$로 치환:

$$= 2\pi\left(\frac{k}{4E}\right)^2\cdot 4\int_{\cos(\pi/2)}^{\cos(\theta_{\rm min}/2)}\frac{u\,du}{(1-u^2)^2\cdot\frac{1}{2}}$$

더 간단하게: $b_{\rm max} = (k/2E)\cot(\theta_{\rm min}/2)$이면:

$$\sigma(\theta_{\rm min}) = \pi b_{\rm max}^2 = \pi\left(\frac{k}{2E}\right)^2\cot^2\frac{\theta_{\rm min}}{2}$$

$\theta_{\rm min} = 1° = \pi/180$에서 $\cot(\theta_{\rm min}/2) \approx 2/\theta_{\rm min} \approx 115$, 따라서 $\sigma \approx \pi(k/2E)^2 \cdot 13000$. $\theta_{\rm min}$에 극도로 민감: $\theta_{\rm min}$ 2배 증가 → $\sigma$ 4배 감소. 이것이 전방 산란 발산의 물리적 표현이다.

</details>

---

**문제 2 (심화)** 원형 단단한 구(hard sphere, 반경 $R$, 완전 반발)에 대한 미분 단면적을 계산하라. 힌트: 단단한 구면에서의 반사는 각도 관계 $\theta = \pi - 2\phi$를 만족한다. 전체 단면적이 $\sigma_{\rm tot} = \pi R^2$임을 보여라.

<details>
<summary>해설</summary>

충격변수 $b \le R$인 입자만 산란된다. 구면 충돌 기하: 법선 방향에서의 입사각 $\phi$로, $b = R\sin\phi$. 반사 법칙에서 $\theta = \pi - 2\phi$이므로 $\phi = (\pi-\theta)/2$, $\sin\phi = \cos(\theta/2)$.

$b = R\cos(\theta/2)$, $db/d\theta = -(R/2)\sin(\theta/2)$.

$$\frac{d\sigma}{d\Omega} = \frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right| = \frac{R\cos(\theta/2)}{2\sin(\theta/2)\cos(\theta/2)}\cdot\frac{R}{2}\sin(\theta/2) = \frac{R^2}{4}$$

단단한 구의 미분 단면적은 각도에 무관하게 **등방**이다!

전체 단면적: $\sigma_{\rm tot} = \int (R^2/4)d\Omega = (R^2/4)\cdot 4\pi = \pi R^2$. $\square$

이것은 기하학적 단면적과 정확히 같다. 양자역학에서는 회절 때문에 $\sigma_{\rm tot} = 2\pi R^2$ (광학 정리 포함).

</details>

---

**문제 3 (논문 비평)** 러더퍼드 실험(1911)은 모든 교과서에서 "핵 발견"의 패러다임 전환으로 다뤄진다. 그러나 사학자 폴 포먼(Paul Forman)은 원자 모델의 변화가 러더퍼드 실험 데이터만으로 즉각적으로 이루어지지 않았음을 지적한다. 당시 톰슨의 "건포도 푸딩" 모델이 어떤 증거를 설명하고 있었는지, 러더퍼드 데이터의 어떤 측면이 특히 설득력이 있었는지, 그리고 새 이론이 받아들여지기까지 어떤 추가 확증(특히 보어 모델과 수소 스펙트럼)이 필요했는지 서술하라.

<details>
<summary>해설</summary>

톰슨 모델의 성공: 전자 발견(1897), 제이만 효과(자기장에서 스펙트럼 분리), 원소 주기율과의 연결 시도. 당시 원자는 전자가 균일한 양전하 구름 속에 박힌 모델로 X선 산란, 광전 효과 일부를 설명했다.

러더퍼드 데이터의 설득력: (1) 가이거-마즈던의 역산란 $\alpha$ 입자는 톰슨 모델로는 불가능했다 — 얇은 층의 균일 전하로는 큰 각도로 편향 불가. (2) $\csc^4(\theta/2)$ 법칙의 정확한 수학적 일치. (3) 원자 번호 $Z$ 의존성 확인(다른 원소로 실험).

그러나 당시의 물리학자들은 몇 가지 문제를 제기했다: (a) 전자가 핵 주위를 돌면 가속 운동으로 에너지를 복사해 나선형으로 핵에 추락해야 한다. (b) 스펙트럼이 왜 불연속인지 설명 불가.

보어 모델(1913): 각운동량 양자화 가설로 수소 스펙트럼을 정확히 예측. 이것이 러더퍼드 핵 모델의 동적 불안정성 문제를 우회했고, 실험과의 일치가 핵 모델을 확고히 했다. 라만 스펙트럼(1928)과 드브로이-슈뢰딩거의 파동역학(1926)이 최종적 확증을 제공했다. 즉, 핵 발견은 단일 실험이 아닌 1911-1926년에 걸친 이론·실험의 공동 작업이었다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 러더퍼드 산란 시뮬레이션: 다수 입자 궤도

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint

def coulomb_ode(state, t, k, m):
    x, y, vx, vy = state
    r = np.sqrt(x**2 + y**2)
    if r < 1e-10:
        return [vx, vy, 0, 0]
    F = k / r**3  # F/r * r_hat
    return [vx, vy, F*x/m, F*y/m]

k_c = 1.0  # 쿨롱 상수 × 전하들
m   = 1.0  # 입사 입자 질량
E   = 0.5  # 운동 에너지
v0  = np.sqrt(2*E/m)

# 다양한 충격변수
b_values = np.linspace(0.1, 5.0, 30)
t = np.linspace(-30, 30, 6000)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

ax1 = axes[0]
ax1.plot(0, 0, 'ro', ms=8, label='표적(핵)')

colors = plt.cm.viridis(np.linspace(0, 1, len(b_values)))

theta_numerical = []
for b, color in zip(b_values, colors):
    # 초기 조건: 좌측에서 오른쪽으로 입사
    x0 = -20.0; y0 = b
    vx0 = v0;   vy0 = 0.0
    state0 = [x0, y0, vx0, vy0]
    sol = odeint(coulomb_ode, state0, t, args=(k_c, m), rtol=1e-8)
    xs, ys = sol[:,0], sol[:,1]
    ax1.plot(xs, ys, color=color, lw=0.6, alpha=0.8)

    # 최종 속도 방향에서 산란각 결정
    vx_f, vy_f = sol[-1,2], sol[-1,3]
    theta = np.arccos(np.clip(vx_f/np.sqrt(vx_f**2+vy_f**2), -1, 1))
    if vy_f < 0:
        theta = -theta
    theta_numerical.append(abs(theta)*180/np.pi)

ax1.set_xlim(-15, 10)
ax1.set_ylim(-6, 6)
ax1.set_xlabel('x')
ax1.set_ylabel('y')
ax1.set_title('러더퍼드 산란: 다수 입자 궤도')
ax1.legend()

# 이론 vs 수치 산란각 비교
ax2 = axes[1]
theta_theory = 2*np.degrees(np.arctan(k_c/(2*E*b_values)))
ax2.plot(b_values, theta_theory, 'b-', lw=2, label='이론: $2\\arctan(k/2Eb)$')
ax2.plot(b_values, theta_numerical, 'ro', ms=4, label='수치 결과')
ax2.set_xlabel('충격변수 $b$')
ax2.set_ylabel('산란각 $\\theta$ (도)')
ax2.set_title('$b$ vs $\\theta$: 이론과 수치 비교')
ax2.legend()

plt.tight_layout()
plt.savefig('rutherford_scattering_orbits.png', dpi=150)
plt.show()
```

### 실험 2 — 미분 단면적 $d\sigma/d\Omega(\theta)$ 계산 및 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

E = 0.5
k_list = [1.0]  # 쿨롱 상수

theta_deg = np.linspace(5, 175, 1000)
theta_rad = np.radians(theta_deg)

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

for k in k_list:
    # 러더퍼드 공식
    dsigma_ruth = (k/(4*E))**2 / np.sin(theta_rad/2)**4

    # 단단한 구 (R=k/(2E)로 같은 스케일)
    R = k / (2*E)
    dsigma_sphere = np.full_like(theta_rad, R**2/4)

    ax = axes[0]
    ax.semilogy(theta_deg, dsigma_ruth, label=f'러더퍼드 ($k={k}$)', lw=2)
    ax.semilogy(theta_deg, dsigma_sphere, '--', label=f'단단한 구 ($R={R:.1f}$)', lw=2)

axes[0].set_xlabel('산란각 $\\theta$ (도)')
axes[0].set_ylabel('$d\\sigma/d\\Omega$ (임의 단위)')
axes[0].set_title('미분 단면적: 러더퍼드 vs 단단한 구')
axes[0].legend()
axes[0].grid(True, which='both', alpha=0.3)

# 극좌표 표현
ax2 = axes[1]
theta_plot = np.linspace(5, 175, 500)
theta_r = np.radians(theta_plot)
dsig = (k_list[0]/(4*E))**2 / np.sin(theta_r/2)**4
dsig_norm = dsig / dsig.max()

ax2.plot(theta_plot, np.log10(dsig_norm + 1e-10), color='C0', lw=2)
ax2.fill_between(theta_plot, np.log10(dsig_norm + 1e-10), alpha=0.3)
ax2.set_xlabel('산란각 $\\theta$ (도)')
ax2.set_ylabel('$\\log_{10}(d\\sigma/d\\Omega)$ (정규화)')
ax2.set_title('$\\csc^4(\\theta/2)$ 각도 의존성')
ax2.axvline(90, color='red', ls='--', label='$\\theta=90°$')
ax2.legend()

plt.tight_layout()
plt.savefig('rutherford_differential_cross_section.png', dpi=150)
plt.show()
```

### 실험 3 — 핵 크기 효과: 러더퍼드 이탈 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

E_array = np.logspace(-1, 2, 200)
k = 1.0      # 쿨롱 계수
R_nucl = 0.1  # 핵 반경

theta_meas = 60.0  # 측정 각도 (도)
theta_r = np.radians(theta_meas)

dsig_ruth = (k/(4*E_array))**2 / np.sin(theta_r/2)**4

# 핵 크기 효과: b < R_nucl이면 단면적 급감
b_at_theta = (k/(2*E_array)) * np.cos(theta_r/2) / np.sin(theta_r/2)
# 실제 퍼텐셜: E > k/R_nucl에서 핵 내부 진입 가능
E_barrier = k / R_nucl  # 쿨롱 장벽 에너지

# 단순 모델: E > E_barrier에서 보정
correction = np.where(b_at_theta > R_nucl, 1.0,
                      np.exp(-(R_nucl/b_at_theta - 1)**2))  # 핵력 흡수
dsig_corrected = dsig_ruth * correction

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

ax1 = axes[0]
ax1.loglog(E_array, dsig_ruth, 'b-', lw=2, label='순수 러더퍼드')
ax1.loglog(E_array, dsig_corrected, 'r--', lw=2, label='핵력 보정')
ax1.axvline(E_barrier, color='green', ls=':', lw=1.5, label=f'쿨롱 장벽 $E = k/R = {E_barrier:.1f}$')
ax1.set_xlabel('입사 에너지 $E$')
ax1.set_ylabel('$d\\sigma/d\\Omega$ ($\\theta=60°$)')
ax1.set_title('에너지에 따른 러더퍼드 공식 이탈: 핵 크기 효과')
ax1.legend()
ax1.grid(True, which='both', alpha=0.3)

ax2 = axes[1]
ratio = dsig_corrected / dsig_ruth
ax2.semilogx(E_array, ratio, color='C2', lw=2)
ax2.axhline(1.0, color='gray', ls='--', alpha=0.5)
ax2.axhline(0.5, color='red', ls=':', label='50% 이탈 → 핵 반경 측정점')
ax2.axvline(E_barrier, color='green', ls=':', lw=1.5)
ax2.set_xlabel('입사 에너지 $E$')
ax2.set_ylabel('$\\sigma_{\\rm corr}/\\sigma_{\\rm Ruth}$')
ax2.set_title('러더퍼드 이탈 비율 — 핵 반경 결정')
ax2.legend()
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('nuclear_size_rutherford_deviation.png', dpi=150)
plt.show()

print(f"쿨롱 장벽 에너지: E_barrier = {E_barrier:.2f}")
print(f"이 에너지에서 b = R_nucl = {R_nucl:.3f}")
print(f"러더퍼드 공식 이탈 → 핵 반경 측정 원리")
```

---

<div align="center">

[◀ 이전: 강체 동역학](./05-rigid-body-dynamics.md) · [🏠 README](../README.md) · [다음: 적분가능계 ▶](../ch6-integrability/01-integrable-systems.md)

</div>
