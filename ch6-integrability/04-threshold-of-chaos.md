# 04. 카오스의 문턱

*결정론적 비예측성 — 푸앵카레 단면, 랴푸노프 지수, 그리고 규칙에서 혼돈으로의 전이*

## 🎯 핵심 질문

같은 초기 조건에서 출발한 두 궤도가 지수적으로 빠르게 분리된다면, 그 계는 결정론적임에도 불구하고 장기 예측이 불가능하다. 이것이 **결정론적 카오스(deterministic chaos)** 다.

구체적 질문들:

1. 비적분 해밀턴 계에서 규칙적 운동(KAM 토러스)과 카오스 운동은 위상 공간에서 어떻게 공존하는가?
2. 어떻게 카오스를 정량적으로 진단하는가? **최대 랴푸노프 지수(maximal Lyapunov exponent)** $\lambda_{\max}$ 는 무엇인가?
3. 해밀턴 카오스와 소산 카오스는 어떻게 다른가?
4. 이중진자, 헤논–하일레스 퍼텐셜 같은 구체적 계에서 카오스는 언제, 어떻게 나타나는가?

## 🌍 어디서 나타나나

카오스는 비선형 역학이 있는 거의 모든 계에서 나타난다.

- **이중진자**: 에너지가 충분히 높으면 두 번째 링크의 운동이 예측 불가. 가장 단순한 카오스 시스템 중 하나.
- **헤논–하일레스 모델**: 원래 은하 퍼텐셜 모델로 도입(1964). 에너지 $E > E_{\rm esc}/6$ 부터 카오스 시작.
- **태양계 장기 역학**: 수성, 화성의 이심률 카오스. 1억 년 이상 정확한 예측 불가(Laskar 1989).
- **유체 역학**: 층류에서 난류로의 전이가 저차원 카오스에서 시작.
- **화학 진동**: Belousov–Zhabotinsky 반응의 카오스 패턴.
- **심장 부정맥**: 심실세동(ventricular fibrillation)이 카오스 동역학과 연관.
- **기상 예측**: 로렌츠의 나비 효과 — 대기 시스템에서 $\sim 10$일 예측 한계.

## 🔍 직관의 함정

**"결정론적 = 예측 가능"이라는 등식.** 라플라스 악마(1814)는 완벽한 지식으로 미래를 예측한다고 했다. 하지만 카오스 계에서는 초기 조건의 무한히 작은 오차가 지수적으로 증폭되어 유한 시간 후 예측이 무의미해진다. 결정론과 예측불가성이 공존한다.

**"불규칙적으로 보이면 카오스"라는 착각.** 준주기(quasiperiodic) 운동도 불규칙적으로 보일 수 있다. 진짜 카오스의 판정 기준은 시각적 불규칙성이 아니라 **양의 랴푸노프 지수** 다.

**"카오스 = 무작위"라는 혼동.** 카오스 궤도는 결정론적이다 — 초기 조건이 정확히 주어지면 원칙적으로 계산 가능. 단지 초기 조건의 민감성이 실용적 예측을 불가능하게 할 뿐이다. 무작위성(randomness)과는 근본적으로 다르다.

**"해밀턴 계에서는 카오스가 없다"는 착각.** 해밀턴 계에서는 어트랙터(attractor)가 없지만, 카오스는 있다. 리우빌 정리로 위상 공간 부피가 보존되지만, 그 안에서 복잡한 혼합(mixing)이 일어날 수 있다.

## ⚙️ 제1원리 유도

### 랴푸노프 지수의 정의와 계산

두 초기 조건 $\mathbf{x}_0$ 와 $\mathbf{x}_0 + \delta\mathbf{x}_0$ (작은 편차 $\|\delta\mathbf{x}_0\| = \epsilon$) 에서 출발한 궤도 간 거리 $\|\delta\mathbf{x}(t)\|$ 가 시간에 따라 어떻게 변하는가?

카오스 계에서:
$$\|\delta\mathbf{x}(t)\| \approx \|\delta\mathbf{x}_0\| e^{\lambda_{\max} t}$$

**최대 랴푸노프 지수**:
$$\lambda_{\max} = \lim_{t\to\infty} \lim_{\|\delta\mathbf{x}_0\|\to 0} \frac{1}{t}\ln\frac{\|\delta\mathbf{x}(t)\|}{\|\delta\mathbf{x}_0\|}$$

이것이 양수이면 카오스, 음수이면 안정 고정점, 0이면 KAM 토러스나 주기 궤도에 해당한다.

**수치 계산법 (Benettin 알고리즘)**:

1. 초기 조건 $\mathbf{x}_0$, 편차 벡터 $\delta\mathbf{x}_0 = \epsilon \hat e$ 설정.
2. 짧은 시간 $\tau$ 동안 기준 궤도와 편차 궤도를 동시에 적분.
3. $\ln\|\delta\mathbf{x}(\tau)\|/\|\delta\mathbf{x}_0\|$ 기록.
4. $\delta\mathbf{x}$ 를 재정규화: $\delta\mathbf{x} \to \epsilon \cdot \delta\mathbf{x}/\|\delta\mathbf{x}\|$.
5. 반복. $\lambda_{\max} = $ 평균 성장률.

$$\lambda_{\max} = \lim_{N\to\infty} \frac{1}{N\tau} \sum_{n=1}^N \ln\frac{\|\delta\mathbf{x}_n\|}{\epsilon} \quad \square$$

### 변분 방정식 (접선 공간 동역학)

해밀턴 방정식 $\dot{\mathbf{x}} = \mathbf{f}(\mathbf{x})$ 에서 편차 $\delta\mathbf{x}$ 의 동역학은 **변분 방정식**:
$$\frac{d}{dt}\delta\mathbf{x} = D\mathbf{f}(\mathbf{x}(t)) \cdot \delta\mathbf{x}$$

여기서 $D\mathbf{f}$ 는 야코비 행렬. 이 선형 방정식의 성장률이 랴푸노프 지수를 결정한다.

해밀턴 계에서 랴푸노프 지수는 쌍으로 나타난다: $(\lambda_k, -\lambda_k)$ 쌍과 두 개의 0 (에너지 방향과 흐름 방향). 이것이 심플렉틱 구조의 귀결이다.

### 푸앵카레 단면(Poincaré section)

2자유도($N=2$) 해밀턴 계에서 에너지 $E$ 고정 → 3차원 에너지 면. 여기서 초평면(예: $q_2 = 0$, $p_2 > 0$) 과의 교점만 기록:

$$\Sigma = \{(q_1, p_1, q_2, p_2) : q_2 = 0,\ p_2 > 0,\ H = E\}$$

2차원 평면 $(q_1, p_1)$ 에서:
- **KAM 토러스** → 부드러운 닫힌 곡선 (토러스의 단면)
- **공명 섬(island chain)** → 이산 점들의 섬 구조 (포앵카레–비르크호프 정리)
- **카오스 궤도** → 면적을 무작위로 채우는 흩뿌려진 점들

이 방법으로 위상 공간의 구조를 2차원으로 시각화할 수 있다. $\square$

### 헤논–하일레스 모델

퍼텐셜:
$$V(x, y) = \frac{1}{2}(x^2 + y^2) + x^2 y - \frac{y^3}{3}$$

해밀턴:
$$H = \frac{p_x^2 + p_y^2}{2} + V(x, y) = E$$

낮은 에너지 $E \ll 1/6$: 거의 조화 진동자, KAM 토러스 우세. 대부분 퇴각하면 두 진동수는 $\omega_x = \omega_y = 1$ 에 가깝지만 비선형 항에 의해 살짝 변한다.

$E \approx 1/12$: 카오스 영역이 나타나기 시작.
$E = 1/6$: 탈출 에너지. 이 이상에서 입자가 퍼텐셜을 벗어남. 퍼텐셜 안에서 카오스 영역이 지배적.

## 🧪 실험·관측 증거

- **이중진자 실험**: 실험실에서 초기 각도를 미세하게 바꾸면 궤도가 지수적으로 발산하는 것이 고속 카메라로 직접 관측된다. 예측 가능 시간 $t_{\rm pred} \approx \lambda_{\max}^{-1} \ln(\delta_{\rm meas}/\delta_0)$.
- **레이저 냉각 이온**: 이온 트랩에서 주기적 구동 하의 이온이 카오스 가열(chaotic heating)을 겪는 것이 관측 — 양의 랴푸노프 지수의 직접 결과.
- **소행성 장기 이심률**: 소행성 (4179) 토마타우아가 목성과의 공명에서 이심률이 카오스적으로 변함을 관측. 랴푸노프 시간 $\tau_L = 1/\lambda_{\max} \approx 10^5$ 년으로 수치 계산.
- **수은 궤도**: $\tau_L \approx 5 \times 10^6$ 년 (Laskar 1989, 수치 시뮬레이션).

## 🔬 경계

카오스 분석의 경계와 주의 사항:

- **유한 시간 랴푸노프 지수(FTLE)**: 실제 계산에서는 유한한 시간만 사용. FTLE 는 초기 조건과 적분 시간에 의존하며, $\lambda_{\max}$ 의 추정치일 뿐이다. 수렴에는 매우 긴 시간이 필요할 수 있다.
- **카오스의 국소성**: 해밀턴 카오스에서 위상 공간의 일부만 카오스적일 수 있다. 궤도가 초기에 KAM 토러스 근처에 있으면 오랫동안 KAM처럼 보이다가 갑자기 카오스 바다로 탈출한다(스티키(sticky) 현상).
- **수치 오차**: 부동소수점 계산의 오차가 랴푸노프 불안정성과 구별되어야 한다. 가역성 검사(시간 역전) 로 수치 오차 추정.
- **고차원 카오스**: $N \geq 3$ 자유도에서 랴푸노프 스펙트럼 $\lambda_1 \geq \lambda_2 \geq \cdots$ 전체가 관련. 카오스의 차원(Kaplan–Yorke 차원)이 의미 있는 양이다.
- **혼합 위상 공간**: KAM 섬과 카오스 바다가 공존하는 계에서 어떤 궤도가 어디에 있는지 초기 조건 의존성이 매우 복잡하다 (프랙탈 경계).

## 🧬 횡단 원리

- **양자 카오스**: 고전 카오스 계의 양자 역학. 고전 카오스 계 → 에너지 준위 통계가 GOE/GUE (Wigner-Dyson 분포). 고전 적분가능 → Poisson 분포. **에너지 준위 간격 분포가 고전 카오스의 지문** (Bohigas–Giannoni–Schmit 추측, 1984).
- **통계역학**: 볼츠만의 에르고딕 가설(계가 위상 공간을 균등하게 방문한다)이 카오스 동역학으로 정당화될 수 있다. 비적분 계에서 카오스가 에르고딕 혼합을 일으킨다.
- **정보이론**: 카오스의 정보 생성률은 콜모고로프–시나이(KS) 엔트로피 $h_{\rm KS} = \sum_{\lambda_k > 0} \lambda_k$ (Pesin 공식). 초기 조건의 불확실성이 지수적으로 증폭되는 비율.
- **난류**: 공간 확장 계에서 랴푸노프 지수 → 공간 카오스 지수. 난류의 미시적 기원.

## 🪜 창발

**비선형성으로부터 카오스의 창발:**

선형 해밀턴계($H = \sum \omega_k I_k$) 는 절대 카오스가 없다 — 모든 궤도가 토러스 위에 있다. 카오스는 **비선형 결합**(nonlinear coupling) 에서 창발한다.

구체적 기제: 공명 $\vec k \cdot \vec\omega = 0$ 에서 섭동 이론의 발산(→ `03-perturbation-kam.md`). 공명 근처에서 KAM 토러스가 파괴되고 **쌍곡선 주기 궤도의 불안정 다양체와 안정 다양체가 가로지르는 교차(homoclinic intersection)** 가 발생한다. 이 교차가 스마알(Smale)의 말발굽(horseshoe) 구조를 생성하고, 이로부터 진정한 카오스가 창발한다.

**호모클리닉 얽힘(homoclinic tangle)**: 포앵카레가 발견(1890). 불안정 주기 궤도의 안정/불안정 다양체가 무한히 복잡하게 교차 → 프랙탈 구조 → 초기 조건 민감성 → 카오스. $\square$

## 📐 예측·반증

1. **랴푸노프 예측 지평(prediction horizon)**: 초기 오차 $\delta_0$, 허용 오차 $\delta_{\rm tol}$ 이면 예측 가능 시간 $t^* = \lambda_{\max}^{-1} \ln(\delta_{\rm tol}/\delta_0)$. 이중 진자에서 $\lambda_{\max} \approx 3\text{ s}^{-1}$, $\delta_0 = 10^{-6}$ rad, $\delta_{\rm tol} = 0.1$ rad 이면 $t^* \approx 4$ s.
2. **단면의 분수 차원**: 카오스 궤도의 푸앵카레 단면이 $[0,1]^2$ 의 열린 집합이 아닌 프랙탈 차원 구조를 가져야 한다.
3. **KS 엔트로피 = 양의 랴푸노프 지수 합**: 소산 없는 해밀턴 계에서 Pesin 공식 검증 가능.
4. **반증 조건**: 양의 랴푸노프 지수가 있는 계에서 초기 조건의 민감성이 측정되지 않으면(예: 같은 에너지에서 언제나 동일한 최종 상태), 계산 오류이거나 계가 실제로 적분가능하다.

## 🤔 다음 질문

- 비선형 진동에서 진폭이 클 때 진동수는 어떻게 변하는가? 이것이 카오스 발생과 어떻게 연결되는가? (→ `05-nonlinear-oscillations.md`)
- 소산 계(dissipative system)에서의 카오스(로렌츠 어트랙터, 이상 어트랙터)와 해밀턴 카오스는 어떻게 다른가? (→ L3)
- 양자 카오스에서 에너지 준위 통계가 고전 카오스를 어떻게 반영하는가? (→ L3)
- 카오스 제어(chaos control)가 가능한가? (→ L3)

---

```
원리: 비적분 해밀턴 계에서 공명 토러스의 파괴(KAM 이론)가 호모클리닉 얽힘을
      낳고, 이로부터 초기 조건에 민감한 결정론적 카오스가 창발한다.
      최대 랴푸노프 지수 λ_max > 0 이 카오스의 정량적 지표이며,
      푸앵카레 단면에서 KAM 곡선(규칙)과 흩뿌려진 점(카오스)의 공존이 관측된다.

경계: 유한 시간 추정의 불확실성, KAM 섬 주변의 스티키 현상,
      수치 오차와 진짜 카오스의 구별.

창발: 비선형 공명 결합 → 호모클리닉 교차 → 스마알 말발굽 → 카오스.
      선형계에서는 절대 나타나지 않는다.
```

---

```
🧩 Principle — 비적분 해밀턴계에서 공명 토러스 파괴(KAM) → 쌍곡 주기 궤도의 안정·불안정 다양체 교차(호모클리닉 얽힘) → 스마알 말발굽 구조가 창발하며, 최대 랴푸노프 지수 $\lambda_{\max}>0$이 초기 조건 민감성의 정량적 지표가 된다.
🔬 Boundary  — 유한 시간 $\lambda(t)$는 초기 조건·적분 시간에 의존하는 추정치에 불과하며, KAM 섬 경계의 스티키(sticky) 궤도는 오랫동안 $\lambda_{\max}\approx 0$처럼 보이다가 갑자기 카오스 바다로 탈출한다.
🪜 Emergence — 비선형 공명 결합 → 호모클리닉 교차 → 카오스; 고전 $\lambda_{\max}>0$은 양자 에너지 준위의 Wigner–Dyson 통계(→ GOE/GUE, → L3)로 창발한다.
```

---

## 📝 연습문제

**문제 1 (기초)** 랴푸노프 지수의 정의로부터, 카오스 계에서 초기 오차 $\delta_0 = 10^{-10}$ m 가 $\delta_{\rm tol} = 1$ m 까지 증폭되는 데 걸리는 시간을 $\lambda_{\max} = 1$ s$^{-1}$ 로 계산하라. 이 결과가 "나비 효과"와 어떻게 연결되는지 설명하라.

<details>
<summary>해설</summary>

$\|\delta\mathbf{x}(t)\| = \|\delta\mathbf{x}_0\| e^{\lambda_{\max} t}$

$1 = 10^{-10} e^{t}$

$t = \ln(10^{10}) = 10\ln 10 \approx 23.0$ s.

이것이 **예측 지평(prediction horizon)** 이다. 초기 조건의 정밀도를 $10^{10}$ 배 높여도 예측 가능 시간이 $\ln(10^{10}) \approx 23$ s 늘어날 뿐 ($\ln$ 스케일). 실제 측정 정밀도 한계에서 예측 가능 시간은 필연적으로 유한하다.

"나비 효과" (로렌츠): 지구 반대편 나비의 날갯짓($\sim 10^{-6}$ m 기류 변화)이 수 주 후 날씨를 바꾼다. 기상의 $\lambda_{\max}^{-1} \approx 1$일 → $t^* \approx \ln(10^{14}) \approx 32$일 (실제 기상 예측 한계와 일치).
</details>

**문제 2 (심화)** 이중진자(double pendulum, 두 링크 질량 $m_1 = m_2 = 1$, 길이 $l_1 = l_2 = 1$, $g = 9.8$)의 해밀턴 함수를 일반화 좌표 $(\theta_1, \theta_2, p_{\theta_1}, p_{\theta_2})$ 로 쓰고, 에너지 $E = 10$ J에서 최대 랴푸노프 지수가 양수임을 예측하는 물리적 논거를 제시하라. 어떤 에너지 이하에서는 카오스가 없을 것으로 예상되는가?

<details>
<summary>해설</summary>

이중 진자 해밀턴:
$$H = \frac{(m_1+m_2)l_1^2}{2}\dot\theta_1^2 + \frac{m_2 l_2^2}{2}\dot\theta_2^2 + m_2 l_1 l_2 \dot\theta_1\dot\theta_2\cos(\theta_1-\theta_2) + \text{퍼텐셜}$$

$(m_1=m_2=m, l_1=l_2=l)$ 일 때:
$$V = -mgl(2\cos\theta_1 + \cos\theta_2)$$

낮은 에너지: $\theta_1, \theta_2 \ll 1$ 소각도 근사 → 두 결합 조화 진동자 → 적분가능, 카오스 없음.

에너지가 증가하면: 비선형 결합항 $\cos(\theta_1 - \theta_2) \approx 1 - (\theta_1-\theta_2)^2/2$ 에서 비선형 효과 증가. $\theta_1$ 또는 $\theta_2$ 가 $\pi$ 를 넘으면 팔이 위로 넘어가는 위상 전이 → 이후 완전히 자유로운 회전 가능.

카오스 임계 에너지: 팔이 수직 위치에 도달하기 시작하는 에너지. $E_c \approx mgl(2+1) = 3mgl \approx 29.4$ J (두 링크 모두 수직). 실제로는 더 낮은 에너지($E \sim 5$ J)에서도 부분적 카오스 시작.

$E = 10$ J: 위 팔이 종종 수직을 넘어 → 강한 비선형 → 양의 $\lambda_{\max}$.
</details>

**문제 3 (논문 비평)** Hénon & Heiles (1964)의 원 논문 "The applicability of the third integral of motion: Some numerical experiments"를 읽고, 헤논–하일레스 모델을 도입한 동기(은하 역학에서 세 번째 적분의 존재)와, 에너지 증가에 따른 카오스 전이를 발견한 방법을 요약하라. 현대 KAM 이론의 관점에서 이 결과를 재해석하라.

<details>
<summary>해설</summary>

동기: 1950–60년대 은하 역학에서 별의 궤도가 예상보다 규칙적 → 에너지, 각운동량 외에 "세 번째 운동 적분"이 있는가?를 수치 실험으로 탐구.

방법: 에너지 면 $H = E$ 위에서 $y = 0, \dot y > 0$ 조건의 푸앵카레 단면 계산. $E = 1/12, 1/8, 1/6$ 에서 단면 패턴 관측.

발견:
- $E = 1/12$: 부드러운 곡선만 (적분가능처럼 보임) → 세 번째 적분 존재
- $E = 1/8$: 곡선이 깨지기 시작, 흩뿌러진 점 등장
- $E = 1/6$: 대부분 카오스, 탈출 가능

KAM 재해석: 낮은 에너지에서 비선형 섭동이 작아 KAM 토러스 생존 → 세 번째 적분이 근사적으로 존재. 에너지 증가 → KAM 토러스 파괴 → 카오스. "세 번째 적분"은 정확히 존재하지 않지만, 낮은 에너지에서 근사적으로 성립하는 단열 불변량 같은 양이었다. 헤논–하일레스의 발견이 현대 KAM 이론의 관측적 선구자였음을 알 수 있다.
</details>

## 🧮 수치 실험

### 실험 1 — 헤논–하일레스 푸앵카레 단면

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def henon_heiles_section(E_values=[1/12, 1/8, 1/6], n_orbits=30, t_max=500.0):
    """
    헤논-하일레스 모델의 푸앵카레 단면.
    y=0, py>0 조건에서 (x, px) 좌표 기록.
    """
    def V(x, y):
        return 0.5*(x**2 + y**2) + x**2*y - y**3/3
    
    def rhs(t, state):
        x, y, px, py = state
        dxdt = px
        dydt = py
        dpxdt = -(x + 2*x*y)
        dpydt = -(y + x**2 - y**2)
        return [dxdt, dydt, dpxdt, dpydt]
    
    fig, axes = plt.subplots(1, len(E_values), figsize=(5*len(E_values), 5))
    if len(E_values) == 1:
        axes = [axes]
    
    for ax, E in zip(axes, E_values):
        np.random.seed(42)
        section_x = []
        section_px = []
        
        for _ in range(n_orbits):
            # x축 위의 초기 조건: y=0, x 무작위
            for attempt in range(20):
                x0 = np.random.uniform(-0.4, 0.4)
                px0 = np.random.uniform(-0.4, 0.4)
                # py 계산: H = E
                kinetic_remain = E - V(x0, 0.0) - 0.5*px0**2
                if kinetic_remain < 0:
                    continue
                py0 = np.sqrt(2 * kinetic_remain)
                break
            else:
                continue
            
            state0 = [x0, 0.0, px0, py0]
            
            # 이벤트: y=0, py>0 통과 기록
            section_pts_x = []
            section_pts_px = []
            
            def section_event(t, y, *args):
                return y[1]  # y 좌표
            section_event.terminal = False
            section_event.direction = 1  # 양의 방향 (py>0)
            
            sol = solve_ivp(rhs, [0, t_max], state0, 
                           max_step=0.05, rtol=1e-9, atol=1e-11,
                           events=section_event)
            
            if sol.t_events[0].size > 0:
                t_cross = sol.t_events[0]
                y_cross = sol.y_events[0]
                for yc in y_cross:
                    if yc[3] > 0:  # py > 0
                        section_pts_x.append(yc[0])
                        section_pts_px.append(yc[2])
            
            if section_pts_x:
                # 카오스 여부 (분산으로 색상 구분)
                spread = np.std(section_pts_x) if len(section_pts_x) > 5 else 0
                color = 'red' if spread > 0.05 else f'C{(_ % 10)}'
                ax.plot(section_pts_x, section_pts_px, ',', 
                       color=color, markersize=1.5 if spread < 0.05 else 0.5)
        
        ax.set_xlabel('$x$')
        ax.set_ylabel('$p_x$')
        ax.set_title(f'$E = {E:.4f}$' + (' (탈출 경계)' if abs(E-1/6)<0.001 else ''))
        ax.set_xlim([-0.6, 0.6])
        ax.set_ylim([-0.5, 0.5])
        ax.set_aspect('equal')
    
    plt.suptitle('헤논–하일레스 모델 푸앵카레 단면\n(에너지 증가 → KAM 토러스 파괴 → 카오스)', fontsize=11)
    plt.tight_layout()
    plt.savefig('henon_heiles_poincare.png', dpi=150)
    plt.show()

henon_heiles_section()
```

### 실험 2 — 최대 랴푸노프 지수 계산 (Benettin 알고리즘)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def lyapunov_exponent_henon_heiles(E=0.12, n_steps=50000, tau=1.0):
    """
    헤논-하일레스 모델의 최대 랴푸노프 지수를 Benettin 알고리즘으로 계산.
    규칙 궤도(KAM)와 카오스 궤도에 대해 비교.
    """
    def rhs(t, state):
        x, y, px, py = state
        return [px, py, -(x + 2*x*y), -(y + x**2 - y**2)]
    
    def rhs_variational(t, state):
        """기준 궤도 + 변분 벡터"""
        x, y, px, py, dx, dy, dpx, dpy = state
        # 야코비안 곱
        d2V_dx2 = 1 + 2*y
        d2V_dxdy = 2*x
        d2V_dy2 = 1 - 2*y
        
        ddx = dpx
        ddy = dpy
        ddpx = -(d2V_dx2 * dx + d2V_dxdy * dy)
        ddpy = -(d2V_dxdy * dx + d2V_dy2 * dy)
        
        return [px, py, -(x + 2*x*y), -(y + x**2 - y**2),
                ddx, ddy, ddpx, ddpy]
    
    # 두 초기 조건: 하나는 KAM 영역, 하나는 카오스 영역
    test_cases = [
        {'x0': 0.1, 'y0': 0.0, 'px0': 0.0, 'label': 'KAM (규칙)', 'color': 'blue'},
        {'x0': 0.3, 'y0': 0.0, 'px0': 0.3, 'label': '카오스', 'color': 'red'},
    ]
    
    fig, axes = plt.subplots(1, 2, figsize=(12, 5))
    
    for case in test_cases:
        x0, y0, px0 = case['x0'], case['y0'], case['px0']
        V0 = 0.5*(x0**2 + y0**2) + x0**2*y0 - y0**3/3
        KE_y = E - V0 - 0.5*px0**2
        if KE_y < 0:
            print(f"에너지 초과: {case['label']}")
            continue
        py0 = np.sqrt(2 * KE_y)
        
        # 변분 벡터 초기화 (단위 벡터)
        delta0 = np.array([1.0, 0.0, 0.0, 0.0])
        delta0 /= np.linalg.norm(delta0)
        eps = 1e-8
        
        state0 = [x0, y0, px0, py0] + list(delta0 * eps)
        
        lyap_sum = 0.0
        lyap_cumulative = []
        t_current = 0.0
        state = np.array(state0)
        
        for step in range(n_steps):
            sol = solve_ivp(rhs_variational, [t_current, t_current + tau],
                           state, rtol=1e-10, atol=1e-12, method='DOP853')
            state = sol.y[:, -1]
            t_current += tau
            
            # 변분 벡터 크기
            delta_norm = np.linalg.norm(state[4:])
            if delta_norm == 0:
                continue
            
            lyap_sum += np.log(delta_norm / eps)
            lyap_cumulative.append(lyap_sum / (t_current))
            
            # 재정규화
            state[4:] = state[4:] / delta_norm * eps
        
        lyap_final = lyap_cumulative[-1] if lyap_cumulative else 0
        t_axis = np.arange(1, len(lyap_cumulative)+1) * tau
        
        axes[0].plot(t_axis, lyap_cumulative, color=case['color'], lw=1.2,
                    label=f"{case['label']}: λ = {lyap_final:.4f}")
    
    axes[0].axhline(0, color='k', ls='--', lw=0.8)
    axes[0].set_xlabel('시간 $t$')
    axes[0].set_ylabel(r'$\lambda_{\max}(t)$ (누적 평균)')
    axes[0].set_title(f'헤논–하일레스 최대 랴푸노프 지수 ($E={E}$)')
    axes[0].legend()
    axes[0].grid(True, alpha=0.3)
    
    # 에너지별 λ_max 계산
    E_values = np.linspace(0.02, 0.165, 15)
    lambda_max_vs_E = []
    
    for E_test in E_values:
        x0, y0, px0 = 0.3, 0.0, 0.2
        V0 = 0.5*(x0**2 + y0**2) + x0**2*y0 - y0**3/3
        KE_y = E_test - V0 - 0.5*px0**2
        if KE_y < 0:
            lambda_max_vs_E.append(np.nan)
            continue
        py0 = np.sqrt(2 * KE_y)
        
        delta0 = np.array([1.0, 0.0, 0.0, 0.0]) * 1e-8
        state0 = [x0, y0, px0, py0] + list(delta0)
        
        lyap_sum = 0.0
        state = np.array(state0)
        t_curr = 0.0
        n_quick = 2000
        
        for _ in range(n_quick):
            sol = solve_ivp(rhs_variational, [t_curr, t_curr+1.0],
                           state, rtol=1e-9, atol=1e-11, method='DOP853')
            state = sol.y[:, -1]
            t_curr += 1.0
            dn = np.linalg.norm(state[4:])
            if dn > 0:
                lyap_sum += np.log(dn / 1e-8)
                state[4:] /= dn / 1e-8
        
        lambda_max_vs_E.append(lyap_sum / t_curr)
    
    axes[1].plot(E_values, lambda_max_vs_E, 'go-', ms=5, lw=1.5)
    axes[1].axhline(0, color='k', ls='--')
    axes[1].axvline(1/6, color='r', ls='--', label='탈출 에너지 $E=1/6$')
    axes[1].set_xlabel('에너지 $E$')
    axes[1].set_ylabel(r'$\lambda_{\max}$')
    axes[1].set_title('에너지별 최대 랴푸노프 지수')
    axes[1].legend()
    axes[1].grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.savefig('lyapunov_henon_heiles.png', dpi=150)
    plt.show()

lyapunov_exponent_henon_heiles(E=0.12)
```

### 실험 3 — 이중 진자 카오스: 초기 조건 민감성

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def double_pendulum_chaos(delta_theta=1e-6):
    """
    이중 진자 두 초기 조건의 분리 — 지수적 발산 시각화.
    """
    m1 = m2 = l1 = l2 = 1.0
    g = 9.8
    
    def rhs(t, state):
        th1, th2, w1, w2 = state
        dth = th2 - th1
        cos_d, sin_d = np.cos(dth), np.sin(dth)
        
        denom1 = (m1 + m2)*l1 - m2*l1*cos_d**2
        denom2 = (l2/l1) * denom1
        
        a1 = (m2*l1*w1**2*sin_d*cos_d + m2*g*np.sin(th2)*cos_d
              + m2*l2*w2**2*sin_d - (m1+m2)*g*np.sin(th1)) / denom1
        
        a2 = (-(m1+m2)*(l1/l2)*w1**2*sin_d*cos_d 
              + (m1+m2)*g*np.sin(th1)*cos_d
              - (m1+m2)*g*np.sin(th2) - (m2*l2*w2**2*sin_d*cos_d)) / denom2
        
        return [w1, w2, a1, a2]
    
    # 두 초기 조건 (미세 차이)
    state1 = [np.pi/2, np.pi/2, 0.0, 0.0]
    state2 = [np.pi/2 + delta_theta, np.pi/2, 0.0, 0.0]
    
    t_max = 30.0
    t_eval = np.linspace(0, t_max, 10000)
    
    sol1 = solve_ivp(rhs, [0, t_max], state1, t_eval=t_eval,
                    method='DOP853', rtol=1e-12, atol=1e-14)
    sol2 = solve_ivp(rhs, [0, t_max], state2, t_eval=t_eval,
                    method='DOP853', rtol=1e-12, atol=1e-14)
    
    # 위상 공간 거리
    diff = sol1.y - sol2.y
    dist = np.sqrt(np.sum(diff**2, axis=0))
    
    fig, axes = plt.subplots(1, 2, figsize=(12, 5))
    
    # 두 궤도 (th1 vs th2)
    axes[0].plot(sol1.y[0], sol1.y[1], 'b-', lw=0.5, label='궤도 1')
    axes[0].plot(sol2.y[0], sol2.y[1], 'r-', lw=0.5, alpha=0.7, label='궤도 2')
    axes[0].set_xlabel(r'$\theta_1$')
    axes[0].set_ylabel(r'$\theta_2$')
    axes[0].set_title(f'이중 진자 구성 공간\n초기 차이 $\delta\theta = {delta_theta:.0e}$')
    axes[0].legend()
    
    # 지수적 발산
    valid = dist > 0
    axes[1].semilogy(t_eval[valid], dist[valid], 'g-', lw=1.5)
    
    # 지수 피팅 (초기 지수 성장 구간)
    growth_region = (dist < 0.1) & valid
    if np.sum(growth_region) > 10:
        t_fit = t_eval[growth_region]
        d_fit = dist[growth_region]
        poly = np.polyfit(t_fit, np.log(d_fit), 1)
        lambda_fit = poly[0]
        axes[1].plot(t_fit, np.exp(poly[1] + lambda_fit*t_fit), 
                    'r--', lw=2, label=f'지수 피팅: $\\lambda_{{\\max}} \\approx {lambda_fit:.2f}$ s$^{{-1}}$')
    
    axes[1].axhline(0.1, color='k', ls=':', label='예측 불가 임계')
    axes[1].set_xlabel('시간 $t$ [s]')
    axes[1].set_ylabel(r'$\|\delta\mathbf{x}(t)\|$')
    axes[1].set_title('위상 공간 거리의 지수적 성장')
    axes[1].legend()
    axes[1].grid(True, which='both', alpha=0.3)
    
    plt.tight_layout()
    plt.savefig('double_pendulum_chaos.png', dpi=150)
    plt.show()
    
    # 예측 지평 계산
    if lambda_fit > 0:
        t_pred = np.log(0.1 / delta_theta) / lambda_fit
        print(f"최대 랴푸노프 지수: λ_max ≈ {lambda_fit:.3f} s⁻¹")
        print(f"예측 지평 (허용 오차 0.1 rad): t* ≈ {t_pred:.1f} s")

double_pendulum_chaos(delta_theta=1e-8)
```

---

<div align="center">

[◀ 이전: 섭동과 KAM 정리](./03-perturbation-kam.md) · [🏠 README](../README.md) · [다음: 비선형 진동 ▶](./05-nonlinear-oscillations.md)

</div>
