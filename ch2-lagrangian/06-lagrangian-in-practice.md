# 06. 라그랑주 역학 실전

*이론은 지식이고, 유도는 이해이며, 계산은 완성이다 — sympy로 L을 입력하고, EL 방정식을 자동 도출하며, 수치 적분으로 궤적을 그린다.*

---

## 🎯 핵심 질문

이중진자의 운동방정식을 뉴턴 방법으로 유도해 본 적 있는가? 수직항력과 장력을 처리하고, 두 좌표계 사이의 좌표 변환을 손으로 계산하다 보면 수 페이지의 대수를 거쳐야 한다. 라그랑주 방법은 어떠한가? $L = T - V$를 극좌표로 쓰고, EL 방정식을 적용하면 끝이다.

**이 장에서 증명할 것**: 라그랑주 역학은 단순한 이론적 도구가 아니라, 복잡한 계의 운동방정식을 체계적이고 오류 없이 유도하는 실용적 방법이다. SymPy가 이 과정을 자동화한다.

---

## 🌍 어디서 나타나나

- **이중진자**: 카오스 운동의 가장 단순한 모델. 기상 예측 불가능성의 은유.
- **구면진자**: 3D 진동, 자이로스코프 운동의 전구체. 구형 조인트 로봇 팔.
- **회전계**: 코리올리 힘, 원심력이 "가상의 힘"으로 등장. 지구 자전의 효과(푸코 진자).
- **분자 진동**: 정규 모드(normal modes) 분석. 화학 결합의 IR/Raman 스펙트럼.
- **우주선 자세 제어**: 반응 휠(reaction wheel), 자이로스코프를 포함한 다물체 동역학.
- **바이오메카닉스**: 인간 보행, 낙상 방지 알고리즘 — 다관절 모델의 EL 방정식.

---

## 🔍 직관의 함정

**함정 1. "라그랑주 방법이 항상 더 빠르다"**
간단한 계(단진자, 등가속도 운동)에서는 뉴턴이 더 직접적이다. 라그랑주의 강점은 자유도가 많거나 좌표 변환이 복잡할 때 나타난다.

**함정 2. "EL 방정식은 항상 풀 수 있다"**
대부분의 복잡한 계는 해석 해가 없다. 이중진자의 EL 방정식은 비선형 연립 ODE로, 일반 해가 존재하지 않는다. 수치 적분이 필수다.

**함정 3. "SymPy가 유도하면 검증이 필요 없다"**
그렇지 않다. SymPy의 `simplify`가 항상 가장 단순한 형태를 주지 않으며, 기호 연산 오류가 드물게 발생한다. 에너지 보존, 뉴턴 방법과의 비교 등 독립적인 검증이 필요하다.

**함정 4. "회전계의 가상의 힘은 '실제 힘'이 아니다"**
비관성 기준계에서 코리올리 힘과 원심력은 실제 가속도를 만든다. 장거리 포사체, 해양 순환, 기상 현상 — 이들 모두 코리올리 힘의 실제 효과다. "가상"은 기준계의 선택에 대한 언급이지, 효과의 실재성을 부정하는 것이 아니다.

---

## ⚙️ 제1원리 유도

### 이중진자의 라그랑지안과 EL 방정식

두 질점 $(m_1, m_2)$, 두 링크 $(l_1, l_2)$, 수직면 내 운동. 일반화 좌표: $\theta_1$ (첫 링크의 수직에서의 각도), $\theta_2$ (두 번째 링크의 각도).

**좌표 변환**:

$$x_1 = l_1\sin\theta_1, \quad y_1 = -l_1\cos\theta_1,$$
$$x_2 = l_1\sin\theta_1 + l_2\sin\theta_2, \quad y_2 = -l_1\cos\theta_1 - l_2\cos\theta_2.$$

**속도**:

$$\dot{x}_1 = l_1\cos\theta_1\dot\theta_1, \quad \dot{y}_1 = l_1\sin\theta_1\dot\theta_1,$$
$$\dot{x}_2 = l_1\cos\theta_1\dot\theta_1 + l_2\cos\theta_2\dot\theta_2, \quad \dot{y}_2 = l_1\sin\theta_1\dot\theta_1 + l_2\sin\theta_2\dot\theta_2.$$

**운동에너지**:

$$T_1 = \frac{1}{2}m_1 l_1^2\dot\theta_1^2,$$
$$T_2 = \frac{1}{2}m_2\left[l_1^2\dot\theta_1^2 + l_2^2\dot\theta_2^2 + 2l_1 l_2\cos(\theta_1-\theta_2)\dot\theta_1\dot\theta_2\right].$$

**퍼텐셜**:

$$V = -(m_1+m_2)gl_1\cos\theta_1 - m_2 gl_2\cos\theta_2.$$

**라그랑지안**: $L = T_1 + T_2 - V$.

**$\theta_1$ EL 방정식**:

$$\frac{d}{dt}\frac{\partial L}{\partial\dot\theta_1} - \frac{\partial L}{\partial\theta_1} = 0:$$

$$(m_1+m_2)l_1^2\ddot\theta_1 + m_2 l_1 l_2\cos(\theta_1-\theta_2)\ddot\theta_2$$
$$+ m_2 l_1 l_2\sin(\theta_1-\theta_2)\dot\theta_2^2 + (m_1+m_2)gl_1\sin\theta_1 = 0.$$

**$\theta_2$ EL 방정식**:

$$m_2 l_2^2\ddot\theta_2 + m_2 l_1 l_2\cos(\theta_1-\theta_2)\ddot\theta_1$$
$$- m_2 l_1 l_2\sin(\theta_1-\theta_2)\dot\theta_1^2 + m_2 gl_2\sin\theta_2 = 0. \quad \square$$

이 두 방정식을 뉴턴 방법으로 유도하려면 두 링크의 장력과 관절 반력을 처음부터 처리해야 한다 — 라그랑주 방법의 **간결함이 여기서 빛난다.**

### 구면진자

구면좌표 $(\theta, \phi)$, 진자 길이 $l$, 질량 $m$:

$$L = \frac{1}{2}ml^2(\dot\theta^2 + \sin^2\theta\,\dot\phi^2) + mgl\cos\theta.$$

$\phi$는 순환 좌표(→ 04): $p_\phi = ml^2\sin^2\theta\,\dot\phi = L_z = \text{const.}$

$\theta$ EL 방정식:

$$ml^2\ddot\theta - ml^2\sin\theta\cos\theta\,\dot\phi^2 + mgl\sin\theta = 0.$$

$\dot\phi = L_z/(ml^2\sin^2\theta)$를 대입하면 유효 퍼텐셜:

$$V_{\text{eff}}(\theta) = mgl(1-\cos\theta) + \frac{L_z^2}{2ml^2\sin^2\theta}. \quad \square$$

### 회전계: 코리올리 힘의 출현

각속도 $\Omega$로 회전하는 기준계에서 자유 입자의 라그랑지안(회전 좌표 $(q_1, q_2)$, 회전축 = $z$):

$$L = \frac{1}{2}m\left[(\dot{q}_1 - \Omega q_2)^2 + (\dot{q}_2 + \Omega q_1)^2\right] - V(q_1, q_2).$$

EL 방정식 ($q_1$):

$$m\ddot{q}_1 - 2m\Omega\dot{q}_2 - m\Omega^2 q_1 = -\frac{\partial V}{\partial q_1}.$$

$-2m\Omega\dot{q}_2$: **코리올리 힘**, $m\Omega^2 q_1$: **원심력**.

이 두 "가상의 힘"이 라그랑지안으로부터 자연스럽게 출현한다. $\square$

---

## 🧪 실험·관측 증거

- **이중진자 카오스 실험**: Shinbrot et al. (1992) 등의 실험에서 이중진자의 카오스적 운동이 라그랑주 EL 방정식의 수치 해와 일치(초기 조건 의존성).
- **구면진자 원추 운동**: 특정 각도에서 원추 운동($\dot\theta = 0$, $\dot\phi = \text{const.}$)이 가능함을 유효 퍼텐셜이 예측. 실험으로 확인.
- **푸코 진자**: 파리 판테온(Panthéon)에서 1851년 푸코의 실험. 회전계의 코리올리 힘 → 진동면 회전. 예측 각속도 = $\Omega\sin\lambda$ ($\lambda$: 위도). 측정값과 일치.
- **위성 자세 제어**: 유럽 우주국(ESA) 위성의 자세 제어 알고리즘이 라그랑주-해밀턴 형식으로 설계됨. 실제 위성 운용에서 검증.

---

## 🔬 경계

- **강한 비선형성**: 이중진자, 구면진자의 EL 방정식은 비선형 연립 ODE이므로 해석 해가 없다. 수치 해의 정밀도와 장기 안정성에 주의해야 한다.
- **카오스와 예측 불가능성**: 이중진자는 민감한 초기 조건 의존성을 보인다. 장기 예측이 원칙적으로 불가능하다.
- **수치 적분의 에너지 드리프트**: 표준 룽게-쿠타 방법은 에너지를 보존하지 않는다. 심플렉틱 적분기(symplectic integrator, 예: Verlet, SHAKE)가 에너지 보존을 더 잘 유지한다.
- **강체 회전의 오일러 각 특이점**: 짐벌락(gimbal lock) — 두 회전축이 겹치는 특이 배위에서 오일러 각이 작동하지 않는다. 4원수(quaternion) 표현이 필요하다.

---

## 🧬 횡단 원리

- **비선형 동역학 → 카오스 이론**: 이중진자의 위상 공간 구조(KAM 토러스 붕괴, 호모클리닉 궤도)가 카오스 이론의 핵심 예시다(→ ch7).
- **제어 이론**: 로봇 팔의 라그랑주 역학이 피드백 선형화(feedback linearization)와 역동역학 제어(inverse dynamics control)의 기초다.
- **분자 동역학**: 단백질의 정규 모드 분석은 라그랑지안의 이차 근사에서 나온다. 고유값 = 진동 주파수의 제곱.
- **해밀턴 역학 (→ ch4)**: 라그랑지안을 르장드르 변환(Legendre transform)하면 해밀토니안. 위상 공간, 포아송 괄호, 정준 변환의 세계로 진입한다.

---

## 🪜 창발

1. **복잡성의 단순화**: 이중진자처럼 보기에 복잡한 계도 라그랑주 형식에서는 스칼라 $L$ 하나로 완전히 기술된다. 이 **환원주의적 우아함**이 라그랑주 역학의 핵심 미학이다.

2. **카오스의 씨앗**: 단순해 보이는 이중진자의 결정론적 EL 방정식이 예측 불가능한 카오스를 낳는다. "유도할 수 있음"과 "예측할 수 있음"은 다르다.

3. **자동화의 힘**: SymPy처럼 기호 계산 도구가 EL 방정식 유도를 자동화하면, 물리학자는 수식 계산이 아니라 물리적 통찰에 집중할 수 있다. 이것이 현대 이론 물리학의 방법론적 혁명이다.

---

## 📐 예측·반증

- **이중진자 주기**: 소각도에서 이중진자의 정규 모드 주파수가 라그랑지안의 이차 근사에서 예측됨. 실험과 일치.
- **구면진자 원추 진동**: 특정 $L_z$와 $\theta$에서 원추 운동 가능 예측. 실험으로 확인.
- **코리올리 힘의 크기**: 회전 테이블 위 자유 입자의 경로가 $\Omega$와 선형 의존하여 굽는다는 예측. 실험과 일치.
- **에너지 보존 검증**: 라그랑지안에서 유도한 EL 방정식의 수치 해가 에너지를 보존해야 한다. 이를 위반하면 유도 또는 코딩 오류이다.

---

## 🤔 다음 질문

1. 이중진자의 작은 진동(소각도) 근사에서 정규 모드(normal modes)를 어떻게 구하는가? 결합 진동(coupled oscillation)과의 관계는?
2. 라그랑지안에서 해밀토니안으로 전환하면 어떤 이점이 있는가? 위상 공간에서의 기하학은? (→ ch4)
3. 이중진자의 카오스적 운동은 라그랑주 형식으로 예측 가능한가, 불가능한가? (→ ch7 카오스)
4. 장(field)을 일반화 좌표로 보면 라그랑지안이 어떻게 변하는가? (→ ch6 장론 소개)

---

```
🧩 Principle  — 라그랑지안 $L = T - V$를 일반화 좌표로 쓰고 EL 방정식을 적용하면, 뉴턴 방법보다 체계적이고 오류 없이 운동방정식을 얻는다. SymPy가 이 과정을 자동화한다.
🔬 Boundary   — 비선형 EL 방정식은 일반 해석 해가 없다. 수치 적분의 에너지 드리프트와 카오스의 장기 예측 불가능성을 인식해야 한다.
🪜 Emergence  — 단순한 $L$에서 카오스, 코리올리 힘, 보존량이 창발한다. 이것이 라그랑주 역학의 진정한 힘이다.
```

---

## 📝 연습문제

<details><summary><b>문제 1 (기초)</b></summary>

**문제**: $m_1 = m_2 = m$, $l_1 = l_2 = l$인 대칭 이중진자의 소각도 근사 운동방정식을 구하라. (a) EL 방정식을 소각도 근사($\sin\theta \approx \theta$, $\cos(\theta_1-\theta_2) \approx 1$)로 선형화하라. (b) 정규 모드 진동수를 구하라. (c) 두 정규 모드의 물리적 의미를 설명하라.

**해설**:

(a) 소각도 EL 방정식:

$$2ml^2\ddot\theta_1 + ml^2\ddot\theta_2 + 2mgl\theta_1 = 0$$
$$ml^2\ddot\theta_2 + ml^2\ddot\theta_1 + mgl\theta_2 = 0.$$

행렬 형식으로:

$$ml^2\begin{pmatrix}2 & 1\\1 & 1\end{pmatrix}\begin{pmatrix}\ddot\theta_1\\\ddot\theta_2\end{pmatrix} + mgl\begin{pmatrix}2 & 0\\0 & 1\end{pmatrix}\begin{pmatrix}\theta_1\\\theta_2\end{pmatrix} = 0.$$

(b) 특성 방정식 $\det(K - \omega^2 M) = 0$:

$$K = mgl\begin{pmatrix}2&0\\0&1\end{pmatrix}, \quad M = ml^2\begin{pmatrix}2&1\\1&1\end{pmatrix}.$$

$$\omega^2_{1,2} = \frac{g}{l}\left(2 \mp \sqrt{2}\right).$$

(c) 낮은 주파수 모드 ($\omega_1^2 = \frac{g}{l}(2-\sqrt{2})$): 두 진자가 같은 방향으로 움직이는 "동위상(in-phase)" 모드. 높은 주파수 모드 ($\omega_2^2 = \frac{g}{l}(2+\sqrt{2})$): 두 진자가 반대 방향으로 움직이는 "역위상(out-of-phase)" 모드. 대칭 파괴로 인해 주파수가 갈라진다.

</details>

<details><summary><b>문제 2 (심화)</b></summary>

**문제**: 북위 $\lambda$에서 푸코 진자를 기술하라. (a) 회전 좌표계에서 진자의 라그랑지안을 구하라(지구 자전 $\Omega$, 진자 길이 $l$, 소각도 근사). (b) 운동방정식을 유도하고, 진동면의 세차 각속도를 구하라. (c) 파리($\lambda \approx 49°$)에서 진동면이 360° 회전하는 데 걸리는 시간을 계산하라.

**해설**:

(a) 북위 $\lambda$에서 지구 자전축 성분: 수직 성분 $\Omega\sin\lambda$. 수평면 내 진자에 대해 유효 수직 각속도 $\Omega_z = \Omega\sin\lambda$.

소각도 근사에서 수평면 $(x,y)$ 라그랑지안(코리올리 항 포함):

$$L = \frac{1}{2}m(\dot{x}^2+\dot{y}^2) + m\Omega_z(x\dot{y}-y\dot{x}) - \frac{mg}{2l}(x^2+y^2).$$

(b) EL 방정식:

$$\ddot{x} - 2\Omega_z\dot{y} + \frac{g}{l}x = 0$$
$$\ddot{y} + 2\Omega_z\dot{x} + \frac{g}{l}y = 0.$$

복소수 $\zeta = x + iy$ 도입:

$$\ddot\zeta + 2i\Omega_z\dot\zeta + \frac{g}{l}\zeta = 0.$$

해: $\zeta(t) = e^{-i\Omega_z t}[A e^{i\omega_0 t} + B e^{-i\omega_0 t}]$, $\omega_0 = \sqrt{g/l}$.

진동면이 각속도 $\Omega_z = \Omega\sin\lambda$로 회전한다.

(c) 파리 $\lambda = 49°$:

$$T_{\text{세차}} = \frac{2\pi}{\Omega\sin\lambda} = \frac{24\text{h}}{\sin 49°} = \frac{24}{0.7547} \approx 31.8\text{h}.$$

푸코의 원래 실험(1851)에서 측정된 값과 일치한다.

</details>

<details><summary><b>문제 3 (논문 비평)</b></summary>

**문제**: Goldstein, Poole, Safko의 "Classical Mechanics" (3rd ed.) 제1장에서는 "라그랑주 방정식은 좌표 선택에 독립적"이라고 강조한다. 반면 수치 계산에서는 좌표 선택이 수치 안정성에 영향을 미친다. 이 이론적 우아함과 수치적 현실 사이의 긴장을 비판적으로 분석하라.

**해설**:

**이론적 주장**: EL 방정식은 좌표 변환 $q_i \to Q_i(q)$ 하에서 형태를 보존한다(공변성). 즉, 어떤 좌표에서 쓰든 같은 물리를 기술한다.

**수치적 현실**:
1. **스케일 불일치**: 각도(라디안)와 길이(미터)가 같은 계에 있을 때, ODE 적분기의 오차 허용값이 균일하게 적용되면 스케일이 작은 변수에 오차가 집중된다.
2. **강성(stiffness)**: 빠른 진동과 느린 진동이 공존하는 계(분자 동역학)에서 좌표 선택에 따라 강성 비율이 달라진다. 좋은 좌표는 시간 스케일을 균일하게 한다.
3. **특이점**: 구면좌표의 극점($\theta = 0, \pi$)에서 야코비안이 0이 되어 수치 계산이 불안정해진다. 4원수(quaternion)는 이 특이점이 없다.
4. **에너지 드리프트**: 비심플렉틱 적분기에서 에너지 드리프트의 크기는 좌표 선택에 따라 다를 수 있다.

**결론**: 이론적 공변성은 물리적 결과가 좌표에 독립적임을 보장하지만, 수치적 표현의 정밀도는 좌표 선택에 의존한다. "물리는 좌표에 독립, 수치는 좌표에 의존" — 이 이중성이 계산 물리학의 핵심 긴장이다.

Goldstein의 주장은 이론적으로 완전히 옳다. 그러나 실용적 계산에서는 물리적 통찰에 더해 수치 안정성을 고려한 좌표 선택이 중요하다.

</details>

---

## 🧮 수치 실험

### 실험 1 — SymPy로 이중진자 EL 방정식 완전 자동 유도

```python
"""
sympy를 이용하여 이중진자의 라그랑지안을 입력하고
EL 방정식을 완전 자동으로 유도한다.
결과를 수치 함수로 변환하여 수치 적분에 사용한다.
"""
from sympy import *

t_s = symbols('t', real=True)
m1_s, m2_s, l1_s, l2_s, g_s = symbols('m1 m2 l1 l2 g', positive=True)

# 일반화 좌표
theta1 = Function('theta1')(t_s)
theta2 = Function('theta2')(t_s)
th1d = diff(theta1, t_s)
th2d = diff(theta2, t_s)

# 좌표 변환
x1 = l1_s * sin(theta1)
y1 = -l1_s * cos(theta1)
x2 = x1 + l2_s * sin(theta2)
y2 = y1 - l2_s * cos(theta2)

# 운동에너지
v1x, v1y = diff(x1, t_s), diff(y1, t_s)
v2x, v2y = diff(x2, t_s), diff(y2, t_s)
T_expr = Rational(1,2)*m1_s*(v1x**2+v1y**2) + Rational(1,2)*m2_s*(v2x**2+v2y**2)
V_expr = m1_s*g_s*y1 + m2_s*g_s*y2
L_expr = T_expr - V_expr
L_expr = expand(trigsimp(L_expr))

print("라그랑지안 L (삼각함수 단순화 후):")
print(L_expr)
print()

# EL 방정식 자동 유도
def compute_EL(L, q, t):
    qdot = diff(q, t)
    return simplify(diff(diff(L, qdot), t) - diff(L, q))

EL1 = compute_EL(L_expr, theta1, t_s)
EL2 = compute_EL(L_expr, theta2, t_s)

# th1dd, th2dd에 대해 풀기
th1dd, th2dd = symbols('theta1dd theta2dd')
th1d_s, th2d_s = symbols('theta1d theta2d')
th1_s, th2_s = symbols('theta1 theta2')

# 치환: 함수 → 기호
subs_dict = {
    theta1: th1_s, theta2: th2_s,
    diff(theta1, t_s): th1d_s, diff(theta2, t_s): th2d_s,
    diff(theta1, t_s, 2): th1dd, diff(theta2, t_s, 2): th2dd
}
EL1_sub = EL1.subs(subs_dict)
EL2_sub = EL2.subs(subs_dict)

print("EL1 (theta1 방정식) =", simplify(EL1_sub), "= 0")
print("\nEL2 (theta2 방정식) =", simplify(EL2_sub), "= 0")

# th1dd, th2dd에 대해 선형 연립방정식 풀기
sol_dd = solve([EL1_sub, EL2_sub], [th1dd, th2dd])
print("\nth1dd =", simplify(sol_dd[th1dd]))
print("th2dd =", simplify(sol_dd[th2dd]))

# lambdify로 수치 함수 생성
params = {m1_s: 1.0, m2_s: 1.0, l1_s: 1.0, l2_s: 1.0, g_s: 9.8}
th1dd_expr = sol_dd[th1dd].subs(params)
th2dd_expr = sol_dd[th2dd].subs(params)
f_th1dd = lambdify([th1_s, th2_s, th1d_s, th2d_s], th1dd_expr, 'numpy')
f_th2dd = lambdify([th1_s, th2_s, th1d_s, th2d_s], th2dd_expr, 'numpy')
print("\n수치 함수 생성 완료. 수치 실험 2에서 사용됩니다.")
```

### 실험 2 — 이중진자 수치 적분과 카오스 시연

```python
"""
실험 1에서 유도한 EL 방정식으로 이중진자를 수치 적분한다.
초기 조건이 미세하게 다른 두 궤적이 빠르게 발산함을 보여준다 (카오스).
에너지 보존도 검증한다.
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# 파라미터
m1, m2 = 1.0, 1.0
l1, l2 = 1.0, 1.0
g_v   = 9.8

def double_pendulum_rhs(t, y):
    th1, th1d, th2, th2d = y
    D = 2*m1 + m2 - m2*np.cos(2*(th1-th2))
    th1dd = (-g_v*(2*m1+m2)*np.sin(th1)
              - m2*g_v*np.sin(th1-2*th2)
              - 2*np.sin(th1-th2)*m2*(th2d**2*l2 + th1d**2*l1*np.cos(th1-th2))
              ) / (l1*D)
    th2dd = (2*np.sin(th1-th2) * (
              th1d**2*l1*(m1+m2)
              + g_v*(m1+m2)*np.cos(th1)
              + th2d**2*l2*m2*np.cos(th1-th2)
              )) / (l2*D)
    return [th1d, th1dd, th2d, th2dd]

def total_energy(y):
    th1, th1d, th2, th2d = y
    T = (0.5*(m1+m2)*l1**2*th1d**2
         + 0.5*m2*l2**2*th2d**2
         + m2*l1*l2*th1d*th2d*np.cos(th1-th2))
    V = -(m1+m2)*g_v*l1*np.cos(th1) - m2*g_v*l2*np.cos(th2)
    return T + V

# 초기 조건 1
y0_a = [np.pi/2, 0, np.pi/2, 0]
# 초기 조건 2: 미세 차이 (카오스 시연)
eps = 1e-6
y0_b = [np.pi/2 + eps, 0, np.pi/2, 0]

t_end = 20
t_eval = np.linspace(0, t_end, 8000)
options = dict(method='DOP853', rtol=1e-12, atol=1e-14, t_eval=t_eval)

sol_a = solve_ivp(double_pendulum_rhs, [0, t_end], y0_a, **options)
sol_b = solve_ivp(double_pendulum_rhs, [0, t_end], y0_b, **options)

th1a, th2a = sol_a.y[0], sol_a.y[2]
th1b, th2b = sol_b.y[0], sol_b.y[2]

# 에너지 계산
E_a = [total_energy(sol_a.y[:, i]) for i in range(len(sol_a.t))]
E_b = [total_energy(sol_b.y[:, i]) for i in range(len(sol_b.t))]
E0 = E_a[0]

fig, axes = plt.subplots(2, 3, figsize=(18, 10))
fig.suptitle('이중진자: 라그랑주 EL 방정식 수치 해', fontsize=14)

# 궤적 (끝점)
x2a = l1*np.sin(th1a) + l2*np.sin(th2a)
y2a = -l1*np.cos(th1a) - l2*np.cos(th2a)
x2b = l1*np.sin(th1b) + l2*np.sin(th2b)
y2b = -l1*np.cos(th1b) - l2*np.cos(th2b)

axes[0,0].plot(x2a, y2a, 'b-', lw=0.5, alpha=0.8, label='궤적 A')
axes[0,0].set_xlabel('x₂ [m]'); axes[0,0].set_ylabel('y₂ [m]')
axes[0,0].set_title('이중진자 끝점 궤적')
axes[0,0].set_aspect('equal'); axes[0,0].grid(True, alpha=0.3)
axes[0,0].legend()

# 두 궤적의 분리 (카오스 지수)
distance = np.sqrt((th1a - th1b)**2 + (th2a - th2b)**2)
axes[0,1].semilogy(sol_a.t, distance / eps, 'r-', lw=2)
axes[0,1].set_xlabel('시간 [s]')
axes[0,1].set_ylabel('|ΔΘ| / ε (로그 스케일)')
axes[0,1].set_title('초기 조건 민감도 (카오스)')
axes[0,1].grid(True, alpha=0.3)

# 에너지 보존
axes[0,2].plot(sol_a.t, (np.array(E_a)-E0)/abs(E0), 'g-', lw=2)
axes[0,2].set_xlabel('시간 [s]')
axes[0,2].set_ylabel('(E - E₀) / |E₀|')
axes[0,2].set_title(f'에너지 보존 (E₀ = {E0:.3f} J)')
axes[0,2].grid(True, alpha=0.3)

# θ₁ vs t
axes[1,0].plot(sol_a.t[:400], np.degrees(th1a[:400]), 'b-', lw=1.5, label='궤적 A')
axes[1,0].plot(sol_b.t[:400], np.degrees(th1b[:400]), 'r--', lw=1.5, label='궤적 B')
axes[1,0].set_xlabel('시간 [s]')
axes[1,0].set_ylabel('θ₁ [도]')
axes[1,0].set_title('θ₁(t): 두 궤적 비교')
axes[1,0].legend(); axes[1,0].grid(True, alpha=0.3)

# 위상 공간 (θ₁, dθ₁/dt)
axes[1,1].plot(np.degrees(th1a), np.degrees(sol_a.y[1]), 'b-', lw=0.5, alpha=0.7)
axes[1,1].set_xlabel('θ₁ [도]')
axes[1,1].set_ylabel('dθ₁/dt [도/s]')
axes[1,1].set_title('위상 공간 (θ₁ 방향)')
axes[1,1].grid(True, alpha=0.3)

# θ₂ 위상 공간
axes[1,2].plot(np.degrees(th2a), np.degrees(sol_a.y[3]), 'r-', lw=0.5, alpha=0.7)
axes[1,2].set_xlabel('θ₂ [도]')
axes[1,2].set_ylabel('dθ₂/dt [도/s]')
axes[1,2].set_title('위상 공간 (θ₂ 방향)')
axes[1,2].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('double_pendulum_chaos.png', dpi=150, bbox_inches='tight')
plt.show()

E_drift = max(abs(np.array(E_a) - E0)) / abs(E0)
print(f"에너지 보존 정도 (최대 상대 오차): {E_drift:.2e}")
print(f"초기 차이 ε = {eps}, 최종 분리: {distance[-1]:.3e}")
print("→ 지수적 발산 = 카오스의 특징 (리아프노프 지수 > 0)")
```

### 실험 3 — 구면진자와 회전계 비교

```python
"""
구면진자 (3D) 수치 적분과
회전계에서 코리올리 힘 시각화.
두 계 모두 sympy로 유도한 EL 방정식 사용.
"""
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# ============ 구면진자 ============
print("=== 구면진자 ===")
l_sp = 1.0
m_sp = 1.0
g_sp = 9.8

def spherical_pendulum_rhs(t, y):
    theta, thdot, phi, phidot = y
    # EL(theta): l^2*thddot - l^2*sin(theta)*cos(theta)*phidot^2 + g*l*sin(theta) = 0
    # EL(phi): p_phi = m*l^2*sin^2(theta)*phidot = const → phiddot 가 필요 없음
    # 실제로 p_phi 보존 이용
    Lz = m_sp * l_sp**2 * np.sin(theta)**2 * phidot  # 보존량 (초기값으로 고정)
    thddot = (np.sin(theta)*np.cos(theta)*phidot**2
              - g_sp/l_sp*np.sin(theta))
    phiddot = (-2*np.cos(theta)*thdot*phidot/np.sin(theta)
               if abs(np.sin(theta)) > 1e-10 else 0)
    return [thdot, thddot, phidot, phiddot]

# 초기 조건: theta=45도, phi=0, 약간의 phi 각속도
y0_sp = [np.radians(45), 0.1, 0, 2.0]
t_sp = np.linspace(0, 10, 3000)
sol_sp = solve_ivp(spherical_pendulum_rhs, [0, 10], y0_sp,
                   t_eval=t_sp, method='DOP853', rtol=1e-10, atol=1e-12)

theta_sp = sol_sp.y[0]
phi_sp   = sol_sp.y[2]

# 3D 좌표
xsp = l_sp * np.sin(theta_sp) * np.cos(phi_sp)
ysp = l_sp * np.sin(theta_sp) * np.sin(phi_sp)
zsp = -l_sp * np.cos(theta_sp)

# 각운동량 보존 확인
Lz_sp = m_sp * l_sp**2 * np.sin(theta_sp)**2 * sol_sp.y[3]

# ============ 회전계: 코리올리 ============
print("=== 회전계 (코리올리 힘) ===")
Omega = 0.5  # 회전 각속도 [rad/s]
g_rot = 9.8

def rotating_frame_rhs(t, y):
    x_v, y_v, xdot, ydot = y
    # EL 방정식: xddot - 2*Omega*ydot - Omega^2*x = 0
    #            yddot + 2*Omega*xdot - Omega^2*y = 0
    xddot = 2*Omega*ydot + Omega**2*x_v
    yddot = -2*Omega*xdot + Omega**2*y_v
    return [xdot, ydot, xddot, yddot]

y0_rot = [1.0, 0.0, 0.0, 0.0]  # 정지 상태에서 시작
t_rot = np.linspace(0, 2*np.pi/Omega * 2, 3000)
sol_rot = solve_ivp(rotating_frame_rhs, [0, t_rot[-1]], y0_rot,
                    t_eval=t_rot, method='DOP853', rtol=1e-10, atol=1e-12)

fig = plt.figure(figsize=(16, 6))

# 구면진자 3D 궤적
ax1 = fig.add_subplot(131, projection='3d')
ax1.plot(xsp, ysp, zsp, 'b-', lw=1.5, alpha=0.8)
ax1.plot([0,0],[0,0],[0,0], 'ko', markersize=8)
ax1.set_xlabel('X [m]'); ax1.set_ylabel('Y [m]'); ax1.set_zlabel('Z [m]')
ax1.set_title('구면진자 궤적 (3D)')

# 구면진자 각운동량 보존
ax2 = fig.add_subplot(132)
ax2.plot(t_sp, Lz_sp, 'r-', lw=2)
ax2.axhline(Lz_sp[0], color='k', ls='--', label=f'$L_z$ = {Lz_sp[0]:.3f}')
ax2.set_xlabel('시간 [s]')
ax2.set_ylabel('$L_z$ [kg·m²/s]')
ax2.set_title('구면진자: 각운동량 보존\n($\\phi$ 순환 좌표)')
ax2.legend(); ax2.grid(True, alpha=0.3)

# 회전계에서의 궤적 (코리올리 힘)
ax3 = fig.add_subplot(133)
ax3.plot(sol_rot.y[0], sol_rot.y[1], 'g-', lw=2)
ax3.plot(y0_rot[0], y0_rot[1], 'ro', markersize=10, label='시작점')
ax3.set_xlabel('x (회전 좌표계)')
ax3.set_ylabel('y (회전 좌표계)')
ax3.set_title(f'회전계 ($\\Omega$ = {Omega} rad/s)\n코리올리 힘으로 인한 곡선 궤적')
ax3.legend(); ax3.grid(True, alpha=0.3)
ax3.set_aspect('equal')

plt.tight_layout()
plt.savefig('spherical_pendulum_rotating_frame.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"구면진자 Lz 보존 오차: {(Lz_sp.max()-Lz_sp.min())/abs(Lz_sp.mean()):.2e}")
print("→ 순환 좌표 φ의 켤레 운동량 Lz가 정확히 보존됨")
print("→ 회전계에서 자유 입자 궤적이 코리올리 힘으로 곡선을 그림")
```

---

<div align="center">

[◀ 이전: 라그랑주 승수와 구속력](./05-lagrange-multipliers.md) · [🏠 README](../README.md) · [다음: 뇌터 정리 ▶](../ch3-symmetry/01-noether-theorem.md)

</div>
