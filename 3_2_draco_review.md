# 3.2 DraCo 문단별 첨삭 기록

[3_2_draco.tex](3_2_draco.tex)의 감사 직전 통합 초안과 첨삭을 마친 원고를 비교했습니다. 초안 25문단 중 24문단을 수정했고, 그중 08번과 20번을 각각 두 문단으로 나누어 현재는 27문단입니다.

| 구간 | 초안 문단 | 현재 문단 | 주요 변경 |
| --- | --- | --- | --- |
| [도입](#도입) | 1–3 | 1–3 | 설정과 실행의 순서, 첫 draft 완료 전의 지연 |
| [Admission](#admission) | 4–16 | 4–17 | 실행 시간의 측정과 추정, 상한 보정, 9행의 판단 |
| [Pacing](#pacing) | 17–24 | 18–26 | 5행으로 복귀하는 이유, 지연식의 각 항, 예상 완료 시각 갱신 |
| [유지한 부분](#유지한-부분) | 25 | 27 | 15–16행의 대기와 반환 |

각 항목은 **초안의 문단 순서**를 따릅니다. 제목과 표·알고리즘 삽입문은 문단 수에서 제외하고, 표시 수식은 앞뒤 설명과 함께 한 문단으로 셌습니다. 행 번호는 두 버전의 TeX 소스 기준입니다.

수정한 문단의 영문을 전후 모두 실었습니다. **굵은 글씨**는 비교할 핵심 표현이며, 09번처럼 문장만 삭제한 경우에는 수정 전에만 표시했습니다. LaTeX 명령은 읽기 쉽도록 기호와 이름으로 풀고, 표·수식·알고리즘·문헌 번호는 빌드 결과에 맞췄습니다.

## 도입

### 01. 설정 단계에서 thermal guard를 우회하는 이유

> **수정 이유**
>
> 초안에서는 처리 단계를 구성하는 1행과 thermal guard를 우회하는 이유가 서로 다른 문단에 있었습니다. 03번에 있던 설명을 이곳으로 옮기고 과열 수준 4 이상이라는 조건을 밝혔습니다. 설정 시 선택 단계를 남겨 두어야 이후 Admission이 실행 여부를 판단할 수 있다는 순서가 드러납니다. 처리 시간 이력의 용도는 실제로 그 이력을 사용하는 06번에서 설명합니다.

**수정 전** · 초안 1문단 · 6–10행

Algorithm 1 details how DraCo processes consecutive capture requests.
The algorithm takes shutter inputs for captures $1,\ldots,N$ and returns the corresponding draft images $\mathit{draft}_1,\ldots,\mathit{draft}_N$.
At line 1, the algorithm sets $\mathit{Stages}$ to the configured draft stages $\{s_1,\ldots,s_m\}$ shared by consecutive captures.
Here, $s_m$ denotes the mandatory final stage that performs encoding and saving to produce the draft image.
**To estimate draft processing times for subsequent Pacing and Admission decisions**, the algorithm also initializes the duration history $D$ as an empty set of stage–duration pairs.

**수정 후** · 현재 1문단 · [6–11행](3_2_draco.tex#L6-L11)

Algorithm 1 details how DraCo processes consecutive capture requests.
The algorithm takes shutter inputs for captures $1,\ldots,N$ and returns the corresponding draft images $\mathit{draft}_1,\ldots,\mathit{draft}_N$.
At line 1, the algorithm sets $\mathit{Stages}$ to the configured draft stages $\{s_1,\ldots,s_m\}$ shared by consecutive captures.
Here, $s_m$ denotes the mandatory final stage that performs encoding and saving to produce the draft image.
**To allow Admission to evaluate the optional stages at runtime**, we bypass the static thermal guard that would otherwise exclude them **at overheat level 4 or higher** (Section 2.3).
The algorithm also initializes the duration history $D$ as an empty set of stage–duration pairs.

### 02. 첫 촬영이 끝나기 전의 Pacing

> **수정 이유**
>
> ‘첫 촬영에서는’이라는 표현만 보면 두 번째 요청부터 곧바로 지연을 계산한다고 읽을 수 있습니다. 병렬 촬영에서는 첫 draft가 완성되기 전에 다음 요청도 들어올 수 있으므로, 지연이 0인 구간을 첫 draft의 완료 시점까지로 명시했습니다. 4.7절의 초기 측정값 부족에 관한 설명과도 일치합니다.

**수정 전** · 초안 2문단 · 12–16행

When capture request $i$ is accepted, $\mathit{deadline}_i$ is set to the current time $\mathrm{Now}()$ plus the fixed timeout duration $\eta_{\mathrm{timeout}}$ (line 4).
In the original workflow, the `captureAvailable` signal from the HAL is immediately forwarded to the camera application.
With DraCo, however, Pacing first computes $\mathit{delay}_i$ to control when capture $i+1$ can be accepted (line 5).
**For the first capture**, Pacing returns zero delay because no draft sequence has yet completed.
Since the delay for subsequent captures depends in part on which optional stages Admission has disabled, we first explain how Admission makes its decisions.

**수정 후** · 현재 2문단 · [13–17행](3_2_draco.tex#L13-L17)

When capture request $i$ is accepted, $\mathit{deadline}_i$ is set to the current time $\mathrm{Now}()$ plus the fixed timeout duration $\eta_{\mathrm{timeout}}$ (line 4).
In the original workflow, the `captureAvailable` signal from the HAL is immediately forwarded to the camera application.
With DraCo, however, Pacing first computes $\mathit{delay}_i$ to control when capture $i+1$ can be accepted (line 5).
**Until the first draft sequence completes**, Pacing **has no duration estimates** and therefore returns zero delay.
Since the delay for subsequent captures depends in part on which optional stages Admission has disabled, we first explain how Admission makes its decisions.

### 03. Draft worker의 비동기 처리

> **수정 이유**
>
> 초안은 큐에서 꺼낸 뒤의 동작을 설명하다가 설정 시점으로 돌아갔습니다. 설정 관련 문장을 01번으로 옮기고, 여기서는 7행의 비동기 처리와 8행의 반복을 차례로 설명했습니다. 바로 다음 문단에서 9행의 Admission 호출을 이어서 읽을 수 있습니다.

**수정 전** · 초안 3문단 · 18–19행

Once the draft worker dequeues the sequence for capture $i$ (line 7), it iterates over the optional stages in $\mathit{Stages}$ (line 8).
To allow Admission to evaluate these stages at runtime, we bypass the static thermal guard that would otherwise exclude optional stages **during draft sequence configuration** (Section 2.3).

**수정 후** · 현재 3문단 · [19–20행](3_2_draco.tex#L19-L20)

The draft worker **processes queued draft sequences asynchronously** (line 7).
**Once it dequeues the sequence** for capture $i$, it iterates over the optional stages in $\mathit{Stages}$ (line 8).

## Admission

### 04. Admission의 판단 기준과 첫 촬영

> **수정 이유**
>
> 처리 시간을 추정해야 한다는 설명만으로는 어떤 조건에서 선택 단계를 실행할지 알기 어렵습니다. 남은 단계를 기한 안에 끝낼 수 있는지를 먼저 제시하고, 첫 촬영에서 이 판단에 필요한 추정치가 왜 없는지 연결했습니다. 모든 선택 단계를 허용하는 목적도 초기 측정값 수집으로 분명히 했습니다.

**수정 전** · 초안 4문단 · 21–26행

Immediately before each optional stage $s$, DraCo invokes Admission to determine whether to execute $s$ (line 9).
To make this decision, Admission **needs to estimate the processing time** from $s$ through the mandatory stage $s_m$.
During a *cold start*, however, no draft sequence has yet completed in the current camera session.
In this case, Admission admits every optional stage to collect initial measurements.
We assume that each configuration can complete an isolated first capture within the Capture Timeout, as required by Samsung's pre-release validation (Section 2.1).

**수정 후** · 현재 4문단 · [22–27행](3_2_draco.tex#L22-L27)

Immediately before each optional stage $s$, DraCo invokes Admission to determine whether to execute $s$ (line 9).
To make this decision, Admission **checks whether the worker can complete the remaining draft sequence**, from $s$ through the mandatory stage $s_m$, before $\mathit{deadline}_i$.
During a *cold start*, however, no draft sequence has yet completed in the current camera session, so Admission **cannot estimate how long these stages will take**.
**To collect the initial measurements**, Admission therefore allows all optional stages to execute for the first capture.
We assume that each configuration can complete an isolated first capture within the Capture Timeout, as required by Samsung's pre-release validation (Section 2.1).

### 05. 선택 단계와 필수 단계의 실행 시간 기록

> **수정 이유**
>
> Algorithm 1의 10–11행에서 단계와 측정 시간을 한 쌍으로 기록하는 방법을 이미 보였습니다. 12–13행에서는 기록 방식이 같다는 말로 두 절차를 연결했습니다. 이렇게 하면 선택 단계는 허용된 경우에만 실행하고 필수 단계는 항상 실행한다는 차이가 더 잘 드러납니다.

**수정 전** · 초안 5문단 · 28–32행

If $s$ is admitted, the draft worker executes it and measures its duration $t_i$ (line 10).
It then adds the pair $(s,t_i)$ to $D$ (line 11).
After considering all optional stages, the draft worker executes the mandatory stage $s_m$ and **adds the pair $(s_m,t_i)$ to $D$** (lines 12–13).
Finally, `CompleteDraftSequence` returns the draft image $\mathit{draft}_i$ (line 14).
We use $t_i(s)$ to denote the duration recorded for stage $s$ of capture $i$.

**수정 후** · 현재 5문단 · [29–33행](3_2_draco.tex#L29-L33)

If $s$ is admitted, the draft worker executes it and measures its duration $t_i$ (line 10).
It then adds the pair $(s,t_i)$ to $D$ (line 11).
After considering all optional stages, the draft worker executes the mandatory stage $s_m$ and **records its duration in the same way** (lines 12–13).
Finally, `CompleteDraftSequence` returns the draft image $\mathit{draft}_i$ (line 14).
We use $t_i(s)$ to denote the duration recorded for stage $s$ of capture $i$.

### 06. 첫 측정값이 다음 촬영의 추정치가 되는 과정

> **수정 이유**
>
> 초안의 첫 문장은 Admission이 호출될 때마다 추정치를 새로 계산하는 것처럼 읽힐 수 있었습니다. 수정문은 첫 draft가 완성되면 DraCo가 앞 문단에서 기록한 이력 $D$를 사용한다고 설명합니다. 이렇게 하면 Admission과 Pacing이 같은 추정치를 공유한다는 3.1절의 설명과 연결됩니다.

**수정 전** · 초안 6문단 · 34–38행

To decide whether to admit an optional stage in a subsequent capture, **Admission first estimates** how long each remaining stage will take.
Because draft processing time varies across devices and runtime conditions, DraCo computes these estimates online from the duration history $D$ collected during the current camera session.
Specifically, DraCo maintains a *base duration* for each stage and a *condition factor* shared by all stages.
The base duration serves as a stable timing reference, while the condition factor reflects recent changes in processing time across stages.
Table 2 illustrates how DraCo uses measurements from the first two captures to estimate stage durations for the third.

**수정 후** · 현재 6문단 · [35–39행](3_2_draco.tex#L35-L39)

**Once the first draft sequence completes**, **DraCo uses the durations recorded in $D$** to estimate how long each stage will take in subsequent captures.
Because draft processing time varies across devices and runtime conditions, DraCo updates these estimates online **using only measurements from the current camera session**.
Specifically, DraCo maintains a *base duration* for each stage and a *condition factor* shared by all stages.
The base duration serves as a stable timing reference, while the condition factor reflects recent changes in processing time across stages.
Table 2 illustrates how DraCo uses measurements from the first two captures to estimate stage durations for the third.

### 07. 첫 측정값과 기준 시간의 관계

> **수정 이유**
>
> 초안의 ‘stage estimates’만으로는 어떤 값을 먼저 설정하는지 모호했습니다. 첫 측정값이 곧 기준 시간이 된다고 명시했습니다. 이어지는 표 2의 예시에서는 기준 시간 300 ms에 condition factor를 곱해 다음 촬영의 추정치를 얻습니다.

**수정 전** · 초안 7문단 · 42–46행

DraCo **initializes the stage estimates** using measurements from the first completed draft sequence.
In Table 2, for example, it sets the initial base duration of $s_1$ to the first measured duration $t_1(s_1)=300$ ms.
The condition factor remains at its initial value of 1.0 because no stage has an earlier measurement for comparison.
DraCo computes the stage estimate $\hat p(s)$ by multiplying the stage's base duration by the condition factor.
The estimate for $s_1$ in the second capture is therefore 300 ms ($=300\times1.0$).

**수정 후** · 현재 7문단 · [43–47행](3_2_draco.tex#L43-L47)

DraCo **initializes each stage's base duration to its first measured duration**.
For example, in Table 2, the initial base duration of $s_1$ is $t_1(s_1)=300$ ms.
The condition factor remains at its initial value of 1.0 because no stage has an earlier measurement for comparison.
DraCo computes the stage estimate $\hat p(s)$ by multiplying the stage's base duration by the condition factor.
The estimate for $s_1$ in the second capture is therefore 300 ms ($=300\times1.0$).

### 08. 기준 시간 갱신과 condition factor 계산

> **수정 이유**
>
> 표 2에서는 기준 시간이 300 ms에서 330 ms로 바뀌는데, 이어지는 비율 계산의 분모는 여전히 300 ms입니다. 두 계산을 별도 문단으로 나누고 뒤 문단의 ‘previous’를 강조해, 비율을 구할 때는 갱신 전 기준 시간을 쓴다는 점을 분명히 했습니다.

**수정 전** · 초안 8문단 · 48–53행

After each subsequent draft sequence completes, DraCo first updates the base duration of each executed stage **as the cumulative average of its measured durations**, dampening isolated duration spikes as measurements accumulate.
For example, in Table 2, $s_1$ takes 360 ms in the second capture, raising its base duration from 300 ms to 330 ms ($=(300+360)/2$).
DraCo **then computes the condition factor using the ratio** of each stage's measured duration to its previous base duration, which expresses the changes of stages with different processing times on a common scale.
For $s_1$, this ratio is 1.2 ($=360/300$), and those of $s_2$, $s_3$, $s_4$, and $s_m$ are 1.2, 1.0, 0.8, and 1.1, respectively.
DraCo then sets the condition factor to the median of these ratios, 1.1, limiting the influence of outliers.
The estimate for $s_1$ in the third capture is therefore 363 ms ($=330\times1.1$).

**수정 후** · 현재 8–9문단 · [49–56행](3_2_draco.tex#L49-L56) · 두 문단으로 분리

After each subsequent draft sequence completes, DraCo updates the base duration of each executed stage **using a cumulative average** to limit the influence of isolated duration spikes.
For example, in Table 2, $s_1$ takes 360 ms in the second capture, raising its base duration from 300 ms to 330 ms ($=(300+360)/2$).

**To update the shared condition factor**, DraCo divides each executed stage's measured duration by its *previous* base duration.
**These ratios express changes** in the processing times of different stages on a common scale.
For $s_1$, this ratio is 1.2 ($=360/300$), and those of $s_2$, $s_3$, $s_4$, and $s_m$ are 1.2, 1.0, 0.8, and 1.1, respectively.
DraCo then sets the condition factor to the median of these ratios, 1.1, limiting the influence of outliers.
The estimate for $s_1$ in the third capture is therefore 363 ms ($=330\times1.1$).

### 09. 남은 단계의 처리 시간 합산

> **수정 이유**
>
> 수정한 부분은 마지막 요약문 하나입니다. 두 제어가 추정치를 공유한다는 내용은 3.1절에 이미 있습니다. 869 ms와 330 ms의 예시에서 문단을 끝내면, 다음 문단의 질문인 ‘예상 시간이 예산 안에 들어도 왜 기한을 넘길 수 있는가’로 바로 이어집니다.

**수정 전** · 초안 9문단 · 55–58행

From these stage estimates, DraCo derives a sequence estimate for each remaining draft sequence $S_{i,j}=(s_j,\ldots,s_m)$ of capture $i$.
The sequence estimate $\hat P(S_{i,j})$ is the sum of the estimates of the remaining stages, from $s_j$ through the mandatory stage $s_m$.
For the third capture in Table 2, the full sequence estimate is $\hat P(S_{3,1})=869$ ms ($=363+121+55+99+231$), and that for $(s_4,s_m)$ is $\hat P(S_{3,4})=330$ ms ($=99+231$).
**In this way, DraCo provides both Admission and Pacing with stage and sequence estimates** that reflect the runtime conditions observed in the most recently completed capture.

**수정 후** · 현재 10문단 · [58–60행](3_2_draco.tex#L58-L60)

From these stage estimates, DraCo derives a sequence estimate for each remaining draft sequence $S_{i,j}=(s_j,\ldots,s_m)$ of capture $i$.
The sequence estimate $\hat P(S_{i,j})$ is the sum of the estimates of the remaining stages, from $s_j$ through the mandatory stage $s_m$.
For the third capture in Table 2, the full sequence estimate is $\hat P(S_{3,1})=869$ ms ($=363+121+55+99+231$), and that for $(s_4,s_m)$ is $\hat P(S_{3,4})=330$ ms ($=99+231$).

### 10. 점추정치에 보정이 필요한 이유

> **수정 이유**
>
> 초안은 추정치가 너무 낮다고만 설명했습니다. 수정문은 추정치가 남은 시간보다 작아도 실제 처리가 늦어지면 기한을 넘길 수 있다고 설명합니다. 750 ms와 830 ms가 각각 단계별 추정치의 합과 실측값의 합임을 밝히고, 마지막 문장의 주장도 장치별 안전 여유 시간을 따로 조정할 필요가 없다는 범위로 좁혔습니다.

**수정 전** · 초안 10문단 · 60–63행

**If the sequence estimate is too low**, Admission may allow an optional stage to execute even when the remaining timeout budget is insufficient.
For example, in the second capture of Table 2, the full sequence takes 830 ms, although its estimate is only 750 ms.
To account for such overruns, Admission adjusts the sequence estimate $\hat P(S_{i,j})$ with recent duration residuals to obtain an upper estimate $U(S_{i,j})$.
These residuals reflect each device's changing runtime conditions, so the upper estimate needs **neither per-device tuning nor fixed thresholds**.

**수정 후** · 현재 11문단 · [62–65행](3_2_draco.tex#L62-L65)

**Even if the sequence estimate fits within the remaining timeout budget**, the draft worker may take longer than estimated and miss the deadline.
For example, in the second capture of Table 2, **the stage estimates sum to 750 ms**, whereas **the measured durations sum to 830 ms**.
To account for such overruns, Admission adjusts the sequence estimate $\hat P(S_{i,j})$ using recent duration residuals to obtain an upper estimate $U(S_{i,j})$.
This adjustment avoids the need to **tune a safety margin for each device**.

### 11. 표 2에서 표 3으로 이어지는 잔차 계산

> **수정 이유**
>
> 첫 촬영의 측정값으로 다음 촬영의 시간을 추정하므로, 추정값과 실측값의 차이는 두 번째 촬영부터 구할 수 있습니다. 표 3이 두 번째 촬영부터 시작하는 이유를 앞세웠습니다. 전체 처리 시간의 차이 80 ms와 예상보다 오래 걸린 단계들의 초과분 합계 100 ms는 초안의 예시를 유지했습니다.

**수정 전** · 초안 11문단 · 67–79행

Table 3 illustrates how Admission computes the upper estimate $U(S_{7,1})$ from the second through sixth captures, **as the first capture has no stage estimates**.
Once the draft sequence for capture $i$ ($i\geq 2$) completes, Admission computes a *residual factor* for each remaining draft sequence $S_{i,j}$ as

$$
\phi(S_{i,j}) =\frac{\sum_{s_k\in S_{i,j}}\max\{\hat p(s_k),t_i(s_k)\}} {\sum_{s_k\in S_{i,j}}\hat p(s_k)}.
$$

Here, both sums include only the stages $s_k$ executed in $S_{i,j}$, and $\hat p(s_k)$ is the stage estimate made before execution.
The per-stage maximum adds to this estimate only the *stage overrun*, the amount by which the measured duration $t_i(s_k)$ exceeds it.
A stage that finishes faster than estimated therefore cannot offset another stage's overrun, ensuring $\phi(S_{i,j})\geq1$.
In the second capture of Table 2, for example, $s_1$, $s_2$, and $s_m$ exceed their estimates by 60, 20, and 20 ms, respectively, while $s_4$ finishes 20 ms early.
Although the full sequence exceeds its estimate by 80 ms, the stage overruns sum to 100 ms.
As shown in Table 3(a), the residual factor $\phi(S_{2,1})$ is therefore 1.13 ($=(750+100)/750$).

**수정 후** · 현재 12문단 · [69–82행](3_2_draco.tex#L69-L82)

**Since the first capture provides the initial stage estimates**, Admission can measure overruns only from the second capture onward.
Table 3 illustrates how Admission **uses the overruns observed in captures 2–6** to compute the upper estimate $U(S_{7,1})$ for the seventh capture.
Upon completion of capture $i$'s draft sequence ($i\geq 2$), Admission computes a *residual factor* for each remaining draft sequence $S_{i,j}$ as

$$
\phi(S_{i,j}) =\frac{\sum_{s_k\in S_{i,j}}\max\{\hat p(s_k),t_i(s_k)\}} {\sum_{s_k\in S_{i,j}}\hat p(s_k)}.
$$

Here, both sums include only the stages $s_k$ executed in $S_{i,j}$, and $\hat p(s_k)$ is the stage estimate made before execution.
The per-stage maximum adds to this estimate only the *stage overrun*, the amount by which the measured duration $t_i(s_k)$ exceeds it.
A stage that finishes faster than estimated therefore cannot offset another stage's overrun, ensuring $\phi(S_{i,j})\geq1$.
In the second capture of Table 2, for example, $s_1$, $s_2$, and $s_m$ exceed their estimates by 60, 20, and 20 ms, respectively, while $s_4$ finishes 20 ms early.
Although the full sequence exceeds its estimate by 80 ms, the stage overruns sum to 100 ms.
As shown in Table 3(a), the residual factor $\phi(S_{2,1})$ is therefore 1.13 ($=(750+100)/750$).

### 12. 실행한 단계의 조합에 따라 구분하는 잔차 이력

> **수정 이유**
>
> 설정이 같아도 일부 단계를 건너뛰면 실제로 실행한 단계의 조합이 달라집니다. 앞의 잔차식과 일치하도록 이력을 구분하는 기준에 ‘executed’를 넣었습니다. 감쇠 계수 0.9도 최근 초과 시간에 더 큰 비중을 두는 이유부터 설명한 뒤 소개했습니다.

**수정 전** · 초안 12문단 · 81–85행

Admission keeps these residual factors in weighted histories, **one for each sequence of stages**.
When a draft sequence yields new factors, Admission multiplies all existing history weights by a decay factor of $0.9$ to emphasize recent overruns.
It then adds each new factor to its history with unit weight.
We selected this decay factor at the knee of the trade-off between how often the actual duration exceeds $U$ and by how much.
In Table 3(a), captures 2–6 execute the same stages, so their factors share one history with weights from $0.9^4$ to 1.

**수정 후** · 현재 13문단 · [84–88행](3_2_draco.tex#L84-L88)

Admission maintains a separate weighted history of residual factors for **each sequence of executed stages**.
**To emphasize recent overruns**, Admission multiplies all existing history weights by a decay factor of $0.9$ whenever a draft sequence yields new factors.
It then adds each new factor to its history with unit weight.
We selected this decay factor at the knee of the trade-off between how often the actual duration exceeds $U$ and by how much.
In Table 3(a), captures 2–6 execute the same stages, so their factors share one history with weights from $0.9^4$ to 1.

### 13. 가중 분위수를 구하는 목적

> **수정 이유**
>
> 이 문단에서는 첫 문장만 바꿨습니다. 가중 분위수와 유효 표본 수를 소개하기 전에 이 계산이 결정하는 값, 즉 추정치를 얼마나 높일지를 먼저 제시했습니다. 수식과 분위수 수준을 정하는 근거는 유지했습니다.

**수정 전** · 초안 13문단 · 87–97행

**From each history**, Admission then selects the weighted $\tau$-quantile of its residual factors.
It determines the quantile level $\tau$ from the Kish effective sample size $n_{\mathrm{eff}}$ of the current weights $w$ in that history [15].

$$
n_{\mathrm{eff}} =\frac{(\sum w)^2}{\sum w^2}, \qquad \tau=\frac{n_{\mathrm{eff}}}{n_{\mathrm{eff}}+1}.
$$

Intuitively, the maximum of $n$ i.i.d. continuous samples has an expected CDF position of $n/(n+1)$ [8], and $\tau$ applies this position with $n_{\mathrm{eff}}$ in place of $n$.
This choice avoids a separately tuned quantile level.
For the seventh capture in Table 3, the five weights give $n_{\mathrm{eff}}=4.89$, and the quantile level is therefore 0.83 ($=4.89/5.89$).

**수정 후** · 현재 14문단 · [90–100행](3_2_draco.tex#L90-L100)

**To determine how much to increase the sequence estimate**, Admission selects the weighted $\tau$-quantile of the residual factors in the corresponding history.
It determines the quantile level $\tau$ from the Kish effective sample size $n_{\mathrm{eff}}$ of the current weights $w$ in that history [15].

$$
n_{\mathrm{eff}} =\frac{(\sum w)^2}{\sum w^2}, \qquad \tau=\frac{n_{\mathrm{eff}}}{n_{\mathrm{eff}}+1}.
$$

Intuitively, the maximum of $n$ i.i.d. continuous samples has an expected CDF position of $n/(n+1)$ [8], and $\tau$ applies this position with $n_{\mathrm{eff}}$ in place of $n$.
This choice avoids a separately tuned quantile level.
For the seventh capture in Table 3, the five weights give $n_{\mathrm{eff}}=4.89$, and the quantile level is therefore 0.83 ($=4.89/5.89$).

### 14. 표 3(b)에서 1.10을 선택하는 근거

> **수정 이유**
>
> 초안의 0.84 ≥ 0.83은 여섯 번째 촬영의 값이 조건을 충족한다는 점을 보여 줍니다. 수정문은 잔차 크기순으로 정렬한 표에서 바로 앞 누적값 0.60을 함께 제시합니다. 이로써 1.10이 기준을 처음 충족하는 값임을 확인할 수 있습니다.

**수정 전** · 초안 14문단 · 99–104행

To find the weighted $\tau$-quantile, Admission sorts the residual factors of the history in ascending order.
It then computes the *weighted CDF* of each factor, the cumulative weight up to that factor divided by the total weight.
Admission selects as $\phi_\tau(S_{i,j})$ the first factor whose weighted CDF is at least $\tau$.
For example, in Table 3(b), **the weighted CDF first reaches** $\tau$ at the residual factor of the sixth capture ($0.84\geq0.83$), so $\phi_\tau(S_{7,1})$ is 1.10.
Finally, Admission multiplies the sequence estimate by this factor, obtaining the upper estimate $U(S_{i,j})=\hat P(S_{i,j})\,\phi_\tau(S_{i,j})$.
For the seventh capture, whose sequence estimate $\hat P(S_{7,1})$ is 860 ms, the upper estimate is therefore 946 ms ($=860\times1.10$).

**수정 후** · 현재 15문단 · [102–108행](3_2_draco.tex#L102-L108)

To find the weighted $\tau$-quantile, Admission sorts the residual factors of the history in ascending order.
It then computes the *weighted CDF* of each factor, the cumulative weight up to that factor divided by the total weight.
Admission selects as $\phi_\tau(S_{i,j})$ the first factor whose weighted CDF is at least $\tau$.
For example, in Table 3(b), **the weighted CDF increases from 0.60 to 0.84** at the residual factor of the sixth capture.
**Since $0.60<0.83\leq0.84$**, Admission selects this factor, i.e., $\phi_\tau(S_{7,1})=1.10$.
Finally, Admission multiplies the sequence estimate by this factor, obtaining the upper estimate $U(S_{i,j})=\hat P(S_{i,j})\,\phi_\tau(S_{i,j})$.
For the seventh capture, whose sequence estimate $\hat P(S_{7,1})$ is 860 ms, the upper estimate is therefore 946 ms ($=860\times1.10$).

### 15. 상한 추정치를 9행의 실행 판단에 적용

> **수정 이유**
>
> 보정 계산이 끝난 뒤 독자가 다시 Algorithm 1의 어느 행을 읽어야 하는지 첫 문장에 표시했습니다. 수식 아래에서는 첫 조건을 cold start에, 둘째 조건을 946 ms 예시에 대응시켰습니다. 946 ms가 계산 결과이면서 실제 실행 여부를 가르는 기준임을 보여 줍니다.

**수정 전** · 초안 15문단 · 106–116행

**Immediately before each optional stage**, Admission compares this upper estimate with the capture's remaining timeout budget.
Formally, Admission (Algorithm 1, line 9) admits an optional stage $s_j$ in an enabled group when

$$
\hat P(S_{i,j})=0 \quad\text{or}\quad U(S_{i,j})\leq \mathit{deadline}_i-\mathrm{Now}().
$$

Here, the condition $\hat P(S_{i,j})=0$ indicates the cold start described above.
**For example, in the seventh capture** of Table 3, Admission admits $s_1$ if at least 946 ms remain before the deadline.
When the upper estimate exceeds the remaining timeout budget, Admission skips the optional stage and disables its group, $M$ or $S$.
The group remains disabled until the draft queue drains, preventing its visual effects from switching on and off across consecutive draft images.

**수정 후** · 현재 16문단 · [110–120행](3_2_draco.tex#L110-L120)

**At line 9 of Algorithm 1**, Admission compares the upper estimate with the capture's remaining timeout budget.
Formally, Admission admits an optional stage $s_j$ in an enabled group when

$$
\hat P(S_{i,j})=0 \quad\text{or}\quad U(S_{i,j})\leq \mathit{deadline}_i-\mathrm{Now}().
$$

**The first condition** corresponds to the cold start described above.
**The second condition** allows $s_1$ to execute in the seventh capture of Table 3 if at least 946 ms remain before the deadline.
When the upper estimate exceeds the remaining timeout budget, Admission skips the optional stage and disables its group, $M$ or $S$.
The group remains disabled until the draft queue drains, preventing its visual effects from switching on and off across consecutive draft images.

### 16. Watchdog이 필수 처리 시간을 확보하는 방식

> **수정 이유**
>
> 초안은 watchdog이 fallback을 실행하는 조건부터 설명한 뒤 수식 아래에서 인코딩과 저장 시간을 언급했습니다. 수정문은 실행 중인 단계를 취소할 수 없다는 제약에서 출발해 필수 처리 시간을 미리 남겨야 하는 이유를 설명합니다. 이 순서로 읽으면 수식에서 필수 단계의 상한 추정치를 빼는 이유가 먼저 보입니다.

**수정 전** · 초안 16문단 · 118–125행

An admitted stage may still run longer than estimated, and it cannot be canceled once it enters native image processing.
When an admitted stage starts, DraCo therefore **sets a watchdog that triggers fallback** if the stage has not completed within the watchdog budget

$$
W_{i,j}=\max\{0,\mathit{deadline}_i-\mathrm{Now}()-U(S_{i,m})\},
$$

where $S_{i,m}=(s_m)$, so $U(S_{i,m})$ reserves time for mandatory encoding and saving.
Fallback encodes and saves the preserved original input on a separate thread while the admitted stage continues running.
Queued draft sequences also skip optional processing until the draft queue drains, reducing the risk that an overrun propagates to subsequent captures.

**수정 후** · 현재 17문단 · [122–130행](3_2_draco.tex#L122-L130)

An admitted stage may still run longer than estimated, and it cannot be canceled once it enters native image processing.
**To reserve enough time for mandatory encoding and saving**, DraCo sets a watchdog when the admitted stage starts.
**The watchdog triggers fallback** if the stage has not completed within the watchdog budget

$$
W_{i,j}=\max\{0,\mathit{deadline}_i-\mathrm{Now}()-U(S_{i,m})\},
$$

where $S_{i,m}=(s_m)$ denotes the sequence consisting only of the mandatory stage.
Fallback encodes and saves the preserved original input on a separate thread while the admitted stage continues running.
Queued draft sequences also skip optional processing until the draft queue drains, reducing the risk that an overrun propagates to subsequent captures.

## Pacing

### 17. 5행에서 결정하는 지연과 그때 쓸 수 있는 정보

> **수정 이유**
>
> 초안은 5행으로 돌아간다고만 쓴 뒤 다음 문단에서 지연 대상을 소개했습니다. 두 설명을 합쳐 어떤 신호를 늦추는지 먼저 밝혔습니다. 현재 촬영의 Admission이 아직 실행되지 않은 시점이므로, 이미 완료된 촬영의 추정치와 앞서 비활성화한 단계가 판단의 근거임을 명시했습니다. 예측값을 갱신하는 시점은 19번에서 설명합니다.

**수정 전** · 초안 17문단 · 127–132행

**We now return to line 5 of Algorithm 1**.
The goal of Pacing is to limit queue growth while minimizing delays between consecutive captures.
To achieve this, Pacing **maintains a running forecast of draft workload** to determine when the next capture request can be accepted.
Since Pacing determines $\mathit{delay}_i$ before Admission evaluates the optional stages of capture $i$, it uses the duration estimates and admission state from the most recent draft completion.
Pacing extends this forecast after each decision and rebases it as draft sequences complete.

**수정 후** · 현재 18문단 · [132–136행](3_2_draco.tex#L132-L136)

We now return to line 5 of Algorithm 1, where Pacing **determines how long to delay delivery** of `captureAvailable` for capture $i$.
The goal of Pacing is to limit queue growth while minimizing delays between consecutive captures.
To achieve this, Pacing estimates the draft workload that would result from **accepting capture $i+1$ immediately**.
Since Admission has yet to evaluate the optional stages of capture $i$, Pacing uses the latest duration estimates from completed draft sequences and **excludes optional stages already disabled by Admission**.

### 18. 지연식이 비교하는 두 값

> **수정 이유**
>
> 신호 전달에 관한 도입은 17번에 합쳤습니다. 이 문단은 지연이 0인 조건에서 시작해, 그 외의 경우 예상 작업량과 가장 최근에 큐에 들어온 촬영의 잔여 시간을 비교한다고 설명합니다. 식 아래에서도 기호마다 뜻을 붙여 다음 세 문단의 순서를 예고했습니다.

**수정 전** · 초안 18문단 · 134–146행

When the `captureAvailable` signal for capture $i$ is ready for delivery, Pacing determines the pacing delay $\mathit{delay}_i$.
Pacing returns zero delay if the draft queue is empty or no draft sequence has completed.
**Otherwise, it applies**

$$
\mathit{delay}_i = \left\lceil \frac{ \max\{0,\hat B_i+2\hat R-T_{\mathrm{queue}}\} }{2} \right\rceil.
$$

Here, the delay depends on **three quantities, namely** $\hat B_i$, $\hat R$, and $T_{\mathrm{queue}}$.

**수정 후** · 현재 19문단 · [138–150행](3_2_draco.tex#L138-L150)

Pacing returns zero delay if the draft queue is empty or no draft sequence has completed.
Otherwise, it **compares the projected draft workload with the remaining timeout budget** of the most recently enqueued capture.
The resulting delay can be expressed in simplified form as

$$
\mathit{delay}_i = \left\lceil \frac{ \max\{0,\hat B_i+2\hat R-T_{\mathrm{queue}}\} }{2} \right\rceil.
$$

Here, the delay depends on **the estimated backlog** $\hat B_i$, **the time reserved per capture** $\hat R$, and the remaining timeout budget $T_{\mathrm{queue}}$.

### 19. 남은 작업 시간과 처리 완료 시점의 구분

> **수정 이유**
>
> 초안의 ‘estimated drain time’은 남은 시간의 길이와 완료 시점 중 어느 쪽을 뜻하는지 모호했습니다. 수정문은 $\hat t_{\mathrm{drain}}$을 앞선 촬영의 처리가 끝날 시각으로 정의해, 현재 시각을 빼면 남은 작업 시간 $\hat B_i$가 되는 이유를 분명히 했습니다. 식 (1)은 Pacing 결정 직후, 식 (2)는 draft 완료 직후에 대응합니다.

**수정 전** · 초안 19문단 · 148–155행

First, the estimated backlog $\hat B_i$ represents the time needed to drain draft work from earlier captures.
At each pacing decision, Pacing computes this backlog as

$$
\hat B_i = \max\{0,\hat t_{\mathrm{drain}}-\mathrm{Now}()\},
$$

where $\hat t_{\mathrm{drain}}$ is **the estimated drain time**, computed from sequence estimates of draft work and updated by Equations (1) and (2).

**수정 후** · 현재 20문단 · [152–160행](3_2_draco.tex#L152-L160)

First, the estimated backlog $\hat B_i$ represents the time needed to drain draft work from earlier captures.
At each pacing decision, Pacing computes this backlog as

$$
\hat B_i = \max\{0,\hat t_{\mathrm{drain}}-\mathrm{Now}()\},
$$

where $\hat t_{\mathrm{drain}}$ is **the estimated time at which the draft worker will finish processing these captures**.
Pacing updates this estimate **after each pacing decision and at each draft completion**, as shown in Equations (1) and (2), respectively.

### 20. 촬영당 예약 시간의 두 항

> **수정 이유**
>
> 초안은 예약 시간의 두 항을 한 문단에서 설명했습니다. 수정 후 첫 문단은 현재 촬영과 다음 촬영에 각각 시간을 예약하는 이유와 첫째 항에 포함되는 단계를 다룹니다. 둘째 문단은 비활성화한 단계에서 절약한 시간을 다시 더하지 않도록, 추가 여유 시간을 구하는 둘째 항에서는 전체 구성의 추정치를 쓴다고 설명합니다.

**수정 전** · 초안 20문단 · 157–171행

Second, Pacing **uses a conservative duration reserve** $\hat R$ per capture to project the draft workload added by the current capture $i$ and the next capture $i+1$ enabled by this signal.
Because $\hat B_i$ does not yet include draft work for either capture, Pacing adds $\hat R$ for each, giving the projected workload $\hat B_i+2\hat R$.
Pacing computes the reserve as

$$
\hat R = \hat P(S^{\mathrm{adm}}_{i,1}) + \max\{0,C_\tau-\hat P(S_{i,1})\},
$$

where $S^{\mathrm{adm}}_{i,1}$ is the subsequence of the configured sequence $S_{i,1}$ excluding optional work disabled by Admission, and $C_\tau$ is the weighted $\tau$-quantile of completed draft-sequence durations.
Pacing applies the same decay factor and determines $\tau$ using the same effective-sample-size-based rule as Admission does for residual factors.
The second term $\max\{0,C_\tau-\hat P(S_{i,1})\}$ **adds empirical headroom** because the draft sequences of captures $i$ and $i+1$ execute after the existing backlog and may encounter further thermal throttling.
With all configured stages enabled, the first term $\hat P(S^{\mathrm{adm}}_{i,1})$ equals $\hat P(S_{i,1})$, so the reserve simplifies to $\max\{C_\tau,\hat P(S_{i,1})\}$.
After Admission disables optional work, Pacing adds the positive excess of $C_\tau$ over $\hat P(S_{i,1})$ as headroom to the sequence estimate $\hat P(S^{\mathrm{adm}}_{i,1})$.

**수정 후** · 현재 21–22문단 · [162–180행](3_2_draco.tex#L162-L180) · 두 문단으로 분리

Second, Pacing **reserves time for both the current capture** $i$ and the next capture $i+1$ enabled by `captureAvailable`.
Because $\hat B_i$ does not yet include draft work for either capture, Pacing adds $\hat R$ for each, giving the projected workload $\hat B_i+2\hat R$.
Pacing computes the reserve as

$$
\hat R = \hat P(S^{\mathrm{adm}}_{i,1}) + \max\{0,C_\tau-\hat P(S_{i,1})\},
$$

where $S^{\mathrm{adm}}_{i,1}$ is the subsequence of the configured sequence $S_{i,1}$ that excludes optional stages disabled by Admission.
Thus, **the first term estimates the processing time of the stages that remain enabled**.

**The second term reserves additional time** because thermal throttling may worsen by the time the worker starts processing captures $i$ and $i+1$.
Here, $C_\tau$ is the weighted $\tau$-quantile of the measured durations of completed draft sequences.
To compute $C_\tau$, Pacing uses the same decay factor and the same rule for determining $\tau$ as Admission uses for residual factors.
With all configured stages enabled, the first term $\hat P(S^{\mathrm{adm}}_{i,1})$ equals $\hat P(S_{i,1})$, so the reserve simplifies to $\max\{C_\tau,\hat P(S_{i,1})\}$.
When Admission disables an optional group, only the first term excludes its stages.
Using the full sequence estimate in the second term **prevents Pacing from adding back the processing time saved by skipping those stages**.

### 21. 어느 촬영의 잔여 시간을 기준으로 삼는가

> **수정 이유**
>
> 다음 촬영은 요청이 수락될 때까지 기한 계산이 시작되지 않습니다. 이 사실을 앞세워 가장 최근에 큐에 들어온 촬영의 잔여 시간을 사용하는 이유를 설명했습니다. 이어서 실제 큐의 마지막 항목이 직전 촬영보다 앞선 촬영일 수 있음을 보이고, Pacing이 항상 예산 안에 작업량을 맞춰 준다고 읽힐 수 있던 문장을 덜어냈습니다.

**수정 전** · 초안 21문단 · 173–178행

Third, $T_{\mathrm{queue}}$ denotes the remaining timeout budget of the most recently enqueued capture in the draft queue.
For simplicity, Algorithm 1 assumes that the most recently enqueued draft sequence belongs to capture ${i-1}$ and uses $\mathit{deadline}_{i-1}$ to compute $T_{\mathrm{queue}}$.
Under parallel capture, however, the camera may accept several capture requests before their draft sequences enter the queue.
Pacing may therefore use the deadline of an earlier capture, such as $\mathit{deadline}_{i-2}$ or $\mathit{deadline}_{i-3}$.
Because capture $i+1$'s timeout clock has not yet started at the pacing decision, Pacing uses $T_{\mathrm{queue}}$ as a queue-level budget for the projected workload $\hat B_i+2\hat R$.
**Keeping the projected workload within this budget** limits queue growth, aiming to preserve time for capture $i+1$'s draft processing after acceptance.

**수정 후** · 현재 23문단 · [182–186행](3_2_draco.tex#L182-L186)

Third, Pacing needs a timeout budget against which to compare the projected workload $\hat B_i+2\hat R$.
Since the timeout clock for capture $i+1$ **starts only when its request is accepted**, Pacing uses the remaining timeout budget $T_{\mathrm{queue}}$ **of the most recently enqueued capture**.
For simplicity, Algorithm 1 assumes that the most recently enqueued draft sequence belongs to capture ${i-1}$ and uses $\mathit{deadline}_{i-1}$ to compute $T_{\mathrm{queue}}$.
Under parallel capture, however, the camera may accept several capture requests before their draft sequences enter the queue.
Pacing may therefore use the deadline of an earlier capture, such as $\mathit{deadline}_{i-2}$ or $\mathit{deadline}_{i-3}$.

### 22. 초과분의 절반을 지연한 뒤에도 Admission이 필요한 이유

> **수정 이유**
>
> 초안은 작업량을 줄이는 역할을 Admission에 맡긴다고만 설명했습니다. 수정문은 신호를 늦추는 동안 draft worker가 밀린 작업을 처리하고, 선택 단계 직전에도 시간이 부족하면 Admission이 그 단계를 건너뛸 수 있다고 설명합니다. 밀리초 단위 올림은 기존 지연식에 있던 연산을 글로 풀어 쓴 것입니다.

**수정 전** · 초안 22문단 · 180–181행

In this way, Pacing delays the signal only when the projected workload exceeds the queue-level budget, and then by only half of the excess.
This heuristic aims to limit irreversible shot-to-shot delay, **leaving workload reduction to Admission**.

**수정 후** · 현재 24문단 · [188–190행](3_2_draco.tex#L188-L190)

When the projected workload exceeds $T_{\mathrm{queue}}$, Pacing delays the signal by half of the excess, **rounded up to the nearest millisecond**.
This heuristic limits the delay between consecutive captures while **giving the draft worker time to process pending work**.
If the remaining timeout budget is still insufficient when the worker reaches an optional stage, **Admission can skip that stage**.

### 23. 식 (1)에서 현재 촬영의 작업을 미리 반영하는 이유

> **수정 이유**
>
> 초안은 식 (1) 다음에 최댓값을 취하는 절차를 다시 설명했습니다. 수정문은 신호 전달 시점에도 현재 촬영의 처리가 시작되지 않았을 가능성을 먼저 밝힙니다. 앞선 촬영을 모두 처리했더라도 현재 촬영에 필요한 시간은 예측값에 남는다는 사례로 최댓값을 취하는 이유를 보여 줍니다.

**수정 전** · 초안 23문단 · 183–195행

In the parallel capture workflow, the pacing decision for capture $i+1$ may occur before capture $i$'s draft sequence is enqueued.
Pacing therefore provisionally extends $\hat t_{\mathrm{drain}}$ after computing $\mathit{delay}_i$ to include this work in subsequent delay calculations.
It uses the sequence estimate $\hat P(S^{\mathrm{adm}}_{i,1})$ from the most recent draft completion to update $\hat t_{\mathrm{drain}}$ as follows.

$$
\hat t_{\mathrm{drain}} \gets \max\{\hat t_{\mathrm{drain}},\mathrm{Now}()+\mathit{delay}_i\} +\lceil\hat P(S^{\mathrm{adm}}_{i,1})\rceil.
$$

The $\max$ term **anchors this provisional forecast to the later of** the existing drain forecast $\hat t_{\mathrm{drain}}$ and the signal delivery time $\mathrm{Now}()+\mathit{delay}_i$.
This keeps at least one draft sequence's estimated processing time in the provisional backlog when the next capture request can be accepted.
The extension thus accounts for the possibility that capture $i$'s draft sequence has not started by the signal delivery time.

**수정 후** · 현재 25문단 · [192–203행](3_2_draco.tex#L192-L203)

In the parallel capture workflow, the pacing decision for capture $i+1$ may occur before capture $i$'s draft sequence is enqueued.
Pacing therefore provisionally extends $\hat t_{\mathrm{drain}}$ after computing $\mathit{delay}_i$ to include this work in subsequent delay calculations.
It uses the sequence estimate $\hat P(S^{\mathrm{adm}}_{i,1})$ from the most recent draft completion to update $\hat t_{\mathrm{drain}}$ as follows.

$$
\hat t_{\mathrm{drain}} \gets \max\{\hat t_{\mathrm{drain}},\mathrm{Now}()+\mathit{delay}_i\} +\lceil\hat P(S^{\mathrm{adm}}_{i,1})\rceil.
$$

The $\max$ term accounts for the possibility that capture $i$'s draft sequence **has not started by the time the signal is delivered**.
**Even if the worker finishes all earlier captures before then**, the forecast still includes the estimated processing time of capture $i$.

### 24. 식 (2)에서 대기 중인 촬영의 작업량을 다시 계산하는 이유

> **수정 이유**
>
> 단계별 추정치와 활성화된 선택 단계가 달라질 수 있다는 원인을 먼저 밝히고, 이어서 draft가 끝날 때마다 완료 예상 시각을 다시 계산한다고 설명했습니다. 지연은 계산했지만 처리를 시작하지 않은 촬영을 대기 건수에 포함한다고 명시하고, 연속 촬영 중 설정이 같으므로 같은 추정치를 쓸 수 있다는 근거로 마무리했습니다.

**수정 전** · 초안 24문단 · 197–211행

Pacing rebases $\hat t_{\mathrm{drain}}$ at each draft completion because provisional backlog extensions use earlier sequence estimates that **can become stale as durations and admission state change**.
Using the updated sequence estimate $\hat P(S^{\mathrm{adm}}_{i,1})$, Pacing re-anchors the drain forecast at the current time as follows.

$$
\hat t_{\mathrm{drain}} \gets \mathrm{Now}() +\left\lceil N_{\mathrm{pend}}\cdot\hat P(S^{\mathrm{adm}}_{i,1}) \right\rceil.
$$

Here, $N_{\mathrm{pend}}$ is **the number of pending captures**, whose pacing decisions have occurred but whose draft sequences have not yet started.
Pacing increments this count after each pacing decision and decrements it when the corresponding draft sequence starts.
All pending captures share the configured draft stages $\mathit{Stages}$, which cannot change until the draft queue drains.
Backlog rebase therefore refreshes the forecast for all pending captures using the latest duration estimates and admission state.

**수정 후** · 현재 26문단 · [205–219행](3_2_draco.tex#L205-L219)

As draft sequences complete, **both the stage estimates and the set of enabled optional stages may change**.
To account for these changes, Pacing rebases $\hat t_{\mathrm{drain}}$ at each draft completion using the updated sequence estimate $\hat P(S^{\mathrm{adm}}_{i,1})$ as follows.

$$
\hat t_{\mathrm{drain}} \gets \mathrm{Now}() +\left\lceil N_{\mathrm{pend}}\cdot\hat P(S^{\mathrm{adm}}_{i,1}) \right\rceil.
$$

Here, $N_{\mathrm{pend}}$ is the number of captures for which Pacing has computed the delay but **the draft worker has yet to start the corresponding sequence**.
Pacing increments this count after each pacing decision and decrements it when the corresponding draft sequence starts.
All pending captures share the configured draft stages $\mathit{Stages}$, which cannot change until the draft queue drains.
Thus, Pacing can use **the same updated sequence estimate for all pending captures**.

## 유지한 부분

초안의 마지막 문단은 [현재 27문단](3_2_draco.tex#L221-L223)과 같습니다. Algorithm 1의 15행에서 신호 전달을 늦춰도 draft worker는 처리를 계속한다는 설명과 16행의 반환 절차를 유지했습니다. 표시 수식 9개, Algorithm 1, 표 2와 표 3도 이번 첨삭에서 바뀌지 않았습니다.
