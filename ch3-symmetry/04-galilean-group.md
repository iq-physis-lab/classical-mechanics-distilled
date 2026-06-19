# 04. 갈릴레이 군과 추가 보존량

*시공간의 고전적 대칭군은 10개의 생성원을 갖는다 — 그리고 그 중 3개(부스트)는 잘 알려지지 않은 보존량을 낳는다.*

## 🎯 핵심 질문

뉴턴 역학에서 시공간의 대칭은 얼마나 많은가? 에너지, 운동량, 각운동량 보존 법칙은 각각 1개, 3개, 3개의 보존량을 준다. 합이 7개다. 그런데 갈릴레이 군은 10차원 리 군으로, 10개의 독립적인 연속 대칭(생성원)을 갖는다. 나머지 3개는 무엇인가?

답은 **갈릴레이 부스트(Galilean boost)**: 관성 좌표계 간의 등속 상대 운동. 이 대칭에서 비롯되는 보존량은 $\vec{G} = M\vec{R}_{\text{cm}} - \vec{P}t = \text{const}$이며, 이는 질량 중심이 등속 직선 운동을 한다는 사실과 동치다.

이 장에서는 갈릴레이 군의 10개 생성원을 체계적으로 분류하고, 부스트 보존량을 뇌터 정리로 유도하며, 군 구조와 보존량 사이의 정밀한 대응을 추적한다.

## 🌍 어디서 나타나나

**갈릴레이 불변성의 역할:**

갈릴레이 불변성은 비상대론적 역학의 근본 가정이다. 어떤 관성계에서도 운동 법칙이 동일한 형태를 가져야 한다는 것이 갈릴레이 상대성 원리다.

**질량 중심 운동:**
- 폭발: 탄성 충돌 후 질량 중심은 계속 등속 운동
- 로켓: 연료 소모 후에도 연료+로켓 전체의 질량 중심은 등속 (외력 없을 때)
- 성단(star cluster): 외부 은하 중력이 없으면 별들이 흩어져도 성단의 중심은 등속 이동

**갈릴레이 불변성이 깨지는 경우:**
- 특수 상대론(광속 가까운 운동): 갈릴레이 군 → 푸앵카레 군
- 가속 기준계(비관성계): 중력 등가 원리, 일반 상대론
- 배경 매질(에테르 가정): 마이켈슨-몰리 실험이 이를 부정

## 🔍 직관의 함정

**함정 1: "관성 기준계의 존재는 자명하다"**

갈릴레이 군은 관성 기준계를 전제한다. 그러나 "어떤 기준계가 관성계인가"는 순환 논리의 위험이 있다. 마하(Mach)는 관성이 우주의 모든 물질과의 관계에서 비롯된다고 주장했다(마하 원리). 이 문제는 일반 상대론에서도 완전히 해소되지 않는다.

**함정 2: 갈릴레이 군과 뉴턴 군의 혼동**

$L = T - V$ 형태의 라그랑지안이 항상 갈릴레이 불변인 것은 아니다. 예를 들어, 속도 의존 퍼텐셜이 있으면 갈릴레이 부스트 하에서 $L$이 변한다. 갈릴레이 불변성을 위해서는 퍼텐셜이 상대 좌표에만 의존해야 한다.

**함정 3: 부스트 보존량이 "새로운" 물리를 담고 있다?**

$\vec{G} = M\vec{R}_{\text{cm}} - \vec{P}t = \text{const}$는 사실 "질량 중심이 등속 직선 운동한다"와 동치다. 이것은 운동량 보존으로부터 이미 따라 나오는 것처럼 보인다: $\vec{P} = M\dot{\vec{R}}_{\text{cm}} = \text{const}$이면 $\vec{R}_{\text{cm}} = \vec{R}_0 + \frac{\vec{P}}{M}t$.

미묘한 점: 부스트 보존량은 운동량 보존과 **독립적인** 정보를 준다. $\vec{P}$가 보존되어도 $\vec{G}$의 초기 값(즉, $\vec{R}_0 = \vec{G}/M$)이 별도의 보존량이다. 군론적으로, 갈릴레이 군은 병진군과 부스트군이 반직접곱(semidirect product)으로 결합된 것이다.

**함정 4: 갈릴레이 군의 비가환 구조**

갈릴레이 대수에서 부스트 생성원 $K_i$와 병진 생성원 $P_i$의 교환자가 0이 아니다. 이 비가환성이 질량 중심확장(central extension)으로 이어지고, 이것이 비상대론적 양자역학에서 질량이 "슈퍼선택 규칙(superselection rule)"을 만족하는 이유가 된다.

## ⚙️ 제1원리 유도

### 1. 갈릴레이 군의 구조

갈릴레이 변환은 다음 형태다:

$$\vec{r} \to R\vec{r} + \vec{v}_0 t + \vec{a}, \quad t \to t + s,$$

여기서 $R \in \text{SO}(3)$는 회전 행렬, $\vec{v}_0$는 부스트 속도, $\vec{a}$는 공간 병진, $s$는 시간 병진이다. 이 매개변수들의 수:

| 변환 | 매개변수 | 수 |
|------|---------|---|
| 시간 병진 | $s$ | 1 |
| 공간 병진 | $\vec{a}$ | 3 |
| 회전 | SO(3) 각도 | 3 |
| 갈릴레이 부스트 | $\vec{v}_0$ | 3 |
| **합계** | | **10** |

갈릴레이 대수 $\mathfrak{gal}(3)$의 교환자 관계:

$$[J_i, J_j] = \epsilon_{ijk} J_k, \quad [J_i, P_j] = \epsilon_{ijk} P_k, \quad [J_i, K_j] = \epsilon_{ijk} K_k,$$

$$[K_i, P_j] = \delta_{ij} M, \quad [K_i, K_j] = 0, \quad [P_i, P_j] = 0, \quad [H, P_i] = [H, J_i] = 0,$$

$$[H, K_i] = -P_i.$$

여기서 $J_i$는 회전, $P_i$는 공간 병진, $K_i$는 부스트, $H$는 시간 병진의 생성원이다. $M$은 질량 중심확장(central extension)이다.

### 2. 부스트 대칭 → 보존량 유도

$N$개 입자계에서 갈릴레이 부스트 $\vec{r}_\alpha \to \vec{r}_\alpha + \vec{v}_0 t$, $\dot{\vec{r}}_\alpha \to \dot{\vec{r}}_\alpha + \vec{v}_0$를 가한다.

라그랑지안 $L = \sum_\alpha \frac{1}{2}m_\alpha|\dot{\vec{r}}_\alpha|^2 - V(\{\vec{r}_\alpha - \vec{r}_\beta\})$의 변화:

$$\delta L = \sum_\alpha m_\alpha \dot{\vec{r}}_\alpha \cdot \vec{v}_0 = \vec{v}_0 \cdot \sum_\alpha m_\alpha \dot{\vec{r}}_\alpha = \vec{v}_0 \cdot \vec{P}.$$

이것은 0이 아니다! 따라서 부스트는 라그랑지안의 정확한 대칭이 아니다. 그러나

$$\delta L = \vec{v}_0 \cdot \vec{P} = \vec{v}_0 \cdot \frac{d}{dt}\!\left(\sum_\alpha m_\alpha \vec{r}_\alpha\right) = \frac{d}{dt}\!\left(\vec{v}_0 \cdot \sum_\alpha m_\alpha \vec{r}_\alpha\right) = \varepsilon\frac{d\Lambda}{dt}$$

임을 확인할 수 있다. 여기서 $\Lambda = \hat{n} \cdot M\vec{R}_{\text{cm}}$ (부스트 방향을 $\hat{n}$, $|\vec{v}_0| = \varepsilon$으로 분리). 즉, $L$은 전체 시간 미분만큼 변한다. 뇌터 정리의 일반 형태가 적용된다.

**뇌터 보존량:** $\delta\vec{r}_\alpha = t\hat{n}$이므로

$$Q = \sum_\alpha \frac{\partial L}{\partial\dot{\vec{r}}_\alpha}\cdot(t\hat{n}) - \Lambda = t\hat{n}\cdot\vec{P} - \hat{n}\cdot M\vec{R}_{\text{cm}} = \hat{n}\cdot(t\vec{P} - M\vec{R}_{\text{cm}}).$$

따라서 **갈릴레이 부스트 보존량**

$$\boxed{\vec{G} = M\vec{R}_{\text{cm}} - \vec{P}t = \text{const}}$$

이 보존된다. $\frac{d\vec{G}}{dt} = 0$임을 확인:

$$\frac{d\vec{G}}{dt} = M\dot{\vec{R}}_{\text{cm}} - \vec{P} - t\dot{\vec{P}} = \vec{P} - \vec{P} - 0 = 0. \quad\square$$

여기서 $M\dot{\vec{R}}_{\text{cm}} = \vec{P}$와 $\dot{\vec{P}} = 0$(운동량 보존)을 이용했다.

**물리적 의미:** $\vec{G} = \text{const}$를 재정리하면

$$M\vec{R}_{\text{cm}}(t) = \vec{P}t + M\vec{R}_{\text{cm}}(0),$$

$$\vec{R}_{\text{cm}}(t) = \vec{R}_{\text{cm}}(0) + \frac{\vec{P}}{M}t.$$

질량 중심은 등속 직선 운동을 한다. $\square$

### 3. 10개 생성원의 보존량 대응표

| 대칭 변환 | 생성원 | 뇌터 보존량 |
|---------|------|----------|
| 시간 병진 | $H$ | 에너지 $E$ |
| $x$ 병진 | $P_x$ | $x$-운동량 $P_x$ |
| $y$ 병진 | $P_y$ | $y$-운동량 $P_y$ |
| $z$ 병진 | $P_z$ | $z$-운동량 $P_z$ |
| $x$-축 회전 | $J_x$ | $x$-각운동량 $L_x$ |
| $y$-축 회전 | $J_y$ | $y$-각운동량 $L_y$ |
| $z$-축 회전 | $J_z$ | $z$-각운동량 $L_z$ |
| $x$ 부스트 | $K_x$ | $G_x = MX_{\text{cm}} - P_x t$ |
| $y$ 부스트 | $K_y$ | $G_y = MY_{\text{cm}} - P_y t$ |
| $z$ 부스트 | $K_z$ | $G_z = MZ_{\text{cm}} - P_z t$ |

10개의 대칭 → 10개의 보존량. $\square$

## 🧪 실험·관측 증거

**N체 시뮬레이션에서 질량 중심 검증:** 항성 동역학 시뮬레이션(예: GADGET, Arepo 코드)에서 총 운동량과 질량 중심 속도가 수백만 타임 스텝에 걸쳐 기계 정밀도(floating point precision)로 보존됨이 확인된다. 이는 갈릴레이 불변성의 수치적 검증이다.

**충돌 실험의 질량 중심 틀:** 입자 물리학에서 "중심 질량 틀(center-of-mass frame, CMF)"은 $\vec{P}_{\text{total}} = 0$으로 정의된다. 이 틀이 존재하고 관성 틀이라는 것이 갈릴레이(또는 로렌츠) 부스트 대칭의 귀결이다. LHC의 p-p 충돌에서 CMF 에너지 13 TeV가 유지되는 것이 이를 검증한다.

**마이켈슨-몰리 실험(1887):** 이 실험은 갈릴레이 부스트 대칭이 전자기학에서 깨짐을 보였다. 즉, 갈릴레이 군이 빛의 전파를 기술하는 맥스웰 방정식의 대칭이 아니다. 이것이 갈릴레이 군 → 푸앵카레 군으로의 전환, 즉 특수 상대론 탄생의 단초가 됐다.

## 🔬 경계

**특수 상대론적 한계:** 갈릴레이 군은 $v \ll c$ 한계에서만 유효하다. 로렌츠 부스트에서는 속도 덧셈이 비선형:

$$v_{\text{rel}} = \frac{v_1 + v_2}{1 + v_1 v_2/c^2}.$$

$c \to \infty$ 한계에서 갈릴레이 덧셈 $v_{\text{rel}} = v_1 + v_2$로 환원된다. 대응하는 대칭군의 변화: 푸앵카레 군 $\to$ 갈릴레이 군.

**비상대론적 양자역학:** 슈뢰딩거 방정식이 갈릴레이 군에 대해 공변(covariant)이 아니다. 정확히는, 갈릴레이 군의 중심확장(central extension)인 **Bargmann 군**의 표현으로 기술된다. 파동함수는 부스트 하에서 위상 인자를 얻는다:

$$\psi \to e^{i(m\vec{v}\cdot\vec{r} - mv^2t/2)/\hbar}\psi.$$

이 위상이 갈릴레이 대수의 중심 원소 $M$과 관련된다. 결과적으로, 비상대론적 양자역학에서 질량이 다른 입자는 중첩(superposition)될 수 없다(질량 슈퍼선택 규칙).

**강체 역학에서의 갈릴레이 군:** 강체의 자유도는 질량 중심 위치(3) + 방향각(3) = 6. 갈릴레이 대칭으로 인해 고립된 강체의 질량 중심은 등속 운동하고, 방향(spin)은 각운동량 보존을 따른다. 뒤따르는 나머지 3개 자유도(내부 회전)가 강체 동역학의 비선형 구조를 만든다.

## 🧬 횡단 원리

**→ L0 군론:** 갈릴레이 군 $\text{Gal}(3) = (\mathbb{R}^3 \rtimes \text{SO}(3)) \ltimes \mathbb{R}^4$. 반직접곱(semidirect product) 구조가 생성원 교환자 관계에서 보인다. 군의 표현이론(Wigner의 방법)이 허용 가능한 입자 종류(스핀, 질량)를 분류한다.

**→ L0 대칭과 보존량:** 10개 보존량은 완전한 갈릴레이 군의 생성원과 일대일 대응한다. 이것이 고전 역학에서 최대로 가능한 시공간 대칭의 수다(적분 가능한 계에서는 추가 보존량이 있을 수 있으나, 이는 동적 대칭(dynamic symmetry)에 기인).

**→ L2 특수 상대론:** 갈릴레이 군의 상대론적 대응은 푸앵카레 군(10차원). 생성원 대응: 시간 병진 → $H$, 공간 병진 → $P_i$, 회전 → $J_i$, 로렌츠 부스트 → $K_i$. 그러나 로렌츠 부스트의 교환자 구조가 달라:

$$[K_i, K_j]_{\text{Lorentz}} = -\epsilon_{ijk}J_k \neq 0, \quad [K_i, K_j]_{\text{Galilei}} = 0.$$

**→ L2 양자장론:** 갈릴레이 군의 중심확장이 슈뢰딩거 방정식의 기원이다. 상대론적 경우 클라인-고든 방정식과 디락 방정식이 각각 정수 스핀과 반정수 스핀 입자를 기술한다. 스핀의 존재 자체가 푸앵카레 군의 표현에서 비롯된다(비고: 갈릴레이 군에서도 스핀은 가능하지만 다른 방식).

**→ 통계역학:** 질량 중심 등속 운동 → 계의 운동을 내부 운동과 질량 중심 운동으로 분리 가능. 통계역학의 분배 함수에서 질량 중심 운동이 인수 분해되는 근거 → 이상 기체의 병진 자유도 분리(→ L2).

## 🪜 창발

갈릴레이 군의 대칭 구조가 어떻게 거시적 현상으로 창발하는가?

**유체 역학으로의 창발:** $N$ 입자의 갈릴레이 불변 계를 연속 유체로 기술하면(나비에-스토크스 방정식), 갈릴레이 불변성이 유체 방정식의 불변성으로 이어진다. 유체의 "무한소 셀" 각각이 갈릴레이 불변적으로 행동한다.

**결정 내부에서의 갈릴레이 불변성 깨짐:** 결정 격자는 연속 병진 대칭을 깨고 이산 격자 대칭만 남긴다. 그러나 포논(음성자, phonon)이 골드스톤 모드로 나타난다(→ 연속 대칭 깨짐). 이는 갈릴레이 군의 부분 군 구조가 물질의 상(phase)을 분류하는 원리를 보여 준다.

**비상대론적 응집물질론:** 브로글리파, 쿠퍼쌍, BEC — 이 모든 것이 갈릴레이 불변적 슈뢰딩거 방정식의 해 구조에서 나온다. 갈릴레이 군이 허용하는 표현(파동 함수의 종류)이 물질의 기본 자유도를 결정한다.

## 📐 예측·반증

**예측 1:** 고립계에서 외부 토크와 외력이 없으면 10개 보존량 모두 상수여야 한다. N체 시뮬레이션에서 이를 수치적으로 검증: 시간 $t$에서의 부스트 보존량 $\vec{G}(t)$가 $\vec{G}(0)$과 같아야 한다.

**예측 2:** 갈릴레이 군이 특수 상대론에서 깨진다면, 부스트 보존량의 형태가 바뀌어야 한다. 실제로 상대론에서 $\vec{G}_{\text{rel}} = E\vec{r}/c^2 - \vec{p}t$로 수정된다. $v/c \ll 1$에서 $E \approx mc^2$이면 $\vec{G}_{\text{rel}} \approx mc^2\vec{r}/c^2 - \vec{p}t = m\vec{r} - \vec{p}t$로 갈릴레이 형태 회복.

**반증 가능한 예측:** 갈릴레이 대칭이 매우 미세하게 깨진다면(예: 절대 공간의 존재), 질량 중심의 가속이 관측되어야 한다. 현재까지 고립계에서의 질량 중심 가속은 관측된 바 없다.

**마하 원리의 검증:** 드 지터 시공간에서 갈릴레이 군의 역할이 달라진다. WMAP과 플랑크 위성의 우주론적 관측은 대규모 우주 구조가 갈릴레이 군의 연속 대칭(공간 균질성)을 $10^{-5}$ 수준에서 만족한다고 보여 준다.

## 🤔 다음 질문

- 스케일 변환(디일레이션)은 갈릴레이 군의 일부인가? 아니라면 어떤 경우에 별도의 대칭이 되는가? (→ 05-scaling-virial.md)
- 푸앵카레 군의 10개 생성원과 갈릴레이 군의 10개 생성원은 어떻게 대응하고 어떻게 다른가?
- 비상대론적 양자역학에서 갈릴레이 군의 중심확장이 왜 필요한가? Bargmann 군은 무엇인가?
- 갈릴레이 군의 표현 이론이 허용하는 "입자"의 종류는 무엇인가? 스핀이 정수 값만 가능한가?
- 갈릴레이 불변성과 열역학 제2법칙(시간 비대칭)은 어떻게 공존할 수 있는가?

---

```
🧩 Principle  — 갈릴레이 군의 10개 생성원: 시간 병진(→E), 공간 병진(→P), 회전(→L), 부스트(→G=MR_cm−Pt=const).
🔬 Boundary   — v~c 에서 갈릴레이 군 → 푸앵카레 군; 양자역학에서 중심확장(Bargmann) 필요; 결정에서 이산 대칭으로 환원.
🪜 Emergence  — 미시 갈릴레이 대칭 → 거시적 질량 중심 등속 운동 → 유체 역학의 갈릴레이 불변성 → BEC, 포논 등 응집물질 현상.
```

## 📝 연습문제

**문제 1 (기초)** 질량 $m_1 = 1\,\text{kg}$인 물체가 속도 $\vec{v}_1 = (3, 0, 0)\,\text{m/s}$로, 질량 $m_2 = 2\,\text{kg}$인 물체가 속도 $\vec{v}_2 = (-1, 2, 0)\,\text{m/s}$로 운동한다. $t = 0$에서 위치가 각각 $\vec{r}_1 = (0, 0, 0)$, $\vec{r}_2 = (3, 0, 0)\,\text{m}$일 때, 부스트 보존량 $\vec{G}$를 구하라. 또한 $t = 5\,\text{s}$에서 질량 중심 위치를 두 가지 방법(직접 계산 / $\vec{G}$ 이용)으로 구하라.

<details>
<summary>해설</summary>

총 질량 $M = 3\,\text{kg}$.

초기 총 운동량: $\vec{P} = m_1\vec{v}_1 + m_2\vec{v}_2 = (3, 0, 0) + (-2, 4, 0) = (1, 4, 0)\,\text{kg·m/s}$.

초기 질량 중심: $\vec{R}_{\text{cm}}(0) = \frac{m_1\vec{r}_1 + m_2\vec{r}_2}{M} = \frac{(0,0,0) + (6,0,0)}{3} = (2, 0, 0)\,\text{m}$.

부스트 보존량: $\vec{G} = M\vec{R}_{\text{cm}}(0) - \vec{P}\cdot 0 = 3(2,0,0) = (6, 0, 0)\,\text{kg·m}$.

$t = 5\,\text{s}$에서:

방법 1 (직접): $\vec{r}_1(5) = (15, 0, 0)$, $\vec{r}_2(5) = (-2, 10, 0)$. $\vec{R}_{\text{cm}}(5) = \frac{(15,0,0) + 2(-2,10,0)}{3} = \frac{(11,20,0)}{3} = (\frac{11}{3}, \frac{20}{3}, 0)$.

방법 2 ($\vec{G}$ 이용): $M\vec{R}_{\text{cm}}(5) = \vec{G} + \vec{P}\cdot 5 = (6,0,0) + 5(1,4,0) = (11, 20, 0)$. $\vec{R}_{\text{cm}}(5) = (11/3, 20/3, 0)$. 동일. $\square$
</details>

**문제 2 (심화)** 갈릴레이 대수의 교환자 $[H, K_i] = -P_i$를 이용하여, 에너지 $H$와 부스트 생성원 $K_i$의 포아송 괄호(Poisson bracket)가 운동량과 관련됨을 고전역학에서 직접 확인하라. (힌트: $H = E$, $K_i = G_i = MX_{\text{cm},i} - P_i t$로 놓고 포아송 괄호 $\{H, G_i\}$를 계산하라.)

<details>
<summary>해설</summary>

포아송 괄호: $\{A, B\} = \sum_k \left(\frac{\partial A}{\partial q_k}\frac{\partial B}{\partial p_k} - \frac{\partial A}{\partial p_k}\frac{\partial B}{\partial q_k}\right)$.

$G_i = \sum_\alpha m_\alpha r_{\alpha,i} - P_i t$ (단, $t$는 매개변수로 취급).

$\{E, G_i\} = \sum_{\alpha,k}\left(\frac{\partial E}{\partial r_{\alpha,k}}\frac{\partial G_i}{\partial p_{\alpha,k}} - \frac{\partial E}{\partial p_{\alpha,k}}\frac{\partial G_i}{\partial r_{\alpha,k}}\right).$

$\frac{\partial G_i}{\partial p_{\alpha,k}} = -\delta_{ik}$, $\frac{\partial G_i}{\partial r_{\alpha,k}} = m_\alpha\delta_{ik}$.

$\frac{\partial E}{\partial r_{\alpha,k}} = -F_{\alpha,k}$ (힘의 성분), $\frac{\partial E}{\partial p_{\alpha,k}} = \frac{p_{\alpha,k}}{m_\alpha} = v_{\alpha,k}$.

$$\{E, G_i\} = \sum_\alpha\left(F_{\alpha,i} - m_\alpha v_{\alpha,i} \cdot m_\alpha \cdot \frac{1}{m_\alpha}\right) = \sum_\alpha F_{\alpha,i} - P_i = F_{\text{ext},i} - P_i.$$

외력이 없으면($F_{\text{ext}} = 0$): $\{E, G_i\} = -P_i$.

대응: $[H, K_i] = -P_i$ (양자 대수 / 리 대수 관계). $\square$
</details>

**문제 3 (논문 비평)** Bargmann (1954) "On unitary ray representations of continuous groups"는 갈릴레이 군의 중심확장이 비상대론적 양자역학에서 왜 필수적인지를 보였다. 갈릴레이 군 자체의 표현으로는 슈뢰딩거 방정식이 공변(covariant)하지 않음을 고전적 관점에서 논하라.

<details>
<summary>해설</summary>

고전적 관점에서 갈릴레이 부스트 하의 라그랑지안 변화:

$$L \to L + \frac{d\Lambda}{dt}, \quad \Lambda = M\vec{v}_0\cdot\vec{r}_{\text{cm}}.$$

$\Lambda$가 전체 미분으로 나타나므로 고전 운동 방정식은 불변이지만, 작용 $S$는 경계항만큼 변한다.

양자역학에서 경로 적분 $e^{iS/\hbar}$: 경계항이 변하면 파동함수가 위상 인자를 얻는다:

$$\psi \to e^{i\Lambda/\hbar}\psi = e^{i M\vec{v}_0\cdot\vec{r}/\hbar}\psi.$$

이 위상은 단순한 공변성이 아니라 "프로젝티브 표현(projective representation)"을 나타낸다. 갈릴레이 군의 일반적인 (비프로젝티브) 표현으로는 이를 담을 수 없다.

Bargmann은 이 위상을 군의 중심 원소 $M$으로 기술하는 확장 군(Bargmann 군)을 도입했다. 갈릴레이 군 + 위상 인자 = Bargmann 군 (11차원 리 군).

물리적 귀결: 다른 질량 $m_1 \neq m_2$인 입자들의 중첩 $\alpha|\psi_1\rangle + \beta|\psi_2\rangle$은 갈릴레이 부스트 하에서 일관되게 변환되지 않는다 — 이것이 질량 슈퍼선택 규칙의 기원이다. 특수 상대론에서는 질량 슈퍼선택 규칙이 없다(정지 에너지가 달라도 중첩 가능). $\square$
</details>

## 🧮 수치 실험

### 실험 1 — N체 시뮬레이션에서 10개 보존량 추적

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 3입자 중력 계 (단위: G=1)
N = 3
masses = np.array([1.0, 2.0, 1.5])

def nbody(t, y):
    # y: [x1,y1,x2,y2,x3,y3, vx1,vy1,vx2,vy2,vx3,vy3]
    pos = y[:2*N].reshape(N, 2)
    vel = y[2*N:].reshape(N, 2)
    acc = np.zeros((N, 2))
    for i in range(N):
        for j in range(N):
            if i != j:
                dr = pos[j] - pos[i]
                r = np.linalg.norm(dr)
                r = max(r, 0.1)  # 소프트닝
                acc[i] += masses[j] / r**3 * dr
    return np.concatenate([vel.flatten(), acc.flatten()])

# 초기 조건
pos0 = np.array([[0., 1.], [1., -0.5], [-1., -0.5]])
vel0 = np.array([[0.5, 0.2], [-0.3, -0.4], [0.1, 0.3]])

y0 = np.concatenate([pos0.flatten(), vel0.flatten()])
t_span = (0, 20)
t_eval = np.linspace(*t_span, 4000)

sol = solve_ivp(nbody, t_span, y0, t_eval=t_eval, rtol=1e-11)
pos = sol.y[:2*N].reshape(N, 2, -1)
vel = sol.y[2*N:].reshape(N, 2, -1)

M_tot = np.sum(masses)
# 에너지
T = np.sum([0.5*masses[i]*(vel[i,0]**2 + vel[i,1]**2) for i in range(N)], axis=0)
V = np.zeros(len(sol.t))
for i in range(N):
    for j in range(i+1, N):
        dr = np.sqrt((pos[i,0]-pos[j,0])**2 + (pos[i,1]-pos[j,1])**2)
        dr = np.maximum(dr, 0.1)
        V -= masses[i]*masses[j] / dr
E = T + V

# 총 운동량
Px = np.sum([masses[i]*vel[i,0] for i in range(N)], axis=0)
Py = np.sum([masses[i]*vel[i,1] for i in range(N)], axis=0)

# 각운동량 (z성분)
Lz = np.sum([masses[i]*(pos[i,0]*vel[i,1] - pos[i,1]*vel[i,0]) for i in range(N)], axis=0)

# 부스트 보존량
Rcm_x = np.sum([masses[i]*pos[i,0] for i in range(N)], axis=0) / M_tot
Rcm_y = np.sum([masses[i]*pos[i,1] for i in range(N)], axis=0) / M_tot
Gx = M_tot*Rcm_x - Px*sol.t
Gy = M_tot*Rcm_y - Py*sol.t

fig, axes = plt.subplots(2, 3, figsize=(15, 8))

# 에너지
axes[0,0].plot(sol.t, E - E[0], color='crimson')
axes[0,0].set_title(f'ΔE: max = {np.max(np.abs(E-E[0])):.2e}')
axes[0,0].set_ylabel('ΔE')

# 운동량
axes[0,1].plot(sol.t, Px - Px[0], label='ΔPx', color='blue')
axes[0,1].plot(sol.t, Py - Py[0], label='ΔPy', color='red')
axes[0,1].set_title(f'ΔP: max = {max(np.max(np.abs(Px-Px[0])), np.max(np.abs(Py-Py[0]))):.2e}')
axes[0,1].legend()

# 각운동량
axes[0,2].plot(sol.t, Lz - Lz[0], color='green')
axes[0,2].set_title(f'ΔLz: max = {np.max(np.abs(Lz-Lz[0])):.2e}')

# 부스트 보존량
axes[1,0].plot(sol.t, Gx - Gx[0], label='ΔGx', color='purple')
axes[1,0].plot(sol.t, Gy - Gy[0], label='ΔGy', color='orange')
axes[1,0].set_title(f'ΔG: max = {max(np.max(np.abs(Gx-Gx[0])), np.max(np.abs(Gy-Gy[0]))):.2e}')
axes[1,0].legend()

# 질량 중심 궤도
axes[1,1].plot(Rcm_x, Rcm_y, color='black', linewidth=2, label='질량 중심')
for i in range(N):
    axes[1,1].plot(pos[i,0], pos[i,1], alpha=0.5, label=f'm{i+1}={masses[i]}')
axes[1,1].set_aspect('equal')
axes[1,1].legend(fontsize=7)
axes[1,1].set_title('궤도 (질량 중심: 등속 직선)')

# 질량 중심 속도
vcm_x = Px / M_tot
vcm_y = Py / M_tot
axes[1,2].plot(sol.t, vcm_x, label='Vcm_x', color='navy')
axes[1,2].plot(sol.t, vcm_y, label='Vcm_y', color='tomato')
axes[1,2].set_title(f'질량중심 속도 (일정): Δmax = {max(np.max(np.abs(vcm_x-vcm_x[0])), np.max(np.abs(vcm_y-vcm_y[0]))):.2e}')
axes[1,2].legend()

for ax in axes.flatten():
    ax.set_xlabel('시간 t')
plt.suptitle('갈릴레이 군의 10개 보존량 수치 검증 (3체 문제)', fontsize=12)
plt.tight_layout()
plt.savefig('galilean_conserved_quantities.png', dpi=150)
plt.show()
```

### 실험 2 — 갈릴레이 부스트 하의 궤도 변환 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 1입자 + 고정 중심력 (2체를 1체로 환원)
def central_force(t, y):
    x, y_pos, vx, vy = y
    r = np.sqrt(x**2 + y_pos**2)
    r = max(r, 0.05)
    return [vx, vy, -x/r**3, -y_pos/r**3]

y0 = [1.0, 0.0, 0.0, 1.2]
t_span = (0, 15)
t_eval = np.linspace(*t_span, 3000)

sol = solve_ivp(central_force, t_span, y0, t_eval=t_eval, rtol=1e-11)
x, y_pos, vx, vy = sol.y

# 갈릴레이 부스트 v0 = (0.5, 0.3)
v0 = np.array([0.5, 0.3])
x_boost = x + v0[0]*sol.t
y_boost = y_pos + v0[1]*sol.t
vx_boost = vx + v0[0]
vy_boost = vy + v0[1]

# 두 틀에서 각운동량 비교
L_orig = x*vy - y_pos*vx
L_boost = x_boost*vy_boost - y_boost*vx_boost

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
axes[0].plot(x, y_pos, label='원래 틀', color='blue')
axes[0].plot(x_boost, y_boost, label='부스트 틀', color='red', linestyle='--')
axes[0].set_aspect('equal')
axes[0].legend()
axes[0].set_title('갈릴레이 부스트 후 궤도 비교')

axes[1].plot(sol.t, L_orig, label='L (원래)', color='blue')
axes[1].plot(sol.t, L_boost, label='L (부스트)', color='red', linestyle='--')
axes[1].set_title('각운동량: 부스트 틀에서 달라짐')
axes[1].legend()

# 질량 중심 속도는 두 틀에서 v0만큼 차이
vcm_orig = np.array([vx.mean(), vy.mean()])
vcm_boost = np.array([(vx+v0[0]).mean(), (vy+v0[1]).mean()])
axes[2].axis('off')
axes[2].text(0.1, 0.7, f"원래 틀 Vcm = ({vcm_orig[0]:.3f}, {vcm_orig[1]:.3f})", fontsize=11)
axes[2].text(0.1, 0.5, f"부스트 틀 Vcm = ({vcm_boost[0]:.3f}, {vcm_boost[1]:.3f})", fontsize=11)
axes[2].text(0.1, 0.3, f"차이 = {np.linalg.norm(vcm_boost-vcm_orig-v0):.2e} (≈0)", fontsize=11)
axes[2].set_title('갈릴레이 부스트 검증')

plt.tight_layout()
plt.savefig('galilean_boost.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: 운동량·각운동량](./03-momentum-angular-momentum.md) · [🏠 README](../README.md) · [다음: 스케일링 대칭과 비리얼 정리 ▶](./05-scaling-virial.md)

</div>
