---
order: 3
title: 도서 next-item 추천 대회
nav: 도서 추천 대회
summary: 읽기 이력으로 다음에 읽을 책을 예측하는 추천 모델. 후보를 넓게 모은 뒤 두 reranker로 다시 순위를 매긴다
description: 사용자 46,272명의 읽기 이력으로 다음에 읽을 책을 예측한 추천 대회. 후보 생성과 LightGBM, 신경망 reranker blend로 참가자 16명 가운데 최종 3위를 한 개인 프로젝트
lede: 사용자 46,272명의 읽기 이력으로 다음에 읽을 책을 예측해 20권씩 추천하는 수업 대회에 개인으로 참가했다. 후보를 넓게 모은 뒤 LightGBM과 신경망이 다시 순위를 매기는 2단계 구조로 참가자 16명 가운데 최종 3위를 했다.
meta:
  - { label: 역할, value: "개인전, 데이터 분석부터 검증 설계와 모델링까지" }
  - { label: 기간, value: 2026.10-12 }
  - { label: 데이터, value: "책 46,629권, 읽기 기록 1,933,780건", card: false }
  - { label: 기술, value: "Python, PyTorch, LightGBM, Hugging Face Transformers", card: "PyTorch, LightGBM, Transformers" }
  - { label: 상태, value: "최종 3위, 코드 공개" }
links:
  - { label: GitHub, url: "https://github.com/taejeong0416/book-next-item-recommender" }
result: 참가자 16명 가운데 최종 3위, private NDCG@20 0.36692(SASRec baseline 0.32153)
images:
  - { file: recsys-1.jpg, cap: "후보 생성부터 두 reranker의 blend까지 전체 구조", alt: "대회 데이터와 사전학습 모델 출력으로 사용자당 약 370권의 후보와 feature를 만들고, GBDT와 PLR 신경망의 점수를 섞어 20권을 고르는 구조도" }
  - { file: recsys-2.jpg, cap: "같은 시각에 등록된 기록의 순서를 분석한 결과", alt: "같은 시각 묶음은 파일 순서가 실제 읽은 순서와 거꾸로라는 분석과, 구성 요소마다 순서를 읽는 방식을 정리한 표" }
  - { file: recsys-3.jpg, cap: "단계별 public NDCG@20", alt: "수업 baseline MF 0.2158과 SASRec 0.32711, 다음 책 전이 표 0.2971, 세 모델 blend 0.3273, LightGBM reranker 0.3541, feature 추가와 설정 조정 0.36509, 최종 0.36784를 비교한 막대그래프" }
---

## 문제

정답은 사용자마다 한 권이고, 정답을 높은 순위에 올릴수록 점수가 높다. 책이 46,629권이라 인기 있는 책만 추천해서는 부족했다. 이미 읽은 책을 뺀 인기 상위 20권 안에 정답이 있는 사용자는 7.3%였다. 시리즈의 다음 권이나 같은 저자의 책을 읽는 경우가 많은데, 책 ID만 보는 모델은 이 관계를 직접 쓰지 못한다.

## 접근

사용자마다 후보 약 370권을 모으고, 후보마다 feature를 붙여 다시 순위를 매긴다.

- 다음 책 전이 표, SASRec, EASE의 상위 100권에 이력 시리즈의 다음 권과 같은 저자의 책을 더해 후보를 만든다.
- 모델 점수, 시리즈 진행도, 저자 일치, 최근 관심이 이어지는 정도를 feature로 만든다.
- 제목만으로 시리즈를 알기 어려운 책은 LLM으로 시리즈 이름, 권 번호, 장르를 뽑아 보강한다.
- LightGBM LambdaRank와 신경망이 후보를 각각 채점하고, 두 점수를 섞어 상위 20권을 낸다.

## 결과

<div class="key"><b>최종 3위</b><span>참가자 16명 기준. private NDCG@20은 0.36692이고, 수업에서 제공한 SASRec은 0.32153, MF는 0.21260이었다.</span></div>

| 구성 | public NDCG@20 |
|---|---|
| 다음 책 전이 표 | 0.2971 |
| 세 모델의 점수 blend | 0.3273 |
| LightGBM reranker 도입 | 0.3541 |
| feature 추가와 GBDT 설정 조정 | 0.36509 |
| 신경망 reranker blend(최종) | 0.36784 |

표의 값은 대회 중에 공개된 public 점수로, test 사용자 20%로 계산했다. 최종 순위는 다른 사용자 30%로 계산한 private 점수로 정했다.
{: .soft}

## 의사결정

public 점수가 오르는 제출을 따라가는 대신 로컬 검증으로 먼저 거르는 방법을 골랐다. public은 일부 사용자의 점수라 작은 차이를 믿기 어려워서, 모델을 고를 때 쓰지 않은 사용자에게서도 오른 변경만 비교 기준으로 삼았다. 모델을 개선할 때는 reranker에 없던 정보를 더하는 쪽을 골랐다. SASRec을 튜닝하면 단독 점수는 올랐지만, reranker를 거치면 이득이 거의 남지 않았기 때문이다.

<div class="trade"><div><h3>얻은 것</h3><p>제출하기 전에 변경의 효과를 판단할 수 있었고, 큰 단계에서는 로컬과 public의 순서가 같았다.</p></div><div><h3>포기한 것</h3><p>검증용 사용자에서 함께 오르지 않은 변경은 버려서, 실제로 도움이 됐을 작은 개선을 놓쳤을 수 있다.</p></div></div>

## 내 역할

개인전이라 데이터 분석, 검증 설계, 후보 생성, feature, reranker 학습, 제출, 코드 정리까지 혼자 맡았다. SASRec, EASE, LambdaRank, PLR embedding은 공개된 모델과 방법을 가져왔다. 같은 시각에 등록된 기록을 처리하는 전이 표, 시리즈 단위로 묶은 SASRec, 후보와 feature 구성은 이 데이터에 맞춰 설계했다.

## 한계

중간 모델을 분석해 보니 전체 사용자의 27.8%는 정답이 후보에 들지 않아 다시 순위를 매겨도 맞힐 수 없었다. 마지막에 신경망의 학습 데이터를 늘릴지는 로컬 차이가 작아 public 점수까지 보고 정했다.
