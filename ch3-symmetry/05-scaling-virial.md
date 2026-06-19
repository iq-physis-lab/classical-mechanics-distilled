# 05. 스케일링 대칭과 비리얼 정리

*퍼텐셜의 동차성이 운동에너지와 퍼텐셜에너지의 시간 평균을 잇는다 — 케플러 문제부터 통계역학까지.*

## 🎯 핵심 질문

케플러 문제에서 행성의 평균 운동에너지는 평균 퍼텐셜에너지의 절반이다: $\langle T\rangle = -\frac{1}{2}\langle V\rangle$. 왜 이런 관계가 성립하고, 이것은 얼마나 일반적인가?

비리얼 정리(Virial Theorem)는 답한다: **퍼텐셜이 거리의 $n$차 동차 함수이면 $2\langle T\rangle = n\langle V\rangle$이 항상 성립한다.** 이 정리는 개별 궤도를 풀 필요 없이, 계의 장기 통계적 성질을 예측한다.

더 깊게 보면, 비리얼 정리는 스케일 변환(scale transformation)이라는 대칭 — 혹은 정확히는 대칭의 부재 — 에서 비롯된다. 동차 퍼텐셜을 가진 계는 특수한 스케일 대칭을 갖고, 그 깨짐이 비리얼 관계를 낳는다. 이것은 → L0 차원 해석의 역학적 깊이이며, → L2 통계역학으로 가는 다리이기도 하다.

## 🌍 어디서 나타나나

**케플러 문제 ($n = -1$):**

$$2\langle T\rangle = -\langle V\rangle \implies E = \langle T\rangle + \langle V\rangle = -\langle T\rangle < 0.$$

총 에너지가 음수이고 평균 운동에너지가 에너지의 절댓값과 같다. 태양계 행성, 쌍성계, 구상성단의 에너지 구조를 기술한다.

**조화진동자 ($n = 2$):**

$$2\langle T\rangle = 2\langle V\rangle \implies \langle T\rangle = \langle V\rangle = \frac{E}{2}.$$

에너지가 운동에너지와 퍼텐셜에너지에 균등 분배된다. 고체 열용량(뒬롱-프티 법칙), 격자 진동의 에너지 분배가 이를 근거로 한다.

**이상 기체 ($n = 0$, 자유 입자):**

벽에 의한 반발 퍼텐셜을 포함하면 비리얼 정리는 $PV = NkT$로 환원된다. 이상 기체 상태 방정식이 비리얼 정리의 특수 경우다.

**별의 내부 구조:** 방사압 지지(복사 압력)와 중력 사이의 균형을 비리얼 정리로 분석한다. 별이 수축할 때 방출하는 중력 에너지의 절반이 열로 방출되고 절반이 내부에너지로 저장된다(캘빈-헬름홀츠 수축).

**핵물질:** 강한 핵력의 유효 퍼텐셜의 동차성(근사적으로)이 핵 결합 에너지의 체적 에너지 항과 관련된다.

## 🔍 직관의 함정

**함정 1: "시간 평균 = 현재 값"의 혼동**

비리얼 정리는 시간 평균에 관한 것이다. $\langle T\rangle = \frac{1}{\tau}\int_0^\tau T\,dt$에서 $\tau \to \infty$. 임의의 시간에 $T = -V/2$가 성립하는 것이 아니다. 타원 궤도에서 $T$와 $V$는 계속 변하지만, 궤도 한 바퀴의 평균이 이 관계를 만족한다.

**함정 2: 비리얼 정리가 비안정 계에도 적용된다는 오해**

비리얼 정리는 **유계(bounded)이고 주기적(또는 에르고딕)인** 계에서만 시간 평균이 수렴한다. 쌍곡선 궤도(탈출 궤도)에서는 $T + V > 0$이고 비리얼 정리가 적용되지 않는다. 정확히는: 계의 "비리얼 양" $G = \sum_i \vec{r}_i\cdot\vec{p}_i$의 시간 변화율이 0이 되는 조건이 필요하다.

**함정 3: 스케일 대칭이 보존량을 낳는다는 기대**

스케일 변환 $\vec{r} \to \lambda\vec{r}$은 연속 변환이다. 그러나 일반적인 동차 퍼텐셜 계에서 이것은 작용의 대칭이 아니고, 따라서 보존량을 직접 낳지 않는다. 대신, "스케일 비대칭"의 귀결로 비리얼 관계가 제약 조건(constraint)으로 등장한다.

예외: $n = -2$ 퍼텐셜($V \propto r^{-2}$, 역제곱 힘)에서는 스케일 대칭이 작용에서 정확히 성립하고, 딜레이션(dilatation) 보존량이 존재한다. 이 경우 계는 원자 물리학에서 "임계"(critical) 거동을 보인다.

**함정 4: "$n$차 동차"의 정의 확인**

$V(\lambda\vec{r}) = \lambda^n V(\vec{r})$에서 $\lambda^n$의 $n$이 양수이면 척력(repulsive)이 가까울 때 약하고, 음수이면 인력(attractive)이 가까울 때 강해진다. 특히 중력/쿨롱 퍼텐셜 $V = -k/r$에서 $n = -1$임에 주의.

## ⚙️ 제1원리 유도

### 1. 비리얼 양의 정의와 시간 미분

$N$개 입자계에서 **비리얼 양(virial quantity)**을 다음과 같이 정의한다:

$$G \equiv \sum_{\alpha=1}^N \vec{r}_\alpha \cdot \vec{p}_\alpha = \sum_\alpha m_\alpha \vec{r}_\alpha \cdot \dot{\vec{r}}_\alpha.$$

이것의 시간 미분:

$$\frac{dG}{dt} = \sum_\alpha m_\alpha |\dot{\vec{r}}_\alpha|^2 + \sum_\alpha \vec{r}_\alpha \cdot m_\alpha\ddot{\vec{r}}_\alpha = 2T + \sum_\alpha \vec{r}_\alpha\cdot\vec{F}_\alpha,$$

여기서 $\vec{F}_\alpha = m_\alpha\ddot{\vec{r}}_\alpha$는 입자 $\alpha$에 작용하는 알짜 힘이다.

### 2. 시간 평균 취하기

시간 구간 $[0, \tau]$에서 평균을 취한다:

$$\frac{1}{\tau}\left[G(\tau) - G(0)\right] = 2\langle T\rangle + \left\langle\sum_\alpha \vec{r}_\alpha\cdot\vec{F}_\alpha\right\rangle.$$

계가 유계이면($|\vec{r}_\alpha|$와 $|\vec{p}_\alpha|$가 유한) $G$는 유한하고, $\tau \to \infty$ 극한에서 좌변이 0으로 간다:

$$0 = 2\langle T\rangle + \left\langle\sum_\alpha \vec{r}_\alpha\cdot\vec{F}_\alpha\right\rangle.$$

따라서

$$\langle T\rangle = -\frac{1}{2}\left\langle\sum_\alpha \vec{r}_\alpha\cdot\vec{F}_\alpha\right\rangle = -\frac{1}{2}\langle\mathcal{W}\rangle,$$

이 $\langle\mathcal{W}\rangle = \left\langle\sum_\alpha \vec{r}_\alpha\cdot\vec{F}_\alpha\right\rangle$를 **클라우지우스 비리얼(Clausius virial)**이라 한다. $\square$

### 3. 동차 퍼텐셜에서의 비리얼 정리

퍼텐셜이 $n$차 동차함수: $V(\lambda\vec{r}_1,\ldots,\lambda\vec{r}_N) = \lambda^n V(\vec{r}_1,\ldots,\vec{r}_N)$.

양변을 $\lambda$에 대해 미분하고 $\lambda = 1$로 놓으면(오일러의 동차 함수 정리):

$$\sum_\alpha \vec{r}_\alpha \cdot \nabla_\alpha V = nV.$$

힘 $\vec{F}_\alpha = -\nabla_\alpha V$이므로:

$$\sum_\alpha \vec{r}_\alpha\cdot\vec{F}_\alpha = -\sum_\alpha \vec{r}_\alpha\cdot\nabla_\alpha V = -nV.$$

비리얼 관계에 대입:

$$\boxed{2\langle T\rangle = n\langle V\rangle.} \quad\square$$

에너지 $E = \langle T\rangle + \langle V\rangle$에서 $\langle T\rangle = nE/(n+2)$, $\langle V\rangle = 2E/(n+2)$ ($n \neq -2$).

**세 가지 즉각적인 적용:**

**(a) 케플러 ($n = -1$):** $2\langle T\rangle = -\langle V\rangle$

$$\langle T\rangle = -E, \quad \langle V\rangle = 2E.$$

($E < 0$이므로 $\langle T\rangle > 0$, $\langle V\rangle < 0$, 정상적.)

**(b) 조화진동자 ($n = 2$):** $2\langle T\rangle = 2\langle V\rangle$

$$\langle T\rangle = \langle V\rangle = \frac{E}{2}.$$

**(c) 자유 입자 ($n = 0$, 이상 기체):** $2\langle T\rangle = 0$이 아니라 벽의 기여를 별도로 처리해야 한다. 하지만 단원자 이상 기체에서 $\langle T\rangle = \frac{3}{2}kT$ (N개 입자, $T$는 온도)와 비리얼을 결합하면 $PV = NkT$가 도출된다. $\square$

### 4. 스케일 변환의 역할

스케일 변환 $\vec{r}_\alpha \to \lambda\vec{r}_\alpha$, $t \to \lambda^{1-n/2}t$ 하에서 동차 퍼텐셜 계의 운동 방정식이 불변임을 보이자.

뉴턴 방정식: $m_\alpha\ddot{\vec{r}}_\alpha = -\nabla_\alpha V$. 스케일 변환 후

$$m_\alpha \frac{d^2(\lambda\vec{r}_\alpha)}{d(\lambda^{1-n/2}t)^2} = m_\alpha \lambda^{n-1}\ddot{\vec{r}}_\alpha.$$

우변: $-\nabla_{(\lambda\vec{r})}V(\lambda\vec{r}) = -\frac{1}{\lambda}\nabla_r(\lambda^n V) = -\lambda^{n-1}\nabla_\alpha V$.

좌변 = 우변: 운동 방정식이 이 스케일 변환에 대해 불변이다. $\square$

이 스케일 불변성의 귀결: 케플러 문제에서 $T \propto a^3$이면($a$: 반장축), 주기의 제곱이 반장축의 세제곱에 비례한다. 즉 **케플러 제3법칙** ($T^2 \propto a^3$)이 스케일 대칭의 직접 귀결이다. $\square$

## 🧪 실험·관측 증거

**구상 성단에서의 비리얼 정리:** 구상 성단(globular cluster)에서 별들의 속도 분산 $\sigma^2$와 크기 $R$, 질량 $M$을 관측하면 $M \approx 5\sigma^2 R / G$ (비리얼 질량 추정). 이것이 은하와 은하단의 "암흑 물질"을 처음 암시한 방법이다(츠비키, 1933).

**고체 열용량 (뒬롱-프티 법칙):** 고체에서 원자의 진동은 조화진동자($n=2$)이므로 비리얼 정리에 의해 $\langle T\rangle = \langle V\rangle = \frac{1}{2}k_BT$. 3차원에서 자유도 6이므로 몰 열용량 $C_V = 3R \approx 24.9\,\text{J/(mol·K)}$. 고온에서 대부분의 고체가 이 값에 수렴하는 것이 실험적으로 검증된다.

**케플러 제3법칙의 정밀 검증:** 태양계 행성들의 $T^2/a^3$이 $10^{-8}$ 정밀도로 일정하다. 이는 뉴턴 중력 + 스케일 대칭의 귀결이다.

**핵 비리얼:** 핵물리학에서 핵의 결합 에너지는 $E_B \approx -16A\,\text{MeV}$ (부피 항). 이것이 동차 퍼텐셜의 비리얼 정리로 설명되는 비율로 나뉜다(운동에너지 대 퍼텐셜에너지).

## 🔬 경계

**유계 궤도 요구:** 비리얼 정리는 장기 시간 평균이 수렴하는 계, 즉 유계 궤도에서만 성립한다. 탈출 궤도(E > 0)에서는 $G = \sum\vec{r}\cdot\vec{p}$가 무한대로 발산하고 시간 평균이 정의되지 않는다.

**에르고딕 가정:** 비리얼 정리의 "시간 평균"은 계가 충분히 오랜 시간 동안 가능한 모든 상태를 골고루 방문한다는 에르고딕 가정에 의존한다. 완전히 적분 가능한 계(토러스 위의 준주기 운동)에서는 이 가정이 성립하지 않을 수 있다.

**$n = -2$ 특이점:** $V \propto r^{-2}$에서 $n + 2 = 0$이 되어 $\langle T\rangle = nE/(n+2)$가 발산한다. 이것은 $r^{-2}$ 퍼텐셜 계가 스케일 불변이기 때문이다 — 정적 평형이 없고 계가 붕괴하거나 팽창한다 (양자역학에서 역제곱 퍼텐셜의 "떨어짐"(fall to the center) 문제).

**자기력의 영향:** 자기력은 항상 속도에 수직이므로 $\vec{F}\cdot\vec{v} = 0$이다. 그러나 비리얼 정리는 $\vec{r}\cdot\vec{F}$에 관한 것이므로 자기력도 기여한다. 플라스마 물리학에서 자기 비리얼 항이 별도로 포함된 "자기유체역학 비리얼 정리"가 필요하다.

**양자 수정:** 양자역학에서 비리얼 정리는 동일한 형태로 성립하지만, 기댓값($\langle\hat{T}\rangle$, $\langle\hat{V}\rangle$)으로 해석된다. 제로점 에너지(zero-point energy)가 포함되고, 이는 무한 우물이나 조화진동자에서 바닥 상태 에너지를 결정하는 데 핵심적이다.

## 🧬 횡단 원리

**→ L0 차원 해석:** 퍼텐셜의 동차성 $V \propto r^n$은 차원 해석에서 길이 척도의 거듭제곱을 결정한다. 비리얼 정리는 이 차원적 구조가 에너지 분배에 미치는 영향이다. 무차원 결합 상수($\alpha = e^2/(4\pi\varepsilon_0\hbar c)$ 등)가 비리얼 비율을 결정한다.

**→ L0 스케일 대칭:** 동차 퍼텐셜이 있는 계의 시간 스케일링 $t \to \lambda^{1-n/2}t$이 케플러 제3법칙 등 "스케일링 법칙"을 낳는다. 이것이 임계 현상(critical phenomena)에서 스케일 불변성과 임계 지수의 전신이다(→ L2 통계역학, 재규격화군).

**→ L2 통계역학:** 에르고딕 계에서 비리얼 정리의 시간 평균은 앙상블 평균으로 대체된다. 비리얼 정리 + 정준 분포 → 등분배 정리(equipartition theorem): 각 이차 자유도는 $\frac{1}{2}k_BT$의 에너지를 갖는다.

**→ L2 천체물리학:** 비리얼 정리는 자기 중력 계(자체 중력으로 묶인 계)의 에너지 구조를 단 하나의 방정식으로 기술한다. 별의 형성, 성운의 붕괴, 은하 역학 모두 비리얼 정리를 사용한다.

**→ L2 고체물리학:** 인과(Born) 모형에서 결정 결합 에너지는 비리얼 정리로 분석된다. 볼 원자 모형에서 보어 반지름이 비리얼 정리의 귀결이다: $\langle T\rangle = -\frac{1}{2}\langle V\rangle$, 따라서 $E = \langle T\rangle < 0$.

## 🪜 창발

비리얼 정리가 미시에서 거시로 창발하는 경로:

**미시 수준 (단입자):** $V = -k/r$인 단입자가 유계 궤도를 그릴 때, 한 주기의 시간 평균으로 $\langle T\rangle = -\frac{1}{2}\langle V\rangle$가 정확히 성립한다.

**중간 수준 (N체):** N개 입자의 중력 계(성단, 은하)에서 내부 충돌과 혼돈 운동에 의해 에르고딕 거동이 나타난다. 시간 평균 대신 입자 앙상블 평균으로 대체 가능해지며, 비리얼 질량 추정 공식이 성립한다.

**거시 수준 (열역학):** $N \to \infty$ 한계에서 비리얼 정리 + 등분배 정리 → 상태 방정식. 이상 기체: $PV = NkT$. 실제 기체: 반데르발스 방정식(분자 간 인력/반발의 비리얼 계수 보정).

$$PV = NkT + B(T)\frac{N^2}{V} + C(T)\frac{N^3}{V^2} + \cdots$$

여기서 $B(T)$는 2차 비리얼 계수, 분자 간 상호작용의 척도다.

**우주론적 수준:** 우주 전체의 중력 에너지와 팽창 운동에너지의 균형이 프리드만 방정식으로 기술되며, 이것은 비리얼 정리의 우주론적 버전이다. 임계 밀도($\Omega = 1$)에서 우주는 정확히 탈출 에너지를 갖는 평탄(flat) 우주가 된다.

## 📐 예측·반증

**예측 1: 케플러 제3법칙.** $V \propto -1/r$이면 주기 $T \propto a^{3/2}$ ($a$: 반장축). 스케일 변환 $r \to \lambda r$, $t \to \lambda^{3/2}t$에서 이 관계가 도출된다. 태양계 행성 데이터가 $10^{-8}$의 정밀도로 확인.

**예측 2: 등분배 정리의 파탄.** 비리얼 정리와 등분배 정리의 결합은 고온 고전 극한에서만 유효하다. 저온에서 양자 효과($kT \ll \hbar\omega$)로 인해 일부 자유도가 "얼어붙는다"(frozen out). 고체 열용량의 저온 감소(아인슈타인-디바이 모형)가 이를 보여 준다. 이것은 비리얼 정리의 위반이 아니라 적용 범위의 경계이다.

**예측 3: 암흑 물질의 비리얼 추정.** 은하단의 온도($\propto \sigma^2$)와 크기로부터 비리얼 질량을 추산하면, 빛으로 관측되는 질량의 5~10배의 "숨겨진 질량"이 필요하다. 이것이 암흑 물질 개념의 최초 증거(츠비키, 1933; 루빈의 회전 곡선, 1970년대).

**잠재적 반증:** 만약 중력이 아주 큰 규모에서 수정된다면(수정 뉴턴 역학, MOND 등), 비리얼 정리를 통한 질량 추정과 광학 질량 간의 불일치가 달리 설명될 수 있다. MOND의 예측과 암흑 물질 모델의 예측을 구분하는 관측이 현재 활발히 진행 중이다.

## 🤔 다음 질문

- 비리얼 정리가 해밀토니안 역학에서는 어떻게 표현되는가? 포아송 괄호로 어떻게 기술하는가? (→ ch4-hamiltonian)
- 등분배 정리가 정확히 무엇이고 비리얼 정리와 어떤 관계인가? 에너지 자유도를 어떻게 세는가? (→ L2 통계역학)
- 임계 현상에서의 스케일 불변성과 재규격화군은 비리얼 정리와 어떻게 연결되는가?
- 자기 중력 계(별, 은하)에서 비리얼 정리를 이용해 붕괴 시간(Jeans 시간)을 어떻게 추정하는가?
- 양자 조화진동자에서 바닥 상태 에너지 $\frac{1}{2}\hbar\omega$를 비리얼 정리와 불확정성 원리로 추정할 수 있는가?

---

```
🧩 Principle  — 동차 퍼텐셜 V(λr)=λⁿV(r) → 유계 계에서 2⟨T⟩=n⟨V⟩; 케플러(n=-1): 2⟨T⟩=-⟨V⟩, 조화(n=2): ⟨T⟩=⟨V⟩.
🔬 Boundary   — 유계 궤도·에르고딕성 필요; n=-2 스케일 불변 계에서 발산; 양자 보정(등분배 파탄) 저온에서 중요.
🪜 Emergence  — 미시 비리얼 → 등분배 정리 → 이상기체 상태방정식 → 비리얼 계수 → 우주론적 비리얼(프리드만 방정식).
```

## 📝 연습문제

**문제 1 (기초)** 2차원 조화진동자 $V = \frac{1}{2}k(x^2 + y^2)$에서 비리얼 정리를 이용하여 $\langle T\rangle = \langle V\rangle = E/2$임을 확인하고, 이것이 등분배 정리($\frac{1}{2}k_BT$의 에너지 분배)와 어떻게 연결되는지 논하라.

<details>
<summary>해설</summary>

$V = \frac{1}{2}k(x^2+y^2)$은 $n=2$ 동차 함수. 비리얼 정리: $2\langle T\rangle = 2\langle V\rangle$, 따라서 $\langle T\rangle = \langle V\rangle$.

$E = \langle T\rangle + \langle V\rangle = 2\langle T\rangle \Rightarrow \langle T\rangle = E/2$, $\langle V\rangle = E/2$. $\square$

직접 확인: $x(t) = A\cos(\omega t + \phi_1)$, $y(t) = B\cos(\omega t + \phi_2)$, $\omega = \sqrt{k/m}$.

$$T = \frac{1}{2}m(\dot{x}^2+\dot{y}^2) = \frac{1}{2}m\omega^2(A^2\sin^2(\omega t+\phi_1) + B^2\sin^2(\omega t+\phi_2)).$$

시간 평균: $\langle\sin^2\rangle = 1/2$, 따라서 $\langle T\rangle = \frac{1}{4}m\omega^2(A^2+B^2)$.

$\langle V\rangle = \frac{1}{4}k(A^2+B^2) = \frac{1}{4}m\omega^2(A^2+B^2) = \langle T\rangle$. $\square$

등분배 연결: 정준 앙상블에서 각 이차 자유도(여기서 4개: $x, y, p_x, p_y$)에 $\frac{1}{2}k_BT$의 에너지. $E_{\text{avg}} = 4\times\frac{1}{2}k_BT = 2k_BT$이고, $\langle T\rangle = \langle V\rangle = k_BT$.
</details>

**문제 2 (심화)** 케플러 문제에서 타원 궤도의 반장축 $a$, 이심률 $e$에 대해 비리얼 정리를 이용하여 총 에너지 $E = -k/(2a)$ ($k = GMm$)를 유도하라. 또한 주기 $T$와 $a$의 관계(케플러 제3법칙)를 스케일 변환으로 유도하라.

<details>
<summary>해설</summary>

**에너지 유도:**

타원 궤도에서 $V = -k/r$, $n = -1$이므로 비리얼 정리: $2\langle T\rangle = -\langle V\rangle$.

$E = \langle T\rangle + \langle V\rangle = \langle T\rangle - 2\langle T\rangle = -\langle T\rangle.$

이제 $\langle 1/r\rangle = 1/a$임을 보여야 한다 (타원의 기하학적 성질).

타원에서 $r = a(1-e^2)/(1+e\cos\theta)$. 면적 요소 $dA = \frac{1}{2}r^2 d\theta$, 총 면적 $A = \pi ab = \pi a^2\sqrt{1-e^2}$.

면적 속도 $\dot{A} = L/(2m)$이므로 주기 $\mathcal{T} = A/\dot{A} = 2\pi mab/L$.

$$\langle\frac{1}{r}\rangle = \frac{1}{\mathcal{T}}\int_0^\mathcal{T}\frac{dt}{r} = \frac{1}{\mathcal{T}}\int_0^{2\pi}\frac{r^2 d\theta/L\cdot m}{r} = \frac{m}{L\mathcal{T}}\int_0^{2\pi}r\,d\theta.$$

$\int_0^{2\pi}r\,d\theta = 2\pi a$ (타원의 평균 반지름). 따라서 $\langle 1/r\rangle = \frac{m\cdot 2\pi a}{L\mathcal{T}} = \frac{2\pi a m}{L\cdot 2\pi m ab/L} = \frac{1}{a}$. $\square$

결론: $\langle V\rangle = -k/a$, $E = -k/(2a)$. $\square$

**케플러 제3법칙:**

스케일 변환 $r\to\lambda r$, $n=-1$: $t\to\lambda^{3/2}t$ (앞에서 유도한 $t\to\lambda^{1-n/2}t = \lambda^{3/2}t$).

따라서 $a \to \lambda a \Rightarrow \mathcal{T}\to\lambda^{3/2}\mathcal{T}$, 즉 $\mathcal{T}^2 \propto a^3$. $\square$
</details>

**문제 3 (논문 비평)** 츠비키(Zwicky, 1933)는 머리털 은하단(Coma cluster)의 은하들의 속도 분산을 측정하여 비리얼 정리로 질량을 추산하고, 이것이 광학적으로 관측되는 질량의 약 400배라고 보고했다(현재는 약 5~10배로 수정). 이 추산의 전제를 비판적으로 분석하고, 어떤 가정들이 오차에 기여하는지 서술하라.

<details>
<summary>해설</summary>

**비리얼 질량 추산의 전제:**

$$M_{\text{vir}} = \frac{5\sigma_r^2 R}{G},$$

여기서 $\sigma_r$은 시선 방향 속도 분산, $R$은 은하단 반지름.

**오차 원인 분석:**

1. **평형 가정:** 비리얼 정리는 역학적으로 완화된(relaxed) 계를 전제한다. 실제로 은하단은 병합(merger)이 진행 중인 경우가 많아 비평형 상태일 수 있다. 비평형 계에서는 $dG/dt \neq 0$이므로 비리얼 정리가 엄밀히 성립하지 않는다.

2. **투영 보정:** 관측되는 것은 3차원 속도 분산 $\sigma^2$가 아니라 시선 방향 성분 $\sigma_r^2$. 등방 분포 가정 하에 $\sigma^2 = 3\sigma_r^2$이지만, 실제 속도 분산이 비등방적이면 이 인자가 틀릴 수 있다.

3. **기하학적 반지름:** 은하단의 "반지름" 정의가 모호하다. 비리얼 반지름($r_{200}$ 등)을 어떻게 정의하느냐에 따라 계산 결과가 달라진다.

4. **총 에너지 vs. 포텐셜:** 자기 에너지 항 $\Omega = -qGM^2/R$ ($q$는 기하 계수)의 $q$ 값이 질량 분포 모양에 의존한다.

5. **비리얼 정리 vs. 투영 효과:** 츠비키 시대에는 은하단의 멤버십 확인이 어려워 전경/배경 은하가 포함되어 속도 분산이 과대 추산됐을 수 있다.

**현재의 수정:** X선 관측(은하단 내 뜨거운 가스)과 중력 렌즈 관측을 조합하면 암흑 물질의 비율은 약 5~10배로 확인되며, 이것이 표준 우주론(ΛCDM)의 핵심 증거 중 하나다. 비리얼 정리 자체의 오류가 아니라 적용 조건과 측정 정밀도의 개선이 차이를 줄였다. $\square$
</details>

## 🧮 수치 실험

### 실험 1 — 케플러 궤도에서 비리얼 정리 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 케플러 문제 (G*M = 1)
def kepler(t, y):
    x, y_pos, vx, vy = y
    r = np.sqrt(x**2 + y_pos**2)
    r = max(r, 1e-6)
    return [vx, vy, -x/r**3, -y_pos/r**3]

# 다양한 이심률의 궤도
eccentricities = [0.0, 0.3, 0.6, 0.9]
fig, axes = plt.subplots(2, 2, figsize=(12, 10))
axes = axes.flatten()

for idx, e in enumerate(eccentricities):
    r0 = 1.0
    v0 = np.sqrt((1+e)/r0)
    y0 = [r0, 0.0, 0.0, v0]

    # 궤도 주기 추정
    a = r0 / (1 - e) if e < 1 else r0
    a = 1.0 / (1 - e) if e < 1 else 5.0  # T_period ~ 2pi*a^{3/2}
    T_period = 2 * np.pi * a**(1.5) if e < 1 else 20.0

    t_span = (0, 5*T_period if e < 0.95 else 50)
    t_eval = np.linspace(*t_span, 20000)

    sol = solve_ivp(kepler, t_span, y0, t_eval=t_eval, rtol=1e-12, method='DOP853')
    x, y_pos, vx, vy = sol.y
    r = np.sqrt(x**2 + y_pos**2)

    T_arr = 0.5*(vx**2 + vy**2)
    V_arr = -1.0/r

    T_mean = np.mean(T_arr)
    V_mean = np.mean(V_arr)
    E = T_mean + V_mean

    virial_ratio = 2*T_mean / (-V_mean)

    axes[idx].plot(sol.t/T_period, T_arr, label='T(t)', alpha=0.7, color='blue', linewidth=0.5)
    axes[idx].plot(sol.t/T_period, V_arr, label='V(t)', alpha=0.7, color='red', linewidth=0.5)
    axes[idx].axhline(T_mean, color='navy', linestyle='--', linewidth=2, label=f'⟨T⟩={T_mean:.4f}')
    axes[idx].axhline(V_mean, color='darkred', linestyle='--', linewidth=2, label=f'⟨V⟩={V_mean:.4f}')
    axes[idx].axhline(-V_mean/2, color='green', linestyle=':', label=f'-⟨V⟩/2={-V_mean/2:.4f}')
    axes[idx].set_title(f'e={e}, 2⟨T⟩/(-⟨V⟩) = {virial_ratio:.5f} (이론: 1.0)')
    axes[idx].legend(fontsize=7)
    axes[idx].set_xlabel('궤도 수 (주기 단위)')
    axes[idx].set_ylabel('에너지')
    if idx == 0:
        axes[idx].set_xlim(0, 3)

plt.suptitle('케플러 궤도 비리얼 정리: 2⟨T⟩ = -⟨V⟩ 수치 검증', fontsize=13)
plt.tight_layout()
plt.savefig('virial_kepler.png', dpi=150)
plt.show()
```

### 실험 2 — 스케일 법칙: 케플러 제3법칙 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def kepler(t, y):
    x, y_pos, vx, vy = y
    r = np.sqrt(x**2 + y_pos**2)
    r = max(r, 1e-8)
    return [vx, vy, -x/r**3, -y_pos/r**3]

def find_period(a, e=0.3):
    """반장축 a, 이심률 e인 케플러 궤도의 주기 수치 계산"""
    r0 = a*(1-e)
    v0 = np.sqrt((1+e)/(a*(1-e)))
    y0 = [r0, 0.0, 0.0, v0]

    T_theory = 2*np.pi*a**1.5
    t_span = (0, 2.5*T_theory)
    t_eval = np.linspace(*t_span, 50000)

    sol = solve_ivp(kepler, t_span, y0, t_eval=t_eval, rtol=1e-12, method='DOP853')
    x, y_pos = sol.y[0], sol.y[1]

    # 근일점 통과 시간으로 주기 측정 (x > 0, y 부호 변환)
    y_sign = np.sign(y_pos)
    crossings = np.where(np.diff(y_sign) > 0)[0]  # 상향 교차 (근일점 근처)

    if len(crossings) >= 2:
        T_numerical = sol.t[crossings[1]] - sol.t[crossings[0]]
        return T_numerical
    return T_theory

semi_axes = np.array([0.5, 0.7, 1.0, 1.5, 2.0, 3.0, 4.0])
periods = np.array([find_period(a, e=0.3) for a in semi_axes])

T_theory = 2*np.pi*semi_axes**1.5

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].loglog(semi_axes, periods, 'bo', markersize=8, label='수치 계산')
axes[0].loglog(semi_axes, T_theory, 'r-', linewidth=2, label='이론 T=2πa^{3/2}')
axes[0].set_xlabel('반장축 a')
axes[0].set_ylabel('주기 T')
axes[0].set_title('케플러 제3법칙: T² ∝ a³')
axes[0].legend()

axes[1].plot(semi_axes, (periods/T_theory - 1)*100, 'g^', markersize=8)
axes[1].axhline(0, color='black', linestyle=':')
axes[1].set_xlabel('반장축 a')
axes[1].set_ylabel('상대 오차 [%]')
axes[1].set_title(f'스케일 법칙 정밀도 (최대 오차: {np.max(np.abs(periods/T_theory - 1))*100:.3f}%)')

plt.tight_layout()
plt.savefig('kepler_third_law_scaling.png', dpi=150)
plt.show()

print("\n케플러 제3법칙 검증:")
print(f"{'a':>8} {'T(수치)':>12} {'T(이론)':>12} {'오차(%)':>10}")
for a, T_num, T_th in zip(semi_axes, periods, T_theory):
    print(f"{a:8.2f} {T_num:12.6f} {T_th:12.6f} {(T_num/T_th-1)*100:10.4f}")
```

### 실험 3 — 다중 퍼텐셜의 비리얼 비율 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def simulate_virial(n_power, label, color):
    """V ∝ r^n 퍼텐셜에서 비리얼 비율 2⟨T⟩/(n⟨V⟩) 계산"""
    if n_power == -1:
        # 케플러
        def ode(t, y):
            x, y_pos, vx, vy = y
            r = np.sqrt(x**2 + y_pos**2); r = max(r, 1e-6)
            return [vx, vy, -x/r**3, -y_pos/r**3]
        y0 = [1.0, 0.0, 0.0, 1.0]
        T_span = (0, 60)
    elif n_power == 2:
        # 조화진동자
        def ode(t, y):
            x, y_pos, vx, vy = y
            return [vx, vy, -x, -y_pos]
        y0 = [1.0, 0.0, 0.0, 1.2]
        T_span = (0, 40)
    else:
        return None

    t_eval = np.linspace(*T_span, 20000)
    sol = solve_ivp(ode, T_span, y0, t_eval=t_eval, rtol=1e-12)
    x, y_pos, vx, vy = sol.y
    r = np.sqrt(x**2 + y_pos**2)

    T_arr = 0.5*(vx**2 + vy**2)
    if n_power == -1:
        V_arr = -1.0/r
    else:
        V_arr = 0.5*(x**2 + y_pos**2)

    # 누적 평균으로 수렴 추적
    T_cumavg = np.cumsum(T_arr)/np.arange(1, len(T_arr)+1)
    V_cumavg = np.cumsum(V_arr)/np.arange(1, len(V_arr)+1)

    return sol.t, T_cumavg, V_cumavg, n_power

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

configs = [(-1, 'V∝1/r (케플러, n=-1)', 'blue'), (2, 'V∝r² (조화, n=2)', 'red')]

for n, label, color in configs:
    result = simulate_virial(n, label, color)
    if result is None: continue
    t, T_avg, V_avg, n_pow = result

    # 비리얼 비율: 이론값 = 1.0 (→ 2⟨T⟩ = n⟨V⟩)
    ratio = 2*T_avg / (n_pow * V_avg)

    axes[0].plot(t, ratio, color=color, label=label, linewidth=1.5)
    axes[1].plot(t, T_avg, color=color, linewidth=1.5, label=f'⟨T⟩ {label[:7]}')
    axes[1].plot(t, n_pow/2*V_avg, color=color, linestyle='--', linewidth=1.5, label=f'n/2·⟨V⟩ {label[:7]}')

axes[0].axhline(1.0, color='black', linestyle=':', linewidth=2, label='이론값 = 1')
axes[0].set_ylim(0, 2)
axes[0].set_xlabel('시간 t')
axes[0].set_ylabel('2⟨T⟩/(n⟨V⟩) 누적 평균')
axes[0].set_title('비리얼 정리 수렴: 2⟨T⟩/(n⟨V⟩) → 1')
axes[0].legend(fontsize=8)

axes[1].set_xlabel('시간 t')
axes[1].set_ylabel('에너지')
axes[1].set_title('⟨T⟩ vs n/2·⟨V⟩ (수렴 시 일치)')
axes[1].legend(fontsize=7)

plt.tight_layout()
plt.savefig('virial_comparison.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 갈릴레이 군과 추가 보존량](./04-galilean-group.md) · [🏠 README](../README.md) · [다음: 르장드르 변환 ▶](../ch4-hamiltonian/01-legendre-transform.md)

</div>
