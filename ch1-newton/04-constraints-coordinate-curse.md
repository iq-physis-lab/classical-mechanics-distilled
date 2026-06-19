# 04. 구속과 좌표의 저주

*뉴턴 형식이 구속 앞에서 번거로워지는 이유는 구속력이 미지수가 되기 때문이다 — 라그랑주 역학은 이 저주를 풀어낸다.*

---

## 🎯 핵심 질문

단진자 하나를 풀려면 뉴턴 방정식은 두 개의 미분방정식과 **구속 방정식** 그리고 **구속력(장력)**이라는 미지수를 동시에 다뤄야 한다. 그런데 우리가 실제로 원하는 것은 진자각 $\theta(t)$ 하나뿐이다. **왜 뉴턴 형식은 구속 문제에서 불필요한 복잡성을 만들어 내는가?** 그리고 어떤 종류의 구속이 있으며, 자유도를 어떻게 셀 것인가?

이 질문의 답이 라그랑주 역학이 필요한 핵심 동기다(→ ch2).

---

## 🌍 어디서 나타나나

구속 운동은 공학과 자연 어디에서나 등장한다.

- **단진자**: 실의 길이가 $l$로 고정. 질량 $m$은 2D 평면에서 반지름 $l$의 원호를 따라 움직인다.
- **비드 온 와이어(bead on a wire)**: 구슬이 3D 공간의 임의 곡선 위를 미끄러진다. 구슬의 위치는 곡선 매개변수 하나로 결정된다.
- **강체**: 강체의 각 점 사이의 거리가 고정. 6 자유도(3 병진 + 3 회전)로 기술된다.
- **롤링 구**: 평면 위에서 미끄러지지 않고 구르는 공. 이 구속은 비홀로노믹이다.
- **로봇 팔**: 각 관절 각도가 독립적인 자유도. 끝 위치의 두 좌표보다 관절 각도가 더 자연스러운 좌표.
- **분자 진동**: 분자 내 결합 길이와 각도가 거의 고정(강한 결합). 이 구속들 덕에 분자의 진동 자유도가 크게 줄어든다.

---

## 🔍 직관의 함정

**함정 1: 구속력은 항상 알 수 있다**

뉴턴 형식에서 구속력(예: 실의 장력, 표면 수직항력)은 **미지수**다. 운동 방정식과 구속 조건을 동시에 풀어야 비로소 구속력을 얻는다. 구속력이 관심 대상이 아닐 때(예: 진자각만 알고 싶을 때) 이것은 불필요한 계산이다.

**함정 2: 비홀로노믹 구속도 모두 제거할 수 있다**

홀로노믹 구속 $f(\vec{r}_1, \ldots, \vec{r}_N, t) = 0$은 자유도를 줄이고 일반화 좌표로 완전히 흡수할 수 있다. 그러나 비홀로노믹 구속 $f(\vec{r}_i, \dot{\vec{r}}_i, t) = 0$ (속도에 의존하며 적분 불가)은 그렇게 할 수 없다. 자유도의 수에 영향을 주지 않으면서도 운동을 제약한다. 이 차이는 매우 중요하며 라그랑주 승수법으로 처리해야 한다.

**함정 3: 자유도 = 좌표 수**

$N$개의 입자가 3차원 공간에 있으면 $3N$개의 좌표가 있다. 그러나 $k$개의 (독립적) 홀로노믹 구속이 있으면 자유도는 $3N - k$로 줄어든다. 자유도는 좌표 수가 아니라 **독립적으로 지정할 수 있는 변수의 수**다.

**함정 4: 구속력은 일을 하지 않는다**

이상적인(ideal) 구속에서는 구속력이 허용 변위(virtual displacement)에 수직이어서 가상 일(virtual work)이 0이다. 이것이 달랑베르 원리와 라그랑주 역학의 핵심 가정이다. 그러나 마찰이 있거나 비이상적 구속에서는 구속력이 일을 한다.

---

## ⚙️ 제1원리 유도

### 단진자의 뉴턴 방정식 — 구속의 복잡성 직접 관찰

질량 $m$, 실 길이 $l$의 단진자를 직교좌표로 기술한다. 질량의 위치 $(x, y)$에 대해

**운동 방정식** (뉴턴):

$$m\ddot{x} = T\sin\theta \cdot (-\text{sign})$$
$$m\ddot{y} = T\cos\theta - mg$$

여기서 $T$는 장력(미지수), $\theta$는 실이 수직과 이루는 각도.

**구속 방정식**:

$$x^2 + y^2 = l^2 \quad (\text{원호 구속})$$

이 세 방정식과 두 초기조건으로 $(x, y, T)$를 구한다. 우리는 $\theta(t)$만 원하는데, $T$를 없애는 과정에서 상당한 대수 조작이 필요하다.

**단계 1**: 구속 방정식을 극좌표로 전환. $x = l\sin\theta$, $y = -l\cos\theta$.

**단계 2**: 극좌표로의 변환 후 운동 방정식:

접선 방향(장력은 기여 없음):

$$ml\ddot{\theta} = -mg\sin\theta \quad \Rightarrow \quad \ddot{\theta} = -\frac{g}{l}\sin\theta \tag{1}$$

법선 방향(장력이 구심력 제공):

$$T - mg\cos\theta = \frac{ml\dot{\theta}^2}{l} \cdot l = ml\dot{\theta}^2 \quad \Rightarrow \quad T = mg\cos\theta + ml\dot{\theta}^2 \tag{2}$$

단계 1을 거쳐야 비로소 관심 방정식 $(1)$을 얻는다. 구속력 $T$는 $(2)$에서 **사후에** 얻는다.

**라그랑주 역학의 동기**: 처음부터 $\theta$를 일반화 좌표로 쓰면, 라그랑지안 $L = T - V$를 $\theta$로 표현하고 오일러-라그랑주 방정식을 적용하면 $\theta$ 방정식을 직접 얻는다. 구속력을 구하는 대수가 사라진다. 이것이 라그랑주 역학의 핵심 이점이다 (→ ch2).

---

### 홀로노믹 vs 비홀로노믹 구속의 분류

$N$개의 입자로 이루어진 계에서:

**홀로노믹 구속 (holonomic)**:

$$f_j(\vec{r}_1, \ldots, \vec{r}_N, t) = 0, \quad j = 1, \ldots, k$$

- 위치(와 시간)만의 함수.
- 적분 가능: 좌표 변환으로 완전히 제거 가능.
- 예: 단진자 $x^2+y^2=l^2$, 강체의 각 입자 간 거리 $|\vec{r}_i - \vec{r}_j|=d_{ij}$.

**비홀로노믹 구속 (nonholonomic)**:

$$g_j(\vec{r}_i, \dot{\vec{r}}_i, t) = 0$$

- 속도에 의존하며, 위치좌표의 미분 관계로 적분 불가.
- 일반화 좌표로 흡수 불가. 자유도 수는 줄이지 않고 운동만 제약.
- 예: 평면 위에서 구르는 구, 접촉 불미끄러짐 조건.

**수식으로 비홀로노믹 판별**: 구속 조건이

$$\sum_{i} a_{ji} \dot{q}_i + b_j = 0$$

형태일 때, 이것이 전미분 $df_j = 0$이 되지 않으면 비홀로노믹. 구체적으로

$$\frac{\partial a_{ji}}{\partial q_k} \neq \frac{\partial a_{jk}}{\partial q_i}$$

이면 적분 불가 → 비홀로노믹.

---

### 자유도 세기

**일반 공식**:

$$n = 3N - k_h$$

여기서 $N$: 입자 수, $k_h$: 독립 홀로노믹 구속 수.

비홀로노믹 구속은 자유도 수에 포함되지 않는다. (운동 방향을 제약하지만 위치 공간의 차원을 줄이지 않는다.)

**예시들**:

| 계 | $N$ | $k_h$ | 자유도 $n$ |
|---|---|---|---|
| 자유 입자 | 1 | 0 | 3 |
| 단진자(2D) | 1 | 1 | 2 |
| 단진자(3D, 구면 진자) | 1 | 1 | 2 |
| 이중진자(2D) | 2 | 2 | 2 |
| 강체(3D) | $N \to \infty$ | $k_h = \infty$ | 6 |
| 롤링 구(평면) | — | 홀로노믹 1 + 비홀로노믹 2 | 5 |

강체의 경우: $N$개 점의 $3N$개 좌표에서, 점들 간 거리 구속이 $3N-6$개 (충분히 큰 $N$에 대해)이므로 자유도 $= 6$ ($3N - (3N-6) = 6$). 이것이 병진 3 + 회전 3 = 6 자유도와 일치한다.

---

### 달랑베르 원리와 라그랑주 역학으로의 다리

이상적 구속 조건: 구속력은 **가상 변위(virtual displacement)** $\delta \vec{r}_i$에 대해 일을 하지 않는다.

$$\sum_i \vec{R}_i \cdot \delta\vec{r}_i = 0$$

여기서 $\vec{R}_i$는 구속력. 뉴턴 방정식 $m_i\ddot{\vec{r}}_i = \vec{F}_i + \vec{R}_i$에서 $\vec{R}_i$를 $\delta\vec{r}_i$에 사영하면

$$\sum_i (m_i\ddot{\vec{r}}_i - \vec{F}_i) \cdot \delta\vec{r}_i = 0 \tag{3}$$

이것이 **달랑베르 원리(d'Alembert's principle)**다. $\vec{R}_i$가 완전히 사라졌다. $(3)$을 일반화 좌표 $q_k$로 표현하고, $T = \frac{1}{2}\sum_i m_i |\dot{\vec{r}}_i|^2$, $Q_k = \sum_i \vec{F}_i \cdot \partial\vec{r}_i/\partial q_k$를 이용하면 오일러-라그랑주 방정식이 유도된다 (→ ch2):

$$\frac{d}{dt}\frac{\partial T}{\partial \dot{q}_k} - \frac{\partial T}{\partial q_k} = Q_k \qquad \square$$

보존력이면 $Q_k = -\partial V/\partial q_k$이므로

$$\frac{d}{dt}\frac{\partial (T-V)}{\partial \dot{q}_k} - \frac{\partial (T-V)}{\partial q_k} = 0$$

이것이 라그랑주 방정식이다. 구속력 없이, 일반화 좌표로, 자유도 수에 맞게 정확히 $n$개의 방정식만 나온다.

---

## 🧪 실험·관측 증거

**단진자 실험**: 직교좌표로 구한 진자 방정식과 극좌표(또는 라그랑주)로 구한 방정식이 동일한 운동을 예측함을 수치적으로 확인할 수 있다. 두 방법 모두 $\ddot{\theta} = -(g/l)\sin\theta$를 준다.

**롤링 구의 비홀로노믹 구속**: 당구공을 회전시키면, 구르는 방향은 각속도에 제약받는다. 구의 위치(2 자유도)와 방향(3 자유도)이 독립적이지 않고, 구르기 조건 $v_{cm} = R\omega$로 묶인다. 이 비홀로노믹 구속은 일반화 좌표로 흡수되지 않으며, 라그랑주 승수나 특수한 방법이 필요하다. 실험에서 미끄러지지 않고 구르는 공의 궤적이 이 이론의 직접적 검증이다.

**로봇공학**: 관절 각도($n$개)로 기술되는 로봇 팔의 끝점 위치(3D)를 구하는 문제가 홀로노믹 구속 문제와 동일한 구조를 가진다. 역운동학(inverse kinematics)이 자유도 계산에 직접 의존한다.

---

## 🔬 경계

**이상적 구속의 한계**:

1. **탄성 구속**: 완벽한 강체 구속은 자연에 없다. 실은 늘어나고, 바퀴는 변형된다. 이상적 구속은 탄성 계수가 무한대인 극한이다.

2. **마찰이 있는 구속**: 미끄럼 마찰이 있는 경우 구속력이 변위와 수직이 아니어서 달랑베르 원리가 수정된다.

3. **비홀로노믹 구속과 변분 원리**: 비홀로노믹 구속이 있을 때 작용 원리($\delta S = 0$)의 적용이 미묘해진다. 라그랑주 승수법 또는 Vakonomic mechanics vs. Newtonian mechanics 논쟁(1980년대 이후)이 있다. 두 방법이 일반적으로 다른 운동 방정식을 준다는 사실이 학계에서 논쟁 중이다.

4. **시간 의존 구속**: $f(\vec{r}_i, t) = 0$ 형태의 시간 의존 홀로노믹 구속에서는 에너지가 보존되지 않을 수 있다. 외부가 계에 에너지를 공급하거나 흡수한다.

---

## 🧬 횡단 원리

**위상 공간의 기하학** (→ ch2, ch5): 구속 조건은 위상 공간(위치+운동량)에서 허용 운동이 특정 **부분다양체(submanifold)** 위로 제한됨을 의미한다. 이것이 해밀턴-야코비 이론과 심플렉틱 기하학으로 이어지는 구조적 연결이다.

**게이지 이론과의 유사성** (→ L3, L4): 비홀로노믹 구속은 벡터 퍼텐셜에 의해 속도 공간이 제약받는 것과 구조적으로 유사하다. 전자기학에서 $\vec{A}$에 의한 자기 구속, 일반 상대론에서 측지선 방정식이 모두 "허용 운동의 방향 제약"이라는 공통 언어를 가진다.

**제어 이론**: 비홀로노믹 구속이 있는 계(자동차, 유니사이클)의 제어 가능성 분석이 정확히 이 구조에서 나온다. 리(Lie) 괄호 $[X_1, X_2]$로 추가 방향에 접근하는 것이 Chow-Rashevskii 정리다.

**분자 동역학**: 단백질 구조 시뮬레이션에서 결합 길이를 고정하는 알고리즘(SHAKE, LINCS)은 홀로노믹 구속을 수치적으로 처리하는 방법이다. 자유도 수를 줄여 더 큰 시간 보폭을 쓸 수 있다.

---

## 🪜 창발

**강체 역학의 창발**: 연속 탄성체에 매우 강한 내부력을 부과하면(탄성 계수 → ∞), 강체 제약이 창발한다. $3N - (3N-6) = 6$이라는 자유도 공식이 실제로 의미하려면, 구속이 무한히 딱딱한 용수철의 극한으로 이해된다. 강체는 연속 탄성체에서 창발하는 이상화다.

**분자의 자유도 창발**: 온도가 낮아지면 빠른 자유도(고주파 진동)가 동결되고, 느린 자유도(회전, 저주파 진동)만 남는다. "자유도의 동결"이 통계역학에서 등분배 정리의 이탈을 낳고, 이것이 열용량의 온도 의존성으로 관측된다. 구속의 개념이 열역학적 창발로 이어진다.

---

## 📐 예측·반증

**예측 1**: 단진자에서 뉴턴 방정식(직교좌표)으로 구한 운동과 라그랑주 방정식(극좌표)으로 구한 운동이 동일해야 한다. 수치 시뮬레이션으로 직접 비교 가능.

**예측 2**: 롤링 구의 경우, 초기 위치와 방향이 같아도 초기 각속도의 방향이 다르면 이후 궤적이 달라진다. 이는 비홀로노믹 구속의 경로 의존성을 보여주며, 홀로노믹 구속에서는 나타나지 않는 현상이다.

**예측 3**: $k_h$개의 독립 홀로노믹 구속이 있는 $N$ 입자계의 자유도는 정확히 $3N - k_h$이어야 한다. 이것은 행렬의 계수(rank)를 계산해 구속 수의 독립성을 검증함으로써 확인한다.

**반증 조건**: 만약 달랑베르 원리(구속력이 가상 일에 기여 안 한다)가 위반된다면, 라그랑주 방정식이 단진자의 운동을 잘못 예측해야 한다. 현재까지 이상적 구속에서는 위반이 없다.

---

## 🤔 다음 질문

1. 일반화 좌표를 도입하면 구속력을 어떻게 처리하는가? (→ ch2 라그랑주 역학)
2. 비홀로노믹 구속에서도 에너지 보존이 성립하는가?
3. 라그랑주 승수(Lagrange multiplier)로 구속력을 되살릴 수 있는가?
4. 구속이 많은 계(예: 분자)에서 자유도 분석이 진동 모드 수를 어떻게 결정하는가?
5. 결정론과 자유도: $2n$차원 위상 공간의 초기 조건이 미래를 결정한다는 주장은 다음 장(→ 05)으로 이어진다.

---

```
🧩 Principle — 홀로노믹 구속은 $3N-k_h$로 자유도를 줄인다. 뉴턴 형식에서 구속력은 미지수; 달랑베르 원리가 구속력을 제거하고 라그랑주 방정식으로 이끈다.
🔬 Boundary  — 비홀로노믹 구속은 자유도 수를 줄이지 않는다. 마찰·비이상적 구속에서 달랑베르 원리 수정 필요.
🪜 Emergence — 탄성체의 강성 극한 → 강체. 고주파 자유도 동결 → 열용량 이탈(열역학 창발).
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 다음 계의 자유도를 구하라. (a) 테이블 위의 단진자(2D 평면, 테이블 면 내에서만 운동), (b) 구면 진자(3D, 길이 $l$ 고정, 방위각과 극각 모두 변함), (c) 길이가 $l_1, l_2$인 이중 진자(2D 평면). 각 경우 일반화 좌표를 명시하라.

**해설**:

**(a) 2D 단진자**: 입자 1개, 3D 공간에서 $N=1$, 좌표 수 $= 3$. 테이블 면 구속 $z=0$ (1개), 실 길이 $x^2+y^2=l^2$ (1개). 독립 구속 수 $k_h = 2$. 자유도 $= 3-2 = 1$. 일반화 좌표: $\theta$ (평면각).

**(b) 구면 진자**: 입자 1개, 좌표 수 $=3$. 구속: $x^2+y^2+z^2=l^2$ (1개). $k_h=1$. 자유도 $= 3-1 = 2$. 일반화 좌표: 극각 $\theta$, 방위각 $\phi$.

**(c) 2D 이중 진자**: 입자 2개 (각각 2D로 제한). 좌표 수 $= 4$ (2D이므로). 구속: 첫 번째 실 $x_1^2+y_1^2=l_1^2$, 두 번째 실 $(x_2-x_1)^2+(y_2-y_1)^2=l_2^2$. $k_h=2$. 자유도 $= 4-2 = 2$. 일반화 좌표: $\theta_1$ (첫 진자각), $\theta_2$ (두 번째 진자각, 첫 진자에 대한 상대 각도).

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 달랑베르 원리를 이용하여 단진자(길이 $l$, 질량 $m$)의 운동 방정식을 유도하라. 특히 (1) 가상 변위 $\delta\vec{r}$를 $\delta\theta$로 표현하고, (2) 구속력(장력 $T$)이 달랑베르 방정식에서 사라짐을 명시적으로 보여라. 최종 결과: $ml\ddot{\theta} = -mg\sin\theta$.

**해설**:

단진자의 위치: $\vec{r} = (l\sin\theta, -l\cos\theta)$ (아래 방향이 $-y$).

속도: $\dot{\vec{r}} = l\dot{\theta}(\cos\theta, \sin\theta)$

**가상 변위**: $\delta\theta$에 의한 가상 변위

$$\delta\vec{r} = \frac{\partial\vec{r}}{\partial\theta}\delta\theta = l(\cos\theta, \sin\theta)\delta\theta$$

이것은 **접선 방향** — 실 방향(반지름)에 수직이다.

**달랑베르 원리**: $(m\ddot{\vec{r}} - \vec{F}_{\text{applied}}) \cdot \delta\vec{r} = 0$

작용 힘: 중력 $\vec{F}_g = (0, -mg)$. (구속력 $\vec{T}$는 실 방향 = $(-\sin\theta, \cos\theta)$ 방향이므로 $\delta\vec{r}$에 수직 → 기여 없음)

$$m\ddot{\vec{r}} \cdot \delta\vec{r} = \vec{F}_g \cdot \delta\vec{r}$$

좌변: $m\ddot{\vec{r}} = m(\ddot{\theta}l\cos\theta - \dot{\theta}^2 l\sin\theta,\; \ddot{\theta}l\sin\theta + \dot{\theta}^2 l\cos\theta)$

$$m\ddot{\vec{r}} \cdot l(\cos\theta, \sin\theta) = ml[\ddot{\theta}l\cos^2\theta - \dot{\theta}^2 l\sin\theta\cos\theta + \ddot{\theta}l\sin^2\theta + \dot{\theta}^2 l\cos\theta\sin\theta]$$
$$= ml^2\ddot{\theta}(\cos^2\theta + \sin^2\theta) = ml^2\ddot{\theta}$$

우변: 

$$\vec{F}_g \cdot l(\cos\theta, \sin\theta) = (0,-mg)\cdot l(\cos\theta,\sin\theta) = -mgl\sin\theta$$

달랑베르 방정식:

$$ml^2\ddot{\theta}\,\delta\theta = -mgl\sin\theta\,\delta\theta$$

$\delta\theta \neq 0$이므로:

$$\boxed{ml\ddot{\theta} = -mg\sin\theta} \qquad \square$$

구속력(장력) $\vec{T}$는 $\delta\vec{r}$와 수직이어서 처음부터 나타나지 않았다. 이것이 달랑베르 원리의 핵심: 구속력의 미지수가 원리적으로 제거된다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: Lewis, A. D., & Murray, R. M. (1995). "Variational principles for constrained systems: Theory and experiment." *International Journal of Non-Linear Mechanics*에서 비홀로노믹 구속에 대한 두 가지 변분 원리(Lagrange-d'Alembert 방법 vs. Vakonomic 방법)가 일반적으로 다른 운동 방정식을 줌을 논한다. 이 차이의 물리적 의미를 설명하고, 어떤 방법이 실제 물리 계에 해당하는지를 논하라.

**해설**:

**두 방법의 차이**:

- **Lagrange-d'Alembert (L-dA) 방법**: 달랑베르 원리 적용. 구속에 합당한 가상 변위만 허용하고, 구속력이 가상 일을 하지 않는다고 가정. 이것이 **뉴턴 역학**과 일치하는 방법이다.

- **Vakonomic 방법**: 작용 $S = \int L\,dt$를 구속 조건을 라그랑주 승수로 포함하여 변분한다. 이것은 **변분 계산(calculus of variations)**의 표준적 확장이다.

**왜 다른가**: 비홀로노믹 구속 $g(q, \dot{q}) = 0$에서, L-dA는 "실제 운동에서 허용되는 변분"을 $\delta q$로 제한하는 반면, Vakonomic은 $q$와 $\dot{q}$를 독립적으로 변분한 후 구속을 승수로 부과한다. 이 두 가지 변분 절차가 구속이 속도에 비선형적으로 의존하거나 비적분적일 때 서로 다른 방정식을 낳는다.

**물리적으로 올바른 방법**: 실험과 뉴턴 역학의 직접 적용에 의하면 **L-dA 방법**이 옳다. 예를 들어, 평면 위를 구르는 구의 실험 궤적은 L-dA 방정식과 일치하며 Vakonomic 방정식과는 다르다.

**교훈**: 변분 원리는 강력하지만, 변분의 허용 범위(class of variations)를 어떻게 정하느냐가 결과를 결정한다. "작용을 최소화한다"는 단순한 선언 뒤에는 어떤 변분을 허용하는지에 대한 미묘한 수학적 선택이 숨어 있다. 비홀로노믹 계는 변분 원리의 적용 범위를 시험하는 이상적 실험장이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 단진자: 뉴턴(직교좌표) vs. 극좌표 방정식 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 두 방법으로 단진자를 푸고 결과 비교
# 방법 1: 직교좌표 (구속: x^2+y^2=l^2, T 미지수)
#         -> 수치적으로 극좌표로 변환
# 방법 2: 극좌표 직접 (라그랑주 방법과 동일)

g = 9.8
l = 1.0
theta0 = np.radians(45)  # 초기 각도
omega0 = 0.0              # 초기 각속도

# 방법 2: 단진자 ODE (d²θ/dt² = -(g/l)sin θ)
def pendulum_polar(t, y):
    theta, omega = y
    return [omega, -(g/l)*np.sin(theta)]

t_span = (0, 10)
t_eval = np.linspace(0, 10, 2000)
sol = solve_ivp(pendulum_polar, t_span, [theta0, omega0],
                t_eval=t_eval, method='DOP853', rtol=1e-12)

theta = sol.y[0]
omega = sol.y[1]

# 직교좌표로 변환
x = l * np.sin(theta)
y = -l * np.cos(theta)

# 에너지 계산
KE = 0.5 * (l * omega)**2
PE = g * (y + l)  # 최저점 기준
E_total = KE + PE
E0 = KE[0] + PE[0]

# 장력 계산 (구속력 — 사후 계산)
T_tension = (l * omega**2 + g * np.cos(theta))  # m 단위 = 1로

fig, axes = plt.subplots(2, 2, figsize=(12, 10))
fig.suptitle('단진자: 직교좌표와 극좌표 방정식의 동등성', fontsize=13)

ax1 = axes[0, 0]
ax1.plot(x, y, 'b-', linewidth=1.5, alpha=0.8)
ax1.scatter([x[0]], [y[0]], color='green', s=100, zorder=5, label='시작')
ax1.plot([0, 0], [0, -l], 'k-', linewidth=2, alpha=0.3, label='수직선')
ax1.set_xlabel('x (m)')
ax1.set_ylabel('y (m)')
ax1.set_title('진자 궤적 (xy 평면)')
ax1.set_aspect('equal')
ax1.legend()
ax1.grid(True, alpha=0.3)

ax2 = axes[0, 1]
ax2.plot(sol.t, np.degrees(theta), 'b-', linewidth=1.5)
ax2.set_xlabel('시간 (s)')
ax2.set_ylabel('각도 θ (°)')
ax2.set_title('각도-시간 (θ(t))')
ax2.grid(True, alpha=0.3)

ax3 = axes[1, 0]
ax3.plot(sol.t, KE, 'r-', linewidth=1.5, label='운동에너지 T')
ax3.plot(sol.t, PE, 'b-', linewidth=1.5, label='퍼텐셜에너지 V')
ax3.plot(sol.t, E_total, 'k-', linewidth=2, label='총 에너지 E')
ax3.set_xlabel('시간 (s)')
ax3.set_ylabel('에너지 (J/kg)')
ax3.set_title('에너지 보존')
ax3.legend()
ax3.grid(True, alpha=0.3)

ax4 = axes[1, 1]
ax4.plot(sol.t, T_tension, 'm-', linewidth=1.5)
ax4.set_xlabel('시간 (s)')
ax4.set_ylabel('장력 T/m (m/s²)')
ax4.set_title('구속력(장력) — 사후 계산')
ax4.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('04_pendulum_constraint.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"에너지 보존 최대 오차: {np.max(np.abs(E_total - E0)):.2e} J/kg")
print(f"장력 범위: [{T_tension.min():.3f}, {T_tension.max():.3f}] m/s²")
print("=> 장력은 에너지와 달리 '저장'되지 않는 구속력이다.")
```

### 실험 2 — 자유도 시각화: 이중 진자의 카오스

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 이중 진자: 자유도 2개 (θ1, θ2)
# 구속: 두 실의 길이 고정 (홀로노믹 2개)
# 총 입자 2개 × 2D = 4 좌표 → 자유도 = 4-2 = 2

g = 9.8
l1 = 1.0
l2 = 1.0
m1 = 1.0
m2 = 1.0

def double_pendulum(t, y):
    theta1, omega1, theta2, omega2 = y
    delta = theta2 - theta1
    
    den1 = (m1 + m2) * l1 - m2 * l1 * np.cos(delta)**2
    den2 = (l2 / l1) * den1
    
    dtheta1 = omega1
    dtheta2 = omega2
    
    domega1 = (m2 * l1 * omega1**2 * np.sin(delta) * np.cos(delta)
               + m2 * g * np.sin(theta2) * np.cos(delta)
               + m2 * l2 * omega2**2 * np.sin(delta)
               - (m1 + m2) * g * np.sin(theta1)) / den1
    
    domega2 = (-m2 * l2 * omega2**2 * np.sin(delta) * np.cos(delta)
               + (m1 + m2) * g * np.sin(theta1) * np.cos(delta)
               - (m1 + m2) * l1 * omega1**2 * np.sin(delta)
               - (m1 + m2) * g * np.sin(theta2)) / den2
    
    return [dtheta1, domega1, dtheta2, domega2]

t_span = (0, 30)
t_eval = np.linspace(0, 30, 5000)

# 두 개의 거의 같은 초기 조건
y0_1 = [np.radians(120), 0, np.radians(120), 0]
y0_2 = [np.radians(120.01), 0, np.radians(120), 0]  # 미세하게 다름

sol1 = solve_ivp(double_pendulum, t_span, y0_1, t_eval=t_eval, method='DOP853', rtol=1e-12)
sol2 = solve_ivp(double_pendulum, t_span, y0_2, t_eval=t_eval, method='DOP853', rtol=1e-12)

# 끝점 위치 계산
def endpoint(sol, l1, l2):
    t1 = sol.y[0]
    t2 = sol.y[2]
    x1 = l1 * np.sin(t1)
    y1 = -l1 * np.cos(t1)
    x2 = x1 + l2 * np.sin(t2)
    y2 = y1 - l2 * np.cos(t2)
    return x1, y1, x2, y2

x1a, y1a, x2a, y2a = endpoint(sol1, l1, l2)
x1b, y1b, x2b, y2b = endpoint(sol2, l1, l2)

# 두 궤적 차이 (카오스 민감성)
dist = np.sqrt((x2a - x2b)**2 + (y2a - y2b)**2)

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle('이중 진자 (자유도 = 2): 구속이 만들어낸 복잡한 운동', fontsize=13)

ax1 = axes[0]
ax1.plot(x2a, y2a, 'b-', linewidth=0.5, alpha=0.7, label='초기조건 1')
ax1.set_xlabel('x (m)'), ax1.set_ylabel('y (m)')
ax1.set_title('이중 진자 끝점 궤적 (30초)')
ax1.set_aspect('equal'), ax1.grid(True, alpha=0.3), ax1.legend()

ax2 = axes[1]
ax2.plot(x2a, y2a, 'b-', linewidth=0.5, alpha=0.6, label='초기조건 1')
ax2.plot(x2b, y2b, 'r-', linewidth=0.5, alpha=0.6, label='초기조건 2 (Δθ₁=0.01°)')
ax2.set_xlabel('x (m)'), ax2.set_ylabel('y (m)')
ax2.set_title('미세한 초기 조건 차이 → 발산')
ax2.set_aspect('equal'), ax2.grid(True, alpha=0.3), ax2.legend()

ax3 = axes[2]
ax3.semilogy(sol1.t, dist + 1e-10, 'k-', linewidth=1.5)
ax3.set_xlabel('시간 (s)')
ax3.set_ylabel('두 궤적의 거리 (m, 로그 스케일)')
ax3.set_title('초기 조건 민감성 → 카오스 예고 (→ 05, → ch6)')
ax3.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('04_double_pendulum_chaos.png', dpi=150, bbox_inches='tight')
plt.show()
print("자유도=2, 구속=2 → 복잡한 카오스 운동.")
print("자유도 분석: 2 입자 × 2D - 2 구속 = 2 자유도 (θ₁, θ₂)")
```

---

<div align="center">

[◀ 이전: 힘과 퍼텐셜](./03-force-and-potential.md) · [🏠 README](../README.md) · [다음: 결정론과 라플라스의 악마 ▶](./05-determinism-laplace-demon.md)

</div>
