# 강의 노트

[레포지토리 안내](../README.ko.md) | [English](README.md) | [한국어](README.ko.md)

> **최종 수정일:** 2026-12-29

## 강의 단원

| 단원 | 주제 | 문서 |
|:-----|:-----|:-----|
| [1강 R 프로그래밍 입문](Lec01_Introduction-to-R-Programming/) | 데이터 분석 언어로서의 R과 과목의 흐름, R과 RStudio 설치, IDE와 작업 공간, 패키지, 데이터 유형(벡터, 데이터 프레임, 행렬, 팩터), 값의 생성과 `rnorm`, 기술 통계량, 기본 그래픽과 ggplot2, CRAN Task View와 AI 도우미로 패키지 찾기 | [강의 노트](Lec01_Introduction-to-R-Programming/Concepts_Lecture.ko.md), [연습 문제](Lec01_Introduction-to-R-Programming/Exercises.ko.md), [풀이](Lec01_Introduction-to-R-Programming/Solutions.ko.md) |
| [2강 확률론](Lec02_Probability-Theory/) | 표본 공간과 사건, 사건의 연산, 확률의 정의와 성질, 조건부 확률, 곱셈 법칙, 독립, 전확률 공식, Bayes 정리 | [강의 노트](Lec02_Probability-Theory/Concepts_Lecture.ko.md), [연습 문제](Lec02_Probability-Theory/Exercises.ko.md), [풀이](Lec02_Probability-Theory/Solutions.ko.md) |
| [3강 확률 변수와 확률 분포](Lec03_Random-Variables-and-Probability-Distributions/) | 확률 변수, 이산 확률 변수와 연속 확률 변수, 확률 질량 함수와 확률 밀도 함수, 누적 분포 함수, 결합 분포, 확률 변수의 독립, 기댓값, 분산과 표준 편차, 공분산 | [강의 노트](Lec03_Random-Variables-and-Probability-Distributions/Concepts_Lecture.ko.md), [연습 문제](Lec03_Random-Variables-and-Probability-Distributions/Exercises.ko.md), [풀이](Lec03_Random-Variables-and-Probability-Distributions/Solutions.ko.md) |
| [4강 이산 확률 변수](Lec04_Discrete-Random-Variables/) | 이산 균등 분포, Bernoulli 분포, 이항 분포, 초기하 분포, Poisson 분포, 기하 분포, 음이항 분포 | [강의 노트](Lec04_Discrete-Random-Variables/Concepts_Lecture.ko.md), [연습 문제](Lec04_Discrete-Random-Variables/Exercises.ko.md), [풀이](Lec04_Discrete-Random-Variables/Solutions.ko.md) |
| [5강 연속 확률 변수와 정규 분포](Lec05_Continuous-Random-Variables-and-Normal-Distribution/) | 연속 균등 분포, 표준 정규 분포와 정규 분포, 정규 분포표, 이항 분포의 정규 근사, 카이제곱 분포, t 분포, F 분포, 중심 극한 정리 | [강의 노트](Lec05_Continuous-Random-Variables-and-Normal-Distribution/Concepts_Lecture.ko.md), [연습 문제](Lec05_Continuous-Random-Variables-and-Normal-Distribution/Exercises.ko.md), [풀이](Lec05_Continuous-Random-Variables-and-Normal-Distribution/Solutions.ko.md) |
| [6강 가설 검정](Lec06_Hypothesis-Testing/) | 통계량과 추정량, 불편성, 표본 평균의 표본 분포, 추정, 귀무가설과 대립가설, 제1종 오류와 제2종 오류, 혼동 행렬, Z 통계량, 유의 확률(p-value)과 유의수준, 단일 표본 Z 검정, 독립 2표본 t 검정과 대응 표본 t 검정, Chebyshev 부등식과 큰 수의 법칙 | [강의 노트](Lec06_Hypothesis-Testing/Concepts_Lecture.ko.md), [연습 문제](Lec06_Hypothesis-Testing/Exercises.ko.md), [풀이](Lec06_Hypothesis-Testing/Solutions.ko.md) |
| [7강 통계 분석](Lec07_Statistical-Analysis/) | 통계 분석 방법의 선택, 회귀 모형과 변수 유형, 반응 변수 유형별 모형, 두 집단의 비교, 분산 분석과 Kruskal-Wallis 검정, 상관 분석과 회귀 분석, 카이제곱 검정과 Fisher의 정확 검정 | [강의 노트](Lec07_Statistical-Analysis/Concepts_Lecture.ko.md), [연습 문제](Lec07_Statistical-Analysis/Exercises.ko.md), [풀이](Lec07_Statistical-Analysis/Solutions.ko.md) |
| [8강 비모수적 방법](Lec08_Nonparametric-Approaches/) | t 검정의 가정, 정규성을 확인하는 세 가지 방법, 정규성을 벗어난 자료의 변환, Wilcoxon 순위합 검정과 Z 근사, 비모수 검정의 한계, 검정력 비교 | [강의 노트](Lec08_Nonparametric-Approaches/Concepts_Lecture.ko.md), [연습 문제](Lec08_Nonparametric-Approaches/Exercises.ko.md), [풀이](Lec08_Nonparametric-Approaches/Solutions.ko.md) |

## 보충 단원

수업에서 다루지 않은 추정과 검정의 일반적인 방법을, 공개된 강의 노트와 교재를 따라 보충한 단원입니다.

| 단원 | 주제 | 문서 |
|:-----|:-----|:-----|
| [9강 최대 가능도 추정과 Bayesian 추론](Lec09_Maximum-Likelihood-and-Bayesian-Inference/) | 가능도 함수와 로그 가능도, Bernoulli 분포, Poisson 분포, 정규 분포의 최대 가능도 추정, `optimize`와 `optim`을 이용한 수치 최적화, 불변성과 점근 정규성, Fisher 정보와 Wald 구간, 음의 로그 가능도와 손실 함수, 사전 분포와 사후 분포, 베타 분포와 켤레 사전 분포, 사후 평균과 MAP 추정값, 신용 구간, 사후 예측 확률과 Laplace 평활, 정규 분포 평균의 Bayesian 추론 | [강의 노트](Lec09_Maximum-Likelihood-and-Bayesian-Inference/Concepts_Lecture.ko.md) |
| [10강 Bootstrap과 순열 검정](Lec10_Bootstrap-and-Permutation-Tests/) | 경험 분포와 대입 원리, Bootstrap 표본, Bootstrap 표준 오차와 백분위수 신뢰 구간, 중앙값과 두 집단 평균 차이의 Bootstrap, boot 패키지, Bootstrap이 맞지 않는 경우, 정확한 순열 분포, Monte Carlo 순열 검정과 그 오차, A/B 검정, 부호 뒤집기 검정 | [강의 노트](Lec10_Bootstrap-and-Permutation-Tests/Concepts_Lecture.ko.md) |
