---
title: "긴 도구 작업을 학습할 때, 결과를 만든 모델 버전과 실제 답변 길이를 함께 고려해 점수를 계산하는 방법입니다."
date: 2026-11-29T07:34:10+09:00
draft: false
description: "SPO++는 SPO의 단일 rollout 구조와 terminal outcome을 유지하면서, 요청을 보낼 때 prompt 기준선을 고정하고 결과를 생성한 정책 버전의 시점에 맞춰 기록한다. 또한 trajectory별 advantage를 actor loss가 사용하는 action-token 기준으로 표준화한다."
tags: ["Agentic Reinforcement Learning / LLM Post-Training", "논문 분석", "논문 리뷰", "Single-stream Policy Optimization", "persistent prompt baseline", "policy event"]
categories: ["논문분석"]
---


긴 도구 작업을 학습할 때, 결과를 만든 모델 버전과 실제 답변 길이를 함께 고려해 점수를 계산하는 방법입니다.

**무엇이 문제였나** — 도구를 쓰는 데 걸리는 시간이 제각각이면, 같은 문제의 여러 시도가 모두 끝날 때까지 기다리는 방식은 학습을 늦출 수 있습니다.
**어떻게 풀었나** — SPO++는 요청을 보낼 때 그 문제의 기준선을 기록하고, 결과가 돌아오면 결과를 만든 모델 버전에 맞춰 반영합니다.
**그래서 뭐가 좋아졌나** — 또 답변 길이를 계산에 반영합니다. 논문 실험에서는 세 가지 설정의 학습 보상 곡선 면적이 SPO보다 컸습니다.

> 같은 문제를 여러 번 풀 때 과거의 성공과 실패를 다음 시도의 기준으로 삼는다고 생각해 보세요. 이 방법은 결과가 도착한 순서 대신 답을 만든 모델 버전을 기준으로 기록하고, 답변 길이도 점수 계산에 반영합니다.

## 논문 정보

Kai Ruan, Jinghao Lin, Qianshan Wei, Ziqi Zhou, Zihe Huang · Gaoling School of Artificial Intelligence, Renmin University of China; Independent Researcher; Institute of Automation, Chinese Academy of Sciences; Duke University; Institute of Computing Technology, · arXiv:2608.24870v1 [cs.AI] (preprint) · 2026

## 왜 중요한가

도구를 여러 단계 사용하는 작업에서는 시도마다 완료 시간이 다릅니다. SPO++는 각 시도의 결과를 만든 모델 버전과 연결하고, 실제로 생성한 행동 단위 수를 점수 계산에 반영합니다. 논문은 이를 통해 같은 문제의 시도들을 모두 기다리지 않는 학습 방식에서 보상 곡선이 어떻게 달라지는지 비교했습니다.

## 핵심 지표

| 지표 | 값 | 설명 |
|---|---|---|
| ALFWorld 0.8B Δ area | **+19.00 ± 8.95percentage p** | Qwen3.5-0.8B ALFWorld matched runs에서 SPO++와 SPO의 normalized reward-curve area 차이(mean ± sample s.d.). |
| ALFWorld 2B Δ area | **+15.92 ± 10.25percentage p** | Qwen3.5-2B ALFWorld matched runs에서 SPO++와 SPO의 normalized reward-curve area 차이(mean ± sample s.d.). |
| Math-TIR 0.8B Δ area | **+2.50 ± 1.64percentage p** | Qwen3.5-0.8B Math-TIR matched runs에서 SPO++와 SPO의 normalized reward-curve area 차이(mean ± sample s.d.). |
| Action-token normalization Δ C10 | **+10.70 ± 3.98percentage p** | Qwen3.5-0.8B ALFWorld 10-step, 3-seed matched ablation에서 action-token 정규화와 trajectory 정규화 간 C10 차이(mean ± sample s.d.). |

## 어떻게 동작하나

GRPO 계열은 같은 prompt의 여러 rollout이 끝나야 비교 기준을 만들 수 있다. SPO는 prompt별 성공·실패 evidence (α_x, β_x)에서 v̂_x = α_x/(α_x+β_x)를 계산해 prompt당 online rollout 하나로 advantage를 구한다. SPO++는 요청을 보낼 때 기준선을 고정하고, 결과를 받은 순서가 아니라 결과를 만든 정책 버전의 event coordinate z에 연결한다. 고정 retention ρ = 0.875로 과거 evidence를 반영한다. Trajectory whitening은 trajectory별 가중 평균을 0으로 만들지만, token-mean actor loss가 보는 Σ_i L_iÂ_i/Σ_i L_i는 일반적으로 0이 아닐 수 있다. SPO++는 Equation 6에서 valid generated action token 수 L_i를 가중치로 사용해 advantage를 표준화한다. 두 recipe 모두 policy version별 first-completed request를 모으고 새 parameter 공개 때 old-policy work를 drain하며 token importance ratio 상한을 2로 둔다. SPO++는 negative Dual-Clip c = 2, SPO는 c = 10을 사용한다. 실험은 128개 canonical ALFWorld task에서 Qwen3.5-0.8B와 2B를 각각 50 plotted step(방법당 6,400 online trajectories) 비교했고, 1,500-prompt DAPO-Math-17K split의 native Python tool Math-TIR에서는 Qwen3.5-0.8B를 100 step(방법당 25,600 online trajectories) 비교했다. ALFWorld에는 trapezoidal AUC, Math-TIR에는 step mean을 사용했다. Matched independent runs은 각각 3·4·5회였다. Table 1의 area 차이는 +19.00 ± 8.95, +15.92 ± 10.25, +2.50 ± 1.64 percentage points였으며, ALFWorld 7개 run 모두 area가, 7개 중 6개는 final-five end reward가 개선됐다. Math-TIR에서는 5개 중 4개 run에서 두 지표가 모두 개선됐다. p값이나 형식적 유의성 검정은 보고되지 않았다.

핵심 수식:

```
\mu_{\mathrm{tok}}=\frac{\sum_i L_iA_i}{\sum_iL_i},\quad \sigma^2_{\mathrm{tok}}=\frac{\sum_iL_i(A_i-\mu_{\mathrm{tok}})^2}{\sum_iL_i-1},\quad \hat{A}^{\mathrm{tok}}_i=\frac{A_i-\mu_{\mathrm{tok}}}{\sigma_{\mathrm{tok}}+10^{-8}}\n\alpha_q=e^{-(z_q-z_0)}\alpha_0+\sum_{i\in H_q(x)}e^{-(z_q-z_i)}R_i,\quad \beta_q=e^{-(z_q-z_0)}\beta_0+\sum_{i\in H_q(x)}e^{-(z_q-z_i)}(1-R_i),\quad \hat{v}_q=\frac{\alpha_q}{\alpha_q+\beta_q}
```

L_i는 trajectory i의 valid generated action token 수이며 observation과 padding은 제외한다. A_i는 terminal outcome advantage, μ_tok와 σ_tok는 action-token 가중 평균과 표준편차다. z_i는 trajectory를 생성한 policy-event coordinate, H_q(x)는 dispatch 전에 보이는 task x의 outcome 집합이다. R_i ∈ {0,1}은 terminal outcome, α_q와 β_q는 성공·실패 evidence, v̂_q는 prompt baseline이다.

## 한계와 주의할 점

- 실험은 작은 Qwen3.5 모델과 제한된 학습 예산에 한정된다. 더 큰 모델, 긴 학습 구간, 분포 밖 task에 대한 검증은 보고되지 않았다.
- 비동기 학습을 동기로 제시하지만 wall-clock latency, throughput, 개선당 GPU-hour 등 실행 효율의 정량 수치는 보고되지 않았다.
- End-to-end 비교에서는 event-time tracking, retention, negative Dual-Clip c가 함께 달라진다. 따라서 event-time memory나 Dual-Clip의 독립 효과를 비교 결과만으로 분리할 수 없다.
- Normalization ablation은 10 step·3 seeds에 한정되고 centering과 batchwise scaling을 동시에 바꾼다. 각 효과를 따로 나누거나 형식적 유의성 검정을 하지는 않았다.
- Persistent prompt value에는 반복 가능한 task identity와 offline initialization이 필요하다. First-completed 수집은 짧은 trajectory에 치우칠 수 있고, outcome-level credit에는 sparse-reward cold-start 문제가 남는다.
- Task identity가 충돌하거나 빠지면 서로 다른 문제의 성공·실패 evidence가 하나의 baseline에 합쳐질 수 있다.
- First-completed 수집에서 짧은 trajectory가 completion queue를 반복해서 차지하면 token count와 advantage의 상관이 생길 수 있다.
- Old-policy rollout이 현재 actor와 크게 어긋난 상태에서 쓰이면 behavior-policy mismatch가 생길 수 있다. 논문은 새 parameter 공개 시 old-policy work를 drain하고 token importance ratio 상한을 2로 둔다.
- Verifier가 성공·실패를 잘못 판정하면 결과가 persistent α·β와 terminal advantage에 반영되어 해당 task의 baseline을 오염시킬 수 있다.

## 시스템 적용 아이디어

논문의 기법을 비슷한 구조를 가진 시스템에 옮길 때의 적용 지점이다.

### Actor loss와 같은 기준으로 advantage 정규화하기

비동기 RL actor update에서 trajectory마다 계산한 scalar A_i를 token에 broadcast하기 전에 Equation 6의 action-token 정규화를 적용한다. L_i에는 observation과 padding을 제외한 valid generated action token만 포함한다. μ_tok와 σ_tok을 계산한 뒤 trajectory의 모든 valid token에 같은 표준화 advantage를 전달한다. Terminal reward와 token-mean loss는 유지한다. 논문은 이 정규화 기준만 바꾼 ablation을 보고했다.

**적용 지점** — 비동기 RL actor update의 advantage 정규화 단계

**기대 효과** — Qwen3.5-0.8B ALFWorld의 10-step·3-seed matched ablation에서 action-token normalization은 trajectory normalization보다 C10을 +10.70 ± 3.98 percentage points 높였다.

### Policy event ID로 prompt baseline 원장 만들기

Rollout dispatch queue에 task_id, policy_event_id, dispatch snapshot과 baseline snapshot을 함께 기록하고 dispatch 때 v̂을 고정한다. 반환된 terminal outcome은 이를 생성한 event coordinate z에 연결한다. 논문은 fixed ρ = 0.875의 geometric retention으로 Equation 3을 계산한다. 동일한 visible history H_q(x)와 event coordinate에서 receipt 순서를 바꾸는 replay로 순서 불변성을 점검할 수 있다. Event-time memory만의 독립적인 수치 이득은 논문에서 분리 보고되지 않았다.

**적용 지점** — 비동기 rollout 수집기와 prompt baseline 저장소

**기대 효과** — 고정된 H_q(x)와 event coordinate에서는 Equation 3이 receipt 순서에 불변이다(부동소수점 합산 오차 제외). 이 성질은 수식에 따른 것이며 event-time memory 자체의 독립 수치 이득은 보고되지 않았다.

### First-completed의 짧은 궤적 편향 점검하기

First-completed collection은 대기 시간을 줄이지만 짧은 trajectory가 completion queue를 반복해서 차지할 수 있다. 수집기에 action token 수, completion rank, terminal reward를 함께 기록하고 길이별 선택 빈도와 reward를 비교한다. 이 방식이 유발하는 편향이나 보정 효과의 수치 이득은 논문에서 보고되지 않았다.

**적용 지점** — Asynchronous first-completed rollout collector

**기대 효과** — 짧은 trajectory가 학습 batch를 지배하는지 확인하고 길이와 advantage의 관계를 점검할 수 있다. 편향 보정의 수치 이득은 논문에 보고되지 않았으므로 별도 검증이 필요하다.

### 변경 요소별 RL 품질 게이트

End-to-end SPO++는 event-time tracking, retention, negative Dual-Clip c를 함께 변경한다. Recipe release pipeline에서 action-token normalization, event-time tracker, Dual-Clip c = 2를 별도 matched arm으로 비교한다. 각 arm에서 reward-curve area, final-five reward, PPO KL, clip fraction, gradient norm을 기록해 보상과 최적화 안정성을 함께 살핀다. 구성요소별 gate 자체의 추가 수치 이득은 논문에서 측정되지 않았다.

**적용 지점** — 비동기 RL training recipe의 release 및 validation pipeline

**기대 효과** — 논문의 normalization ablation에서는 action-token normalization이 C10을 +10.70 ± 3.98 percentage points 높였다. 구성요소별 gate는 이 결과를 다른 변경의 효과와 구분하는 데 도움을 주지만 gate 자체의 수치 이득은 별도 측정이 필요하다.

## 단계별 도입 로드맵

| 단계 | 목표 | 액션 | 기대 효과 |
|---|---|---|---|
| Phase 1 | 비동기 학습 데이터의 정합성과 기준선 재현성 확보 | 각 rollout에 task_id, policy_snapshot_id, dispatch timestamp, receipt timestamp, valid_action_token_count, verifier outcome을 기록한다. 같은 visible history H_q(x)에서 receipt 순서만 바꾼 replay를 실행해 Equation 3의 순서 불변성과 task ID 혼입 여부를 점검한다. | 온라인 업데이트 전에 task와 baseline 연결 오류 및 completion-order 의존성을 확인하고, 수집기가 재현 가능한 evidence를 생성하게 한다. |
| Phase 2 | SPO++ 구성요소의 독립 효과 검증 | 동일 checkpoint, task set, decoding, trajectory budget과 matched seeds에서 trajectory 정규화, action-token 정규화, event-time tracker, retention, negative Dual-Clip c를 단계별로 비교한다. Reward-curve area와 final-five reward뿐 아니라 PPO KL, clip fraction, gradient norm을 기록하고 paired significance test를 추가한다. | 각 변경이 보상과 최적화 안정성에 미치는 영향을 분리해 확인한다. |
| Phase 3 | 제한 배포와 지속적 품질 관리 | Shadow 및 canary 단계에서 action-token normalization과 event-time memory를 적용하고 reward-curve area, final-five reward, PPO KL, clip fraction, gradient norm, completion latency, token-length distribution을 모니터링한다. 기준선 drift나 old-policy accumulation이 감지되면 관련 rollout을 점검하고 구성요소별로 되돌릴 수 있는 release gate를 둔다. | 학습 품질과 비동기 운영 상태를 함께 점검하고 문제가 생긴 구성요소를 확인해 복구한다. |

---

원문 PDF: `2026-08-26-spo-stream-aligned-policy-optimization-for-asynchronous-agentic-rl.pdf`
