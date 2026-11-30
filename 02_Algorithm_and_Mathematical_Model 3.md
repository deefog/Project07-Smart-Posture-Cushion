# 02. 알고리즘 및 수학적 모델

## 1. 정적 평형과 하중 분포
정적 평형에서 $\sum F_y=0$이며, 센서가 측정하는 전체 하중은
$$F_{total}=F_1+F_2+F_3+F_4$$
입니다. 센서가 측정하는 값은 인체에 작용하는 모든 힘이 아니라 각 센서 위치로 전달된 하중의 일부입니다.

## 2. 압력중심(CoP) 계산
### 2.1 센서 좌표
F1 $(-a,+b)$, F2 $(+a,+b)$, F3 $(-a,-b)$, F4 $(+a,-b)$ (방석 중심 원점).

### 2.2 가중 평균
$F_{total}>F_{min}$일 때

$$X_{CoP}=\frac{\sum F_ix_i}{\sum F_i},\qquad Y_{CoP}=\frac{\sum F_iy_i}{\sum F_i}$$

네 센서에 적용하면

$$X_{CoP}=\frac{a(F_2+F_4-F_1-F_3)}{F_{total}},\qquad Y_{CoP}=\frac{b(F_1+F_2-F_3-F_4)}{F_{total}}$$

인체 전체의 실제 무게중심이 아니라 착석면에 전달되는 하중 분포의 중심 추정값입니다.

## 3. 모멘트 해석
$\boldsymbol\tau=\mathbf r\times\mathbf F$. 수직 하중 $F_i$가 $(x_i,y_i)$에 작용할 때 $\tau_x=\sum y_iF_i$, $\tau_y=-\sum x_iF_i$ 입니다. $\sum\tau=0$인 점이 CoP이므로 가중 평균 식과 동치입니다. 즉 토크는 CoP 식의 물리적 해석이며, 계산 자체는 가중 평균으로 직접 수행합니다.

## 4. 센서 신호 보정
### 4.1 전압 분배
$$V_{out}=V_{in}\frac{R_2}{R_1+R_2}$$
FSR과 고정 저항의 배치에 따라 식이 달라지므로 회로 방향을 먼저 정의합니다.

### 4.2 ADC
$$V_{out}\approx\frac{D}{2^n-1}V_{ref}$$

### 4.3 센서별 보정
$$F_i=f_i(D_i)$$
$f_i$는 센서별 실험 또는 제조사 특성으로 결정합니다. FSR은 비선형이며 이력이 있어 단순 선형식을 전 범위에서 가정하지 않습니다. 또한 CoP는 비율 계산이므로, 센서 간 상대 감도 차이 보정이 특히 중요합니다.

## 5. 사용자별 기준 자세 (Auto-Tare)
착석이 안정적으로 감지된 구간($N$ 샘플)에서

$$X_0=\frac1N\sum X_k,\quad Y_0=\frac1N\sum Y_k,\qquad \Delta X=X_{CoP}-X_0,\ \ \Delta Y=Y_{CoP}-Y_0$$

초기 측정이 불안정하거나 센서 데이터가 비정상이면 기준 등록을 보류합니다. 사용자가 처음부터 나쁜 자세로 앉으면 그 자세가 기준이 되는 한계가 있어, 사용자 확인 단계를 검토합니다.

## 6. 지수 이동평균(EMA)
$$EMA_k=\alpha x_k+(1-\alpha)EMA_{k-1},\quad 0<\alpha\le1$$
$\alpha$가 작으면 평활이 강하고 반응이 느립니다. 기준 하중 대비 상대 변화율:

$$r_i=\frac{F_i-F_{i,0}}{\max(F_{total},\epsilon)}$$

사용자별 하중 차이를 보정하지만 FSR의 이력과 장기 드리프트를 완전히 제거하지는 못합니다.

## 7. CoP 이동 속도
$$\dot X_k\approx\frac{X_k-X_{k-1}}{\Delta t},\qquad \dot Y_k\approx\frac{Y_k-Y_{k-1}}{\Delta t}$$
미분은 잡음을 증폭하므로 좌표를 먼저 필터링하거나 속도에 저역통과 필터를 적용합니다.

## 8. 위상 평면 기반 자세 상태 분석
$P_k=(\Delta X,\dot X)$, $Q_k=(\Delta Y,\dot Y)$ 평면에서

| 위치 편차 | 속도 | 해석 |
|---|---|---|
| 작음 | 낮음 | 기준 범위 내 안정 |
| 큼 | 높음 | 자세 이동·고쳐 앉는 중일 가능성 |
| 큼 | 낮음 | 편향이 유지될 가능성 |

통합 지표:
$$D_x=\sqrt{(\Delta X)^2+\gamma_x\dot X^2},\qquad D_y=\sqrt{(\Delta Y)^2+\gamma_y\dot Y^2}$$

$\gamma$는 위치와 속도의 단위 차이를 보정하는 가중치입니다. 위 $D$는 값이 클수록 "많이 벗어났거나 빠르게 움직인다"는 뜻이므로, **지속 편향 판별은 $D$ 단독이 아니라 '편차는 크고 속도는 낮음' 조건**으로 구성합니다(예: $|\Delta X|>\Delta_{th}$ 이고 $|\dot X|<v_{th}$). 이 특징값은 의학적 진단식이 아닌 착석 상태 분류용 설계 변수입니다.

## 9. 지속 시간 판별
$$T_{deviation}\ge T_{limit}$$
예: $T_{limit}=15\,\mathrm{s}$. 설계 변수이며 사용자 평가로 검토해야 합니다.

## 10. 상태 머신
| 상태 | 설명 |
|---|---|
| NOT_SEATED | 비착석 |
| CALIBRATING | 기준값 수집 |
| NORMAL | 기준 범위 내 |
| WARNING | 편향 감지, 지속 시간 확인 |
| FEEDBACK | 진동 작동 |
| COOLDOWN | 재알림 대기 |

```mermaid
stateDiagram-v2
[*] --> NOT_SEATED
NOT_SEATED --> CALIBRATING: 착석 감지
CALIBRATING --> NORMAL: 기준 등록
NORMAL --> WARNING: 편향 진입
WARNING --> NORMAL: 복귀
WARNING --> FEEDBACK: T ≥ T_limit
FEEDBACK --> COOLDOWN: 복귀 또는 종료
COOLDOWN --> NORMAL: 대기 종료
NORMAL --> NOT_SEATED: 하중 소실
```

## 11. 히스테리시스와 채터링 방지
진입 $D>D_{enter}$, 복귀 $D<D_{exit}$, 단 $D_{exit}<D_{enter}$. 진동 강도 점진 조절과 최소 대기시간으로, 진동에 놀라 반대편으로 쏠려 경보가 번갈아 울리는 현상을 완화합니다. 이 현상은 시스템의 진동 반응에 의한 진동 반복(채터링)이며, 엄밀한 리미트 사이클 증명은 본 설계 범위 밖입니다.

## 12. 기준 범위 내 유지 비율
$$S=\frac{T_{normal}}{T_{seated}}\times100\ [\%]$$
설정된 CoP 기준 범위 내에 머문 시간 비율이며 의학적 자세 점수나 건강 상태를 의미하지 않습니다.
