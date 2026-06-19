# 03. 힘과 퍼텐셜

*힘의 세계에서 에너지의 세계로 — 경로 독립성이 라그랑지안으로 가는 첫 번째 다리다.*

---

## 🎯 핵심 질문

어떤 힘은 에너지로 저장되고, 어떤 힘은 그렇지 않다. **보존력(conservative force)이란 정확히 무엇이고, 그 존재 조건은 무엇인가?** 중력과 용수철 힘은 퍼텐셜로 표현할 수 있지만, 마찰력은 그럴 수 없다. 이 차이가 단순한 편의의 문제인가, 아니면 더 깊은 구조의 반영인가?

퍼텐셜 에너지의 존재를 보장하는 조건 $\nabla \times \vec{F} = 0$을 유도하고, 이것이 왜 라그랑지안(→ L0 variational)과 작용 원리의 첫 번째 다리가 되는지를 명확히 한다.

---

## 🌍 어디서 나타나나

- **중력**: 지구 중심에서 거리 $r$인 곳의 중력 퍼텐셜 $V = -GMm/r$. 어느 경로로 올라가든 같은 높이까지 올라가는 데 같은 일이 필요하다.
- **탄성력(용수철)**: $V = \frac{1}{2}kx^2$. 압축 방향과 신장 방향이 달라도 같은 변형량에 같은 에너지가 저장된다.
- **전기력**: 쿨롱 힘 $F = kq_1q_2/r^2$는 중력과 같은 구조. 전기 퍼텐셜 에너지 $V = kq_1q_2/r$.
- **마찰력**: 경로에 의존한다. 같은 두 점 사이라도 더 긴 경로를 택하면 더 많은 열이 발생한다. 퍼텐셜이 없다.
- **공학**: 구조물의 안정성 분석, 평형점 찾기, 진동 해석 — 모두 퍼텐셜 에너지 곡면(energy landscape)의 분석이다.
- **화학**: 반응 에너지 프로파일(reaction coordinate diagram)은 원자들 사이의 퍼텐셜 에너지가 반응 경로를 따라 어떻게 변하는지를 보인다.

---

## 🔍 직관의 함정

**함정 1: "보존력 = 마찰 없는 힘"**

마찰이 없어도 비보존력이 있다. 예를 들어 속도에 의존하는 자기력 $\vec{F} = q\vec{v} \times \vec{B}$는 항상 운동 방향에 수직이어서 일을 하지 않는다. 그럼에도 퍼텐셜로 일반적으로 표현할 수 없다(속도에 의존하므로). 엄밀히는 자기력의 경우 일반화 퍼텐셜(generalized potential)로 라그랑지안에 편입할 수 있지만, 이것은 더 미묘한 이야기다(→ ch2).

**함정 2: 퍼텐셜 에너지는 위치 에너지다**

퍼텐셜 에너지는 위치만의 함수다 — 라는 말은 맞지만, '위치'가 반드시 공간 좌표일 필요는 없다. 용수철의 $V = \frac{1}{2}kx^2$에서 $x$는 변형량, 전자기학에서는 장의 배치가 퍼텐셜을 결정한다. 라그랑지안 형식에서는 일반화 좌표의 함수가 된다.

**함정 3: 에너지 보존은 언제나 성립한다**

에너지 보존은 닫힌 계에서, 그리고 시간 이동 대칭이 있을 때만 성립한다. 노에터 정리(→ L0 symmetry)에 의하면, 시간 균질성(시간 이동에 대한 대칭)이 에너지 보존을 낳는다. 명시적으로 시간에 의존하는 외력이 있다면, 계는 에너지를 외부와 교환하고 역학적 에너지는 보존되지 않는다.

**함정 4: 퍼텐셜은 항상 유일하다**

퍼텐셜 에너지는 상수의 차이만큼 임의적이다. $V(x)$에 임의의 상수 $C$를 더해도 $\vec{F} = -\nabla V$는 바뀌지 않는다. 물리적으로 의미 있는 것은 퍼텐셜의 **차이**뿐이다. 이 자유도는 라그랑지안에서도 이어진다.

---

## ⚙️ 제1원리 유도

### 보존력의 조건: $\nabla \times \vec{F} = 0 \Leftrightarrow \vec{F} = -\nabla V$

**목표**: 어떤 벡터장 $\vec{F}$가 스칼라 퍼텐셜 $V$의 음의 기울기로 표현될 조건이 $\nabla \times \vec{F} = 0$임을 증명한다.

---

#### ($\Rightarrow$) 방향: $\vec{F} = -\nabla V \Rightarrow \nabla \times \vec{F} = 0$

**단계 1**: $\vec{F} = -\nabla V$로 놓는다.

$$F_i = -\frac{\partial V}{\partial x_i}$$

**단계 2**: 회전(curl)의 $k$-번째 성분을 계산한다.

$$(\nabla \times \vec{F})_k = \epsilon_{ijk} \partial_i F_j = \epsilon_{ijk} \partial_i \left(-\frac{\partial V}{\partial x_j}\right) = -\epsilon_{ijk} \frac{\partial^2 V}{\partial x_i \partial x_j}$$

**단계 3**: $\epsilon_{ijk}$는 $i \leftrightarrow j$ 교환에 대해 반대칭이고, $\frac{\partial^2 V}{\partial x_i \partial x_j}$는 $V$가 두 번 연속 미분 가능할 때(슈워츠 정리) $i \leftrightarrow j$ 교환에 대해 대칭이다. 반대칭 × 대칭 = 0.

$$(\nabla \times \vec{F})_k = 0 \quad \forall k \qquad \Rightarrow \quad \nabla \times \vec{F} = \vec{0} \qquad \square$$

---

#### ($\Leftarrow$) 방향: $\nabla \times \vec{F} = 0 \Rightarrow \vec{F} = -\nabla V$

**단계 1**: $\nabla \times \vec{F} = \vec{0}$을 가정한다. 이때 스토크스 정리에 의해, 임의의 닫힌 곡선 $C = \partial S$에 대해

$$\oint_C \vec{F} \cdot d\vec{r} = \iint_S (\nabla \times \vec{F}) \cdot d\vec{S} = 0$$

**단계 2**: 선적분의 경로 독립성. 임의의 두 점 $A$, $B$와 두 경로 $\Gamma_1$, $\Gamma_2$에 대해

$$\int_{\Gamma_1} \vec{F} \cdot d\vec{r} - \int_{\Gamma_2} \vec{F} \cdot d\vec{r} = \oint_{\Gamma_1 - \Gamma_2} \vec{F} \cdot d\vec{r} = 0$$

따라서 $\int_A^B \vec{F} \cdot d\vec{r}$는 경로에 무관하게 일정하다.

**단계 3**: 기준점 $O$를 고정하고 퍼텐셜을 정의한다.

$$V(\vec{r}) \equiv -\int_O^{\vec{r}} \vec{F} \cdot d\vec{r}'$$

(경로 독립성으로 인해 이 적분은 잘 정의된다.)

**단계 4**: $\vec{F} = -\nabla V$를 확인한다. $x$ 방향 성분:

$$-\frac{\partial V}{\partial x} = \frac{\partial}{\partial x}\int_O^{\vec{r}} \vec{F} \cdot d\vec{r}' = F_x(\vec{r})$$

마찬가지로 $y$, $z$ 방향도 동일. 따라서

$$\vec{F} = -\nabla V \qquad \square$$

---

### 일-에너지 정리 $W = \Delta T$

**단계 1**: 일(work)의 정의는 힘과 변위의 선적분이다.

$$W = \int_{\vec{r}_1}^{\vec{r}_2} \vec{F} \cdot d\vec{r}$$

**단계 2**: $\vec{F} = m\ddot{\vec{r}}$를 대입하고 $d\vec{r} = \dot{\vec{r}}\,dt$를 이용한다.

$$W = \int_{t_1}^{t_2} m\ddot{\vec{r}} \cdot \dot{\vec{r}}\,dt = \int_{t_1}^{t_2} m \frac{d}{dt}\left(\frac{1}{2}|\dot{\vec{r}}|^2\right)dt = \left[\frac{1}{2}m|\dot{\vec{r}}|^2\right]_{t_1}^{t_2}$$

$$\therefore \quad W = T_2 - T_1 = \Delta T \qquad \square$$

**단계 3**: 보존력이면 $W = -\Delta V = V_1 - V_2$이므로

$$\Delta T = -\Delta V \quad \Longrightarrow \quad \Delta(T + V) = 0 \quad \Longrightarrow \quad E = T + V = \text{const}$$

역학적 에너지 보존이 성립한다. $\square$

---

### 퍼텐셜에서 라그랑지안으로 — 첫 번째 다리

$\vec{F} = -\nabla V$이면, $F=ma$는

$$m\ddot{\vec{r}} = -\nabla V$$

이것을 변분 형식으로 쓰면 라그랑지안 $L = T - V$에 대한 오일러-라그랑주 방정식

$$\frac{d}{dt}\frac{\partial L}{\partial \dot{q}_i} - \frac{\partial L}{\partial q_i} = 0$$

과 동일하다. 보존력이 퍼텐셜을 가질 때, 뉴턴 역학과 라그랑주 역학은 **완전히 동등**하다. 이것이 (→ L0 variational)으로 가는 첫 번째 다리다.

---

## 🧪 실험·관측 증거

**중력 퍼텐셜의 경로 독립성**: 질량 $m$의 물체를 높이 $h$까지 올리는 데 필요한 일은 경로와 무관하게 $mgh$다. 경사로, 계단, 수직 상승 — 마찰을 제거한 이상적 상황에서 모두 같다. 이것은 $\nabla \times \vec{F}_{\text{grav}} = 0$ 의 직접적 실험 증거다.

**전기 퍼텐셜 측정**: 전기장 안에서 같은 전위(등전위면)를 따라 이동할 때 전하에 가해지는 일은 0이다. 이것도 경로 독립성, 즉 $\nabla \times \vec{E} = 0$(정전기 상황)의 실험적 확인이다.

**비보존력의 반증**: 마찰력이 있는 경사로에서는 더 긴 경로를 택할수록 더 많은 열이 발생한다. 이것은 선적분이 경로에 의존한다는 직접적 증거이며, 마찰력이 퍼텐셜을 가지지 않음을 보인다.

**행성 궤도**: 케플러의 타원 궤도는 중력 퍼텐셜 $V = -GMm/r$에서 총 역학적 에너지 $E = T + V = \text{const}$로 완전히 기술된다. 태양계에서 수십억 년 동안 역학적 에너지가 보존됨(미세한 조석 마찰 제외)은 중력이 보존력임의 강력한 증거다.

---

## 🔬 경계

**보존력의 한계**:

1. **마찰, 점성**: 이들 힘은 $\nabla \times \vec{F} \neq 0$이다. 역학적 에너지가 열에너지로 전환된다. 고전 역학의 범위를 넘어 열역학이 필요하다.

2. **속도 의존 힘**: 자기 로런츠 힘 $\vec{F} = q\vec{v} \times \vec{B}$는 일을 하지 않지만, 단순한 스칼라 퍼텐셜로 표현되지 않는다. 대신 벡터 퍼텐셜 $\vec{A}$를 통해 일반화 퍼텐셜 $U = q(\phi - \vec{v} \cdot \vec{A})$로 라그랑지안에 편입된다(→ ch2).

3. **비정상 전자기장**: $\nabla \times \vec{E} = -\partial \vec{B}/\partial t \neq 0$이면 전기장이 보존적이지 않다. 유도 전기장에 의한 기전력이 생긴다(패러데이 법칙).

4. **일반 상대론**: 중력 퍼텐셜 $V = -GMm/r$은 약한 장·저속 극한에서만 성립. 강한 중력에서는 시공간 계량으로 교체된다(→ L4).

---

## 🧬 횡단 원리

**벡터 해석학의 핵심 정리들**:

보존력 조건은 벡터 해석학의 삼대 정리와 연결된다.

- $\nabla \times \vec{F} = 0$ ↔ **스토크스 정리**: 닫힌 경로 적분 = 0
- $\vec{F} = -\nabla V$ ↔ **포앵카레 보조정리**: 연결된 영역에서 닫힌 형식은 완전 형식
- $\nabla \cdot (\nabla \times \vec{F}) = 0$ ↔ **가우스 정리**: 경계가 없는 경계의 경계는 없다

이 수학 구조는 양자장 이론에서 게이지 불변성으로 재등장한다.

**에너지 경관(Energy Landscape)** (→ 통계역학, 생물물리):

퍼텐셜 에너지 함수 $V(\vec{r})$를 고차원 공간의 '지형'으로 볼 때, 극솟값은 평형점, 안장점은 전이 상태, 극댓값은 불안정 평형이다. 단백질 접힘, 화학 반응, 신경망 학습 모두 이 에너지 경관 개념을 사용한다.

**작용 원리의 예고** (→ L0 variational):

$$S = \int_{t_1}^{t_2} L\,dt = \int_{t_1}^{t_2} (T - V)\,dt$$

$\delta S = 0$이 오일러-라그랑주 방정식을 주고, 이것이 $\vec{F} = -\nabla V$일 때 $F=ma$와 동일하다. 퍼텐셜의 존재는 이 변분 형식이 성립하는 **전제 조건**이다.

---

## 🪜 창발

**열역학으로의 창발**: 보존력이 지배하는 미시 역학에서, 수많은 자유도의 평균적 기술이 자유 에너지(free energy) $F = U - TS$로 나타난다. 엔트로피 $S$는 순수 역학에 없는 창발적 개념이다. "에너지가 어디로 흘러가는가"가 열역학의 핵심이고, 그것은 퍼텐셜 에너지 개념의 고온·다체 극한에서 창발한다.

**장 이론으로의 창발**: 입자의 퍼텐셜 $V(\vec{r})$ 개념은 연속 매질에서 퍼텐셜 에너지 밀도 $\mathcal{V}(\phi(\vec{r}))$로 일반화된다. 스칼라 장 $\phi$의 라그랑지안 밀도

$$\mathcal{L} = \frac{1}{2}(\partial_\mu \phi)^2 - V(\phi)$$

는 입자 역학의 $L = T - V$를 장 이론으로 직접 확장한 것이다.

---

## 📐 예측·반증

**예측 1**: 마찰 없는 경사면에서 물체를 다양한 경로로 올릴 때 필요한 일이 모두 $mgh$로 같아야 한다. 실험으로 검증 가능하다.

**예측 2**: 두 점 $A$, $B$ 사이에서 어떤 힘이 보존적이라면, $A \to B \to A$의 닫힌 경로로 이동 후 물체의 운동에너지는 출발 시와 동일해야 한다. ($\Delta T = 0$)

**예측 3**: $\nabla \times \vec{F} \neq 0$이면 고리 모양 경로를 따라 이동 후 알짜 일이 발생한다. 이것을 이용한 '퍼페튤 모션(perpetual motion)'이 가능해야 하지만, 실험에서 항상 실패한다 — 비보존 힘이 있으면 에너지가 열로 전환되기 때문이다.

**반증 조건**: 만약 중력장에서 닫힌 경로를 따라 이동한 후 역학적 에너지가 달라진다면(마찰 제거 후에도), 중력이 보존력이 아니라는 뜻이다. 현재까지 이런 관측은 없다.

---

## 🤔 다음 질문

1. 속도에 의존하는 힘(자기 로런츠 힘)을 라그랑지안에 어떻게 편입하는가? (→ ch2 일반화 퍼텐셜)
2. 비보존력이 있을 때 에너지 손실은 어디로 가는가? (→ 열역학, 엔트로피)
3. 여러 입자가 얽혀있을 때 퍼텐셜은 어떻게 정의되는가? (→ 다체 퍼텐셜, 상호작용 에너지)
4. 구속력(constraint force)은 보존력인가? 왜 라그랑주 역학에서 구속력을 별도로 다루지 않아도 되는가? (→ 04)

---

```
🧩 Principle — $\nabla \times \vec{F} = 0 \Leftrightarrow \vec{F} = -\nabla V$: 경로 독립성이 퍼텐셜의 존재를 보장. 일-에너지 정리 $W = \Delta T$에서 역학적 에너지 보존이 유도된다.
🔬 Boundary  — 마찰·점성은 퍼텐셜 없음. 비정상 전자기장에서 $\nabla \times \vec{E} \neq 0$. 속도 의존 힘은 일반화 퍼텐셜이 필요.
🪜 Emergence — 퍼텐셜 에너지 → 라그랑지안 $L=T-V$ → 작용 원리 (→ L0 variational). 다체 극한에서 자유 에너지와 엔트로피의 창발.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: 다음 힘들이 보존력인지 판별하라. (a) $\vec{F} = (2xy + z^2)\hat{x} + x^2\hat{y} + 2xz\hat{z}$, (b) $\vec{F} = y\hat{x} - x\hat{y}$. 보존력이면 퍼텐셜 $V$를 구하고, 아니면 $\nabla \times \vec{F}$를 계산하라.

**해설**:

**(a) $\vec{F} = (2xy + z^2)\hat{x} + x^2\hat{y} + 2xz\hat{z}$**:

$\nabla \times \vec{F}$의 각 성분:

$$(\nabla \times \vec{F})_x = \frac{\partial F_z}{\partial y} - \frac{\partial F_y}{\partial z} = 0 - 0 = 0$$

$$(\nabla \times \vec{F})_y = \frac{\partial F_x}{\partial z} - \frac{\partial F_z}{\partial x} = 2z - 2z = 0$$

$$(\nabla \times \vec{F})_z = \frac{\partial F_y}{\partial x} - \frac{\partial F_x}{\partial y} = 2x - 2x = 0$$

$\nabla \times \vec{F} = \vec{0}$ → 보존력.

퍼텐셜: $-\partial V/\partial x = 2xy + z^2 \Rightarrow V = -(x^2y + xz^2) + f(y,z)$

$-\partial V/\partial y = x^2 + \partial f/\partial y = x^2 \Rightarrow \partial f/\partial y = 0 \Rightarrow f = g(z)$

$-\partial V/\partial z = 2xz + g'(z) = 2xz \Rightarrow g'(z) = 0 \Rightarrow g = C$

$$\boxed{V = -(x^2y + xz^2) + C}$$

**(b) $\vec{F} = y\hat{x} - x\hat{y}$**:

$$(\nabla \times \vec{F})_z = \frac{\partial(-x)}{\partial x} - \frac{\partial y}{\partial y} = -1 - 1 = -2 \neq 0$$

$\nabla \times \vec{F} \neq \vec{0}$ → **비보존력**. 이 힘은 원점 주위를 도는 방향으로 작용하며, 닫힌 경로에서 알짜 일을 한다. 예를 들어 단위 원을 반시계 방향으로 한 바퀴 돌면

$$\oint \vec{F} \cdot d\vec{r} = \oint (y\,dx - x\,dy) = -2\pi \neq 0$$

(스토크스 정리 확인: $\iint (\nabla \times \vec{F})_z\,dA = -2 \times \pi \times 1^2 = -2\pi$)

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 2D 역제곱 힘 $\vec{F} = -k/r^2\,\hat{r}$ ($k > 0$, 인력)에 대해 (a) 퍼텐셜 $V(r)$을 구하라. (b) 총 에너지 $E = T + V$를 이용하여, $E < 0$이면 타원 궤도, $E = 0$이면 포물선, $E > 0$이면 쌍곡선임을 에너지 논증만으로 설명하라. (c) 각운동량 보존을 이용하여 최근점(perihelion) 거리를 에너지와 각운동량으로 표현하라.

**해설**:

**(a)** 

$$\vec{F} = -\frac{k}{r^2}\hat{r} = -\nabla V \implies \frac{dV}{dr} = -\frac{k}{r^2}$$

$$V(r) = \frac{k}{r} + C$$

$r \to \infty$에서 $V \to 0$으로 규정하면 $C = 0$:

$$V(r) = -\frac{k}{r} \quad (k > 0 \text{이면 음수 → 속박계 가능})$$

**(b)** 에너지 논증:

총 에너지 $E = \frac{1}{2}m\dot{r}^2 + \frac{L^2}{2mr^2} - \frac{k}{r}$ (유효 퍼텐셜 사용)

- $E < 0$: $r$이 유한한 최솟값과 최댓값 사이에 갇힌다. 궤도가 닫혀있다 → 타원(또는 원, $E$가 최솟값).
- $E = 0$: $r \to \infty$에서 $\dot{r} \to 0$. 무한히 멀어지지만 속도는 0으로 수렴 → 포물선.
- $E > 0$: $r \to \infty$에서 $\dot{r} \to \sqrt{2E/m} > 0$. 무한히 멀어지며 유한한 속도를 유지 → 쌍곡선.

**(c)** 최근점: $\dot{r} = 0$ (방사 방향 속도가 0)

$$E = \frac{L^2}{2mr_{\min}^2} - \frac{k}{r_{\min}}$$

$u = 1/r_{\min}$으로 치환하면:

$$\frac{L^2}{2m}u^2 - ku - E = 0$$

$$u = \frac{k \pm \sqrt{k^2 + 2EL^2/m}}{L^2/m}$$

$$r_{\min} = \frac{L^2/mk}{1 + \sqrt{1 + 2EL^2/(mk^2)}} = \frac{L^2/mk}{1 + e}$$

여기서 이심률 $e = \sqrt{1 + 2EL^2/(mk^2)}$. $E < 0$이면 $0 \leq e < 1$ (타원).

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: Goldstein, H., Poole, C., Safko, J. (2002). *Classical Mechanics*, 3rd ed., §1.2에서 보존력과 비보존력의 구분이 논의된다. 저자들은 "마찰은 거시적 기술이며, 미시적으로는 보존적 전자기력으로 환원된다"고 주장한다. 이 주장을 비판적으로 평가하라. 특히 (1) 미시-거시 환원의 원칙적 가능성, (2) 실용적 한계, (3) 열역학 제2법칙과의 관계를 논하라.

**해설**:

**주장의 타당성**: 원칙적으로 옳다. 고체 표면 사이의 마찰은 원자 수준에서 전자기적 상호작용(보존적)이다. 두 표면의 원자들이 접촉할 때 원자 결합이 형성되고 끊어지며, 그 에너지가 격자 진동(열)으로 흩어진다. 각 단계는 보존적 힘으로 기술된다.

**환원의 한계**:

1. **자유도의 폭발**: 1g의 물체에도 $\sim 10^{22}$개의 원자가 있다. 모든 자유도를 추적하는 것은 원리적으로 가능하지만 계산 불가능하다(Laplace의 악마 문제, → 05).

2. **창발적 비가역성**: 미시 법칙은 시간 역전 대칭(T-symmetry)을 가지지만, 거시적 마찰은 비가역적이다. 이 비대칭성은 미시 방정식에서 직접 나오지 않고, **통계적 논증**(볼츠만 H-정리, 분자혼돈 가설 Stosszahlansatz)을 통해 창발한다. 환원만으로는 비가역성을 설명할 수 없다.

3. **열역학 제2법칙**: 엔트로피 증가는 미시 역학에 없는 개념이다. 이것은 단순한 기술 편의의 문제가 아니라, 거시 수준에서만 등장하는 새로운 물리 법칙이다.

**결론**: Goldstein et al.의 주장은 원리적으로 옳지만 불완전하다. "환원 가능하다"는 것이 "거시 기술이 불필요하다"는 뜻이 아니다. 창발 현상은 원리적 환원 가능성과 실용적·개념적 독립성이 공존할 수 있음을 보여준다. 마찰의 거시 법칙은 미시 법칙의 '편의적 요약'이 아니라, 그 자체로 고유한 물리적 법칙이다.

</details>

---

## 🧮 수치 실험

### 실험 1 — 보존력 검증: 닫힌 경로에서의 선적분

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

# 보존력 vs 비보존력의 닫힌 경로 적분 비교
# (a) 보존력: F = -∇V = -(y, x) => V = -xy [curl=0]
# (b) 비보존력: F = (y, -x) [curl = -2]

# 단위원 C: x = cos(t), y = sin(t), t: 0 -> 2pi
def F_conservative(x, y):
    """보존력: F = (-y, -x), V = xy"""
    return -y, -x  # 실제로는 curl이 있는 예시를 쓸 수도 있지만
    # 여기선 curl=0인 F=(2xy, x^2) 사용

def F_conservative2(x, y):
    """보존력: Fx = 2xy, Fy = x^2, V = -x^2 y"""
    return 2*x*y, x**2

def F_non_conservative(x, y):
    """비보존력: Fx = y, Fy = -x"""
    return y, -x

# 닫힌 경로: 단위 원
N = 1000
t = np.linspace(0, 2*np.pi, N+1)
x = np.cos(t)
y = np.sin(t)
dx = np.diff(x)
dy = np.diff(y)
xm = (x[:-1] + x[1:]) / 2
ym = (y[:-1] + y[1:]) / 2

# 보존력 적분
Fx_c, Fy_c = F_conservative2(xm, ym)
W_conservative = np.sum(Fx_c * dx + Fy_c * dy)

# 비보존력 적분
Fx_nc, Fy_nc = F_non_conservative(xm, ym)
W_non_conservative = np.sum(Fx_nc * dx + Fy_nc * dy)

print(f"보존력 F=(2xy, x²) 닫힌 경로 적분: W = {W_conservative:.6f} (이론: 0)")
print(f"비보존력 F=(y, -x) 닫힌 경로 적분: W = {W_non_conservative:.4f} (이론: -2π = {-2*np.pi:.4f})")

# 시각화: 힘 벡터장
fig, axes = plt.subplots(1, 2, figsize=(14, 6))
fig.suptitle('보존력 vs 비보존력: 벡터장과 경로 적분', fontsize=13)

xx, yy = np.meshgrid(np.linspace(-1.5, 1.5, 12), np.linspace(-1.5, 1.5, 12))

for ax, F_func, title, W, theory in [
    (axes[0], F_conservative2, '보존력 $\\vec{F} = (2xy, x^2)$\n$\\nabla \\times \\vec{F} = 0$', W_conservative, 0),
    (axes[1], F_non_conservative, '비보존력 $\\vec{F} = (y, -x)$\n$\\nabla \\times \\vec{F} = -2\\hat{z}$', W_non_conservative, -2*np.pi)
]:
    Fx, Fy = F_func(xx, yy)
    norm = np.sqrt(Fx**2 + Fy**2)
    norm = np.where(norm == 0, 1, norm)
    
    ax.quiver(xx, yy, Fx/norm, Fy/norm, norm, cmap='viridis', alpha=0.6)
    ax.plot(x, y, 'r-', linewidth=2, label='적분 경로 (단위원)')
    ax.set_xlim(-1.8, 1.8)
    ax.set_ylim(-1.8, 1.8)
    ax.set_aspect('equal')
    ax.set_title(title)
    ax.legend()
    ax.grid(True, alpha=0.3)
    ax.text(0, -1.6, f'$\\oint \\vec{{F}}\\cdot d\\vec{{r}} = {W:.4f}$\n(이론값: {theory:.4f})',
            ha='center', va='bottom', fontsize=11,
            bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.5))

plt.tight_layout()
plt.savefig('03_conservative_vs_nonconservative.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 에너지 보존: 중력 퍼텐셜에서의 궤도

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 2D 중력: F = -GM/r^2 r_hat
# V = -GM/r
# 에너지 보존 검증

GM = 1.0  # 단위 조정

def equations(t, state):
    x, y, vx, vy = state
    r = np.sqrt(x**2 + y**2)
    r3 = r**3
    ax = -GM * x / r3
    ay = -GM * y / r3
    return [vx, vy, ax, ay]

# 여러 초기 조건 (다른 총 에너지)
configs = [
    {'y0': [1.0, 0.0, 0.0, 0.8], 'label': '$E < 0$ (타원)', 'color': 'blue'},
    {'y0': [1.0, 0.0, 0.0, np.sqrt(2*GM/1.0)], 'label': '$E = 0$ (포물선)', 'color': 'green'},
    {'y0': [1.0, 0.0, 0.0, 1.8], 'label': '$E > 0$ (쌍곡선)', 'color': 'red'},
]

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
ax_orbit = axes[0]
ax_energy = axes[1]

for cfg in configs:
    x0, y0, vx0, vy0 = cfg['y0']
    r0 = np.sqrt(x0**2 + y0**2)
    E0 = 0.5*(vx0**2 + vy0**2) - GM/r0
    L0 = x0*vy0 - y0*vx0  # 각운동량

    t_span = (0, 30)
    t_eval = np.linspace(0, 30, 3000)
    sol = solve_ivp(equations, t_span, cfg['y0'], t_eval=t_eval,
                    method='DOP853', rtol=1e-12)

    x, y = sol.y[0], sol.y[1]
    vx, vy = sol.y[2], sol.y[3]
    r = np.sqrt(x**2 + y**2)
    
    KE = 0.5*(vx**2 + vy**2)
    PE = -GM/r
    E_total = KE + PE

    ax_orbit.plot(x, y, color=cfg['color'], linewidth=1.5,
                  label=f"{cfg['label']} ($E_0={E0:.2f}$)")

    ax_energy.plot(sol.t, E_total, color=cfg['color'], linewidth=1.5,
                   label=cfg['label'])
    
    err = np.max(np.abs(E_total - E0))
    print(f"{cfg['label']}: E0 = {E0:.4f}, 에너지 보존 오차 = {err:.2e}")

ax_orbit.scatter([0], [0], color='orange', s=200, zorder=5, label='중심 천체')
ax_orbit.set_xlabel('x')
ax_orbit.set_ylabel('y')
ax_orbit.set_title('중력 퍼텐셜에서의 궤도')
ax_orbit.legend(fontsize=9)
ax_orbit.grid(True, alpha=0.3)
ax_orbit.set_aspect('equal')
ax_orbit.set_xlim(-5, 3)
ax_orbit.set_ylim(-3, 3)

ax_energy.set_xlabel('시간 $t$')
ax_energy.set_ylabel('총 에너지 $E = T + V$')
ax_energy.set_title('에너지 보존 검증 (중력은 보존력)')
ax_energy.legend(fontsize=9)
ax_energy.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('03_gravitational_potential_orbits.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 3 — 퍼텐셜 에너지 곡면 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

# 다양한 퍼텐셜 에너지 곡면 비교
# (a) 조화 퍼텐셜 V = x^2 + y^2
# (b) 이중 우물 V = (x^2-1)^2 + y^2
# (c) 안장점 V = x^2 - y^2

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

x = np.linspace(-2, 2, 200)
y = np.linspace(-2, 2, 200)
X, Y = np.meshgrid(x, y)

potentials = [
    (X**2 + Y**2, '조화 퍼텐셜\n$V = x^2 + y^2$\n(극솟값: 안정 평형)'),
    ((X**2 - 1)**2 + Y**2, '이중 우물\n$V = (x^2-1)^2 + y^2$\n(두 개의 극솟값)'),
    (X**2 - Y**2, '안장점\n$V = x^2 - y^2$\n(안장점: 불안정 평형)'),
]

for ax, (V, title) in zip(axes, potentials):
    levels = np.linspace(np.nanmin(V), min(np.nanmax(V), 5), 20)
    cs = ax.contourf(X, Y, V, levels=levels, cmap='RdYlBu_r')
    ax.contour(X, Y, V, levels=levels, colors='k', alpha=0.3, linewidths=0.5)
    plt.colorbar(cs, ax=ax, label='$V$')
    
    # 힘 벡터 (F = -grad V)
    step = 12
    Xs, Ys = X[::step, ::step], Y[::step, ::step]
    dVdx = np.gradient(V, x, axis=1)
    dVdy = np.gradient(V, y, axis=0)
    Fx = -dVdx[::step, ::step]
    Fy = -dVdy[::step, ::step]
    norm = np.sqrt(Fx**2 + Fy**2)
    norm = np.where(norm == 0, 1, norm)
    ax.quiver(Xs, Ys, Fx/norm, Fy/norm, alpha=0.7, color='white', scale=25)
    
    ax.set_xlabel('$x$')
    ax.set_ylabel('$y$')
    ax.set_title(title, fontsize=10)
    ax.set_aspect('equal')

plt.suptitle('퍼텐셜 에너지 곡면과 힘 벡터장 ($\\vec{F} = -\\nabla V$)', fontsize=13, y=1.02)
plt.tight_layout()
plt.savefig('03_potential_energy_landscapes.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

<div align="center">

[◀ 이전: 관성계와 갈릴레이 상대성](./02-inertial-frames-galilean.md) · [🏠 README](../README.md) · [다음: 구속과 좌표의 저주 ▶](./04-constraints-coordinate-curse.md)

</div>
