# [Fall 2025] Probability and Statistics

![Last Commit](https://img.shields.io/github/last-commit/Choroning/25Fall_Probability-and-Statistics)
![Languages](https://img.shields.io/github/languages/top/Choroning/25Fall_Probability-and-Statistics)

This repository archives lecture notes and coursework for the Probability and Statistics course.

*Author: Cheolwon Park (Korea University Sejong, CSE) - Year 2 (Sophomore) as of 2025*
<br><br>

## 📑 Table of Contents

- [About This Repository](#about-this-repository)
- [Course Information](#course-information)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [License](#license)

---


<br><a name="about-this-repository"></a>
## 📝 About This Repository

- `Lecture-Notes/` holds lecture notes that follow the order of the lecture slides (`Lec##`), with exercises and solutions for each unit.
- `Lec09` is a supplementary unit on maximum likelihood estimation and Bayesian inference, which were not taught in class, so it does not correspond to any week of the [progress table](Course-Information.md#5-weekly-plan-and-progress).
- `Lec10` is a supplementary unit on the bootstrap, which was not taught in class, and on permutation tests, which Lecture 7 covered only briefly, so it does not correspond to any week of the progress table.
- `Coursework/` holds the assignment handouts, solutions, and explanations and the lab code, with the assignment data in each item's `data/`.
- Every lecture note comes as an English (`.md`) and Korean (`.ko.md`) pair.
- The R code files carry **Doxygen-style headers**.

> **🤖 Use of Generative AI Tools**
> This course encourages the use of generative AI tools; this repository uses [Claude Code](https://claude.ai/download) for documentation.

<br><a name="course-information"></a>
## 📚 Course Information

- **Semester:** Fall 2025 (September - December)
- **Affiliation:** Korea University Sejong

| Course&nbsp;Code| Course            | Type          | Instructor      | Department                              |
|:----------:|:------------------|:-------------:|:---------------:|:----------------------------------------|
|`DCCS221-00`|PROBABILITY AND STATISTICS|Major Required|Prof. Minseok&nbsp;Seo|Department of Computer Science and Software Engineering|

### Course Overview

An introduction to the foundations of probability and statistics for computer science students, from probability theory through random variables and probability distributions, estimation and hypothesis testing, to nonparametric statistics, taught in English with R programming practice on the theory. The instructor, schedule, assessment, course policies, and progress are in the [course information document](Course-Information.md).

<br><a name="prerequisites"></a>
## ✅ Prerequisites

- High school level mathematics
- Experience with at least one programming language (e.g., C, Python, R)
- R interpreter installed

- **💻 Development Environment**

| Tool | Company |  OS  | Notes |
|:-----|:-------:|:----:|:------|
|RStudio|Posit PBC|macOS|R code for the labs and assignments|

<br><a name="repository-structure"></a>
## 🗂 Repository Structure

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

The units are listed in the [`Lecture-Notes` index](Lecture-Notes/README.md), and the assignments and labs in the [`Coursework` index](Coursework/README.md).

<br><a name="license"></a>
## 🤝 License

The documents in this repository (lecture notes, explanations, and summary sheets) are licensed under [CC BY-NC-SA 4.0](LICENSE), and the code under [PolyForm Noncommercial 1.0.0](LICENSE-CODE). Figures and example code taken from lecture slides and textbooks, as well as assignment handouts and template code distributed by the course, belong to their original authors and are not covered by these licenses.

---
