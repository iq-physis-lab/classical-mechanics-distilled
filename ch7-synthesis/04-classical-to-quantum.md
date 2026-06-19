# 04. 고전 → 양자 다리

*포아송 괄호에서 교환자로 — 디랙의 대응, 해밀턴-야코비, 그리고 반고전 WKB.*

---

## 🎯 핵심 질문

고전 역학은 어떻게 양자 역학으로 이행하는가? 포아송 괄호 $\{q,p\}=1$은 교환자 $[\hat{q},\hat{p}]=i\hbar$로 어떻게 변환되며, 이 대응의 수학적 근거와 한계는 무엇인가? 해밀턴-야코비 방정식은 슈뢰딩거 방정식과 어떻게 연결되는가?

---

## 🌍 어디서 나타나나

- **원자 스펙트럼**: 보어 모형(고전 궤도 + 양자 조건) → WKB 양자화 → 슈뢰딩거 방정식.
- **반고전 산란 이론**: 고에너지 입자 산란에서 $\hbar \to 0$ 극한이 고전 산란으로 복귀.
- **양자 카오스**: 고전 카오스와 에너지 준위 통계의 관계(BGS 추측). → L3.
- **경로 적분 형식**: 파인만 경로 적분에서 $\hbar \to 0$ 안장점 근사 → 고전 작용 $\delta S = 0$.
- **반도체 물리**: 유효 질량 근사에서 고전-양자 혼합 기술.

---

## 🔍 직관의 함정

**함정 1.** "고전 역학은 $\hbar \to 0$이면 항상 복귀한다." — 양자 카오스의 경우, 고전 카오스와 양자 에너지 준위의 관계는 단순한 $\hbar \to 0$ 극한으로 설명되지 않는다(에렌페스트 붕괴 시간, 스카링 현상).

**함정 2.** "포아송 괄호 → 교환자 대응이 유일하다." — 디랙 대응은 일반적으로 모호하다. $q^n p^m$의 정준 양자화는 순서 결정 문제(ordering ambiguity)를 갖는다. 위그너-와일 양자화가 더 체계적이다.

**함정 3.** "WKB는 언제나 좋은 근사다." — 곡률이 빠르게 변하는 영역(회전점 근방, 퍼텐셜 불연속)에서 WKB가 파탄한다. 연결 공식(connection formula)이 필요.

---

## ⚙️ 제1원리 유도

### 디랙의 정준 양자화

고전 정준 변환: 포아송 괄호
$$\{F, G\} = \frac{\partial F}{\partial q}\frac{\partial G}{\partial p} - \frac{\partial F}{\partial p}\frac{\partial G}{\partial q}$$

기본 괄호: $\{q, p\} = 1$, $\{q,q\}=\{p,p\}=0$.

**디랙 대응 원리:**
$$\{F, G\}_{\rm classical} \longrightarrow \frac{1}{i\hbar}[\hat{F}, \hat{G}]_{\rm quantum}$$

기본 교환자:
$$[\hat{q}, \hat{p}] = i\hbar\hat{1} \qquad \square$$

이것은 하이젠베르크 불확정성 원리 $\sigma_q \sigma_p \geq \hbar/2$를 함의한다. 위치 표현($\hat{q} = q$, $\hat{p} = -i\hbar\partial_q$)이 표준 선택이다.

---

### 해밀턴-야코비 → 슈뢰딩거

고전 해밀턴-야코비 방정식(HJE):
$$\frac{\partial S}{\partial t} + H\!\left(q, \frac{\partial S}{\partial q}\right) = 0$$

$S$는 주 함수(principal function). 파동함수 가정:
$$\psi(q,t) = A(q,t)\,e^{iS(q,t)/\hbar}$$

대입하면:
$$i\hbar\frac{\partial\psi}{\partial t} = \left[-\frac{\hbar^2}{2m}\frac{\partial^2}{\partial q^2} + V(q)\right]\psi$$

이것이 슈뢰딩거 방정식이다. $\hbar \to 0$ 극한에서:

- 위상 부분 $\mathcal{O}(\hbar^0)$: $\frac{\partial S}{\partial t} + H(q, \partial_q S) = 0$ → HJE 복귀.
- 진폭 부분 $\mathcal{O}(\hbar^1)$: 연속 방정식(확률 흐름) → 고전 확률 전파.

$\square$

**복소 작용 치환** $S = -i\hbar\ln\psi$를 HJE에 넣으면 슈뢰딩거 방정식이 정확히 나온다. 이것이 고전-양자 연결의 핵심 변환이다. $\square$

---

### WKB 근사

1차원 시간-독립 슈뢰딩거 방정식:
$$-\frac{\hbar^2}{2m}\psi'' + V(q)\psi = E\psi$$

WKB 가정 $\psi = e^{iS(q)/\hbar}$, $\hbar$ 거듭제곱으로 전개:

$$S = S_0 + \hbar S_1 + \hbar^2 S_2 + \cdots$$

$\mathcal{O}(\hbar^0)$: $(S_0')^2 = 2m[E-V(q)] \equiv p(q)^2$

$$S_0(q) = \pm\int^q p(q')\,dq'$$

$\mathcal{O}(\hbar^1)$: $S_1' = -\frac{p'}{2p}$ → 진폭 $A \propto p(q)^{-1/2}$.

WKB 파동함수(고전적으로 허용된 영역, $E > V$):
$$\psi_{\rm WKB}(q) \approx \frac{C}{\sqrt{p(q)}}\exp\!\left(\pm\frac{i}{\hbar}\int^q p(q')\,dq'\right)$$

금지 영역($E < V$):
$$\psi_{\rm WKB}(q) \approx \frac{C}{\sqrt{|p(q)|}}\exp\!\left(-\frac{1}{\hbar}\int^q |p(q')|\,dq'\right)$$

---

### 보어-좀머펠트 양자화 조건

WKB에서 허용 영역의 반정수 조건:
$$\oint p(q)\,dq = \left(n + \frac{1}{2}\right)2\pi\hbar, \qquad n = 0, 1, 2, \ldots$$

이것이 포아송 괄호 $\{q,p\}=1$의 기하학적 해석이다: 위상공간의 각 플랑크 셀 $h=2\pi\hbar$에 한 상태. $\square$

---

### 정준 양자화의 한계·모호성

1. **순서 결정 문제**: 고전량 $qp$는 양자적으로 $\hat{q}\hat{p}$, $\hat{p}\hat{q}$, $\frac{1}{2}(\hat{q}\hat{p}+\hat{p}\hat{q})$ 모두 가능. 물리 선택은 대칭화(Weyl 순서)가 자연스럽지만 유일하지 않다.

2. **위상공간 위상학**: 원통형 위상공간(콤팩트 $q$ 방향, 예: 회전)에서는 $[\hat{q},\hat{p}]=i\hbar$의 전역적 표현이 존재하지 않는다(Groenewold-Van Hove 정리).

3. **비선형 정준 변환**: 고전에서 정준 변환이 양자에서는 유니타리 변환과 항상 대응되지 않는다. → L3 양자역학.

4. **경로 적분 대안**: 파인만 경로 적분은 정준 양자화보다 더 근본적이며, 특히 곡면·게이지장에서 올바른 양자화를 제공한다.

---

## 🧪 실험·관측 증거

- **수소 원자 스펙트럼**: WKB 보어-좀머펠트 조건 → 에너지 준위 $E_n = -13.6/n^2$ eV (정확한 슈뢰딩거 결과와 동일).
- **터널 효과**: WKB 투과 계수 $T \approx e^{-2\gamma}$, $\gamma = \frac{1}{\hbar}\int |p|\,dq$ — 알파 붕괴율과 일치.
- **조화 진동자**: 보어-좀머펠트 → $E_n = \hbar\omega(n+1/2)$ — 정확한 양자 결과.
- **양자 홀 효과**: 란다우 준위가 WKB로 반정량적으로 이해 가능.

---

## 🔬 경계

- **강결합 양자 효과**: $\lambda_{\rm dB} \sim$ 계 크기일 때 WKB/반고전 파탄. 저온 원자, 초전도체.
- **회전점 연결 공식**: WKB가 곡률 전환점($p(q_0)=0$)에서 불연속 — 에어리 함수로 연결.
- **양자 카오스**: 고전 에르고딕 계에서 양자 에너지 준위 통계가 GUE/GOE를 따름(BGS 추측) — 반고전으로 완전히 설명 불가. → L3.
- **장론 양자화**: 정준 양자화를 장에 적용하면 발산 → 재정규화군 필요. → L6.

---

## 🧬 횡단 원리

**최소작용 원리 ↔ 경로 적분**: $\delta S = 0$은 고전 궤도를, $\int \mathcal{D}[q]\,e^{iS/\hbar}$는 모든 경로의 합을 준다. $\hbar\to 0$에서 안장점이 지배 → 고전 궤도 복귀. → ch7-05, → L3.

**심플렉틱 구조**: 정준 양자화는 심플렉틱 2-형식 $\omega = dq\wedge dp$를 힐베르트 공간 구조로 바꾼다. → 02, → L3.

**대칭-보존**: 뇌터 대응은 양자에서도 유지. 고전 운동 상수 → 양자 가관측량이 $[\hat{F},\hat{H}]=0$. → ch4.

---

## 🪜 창발

고전 세계는 거시적 물체에서 창발한다: 결어긋남(decoherence)으로 위상 간섭이 소멸하면 고전 확률 분포가 나타난다. 이것이 고전 역학이 "사실처럼 보이는" 이유다. 정확히 $\hbar\to 0$ 극한이 아니라, $\hbar/(\text{작용 척도}) \to 0$ + 결어긋남의 조합. → L3 열린 양자계.

---

## 📐 예측·반증

1. **WKB 양자화**: 포텐셜 우물 $V(q) = \alpha|q|^n$에서 $E_k \propto k^{2n/(n+2)}$ 예측 → 수치 대각화와 비교.
2. **터널 확률**: WKB 예측 $T \approx \exp(-2\int_{q_1}^{q_2}\sqrt{2m(V-E)}\,dq/\hbar)$ → 알파 붕괴 반감기와 12자리 일치.
3. **양자-고전 대응 위반**: 에렌페스트 정리 $\frac{d\langle\hat{x}\rangle}{dt} = \frac{\langle\hat{p}\rangle}{m}$이 비선형 계에서 깨지는 시간 스케일 → 에렌페스트 붕괴 시간 $t_E \sim \hbar^{-1/3}$(카오스 계).

---

## 🤔 다음 질문

- 세 형식(뉴턴·라그랑주·해밀턴)과 고전-양자 다리까지, L1 고전역학의 전체 그림은 어떻게 통합되는가? → 05 종합.
- 최소작용 원리가 장론·일반 상대론·게이지 이론에서 어떻게 보편 원리로 확장되는가? → L6.

---

```
원리:  {q,p}=1 → [q̂,p̂]=iℏ (디랙 대응).
       S → -iℏ ln ψ 치환으로 HJE → 슈뢰딩거 방정식.
       ℏ→0 에서 WKB/보어-좀머펠트로 고전 복귀.

경계:  순서 결정 모호성, 회전점, 위상공간 위상학, 양자 카오스에서
       표준 정준 양자화가 한계를 보인다.

창발:  결어긋남 + ℏ/(작용 척도)→0 에서 고전 확률 분포 창발.
```

---

---

```
🧩 Principle — 디랙 대응 $\{q,p\}=1\,\to\,[\hat{q},\hat{p}]=i\hbar$ 과 치환 $S=-i\hbar\ln\psi$ 로 해밀턴-야코비 방정식이 슈뢰딩거 방정식으로 정확히 변환된다.
🔬 Boundary  — 콤팩트·위상공간 위상학(Groenewold-Van Hove 정리), 회전점에서의 WKB 파탄, 그리고 에렌페스트 붕괴 시간($t_E\sim\hbar^{-1/3}$)에서 표준 정준 양자화가 한계를 보인다.
🪜 Emergence — $\hbar/(\text{작용 척도})\to0$ + 결어긋남(decoherence) → 고전 확률 분포 창발 → L3 양자역학(파동함수·간섭·얽힘)의 완전한 기술.
```

---

## 📝 연습문제

**문제 1 (기초)** 1D 조화 진동자 $V = \frac{1}{2}m\omega^2 q^2$에 보어-좀머펠트 양자화 조건을 적용하여 에너지 준위 $E_n = \hbar\omega(n+\frac{1}{2})$를 유도하라.

<details>
<summary>해설 보기</summary>

$p(q) = \sqrt{2m(E-\frac{1}{2}m\omega^2 q^2)}$. 회전점 $q_\pm = \pm\sqrt{2E/m\omega^2}$.
$\oint p\,dq = \pi\sqrt{2mE}\cdot\sqrt{2E/m\omega^2} = 2\pi E/\omega$.
조건: $2\pi E/\omega = (n+1/2)2\pi\hbar$ → $E_n = (n+1/2)\hbar\omega$. $\square$
</details>

---

**문제 2 (심화)** 포아송 괄호 $\{q^2, p^2\} = 4qp$를 계산하고, 교환자 $[\hat{q}^2, \hat{p}^2]$를 구해 디랙 대응 $\{,\} \to \frac{1}{i\hbar}[,]$를 검증하라.

<details>
<summary>해설 보기</summary>

$\{q^2,p^2\} = 2q\cdot 2p - 0 = 4qp$.
$[\hat{q}^2,\hat{p}^2] = \hat{q}^2\hat{p}^2 - \hat{p}^2\hat{q}^2 = \hat{q}[\hat{q},\hat{p}^2]+[\hat{q},\hat{p}^2]\hat{p}$... 결과: $[\hat{q}^2,\hat{p}^2] = 2i\hbar(\hat{q}\hat{p}+\hat{p}\hat{q})$.
디랙: $\frac{1}{i\hbar}\cdot 2i\hbar(\hat{q}\hat{p}+\hat{p}\hat{q}) = 2(\hat{q}\hat{p}+\hat{p}\hat{q})$. 이것은 $4\hat{q}\hat{p}$의 바일 순서화. 순서 결정 문제로 정확한 등치는 아님을 주목.
</details>

---

**문제 3 (논문 비평)** 어떤 논문이 "위상공간을 콤팩트 토러스 $T^2$로 취했으므로 정준 양자화로 $[\hat{q},\hat{p}]=i\hbar$를 그대로 사용했다"고 쓴다. 이 주장의 수학적 문제를 설명하라.

<details>
<summary>해설 보기</summary>

그로넨볼트-반 호브 정리(Groenewold-Van Hove): 콤팩트 위상공간에서는 전체 포아송 괄호 대수를 교환자 대수로 표현하는 전역적 양자화가 존재하지 않는다. 즉 $[\hat{q},\hat{p}]=i\hbar$를 전역적으로 만족하는 유한 차원 표현이 없다. 기하량자화(geometric quantization)나 돌레오트-카르타네 방법을 써야 한다.
</details>

---

## 🧮 수치 실험

### 실험 1 — WKB vs 정확한 슈뢰딩거 에너지 준위

```python
import numpy as np
from scipy.linalg import eigh
import matplotlib.pyplot as plt

# ----- 파라미터 -----
hbar = 1.0
m    = 1.0
L    = 6.0        # 격자 [-L/2, L/2]
N    = 500
x    = np.linspace(-L/2, L/2, N, endpoint=False)
dx   = x[1]-x[0]
omega = 1.0

V = 0.5*m*omega**2 * x**2   # 조화 포텐셜

# ----- 운동 에너지 행렬 (유한 차분) -----
diag  = hbar**2/(m*dx**2) + V
off   = -hbar**2/(2*m*dx**2) * np.ones(N-1)
H_mat = np.diag(diag) + np.diag(off, 1) + np.diag(off, -1)

evals, evecs = eigh(H_mat, subset_by_index=[0, 9])
print("수치 에너지 준위 (슈뢰딩거):")
exact = [(n+0.5)*hbar*omega for n in range(10)]
wkb   = [(n+0.5)*hbar*omega for n in range(10)]  # 조화 진동자는 WKB = 정확

for n in range(10):
    print(f"  n={n}: 수치={evals[n]:.5f}, 정확={exact[n]:.5f}, WKB={wkb[n]:.5f}")

# ----- WKB 양자화 비교: 비조화 포텐셜 V = q^4 -----
alpha = 0.1
V4 = alpha * x**4
diag4  = hbar**2/(m*dx**2) + V4
H4_mat = np.diag(diag4) + np.diag(off, 1) + np.diag(off, -1)
evals4, _ = eigh(H4_mat, subset_by_index=[0,9])

# WKB: ∮ p dq = (n+1/2)·2πℏ
from scipy.integrate import quad
def wkb_energy_anharmonic(n, alpha=0.1, hbar=1.0, m=1.0):
    """WKB 에너지: 이분법으로 ∮ p dq = (n+1/2)·2πℏ 풀기"""
    def action(E):
        q_turn = (E/alpha)**0.25
        integrand = lambda q: np.sqrt(max(2*m*(E - alpha*q**4), 0))
        val, _ = quad(integrand, -q_turn, q_turn)
        return 2*val  # ∮ = 2 × 반주기

    target = (n+0.5)*2*np.pi*hbar
    E_lo, E_hi = 1e-6, 20.0
    for _ in range(60):
        E_mid = 0.5*(E_lo+E_hi)
        if action(E_mid) < target:
            E_lo = E_mid
        else:
            E_hi = E_mid
    return 0.5*(E_lo+E_hi)

print("\nV = αq⁴ 비조화 포텐셜 에너지 준위:")
print(f"{'n':>3}  {'수치':>10}  {'WKB':>10}  {'오차%':>8}")
for n in range(8):
    E_num = evals4[n]
    E_wkb = wkb_energy_anharmonic(n)
    print(f"  {n}  {E_num:10.5f}  {E_wkb:10.5f}  {abs(E_num-E_wkb)/E_num*100:8.3f}")
```

### 실험 2 — 에렌페스트 정리: 고전-양자 일치와 붕괴

```python
import numpy as np
import matplotlib.pyplot as plt

# 가우시안 파속 + 비조화 퍼텐셜에서 에렌페스트 붕괴 시뮬레이션
hbar = 1.0; m = 1.0; lam = 0.1
N = 1024; L = 20.0
x  = np.linspace(-L/2, L/2, N, endpoint=False)
dx = x[1]-x[0]
dk = 2*np.pi/L
k  = np.fft.fftfreq(N, d=dx)*2*np.pi

# 초기 파속: 가우시안
x0 = -2.0; p0 = 2.0; sigma = 0.5
psi = np.exp(-(x-x0)**2/(4*sigma**2) + 1j*p0*x/hbar)
psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

dt = 0.005; n_steps = 1000
mean_x  = np.zeros(n_steps)
mean_x_classical = np.zeros(n_steps)

# 고전 궤도 초기조건
xc, pc = x0, p0
V  = lambda q: 0.5*q**2 + lam*q**4
dV = lambda q: q + 4*lam*q**3

T_op = hbar**2*k**2/(2*m)

for step in range(n_steps):
    mean_x[step] = np.real(np.trapz(np.conj(psi)*x*psi, x))

    # 고전 리프로그
    pc -= 0.5*dt*dV(xc)
    xc += dt*pc/m
    pc -= 0.5*dt*dV(xc)
    mean_x_classical[step] = xc

    # 분할 연산자 (Strang 분할)
    psi *= np.exp(-0.5j*dt*V(x)/hbar)
    psi_k = np.fft.fft(psi)
    psi_k *= np.exp(-1j*dt*T_op/hbar)
    psi = np.fft.ifft(psi_k)
    psi *= np.exp(-0.5j*dt*V(x)/hbar)

t_arr = np.arange(n_steps)*dt
plt.figure(figsize=(10,4))
plt.plot(t_arr, mean_x, label=r'$\langle\hat{x}\rangle$ (양자)', color='blue')
plt.plot(t_arr, mean_x_classical, label='$x_{cl}$ (고전)', color='red', ls='--')
plt.xlabel('시간'); plt.ylabel('위치')
plt.title('에렌페스트 정리: 양자 평균 vs 고전 궤도')
plt.legend(); plt.tight_layout()
plt.savefig('ehrenfest.png', dpi=150)
plt.show()
```

---

<div align="center">

[◀ 이전: N체 시뮬레이션](./03-nbody-simulation.md) · [🏠 README](../README.md) · [다음: 종합 ▶](./05-synthesis.md)

</div>
