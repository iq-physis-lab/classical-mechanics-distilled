# 03. 운동량·각운동량

*공간이 균일하면 총운동량이 보존되고, 등방적이면 총각운동량이 보존된다 — 두 보존 법칙의 기하학적 기원.*

## 🎯 핵심 질문

왜 충돌할 때 총운동량은 변하지 않는가? 왜 행성은 태양을 중심으로 공전하며 면적을 일정한 속도로 쓸어 내는가?

이 두 질문의 답은 같은 원천에서 나온다: **공간의 대칭성.** 물리 법칙이 어느 방향을 특별히 선호하지 않는다면(회전 대칭), 각운동량이 보존된다. 공간의 어떤 위치도 특별하지 않다면(병진 대칭), 운동량이 보존된다.

뇌터 정리(→ 01-noether-theorem.md)의 렌즈를 통해 이 두 보존 법칙이 어떻게 공간의 기하학에서 필연적으로 도출되는지 추적한다. 그리고 각운동량 보존이 케플러 제2법칙(면적 법칙)과 어떻게 연결되는지, 더 나아가 행성 궤도가 단순히 타원이 되는 이유를 이해한다.

## 🌍 어디서 나타나나

**선운동량 보존의 현장:**
- 당구공 충돌, 아이스 스케이팅 선수가 밀치는 순간, 총기 반동
- 로켓 추진: 분사 가스 운동량 = 로켓 역방향 운동량
- 입자 가속기: 충돌 전후 총운동량 보존이 새 입자 생성의 기초
- 우주선의 궤도 수정: $\Delta v$와 운동량 교환

**각운동량 보존의 현장:**
- 태양계 행성 궤도(케플러 제2법칙)
- 피겨 스케이팅 선수의 회전 가속(팔을 오므릴 때)
- 자이로스코프의 세차(precession)
- 별의 형성: 성간 구름이 붕괴할 때 회전 속도 증가
- 블랙홀 강착 원반(accretion disk)의 이너 에지

**미묘한 경우 — 대칭이 깨진 상황:**
- 지구의 자전이 느려짐(달의 조석으로 대칭 깨짐 → 각운동량 일부 달로 이전)
- 대기 중 운동(코리올리 힘 → 회전계에서의 비보존)
- 자기장 속 대전 입자(외부 벡터 퍼텐셜이 공간 대칭을 부분적으로 깸)

## 🔍 직관의 함정

**함정 1: 내력과 외력의 혼동**

뉴턴 제3법칙을 배울 때 "내력은 서로 상쇄된다"라고 배우지만, 이것이 왜 그런지 — 그리고 항상 그런지 — 는 불분명하다. 라그랑주 형식은 이것이 공간 균일성(병진 대칭)의 귀결임을 명확히 한다. 상호작용이 두 입자의 상대 좌표만 의존하면 내력은 자동으로 상쇄된다.

**함정 2: "각운동량 보존 = 원형 궤도"**

각운동량이 보존되어도 궤도는 타원, 포물선, 쌍곡선 등 다양하다. 각운동량 보존이 보장하는 것은 운동이 한 평면 안에 있다는 것(→ 벡터 $\vec{L}$에 수직인 평면)과 면적속도가 일정하다는 것이다. 궤도의 구체적인 형태는 에너지와 각운동량 두 보존량 함께가 결정한다.

**함정 3: 각운동량의 기준점 의존성**

$\vec{L} = \vec{r} \times \vec{p}$에서 $\vec{r}$은 기준점(원점)에서 측정된다. 기준점을 바꾸면 $\vec{L}$의 값이 달라진다. 그러나 **총** 각운동량이 보존되는지 여부는 계의 회전 대칭 여부에 달려 있고, 기준점 선택과는 독립적이다.

**함정 4: 중심력만이 각운동량을 보존한다?**

중심력은 각운동량 보존의 충분 조건이지만, 필요 조건은 아니다. 실제로 중심력은 회전 대칭의 한 특수 경우다. 더 일반적으로, 라그랑지안이 특정 축에 대한 회전에 대해 불변이면 그 축에 대한 각운동량이 보존된다.

## ⚙️ 제1원리 유도

### 1. 공간 병진 대칭 → 선운동량 보존

$N$개 입자의 계를 고려한다:

$$L = \sum_\alpha \frac{1}{2}m_\alpha |\dot{\vec{r}}_\alpha|^2 - V(\vec{r}_1, \ldots, \vec{r}_N).$$

**병진 변환:** $\hat{n}$ 방향 무한소 병진 $\vec{r}_\alpha \to \vec{r}_\alpha + \varepsilon\hat{n}$을 가하면

$$\delta L = \sum_\alpha \frac{\partial L}{\partial \vec{r}_\alpha}\cdot\varepsilon\hat{n} = -\varepsilon\hat{n}\cdot\sum_\alpha \nabla_\alpha V.$$

이것이 0이 되려면 $\hat{n}\cdot\sum_\alpha \nabla_\alpha V = 0$이어야 한다.

**대칭 조건:** 퍼텐셜 $V$가 입자들의 상대 좌표 $\vec{r}_\alpha - \vec{r}_\beta$에만 의존하면

$$\nabla_\alpha V = \sum_{\beta\neq\alpha} \frac{\partial V}{\partial (\vec{r}_\alpha - \vec{r}_\beta)},$$

$$\sum_\alpha \nabla_\alpha V = \sum_{\alpha < \beta} \left[\nabla_\alpha V_{\alpha\beta} + \nabla_\beta V_{\alpha\beta}\right] = \sum_{\alpha<\beta}\left[\frac{\partial V_{\alpha\beta}}{\partial(\vec{r}_\alpha-\vec{r}_\beta)} - \frac{\partial V_{\alpha\beta}}{\partial(\vec{r}_\alpha-\vec{r}_\beta)}\right] = 0.$$

따라서 $\delta L = 0$이다: 라그랑지안은 임의 방향 병진에 대해 불변이다.

**뇌터 보존량:** $\delta q_\alpha = \hat{n}$, $\Lambda = 0$이면

$$Q = \sum_\alpha \frac{\partial L}{\partial \dot{\vec{r}}_\alpha}\cdot\hat{n} = \hat{n}\cdot\sum_\alpha m_\alpha\dot{\vec{r}}_\alpha = \hat{n}\cdot\vec{P}.$$

$\hat{n}$이 임의적이므로 **총 선운동량**

$$\boxed{\vec{P} = \sum_\alpha m_\alpha \dot{\vec{r}}_\alpha}$$

이 보존된다. $\frac{d\vec{P}}{dt} = 0$. $\square$

이것의 역학적 함의: $\frac{d\vec{P}}{dt} = \sum_\alpha m_\alpha \ddot{\vec{r}}_\alpha = \vec{F}_{\text{ext}}$이므로, 외력이 없으면 총운동량이 보존된다. 내력의 합 $\sum_\alpha \vec{F}_\alpha^{\text{int}} = 0$이라는 것은 뉴턴 제3법칙의 라그랑주 번역이다.

---

### 2. 회전 대칭 → 각운동량 보존

**회전 변환:** $\hat{n}$축 주위의 무한소 회전 $\vec{r}_\alpha \to \vec{r}_\alpha + \varepsilon(\hat{n}\times\vec{r}_\alpha)$, 속도는 $\dot{\vec{r}}_\alpha \to \dot{\vec{r}}_\alpha + \varepsilon(\hat{n}\times\dot{\vec{r}}_\alpha)$.

운동에너지의 변화: $\delta T = \sum_\alpha m_\alpha\dot{\vec{r}}_\alpha\cdot\varepsilon(\hat{n}\times\dot{\vec{r}}_\alpha) = \varepsilon\hat{n}\cdot\sum_\alpha m_\alpha(\dot{\vec{r}}_\alpha\times\dot{\vec{r}}_\alpha) = 0$.

퍼텐셜의 변화: $V$가 $|\vec{r}_\alpha - \vec{r}_\beta|$에만 의존하면, 거리는 회전에 불변이므로 $\delta V = 0$.

따라서 $\delta L = 0$: 라그랑지안은 회전에 대해 불변이다.

**뇌터 보존량:** $\delta\vec{r}_\alpha = \hat{n}\times\vec{r}_\alpha$이면

$$Q = \sum_\alpha \frac{\partial L}{\partial\dot{\vec{r}}_\alpha}\cdot(\hat{n}\times\vec{r}_\alpha) = \sum_\alpha m_\alpha\dot{\vec{r}}_\alpha\cdot(\hat{n}\times\vec{r}_\alpha) = \hat{n}\cdot\sum_\alpha \vec{r}_\alpha\times(m_\alpha\dot{\vec{r}}_\alpha) = \hat{n}\cdot\vec{L}.$$

$\hat{n}$이 임의적이므로 **총 각운동량**

$$\boxed{\vec{L} = \sum_\alpha \vec{r}_\alpha \times m_\alpha\dot{\vec{r}}_\alpha}$$

이 보존된다. $\frac{d\vec{L}}{dt} = 0$. $\square$

---

### 3. 중심력에서 각운동량 보존 → 케플러 제2법칙

단일 입자가 원점 방향 중심력 $\vec{F} = f(r)\hat{r}$을 받는 경우, 퍼텐셜 $V = V(r)$은 회전 대칭을 가진다. 따라서 각운동량 $\vec{L} = \vec{r}\times m\dot{\vec{r}}$이 보존된다.

$\vec{L}$이 상수이므로 $\vec{r}$와 $\dot{\vec{r}}$ 모두 $\vec{L}$에 수직이다. **운동은 $\vec{L}$에 수직인 평면(궤도면) 안에 국한된다.** $\square$

**면적속도:** 시간 $dt$ 동안 반경 벡터가 쓸어 내는 면적은

$$dA = \frac{1}{2}|\vec{r}\times\vec{v}\,dt| = \frac{|\vec{L}|}{2m}dt.$$

따라서

$$\frac{dA}{dt} = \frac{L}{2m} = \text{const},$$

이것이 **케플러 제2법칙(면적 법칙)**이다. 행성은 근일점(태양에 가까울 때)에서 빠르고 원일점(멀 때)에서 느린데, 이는 각운동량 보존의 직접적 결과다. $\square$

## 🧪 실험·관측 증거

**케플러 제2법칙의 정밀 검증:** 화성 궤도를 이용한 케플러 자신의 측정(1609)이 시작이었고, 현대 천체역학은 행성 레이더 거리 측정으로 $10^{-9}$ 수준의 정밀도로 면적 법칙을 확인한다.

**충돌 실험:** SLAC, CERN의 전자-양전자 충돌 실험에서 총 3-운동량 보존이 $10^{-4}$ 이하의 불확도로 확인된다. 검출되지 않은 중성미자가 있을 때 "잃어버린 운동량"으로 그 존재를 추론한다(바이마이스터 실험, 1936).

**피겨 스케이팅 각운동량 보존:** 팔을 몸쪽으로 당기면 회전 반경 $r$이 줄어 각속도 $\omega$가 증가. $L = I\omega = mr^2\omega = \text{const}$가 측정된다. 스포츠 물리학 실험에서 $5\%$ 이내로 확인.

**중성자별 자전:** 원래 별이 붕괴하여 중성자별이 될 때, 반지름이 $10^4$ 배 줄면 자전 주기가 $10^8$ 배 빨라진다($L = I\omega = \text{const}$). 펄사(pulsar) 자전 주기가 밀리초 수준인 것이 이의 증거다.

## 🔬 경계

**전자기력에서의 수정:** 자기장 속 대전 입자는 로렌츠 힘을 받는다. $\vec{F} = q\vec{v}\times\vec{B}$는 속도에 수직이므로 일을 하지 않지만(에너지 보존), 운동량을 바꾼다. 총 운동량 보존은 장의 운동량까지 포함해야 한다:

$$\vec{p}_{\text{mech}} + \vec{p}_{\text{field}} = \text{const}, \quad \vec{p}_{\text{field}} = \varepsilon_0 \int (\vec{E}\times\vec{B})\,d^3r.$$

이는 전자기장 라그랑지안의 공간 병진 대칭에서 비롯된다(→ L2 전자기학).

**일반 상대성:** 강한 중력장(블랙홀 주변)에서 각운동량 보존은 여전히 성립하지만, 각운동량의 정의가 달라진다. 커 블랙홀(회전하는 블랙홀)에서는 틀 끌림(frame-dragging) 효과로 인해 각운동량이 보존되지만 평평한 시공간과 다른 방식으로 표현된다.

**양자역학:** 궤도 각운동량 $\hat{L}_z$의 양자화 — 측정값이 $m\hbar$로 이산적이다. 각운동량 보존의 연속적 형태가 양자 버전에서 여전히 성립하지만, 불확정성 원리로 인해 세 성분을 동시에 알 수 없다.

**비가환 기하학에서의 수정:** 모야(Moyal) 대수로 기술되는 비가환 시공간에서는 운동량 보존 법칙이 수정될 수 있다. 이는 플랑크 규모에서의 시공간 구조에 대한 가설과 관련된다.

## 🧬 횡단 원리

**→ L0 대칭 (군론):** 3차원 공간의 병진군 $\mathbb{R}^3$의 생성원이 운동량 연산자 $\vec{p}$이고, 회전군 SO(3)의 생성원이 각운동량 연산자 $\vec{L}$이다. 두 군이 함께 유클리드 군 E(3)을 이룬다.

**→ L0 차원 해석:** $[L_{\text{ang}}] = \text{ML}^2\text{T}^{-1} = [\hbar]$. 각운동량이 플랑크 상수와 같은 차원을 갖는다는 것은 양자화의 선구자적 예측이었다(보어, 1913).

**→ L2 강체역학:** 강체에서 각운동량 $\vec{L} = I\vec{\omega}$이며, 관성 텐서 $I$가 등장한다. 토크가 없으면 $\vec{L}$이 보존되지만 $\vec{\omega}$는 변할 수 있다(자이로 세차, 유체역학적 불안정).

**→ L2 양자역학:** 리(Lie) 대수 $[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$가 SO(3)의 각운동량 대수다. 구면 조화 함수 $Y_l^m(\theta,\phi)$가 이 대수의 표현이다. 수소 원자의 에너지 준위 구조가 회전 대칭에서 비롯된다.

**→ L2 유체역학:** 켈빈 순환 정리(Kelvin circulation theorem)는 비점성 유체에서 순환이 보존된다는 것이다. 이는 유체 역학 버전의 각운동량 보존이다. 토네이도, 허리케인의 소용돌이 유지가 이의 결과다.

## 🪜 창발

거시 규모에서 각운동량 보존이 어떻게 창발적 구조를 만드는가?

**은하 형성:** 원시 성간 구름(gas cloud)이 자체 중력으로 붕괴할 때, 초기 미세한 회전(은하계 규모의 각운동량)이 증폭된다. 붕괴하면서 $r$이 줄고, $L = mr^2\omega = \text{const}$이므로 $\omega \propto r^{-2}$로 급증. 결과는 회전하는 원반 은하다.

**항성 원반:** 같은 이유로 태양계 형성 시 행성들이 거의 같은 평면에서 같은 방향으로 돈다(각운동량의 방향 보존).

**양자 소용돌이:** 초유체($^4$He, BEC)에서 각운동량 보존과 양자화가 결합하여 양자화된 소용돌이(quantized vortex)가 형성된다. 각각의 소용돌이는 $\hbar$의 정수 배의 각운동량을 갖는다.

**생물학적 나선:** 달팽이 껍데기, DNA의 이중 나선 — 이것들은 각운동량 보존과 직접 연관되지는 않지만, 회전 대칭에서의 창발적 구조라는 더 넓은 원리(에너지 최소화 + 기하학적 제약)의 사례다.

## 📐 예측·반증

**예측 1:** 고립된 계에서 외력이 없으면 총선운동량은 변하지 않아야 한다. 외력이 없는데 운동량이 변하는 것이 관측된다면, 감지되지 않은 입자(중성미노, 중력자 등)가 운동량을 가져갔거나, 아니면 공간 균일성이 깨진 것이다.

**예측 2:** 중심력 문제에서 궤도는 항상 닫힌 평면 곡선이어야 한다(베르트랑 정리: 거듭제곱 퍼텐셜 $V \propto r^n$에서 모든 유계 궤도가 닫히는 경우는 $n=2$(조화진동자)와 $n=-1$(케플러) 뿐).

**예측 3 (반증 가능):** 만약 회전 대칭이 아주 미세하게 깨진다면(예: 공간의 거대 규모 이방성), 각운동량 보존에 미세한 위반이 있어야 한다. 아스트로메트리 임무(가이아, 히파르코스)는 $10^{-12}$ rad/yr 수준에서 이러한 위반을 탐색할 수 있다.

**케플러 제2법칙의 정밀 검증:** 수성 근일점 세차(43초/세기)는 일반 상대성 보정이 필요하다. 뉴턴 역학만으로는 설명이 안 되며, 이는 각운동량 보존 법칙 자체의 위반이 아니라 퍼텐셜 형태의 수정(1/r → 일반 상대론적 수정)의 결과다.

## 🤔 다음 질문

- 갈릴레이 대칭군에는 병진과 회전 외에 어떤 대칭이 더 있는가? 그것이 어떤 보존량을 낳는가? (→ 04-galilean-group.md)
- 비가환 각운동량 성분의 양자화는 어떻게 이루어지는가? 리 대수와 어떻게 연결되는가?
- 각운동량이 보존되는 계에서 루트 번호의 룬게-렌즈(Runge-Lenz) 벡터는 무엇이고, 그것이 어떤 숨겨진 대칭에서 비롯되는가?
- 비보존 계(마찰이 있는 계)에서 각운동량의 시간 변화율이 외부 토크와 같다는 것은 어떻게 유도하는가?
- 유체 역학에서 켈빈 순환 정리와 나비에-스토크스 방정식의 관계는?

---

```
🧩 Principle  — 공간 병진 대칭 → 총운동량 P 보존; 회전 대칭 → 총각운동량 L 보존. 중심력 → 면적속도 일정 (케플러 2법칙).
🔬 Boundary   — 외부 장(전자기, 중력)이 대칭을 깨면 보존이 깨짐; 보존을 회복하려면 장의 기여를 포함해야 함.
🪜 Emergence  — 미시 회전 대칭 → 거시적 각운동량 보존 → 은하 원반, 행성계, 펄사 자전 가속 등 천체 구조 창발.
```

## 📝 연습문제

**문제 1 (기초)** 2차원 중심력 $V = \frac{1}{2}kr^2$ (이차원 조화진동자)에서 각운동량을 구하고, 그것이 보존됨을 오일러-라그랑주 방정식으로 직접 확인하라. 또한 궤도가 타원임을 보여라.

<details>
<summary>해설</summary>

극좌표 $(r, \phi)$에서 $L = \frac{1}{2}m(\dot{r}^2 + r^2\dot{\phi}^2) - \frac{1}{2}kr^2$.

$\phi$가 순환 좌표이므로($\partial L/\partial \phi = 0$):

$$\frac{\partial L}{\partial\dot\phi} = mr^2\dot\phi \equiv l = \text{const}.$$

이것이 각운동량이다. 운동 방정식:

$$\ddot{r} - r\dot\phi^2 + \frac{k}{m}r = 0, \quad \frac{d}{dt}(mr^2\dot\phi) = 0.$$

$u = 1/r$, $l = mr^2\dot\phi$ 치환 후 비데 방정식(Binet equation)을 이용하면 $u(\phi)$가 단순조화 함수이고, 역으로 $r(\phi)$가 타원(또는 원)이 됨을 보일 수 있다. 카르테시안에서는 $\ddot{x} = -(k/m)x$, $\ddot{y} = -(k/m)y$가 분리되어 각각 SHO이고, 일반 해가 위상차 있는 두 사인파 → 타원 궤도. $\square$
</details>

**문제 2 (심화)** $N=3$ 입자 계에서 퍼텐셜이 상대 좌표에만 의존한다고 가정하자: $V = V_{12}(|\vec{r}_1-\vec{r}_2|) + V_{23}(|\vec{r}_2-\vec{r}_3|) + V_{31}(|\vec{r}_3-\vec{r}_1|)$. 총 각운동량 $\vec{L} = \sum_{i=1}^3 \vec{r}_i\times m_i\dot{\vec{r}}_i$의 시간 미분을 직접 계산하여 $d\vec{L}/dt = 0$임을 증명하라.

<details>
<summary>해설</summary>

$$\frac{d\vec{L}}{dt} = \sum_i m_i(\dot{\vec{r}}_i\times\dot{\vec{r}}_i) + \sum_i \vec{r}_i\times m_i\ddot{\vec{r}}_i = \sum_i \vec{r}_i\times\vec{F}_i.$$

(첫 항은 $\vec{v}\times\vec{v} = 0$으로 소멸.)

$\vec{F}_i = -\nabla_i V$이다. 쌍별로 계산:

$$\vec{r}_1\times\vec{F}_{12} + \vec{r}_2\times\vec{F}_{21}$$

여기서 $\vec{F}_{12} = f_{12}(\vec{r}_1-\vec{r}_2)/|\vec{r}_1-\vec{r}_2|$이고 $\vec{F}_{21} = -\vec{F}_{12}$ (제3법칙). 따라서

$$\vec{r}_1\times\vec{F}_{12} + \vec{r}_2\times(-\vec{F}_{12}) = (\vec{r}_1 - \vec{r}_2)\times\vec{F}_{12} \propto (\vec{r}_1-\vec{r}_2)\times(\vec{r}_1-\vec{r}_2) = 0.$$

세 쌍 모두 이렇게 소멸하므로 $d\vec{L}/dt = 0$. $\square$ 핵심: 내력이 두 입자를 잇는 선을 따라 작용할 때(중심력 조건) 토크가 쌍으로 상쇄된다.
</details>

**문제 3 (논문 비평)** 라플라스-룽게-렌즈(LRL) 벡터 $\vec{A} = \vec{p}\times\vec{L} - mk\hat{r}$는 케플러 문제($V = -k/r$)에서 보존된다. 이것이 뇌터 정리의 어떤 대칭에 대응하는지 논하고, 케플러 문제의 숨겨진 SO(4) 대칭(에너지 $E < 0$ 경우)과 연결하여 설명하라. (참고: Goldstein (1975), "Prehistory of the Runge-Lenz Vector")

<details>
<summary>해설</summary>

LRL 벡터는 운동 방정식에서 직접 $d\vec{A}/dt = 0$임을 확인할 수 있다:

$$\frac{d\vec{A}}{dt} = \dot{\vec{p}}\times\vec{L} + \vec{p}\times\dot{\vec{L}} - mk\frac{d\hat{r}}{dt}.$$

$\dot{\vec{L}} = 0$(각운동량 보존), $\dot{\vec{p}} = -k\hat{r}/r^2$을 이용하면 $d\vec{A}/dt = 0$.

뇌터 대응 대칭: 파울리(1926)와 푹스(1935)가 보인 것처럼, LRL 벡터 보존은 3차원 케플러 문제가 실제로는 4차원 공간에서의 자유 입자로 해석될 수 있다는 "숨겨진 대칭"의 결과다. 에너지 $E < 0$인 유계 궤도에서 속도 공간(hodograph)이 4차원 구 $S^3$에 투영되고, 이 구의 회전 대칭 SO(4)가 LRL 벡터를 생성한다.

역사적 의의: Goldstein(1975)의 논문은 이 벡터가 라플라스(1798), 해밀턴(1845), 룽게(1919), 렌즈(1924)에 의해 독립적으로 발견되었음을 추적한다. 양자역학에서는 수소 원자의 에너지 준위 축퇴($n^2$겹)가 바로 이 SO(4) 대칭에서 비롯된다. $\square$
</details>

## 🧮 수치 실험

### 실험 1 — 케플러 궤도에서 면적 법칙 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 케플러 문제 (2D, 단위: G=M=1)
def kepler(t, y):
    x, y_pos, vx, vy = y
    r = np.sqrt(x**2 + y_pos**2)
    ax = -x / r**3
    ay = -y_pos / r**3
    return [vx, vy, ax, ay]

# 초기 조건 (타원 궤도: 이심률 e=0.6)
e = 0.6
r0 = 1.0
v0 = np.sqrt((1 + e) / r0)  # 근일점 속도
y0 = [r0, 0.0, 0.0, v0]

t_span = (0, 10)
t_eval = np.linspace(*t_span, 5000)
sol = solve_ivp(kepler, t_span, y0, t_eval=t_eval, rtol=1e-12)

x, y_pos, vx, vy = sol.y
r = np.sqrt(x**2 + y_pos**2)

# 각운동량 L = r × v (z 성분)
L = x * vy - y_pos * vx

# 면적속도 dA/dt = L/2
dA_dt = L / 2

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

axes[0].plot(x, y_pos, color='steelblue')
axes[0].plot(0, 0, 'yo', markersize=10, label='태양')
axes[0].set_aspect('equal')
axes[0].set_xlabel('x'); axes[0].set_ylabel('y')
axes[0].set_title(f'케플러 타원 궤도 (e = {e})')
axes[0].legend()

axes[1].plot(sol.t, L, color='green', label='각운동량 L')
axes[1].axhline(L[0], color='red', linestyle=':', label=f'L₀ = {L[0]:.6f}')
axes[1].set_xlabel('시간 t')
axes[1].set_title(f'각운동량 보존: max|ΔL| = {np.max(np.abs(L-L[0])):.2e}')
axes[1].legend()

axes[2].plot(sol.t, dA_dt, color='orange', label='면적속도 dA/dt')
axes[2].axhline(L[0]/2, color='red', linestyle=':', label=f'이론값 = {L[0]/2:.4f}')
axes[2].set_xlabel('시간 t')
axes[2].set_title('케플러 제2법칙: 면적속도 일정')
axes[2].legend()

plt.tight_layout()
plt.savefig('kepler_angular_momentum.png', dpi=150)
plt.show()
```

### 실험 2 — 충돌에서 총운동량 보존

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 2입자 충돌 시뮬레이션 (반발력 퍼텐셜 V = k/r)
m1, m2 = 1.0, 2.0
k_rep = 2.0  # 반발력 세기

def two_body(t, y):
    x1, y1, x2, y2, vx1, vy1, vx2, vy2 = y
    dx = x2 - x1; dy = y2 - y1
    r = np.sqrt(dx**2 + dy**2)
    r = max(r, 0.01)  # 충돌 방지
    F = k_rep / r**3
    ax1 = F * dx / m1;  ay1 = F * dy / m1
    ax2 = -F * dx / m2; ay2 = -F * dy / m2
    return [vx1, vy1, vx2, vy2, ax1, ay1, ax2, ay2]

# 초기 조건: 두 입자가 비스듬히 접근
y0 = [-5.0, 0.5,   5.0, -0.5,   2.0, 0.0,  -2.0, 0.0]
t_span = (0, 8)
t_eval = np.linspace(*t_span, 3000)

sol = solve_ivp(two_body, t_span, y0, t_eval=t_eval, rtol=1e-10)
x1, y1, x2, y2, vx1, vy1, vx2, vy2 = sol.y

# 총 운동량
Px = m1*vx1 + m2*vx2
Py = m1*vy1 + m2*vy2

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(x1, y1, color='blue', label=f'입자 1 (m={m1})')
axes[0].plot(x2, y2, color='red', label=f'입자 2 (m={m2})')
axes[0].plot(x1[0], y1[0], 'bs', markersize=8)
axes[0].plot(x2[0], y2[0], 'rs', markersize=8)
axes[0].set_xlabel('x'); axes[0].set_ylabel('y')
axes[0].set_title('2입자 산란 궤도')
axes[0].legend()

axes[1].plot(sol.t, Px, color='blue', label='Pₓ (총)')
axes[1].plot(sol.t, Py, color='red', label='Py (총)')
axes[1].axhline(Px[0], color='blue', linestyle=':', alpha=0.5)
axes[1].axhline(Py[0], color='red', linestyle=':', alpha=0.5)
axes[1].set_xlabel('시간 t')
axes[1].set_ylabel('운동량')
axes[1].set_title(f'총 운동량 보존: max|ΔP| = {max(np.max(np.abs(Px-Px[0])), np.max(np.abs(Py-Py[0]))):.2e}')
axes[1].legend()

plt.tight_layout()
plt.savefig('momentum_conservation_collision.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 에너지 보존의 조건](./02-energy-conservation.md) · [🏠 README](../README.md) · [다음: 갈릴레이 군과 추가 보존량 ▶](./04-galilean-group.md)

</div>
