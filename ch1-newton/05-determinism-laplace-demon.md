# 05. 결정론과 라플라스의 악마

*초기 조건과 법칙이 미래를 결정한다는 약속 — 그러나 결정론과 예측 가능성은 다른 이야기다.*

---

## 🎯 핵심 질문

1814년 피에르-시몽 라플라스는 이렇게 썼다: "자연의 모든 힘과 그 순간의 모든 사물의 위치를 아는 지성이 있다면 … 미래는 과거처럼 현재 앞에 펼쳐질 것이다." 이것이 **라플라스의 악마**다. **뉴턴 역학은 정말로 우주의 미래를 원리적으로 결정하는가?** 그리고 결정되어 있다면 왜 예측할 수 없는 현상이 존재하는가?

이 장은 결정론의 약속을 수학적으로 분석하고, 그 균열 — 위상공간의 기하학, 초기조건 민감성, 카오스의 씨앗 — 을 해부한다. 결정론 ≠ 예측가능성이라는 핵심 명제가 이 장의 결론이다.

---

## 🌍 어디서 나타나나

- **행성 운동**: 수십 년 앞의 행성 위치를 수치 계산으로 예측한다. 뉴턴 역학의 결정론을 가장 직접적으로 활용하는 분야다.
- **기상 예보**: 나비에-스토크스 방정식(뉴턴 역학의 유체 버전)은 결정론적이지만, 초기 조건의 미세한 오차가 지수적으로 증폭되어 며칠 이상의 예보가 극도로 어렵다.
- **탄도 계산**: 포탄의 궤적, 위성 발사 — 초기 조건 제어가 정밀하면 수천 km 후의 착탄 지점을 예측한다.
- **카오스 진자**: 이중 진자(→ 04)는 결정론적 방정식으로 기술되지만, 미세한 초기 조건 차이가 수 초 내에 완전히 다른 궤적을 낳는다.
- **암호화(Chaos-based Cryptography)**: 카오스 계의 초기 조건 민감성을 이용한 암호화 방법이 연구된다. 결정론이 오히려 예측 불가능성을 활용하는 역설.

---

## 🔍 직관의 함정

**함정 1: 결정론 = 예측가능**

가장 위험한 함정이다. 결정론적 법칙이 있다고 해서 예측이 가능한 것은 아니다. 리아푸노프 지수가 양수인 계(카오스계)에서는 초기 조건의 아주 작은 오차도 지수적으로 증폭된다. 원리적으로 초기 조건을 무한 정밀도로 알지 못하는 한(그것은 불가능하다), 장기 예측은 실패한다.

**함정 2: 결정론 = 자유의지 없음**

라플라스의 악마 논증이 자유의지를 부정한다고 결론짓는 것은 오류다. 양자역학의 비결정론, 카오스의 실질적 예측 불가능성, 그리고 '자유의지'가 어떤 층위에서 작동하는가라는 철학적 문제가 있다. 결정론적 우주에서도 선택이 의미 없는지는 별개의 논쟁이다.

**함정 3: 위상공간의 초기 조건은 항상 유일한 해를 낳는다**

피카르-린델뢰프(Picard-Lindelöf) 정리는 $\dot{x} = f(x, t)$에서 $f$가 립시츠 연속(Lipschitz continuous)이면 유일한 해가 존재함을 보장한다. 그러나 $f$가 립시츠 조건을 만족하지 않으면 유일성이 깨진다. 예를 들어 $\dot{x} = x^{1/3}$, $x(0)=0$은 $x(t) = 0$과 $x(t) = (2t/3)^{3/2}$ 두 가지 해를 가진다. 자연에서 이런 상황이 가능한지는 미묘한 물리적 질문이다.

**함정 4: 확률적 기술 = 비결정론**

통계역학에서 확률 분포를 사용하는 것은 미시 역학이 비결정론적이기 때문이 아니라, **우리의 무지** 때문이다. $10^{23}$개의 입자 초기 조건을 알 수 없으므로 앙상블로 기술한다. 이것은 결정론적 역학 위에 세운 확률론적 기술이지, 기저 법칙의 비결정론이 아니다.

---

## ⚙️ 제1원리 유도

### 위상 공간과 결정론의 수학적 구조

$n$ 자유도의 역학계는 위상 공간(phase space) $\Gamma = \{(q_1, \ldots, q_n, p_1, \ldots, p_n)\}$에서 기술된다. 해밀턴 방정식:

$$\dot{q}_i = \frac{\partial H}{\partial p_i}, \qquad \dot{p}_i = -\frac{\partial H}{\partial q_i} \tag{1}$$

이것은 위상 공간에서의 **벡터장** $\vec{X}_H$를 정의한다. 초기 조건 $(q_0, p_0)$에서 출발하는 **위상 공간 궤적(phase space trajectory)**은 이 벡터장의 적분 곡선이다.

**결정론의 수학적 표현**: 립시츠 연속인 벡터장에 대해, 임의의 초기 조건 $(q_0, p_0) \in \Gamma$에 대해 **유일한** 궤적이 존재한다 (피카르-린델뢰프 정리).

$$\exists!\, \gamma: \mathbb{R} \to \Gamma, \quad \gamma(0) = (q_0, p_0), \quad \dot{\gamma}(t) = \vec{X}_H(\gamma(t)) \tag{2}$$

이것이 라플라스의 악마 논증의 수학적 본체다. $\square$

---

### 리우빌 정리: 위상 공간의 부피 보존

해밀턴 계에서 위상 공간의 부피 요소 $d\Gamma = dq_1 \cdots dq_n\,dp_1 \cdots dp_n$는 시간 발전에 의해 보존된다.

**유도**: 위상 공간 벡터장의 발산(divergence)을 계산한다.

$$\nabla \cdot \vec{X}_H = \sum_{i}\left(\frac{\partial \dot{q}_i}{\partial q_i} + \frac{\partial \dot{p}_i}{\partial p_i}\right) = \sum_{i}\left(\frac{\partial^2 H}{\partial q_i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q_i}\right) = 0 \tag{3}$$

슈워츠 정리($H$가 두 번 연속 미분 가능)에 의해 혼합 편미분이 같으므로 발산이 0.

발산이 0이면 **연속 방정식**에 의해 위상 공간 밀도 $\rho(q, p, t)$는

$$\frac{\partial \rho}{\partial t} + \{\rho, H\} = 0 \tag{4}$$

여기서 $\{f, g\} = \sum_i (\partial f/\partial q_i \partial g/\partial p_i - \partial f/\partial p_i \partial g/\partial q_i)$는 푸아송 괄호(Poisson bracket). 이것이 **리우빌 방정식(Liouville equation)**이다.

따라서 위상 공간의 어떤 영역 $\Omega$를 따라 시간 발전시키면, 그 **부피는 보존**된다:

$$\frac{d}{dt}\int_{\Omega(t)} d\Gamma = 0 \qquad \square$$

이것이 **리우빌 정리(Liouville's theorem)**다. 결정론의 기하학적 표현이다.

---

### 초기 조건 민감성: 리아푸노프 지수

결정론적 방정식에서도 예측이 어려운 이유: 두 초기 조건이 가까이 있어도 시간이 지나면 멀어질 수 있다.

인접한 두 궤적 $\gamma(t)$와 $\gamma(t) + \delta(t)$를 생각한다. 선형화(linearization):

$$\dot{\delta}(t) = J(t)\,\delta(t), \qquad J_{ij}(t) = \frac{\partial X_i}{\partial x_j}\bigg|_{\gamma(t)} \tag{5}$$

여기서 $J$는 야코비(Jacobian) 행렬. 해는 $\delta(t) = M(t)\,\delta(0)$로 표현되며, $M(t)$는 행렬 지수 함수의 일반화다.

**최대 리아푸노프 지수** $\lambda_{\max}$:

$$\lambda_{\max} = \lim_{t\to\infty} \frac{1}{t}\ln\frac{|\delta(t)|}{|\delta(0)|} \tag{6}$$

- $\lambda_{\max} > 0$: **카오스(chaos)** — 인접 궤적이 지수적으로 발산. 예측 가능 시간 $t_{\text{pred}} \sim \lambda_{\max}^{-1} \ln(\delta_0^{-1})$이 유한하다.
- $\lambda_{\max} = 0$: **경계(marginal)** — 다항식적 성장.
- $\lambda_{\max} < 0$: **안정** — 인접 궤적이 수렴.

**예측 가능 시간의 한계**: 초기 조건의 정밀도가 $\delta_0$이고 허용 오차가 $\epsilon$이면

$$t_{\text{pred}} \sim \frac{1}{\lambda_{\max}} \ln\frac{\epsilon}{\delta_0} \tag{7}$$

정밀도를 $10^{10}$배 향상시켜도 예측 가능 시간은 $10/\lambda_{\max} \cdot \ln 10 \approx 23/\lambda_{\max}$만 늘어난다. 기상 예보에서 $\lambda_{\max}^{-1} \sim 5$일이면, 정밀도를 $10^{10}$배 높여도 예측 기간이 약 23 × 5 ≈ 115일 늘어날 뿐이다.

---

### 庞卡레 재귀 정리: 결정론적 계의 귀환

**정리(Poincaré Recurrence)**: 보존 역학계(위상 공간 부피 보존, 유한 위상 공간)에서 거의 모든 초기 조건은 임의로 작은 근방으로 무한히 자주 돌아온다.

**증명 스케치**: 유한 부피 $V$의 위상 공간을 가정한다. 집합 $A$를 어떤 초기 조건들의 집합이라 하자. $A$, $f(A)$, $f^2(A)$, … ($f$: 시간 $T$의 흐름)이 모두 같은 부피를 가지고 유한 공간에 담겨야 하므로, 어떤 $m \neq n$에 대해 $f^m(A) \cap f^n(A) \neq \emptyset$. 따라서 계는 $A$ 근방으로 돌아온다. $\square$

이 정리는 결정론적 계가 얼마나 "기억"을 유지하는지를 보여준다. 그러나 재귀 시간(Poincaré recurrence time)은 엔트로피가 큰 계에서 우주의 나이보다 훨씬 길 수 있다.

---

## 🧪 실험·관측 증거

**로렌츠 시스템(1963)**: 에드워드 로렌츠는 기상 모델의 수치 시뮬레이션에서 초기값의 반올림 차이(0.506127 vs 0.506)가 완전히 다른 장기 예보를 낳음을 발견했다. 이것이 카오스 이론의 탄생이다. "나비 효과"라는 이름은 여기서 비롯된다.

**이중 진자 실험**: 초기 각도가 미세하게 다른 두 이중 진자가 수 초 내에 완전히 다른 운동을 한다. 직접 실험으로 확인 가능한 결정론적 카오스.

**태양계 안정성**: 라스카르(Laskar, 1989)는 태양계의 장기 시뮬레이션에서 수성 궤도의 최대 리아푸노프 지수가 $\sim 10^{-6.5}\,\text{yr}^{-1}$임을 계산했다. 태양계는 수백만 년 규모에서 카오스적이다. 5억 년 이상 시뮬레이션에서 수성이 태양계를 탈출하거나 금성과 충돌하는 시나리오가 약 1% 확률로 등장한다.

**통계역학의 에르고딕 가설**: 열평형에 도달한 기체 분자들이 위상 공간의 허용된 모든 상태를 (시간 평균상) 동등하게 방문한다는 가설(에르고딕 가설). 이것이 성립하려면 계가 충분히 카오스적이어야 한다. 리우빌 정리와 카오스가 통계역학의 미시 기반을 연결한다.

---

## 🔬 경계

**결정론이 의심받는 영역**:

1. **양자역학**: 하이젠베르크 불확정성 원리 $\Delta x \cdot \Delta p \geq \hbar/2$. 입자의 위치와 운동량을 동시에 정확히 알 수 없다. 라플라스의 악마가 초기 조건을 완전히 알 수 없다. 양자역학의 측정 문제(파동함수 붕괴)는 비결정론적 요소를 도입한다. (보어-아인슈타인 논쟁, 많은세계 해석 등.)

2. **Norton의 돔**: 존 노튼(John Norton, 2003)이 제시한 반례. 뉴턴 역학 내에서 미분 방정식이 유일한 해를 갖지 않는 물리적 시나리오(역제곱 힘의 특별한 형태)를 구성했다. 결정론적 법칙에서도 미래가 유일하게 결정되지 않을 수 있다. (이것이 얼마나 물리적으로 현실적인지는 논쟁 중이다.)

3. **초감도(super-sensitive) 계**: 실수 수치의 무한 정밀도는 계산 가능(computable) 수로 표현될 수 없는 수들을 포함한다. 카오스계의 장기 거동은 원칙적으로 계산 불가능(non-computable)할 수 있다(Moore, 1990).

4. **유한 시간 특이점**: 일부 역학 방정식(예: 특정 $n$-체 문제)에서 유한 시간 내에 해가 발산하는 특이점이 존재할 수 있다. 이때 그 이후의 운동이 결정되지 않는다.

---

## 🧬 횡단 원리

**통계역학의 연결** (→ 열역학): 결정론적 미시 역학과 비결정론적으로 보이는 거시 열역학의 연결이 핵심 문제다. 볼츠만의 $H$-정리는 거시적 비가역성을 결정론적 역학에서 유도하려 했지만, 로슈미트의 반박(Loschmidt's paradox: 미시 역학은 시간 역전 대칭이므로 H-감소 움직임도 가능해야 한다)에 직면했다. 이 긴장은 통계역학의 기초 문제로 남아 있다.

**카오스와 난류** (→ 유체역학): 나비에-스토크스 방정식은 결정론적이지만 높은 레이놀즈 수에서 난류를 나타낸다. 난류가 결정론적 카오스인가 아니면 본질적으로 새로운 현상인가는 미해결 문제다.

**계산 가능성의 경계** (→ 컴퓨터 과학): 카오스계의 장기 거동이 계산 불가능하다면, 뉴턴 역학의 결정론은 "원리적으로" 유효하지만 "실제로" 접근 불가능하다. 계산 이론(computability theory)과 물리학의 경계 문제다.

**양자 카오스** (→ 양자역학): 고전적으로 카오스인 계의 양자적 기술에서 에너지 준위 통계, 파동함수 분포 등이 카오스의 흔적을 보인다. 양자-고전 대응(quantum-classical correspondence)의 미묘한 영역.

---

## 🪜 창발

**카오스로부터의 통계 창발**: 결정론적 카오스계에서 장기 시간 평균이 통계 분포(예: 열평형 분포)로 수렴한다. 개별 궤적은 결정론적이지만, 앙상블 기술은 확률론적이다. 통계 법칙이 결정론적 미시 역학에서 창발한다.

**예측 불가능성의 창발**: 완전한 정보에 기반한 완전한 결정론에서, 유한 정보(유한 정밀도 초기 조건)의 현실로 돌아오면 예측 불가능성이 창발한다. 이것은 새로운 법칙이 아니라, 결정론적 구조와 유한 정보의 **상호작용**에서 나오는 창발이다.

**복잡계의 자기조직화**: 라플라스의 악마가 완전한 정보를 갖더라도, 우리는 그렇지 않다. 이 불완전한 정보 환경에서 복잡계가 자기조직화(self-organization)와 패턴을 만들어낸다. 결정론적 기반 위에서 창발하는 복잡성이다.

---

## 📐 예측·반증

**예측 1**: 이중 진자의 최대 리아푸노프 지수는 양수여야 한다(카오스). 두 개의 거의 같은 이중 진자를 나란히 두고 시간에 따른 편차를 측정하면 지수적 발산이 확인되어야 한다.

**예측 2**: 해밀턴계의 위상 공간 부피는 보존되어야 한다(리우빌). 위상 공간에서 점들의 집합이 시간 발전 후 형태는 바뀌어도 부피는 같아야 한다. 수치 적분에서 심플렉틱 적분기(symplectic integrator)를 쓰면 이 보존이 오래 유지된다.

**예측 3**: 카오스계에서 예측 가능 시간은 $t_{\text{pred}} \approx \lambda^{-1} \ln(\epsilon/\delta_0)$로 스케일해야 한다. 초기 조건의 정밀도를 $10^{10}$배 개선하면 예측 가능 시간이 약 $23\lambda^{-1}$ 증가해야 한다.

**반증 조건**: 만약 해밀턴계에서 위상 공간 부피가 시간에 따라 증가하거나 감소한다면(리우빌 위반), 심플렉틱 구조에 근본 오류가 있다. 지금까지 이런 위반은 없다. (수치 오차에 의한 인공적 발산은 제외.)

---

## 🤔 다음 질문

1. 양자 측정이 일어날 때 파동함수가 "붕괴"하는 것은 결정론의 진정한 위반인가, 아니면 기저 이론(다세계 해석 등)이 결정론적인가?
2. 카오스계에서 엔트로피는 어떻게 정의되고, 볼츠만 엔트로피와 어떻게 연결되는가? (→ ch6 카오스)
3. 위상 공간의 기하학(심플렉틱 구조)이 해밀턴 역학의 결정론적 성격을 어떻게 보장하는가? (→ ch5 해밀턴 역학)
4. 라플라스의 악마는 자신을 포함한 우주도 계산할 수 있는가? (자기 참조 역설)
5. 라그랑주 역학으로의 전환이 어떻게 결정론적 구조를 더 투명하게 드러내는가? (→ ch2)

---

```
🧩 Principle — 해밀턴 역학에서 유일한 해의 존재(결정론)는 피카르-린델뢰프 정리로 보장. 리우빌 정리: 위상 공간 부피 보존. 결정론 ≠ 예측가능: 리아푸노프 지수 $\lambda > 0$이면 예측 가능 시간이 유한.
🔬 Boundary  — 양자역학에서 불확정성 원리가 초기 조건의 정밀한 지정을 원리적으로 방해. Norton의 돔: 결정론적 법칙에서 비유일해 가능성.
🪜 Emergence — 결정론적 미시 역학 → 확률론적 통계역학(볼츠만). 결정론 + 유한 정보 → 예측 불가능성의 창발. 카오스 → ch6로 연결.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 1차원 조화진동자 $\ddot{x} = -\omega^2 x$의 위상 공간 $(x, p)$에서 (a) 위상 공간 궤적을 그리고 (b) 리우빌 정리를 명시적으로 검증하라. 초기에 $x \in [1, 1+\epsilon]$, $p = 0$인 정사각형 영역이 시간 발전 후 어떤 모양이 되는지 설명하라.

**해설**:

**(a) 위상 공간 궤적**:

$H = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 x^2 = E = \text{const}$

$$\frac{x^2}{2E/(m\omega^2)} + \frac{p^2}{2mE} = 1$$

이것은 타원이다. $x$-축 반지름 $a = \sqrt{2E/(m\omega^2)}$, $p$-축 반지름 $b = \sqrt{2mE}$.

**(b) 리우빌 정리 검증**:

초기 직사각형 영역의 넓이: $\Delta A_0 = \epsilon \cdot \Delta p \approx 0$ (미소 영역).

엄밀히는 초기에 $(x, p)$가 $(1, 0)$, $(1+\epsilon, 0)$ 두 점을 생각하자. 타원 위에서 움직이므로

시각 $t$에서:
$$x(t) = A\cos(\omega t + \phi), \quad p(t) = -mA\omega\sin(\omega t + \phi)$$

두 초기 조건이 모두 위상 공간의 같은 타원을 따라 움직이며, 초기에 가까이 있던 두 점은 타원 위에서 같은 각속도 $\omega$로 움직인다. 따라서 두 점 사이의 **위상 공간 거리는 주기적으로 변하지만**, 넓이 요소는 보존된다.

직접 계산: 야코비안

$$\frac{\partial(x(t), p(t))}{\partial(x(0), p(0))} = \begin{pmatrix} \cos\omega t & \frac{\sin\omega t}{m\omega} \\ -m\omega\sin\omega t & \cos\omega t \end{pmatrix}$$

행렬식 $= \cos^2\omega t + \sin^2\omega t = 1$. 넓이가 보존된다. $\square$

직사각형은 시간에 따라 **기울어지고 늘어나지만 넓이는 유지**된다. 이것이 리우빌 정리의 기하학적 의미다.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 로렌츠 계(Lorenz system)

$$\dot{x} = \sigma(y - x), \quad \dot{y} = x(\rho - z) - y, \quad \dot{z} = xy - \beta z$$

에서 ($\sigma=10$, $\rho=28$, $\beta=8/3$) (a) 이 계의 위상 공간 발산(divergence)을 계산하고 리우빌 정리가 성립하지 않음을 보여라. (b) 이 발산값의 의미를 물리적으로 설명하라. (c) 로렌츠 계가 카오스를 보임에도 불구하고 **어트랙터**가 존재하는 이유를 결정론과 연결지어 설명하라.

**해설**:

**(a)** 발산 계산:

$$\nabla \cdot \vec{X} = \frac{\partial \dot{x}}{\partial x} + \frac{\partial \dot{y}}{\partial y} + \frac{\partial \dot{z}}{\partial z} = -\sigma + (-1) + (-\beta) = -\sigma - 1 - \beta$$

$\sigma=10$, $\beta=8/3$에서:

$$\nabla \cdot \vec{X} = -10 - 1 - 8/3 = -11 - 8/3 = -41/3 \approx -13.67$$

$\nabla \cdot \vec{X} \neq 0$ → 리우빌 정리 **불성립**. 이 계는 해밀턴계가 아니다.

**(b) 물리적 의미**:

발산이 음수이므로 위상 공간 부피가 시간에 따라 **지수적으로 감소**한다.

$$\frac{d}{dt}\text{Vol}(\Omega(t)) = \int_{\Omega(t)} \nabla \cdot \vec{X}\,d^3x = -\frac{41}{3}\,\text{Vol}(\Omega(t))$$

$$\text{Vol}(t) = \text{Vol}(0)\,e^{-(41/3)t}$$

이것은 이 계가 소산(dissipative) 계임을 의미한다. 에너지가 소모되어 넓은 초기 조건들이 결국 좁은 어트랙터로 수렴한다.

**(c) 카오스 + 어트랙터의 공존**:

위상 공간 부피가 0으로 수렴하더라도, 어트랙터 위의 운동은 결정론적이고 카오스적이다. 어트랙터 자체가 **프랙탈 차원**($\approx 2.06$)을 가지는 **이상 어트랙터(strange attractor)**이기 때문이다. 부피가 0에 가깝지만 차원이 정수가 아닌 기묘한 기하학적 구조 위에서 궤적은 결정론적으로 카오스적 운동을 한다.

결정론과의 연결: 결정론적 방정식 → 유일한 해 → 궤적이 서로 교차하지 않음 → 어트랙터가 자기 교차 없이 무한히 감겨있음 → 프랙탈 구조가 필연적이다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: Laplace, P.-S. (1814). *Essai philosophique sur les probabilités*의 "지성(Intelligence)" 논증(악마)과 Norton, J. D. (2003). "Causation as Folk Science"의 결정론 반례를 비교하라. 특히 (1) 라플라스 악마 논증의 숨겨진 가정들을 명시하고, (2) Norton의 돔이 왜 뉴턴 역학의 결정론에 도전하는지, (3) 이 두 텍스트가 "결정론"과 "예측가능성"의 혼동을 어떻게 해소 또는 악화하는지 논하라.

**해설**:

**라플라스 악마의 숨겨진 가정들**:

1. **무한 정밀도**: 초기 조건을 무한 정밀도로 알 수 있다고 가정. 양자역학의 불확정성 원리가 이것을 원리적으로 불가능하게 한다.

2. **유한 계산 시간**: 우주 전체의 역학을 계산하려면 우주 자체보다 큰 연산 장치가 필요할 수 있다. (Bekenstein bound: 유한한 공간의 정보량은 유한하다.)

3. **자기 포함의 역설**: 악마가 우주의 일부라면, 악마 자신의 계산 행위가 우주의 상태를 바꾼다. 자기 참조 역설이다.

4. **뉴턴 역학의 보편성**: 악마는 양자역학, 일반 상대론 없이 뉴턴 역학만으로 충분하다고 가정한다. 실제 우주는 그렇지 않다.

**Norton의 돔**:

반구형 돔의 꼭대기에 놓인 질점. 돔 표면이 $r = h^{3/2}$ 형태(특수한 곡률)일 때, 방정식 $\ddot{r} = r^{1/2}$는 $r(0) = 0$에서 두 가지 해를 가진다:

$$r(t) = 0 \quad (\text{영원히 정지})$$
$$r(t) = \frac{1}{144}(t - T)^4 \quad (T > 0, \text{임의의 시각에 미끄러짐 시작})$$

이 두 번째 해는 $t = T$ 이전에는 $r = 0$이고 이후에는 구르기 시작한다. 인과적 이유 없이 임의의 시각에 운동이 시작될 수 있다.

**왜 도전인가**: 뉴턴 방정식이 유일한 해를 보장하려면 립시츠 조건이 필요하다. $r^{1/2}$는 $r=0$에서 립시츠 연속이 아니다. 따라서 이 계는 결정론적 법칙($F=ma$)을 따름에도 불구하고 미래가 유일하게 결정되지 않는다.

**결정론 vs. 예측가능성**:

- 라플라스는 결정론과 예측가능성을 동일시한다. 그의 악마는 "결정되어 있으면 원리적으로 예측 가능하다"는 주장이다.
- Norton의 반례는 "결정론적 법칙이 결정론적 해를 항상 보장하지 않는다"는 더 근본적인 도전이다.
- 카오스 이론(Lorenz 등)은 세 번째 층위를 추가한다: "결정론적 해가 존재하더라도 유한 정보로는 예측 불가능하다."

이 세 층위를 구분하는 것이 결정론 논쟁을 정확하게 이해하는 열쇠다. 라플라스는 첫 번째 층위에서만 작동했고, Norton은 두 번째 층위를 공격했으며, 카오스 이론은 세 번째 층위를 드러냈다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 리아푸노프 지수 계산: 이중 진자

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 이중 진자에서 리아푸노프 지수 추정
# 두 인접한 초기 조건의 발산률 측정

g = 9.8
l1 = l2 = 1.0
m1 = m2 = 1.0

def double_pendulum(t, y):
    theta1, omega1, theta2, omega2 = y
    delta = theta2 - theta1
    
    den1 = (m1 + m2)*l1 - m2*l1*np.cos(delta)**2
    den2 = (l2/l1)*den1
    
    domega1 = (m2*l1*omega1**2*np.sin(delta)*np.cos(delta)
               + m2*g*np.sin(theta2)*np.cos(delta)
               + m2*l2*omega2**2*np.sin(delta)
               - (m1+m2)*g*np.sin(theta1)) / den1
    
    domega2 = (-m2*l2*omega2**2*np.sin(delta)*np.cos(delta)
               + (m1+m2)*g*np.sin(theta1)*np.cos(delta)
               - (m1+m2)*l1*omega1**2*np.sin(delta)
               - (m1+m2)*g*np.sin(theta2)) / den2
    
    return [omega1, domega1, omega2, domega2]

# 기준 초기 조건 (큰 에너지 → 카오스)
y0 = [np.radians(150), 0, np.radians(150), 0]
eps = 1e-8  # 미소 섭동

# 두 개의 인접한 궤적
t_span = (0, 50)
t_eval = np.linspace(0, 50, 5000)

sol1 = solve_ivp(double_pendulum, t_span, y0, t_eval=t_eval, method='DOP853', rtol=1e-12)
y0_perturbed = [y0[0] + eps, y0[1], y0[2], y0[3]]
sol2 = solve_ivp(double_pendulum, t_span, y0_perturbed, t_eval=t_eval, method='DOP853', rtol=1e-12)

# 궤적 차이
d = np.sqrt(sum((sol1.y[i] - sol2.y[i])**2 for i in range(4)))
d = np.where(d > 0, d, 1e-15)

# 리아푸노프 지수 추정 (초기 선형 증가 구간)
valid_mask = (d > eps) & (d < 1.0)  # 선형화 유효 구간
if np.any(valid_mask):
    t_valid = sol1.t[valid_mask]
    log_d = np.log(d[valid_mask] / eps)
    # 선형 피팅
    coeffs = np.polyfit(t_valid[:min(len(t_valid), 100)], log_d[:min(len(t_valid), 100)], 1)
    lambda_max = coeffs[0]
else:
    lambda_max = float('nan')

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle('결정론적 카오스: 이중 진자의 초기 조건 민감성', fontsize=13)

ax1 = axes[0]
ax1.semilogy(sol1.t, d, 'b-', linewidth=1.5)
ax1.axhline(1.0, color='r', linestyle='--', alpha=0.7, label='발산 임계값')
ax1.set_xlabel('시간 (s)')
ax1.set_ylabel('궤적 차이 $|\\delta(t)|$ (로그 스케일)')
ax1.set_title(f'인접 궤적 발산\n$\\lambda_{{\\max}} \\approx {lambda_max:.2f}$ /s')
ax1.legend()
ax1.grid(True, alpha=0.3)

# 위상 공간 궤적
ax2 = axes[1]
ax2.plot(sol1.y[0], sol1.y[1], 'b-', linewidth=0.5, alpha=0.7, label='기준 궤적')
ax2.set_xlabel('$\\theta_1$ (rad)')
ax2.set_ylabel('$\\omega_1$ (rad/s)')
ax2.set_title('위상 공간 궤적 ($\\theta_1$-$\\omega_1$ 단면)')
ax2.legend()
ax2.grid(True, alpha=0.3)

# 예측 가능 시간
ax3 = axes[2]
precisions = np.array([1e-6, 1e-8, 1e-10, 1e-12, 1e-14])
tolerances = np.array([0.1, 0.1, 0.1, 0.1, 0.1])
if not np.isnan(lambda_max) and lambda_max > 0:
    t_pred = (1/lambda_max) * np.log(tolerances/precisions)
    ax3.semilogx(1/precisions, t_pred, 'ko-', markersize=8)
    ax3.set_xlabel('초기 조건 정밀도의 역수 ($1/\\delta_0$)')
    ax3.set_ylabel('예측 가능 시간 (s)')
    ax3.set_title('$t_{pred} \\propto \\ln(1/\\delta_0)$\n(로그 증가 → 한계 명확)')
    ax3.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('05_lyapunov_determinism.png', dpi=150, bbox_inches='tight')
plt.show()
print(f"추정 최대 리아푸노프 지수: λ_max ≈ {lambda_max:.3f} /s")
print(f"예측 가능 시간 (δ₀=1e-8, ε=0.1): ≈ {np.log(0.1/1e-8)/lambda_max:.1f} s")
```

### 실험 2 — 리우빌 정리: 조화진동자 위상 공간 부피 보존

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 조화진동자에서 리우빌 정리 검증
# 초기 위상 공간 영역의 부피(넓이) 보존 시각화

omega = 1.5  # rad/s

def harmonic_oscillator(t, y):
    x, p = y
    return [p, -omega**2 * x]

# 초기 조건들: 작은 타원 영역
n_points = 200
theta_circle = np.linspace(0, 2*np.pi, n_points)
r_x = 0.2
r_p = 0.3
x0 = 1.0 + r_x * np.cos(theta_circle)
p0 = 0.0 + r_p * np.sin(theta_circle)

t_snapshots = [0, np.pi/(2*omega), np.pi/omega, 3*np.pi/(2*omega), 2*np.pi/omega]
t_max = max(t_snapshots)
t_eval = np.linspace(0, t_max, 1000)

# 각 초기 조건 적분
solutions = []
for xi, pi in zip(x0, p0):
    sol = solve_ivp(harmonic_oscillator, (0, t_max), [xi, pi],
                    t_eval=t_eval, method='DOP853', rtol=1e-12)
    solutions.append(sol)

# 쇼겔레이스(Shoelace) 공식으로 넓이 계산
def polygon_area(x, y):
    n = len(x)
    area = 0.5 * abs(sum(x[i]*y[(i+1)%n] - x[(i+1)%n]*y[i] for i in range(n)))
    return area

fig, axes = plt.subplots(1, len(t_snapshots), figsize=(15, 4))
fig.suptitle('리우빌 정리: 위상 공간 부피 보존 (조화진동자)', fontsize=12)

colors = plt.cm.viridis(np.linspace(0, 1, len(t_snapshots)))
initial_area = polygon_area(x0, p0)

for idx, (t_snap, ax) in enumerate(zip(t_snapshots, axes)):
    snap_idx = np.argmin(np.abs(t_eval - t_snap))
    xs = np.array([sol.y[0][snap_idx] for sol in solutions])
    ps = np.array([sol.y[1][snap_idx] for sol in solutions])
    area = polygon_area(xs, ps)
    
    ax.fill(xs, ps, alpha=0.3, color=colors[idx])
    ax.plot(xs, ps, '-', linewidth=1.5, color=colors[idx])
    ax.set_xlabel('$x$'), ax.set_ylabel('$p$')
    ax.set_title(f't={t_snap:.2f}\n넓이={area:.4f}\n(초기: {initial_area:.4f})')
    ax.set_xlim(-2.5, 2.5), ax.set_ylim(-2.5, 2.5)
    ax.set_aspect('equal'), ax.grid(True, alpha=0.3)
    
    err_pct = abs(area - initial_area)/initial_area * 100
    print(f"t={t_snap:.3f}: 넓이={area:.6f}, 초기 대비 오차={err_pct:.4f}%")

plt.tight_layout()
plt.savefig('05_liouville_theorem.png', dpi=150, bbox_inches='tight')
plt.show()
print("\n넓이가 시간에 따라 보존됨 — 리우빌 정리 수치 검증 완료.")
```

### 실험 3 — 라플라스 악마: 예측 가능성의 한계 시각화

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 단순계(조화진동자: 비카오스)와
# 복잡계(이중 진자: 카오스)에서의 예측 가능성 비교

g = 9.8
omega_ho = 2.0

def harmonic(t, y):
    return [y[1], -omega_ho**2 * y[0]]

def double_pendulum_simple(t, y):
    t1, o1, t2, o2 = y
    d = t2 - t1
    M = 2.0
    den = M - np.cos(d)**2
    do1 = (np.sin(d)*np.cos(d)*o1**2 + g*np.sin(t2)*np.cos(d) + np.sin(d)*o2**2 - M*g*np.sin(t1)) / den
    do2 = (-np.sin(d)*np.cos(d)*o2**2 - g*np.sin(t1)*np.cos(d) - np.sin(d)*o1**2 + M*g*np.sin(t2)*(-1)) / den
    # 간단 버전
    do1 = -(g * np.sin(t1) + np.sin(d)*(o2**2 + o1**2*np.cos(d))) / (2 - np.cos(d)**2)
    do2 = -(g * np.sin(t2)*(-2) + np.sin(d)*(2*o1**2 + o2**2*np.cos(d))*(-1)) / (2 - np.cos(d)**2)
    return [o1, do1, o2, do2]

eps_values = [1e-4, 1e-6, 1e-8]
t_span = (0, 20)
t_eval = np.linspace(0, 20, 2000)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
colors = ['blue', 'green', 'red']

for ax, (system, y0_base, label) in zip(axes, [
    (harmonic, [1.0, 0.0], '조화진동자 (비카오스)'),
    (double_pendulum_simple, [np.radians(150), 0.0, np.radians(150), 0.0], '이중 진자 (카오스)')
]):
    for eps, color in zip(eps_values, colors):
        y0_perturbed = y0_base.copy()
        y0_perturbed[0] += eps
        
        sol_ref = solve_ivp(system, t_span, y0_base, t_eval=t_eval, method='DOP853', rtol=1e-13)
        sol_pert = solve_ivp(system, t_span, y0_perturbed, t_eval=t_eval, method='DOP853', rtol=1e-13)
        
        diff = np.sqrt(sum((sol_ref.y[i] - sol_pert.y[i])**2 for i in range(len(y0_base))))
        ax.semilogy(t_eval, diff + 1e-16, color=color, linewidth=1.5,
                    label=f'$\\delta_0 = 10^{{{int(np.log10(eps))}}}$')
    
    ax.set_xlabel('시간 (s)')
    ax.set_ylabel('궤적 차이 (로그 스케일)')
    ax.set_title(label)
    ax.legend()
    ax.grid(True, alpha=0.3)
    ax.set_ylim(1e-17, 10)

plt.suptitle('라플라스 악마의 한계: 초기 조건 정밀도와 예측 가능성\n(왼쪽: 선형 증가 / 오른쪽: 지수적 발산)', fontsize=11)
plt.tight_layout()
plt.savefig('05_laplace_demon_limits.png', dpi=150, bbox_inches='tight')
plt.show()
print("조화진동자: 오차가 느리게 증가 (예측 오래 유효)")
print("이중 진자:  오차가 지수적으로 증가 (카오스 → 예측 불가)")
print("=> 결정론 ≠ 예측 가능성")
```

---

<div align="center">

[◀ 이전: 구속과 좌표의 저주](./04-constraints-coordinate-curse.md) · [🏠 README](../README.md) · [다음: 일반화 좌표와 자유도 ▶](../ch2-lagrangian/01-generalized-coordinates.md)

</div>
