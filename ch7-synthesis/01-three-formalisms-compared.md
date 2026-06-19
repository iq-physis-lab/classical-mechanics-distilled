# 01. 세 형식의 비교

*뉴턴, 라그랑주, 해밀턴 — 같은 운동을 보는 세 개의 렌즈.*

---

## 🎯 핵심 질문

하나의 물리적 운동을 기술하는 데 왜 세 가지 형식이 존재하는가? 각 형식은 무엇을 **득**으로, 무엇을 **실**로 지불하는가? 이중진자라는 단일 계를 세 형식으로 전부 풀어보면, 형식 선택이 얼마나 계산 난이도를 바꾸는지 직접 드러난다.

---

## 🌍 어디서 나타나나

- **뉴턴 형식** — 입자 충돌, 로켓 추진, 직관적인 힘 분석. 일상적 공학 역학의 기본 언어.
- **라그랑주 형식** — 구속 운동(진자, 롤링, 슬라이딩), 로봇 팔, 다물체 동역학. 일반화 좌표가 구속을 자동으로 처리.
- **해밀턴 형식** — 통계역학(리우빌 정리), 위상공간 분석, 카오스 진단(포앵카레 단면), 정준 양자화의 출발점. → L3 양자역학의 언어.

---

## 🔍 직관의 함정

**함정 1.** "뉴턴이 가장 기본이므로 항상 뉴턴으로 풀어야 한다." — 이중진자를 뉴턴으로 풀면 구속력(장력) 두 개를 소거하는 과정이 필요하며, 최종 운동 방정식은 라그랑주 접근보다 훨씬 더 많은 대수를 요구한다.

**함정 2.** "라그랑주와 해밀턴은 언제나 동치다." — 르장드르 변환이 역전 가능할 때만 동치다. 특이(singular) 라그랑지안(예: 상대론적 전자기학의 게이지 계)에서는 해밀턴 구조가 디랙(Dirac) 제약 분석을 요구하며 단순 동치가 아니다.

**함정 3.** "해밀턴 형식은 라그랑주보다 어렵다." — 변수 수는 두 배지만($q,p$ 대 $q$만), 방정식은 1계이고 구조가 훨씬 대칭적이다. 위상공간에서의 기하학(심플렉틱 구조)이 보존 법칙을 투명하게 드러낸다.

---

## ⚙️ 제1원리 유도

### 이중진자 설정

질량 $m_1, m_2$, 길이 $\ell_1, \ell_2$의 이중진자. 일반화 좌표 $\theta_1, \theta_2$ (절대각).

**직교 좌표:**
$$x_1 = \ell_1\sin\theta_1,\quad y_1 = -\ell_1\cos\theta_1$$
$$x_2 = x_1 + \ell_2\sin\theta_2,\quad y_2 = y_1 - \ell_2\cos\theta_2$$

---

### 뉴턴 형식

상단 질량에 작용하는 힘: 중력 $m_1 g$ (아래), 장력 $T_1$ (위로), 하단 진자에 의한 반작용 $T_2$.

하단 질량: 중력 $m_2 g$, 장력 $T_2$.

가속도를 각도와 각속도로 변환하면 (구속 $r_1 = \ell_1$ 고정에서):
$$\ddot{x}_1 = \ell_1(\ddot\theta_1\cos\theta_1 - \dot\theta_1^2\sin\theta_1)$$

두 벡터 방정식 × 두 질량 = 4개 성분 방정식. 여기서 $T_1, T_2$를 소거하면 $\theta_1, \theta_2$에 대한 결합 2계 ODE를 얻는다. 과정이 번잡하고 실수하기 쉽다.

---

### 라그랑주 형식

운동 에너지:
$$T = \frac{1}{2}m_1\ell_1^2\dot\theta_1^2 + \frac{1}{2}m_2\bigl[\ell_1^2\dot\theta_1^2 + \ell_2^2\dot\theta_2^2 + 2\ell_1\ell_2\dot\theta_1\dot\theta_2\cos(\theta_1-\theta_2)\bigr]$$

퍼텐셜 에너지:
$$V = -(m_1+m_2)g\ell_1\cos\theta_1 - m_2 g\ell_2\cos\theta_2$$

라그랑지안 $L = T - V$. 오일러–라그랑주 방정식 $\frac{d}{dt}\frac{\partial L}{\partial\dot\theta_i} - \frac{\partial L}{\partial\theta_i} = 0$:

$$\theta_1$$에 대해:
$$(m_1+m_2)\ell_1\ddot\theta_1 + m_2\ell_2\ddot\theta_2\cos(\theta_1-\theta_2) + m_2\ell_2\dot\theta_2^2\sin(\theta_1-\theta_2) + (m_1+m_2)g\sin\theta_1 = 0$$

$$\theta_2$$에 대해:
$$m_2\ell_2\ddot\theta_2 + m_2\ell_1\ddot\theta_1\cos(\theta_1-\theta_2) - m_2\ell_1\dot\theta_1^2\sin(\theta_1-\theta_2) + m_2 g\sin\theta_2 = 0$$

구속력(장력)은 처음부터 등장하지 않는다. $\square$

---

### 해밀턴 형식

켤레 운동량:
$$p_1 = \frac{\partial L}{\partial\dot\theta_1} = (m_1+m_2)\ell_1^2\dot\theta_1 + m_2\ell_1\ell_2\dot\theta_2\cos(\theta_1-\theta_2)$$
$$p_2 = \frac{\partial L}{\partial\dot\theta_2} = m_2\ell_2^2\dot\theta_2 + m_2\ell_1\ell_2\dot\theta_1\cos(\theta_1-\theta_2)$$

르장드르 변환 $H = p_1\dot\theta_1 + p_2\dot\theta_2 - L$으로 해밀토니안을 얻는다(결과는 $T+V$이나 $p$ 표현). 정준 방정식:
$$\dot\theta_i = \frac{\partial H}{\partial p_i},\qquad \dot p_i = -\frac{\partial H}{\partial\theta_i}$$

4차원 위상공간 $(\theta_1,\theta_2,p_1,p_2)$에서 1계 ODE 4개. $\square$

---

### 언제 무엇을 쓰나

| 상황 | 추천 형식 | 이유 |
|---|---|---|
| 구속 없는 자유 입자 / 충돌 | **뉴턴** | 직접적, 힘이 명확 |
| 구속 운동, 일반화 좌표 유리 | **라그랑주** | 구속력 자동 소거 |
| 대칭·보존량·위상공간 분석 | **해밀턴** | 포아송 괄호, 리우빌 |
| 양자화, 통계역학 | **해밀턴** | 정준 양자화의 직접 경로 |
| 카오스 / 포앵카레 단면 | **해밀턴** | 위상공간이 자연스러운 무대 |

---

## 🧪 실험·관측 증거

- NASA의 다물체 궤도 계산(아폴로 자유귀환 궤적): 라그랑주/해밀턴 기반 수치 적분.
- 입자가속기 빔 광학: 해밀턴 형식의 심플렉틱 전달행렬이 빔 안정성 설계의 핵심.
- 로봇공학(KUKA 팔): 라그랑주 역동역학으로 토크 계산.

---

## 🔬 경계

- **특이 라그랑지안**: $\det\left(\frac{\partial^2 L}{\partial\dot q_i\partial\dot q_j}\right)=0$이면 르장드르 변환 불가. 디랙 제약 이론 필요.
- **비보존력(마찰, 비홀로노믹 구속)**: 라그랑주에 일반화 힘 $Q_i$ 추가 또는 라그랑주 승수법 사용.
- **연속체**: 라그랑지안 밀도 $\mathcal{L}(\phi,\partial_\mu\phi)$로 확장 — 장론의 시작점. → L6.
- **상대론**: 공변 라그랑지안, 4-운동량. 비상대론 뉴턴 형식은 $v\ll c$에서만 유효.

---

## 🧬 횡단 원리

**뇌터 정리**는 세 형식 모두에 걸쳐 있다: 라그랑지안의 연속 대칭 → 보존 전하. 해밀턴 형식에서는 포아송 괄호 $\{F,H\}=0 \Leftrightarrow F$ 보존으로 표현된다. → L0 대칭 원리, → ch4.

**최소작용 원리** $\delta S = 0$은 세 형식의 공통 뿌리다(뉴턴 방정식도 유도 가능). → ch7-05.

---

## 🪜 창발

자유도 수가 커질수록 뉴턴 형식은 관리 불가능해지고, 라그랑주·해밀턴이 **창발적으로 더 강력**해진다. $N \to \infty$ 극한에서 해밀턴 역학은 통계역학(리우빌 방정식, 볼츠만 방정식)으로 창발한다. → L4 통계역학.

---

## 📐 예측·반증

1. 세 형식은 동일한 운동 방정식을 예측해야 한다(검증: 이중진자 수치해가 초기조건에서 일치).
2. 해밀턴 형식에서 $\frac{\partial H}{\partial t}=0 \Rightarrow H=E=$ 상수: 에너지 보존 예측. 비보존력이 있으면 깨진다(반증 가능).
3. 라그랑주 형식의 순환 좌표 $q_k$ (즉 $\frac{\partial L}{\partial q_k}=0$) → $p_k = $ 상수 예측. 대칭 깨뜨리면 반증.

---

## 🤔 다음 질문

- 해밀턴 형식이 위상공간 면적을 보존한다면, 수치 적분도 이 구조를 보존해야 하지 않을까? → 02 심플렉틱 적분기.
- 포아송 괄호 $\{q,p\}=1$은 양자 교환자와 어떻게 연결되는가? → 04 고전 → 양자 다리.

---

```
원리:  δS = 0 은 세 형식을 하나의 뿌리로 묶는다.
       세 형식은 동등하나 각기 다른 구조를 투명하게 드러낸다.

경계:  특이 라그랑지안, 비보존 계, 상대론적 속도에서 각 형식의 적용 범위가 갈린다.

창발:  N→∞ 극한에서 해밀턴 역학 → 통계역학 (리우빌).
```

---

---

```
🧩 Principle — 작용 $\delta S = 0$ 이 뉴턴·라그랑주·해밀턴 세 형식을 하나의 뿌리로 묶는다.
🔬 Boundary  — $\det\!\left(\partial^2 L/\partial\dot{q}_i\partial\dot{q}_j\right)=0$ 인 특이 라그랑지안에서 르장드르 변환이 성립하지 않아 해밀턴 형식이 디랙 제약 분석을 요구한다.
🪜 Emergence — 해밀턴 형식의 포아송 괄호 $\{q,p\}=1$ → L3 정준 양자화 $[\hat{q},\hat{p}]=i\hbar$; $N\to\infty$ 극한에서 → L4 통계역학(리우빌 방정식).
```

---

## 📝 연습문제

**문제 1 (기초)** 단순 진자($\ell$, $m$)를 세 형식으로 각각 유도하고 운동 방정식이 일치함을 보여라.

<details>
<summary>해설 보기</summary>

뉴턴: 접선 방향 힘 $-mg\sin\theta = m\ell\ddot\theta$.
라그랑주: $L = \frac{1}{2}m\ell^2\dot\theta^2 + mg\ell\cos\theta$, EL 방정식 → 동일.
해밀턴: $p=m\ell^2\dot\theta$, $H=\frac{p^2}{2m\ell^2}-mg\ell\cos\theta$, 정준 방정식 → 동일.

세 형식 모두 $\ddot\theta = -\frac{g}{\ell}\sin\theta$를 준다.
</details>

---

**문제 2 (심화)** 구면진자(3D, 구속 $r=\ell$)를 라그랑주 형식으로 풀어라. $\phi$ 방향 각운동량이 보존됨을 보이고, 순환 좌표임을 확인하라.

<details>
<summary>해설 보기</summary>

일반화 좌표 $(\theta, \phi)$. $T = \frac{1}{2}m\ell^2(\dot\theta^2 + \sin^2\theta\,\dot\phi^2)$, $V = -mg\ell\cos\theta$.
$\frac{\partial L}{\partial\phi} = 0$ → $p_\phi = m\ell^2\sin^2\theta\,\dot\phi = $ 상수. $\phi$는 순환 좌표.
$\theta$ EL 방정식: $m\ell^2\ddot\theta = m\ell^2\sin\theta\cos\theta\,\dot\phi^2 - mg\ell\sin\theta$.
</details>

---

**문제 3 (논문 비평)** 어떤 논문이 "비홀로노믹 구속 계에 라그랑주 방정식을 그대로 적용했다"고 주장한다. 이 접근의 문제점을 비판하라.

<details>
<summary>해설 보기</summary>

비홀로노믹 구속(속도 의존, 적분 불가)은 단순 라그랑주 승수법으로는 올바르게 처리되지 않는다. 올바른 접근은 달렘베르 원리에 기반한 방정식이나 뇌터–압쇼프 (Appell–Gibbs) 방정식, 혹은 구속에 맞게 수정된 변분 원리를 써야 한다. 단순 EL 방정식 적용은 잘못된 운동 방정식을 줄 수 있다.
</details>

---

## 🧮 수치 실험

### 실험 1 — 세 형식의 이중진자 수치해 비교

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 파라미터
m1, m2, l1, l2, g = 1.0, 1.0, 1.0, 1.0, 9.8

def lagrange_rhs(t, y):
    """라그랑주 형식 이중진자 ODE (θ1, θ2, dθ1, dθ2)"""
    th1, th2, w1, w2 = y
    dth = th1 - th2
    c, s = np.cos(dth), np.sin(dth)

    M = np.array([
        [(m1+m2)*l1,    m2*l2*c],
        [m2*l1*c,       m2*l2  ]
    ])
    rhs = np.array([
        -m2*l2*w2**2*s - (m1+m2)*g*np.sin(th1),
         m2*l1*w1**2*s - m2*g*np.sin(th2)
    ])
    sol = np.linalg.solve(M, rhs)
    return [w1, w2, sol[0], sol[1]]

# 초기 조건
y0 = [np.pi/4, np.pi/3, 0.0, 0.0]
t_span = (0, 20)
t_eval = np.linspace(*t_span, 5000)

sol = solve_ivp(lagrange_rhs, t_span, y0, t_eval=t_eval, rtol=1e-10, atol=1e-12)
th1, th2 = sol.y[0], sol.y[1]

# 에너지 계산 (검증)
w1, w2 = sol.y[2], sol.y[3]
T = 0.5*m1*(l1*w1)**2 + 0.5*m2*(
    (l1*w1)**2 + (l2*w2)**2 + 2*l1*l2*w1*w2*np.cos(th1-th2))
V = -(m1+m2)*g*l1*np.cos(th1) - m2*g*l2*np.cos(th2)
E = T + V

fig, axes = plt.subplots(2, 1, figsize=(10, 8))
axes[0].plot(sol.t, np.degrees(th1), label=r'$\theta_1$')
axes[0].plot(sol.t, np.degrees(th2), label=r'$\theta_2$', ls='--')
axes[0].set_ylabel('각도 (도)')
axes[0].legend(); axes[0].set_title('이중진자 — 라그랑주 형식')

axes[1].plot(sol.t, E - E[0], color='red')
axes[1].set_ylabel('에너지 편차 (J)')
axes[1].set_xlabel('시간 (s)')
axes[1].set_title('에너지 보존 검증')
plt.tight_layout()
plt.savefig('double_pendulum_compare.png', dpi=150)
plt.show()
print(f"에너지 최대 편차: {np.max(np.abs(E - E[0])):.2e} J")
```

---

<div align="center">

[◀ 이전: 비선형 진동](../ch6-integrability/05-nonlinear-oscillations.md) · [🏠 README](../README.md) · [다음: 심플렉틱 적분기 ▶](./02-symplectic-integrators.md)

</div>
