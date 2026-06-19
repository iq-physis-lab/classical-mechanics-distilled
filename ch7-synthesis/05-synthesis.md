# 05. 종합

*"같은 운동, 세 시선" — L1 고전역학의 두 뿌리가 모든 것을 안내한다.*

---

## 🎯 핵심 질문

L1 고전역학이 쌓아 온 모든 구조 — 세 형식, 대칭과 보존, 위상공간과 리우빌, 적분가능성과 카오스, 그리고 양자 다리 — 는 과연 하나의 통일된 그림으로 귀결되는가? 두 뿌리 **"$\delta S = 0$"**(최소작용 원리)과 **"대칭 → 보존"**(뇌터 정리)은 이 모든 구조를 어떻게 관통하는가?

---

## 🌍 어디서 나타나나

L1의 골격은 물리학의 모든 층위에서 살아 숨쉰다.

- **L2 전자기학**: 맥스웰 방정식은 4-퍼텐셜 라그랑지안 밀도 $\mathcal{L} = -\frac{1}{4}F_{\mu\nu}F^{\mu\nu}$의 $\delta S = 0$에서 유도.
- **L3 양자역학**: 파인만 경로 적분 $\int\mathcal{D}[q]\,e^{iS/\hbar}$ — 고전 작용 $S$가 중심. $\hbar\to0$에서 $\delta S=0$이 안장점.
- **L4 통계역학**: 리우빌 방정식은 해밀턴 역학의 위상공간 보존에서 직접 유도. 볼츠만 엔트로피 $S_B = k_B\ln W$의 $W$는 리우빌 부피에 비례.
- **L6 장론·대칭**: 게이지 대칭 $U(1), SU(2), SU(3)$은 뇌터 정리의 거대한 확장. 최소작용 원리는 표준 모형의 기초.
- **L0 수학 기초**: 심플렉틱 기하학, 리만 다양체, 리 군론 — 모두 L1의 구조적 언어.

---

## 🔍 직관의 함정

**함정 1.** "최소작용 원리는 경로가 '최소'임을 뜻한다." — 실제로는 **정류점**(stationary point, $\delta S = 0$)이다. 작용이 최소가 아닌 안장점·극대에 해당하는 물리 경로도 존재한다(켤레점 현상).

**함정 2.** "고전역학은 결정론적이므로 카오스가 없다." — 결정론과 예측불가능성은 다르다. 카오스 계는 결정론적 방정식을 따르나, 초기 조건 민감성으로 장기 예측이 원리적으로 불가능하다. 카오스는 결정론 내부의 구조적 복잡성이다.

**함정 3.** "라그랑주 = 해밀턴 형식은 항상 동치이므로 어느 것을 써도 된다." — 수치 적분에서는 동치가 아니다. 해밀턴 형식 + 심플렉틱 적분기만이 위상공간 구조를 보존한다.

**함정 4.** "$\delta S = 0$은 고전역학에서만 쓰인다." — 전혀 아니다. 일반 상대론의 아인슈타인 방정식, 양자장론의 파인만 규칙, 줄의 최소 곡률 — 모두 같은 원리의 발현이다. → L6.

---

## ⚙️ 제1원리 유도

### 두 뿌리의 위계

**뿌리 1: $\delta S = 0$ (최소작용 원리)**

작용 $S[q] = \int_{t_1}^{t_2} L(q,\dot{q},t)\,dt$.

변분 $\delta S = 0$에서:
$$\frac{d}{dt}\frac{\partial L}{\partial\dot{q}_i} - \frac{\partial L}{\partial q_i} = 0 \quad\text{(오일러-라그랑주)} \qquad\square$$

르장드르 변환 $H = p\dot{q} - L$ → 정준 방정식:
$$\dot{q} = \frac{\partial H}{\partial p},\quad \dot{p} = -\frac{\partial H}{\partial q} \qquad\square$$

뉴턴 방정식은 $L = T - V$를 넣으면 복구:
$$m\ddot{q} = -\frac{\partial V}{\partial q} \qquad\square$$

**뿌리 2: 대칭 → 보존 (뇌터 정리)**

$L$이 연속 대칭 $q_i \to q_i + \varepsilon f_i(q)$ 하에 불변이면:
$$J = \sum_i \frac{\partial L}{\partial\dot{q}_i} f_i(q) = \text{상수} \qquad\square$$

| 대칭 | 보존량 |
|---|---|
| 시간 평행이동 | 에너지 $E = H$ |
| 공간 평행이동 | 선운동량 $\mathbf{p}$ |
| 회전 | 각운동량 $\mathbf{L}$ |
| 갈릴레이 부스트 | 질량 중심 $m\mathbf{r} - \mathbf{p}t$ |
| 스케일 변환 | 비리얼(부분적) |

---

### 골격 회수: L1 전체 지도

```
        δS = 0
       ╱        ╲
   L(q,q̇)      H(q,p)
      │            │
   EL 방정식    정준 방정식
      │            │
   뉴턴 복구    위상공간 흐름
                   │
         ┌─────────┴──────────┐
    리우빌 정리          포아송 괄호
    (부피 보존)          {F,H}=ḞŻ
         │                    │
    통계역학 →L4        양자화 →L3
    (엔트로피 창발)    [q̂,p̂]=iℏ

        대칭 → 뇌터
        │
   보존량 구조
        │
   ┌────┴────┐
적분가능    카오스
(KAM 토러스)  (λ_max>0)
   │            │
규칙 궤도    혼돈 확산
   →ch6       →L4
```

---

### 포아송 괄호 → 양자 교환자

$$\{q_i, p_j\} = \delta_{ij} \xrightarrow{\text{정준 양자화}} \frac{1}{i\hbar}[\hat{q}_i,\hat{p}_j] = \delta_{ij} \qquad\square$$

해밀턴-야코비 $\partial_t S + H(q,\partial_q S) = 0$ 에서 $S = -i\hbar\ln\psi$ 치환 → 슈뢰딩거 방정식.
$\hbar\to 0$: WKB, 보어-좀머펠트. → 04.

---

### 리우빌 → 통계역학

위상공간 밀도 $\rho(q,p,t)$:
$$\frac{\partial\rho}{\partial t} + \{\rho, H\} = 0 \quad\text{(리우빌 방정식)}$$

$\rho$가 에르고딕이면 마이크로캐노니컬 앙상블로 창발:
$$\rho_{\rm mc} = \delta(H - E) / \Omega(E), \quad \Omega(E) = \int dq\,dp\,\delta(H-E)$$

볼츠만 엔트로피: $S = k_B\ln\Omega(E)$. → L4.

---

### 적분가능성 붕괴 → 카오스

KAM 정리(1954–63): 가적분 계에 작은 섭동 $\varepsilon H_1$을 더하면, **비공명 토러스**는 살아남고 공명 토러스는 파괴된다.

$$H = H_0(I) + \varepsilon H_1(\theta, I)$$

- 공명: $\mathbf{n}\cdot\boldsymbol{\omega}(I) = 0$ → 토러스 파괴 → 카오스 층 형성.
- 비공명 (KAM 조건): $|\mathbf{n}\cdot\boldsymbol{\omega}| > \frac{\gamma}{|\mathbf{n}|^\tau}$ → 토러스 생존.

$\varepsilon$이 임계값을 초과하면 전역 카오스. → ch6. $\square$

---

## 🧪 실험·관측 증거

- **태양계 안정성**: KAM 이론 + 심플렉틱 적분으로 5 Gyr 태양계 시뮬레이션 — 수성이 약 1% 확률로 혼돈적(라스카르 1994).
- **가속기 빔**: 심플렉틱 전달행렬로 LHC 빔 10^11 턴 추적 — 포아송 괄호 구조가 빔 안정성의 수학적 보증.
- **양자 카오스(BGS 추측)**: 고전 카오스 계의 양자 에너지 준위 간격이 GUE/GOE 분포를 따름 — 고전-양자 대응의 통계적 흔적.
- **분자동역학**: 리우빌 + 심플렉틱 → 단백질 폴딩의 엔트로피 계산이 실험값과 일치.

---

## 🔬 경계

- **상대론**: 갈릴레이 대칭 $\to$ 푸앵카레 대칭. 라그랑지안 밀도가 로렌츠 스칼라 $\mathcal{L}$로 바뀜. 비상대론 L1은 $v \ll c$ 극한.
- **양자 중력**: 일반 공변성 + 정준 양자화의 충돌(시간 문제, 휠러-드윗 방정식). L1의 경계 최전선.
- **개방계·산일**: 계가 환경과 상호작용하면 해밀턴 구조가 깨진다. 드라이빙 강에–크래머스 방정식 등 비해밀턴 확장.
- **무한 자유도**: 장론. 라그랑지안 밀도 $\mathcal{L}(\phi,\partial_\mu\phi)$, 무한 차원 위상공간. 재정규화군이 필요. → L6.

---

## 🧬 횡단 원리

**최소작용 원리의 보편성**:
- 기하광학: 페르마 최소 시간 원리 ($\delta \int n\,ds = 0$) = 광선 방정식.
- 일반 상대론: 힐베르트 작용 $S = \int \sqrt{-g}\,R\,d^4x$ → 아인슈타인 방정식.
- 표준 모형: $\mathcal{L}_{\rm SM}$ → 게이지 보존과 페르미온 결합. → L6.

**대칭의 보편성**:
- 시공간 대칭(푸앵카레) → 에너지-운동량-각운동량 보존.
- 내부 대칭(게이지) → 전하 보존, 약한 아이소스핀, 색.
- 창발 대칭(자발 대칭 깨짐) → 난부-골드스톤 보존, 초전도, 페로자성. → L3, L6.

---

## 🪜 창발

L1의 구조에서 상위 층위들이 창발하는 경로:

```
L1 고전역학
    │
    ├──(ℏ→0 역방향)──▶ L3 양자역학  (파동함수, 간섭, 얽힘)
    │
    ├──(N→∞, 리우빌)──▶ L4 통계역학  (엔트로피, 상전이, 요동)
    │
    ├──(v→c)──▶ L2 전자기학  (광속 불변, 게이지 대칭)
    │
    └──(δS=0 보편화)──▶ L6 장론  (입자 = 장의 들뜸, 표준 모형)
```

모든 창발의 공통 언어는 **작용 $S$**와 **대칭 $G$**다. $\square$

---

## 📐 예측·반증

1. **KAM 생존 조건**: 특정 주파수비(황금비 $\phi = (\sqrt{5}+1)/2$)를 가진 토러스가 마지막까지 생존 → 포앵카레 단면에서 KAM 곡선 관측으로 확인.
2. **에너지 보존의 보편성**: $\partial L/\partial t = 0 \Rightarrow E = $ 상수. 라그랑지안이 명시적 시간 의존성을 가지면 에너지 비보존 예측 → 구동 진자 실험으로 검증.
3. **양자-고전 경계**: $\hbar/(m v_{\rm thermal} \ell) \gg 1$ 조건 → 양자 효과 지배. 조건 위반 → 고전 역학 유효. 냉원자·버클리볼(C$_{60}$) 실험으로 검증.

---

## 🤔 다음 질문

L1은 끝이지만 물리학은 시작이다. 던져야 할 질문들:

- **최소작용 원리는 왜 작동하는가?** 경로 적분에서 $\hbar\to 0$ 안장점으로 설명되지만, 경로 적분 자체는 왜 자연의 언어인가? → L3, L6.
- **대칭은 어디서 오는가?** 게이지 대칭은 발견되는가, 발명되는가? → L6, 철학.
- **카오스와 예측의 한계**: 라플라스의 악마는 원리적으로 불가능한가? 카오스 + 양자 불확정성의 이중 제약. → L3, L4.
- **일반 상대론**: 중력은 힘인가, 시공간의 곡률인가? 해밀턴 형식(ADM 형식)에서 시간 재발견 문제.
- **L0으로 내려가기**: 심플렉틱 기하학, 리 군론, 제약 이론의 수학 — 물리가 요청한 수학인가, 수학이 허락한 물리인가?

---

```
원리:  δS = 0 (최소작용) 과 대칭 → 보존 (뇌터) 이
       L1 고전역학 전체를 — 그리고 그 너머까지 — 안내한다.

경계:  v→c (상대론), ℏ finite (양자), N→∞ (통계역학),
       무한 자유도 (장론)에서 L1의 경계가 열린다.

창발:  L1 구조에서 L2·L3·L4·L6이 창발적으로 성장한다.
       작용 S와 대칭 G는 모든 층위의 공통 언어다.
```

---

---

```
🧩 Principle — $\delta S=0$ (최소작용)과 뇌터의 "대칭 $\to$ 보존"이 뉴턴·라그랑주·해밀턴·리우빌·WKB 모든 구조를 하나의 위계로 관통한다.
🔬 Boundary  — $v\to c$ (푸앵카레 대칭), $\hbar$ 유한 (양자), $N\to\infty$ (통계역학), 무한 자유도(장론)에서 L1의 틀이 열리고 각각 L2·L3·L4·L6의 확장이 요구된다.
🪜 Emergence — L1의 작용 $S$와 대칭군 $G$로부터 → L3 파인만 경로 적분 / → L4 볼츠만 엔트로피 $S_B=k_B\ln\Omega$ / → L6 표준 모형 게이지 대칭이 창발적으로 성장한다.
```

---

## 📝 연습문제

**문제 1 (기초)** 다음 표를 완성하라: 각 대칭에 해당하는 보존량을 뇌터 정리로 유도하라 (시간 평행이동, 공간 평행이동 $x$ 방향, $z$축 회전).

<details>
<summary>해설 보기</summary>

시간 평행이동 $t\to t+\varepsilon$: $L$이 불변이면 $E = \sum_i p_i\dot{q}_i - L = H$ 보존.

공간 평행이동 $x\to x+\varepsilon$: $f = (1,0,0)$, $J = \sum_i m_i\dot{x}_i = P_x$ 보존.

$z$축 회전 $\phi\to\phi+\varepsilon$: $J = \sum_i \frac{\partial L}{\partial\dot{\phi}_i} = L_z$ 보존.
각각 오일러-라그랑주에서 직접 확인: 순환 좌표 → 켤레 운동량 보존.
</details>

---

**문제 2 (심화)** $N=2$ 자유도 해밀턴 계에서 $F_1 = H$, $F_2$가 독립 보존량이면 계가 적분가능함을 보여라. (리우빌-아놀드 정리의 조건을 서술하고 직관적 증명.)

<details>
<summary>해설 보기</summary>

리우빌-아놀드: $N$ 자유도 계에서 $N$개의 독립 보존량 $F_1,\ldots,F_N$이 쌍마다 포아송 대합($\{F_i,F_j\}=0$)이면, 컴팩트 레벨 집합 $\{F_i=c_i\}$는 $N$-토러스이고 동역학이 토러스 위의 균일 흐름이다.

$N=2$: $F_1=H$, $\{F_1,F_2\}=0$. 2-토러스 $T^2$ 위의 운동 → 두 각 변수 $\theta_1,\theta_2$로 선형화: $\dot\theta_i = \omega_i(I)$. 이것이 "적분가능"의 정의: 작용-각 변수로 변환 가능.
</details>

---

**문제 3 (논문 비평)** 어떤 종합 리뷰 논문이 "라그랑주 역학은 오일러-라그랑주 방정식을 통해 최소작용 원리를 완전히 구현하므로, 해밀턴 형식은 단순히 편의적 재서술일 뿐 새로운 물리를 제공하지 않는다"고 주장한다. 이 주장의 타당한 부분과 오류를 각각 분석하라.

<details>
<summary>해설 보기</summary>

타당한 부분: 고전역학의 운동 방정식 예측력 측면에서 두 형식은 동치다(르장드르 변환이 역전 가능한 한). 특이 라그랑지안이 아닌 표준 계에서 동일한 궤도를 준다.

오류: 해밀턴 형식은 단순 재서술이 아니라 새로운 구조를 드러낸다. (1) 위상공간의 심플렉틱 구조와 리우빌 정리 → 통계역학의 기반. (2) 포아송 괄호 → 정준 양자화의 직접 언어. (3) 정준 변환 불변성 → 작용-각 변수, 적분가능성 분류. (4) 수치 적분에서 해밀턴 + 심플렉틱 적분기가 라그랑주 2계 ODE 적분보다 장기 안정성에서 우월. 이 구조들은 라그랑주 형식에서는 투명하지 않다.
</details>

---

## 🧮 수치 실험

### 실험 1 — KAM 토러스와 카오스의 공존: 표준 사상(Standard Map)

```python
import numpy as np
import matplotlib.pyplot as plt

def standard_map(theta, p, K):
    """치리코프 표준 사상 (주기 경계 [0, 2π])"""
    p_new = (p - K*np.sin(theta)) % (2*np.pi)
    theta_new = (theta + p_new) % (2*np.pi)
    return theta_new, p_new

fig, axes = plt.subplots(1, 3, figsize=(15, 5))
K_values = [0.5, 0.97, 2.0]  # K < 0.97: KAM 생존 / K=0.97: 임계 / K>0.97: 카오스

for ax, K in zip(axes, K_values):
    np.random.seed(42)
    n_orbits = 30
    n_steps  = 500

    for _ in range(n_orbits):
        th = np.random.uniform(0, 2*np.pi)
        p  = np.random.uniform(0, 2*np.pi)
        ths, ps = [th], [p]
        for __ in range(n_steps):
            th, p = standard_map(th, p, K)
            ths.append(th); ps.append(p)
        ax.scatter(ths, ps, s=0.2, alpha=0.5, c='steelblue')

    ax.set_title(f'표준 사상 K={K}\n{"KAM 토러스 생존" if K<0.97 else ("임계" if K<1.1 else "전역 카오스")}')
    ax.set_xlabel('θ'); ax.set_ylabel('p')
    ax.set_xlim(0, 2*np.pi); ax.set_ylim(0, 2*np.pi)

plt.suptitle('KAM-카오스 전이: 표준 사상 포앵카레 단면', fontsize=14)
plt.tight_layout()
plt.savefig('standard_map_KAM.png', dpi=150)
plt.show()
```

### 실험 2 — L1 전체 골격: 단일 계에서 세 형식 + 보존량 + 양자화 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# ======================================================
# 단순 조화 진동자로 L1 전체 골격 시연
# ======================================================
hbar = 1.0; m = 1.0; omega = 1.0
t_span = (0, 4*np.pi)
t_eval = np.linspace(*t_span, 2000)

# --- 1. 뉴턴 형식 ---
def newton_rhs(t, y):
    x, v = y
    return [v, -omega**2 * x]

sol_N = solve_ivp(newton_rhs, t_span, [1.0, 0.0], t_eval=t_eval, rtol=1e-10)
x_N, v_N = sol_N.y

# --- 2. 라그랑주 형식 (동일 결과, EL 방정식) ---
# EL: m*x'' + m*ω²*x = 0  →  동일
x_L = np.cos(omega * t_eval)   # 해석해
v_L = -omega * np.sin(omega * t_eval)

# --- 3. 해밀턴 형식 ---
def hamilton_rhs(t, y):
    q, p = y
    return [p/m, -m*omega**2*q]

sol_H = solve_ivp(hamilton_rhs, t_span, [1.0, 0.0], t_eval=t_eval, rtol=1e-10)
q_H, p_H = sol_H.y

# --- 에너지 보존 비교 ---
E_N = 0.5*m*v_N**2 + 0.5*m*omega**2*x_N**2
E_L = 0.5*m*v_L**2 + 0.5*m*omega**2*x_L**2
E_H = 0.5*p_H**2/m + 0.5*m*omega**2*q_H**2

# --- 양자: 코헤런트 상태 <x>(t) ---
x_Q = np.cos(omega * t_eval)  # 코헤런트 상태: <x> = 고전 해

fig, axes = plt.subplots(3, 1, figsize=(12, 10))

axes[0].plot(t_eval, x_N, label='뉴턴 $x(t)$', lw=2)
axes[0].plot(t_eval, x_L, '--', label='라그랑주(해석해)', lw=1.5)
axes[0].plot(t_eval, q_H, ':', label='해밀턴 $q(t)$', lw=2)
axes[0].plot(t_eval, x_Q, '-.', label='양자 $\langle\hat{x}\\rangle$', lw=1, alpha=0.7)
axes[0].set_ylabel('위치'); axes[0].legend(ncol=4)
axes[0].set_title('같은 운동, 세 시선 (+ 양자 에렌페스트)')

axes[1].plot(t_eval, E_N - E_N[0], label='뉴턴 ΔE')
axes[1].plot(t_eval, E_H - E_H[0], '--', label='해밀턴 ΔE')
axes[1].set_ylabel('에너지 편차'); axes[1].legend()
axes[1].set_title('에너지 보존 (뇌터: 시간 평행이동 대칭)')

# 위상공간: 세 형식 비교
axes[2].plot(x_N, v_N, label='뉴턴', lw=2)
axes[2].plot(x_L, v_L, '--', label='라그랑주', lw=1.5)
axes[2].plot(q_H, p_H, ':', label='해밀턴', lw=2)
axes[2].set_xlabel('q'); axes[2].set_ylabel('p')
axes[2].legend(); axes[2].set_aspect('equal')
axes[2].set_title('위상공간: 심플렉틱 타원 (리우빌 면적 보존)')

plt.tight_layout()
plt.savefig('l1_synthesis_comparison.png', dpi=150)
plt.show()

print("=" * 50)
print("L1 고전역학 종합 검증")
print(f"  뉴턴 에너지 최대 편차: {np.max(np.abs(E_N-E_N[0])):.2e}")
print(f"  해밀턴 에너지 최대 편차: {np.max(np.abs(E_H-E_H[0])):.2e}")
print(f"  세 형식의 위치 최대 차이 (뉴턴 vs 해밀턴): "
      f"{np.max(np.abs(x_N - q_H)):.2e}")
print("=" * 50)
print("δS=0 · 대칭→보존 · 포아송→양자 · 리우빌→통계")
print("L1 완결. L2·L3·L4·L6 으로 발사.")
```

### 실험 3 — 뇌터 보존량의 수치 검증

```python
import numpy as np
from scipy.integrate import solve_ivp

# 이방성 조화 진동자: ωx ≠ ωy → L_z 비보존 (대칭 깨짐)
# ωx = ωy → L_z 보존 (회전 대칭)

def aniso_rhs(t, y, wx, wy):
    x, y_pos, px, py = y
    return [px, py, -wx**2*x, -wy**2*y_pos]

def run_and_check(wx, wy, label):
    y0 = [1.0, 0.5, 0.3, 0.8]
    sol = solve_ivp(aniso_rhs, (0, 50), y0, args=(wx,wy),
                    t_eval=np.linspace(0,50,5000), rtol=1e-12)
    x, y_p, px, py = sol.y
    E  = 0.5*(px**2+py**2) + 0.5*(wx**2*x**2+wy**2*y_p**2)
    Lz = x*py - y_p*px
    print(f"{label}: ΔE/E₀ = {np.max(np.abs(E-E[0]))/E[0]:.2e}, "
          f"ΔL_z = {np.max(np.abs(Lz-Lz[0])):.2e} "
          f"({'보존' if np.max(np.abs(Lz-Lz[0]))<0.01 else '비보존'})")

run_and_check(1.0, 1.0, "등방성 (ωx=ωy=1): 회전 대칭 → L_z")
run_and_check(1.0, 1.5, "이방성 (ωx=1, ωy=1.5): 회전 대칭 깨짐")
run_and_check(1.0, 2.0, "이방성 (ωx=1, ωy=2.0): 리사주 궤도")
```

---

<div align="center">

[◀ 이전: 고전 → 양자 다리](./04-classical-to-quantum.md) · [🏠 README](../README.md)

</div>
