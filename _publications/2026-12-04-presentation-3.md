---
title: "[PT] LLM 코드 진화를 활용한 Anytime 다중 에이전트 경로 탐색의 Destroy 휴리스틱 설계"
collection: publications
category: conferences
permalink: /publication/2026-12-04-presentation-3
excerpt: '`Keywords: Multi-Agent Path Finding (MAPF), MAPF-LNS, Destroy Heuristic, Anytime Planning, Large Language Model, Evolution of Heuristics, Stage-Guided Evolution (STEvo), delay-AUC, MovingAI Benchmark`'
date: 2026-12-04
venue: '2026 대한산업공학회 추계학술대회'
paperurl: '/files/presentation3.pdf'
citation: '<strong>Jang, H.</strong>, & Kim, Y.* (2026). &quot;LLM 코드 진화를 활용한 Anytime 다중 에이전트 경로 탐색의 Destroy 휴리스틱 설계.&quot; <i>2026 대한산업공학회 추계학술대회</i>.'
---

# Abstract
다중 에이전트 경로 탐색(Multi-Agent Path Finding, MAPF)은 자동화 물류창고에서 수백 대의 로봇이 좁은 통로를 공유하며 서로 충돌 없이 목적지에 도달해야 하는 문제다. 현실적 해법인 MAPF-LNS는 제한 시간 안에서 일부 에이전트의 경로만 반복적으로 '허물고(destroy) 다시 계획(repair)'하며, 이때 '어느 에이전트를 다시 계획할지' 고르는 **destroy 휴리스틱**이 anytime 성능을 좌우한다. 그러나 기존 destroy 휴리스틱은 전문가가 손으로 설계하여, 맵·상황이 바뀌면 재설계가 필요하다.

본 발표는 destroy 규칙을 **실행 가능한 Python 코드**로 보고, 대규모 언어 모델(LLM)로 한 번에 한 단계씩(stage) 자동 진화시키는 **STEvo(Stage-Guided Evolution)** 프레임워크를 제안한다. destroy 함수를 scoring → seed → expansion → fill 네 단계로 구조화하고, LLM이 부모 규칙의 실행 trace를 진단한 뒤 한 단계만 수정하며, UCB1 기반 밴딧으로 다섯 연산자를 배분한다. 평가는 repair를 고정한 MAPF-LNS에서 ADDRESS(AAAI 2025) 대비 delay-AUC로 측정한다. LLM은 오프라인에서만 동작하고, 최종 규칙은 LLM 호출 없이 실행된다.

<br/>

# Presentation
<iframe src="/files/presentation3.pdf#toolbar=0&navpanes=0&scrollbar=0" width="800" height="600" style="display: block; margin: auto; border: none;"></iframe>

<br/>

# Key Contributions
- **STEvo (Stage-Guided Evolution):** destroy 함수를 scoring → seed → expansion → fill 네 단계로 나누고, 한 세대에 한 단계만 수정하여 MAPF destroy 코드를 진화시키는 프레임워크
- **Trace 진단 기반 편집(G1):** LLM이 부모 규칙의 실행 trace를 먼저 진단한 뒤 네 단계 중 하나만 코드로 수정
- **연산자 배분:** 다섯 연산자에 대한 UCB1 스타일 밴딧으로 변이 연산자를 적응적으로 할당
- **LLM 호출 없는 최종 규칙:** 진화는 오프라인에서만 LLM을 사용하고, 산출된 규칙은 가독성 있는 Python 코드로 LLM 없이 실행

<br/>

# Experimental Setup
- **Benchmarks:** MovingAI 표준 벤치마크 10종 (warehouse, Berlin, den520d, Paris, empty, ost003d, brc202d, random, room, maze)
- **Agents:** 맵당 200–700대
- **Data Split:** 맵당 시나리오 5개(training) · 20개(held-out) 분리하여 과적합 배제
- **Solver:** MAPF-LNS, PP repair, k = 8, T = 60초
- **LLM:** GPT-4o, 맵당 241회 평가
- **Metric:** delay-AUC (anytime, held-out 20개 시나리오 평균) — ADDRESS 대비 개선율(%)
- **Baselines:** 규칙 기반(ADDRESS, MAPF-LNS2, RandomWalkProb, BALANCE, Random) 및 LLM 기반(EoH, ReEvo, HSEvo, HiFo-Prompt)

<br/>

# Key Results
- **맵 평균 delay-AUC를 ADDRESS 대비 11.21% 개선** — 비교 기법 중 최고 (193회 평가로도 11.80%)
- 10개 맵 모두에서 EoH를 상회, HSEvo와는 유의한 차이 없음
- 맵별 최대 개선: **warehouse 31.1%, Berlin 25.6%, den520d 19.6%**
- **Ablation:** stage edit(G1) 제거 시 맵 평균 개선이 11.21% → 3.01%로 하락, 10개 중 8개 맵·200개 중 152개 시나리오에서 우세 (p = 0.014)

<br/>

# Authors
장현종 (Jang, H.)¹ · 김영훈 (Kim, Y.)²·\* — ¹경희대학교 인공지능학과, ²경희대학교 산업경영공학과 (\*교신저자)

<br/>

# Acknowledgement
본 연구는 과학기술정보통신부의 재원으로 한국연구재단의 지원을 받아 수행되었음 (No. NRF RS-2024-00352587).
