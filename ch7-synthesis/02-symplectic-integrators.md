# 02. 심플렉틱 적분기

*위상공간의 면적을 지키는 수치 적분 — 오일러가 망치는 것을 리프로그가 지킨다.*

---

## 🎯 핵심 질문

수치 적분기는 해밀턴 계의 에너지를 장기적으로 어떻게 다루는가? 오일러법은 왜 에너지를 체계적으로 증가(또는 감소)시키는가? 리프로그(leap-frog / velocity Verlet)가 심플렉틱(symplectic)임을 증명하고, 그것이 장기 안정성을 보장하는 이유를 **그림자 해밀토니안(shadow Hamiltonian)** 개념으로 설명하라.

---

## 🌍 어디서 나타나나

- 태양계 장기 궤도 적분(JPL DE440 에페메리스): 심플렉틱 적분기가 수백만 년 시뮬레이션의 표준.
- 분자동역학(MD): CHARMM, GROMACS의 속도 Verlet — 에너지 드리프트 없이 마이크로초 시뮬레이션.
- 입자가속기 빔 추적(CERN, SLAC): 심플렉틱 맵으로 수백만 턴 안정성 분석.
- 중력파 소스 모델링(LIGO): 이진 블랙홀 궤도의 장기 해밀턴 적분.

---

## 🔍 직관의 함정

**함정 1.** "4차 룽게-쿠타(RK4)가 더 정확하니 더 좋다." — RK4는 단 스텝 오차가 작지만 심플렉틱이 아니다. 에너지가 완만하게 표류하여 수천 궤도 후 물리적으로 무의미한 상태가 된다. 반면 리프로그는 2차 정확도이나 에너지 오차가 **유계(bounded)** 다.

**함정 2.** "심플렉틱 = 에너지 보존." — 틀리다. 심플렉틱 적분기는 정확한 $H$를 보존하지 않는다. 대신 수정된 **그림자 해밀토니안** $\tilde{H} = H + \mathcal{O}(h^2)$를 정확히 보존한다. 에너지 오차는 진동하지만 발산하지 않는다.

**함정 3.** "스텝 크기 $h$를 줄이면 언제나 좋다." — 너무 작은 $h$는 부동소수점 반올림 오차를 누적시킨다. 최적 $h$가 존재한다.

---

## ⚙️ 제1원리 유도

### 심플렉틱 구조

해밀턴 계에서 위상공간 벡터 $\mathbf{z} = (q, p)^T$의 시간 발전:
$$\dot{\mathbf{z}} = J \nabla H(\mathbf{z}), \qquad J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$$

흐름 맵 $\phi_t : \mathbf{z}_0 \mapsto \mathbf{z}(t)$의 야코비 행렬 $M = \frac{\partial\phi_t}{\partial\mathbf{z}_0}$은 **심플렉틱 조건**을 만족한다:
$$M^T J M = J \quad \Longleftrightarrow \quad \det M = 1$$

이것이 리우빌 정리: 위상공간 부피(면적)는 불변이다. $\square$

---

### 오일러법 — 비심플렉틱

명시적 오일러법:
$$q_{n+1} = q_n + h\,\frac{\partial H}{\partial p}\bigg|_n, \qquad p_{n+1} = p_n - h\,\frac{\partial H}{\partial q}\bigg|_n$$

야코비 행렬:
$$M_{\rm Euler} = \begin{pmatrix} 1 & h \\ -h\frac{\partial^2 H}{\partial q^2} & 1 - h^2\frac{\partial^2 H}{\partial q^2} \end{pmatrix}$$

$\det M_{\rm Euler} = 1 - h^2\frac{\partial^2 H}{\partial q^2} \neq 1$ (일반적으로).

조화 진동자($H = \frac{p^2}{2m} + \frac{1}{2}k q^2$)에서 $\frac{\partial^2 H}{\partial q^2} = k/m = \omega^2$:
$$\det M_{\rm Euler} = 1 + h^2\omega^2 > 1$$

스텝마다 위상공간 면적이 확장 → 에너지가 나선형으로 증가(발산). $\square$

---

### 리프로그(Velocity Verlet) — 심플렉틱 증명

리프로그의 두 단계:

**반 스텝 운동량 업데이트:**
$$p_{n+1/2} = p_n - \frac{h}{2}\frac{\partial H}{\partial q}(q_n)$$

**전 스텝 좌표 업데이트:**
$$q_{n+1} = q_n + h\frac{\partial H}{\partial p}(p_{n+1/2})$$

**반 스텝 운동량 완성:**
$$p_{n+1} = p_{n+1/2} - \frac{h}{2}\frac{\partial H}{\partial q}(q_{n+1})$$

이 알고리즘은 두 심플렉틱 맵의 합성으로 쓸 수 있다:

$$\phi_h^{\rm LF} = \phi_{h/2}^{p} \circ \phi_h^{q} \circ \phi_{h/2}^{p}$$

여기서 $\phi_\tau^q$: $q$만 업데이트(운동량 고정, 항상 심플렉틱), $\phi_\tau^p$: $p$만 업데이트(좌표 고정, 항상 심플렉틱). 심플렉틱 맵의 합성은 심플렉틱이므로:
$$\det M_{\rm LF} = 1 \quad \forall h. \qquad \square$$

---

### 그림자 해밀토니안

베이커-캠벨-하우스도르프(BCH) 공식으로 리프로그가 정확히 보존하는 해밀토니안을 전개하면:
$$\tilde{H} = H + \frac{h^2}{24}\left[\{H_p, \{H_p, H_q\}\} + \{H_q, \{H_q, H_p\}\}\right] + \mathcal{O}(h^4)$$

여기서 $H_p = \frac{p^2}{2m}$, $H_q = V(q)$. 리프로그는 $\tilde{H}$를 **기계 정밀도**로 보존한다. $H$와 $\tilde{H}$의 차이 $\mathcal{O}(h^2)$가 에너지 오차의 진폭을 결정하지만, 이 오차는 **발산하지 않고 진동**한다. $\square$

---

### 고차 심플렉틱 적분기

요시다(Yoshida) 4차 적분기: 리프로그를 서로 다른 스텝 크기로 3회 합성.
$$\phi_h^{(4)} = \phi_{c_1 h}^{\rm LF} \circ \phi_{c_2 h}^{\rm LF} \circ \phi_{c_1 h}^{\rm LF}$$
$$c_1 = \frac{1}{2-2^{1/3}},\quad c_2 = -\frac{2^{1/3}}{2-2^{1/3}}$$

여전히 심플렉틱이며, 에너지 오차 $\mathcal{O}(h^4)$. 스텝 크기 대비 정확도 향상.

---

## 🧪 실험·관측 증거

- Wisdom & Holman (1991): 태양계 10 Myr 적분에서 심플렉틱 맵이 RK에 비해 100배 빠르고 에너지 드리프트 없음을 입증.
- GROMACS 벤치마크: velocity Verlet로 단백질 폴딩 시뮬레이션에서 에너지 드리프트 $< 10^{-4}$ kJ/mol per ns.
- CERN SPS 빔 추적: 10^6 턴 후에도 위상공간 타원이 보존됨을 관측.

---

## 🔬 경계

- **비분리가능 해밀토니안** $H(q,p)$가 $T(p)+V(q)$로 분리 안 될 때 표준 리프로그 불가. 일반화된 심플렉틱 분할 필요.
- **비보존력(마찰, 열욕조)**: 랑주뱅 동역학에서는 심플렉틱 구조가 깨진다. BAOAB 같은 부분 심플렉틱 적분기 사용.
- **강성(stiff) 계**: 빠른 진동과 느린 진동이 공존하면 암시적 적분기가 필요하며, 심플렉틱성과 안정성 사이 트레이드오프 발생.
- **회전하는 좌표계**: 코리올리 항이 있을 때 표준 심플렉틱 분할 비적용.

---

## 🧬 횡단 원리

**리우빌 정리** — 위상공간 체적 보존은 심플렉틱 구조의 거시적 표현. → ch5 리우빌, → L4 통계역학.

**시간 가역성** — 리프로그는 $t \to -t$, $p \to -p$에 대칭. 이 가역성이 에너지 드리프트를 막는 핵심. 오일러법은 가역이 아니다.

**대칭성과 보존** — 심플렉틱 적분기는 해밀토니안의 연속 대칭을 이산 수준에서 자동 보존한다(뇌터 대응). → ch4.

---

## 🪜 창발

분자동역학에서 원자 $N \sim 10^5$개를 심플렉틱으로 적분하면 미시적으로는 에너지가 유계, 거시적으로는 온도·압력·엔트로피가 창발한다. 심플렉틱 구조가 없으면 에너지 드리프트로 열역학적 평형이 허구가 된다. → L4 통계역학.

---

## 📐 예측·반증

1. **오일러 에너지 나선**: 조화 진동자에 오일러법 적용 시 에너지가 $\sim e^{h^2\omega^2 t}$로 증가 예측 → 수치 실험으로 확인 가능.
2. **리프로그 에너지 유계**: 리프로그 에너지 오차가 $\mathcal{O}(h^2)$ 진폭으로 진동하며 발산 없음 예측 → 장기 적분에서 확인.
3. **요시다 4차의 오차 스케일링**: 스텝 크기를 절반으로 줄이면 에너지 오차가 $1/16$로 감소(4차) 예측 → log-log 플롯으로 검증.

---

## 🤔 다음 질문

- N체 중력 계에서 심플렉틱 적분을 쓰면 에너지, 운동량, 각운동량이 실제로 얼마나 잘 보존되는가? → 03 N체 시뮬레이션.
- 위상공간 면적 보존이 카오스 계의 랴푸노프 지수 계산에 어떤 함의를 주는가? → 03, → ch6.

---

```
원리:  심플렉틱 적분기는 위상공간 면적을 정확히 보존한다 (det M = 1).
       그림자 해밀토니안을 기계 정밀도로 보존 → 에너지 오차 유계.

경계:  비분리가능 H, 비보존력, 강성 계에서는 표준 리프로그 적용 불가.

창발:  심플렉틱 보존 → 장기 수치 안정성 → 통계역학적 창발량(T, P, S)의 신뢰성.
```

---

---

```
🧩 Principle — 리프로그는 $\det M = 1$ (심플렉틱 조건)을 정확히 만족하여 그림자 해밀토니안 $\tilde{H} = H + \mathcal{O}(h^2)$ 을 기계 정밀도로 보존한다.
🔬 Boundary  — 해밀토니안이 $T(p)+V(q)$ 로 분리 불가능하거나 비보존력(마찰, 랑주뱅 열욕조)이 있을 때 표준 리프로그의 심플렉틱 구조가 깨진다.
🪜 Emergence — 심플렉틱 에너지 유계 → 원자 $N\sim10^5$ 체의 장기 수치 안정성 → L4 통계역학적 평형량(온도 $T$, 압력 $P$, 엔트로피 $S$)의 신뢰성 있는 창발.
```

---

## 📝 연습문제

**문제 1 (기초)** 조화 진동자 $H = \frac{p^2}{2} + \frac{q^2}{2}$에 오일러법과 리프로그를 $h=0.1$로 각각 100 스텝 적용하여 위상공간 경로를 그려라. 오일러가 나선을 그리는 이유를 야코비 행렬로 설명하라.

<details>
<summary>해설 보기</summary>

오일러: $M_{\rm Euler}$의 행렬식 $= 1 + h^2 > 1$. 스텝마다 면적 팽창 → 나선 발산.
리프로그: $\det M_{\rm LF} = 1$. 위상공간 타원 불변 → 원 궤도 유지.
</details>

---

**문제 2 (심화)** 리프로그의 그림자 해밀토니안 $\tilde{H}$가 조화 진동자에서 정확히 무엇인지 계산하고, $H$와의 차이가 $\mathcal{O}(h^2)$임을 보여라.

<details>
<summary>해설 보기</summary>

$H = p^2/2 + q^2/2$. BCH 전개: $\tilde{H} = H + \frac{h^2}{24}(q^2 + p^2) + \mathcal{O}(h^4) = \frac{1+h^2/12}{2}(p^2+q^2) + \mathcal{O}(h^4)$.
즉 $\tilde{H}$도 조화 진동자이나 진동수가 약간 수정됨. 에너지 편차 $|\tilde{H}-H| \propto h^2$.
</details>

---

**문제 3 (논문 비평)** 어떤 분자동역학 논문이 "RK4로 10 ns 시뮬레이션을 수행했다"고 보고한다. 결과의 신뢰성에 대해 어떤 의문을 제기해야 하는가?

<details>
<summary>해설 보기</summary>

RK4는 심플렉틱이 아니므로 에너지가 체계적으로 드리프트할 수 있다. 보고된 에너지 보존 오차(drift)의 크기, 스텝 크기, 그리고 결론이 에너지 보존에 얼마나 민감한지 확인해야 한다. 10 ns에서 드리프트가 $kT$보다 크다면 평형 구조 결과가 오염되었을 가능성이 있다.
</details>

---

## 🧮 수치 실험

### 실험 1 — 오일러 vs 리프로그: 에너지 드리프트 비교

```python
import numpy as np
import matplotlib.pyplot as plt

# 조화 진동자: H = p^2/2 + q^2/2, 정확한 주기 = 2π
def energy(q, p):
    return 0.5*p**2 + 0.5*q**2

h = 0.1
N = 2000
t = np.arange(N) * h

# --- 오일러법 ---
q_e, p_e = 1.0, 0.0
E_euler = np.zeros(N)
for i in range(N):
    E_euler[i] = energy(q_e, p_e)
    q_new = q_e + h * p_e
    p_new = p_e - h * q_e
    q_e, p_e = q_new, p_new

# --- 리프로그 (Velocity Verlet) ---
q_l, p_l = 1.0, 0.0
E_leapfrog = np.zeros(N)
for i in range(N):
    E_leapfrog[i] = energy(q_l, p_l)
    p_half = p_l - 0.5*h * q_l       # 반 스텝 p
    q_l = q_l + h * p_half           # 전 스텝 q
    p_l = p_half - 0.5*h * q_l       # 반 스텝 p 완성

# --- 플롯 ---
fig, axes = plt.subplots(2, 1, figsize=(10, 8))

axes[0].plot(t, E_euler - E_euler[0], label='오일러 (나선 발산)', color='red')
axes[0].plot(t, E_leapfrog - E_leapfrog[0], label='리프로그 (유계)', color='blue')
axes[0].axhline(0, color='k', ls='--', lw=0.5)
axes[0].set_ylabel('에너지 편차 ΔE')
axes[0].set_xlabel('시간')
axes[0].legend()
axes[0].set_title('오일러 vs 리프로그 에너지 드리프트 비교')

# 위상공간 경로
q_e_path, p_e_path = [1.0], [0.0]
q_l_path, p_l_path = [1.0], [0.0]
qe, pe = 1.0, 0.0
ql, pl = 1.0, 0.0
for _ in range(200):
    qe_new = qe + h*pe; pe_new = pe - h*qe
    qe, pe = qe_new, pe_new
    q_e_path.append(qe); p_e_path.append(pe)
    ph = pl - 0.5*h*ql; ql = ql + h*ph; pl = ph - 0.5*h*ql
    q_l_path.append(ql); p_l_path.append(pl)

axes[1].plot(q_e_path, p_e_path, label='오일러 (나선)', color='red', alpha=0.7)
axes[1].plot(q_l_path, p_l_path, label='리프로그 (타원)', color='blue', alpha=0.7)
axes[1].set_xlabel('q'); axes[1].set_ylabel('p')
axes[1].legend(); axes[1].set_title('위상공간 경로')
axes[1].set_aspect('equal')

plt.tight_layout()
plt.savefig('symplectic_comparison.png', dpi=150)
plt.show()

print(f"오일러 최종 에너지 편차: {E_euler[-1]-E_euler[0]:.4f}")
print(f"리프로그 최대 에너지 편차: {np.max(np.abs(E_leapfrog-E_leapfrog[0])):.2e}")
```

### 실험 2 — 스텝 크기별 에너지 오차 스케일링

```python
import numpy as np

def leapfrog_energy_error(h, N_periods=50):
    """N_periods 주기 후 리프로그의 최대 에너지 오차"""
    N = int(2*np.pi*N_periods / h)
    q, p = 1.0, 0.0
    E0 = 0.5
    max_err = 0.0
    for _ in range(N):
        p_half = p - 0.5*h*q
        q = q + h*p_half
        p = p_half - 0.5*h*q
        err = abs(0.5*(q**2 + p**2) - E0)
        if err > max_err:
            max_err = err
    return max_err

h_vals = [0.4, 0.2, 0.1, 0.05, 0.025]
errs = [leapfrog_energy_error(h) for h in h_vals]

print("스텝 크기 h | 최대 에너지 오차 | 비율(절반 h)")
for i, (h, e) in enumerate(zip(h_vals, errs)):
    ratio = errs[i-1]/e if i > 0 else '-'
    print(f"  {h:.4f}    |   {e:.2e}         | {ratio if isinstance(ratio,str) else f'{ratio:.1f}x'}")
# 예상: 비율 ≈ 4 (2차 스케일링)
```

---

<div align="center">

[◀ 이전: 세 형식의 비교](./01-three-formalisms-compared.md) · [🏠 README](../README.md) · [다음: N체 시뮬레이션 ▶](./03-nbody-simulation.md)

</div>
