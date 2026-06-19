<div align="center">

# ⚛️ Classical Mechanics Distilled

### $F=ma$ 로 문제를 **푸는 것** 과,

$$F = m\ddot{q} \;\;\xrightarrow{\;\delta S = 0\;}\;\; \frac{d}{dt}\frac{\partial L}{\partial \dot q} - \frac{\partial L}{\partial q} = 0 \;\;\xrightarrow{\;p=\partial L/\partial\dot q\;}\;\; \dot q = \frac{\partial H}{\partial p},\;\; \dot p = -\frac{\partial H}{\partial q}$$

### 같은 운동을 **Newton·Lagrange·Hamilton 세 시선** 으로 보고,

### 각 창문이 *무엇을 드러내는지* 아는 것은 **다르다.**

<br/>

> *"에너지·운동량·각운동량이 보존된다" 고 **외우는 것** 과,*
>
> $$\text{시간 병진} \to E,\qquad \text{공간 병진} \to \vec p,\qquad \text{회전} \to \vec L$$
>
> *그 셋이 *시간·공간·회전 대칭* 에서 뇌터 정리로 **따라 나온다** 는 것을 아는 것은 다르다.*
>
> *케플러 궤도가 닫힌 타원이라는 사실을 **아는 것** 과,*
>
> $$\vec A = \vec p \times \vec L - mk\,\hat r = \text{const} \quad\Longrightarrow\quad SO(4)$$
>
> *그것이 **숨은 대칭 $SO(4)$** (룽게–렌츠 벡터)의 귀결임을 — 왜 타원이 *닫히는지* 를 아는 것은 다르다.*
>
> *포아송 괄호를 기호로 **보는 것** 과,*
>
> $$\{q, p\} = 1 \;\;\xrightarrow{\;\text{양자화}\;}\;\; [\hat q, \hat p] = i\hbar, \qquad \frac{\partial \rho}{\partial t} = \{H, \rho\} \;\;\xrightarrow{\;}\;\; \text{리우빌 → 앙상블}$$
>
> *위상공간·포아송 괄호가 어떻게 *양자역학의 선조* 가 되고, 리우빌 정리가 어떻게 *통계역학의 다리* 가 되는지를 아는 것은 다르다.*
>
> *적분가능계를 **푸는 것** 과,*
>
> $$\text{토러스 위 규칙 운동} \;\;\xrightarrow{\;\text{약한 섭동 (KAM)}\;}\;\; \text{일부 토러스 붕괴} \to \text{카오스의 씨앗}$$
>
> *작용–각 변수가 *언제* 존재하고, 약한 비선형이 *어떻게* 그 토러스를 부수어 결정론에 첫 균열을 내는지를 아는 것은 다르다.*

<br/>

**고전역학은 더 깊은 구조의 그림자다** — 최소작용과 대칭이라는 두 뿌리에서 세 형식이 자라고, 그 위상공간이 양자·통계로, 그 적분가능성의 붕괴가 카오스로 이어진다.

<br/>

**다루는 방법 (형식의 계보순)**

Newton $F=ma$ · 갈릴레이 상대성 · 보존력·퍼텐셜 · 구속과 일반화 좌표 · 달랑베르 원리 · 최소작용 $\delta S=0$ · 오일러–라그랑주 · 순환 좌표 · 라그랑주 승수 · 뇌터 정리(역학) · 야코비 적분 · 비리얼 정리 · 르장드르 변환 · 해밀턴 방정식 · 위상공간 흐름 · 포아송 괄호 · 정준변환 · 해밀턴–야코비 · 리우빌 정리 · 정규모드 · 유효퍼텐셜 · 케플러·룽게–렌츠 $SO(4)$ · 오일러 각·관성텐서 · 오일러 방정식·중간축 정리 · 러더퍼드 산란 · 작용–각 변수 · 단열 불변량 · KAM 정리 · 푸앵카레 단면 · 심플렉틱 적분기 · N체·랴푸노프

<br/>

**핵심 질문**

> **같은 운동을 세 시선으로 보면 무엇이 드러나고, 보존은 어디서 오며, 적분가능성은 언제 무너지는가?** 이 레포는 **"$F=ma$ 에 대입한다"** 를 넘어, 같은 물리를 Newton(힘)·Lagrange(작용)·Hamilton(위상공간) 세 형식으로 잇고 — **최소작용 $\delta S=0$ → 세 형식** · **대칭 → 보존(뇌터)** · **포아송 → 양자, 리우빌 → 통계** · **적분가능성 붕괴 → 카오스** 를 한 줄씩 유도합니다. 운동방정식은 *언제나 작용이나 대칭에서* 끌어내고, 보존은 모두 뇌터로 유도하며, 케플러의 숨은 대칭 $SO(4)$ 까지 보입니다. 그리고 형식이 깨지는 곳(소산·비홀로노믹 구속·비적분가능)에 **새 물리** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L1_고전역학-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![SymPy](https://img.shields.io/badge/SymPy-1.12-3B5526?style=flat-square&logo=sympy&logoColor=white)](https://www.sympy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-38개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-146개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-99개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-114개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

고전역학을 다루는 자료는 대부분 **"$F=ma$ 를 세우고 푼다"** 또는 **"라그랑지안은 $T-V$ 다"** 에서 멈춥니다. 하지만 세 형식이 *왜 같은 운동의 다른 언어* 인지($\delta S=0$ 이라는 공통 뿌리), 보존법칙이 *어디서* 오는지(대칭 → 뇌터), 케플러 궤도가 *왜* 닫히는지(숨은 $SO(4)$), 포아송 괄호가 *왜* 양자 교환자의 선조인지, 적분가능성이 *언제* 무너지는지(KAM) — 이런 "왜" 와 "언제" 는 제대로 설명되지 않습니다.

이 레포는 **고전역학을 두 뿌리(최소작용·대칭)에서 자라는 한 그루 나무** 로 봅니다. 모든 운동방정식에 **작용/라그랑지안 출발 · 대칭 → 보존 · 위상공간 구조 · 깨지는 조건** 을 명시하고, sympy 기호 유도와 scipy 심플렉틱 적분으로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "$F=ma$ 를 세워서 푼다" | **세 형식 한 운동** — Newton(힘·벡터, 구속에 약함) → 최소작용 $\delta S=0$ → Lagrange(작용·일반화 좌표) → 르장드르 변환 → Hamilton(위상공간·1계·대칭). 언제 어느 창문이 이기는지 명시(→ Ch7) $\square$ |
| "라그랑지안은 그냥 $T-V$" | **$\delta S=0$ 에서 유도** — 오일러–라그랑주 방정식이 작용 정류에서 따라 나옴(→ L0 variational 재등장). $L=T-V$ 는 *결과* 이지 정의가 아님. 구속을 좌표 선택으로 흡수 $\square$ |
| "보존법칙은 외운다" | **보존 = 대칭의 그림자** — 시간 병진 → $E$, 공간 병진 → $\vec p$, 회전 → $\vec L$ 을 뇌터 정리로 *직접 유도*. 순환 좌표면 켤레운동량 보존 $\{p_\theta, H\}=0$ (→ L0 symmetry) $\square$ |
| "케플러 궤도는 타원이다" | **숨은 대칭 $SO(4)$** — 룽게–렌츠 벡터 $\vec A = \vec p\times\vec L - mk\hat r$ 가 추가 보존량. 이 *여분 대칭* 이 궤도를 *닫히게* 한다. $1/r$ 퍼텐셜의 우연 아닌 필연 $\square$ |
| "위상공간은 그림 도구" | **위상공간을 진지하게** — 상태=점, 시간발전=벡터장, 에너지 등고선=궤도. 포아송 괄호의 대수 구조, 정준변환=위상공간의 대칭, 심플렉틱 구조 $\square$ |
| "포아송 괄호는 기호다" | **양자의 선조** — $\{q,p\}=1 \xrightarrow{\text{양자화}} [\hat q,\hat p]=i\hbar$. 보존량 판정 $\{f,H\}=0$. 각운동량 대수 $\{L_x,L_y\}=L_z$ 가 교환자 구조 예고(→ L3) $\square$ |
| "리우빌은 부피 보존" | **통계로 가는 다리** — 위상부피가 시간발전에 불변(비압축 흐름). 모양은 변해도 넓이는 불변 → 앙상블·미시→거시의 토대(→ L2) $\square$ |
| "해밀턴–야코비는 고급 기법" | **파동과 입자의 다리** — 작용 $S$ 가 정준변환의 생성함수, $H(q,\partial S/\partial q)+\partial S/\partial t=0$. 이 형식이 슈뢰딩거 방정식을 예고(→ L3) $\square$ |
| "강체는 그냥 회전한다" | **오일러 방정식·중간축 정리** — 관성텐서·주축, 자유 회전의 안정성. 중간 주축 회전이 *불안정* 함을 고유값으로 증명(테니스 라켓 정리) $\square$ |
| "결정론 = 예측 가능" | **적분가능성은 예외** — 작용–각 변수가 존재해야 풀린다. 약한 비선형이 KAM 정리로 토러스를 부수기 시작 → 결정론적 예측불가의 등장(→ chaos) $\square$ |
| 방법 나열 | sympy 로 **라그랑지안 → 운동방정식 자동 도출** · **포아송 대수 $\{L_i,L_j\}=\epsilon_{ijk}L_k$ 검증** · scipy 로 **심플렉틱(leapfrog) vs 오일러 에너지 표류 비교** · **N체 보존량 추적** · **리우빌 면적 보존 시연** · **이중진자 랴푸노프·푸앵카레 단면** 을 직접 구현해 수학적 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L1 (이 레이어) ────────────────┐
[variational-principles]──┤                                                │
   최소작용·δS=0 토대      │     ⚛️  Classical Mechanics Distilled         │
[symmetry-conservation]───┤   "같은 운동, 세 시선 — 힘·작용·위상공간"      │
   뇌터 정리(보존=대칭)    │   "보존은 대칭의 그림자, 고전은 더 깊은 그림자" │
[approximation-perturb.]──┤                                                │
   섭동·KAM·작은 진동      └────────────────────────┬───────────────────────┘
                                                   │  위상공간·대칭·적분가능성의 붕괴
        ┌──────────────────────────────────────────┼─────────────────────────────────┐
        ▼                       ▼                   ▼                  ▼               ▼
[L1 oscillations·chaos]  [L2 statmech·arrow]  [L3 quantum]      [L4 GR]         [L6 syntheses]
 정규모드·KAM·해밀턴카오스 리우빌→앙상블·에르고드  포아송→교환자       측지선·천체역학    least-action-everywhere
 적분가능성 붕괴          위상공간 혼합→비가역      해밀턴야코비→슈뢰딩거  산란            symmetry-everywhere
```

> ⚠️ **선행 학습 (L0)**: 이 레포는 **variational-principles-distilled** (최소작용·오일러–라그랑주·해밀턴 형식의 토대) 와 **symmetry-conservation-distilled** (뇌터 정리, 보존=대칭) 를 **필수** 로 전제합니다. 섭동·작은 진동·KAM 의 수학은 **approximation-perturbation-distilled** 와 교차하지만 본문은 자족적으로 전개됩니다.

> 🤝 **L1 내부 시너지**: **oscillations-waves-distilled** (작은 진동·정규모드는 이 레포의 평형 근처 전개), **chaos-distilled** (적분가능성의 붕괴·해밀턴 카오스), **classical-field-theory-distilled** (이산 입자 → 연속 장으로의 일반화) 와 형제 관계입니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 4 의 리우빌 정리는 **L2 statistical-mechanics** 의 앙상블·**arrow-of-time** 의 위상공간 혼합으로, Chapter 4 의 포아송 괄호·해밀턴–야코비는 **L3 quantum-mechanics** 의 교환자·슈뢰딩거로, Chapter 5 의 중심력·산란은 **L4 general-relativity** 의 측지선·천체역학으로, 그리고 두 뿌리(최소작용·대칭)는 **L6 least-action-everywhere · symmetry-everywhere** 에서 *회수* 됩니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **KAM 정리의 엄밀한 증명**, **양자–고전 대응의 완전한 기초**, **비적분계의 일반 이론** — 는 여전히 **진행 중인 수학·물리 영역** 입니다. 레포는 "정답" 이 아니라 **"세 형식의 통일과 그것이 깨지는 경계의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-뉴턴의_세계와_한계-6366f1?style=for-the-badge)](./ch1-newton/01-laws-of-motion-revisited.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-라그랑주_역학-6366f1?style=for-the-badge)](./ch2-lagrangian/01-generalized-coordinates.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-대칭과_보존-6366f1?style=for-the-badge)](./ch3-symmetry/01-noether-theorem.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-해밀턴_역학-6366f1?style=for-the-badge)](./ch4-hamiltonian/01-legendre-transform.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-진동·강체·중심력-6366f1?style=for-the-badge)](./ch5-oscillation-rigid-central/01-small-oscillations-normal-modes.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-적분가능성과_너머-6366f1?style=for-the-badge)](./ch6-integrability/01-integrable-systems.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis/01-three-formalisms-compared.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 38개 문서**

<br/>

### 🔹 Chapter 1: 뉴턴의 세계와 그 한계

> **핵심 질문:** $F=ma$ 에서 무엇이 *정의* 이고 무엇이 *물리* 인가? 관성계는 왜 동등하고(갈릴레이 상대성), 가속계의 관성력은 어디서 오는가? 보존력의 조건($\nabla\times\vec F=0$)과 퍼텐셜의 존재는? 뉴턴 형식이 *왜* 구속 앞에서 번거로워지고, 그것이 라그랑주를 부르는가? 초기조건+법칙=미래라는 라플라스의 약속을 카오스는 어떻게 무너뜨리는가?

<details>
<summary><b>운동의 법칙 재검토부터 라플라스의 악마까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 운동의 법칙 재검토](./ch1-newton/01-laws-of-motion-revisited.md) | **무엇이 정의·무엇이 물리** — 관성·$F=ma$·작용반작용의 진짜 내용. 제1법칙은 관성계의 *정의*, 제2법칙이 동역학. 세 형식 나무의 뿌리 진단 |
| [02. 관성계와 갈릴레이 상대성](./ch1-newton/02-inertial-frames-galilean.md) | **절대공간 논쟁** — 관성계의 동등성, 갈릴레이 변환. 가속계의 관성력(원심·코리올리)을 좌표 변환으로 유도. 등가원리 예고(→ L0 symmetry, → L4) $\square$ |
| [03. 힘과 퍼텐셜](./ch1-newton/03-force-and-potential.md) | **보존력의 조건** — $\nabla\times\vec F=0 \Leftrightarrow \vec F=-\nabla V$, 퍼텐셜의 존재. 일–에너지 정리, 경로 독립성. 작용으로 가는 첫 다리 $\square$ |
| [04. 구속과 좌표의 저주](./ch1-newton/04-constraints-coordinate-curse.md) | **뉴턴이 번거로워지는 곳** — 구속력이 미지수로 들어오는 문제. 홀로노믹 vs 비홀로노믹. 라그랑주가 필요한 *동기*. 좌표 선택의 자유 예고 |
| [05. 결정론과 라플라스의 악마](./ch1-newton/05-determinism-laplace-demon.md) | **초기조건+법칙=미래?** — 결정론의 약속과 그 한계. 초기조건 민감성이 무너뜨릴 예측(→ chaos). 결정론 ≠ 예측가능의 첫 예고 |

</details>

<br/>

### 🔹 Chapter 2: 라그랑주 역학

> **핵심 질문:** 구속을 좌표 선택으로 흡수하는 일반화 좌표와 배위공간이란? 달랑베르 원리(가상일)는 어떻게 구속력을 소거하는가? $\delta S=0$ 에서 오일러–라그랑주가 *어떻게* 따라 나오고 $L=T-V$ 가 회복되는가? 순환 좌표가 왜 보존량을 낳고(→ 뇌터 예고), 라그랑주 승수는 구속력을 *어떻게 복원* 하는가?

<details>
<summary><b>일반화 좌표부터 라그랑주 실전까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 일반화 좌표와 자유도](./ch2-lagrangian/01-generalized-coordinates.md) | **구속을 좌표로 흡수** — $3N$ 좌표 − 구속 = 자유도. 배위공간(configuration space) $q_i$. 좌표 선택의 자유가 뉴턴의 번거로움을 푸는 열쇠 $\square$ |
| [02. 달랑베르 원리](./ch2-lagrangian/02-dalembert-principle.md) | **가상일·구속력 소거** — $\sum(\vec F_i - \dot{\vec p}_i)\cdot\delta\vec r_i=0$. 구속력은 가상변위에 수직 → 소거. 라그랑주 방정식으로 가는 또 다른 길 $\square$ |
| [03. 최소작용에서 라그랑주로](./ch2-lagrangian/03-least-action-to-lagrange.md) | **$\delta S=0 \Rightarrow$ 오일러–라그랑주** — $S=\int L\,dt$ 정류 → $\frac{d}{dt}\frac{\partial L}{\partial\dot q}-\frac{\partial L}{\partial q}=0$ (→ L0 variational 재등장). $L=T-V$ 의 회복 $\square$ |
| [04. 순환 좌표와 보존량](./ch2-lagrangian/04-cyclic-coordinates.md) | **켤레운동량 보존** — $L$ 이 $q_k$ 를 명시적으로 모르면 $p_k=\partial L/\partial\dot q_k=$ const. 대칭 → 보존의 첫 맛(→ L0 symmetry, → Ch3) $\square$ |
| [05. 라그랑주 승수와 구속력](./ch2-lagrangian/05-lagrange-multipliers.md) | **구속력을 복원** — 승수 $\lambda$ 로 장력·수직항력 계산. 구속을 살린 채 변분. 비홀로노믹 구속의 처리와 한계 $\square$ |
| [06. 라그랑주 역학 실전](./ch2-lagrangian/06-lagrangian-in-practice.md) | **운동방정식 유도** — 이중진자·구면진자·회전계. sympy 로 $L$ 입력 → EL 방정식 자동. 뉴턴 대비 압도적 간결함 시연 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 대칭성과 보존 — 뇌터의 역학판

> **핵심 질문:** 연속 대칭이 *어떻게* 보존량을 낳는가 — 시간/공간/회전 세 보존을 직접 유도? $L$ 이 시간을 명시적으로 모를 때 보존되는 야코비 적분과 에너지의 구분은? 병진·회전 대칭이 운동량·각운동량으로 직결되는 메커니즘은? 갈릴레이 부스트가 낳는 보존량, 스케일링 대칭과 비리얼 정리는?

<details>
<summary><b>뇌터 정리부터 비리얼 정리까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 뇌터 정리 (역학)](./ch3-symmetry/01-noether-theorem.md) | **연속 대칭 → 보존량** — $L$ 의 불변성 $\delta L=0$ → 보존 전류. 시간/공간/회전 대칭에서 $E,\vec p,\vec L$ 을 *한 정리* 로 유도(→ L0 symmetry 역학판) $\square$ |
| [02. 에너지 보존의 조건](./ch3-symmetry/02-energy-conservation.md) | **야코비 적분 vs 에너지** — $L$ 이 $t$ 를 명시적으로 모를 때 $h=\sum\dot q_i p_i - L$ 보존. $h=E$ 인 조건(스클러로노믹). 회전계에서 둘의 분리 $\square$ |
| [03. 운동량·각운동량](./ch3-symmetry/03-momentum-angular-momentum.md) | **병진·회전의 직접 귀결** — 공간 병진 대칭 → $\vec p$, 회전 대칭 → $\vec L$. 중심력에서 각운동량 보존 → 평면 운동·면적속도 일정(케플러 2법칙) $\square$ |
| [04. 갈릴레이 군과 추가 보존량](./ch3-symmetry/04-galilean-group.md) | **부스트의 보존량** — 갈릴레이 군의 10 생성원. 부스트 → 질량중심 등속 운동 $\vec G=\vec P t - M\vec R=$ const. 군 구조와 보존의 대응 $\square$ |
| [05. 스케일링 대칭과 비리얼 정리](./ch3-symmetry/05-scaling-virial.md) | **차원·스케일 논증** — 동차 퍼텐셜의 스케일링(→ L0 dimensional). 비리얼 $2\langle T\rangle = n\langle V\rangle$ 유도. 시간 평균과 통계역학 다리(→ L2) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 해밀턴 역학과 위상공간

> **핵심 질문:** 르장드르 변환은 $L(q,\dot q)$ 를 *어떻게* $H(q,p)$ 로 바꾸는가? 위상공간에서 상태=점, 시간발전=벡터장이라는 기하는? 포아송 괄호의 대수 구조와 보존량 판정 $\{f,H\}=0$, 양자 교환자의 선조됨은? 정준변환=위상공간의 대칭, 해밀턴–야코비=작용이 생성함수, 리우빌=위상부피 보존이 어떻게 양자·통계로 이어지는가?

<details>
<summary><b>르장드르 변환부터 리우빌 정리까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 르장드르 변환](./ch4-hamiltonian/01-legendre-transform.md) | **$L \to H$** — $p=\partial L/\partial\dot q$, $H=\sum p\dot q - L$. 변환의 기하(접선 ↔ 점). 정보 손실 없는 쌍대(→ L0 variational) $\square$ |
| [02. 해밀턴 방정식과 위상공간 흐름](./ch4-hamiltonian/02-hamilton-equations-phase-flow.md) | **1계 대칭 방정식** — $\dot q=\partial H/\partial p,\ \dot p=-\partial H/\partial q$. 상태=점, 시간발전=벡터장. 에너지 등고선=궤도, 흐름의 기하학 $\square$ |
| [03. 포아송 괄호](./ch4-hamiltonian/03-poisson-brackets.md) | **대수 구조** — $\{f,g\}=\sum(\partial_q f\partial_p g - \partial_p f\partial_q g)$. 보존 판정 $\{f,H\}=0$. $\{q,p\}=1,\ \{L_i,L_j\}=\epsilon_{ijk}L_k$ → 교환자 선조(→ L3) $\square$ |
| [04. 정준변환](./ch4-hamiltonian/04-canonical-transformations.md) | **위상공간의 대칭** — 심플렉틱 구조를 보존하는 변환, 생성함수 $F_1\dots F_4$. 좌표의 자유와 불변량. 작용–각 변수로 가는 길 $\square$ |
| [05. 해밀턴–야코비 이론](./ch4-hamiltonian/05-hamilton-jacobi.md) | **작용이 생성함수** — $H(q,\partial S/\partial q)+\partial_t S=0$. 파동과 입자의 다리, 등위면=파면. 슈뢰딩거 방정식의 예고(→ L3) $\square$ |
| [06. 리우빌 정리](./ch4-hamiltonian/06-liouville-theorem.md) | **위상부피 보존** — $\frac{d\rho}{dt}=0$, 비압축 흐름($\nabla\cdot\dot{\vec x}=0$). 모양은 변해도 넓이 불변. 앙상블·통계역학 다리(→ L2) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 진동·강체·중심력

> **핵심 질문:** 평형 근처 2차 전개가 어떻게 정규모드 고유값 문제가 되는가? 중심력의 유효퍼텐셜·궤도 방정식, 케플러 문제의 완전 해는? 케플러 궤도가 *왜* 닫히는가 — 룽게–렌츠와 숨은 $SO(4)$? 강체의 오일러 각·관성텐서·오일러 방정식, 자유 회전의 안정성(중간축 정리)은? 산란 단면적이 미시 상호작용을 어떻게 거시 관측으로 잇는가?

<details>
<summary><b>작은 진동부터 산란까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 작은 진동과 정규모드](./ch5-oscillation-rigid-central/01-small-oscillations-normal-modes.md) | **평형 근처 2차 전개** — $L\approx\frac12\dot q^T T\dot q - \frac12 q^T V q$. 일반화 고유값 $V\vec a=\omega^2 T\vec a$. 연성 진동·정규모드(→ oscillations-waves) $\square$ |
| [02. 중심력 문제](./ch5-oscillation-rigid-central/02-central-force.md) | **유효퍼텐셜** — $V_{\rm eff}=V(r)+\frac{L^2}{2mr^2}$. 궤도 방정식 $\frac{d^2u}{d\theta^2}+u=-\frac{m}{L^2 u^2}F$. 케플러 문제 완전 해 $\square$ |
| [03. 케플러와 룽게–렌츠](./ch5-oscillation-rigid-central/03-kepler-runge-lenz.md) | **숨은 대칭 $SO(4)$** — $\vec A=\vec p\times\vec L - mk\hat r=$ const. *왜* 타원이 닫히나 — 여분 보존 벡터의 귀결. $1/r$ 의 특별함(→ L0 symmetry 심화) $\square$ |
| [04. 강체 운동학](./ch5-oscillation-rigid-central/04-rigid-body-kinematics.md) | **오일러 각·관성텐서** — 각속도 $\vec\omega$, 관성텐서 $I_{ij}$ 와 주축. 회전의 기하, 몸체틀 vs 공간틀. 대각화로 주관성모멘트 $\square$ |
| [05. 강체 동역학](./ch5-oscillation-rigid-central/05-rigid-body-dynamics.md) | **오일러 방정식·중간축 정리** — $I_i\dot\omega_i+\epsilon_{ijk}\omega_j\omega_k I_k=N_i$. 팽이의 세차·장동. 중간 주축 회전 불안정(테니스 라켓 정리)을 고유값으로 증명 $\square$ |
| [06. 산란](./ch5-oscillation-rigid-central/06-scattering.md) | **미시 → 거시** — 충돌·러더퍼드 산란, 충격변수 → 산란각. 미분 단면적 $d\sigma/d\Omega$. 상호작용을 관측가능으로 환산(→ L3, L4) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 적분가능성과 그 너머

> **핵심 질문:** 작용–각 변수가 *언제* 존재하고, 왜 어떤 계는 토러스 위 규칙 운동으로 풀리는가? 천천히 변하는 계에서 단열 불변량(작용)은 어떻게 보존되는가? 약한 비선형 섭동이 KAM 정리로 토러스를 *어떻게* 부수기 시작하는가? 비적분계의 푸앵카레 단면이 보여주는 결정론적 예측불가, 그리고 진폭 의존 진동수(다중 스케일의 역학적 사례)는?

<details>
<summary><b>적분가능계부터 비선형 진동까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 적분가능계](./ch6-integrability/01-integrable-systems.md) | **작용–각 변수** — $N$ 개 독립 보존량 → 토러스 위 준주기 운동. $I_k=\frac{1}{2\pi}\oint p\,dq$, $\dot\theta_k=\omega_k$. *왜* 어떤 계는 풀리나(리우빌–아놀트) $\square$ |
| [02. 단열 불변량](./ch6-integrability/02-adiabatic-invariants.md) | **천천히 변하는 계** — 진자 길이가 서서히 변할 때 $I=\oint p\,dq$ 가 단열 보존. $E/\omega$ 일정. 작용의 단열 보존 증명(→ L3 양자 예고) $\square$ |
| [03. 섭동과 KAM 정리](./ch6-integrability/03-perturbation-kam.md) | **토러스의 운명** — 약한 비선형 $H=H_0+\epsilon H_1$. 작은 분모·공명 → 섭동급수 발산. KAM: 무리수 토러스는 *살아남고* 공명 토러스는 부서짐(→ L0 approximation, → chaos) $\square$ |
| [04. 카오스의 문턱](./ch6-integrability/04-threshold-of-chaos.md) | **비적분계** — 푸앵카레 단면으로 규칙/카오스 영역 시각화. 이중진자·헤논–하일레스. 결정론적 예측불가의 등장, 랴푸노프 지수(→ chaos) $\square$ |
| [05. 비선형 진동](./ch6-integrability/05-nonlinear-oscillations.md) | **진폭 의존 진동수** — 영년항·다중 스케일의 역학적 사례. $\omega(A)$, anharmonicity. 약한 비선형이 만드는 주파수 이동(→ L0 approximation) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** Newton/Lagrange/Hamilton — *언제 무엇을* 쓰는가, 같은 물리 다른 창문의 총정리는? 에너지·위상공간 구조를 지키는 심플렉틱 적분기는 단순 오일러와 *어떻게* 다른가? N체 시뮬레이션에서 보존량을 추적하고 카오스를 랴푸노프로 진단하는 법은? 포아송 → 교환자, 해밀턴–야코비 → 슈뢰딩거의 고전→양자 다리는? 그리고 종합 — 최소작용·대칭이라는 두 뿌리?

<details>
<summary><b>세 형식 비교부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·형식·검증 |
|------|---------------------|
| [01. 세 형식의 비교](./ch7-synthesis/01-three-formalisms-compared.md) | **언제 무엇을 쓰나** — Newton(직관·구속 약함)·Lagrange(구속 강함·대칭)·Hamilton(위상공간·보존·양자 다리). 같은 이중진자를 세 형식으로 푼 총정리 $\square$ |
| [02. 심플렉틱 적분기](./ch7-synthesis/02-symplectic-integrators.md) | **구조 보존 수치적분** — leapfrog(velocity Verlet) vs 오일러. 오일러는 에너지 표류, 심플렉틱은 장기 보존. 위상공간 면적 보존을 코드로(Python) $\square$ |
| [03. N체 시뮬레이션](./ch7-synthesis/03-nbody-simulation.md) | **보존량 추적·카오스 진단** — 중심력 N체에서 $E,\vec P,\vec L$ 의 기계오차 수준 유지. 최대 랴푸노프 지수, 안정성 분석(Python) $\square$ |
| [04. 고전 → 양자 다리](./ch7-synthesis/04-classical-to-quantum.md) | **대응원리** — 포아송 $\{q,p\}=1 \to$ 교환자 $[\hat q,\hat p]=i\hbar$, 해밀턴–야코비 $\to$ 슈뢰딩거. WKB·반고전 극한(→ L3) $\square$ |
| [05. 종합](./ch7-synthesis/05-synthesis.md) | **두 뿌리의 회수** — "같은 운동, 세 시선" 의 통합. 최소작용·대칭이 모든 것을 안내. L1 의 종착, L2·L3·L4·L6 으로의 발사대(→ L6) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch2-03 의 $\delta S=0 \Rightarrow$ 오일러–라그랑주 유도를 sympy 변분으로 명시, Ch3-01 의 뇌터 정리를 시간/공간/회전 세 대칭에서 $E,\vec p,\vec L$ 일괄 도출로 통합, Ch4-03 의 각운동량 포아송 대수 $\{L_i,L_j\}=\epsilon_{ijk}L_k$ 를 sympy 로 자동 검증, Ch5-03 의 룽게–렌츠 보존을 $\{A_i,H\}=0$ 직접 계산으로 보강, Ch6-03 의 작은 분모·KAM 을 섭동급수 발산으로 시각화, Ch7-02 의 심플렉틱 vs 오일러 에너지 표류를 장시간 적분으로 재현, Ch7-03 의 N체 보존량 추적을 기계오차 수준으로 측정 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 38개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 운동을, 어떤 형식으로, 무엇을 드러내려 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 역학 구조가 작동하는 물리 장면 |
| 3 | 🔍 **직관의 함정** | "힘만이 실재"·"보존은 공리" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **$\delta S=0$ 또는 대칭에서 운동방정식·보존량을 끌어낸다** |
| 5 | 🧪 **실험·관측 증거** | 궤도·세차·산란 단면적 등 실측 확인 |
| 6 | 🔬 **경계** | 형식이 깨지는 곳 (소산·비홀로노믹 구속·비적분가능) |
| 7 | 🧬 **횡단 원리** | 최소작용·대칭이 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(통계·양자·우주)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 이 역학이 내놓는 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 어떤 작용/대칭에서 무엇이 나오나
🔬 Boundary  — 형식이 깨지는 조건: 소산 · 비홀로노믹 · 카오스
🪜 Emergence — 위 레이어에서 같은 구조가 낳는 것 + 검증 실험
```

> 📚 **연습문제 총 114개** (38 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 진자 EL 방정식 손 유도부터 뇌터 전류, 포아송 대수, 룽게–렌츠 보존, 작용–각 변수, KAM 작은 분모, 심플렉틱 적분기 설계까지 단계적 심화.
>
> 🧮 **수치 실험 총 99개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + **sympy** + matplotlib. 라그랑지안 기호 유도 · 심플렉틱 vs 오일러 · 포아송 대수 검증 · N체 보존량 추적 · 리우빌 면적 보존 · 푸앵카레 단면 · 랴푸노프 진단. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **sympy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **오일러–라그랑주** | $\delta S=0 \Rightarrow \frac{d}{dt}\frac{\partial L}{\partial\dot q}-\frac{\partial L}{\partial q}=0$ | [Ch2-03](./ch2-lagrangian/03-least-action-to-lagrange.md) |
| **순환 좌표 보존** | $\partial L/\partial q_k=0 \Rightarrow p_k=$ const | [Ch2-04](./ch2-lagrangian/04-cyclic-coordinates.md) |
| **뇌터 정리(역학)** | 시간/공간/회전 대칭 → $E,\vec p,\vec L$ 일괄 유도 | [Ch3-01](./ch3-symmetry/01-noether-theorem.md) |
| **야코비 적분** | $h=\sum\dot q p - L$ 보존, $h=E$ 의 조건 | [Ch3-02](./ch3-symmetry/02-energy-conservation.md) |
| **비리얼 정리** | $2\langle T\rangle = n\langle V\rangle$ (동차 $V$) | [Ch3-05](./ch3-symmetry/05-scaling-virial.md) |
| **해밀턴 방정식** | $\dot q=\partial_p H,\ \dot p=-\partial_q H$ | [Ch4-02](./ch4-hamiltonian/02-hamilton-equations-phase-flow.md) |
| **각운동량 대수** | $\{L_i,L_j\}=\epsilon_{ijk}L_k$ — 교환자 선조 | [Ch4-03](./ch4-hamiltonian/03-poisson-brackets.md) |
| **해밀턴–야코비** | $H(q,\partial_q S)+\partial_t S=0$ — 슈뢰딩거 다리 | [Ch4-05](./ch4-hamiltonian/05-hamilton-jacobi.md) |
| **리우빌 정리** | $d\rho/dt=0$, 위상부피 보존 | [Ch4-06](./ch4-hamiltonian/06-liouville-theorem.md) |
| **정규모드** | $V\vec a=\omega^2 T\vec a$ — 일반화 고유값 | [Ch5-01](./ch5-oscillation-rigid-central/01-small-oscillations-normal-modes.md) |
| **룽게–렌츠 $SO(4)$** | $\vec A=\vec p\times\vec L-mk\hat r=$ const → 닫힌 궤도 | [Ch5-03](./ch5-oscillation-rigid-central/03-kepler-runge-lenz.md) |
| **중간축 정리** | 중간 주축 회전 불안정 (고유값 부호) | [Ch5-05](./ch5-oscillation-rigid-central/05-rigid-body-dynamics.md) |
| **러더퍼드 단면적** | $d\sigma/d\Omega=(k/4E)^2\csc^4(\theta/2)$ | [Ch5-06](./ch5-oscillation-rigid-central/06-scattering.md) |
| **작용–각 변수** | $I_k=\frac1{2\pi}\oint p\,dq$, $\dot\theta_k=\omega_k$ | [Ch6-01](./ch6-integrability/01-integrable-systems.md) |
| **단열 불변량** | $I=\oint p\,dq$ 단열 보존, $E/\omega$ 일정 | [Ch6-02](./ch6-integrability/02-adiabatic-invariants.md) |
| **KAM 작은 분모** | 공명 → 섭동급수 발산, 무리수 토러스 생존 | [Ch6-03](./ch6-integrability/03-perturbation-kam.md) |
| **심플렉틱 보존** | leapfrog 에너지 장기 보존 vs 오일러 표류 | [Ch7-02](./ch7-synthesis/02-symplectic-integrators.md) |
| **고전→양자** | $\{q,p\}=1 \to [\hat q,\hat p]=i\hbar$ | [Ch7-04](./ch7-synthesis/04-classical-to-quantum.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 뉴턴의 세계와 한계 | 5 | 14 | 12 | 15 |
> | Ch2 라그랑주 역학 | 6 | 13 | 16 | 18 |
> | Ch3 대칭과 보존 | 5 | 34 | 12 | 15 |
> | Ch4 해밀턴 역학·위상공간 | 6 | 30 | 18 | 18 |
> | Ch5 진동·강체·중심력 | 6 | 17 | 18 | 18 |
> | Ch6 적분가능성과 너머 | 5 | 16 | 13 | 15 |
> | Ch7 종합·계산 | 5 | 22 | 10 | 15 |
> | **합계** | **38** | **146** | **99** | **114** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **114개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **99개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 sympy/numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
sympy==1.12
matplotlib==3.8.0
mpmath==1.3.0      # 고정밀 궤도·세차 평가
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 sympy==1.12 matplotlib==3.8.0 \
            mpmath==1.3.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 라그랑지안 → 운동방정식, 심플렉틱 vs 오일러 (Ch2-06, Ch7-02)
import numpy as np
import sympy as sp
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ── (a) sympy 로 라그랑지안에서 오일러–라그랑주 자동 도출 (단진자)
t = sp.symbols('t')
m, l, g = sp.symbols('m l g', positive=True)
th = sp.Function('theta')
L = sp.Rational(1, 2)*m*l**2*sp.diff(th(t), t)**2 + m*g*l*sp.cos(th(t))
EL = sp.diff(sp.diff(L, sp.diff(th(t), t)), t) - sp.diff(L, th(t))
print("EL:", sp.simplify(EL))          # → m l² θ'' + m g l sinθ = 0

# ── (b) 심플렉틱 적분기(leapfrog) vs 단순 오일러 — 에너지 보존 비교
def leapfrog(x, v, accel, dt, N):
    xs, Es = [], []
    for _ in range(N):
        v = v + 0.5*dt*accel(x)
        x = x + dt*v
        v = v + 0.5*dt*accel(x)
        xs.append(x); Es.append(0.5*v*v + 0.5*x*x)   # 조화진동자 E
    return np.array(xs), np.array(Es)

def euler(x, v, accel, dt, N):
    xs, Es = [], []
    for _ in range(N):
        a = accel(x)
        x, v = x + dt*v, v + dt*a
        xs.append(x); Es.append(0.5*v*v + 0.5*x*x)
    return np.array(xs), np.array(Es)

accel = lambda x: -x                    # ẍ = -x
_, E_lf = leapfrog(1.0, 0.0, accel, 0.1, 2000)
_, E_eu = euler(1.0, 0.0, accel, 0.1, 2000)
plt.figure(figsize=(11, 5))
plt.plot(E_eu, label='Euler — 에너지 표류 (구조 미보존)')
plt.plot(E_lf, label='Leapfrog — 장기 보존 (심플렉틱)')
plt.xlabel('step'); plt.ylabel('E'); plt.legend(); plt.grid(alpha=0.3)
plt.title('심플렉틱 vs 오일러: 위상공간 구조 보존의 차이')
plt.show()

# ─────────────────────────────────────────────
# 대표 실험 ② — 포아송 각운동량 대수 (Ch4-03)
#   {L_x, L_y} = L_z 등 sympy 로 직접 계산 → 양자 교환자 [L_x,L_y]=iℏL_z 예고
#
# 대표 실험 ③ — N체 보존량 추적 (Ch7-03)
#   중심력 N체에서 E·총운동량·각운동량이 기계오차 수준 유지됨을 측정
#
# 대표 실험 ④ — 리우빌 정리 (Ch4-06)
#   위상공간의 작은 점 구름을 시간발전 → 모양은 변해도 면적(부피) 불변
#
# 대표 실험 ⑤ — 이중진자 카오스 (Ch6-04)
#   두 근접 초기조건의 분리율(최대 랴푸노프) + 푸앵카레 단면 시각화
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "세 형식의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  운동의 법칙 재검토
       Ch1-04  구속과 좌표의 저주
Day 2  Ch2-03  최소작용에서 라그랑주로
       Ch2-04  순환 좌표와 보존량
Day 3  Ch3-01  뇌터 정리(역학)
       Ch3-03  운동량·각운동량
Day 4  Ch4-02  해밀턴 방정식과 위상공간 흐름
       Ch4-03  포아송 괄호
Day 5  Ch5-02  중심력 문제
       Ch5-03  케플러와 룽게–렌츠
Day 6  Ch6-01  적분가능계
       Ch6-04  카오스의 문턱
Day 7  Ch7-01  세 형식의 비교
       Ch7-04  고전 → 양자 다리
```

</details>

<details>
<summary><b>🟡 "라그랑주·해밀턴의 증명을 정복한다" — 이론 집중 (2주, 약 24~28시간)</b></summary>

<br/>

```
1주차 — 뉴턴·라그랑주·대칭
  Day 1  Ch1 전체            정의 vs 물리 + 갈릴레이 + 구속
  Day 2  Ch2-01~03           일반화 좌표 + 달랑베르 + δS=0
  Day 3  Ch2-04~06           순환 좌표 + 승수 + 실전
  Day 4  Ch3-01~02           뇌터 + 야코비 적분
  Day 5  Ch3-03~05           운동량·각운동량 + 갈릴레이 군 + 비리얼

2주차 — 해밀턴·진동·강체·적분가능성
  Day 1  Ch4-01~03           르장드르 + 해밀턴 방정식 + 포아송
  Day 2  Ch4-04~06           정준변환 + 해밀턴–야코비 + 리우빌
  Day 3  Ch5-01~03           정규모드 + 중심력 + 룽게–렌츠
  Day 4  Ch5-04~06           강체 운동학·동역학 + 산란
  Day 5  Ch6 + Ch7           적분가능성·KAM + 종합·계산
```

</details>

<details>
<summary><b>🔴 "고전역학을 완전 정복한다" — 전체 정복 (7주, 약 38~48시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 뉴턴의 세계와 한계
        → 무엇이 정의·무엇이 물리 구분
        → 가속계 관성력 좌표 변환 손 유도
        → 구속이 뉴턴을 번거롭게 하는 이유 분석

2주차  Chapter 2 — 라그랑주 역학
        → δS=0 → 오일러–라그랑주 변분 손 유도
        → 이중진자 EL 방정식 sympy 자동 도출
        → 순환 좌표 → 켤레운동량 보존 증명

3주차  Chapter 3 — 대칭과 보존
        → 뇌터 정리로 E·p·L 일괄 유도
        → 야코비 적분 vs 에너지 구분
        → 비리얼 정리 2⟨T⟩=n⟨V⟩ 손 유도

4주차  Chapter 4 — 해밀턴 역학·위상공간
        → 르장드르 변환의 기하
        → 각운동량 포아송 대수 sympy 검증
        → 해밀턴–야코비 → 슈뢰딩거 다리 + 리우빌

5주차  Chapter 5 — 진동·강체·중심력
        → 정규모드 일반화 고유값 손 계산
        → 룽게–렌츠 보존 {A,H}=0 직접 증명
        → 오일러 방정식 + 중간축 정리 안정성

6주차  Chapter 6 — 적분가능성과 너머
        → 작용–각 변수 손 구성
        → 단열 불변량 E/ω 보존 증명
        → KAM 작은 분모 + 푸앵카레 단면 카오스

7주차  Chapter 7 — 종합·계산
        → 심플렉틱 적분기 설계 + 에너지 표류 측정
        → N체 보존량 추적 + 랴푸노프 진단
        → 포아송→교환자 + "같은 운동, 세 시선" 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [variational-principles-distilled](https://github.com/iq-ai-lab) | 최소작용 · 오일러–라그랑주 · 해밀턴 형식 | **Ch2-03, Ch4-01** (δS=0·르장드르) — **필수 선행 (L0)** |
| [symmetry-conservation-distilled](https://github.com/iq-ai-lab) | 뇌터 정리 · 보존=대칭 | **Ch3 전체, Ch5-03** (뇌터·룽게–렌츠) — **필수 선행 (L0)** |
| [dimensional-scaling-distilled](https://github.com/iq-ai-lab) | 무차원화 · 스케일링 · 비리얼 | **Ch3-05** (스케일링·비리얼) — 선행 (L0) |
| [approximation-perturbation-distilled](https://github.com/iq-ai-lab) | 섭동 · 다중 스케일 · KAM | **Ch6-03·05** (KAM·비선형 진동) — 선행 (L0) |
| [oscillations-waves-distilled](https://github.com/iq-ai-lab) | 정규모드 · 공명 · 파동 | **Ch5-01, Ch6-05** (작은 진동) — 시너지 (L1) |
| [chaos-distilled](https://github.com/iq-ai-lab) | 해밀턴 카오스 · 푸앵카레 단면 | **Ch6-03·04** (KAM·카오스 문턱) — 시너지 (L1) |
| [classical-field-theory-distilled](https://github.com/iq-ai-lab) | 이산 → 연속 장 일반화 | **Ch2-03, Ch3-01** (작용·뇌터) — 시너지 (L1) |
| [statistical-mechanics-distilled](https://github.com/iq-ai-lab) | 리우빌 → 앙상블 · 미시→거시 | **Ch4-06, Ch3-05** (리우빌·비리얼) — 창발 (L2) |
| [arrow-of-time-distilled](https://github.com/iq-ai-lab) | 에르고드성 · 위상공간 혼합 | **Ch4-06, Ch6-04** (리우빌·카오스) — 창발 (L2) |
| [quantum-mechanics-distilled](https://github.com/iq-ai-lab) | 포아송→교환자 · 해밀턴–야코비→슈뢰딩거 | **Ch4-03·05, Ch7-04** (포아송·HJ) — 창발 (L3) |
| [general-relativity-distilled](https://github.com/iq-ai-lab) | 측지선·작용 · 천체역학·산란 | **Ch5-06, Ch1-02** (산란·관성계) — 창발 (L4) |
| [least-action-everywhere](https://github.com/iq-ai-lab) | 최소작용의 회수 | **Ch2-03, Ch7-05** (작용·종합) — 종합 (L6) |
| [symmetry-everywhere](https://github.com/iq-ai-lab) | 대칭의 회수 | **Ch3 전체, Ch7-05** (뇌터·종합) — 종합 (L6) |

> 💡 이 레포는 **"같은 운동을 세 시선으로 보고, 보존을 대칭에서 유도하며, 적분가능성의 붕괴까지 본다"** 에 집중합니다. L0 의 **variational-principles**(최소작용)와 **symmetry-conservation**(뇌터)을 먼저 익히면 Chapter 2(라그랑주)·Chapter 3(대칭)이 자연스럽습니다. 그리고 이 레포에서 만난 포아송 괄호·리우빌·KAM 은 위 레이어(**L2 statistical-mechanics · L3 quantum-mechanics · L4 general-relativity · L6 syntheses**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 역학의 고전
- **Mechanics** (Landau & Lifshitz, Vol.1, 1976) — 최소작용에서 역학 전체를 유도하는 정전, *이 레포의 영혼*
- **Classical Mechanics** (Goldstein, Poole & Safko, 2002) — 라그랑주·해밀턴·강체의 표준
- **Classical Dynamics of Particles and Systems** (Marion & Thornton, 2003) — 친절한 표준 교재
- **The Variational Principles of Mechanics** (Lanczos, 1970) — 변분원리의 철학

### 📐 심플렉틱·기하·적분가능성
- **Mathematical Methods of Classical Mechanics** (V.I. Arnold, 1989) — 심플렉틱 기하·KAM 의 깊이
- **Regular and Chaotic Dynamics** (Lichtenberg & Lieberman, 1992) — 비적분계·KAM·카오스
- **Foundations of Mechanics** (Abraham & Marsden, 1978) — 기하학적 역학

### 🧮 수치·계산 역학
- **Geometric Numerical Integration** (Hairer, Lubich & Wanner, 2006) — 심플렉틱 적분기의 정전
- **Numerical Recipes** (Press et al., 2007) — 수치적분의 차수·안정성

### ✏️ 직관·물리적 통찰
- **The Feynman Lectures on Physics** Vol.I (Feynman, 1964) — 보존·대칭의 직관
- **Structure and Interpretation of Classical Mechanics** (Sussman & Wisdom, 2015) — 계산으로 본 역학

### 🔬 위 레이어로의 다리
- **Modern Quantum Mechanics** (Sakurai, 2017) — 포아송→교환자, 해밀턴–야코비→슈뢰딩거
- **Statistical Mechanics** (Pathria & Beale, 2011) — 리우빌·앙상블·미시→거시

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 1

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"$F=ma$ 에 대입하는 것과 — 같은 운동을 Newton·Lagrange·Hamilton 세 시선으로 보고 · $\delta S=0$ 에서 오일러–라그랑주를 손으로 유도하며 · 시간·공간·회전 대칭에서 $E,\vec p,\vec L$ 을 뇌터로 일괄 도출하고 · 룽게–렌츠 $\vec A$ 의 보존을 $\{A,H\}=0$ 으로 증명해 케플러 궤도가 *왜* 닫히는지 보이며 · 포아송 $\{q,p\}=1$ 이 양자 교환자 $[\hat q,\hat p]=i\hbar$ 의 선조임을 sympy 로 확인하고 · 작용–각 변수가 깨지는 KAM 의 문턱에서 결정론의 첫 균열을 읽는 것 — 이 모든 '왜' 와 '언제' 를 직접 유도할 수 있는 것은 다르다."*

</div>
