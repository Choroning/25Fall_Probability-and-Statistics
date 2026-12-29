# [2025학년도 가을학기] 확률및통계

![Last Commit](https://img.shields.io/github/last-commit/Choroning/25Fall_Probability-and-Statistics)
![Languages](https://img.shields.io/github/languages/top/Choroning/25Fall_Probability-and-Statistics)

이 레포지토리는 확률및통계 과목의 강의 노트와 수업 결과물을 정리한 아카이브입니다.

*작성자: 박철원 (고려대학교(세종), 컴퓨터소프트웨어학과) - 2025년 기준 2학년*
<br><br>

## 📑 목차

- [레포지토리 소개](#about-this-repository)
- [강의 정보](#course-information)
- [사전 요구 사항](#prerequisites)
- [레포지토리 구조](#repository-structure)
- [라이선스](#license)

---


<br><a name="about-this-repository"></a>
## 📝 레포지토리 소개

- `Lecture-Notes/`에는 강의자료의 순서(`Lec##`)를 따른 강의 노트와 단원별 연습 문제, 풀이가 있습니다.
- `Lec09`는 수업에서 다루지 않은 최대 가능도 추정과 Bayesian 추론을 보충한 단원이므로, [진도 표](Course-Information.ko.md#5-주차별-계획-및-진도)의 어느 주차에도 대응하지 않습니다.
- `Lec10`은 수업에서 다루지 않은 Bootstrap과, 7강에서 짧게 다룬 순열 검정을 넓혀 보충한 단원이므로, 진도 표의 어느 주차에도 대응하지 않습니다.
- `Coursework/`에는 과제 안내문과 풀이, 해설, 실습 코드가 있으며, 과제 데이터는 각 항목의 `data/`에 있습니다.
- 모든 강의 노트는 영어(`.md`)와 한국어(`.ko.md`) 파일이 짝을 이룹니다.
- R 코드 파일에는 **Doxygen 스타일 헤더**가 있습니다.

> **🤖 생성형 AI 도구 사용**
> 이 과목은 생성형 AI 도구 사용을 권장하며, 이 레포지토리는 문서화에 [Claude Code](https://claude.ai/download)를 사용합니다.

<br><a name="course-information"></a>
## 📚 강의 정보

- **학기:** 2025학년도 가을학기 (9월 - 12월)
- **소속:** 고려대학교(세종)

|학수번호      |강의명    |이수구분|교수자|개설학과|
|:----------:|:-------|:----:|:------:|:----------------|
|`DCCS221-00`|확률및통계(영강)|전공필수|서민석 교수|컴퓨터소프트웨어학과|

### 과목 개요

컴퓨터과학 전공자를 위해 확률론에서 확률 변수와 확률 분포, 추정과 가설 검정, 비모수 통계까지 확률과 통계의 기초를 소개하는 과목으로, 영어로 강의하며 배운 이론을 R 프로그래밍으로 실습합니다. 교수자, 수업 일정, 평가, 수업 운영 규정, 진도는 [강의 정보 문서](Course-Information.ko.md)에 정리했습니다.

<br><a name="prerequisites"></a>
## ✅ 사전 요구 사항

- 고등학교 수준의 수학 이해
- 프로그래밍언어 하나 이상의 사용 경험(예: C, Python, R)
- R 인터프리터 설치

- **💻 개발 환경**

| 도구 | 회사 |  운영체제  | 비고 |
|:-----|:-------:|:----:|:------|
|RStudio|Posit PBC|macOS|실습과 과제의 R 코드 작성|

<br><a name="repository-structure"></a>
## 🗂 레포지토리 구조

```plaintext
25Fall_Probability-and-Statistics
├── Lecture-Notes               Lecture notes and exercises by lecture slides
├── Coursework                  Assignment handouts, solutions and explanations, lab code
├── images                      Figures for all documents
├── Course-Information.ko.md    Course operations
├── Course-Information.md
├── LICENSE                     Documentation license (CC BY-NC-SA 4.0)
├── LICENSE-CODE                Code license (PolyForm Noncommercial 1.0.0)
├── README.ko.md
└── README.md
```

단원 목록은 [`Lecture-Notes` 색인](Lecture-Notes/README.ko.md)에, 과제와 실습 자료는 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.

<br><a name="license"></a>
## 🤝 라이선스

이 레포지토리의 문서(강의 노트, 해설, 요약지)는 [CC BY-NC-SA 4.0](LICENSE), 코드는 [PolyForm Noncommercial 1.0.0](LICENSE-CODE)에 따라 배포됩니다. 강의자료와 교재에서 가져온 그림과 예제 코드, 강의가 배포한 과제 원본과 템플릿 코드는 원저작자에게 권리가 있으며 이 라이선스의 대상이 아닙니다.

---
