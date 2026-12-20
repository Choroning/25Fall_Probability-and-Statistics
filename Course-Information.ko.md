# 강의 정보

[레포지토리 안내](README.ko.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **최종 수정일:** 2026-12-20

## 목차

- [1. 교수자 및 연구실](#1-교수자-및-연구실)
- [2. 수업 일정 및 형식](#2-수업-일정-및-형식)
- [3. 평가](#3-평가)
- [4. 수업 운영 규정](#4-수업-운영-규정)
- [5. 주차별 계획 및 진도](#5-주차별-계획-및-진도)
- [6. 참고 자료](#6-참고-자료)

---

<br>

## 1. 교수자 및 연구실

- **교수자:** 서민석 교수 (Prof. Minseok Seo)
- **면담 시간:** 월요일 13:00 ~ 14:50, 화요일 15:00 ~ 17:00, 수요일 13:00 ~ 17:00이며, 교수실은 7-326A호입니다.

---

<br>

## 2. 수업 일정 및 형식

- **교과목 개요:** 컴퓨터과학 전공자를 위한 확률과 통계의 기초 입문 과목으로, 여러 곳에서 생산되는 데이터를 다루는 통계 기법의 이론을 다룹니다. 확률에서 데이터 분석까지 통계의 개념을 배우고, 강의에서 배운 이론을 R(통계 프로그래밍 언어)로 직접 구현해 실제 응용에 적용합니다.
- **이수구분:** 전공필수
- **개설학과:** 컴퓨터소프트웨어학과
- **수강 대상:** 2학년
- **선수 과목:** 고등학교 수준의 수학 이해가 필요하며, 프로그래밍 언어(C, C++, C#, Java, Python, R, SAS 등)는 어느 것이든 도움이 됩니다.
- **학점:** 3학점 (주 3시간)
- **수업 시간:** 월요일 4교시(12:00 ~ 13:00), 수요일 5~6교시(13:00 ~ 14:50)
- **강의실:** 7-315호
- **수업 형식:** 영어로 강의하며, 강의, 토론, 실습, 개인 활동, 퀴즈, 질의응답으로 진행합니다. Blackboard에 올린 강의자료로 강의하고, 수업에서 배운 이론은 R 프로그래밍으로 구현합니다.
- **강의 홈페이지:** Blackboard (강의자료 배포)

---

<br>

## 3. 평가

| 항목 | 비율 |
|:-----|-----:|
| 중간고사 | 30% |
| 기말고사 | 30% |
| 과제 | 30% |
| 출석 | 10% |

- **성적:** 평가 결과를 학생에게 피드백합니다.
- **과제:** 기본적인 확률과 통계 문제를 푸는 과제 2\~4회와 R 프로그래밍으로 데이터를 분석하는 실습 과제 2\~4회를 합해 총 4\~6회의 과제를 냅니다. 과제의 해설은 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.
- **중간고사:** 8주차에 치렀습니다.
- **중간고사 범위:** `Chap1.WarmUp_R_Programming`부터 `Chap5.ContinuousRV_NormalDistribution`까지입니다. 강의 노트로는 1\~5강에 해당합니다.
- **기말고사:** 16주차 수요일(12/17)에 실제 데이터를 R로 분석하는 실기 시험으로 치렀습니다.
- **기말고사 범위:** `Chap6.HypothesisTest`부터 `Chap8.NonparametricTest`까지입니다. 강의 노트로는 6\~8강에 해당합니다.

---

<br>

## 4. 수업 운영 규정

- **출석:** 출석을 확인합니다.
- **생성형 AI 사용:** 기말고사에서는 시험 데이터를 ChatGPT, Gemini 같은 상용 LLM에 직접 업로드하는 것을 금지하고, 그 밖에는 AI 도구를 적극 활용하도록 권장했습니다.
- **표절과 부정행위:** 친구와 상의할 수는 있지만 R 코드를 베끼는 것은 엄격히 금지됩니다.

---

<br>

## 5. 주차별 계획 및 진도

| 주차 | 수업일 (월, 수) | 계획된 주제 | 진행한 강의자료 |
|:-----|:-----|:-----|:-----|
| 1주차 | 9/1, 9/3 | 오리엔테이션(데이터 요약), R 설치 | - |
| 2주차 | 9/8, 9/10 | 확률론, 기초 시각화를 위한 R 프로그래밍 | Chap1.WarmUp_R_Programming<br>Chap2.Probability Theory |
| 3주차 | 9/15, 9/17 | 확률변수, R 기초 문법 I | - |
| 4주차 | 9/22, 9/24 | 이산확률분포, R 기초 문법 II | Chap3.RandomVariable |
| 5주차 | 9/29, 10/1 | 연속확률분포 | - |
| 6주차 | 10/6, 10/8 | 정규분포, R 고급 문법 I | 추석 연휴 휴강 |
| 7주차 | 10/13, 10/15 | 기술 통계, R 고급 문법 II | Chap4.DiscreteRV<br>Chap5.ContinuousRV_NormalDistribution<br>HW1 |
| 8주차 | 10/20, 10/22 | 중간고사 | 중간고사 |
| 9주차 | 10/27, 10/29 | 추정과 표본분포, R 프로그래밍을 이용한 사례 연구 I | - |
| 10주차 | 11/3, 11/5 | 추론과 가설검정, R 프로그래밍을 이용한 사례 연구 II | Chap6.HypothesisTest |
| 11주차 | 11/10, 11/12 | 두 집단의 비교, R 프로그래밍을 이용한 사례 연구 III | - |
| 12주차 | 11/17, 11/19 | 이산형 자료 분석, R 프로그래밍을 이용한 사례 연구 IV | - |
| 13주차 | 11/24, 11/26 | 분산분석, R 프로그래밍을 이용한 사례 연구 V | - |
| 14주차 | 12/1, 12/3 | 단순 선형 회귀와 상관, R 프로그래밍을 이용한 사례 연구 VI | Chap7.StatisticalAnalysisSummary<br>HW3 |
| 15주차 | 12/8, 12/10 | 비모수 통계 분석, R 프로그래밍을 이용한 사례 연구 VII | Chap8.NonparametricTest |
| 16주차 | 12/15, 12/17 | 기말고사 | 기말고사 |

---

<br>

## 6. 참고 자료

| 유형 | 내용 |
|:-----|:-----|
| 교재 | 지정 교재 없음 |
| 강의자료 | 교수자 제공 장별 슬라이드 (Blackboard, 영어) |
| 참고 도서 | A. J. Hayter, *Probability and Statistics for Engineers and Scientists*, 4th ed. Boston, MA, USA: Brooks/Cole, Cengage Learning, 2012. |
| 참고 도서 | Forward-Looking Probability and Statistics (Kor. Version) |
| 참고 도서 | D. Dalpiaz, *Applied Statistics with R*, 2020. [Online]. Available: http://daviddalpiaz.github.io/appliedstats/ University of Illinois at Urbana-Champaign의 STAT 420 과목을 위해 쓴 온라인 교재입니다. |
| 보충 단원 참고 자료 | 9강은 C. Piech, *Probability for Computer Scientists*, Stanford CS109 강의 노트 (<https://chrispiech.github.io/probabilityForComputerScientists/>)를, 10강은 A. Adhikari, J. DeNero, and D. Wagner, *Computational and Inferential Thinking: The Foundations of Data Science*, 2nd ed. (<https://inferentialthinking.com/>)를 주로 따랐습니다. |
