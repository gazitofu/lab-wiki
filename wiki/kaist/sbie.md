# 시스템생물학 및 바이오영감공학 연구실

**바이오및뇌공학과 · 조광현 교수**

- 영문 이름: Laboratory for Systems Biology and Bio-Inspired Engineering (SBiE)[^home]
- 분야: 세포 상태와 유전자 조절망의 계산 모형, 세포별 분자 자료의 측정·분석, 뇌 연결망과 바이오영감공학[^dept][^focus]
- 대분야: 기초생명·생물물리, 컴퓨팅·AI
- 태그: 바이오정보학·계산생물학[^bioinfo], 제어 이론·제어 공학[^control], 세포 운명·분화·발생[^fate], 신경영상 분석·뇌 연결망[^brain]
- 홈페이지: <https://sbie.kaist.ac.kr/>
- 근거와 출처: [시스템생물학 및 바이오영감공학 연구실 근거 페이지](sbie-sources.md)

> 세포와 뇌의 연결망을 컴퓨터로 표현해 생물의 상태가 바뀌는 원리를 연구하고, 원하는 상태로 변화를 유도할 계산 방법과 생명 원리를 응용한 전자회로를 개발한다.[^intro][^focus]

## 무엇을 연구하나

유전자와 단백질은 서로 작용하며 세포 기능을 조절한다. 연구실은 이 관계를 유전자 조절망(유전자의 작동을 조절하는 요소와 그 관계를 나타낸 연결망)으로 표현해 여러 요소의 변화를 모델링한다.[^bioinfo] 여러 요소의 변화가 시간이 지나며 어떻게 맞물리는지 계산하고, 계산 결과를 생물 실험에 비춰 보는 시스템생물학(생물의 구성 요소가 상호작용해 나타내는 기능을 연구하는 학문)을 수행한다.[^intro][^focus]

연구실은 세포의 상태가 바뀔 때 세포별로 어떤 유전자가 얼마나 작동했는지 보여 주는 전사체(세포나 조직에서 유전자의 정보를 옮겨 적은 리보핵산 분자의 집합)를 측정하고 분석한다. 조직 속 위치를 함께 기록한 공간전사체(조직 안 위치 정보와 연결해 측정한 전사체)도 다룬다. 세포별 또는 조직의 위치별로 여러 분자 자료를 측정·분석해 어떤 조절 관계가 분화와 노화, 암화에 따른 상태 변화를 이끄는지 연구한다.[^omics]

시뮬레이션(실제 또는 가상의 시스템을 모형으로 구현해 그 거동을 살피는 방법)으로 조절망의 상태가 어떤 조건에서 달라지고 그 변화가 되돌아갈 수 있는지 조사한다. 암세포의 조절 관계를 표현하는 계산 모형을 만들고, 환자별 유전 변이가 그 모형에서 나타나는 약물 반응에 어떻게 영향을 주는지 연구한다.[^focus]

뇌는 여러 영역의 연결망으로 다룬다. 뇌영상에서 영역 사이의 연결을 추정하는 분석법을 연구해 그 구조와 움직임의 원리를 살핀다. 생명 시스템에서 찾은 설계 원리를 전자회로와 음성 인식에도 적용한다. 연구실은 생명현상의 작동 원리를 모방해 공학 시스템을 만드는 바이오영감공학을 연구 분야로 삼는다.[^focus]

## 주요 연구 주제

### 세포별 분자 자료와 상태 전이

연구실은 세포별 분자 자료를 분석해 세포 운명(세포가 앞으로 갖게 될 유형이나 기능적 상태)이 정해지는 과정의 조절 원리를 연구한다.[^fate] 세포 상태 전이(세포가 한 기능적 상태에서 다른 상태로 바뀌는 과정)가 진행되는 동안 측정한 세포별 전사체를 함께 분석해 순방향과 역방향의 조절 관계를 살피는 방법도 제안했다.[^focus][^p3]

### 생물 연결망 제어와 암·노화의 가역화

생물 연결망의 동역학(구성 요소의 상태와 관계가 시간에 따라 변하는 양상)을 분석하고, 특정 상태로 변화를 유도할 입력을 계산하는 제어법을 개발한다.[^control] 암과 노화의 상태 변화에 관여하는 조절 관계를 모형으로 표현하고, 모형 분석과 실험으로 그 상태를 되돌릴 수 있는 조건을 조사한다. 암 연구에서는 세포의 표현형이 바뀌는 경로를 계산하고 환자마다 다른 약물 반응을 설명할 모형을 개발한다.[^focus][^p1][^p2]

### 뇌 연결망과 생명 원리의 공학 응용

뇌영상으로 뇌 영역 사이의 연결망을 구성하고 그 구조와 영역 사이 신호 관계를 분석하는 방법을 연구한다.[^brain] 뉴로피드백(측정한 뇌 활동을 당사자에게 알려 스스로 조절하는 훈련 방법)에 적용할 연결망 제어 전략도 개발한다. 공학 응용에서는 고장을 스스로 복구하는 전자회로, 소음이 섞인 말소리를 인식하는 알고리즘(문제를 풀기 위한 단계별 절차), 뇌의 신호 처리를 모사하는 저전력 회로를 연구한다.[^focus]

## 대표 논문

조광현 교수가 마지막 저자로 참여한 KAIST 재직 시기의 연구 가운데 생물 연결망 제어, 세포별 자료의 해석, 세포 분화와 상태의 차이, 뇌 연결망을 다룬 일곱 편을 골랐다. ‘쉽게 말하면’ 칸은 각 논문의 초록만을 근거로 썼다.

| 번호 | 연도 | 논문 · 발표처 | 쉽게 말하면 | 주요 저자 |
|---|---|---|---|---|
| 1 | 2026 | [The structural origin of irreversible transitions in biological networks](https://doi.org/10.1073/pnas.2600800123) · Proceedings of the National Academy of Sciences | 세포를 바꾼 외부 신호를 없애도 새 상태가 이어지는 일이 있다. 생물 조절망의 논리 모형에서 그 변화를 되돌리기 어렵게 만드는 되먹임 고리(어떤 변화의 결과가 다시 그 변화에 영향을 주는 연결)를 찾는 방법을 제안했다. 변화가 계속 유지되게 하는 성질을 남겨 두고 이전 상태로 복원하는 방법과, 그 성질 자체를 없애는 방법을 제안했다.[^p1] | 1저자 Jongwan Kim, 마지막 저자 조광현 |
| 2 | 2025 | [Reverse control of biological networks to restore phenotype landscapes](https://doi.org/10.1126/sciadv.adw3995) · Science Advances | 세포 안 연결망이 변하면 자극에 대한 반응도 달라질 수 있다. 변형된 연결망의 여러 가능한 반응을 행렬(수나 기호를 행과 열로 배열한 표)로 나타내고, 자극에 대한 정상 연결망의 반응 양상을 복원하려면 어디를 조절해야 하는지 찾는 방법을 제안했다.[^p2] | 1저자 Insoo Jung, 마지막 저자 조광현 |
| 3 | 2026 | [Deciphering cell state transitions by logical modeling with single-cell transcriptome data](https://doi.org/10.1093/jmcb/mjag027) · Journal of Molecular Cell Biology | 세포 상태가 바뀌는 순방향과 되돌아가는 역방향에서 조절 관계가 어떻게 다른지 묻고, 변화 과정에서 측정한 세포별 전사체를 함께 분석하는 방법을 만들었다. 사람과 생쥐의 암 시료에 적용해 약물 내성을 극복하는 데 관련된 분자 조절 기전을 찾았으며, 이를 바탕으로 세포 상태를 제어할 가능성을 제시했다.[^p3] | 1저자 Namhee Kim, 마지막 저자 조광현 |
| 4 | 2024 | [A gray box framework that optimizes a white box logical model using a black box optimizer for simulating cellular responses to perturbations](https://doi.org/10.1016/j.crmeth.2024.100773) · Cell Reports Methods | 세포 반응을 예측하면서 그 이유도 살필 수 있도록, 조절 규칙을 드러내는 논리 모형과 규칙을 고르는 계산 기법을 결합했다. 학습으로 만든 계산 기법을 써서 논리 모형을 조정하자 암세포주의 약물 반응을 예측하고 그 반응의 분자 조절 과정을 해석할 수 있었다.[^p4] | 1저자 Yunseong Kim, 마지막 저자 조광현 |
| 5 | 2025 | [Control of Cellular Differentiation Trajectories for Cancer Reversion](https://doi.org/10.1002/advs.202402132) · Advanced Science | 사람 대장의 세포별 전사체에서 조절망을 찾고 제어하는 계산법을 제안했다. 이 방법으로 장 흡수세포 분화에 관여하는 조절 인자를 찾았다. 실험에서는 대장암 세포를 정상 장 흡수세포와 비슷한 상태로 되돌릴 수 있음을 보였다.[^p5] | 1저자 Jeong‐Ryeol Gong, 마지막 저자 조광현 |
| 6 | 2024 | [The fitness trade-off between growth and stress resistance determines the phenotypic landscape](https://doi.org/10.1186/s12915-024-01856-7) · BMC Biology | 여러 효모 계통과 조건에서 빠른 성장과 스트레스 저항성이 서로 양립하기 어려운 관계를 보였다. 그 관계와 함께 변하는 유전자 발현 양상을 찾았다. 여러 암세포주의 항암제 민감도에서도 같은 원리가 관찰됐다고 보고했다.[^p6] | 1저자 Man-Sun Kim, 마지막 저자 조광현 |
| 7 | 2022 | [The hidden community architecture of human brain networks](https://doi.org/10.1038/s41598-022-07570-0) · Scientific Reports | 사람의 뇌 연결망에서 영역의 모임은 어느 정도 분리되면서도 많이 겹쳤다. 모임이 많이 겹치는 사람에서는 뇌 연결망이 동적으로 바뀌는 정도와 인지적 유연성이 높게 나타났다.[^p7] | 1저자 Byeongwook Lee, 마지막 저자 조광현 |

## 교수와 전문 분야

조광현 교수는 KAIST에서 전기공학을 공부해 1998년 박사 학위를 받았다. 울산대학교와 서울대학교에서 근무했고, 2007년 KAIST 바이오및뇌공학과에 합류했다. 2019년 3월부터 2023년 2월까지 KAIST 연구부총장을 맡았다.[^prof][^dept]

학과가 소개하는 전문 분야는 시스템생물학과 바이오영감공학이다. 교수 소개는 세포 신호 전달망의 구조와 시간에 따른 변화, 암을 비롯한 복잡한 변화의 역방향 제어, 생물 원리에서 착안한 공학 시스템 개발을 주요 연구 관심으로 든다.[^dept][^prof] 최근 논문에서는 세포 상태가 바뀌는 조절 원리를 찾는 방법과 생물 연결망을 원하는 상태로 유도하는 계산법을 연구했다.[^p1][^p2][^p3][^p4]

## 응용 분야

연구실은 암세포의 상태를 되돌릴 조건과 개인별 유전 변이에 따른 약물 반응을 계산하는 방법을 탐구한다. 뇌영상에서 얻은 연결망은 뉴로피드백 제어 전략을 연구하는 데 이용한다. 고장에 대응하는 전자회로, 소음이 있는 환경의 음성 인식, 전력 소모를 줄인 회로에도 생명 시스템에서 찾은 원리를 응용한다.[^focus]

## 구성원

책임연구자, 박사후연구원, 박사과정, 석사과정, 방문 연구원 명단에 적힌 연구 인력이다. 연구 주제는 각 명단의 키워드다. ‘대표 논문 참여’는 같은 이름의 저자를 같은 사람으로 보아 표시한 위 논문 번호다.[^pi][^postdoc][^phd][^ms][^visiting]

| 이름 | 과정 | 연구 주제 | 이메일 | 대표 논문 참여 |
|---|---|---|---|---|
| Chae Young Hwang | 연구부교수 | Cell fate decision, Signaling pathway |  | 6 |
| Jonghoon Lee | 박사후연구원 | Cancer systems biology, RKIP, signal transduction pathway, multi-agent modeling | smallworld@kaist.ac.kr | 1 |
| Jeong-Ryeol Gong | 박사후연구원 | Cancer systems biology, Immunology, Bioinformatics | jrgong@kaist.ac.kr | 4, 5 |
| Seong-hoon Jang | 박사후연구원 | Immunology, Cancer System biology, Bio-informatics,convergence | jangdeath@kaist.ac.kr |  |
| Hoon-min Kim | 박사과정 | Systems biology, Network inference, Control theory | hunmin007@kaist.ac.kr |  |
| Juhee Kim | 박사과정 | Cancer, Complex network, Network modeling, Control theory | juheekim@kaist.ac.kr | 5 |
| Hyunjin Kim | 박사과정 | Cancer, Systems biology, bioinformatics | hyunjin0430@kaist.ac.kr |  |
| Corbin Hopper | 박사과정 | Network control, Information theory, Cancer systems biology, Boolean networks | chopper@kaist.ac.kr | 1, 2, 4 |
| Woojeong Lee | 박사과정 | Systems biology, Cancer biology, Stem cell, Network control | frship35@kaist.ac.kr |  |
| Seoyoon Jeong | 박사과정 | Systems biology, Complex network, Cell Fate and Dynamics, Tumor Microenvironment | syjeong@kaist.ac.kr |  |
| Jeonghwan Min | 박사과정 | Systems biology, Systems pharmacology, Cancer biology, Aging | m_jeonghwan@kaist.ac.kr |  |
| Yujin Nam | 박사과정 | Aging, Bioinformatics | yujin.nam@kaist.ac.kr |  |
| Hyunsoo Yeo | 박사과정 | Cancer biology, Network control, Systems biology | nky0309@kaist.ac.kr | 2 |
| Hojun Lee | 박사과정 | Systems biology, Deep learning | freefromseoul@kaist.ac.kr |  |
| Yoonsu Na | 박사과정 | Network modeling, Network control, Cancer Biology | ysna99@kaist.ac.kr |  |
| Lisa Chuttoo | 박사과정 | Cancer biology, Cancer theories, Translational oncology | lisa.chuttoo@kaist.ac.kr |  |
| Rafsan Rahman Raayan | 박사과정 | Control theory, Network theory, Systems biology, Cancer biology, Aging | rafsan.raayan@kaist.ac.kr |  |
| Mihyeon Jun | 박사과정 | Cancer Biology, Aging, System biology, Cellular state transitions |  |  |
| Minkyung Kim | 석사과정 | Cancer biology, System biology, Bioinformatics | minkyung32@kaist.ac.kr |  |
| Seoyoung Yoon | 석사과정 | Cancer therapy, Systems biology | seoyoung09@kaist.ac.kr |  |
| Nabi Gali | 석사과정 | Cancer biology, Molecular biology, Systems biology | nabigali5@kaist.ac.kr |  |
| Hee Kyung Jo | 석사과정 | Cancer cell fate plasticity, Gene regulatory network remodeling, Tumor heterogeneity | joheek@kaist.ac.kr |  |
| Arundhati Sanjith | 석사과정 | Cancer biology, Computational–experimental integration, Systems-level therapeutic modulation | arundhatisanjith@kaist.ac.kr |  |
| Natasya Paulita | 석사과정 | Molecular regulatory networks, Cell fate decisions, Tumor heterogeneity and adaptive resistance | natasyap@kaist.ac.kr |  |
| Jiyoon Jeon | 석사과정 | Systems biology, Cancer biology, Aging, Bioinformatics | jiyoon817@kaist.ac.kr |  |
| Philip Murray | 방문 연구원 |  |  |  |
| Ulf Liebal | 방문 연구원 |  |  |  |
| JungSu Kim | 방문 연구원 |  |  |  |
| Jongrae Kim | 방문 연구원 |  |  |  |
| MunJu Kim | 방문 연구원 |  |  |  |

## 졸업생 진로

졸업생 명단에 적힌 학위·과정과 진로다. 연월은 명단에 표시된 학력 정보다.[^alumni]

| 이름 | 학위·과정 (연도) | 랩이 적은 진로 |
|---|---|---|
| Seokhwan Kim | Ph.D. | for human tech |
| Yung-Keun Kwon | Ph.D. | University of Ulsan (School of Computer Science and Information Technology) |
| Song Joon Baek | Ph.D. | USFDA (National Center for Toxicological Research) |
| Shinuk Kim | Ph.D. | Seoul National University |
| Chaoyi Dong | Ph.D. (2009.08) | Inner Mongolia University of Technology, China (Department of Automatic Control) |
| Hyung-Seok Choi | Ph.D. (2008.08) |  |
| Jung-Soo Kim | Ph.D. Candidate | Interdisciplinary Graduate Program in Bioinformatics, Seoul National University |
| Taeyoung-Hwang | M.S. (2009.02) |  |
| Sangwoo Lee | M.S. (2008.02) |  |
| Yeoin Yoon |  | Seoul National University |
| Eun-Suk Seo | M.S. |  |
| Hyun-Jin Park | M.S. |  |
| Chang-Ho Seo | M.S. | The University of Tokyo |
| Jang Hwan Cho | B.S. | University of Michigan |
| Taegeon Kim |  | Hansung University |
| Junghwan Park |  | KAIST |
| Min Gyoung Shin | M.S. |  |
| Hyo-Bin Kim | M.S. |  |
| Ji-Hyun Jang | M.S. |  |
| Sang-Hoon Hong | M.S. |  |
| Hankyul Lee | M.S. | KAIST |
| Ger-Yong Kim | M.S. |  |
| Kyung-Chul Noh | M.S. | Seoul National University |
| Safee Ullah Chaudhary | Ph. D. |  |
| Taejun Choi |  |  |
| Jeong-Rae Kim |  | University of Seoul |
| Sung-Young Shin |  | SBI Ireland |
| Boram Lee |  |  |
| Junil Kim |  |  |
| Tae-Hwan Kim |  |  |
| Subi Ham |  |  |
| Juntae Kim |  |  |
| JaeKyung Won |  |  |
| Hyunho Chu |  | Samsung Electronics |
| Sunghwan Cho |  | Samsung Electronics |
| Je-Hoon Song |  |  |
| Isaak Yang |  |  |
| Jun Hyuk Kang |  |  |
| DaeBeom Park |  |  |
| Byunghyun Ban |  |  |
| Min-Wook Kim |  |  |
| Seon-myeong Kim |  |  |
| Daewon Lee |  |  |
| Dongsan Kim |  |  |
| Minsoo Choi |  |  |
| Byeongwook Lee |  |  |
| Ji-Hye Choi |  |  |
| Chang-Young Joung |  |  |
| Sang-Min Park |  |  |
| Dongkwan Shin |  |  |
| Yun-Won Kang |  |  |
| Soo-Jeong Hwang |  |  |
| Sugyun An |  |  |
| Yoomi Baek |  |  |
| Yunseong Kim |  |  |
| Jae Il Joo |  |  |
| So-Yeong Jang |  |  |
| Sea Choi |  |  |
| Hye-Min Lee |  |  |
| Soo Min Lee |  |  |
| Jungeun Lee |  |  |
| Younghyun Han |  |  |
| Namhee Kim |  |  |
| Jonghoon Lee |  |  |
| Junsoo Kang |  |  |
| Geunyeong Park |  |  |
| Chun-Kyung Lee |  |  |
| Kyubin Park |  |  |
| Insoo Jung |  |  |
| Uiryong Kang |  |  |
| Jae Hyuk Choi |  |  |
| Kyeong Hwan Han |  |  |
| Ferio Brahmana |  |  |
| Hongjun Chang |  |  |
| Junseo Seo |  |  |
| Myoungbo Kang |  |  |

## 최근 5년 논문 목록

연구실 국제 학술지 목록에서 조광현 교수가 저자로 참여한 2021–2026년 논문을 기간과 연구 범위에 따라 실었다. 네트워크 상태를 바꾸는 제어법, 세포 자료를 이용한 상태 전이 분석, 뇌 연결망의 구조 등을 다룬다.[^journals]

**2026**

- F. Brahmana, C. Hopper, W. Lee, and K.-H. Cho\*. "Uncovering minimal control of cell fate by natural dynamics". *Proceedings of the National Academy of Sciences of the United States of America (PNAS), 123 (38), e2604777123, pp. 1-11, Sep. 2026*. <https://doi.org/10.1073/pnas.2604777123>
- J.-M. Yang, N. Kim, and K.-H. Cho\*. "A Realistic Control Approach for Set Stabilization of Complex Biological Networks With Logical Models". *IEEE Transactions on Computational Biology and Bioinformatics, 23 (4), pp. 1656-1670, July-Aug., 2026*. <https://doi.org/10.1109/tcbbio.2026.3692800>
- J. Kim, S.-H. Jang, J. Lee, C. Hopper, and K.-H. Cho\*. "The structural origin of irreversible transitions in biological networks". *Proceedings of the National Academy of Sciences of the United States of America (PNAS), 123 (33), e2600800123, pp. 1-12, Aug. 2026*. <https://doi.org/10.1073/pnas.2600800123>
- N. Kim and K.-H. Cho\*. "Deciphering cell state transitions by logical modeling with single-cell transcriptome data". *Journal of Molecular Cell Biology, mjag027, Aug. 2026*. <https://doi.org/10.1093/jmcb/mjag027>
- N. Kim, J. Kim, J. Jeon, J. Kim, J. Choi, M. K. Kim, S. Kim, and K.-H. Cho\*. "NetCF: A Network Control-based Framework to Reveal the Molecular Mechanism of Phenotype Switching in Lung Cancer". *Genomics, Proteomics & Bioinformatics, qzag043, June 2026*. <https://doi.org/10.1093/gpbjnl/qzag043>

**2025**

- H. Lee, S. Lee, Y. Seo, D. Kim, Y. Oh, J. Jin, B. Hyeon, Y. Han, H. Kim, Y. J. Lee, H. M. Kim, G. Lee\*, K.-H. Cho\*, W. D. Heo\*. "A Rho GTPase-effector ensemble governs cell migration behavior". *Nature Communications, 16 (1), pp. 1-18, Oct. 2025*. <https://doi.org/10.1038/s41467-025-64635-0>
- I. Jung, C. Hopper, S.-H. Jang, H. Yeo, and K.-H. Cho\*. "Reverse control of biological networks to restore phenotype landscapes". *Science Advances, 11 (34), pp. 1-15, Aug. 2025*. <https://doi.org/10.1126/sciadv.adw3995>
- J.-M. Yang, C.-K. Lee, and K.-H. Cho\*. "Output stabilizing control of complex biological networks based on Boolean algebra analysis". *IEEE Transactions on Neural Networks and Learning Systems, 36 (5), pp. 9210-9223, May 2025*. <https://doi.org/10.1109/tnnls.2024.3430906>
- J.-R. Gong, J. Lee, Y. Han, and K.-H. Cho\*. "DDX54 downregulation enhances anti-PD1 therapy in immune-desert lung tumors with high tumor mutational burden". *Proceedings of the National Academy of Sciences of the United States of America (PNAS), 122 (14), e2412310122, pp. 1-12, Apr. 2025*. <https://doi.org/10.1073/pnas.2412310122>
- D. Shin, J.-R. Gong, S. D. Jeong, Y. Cho, H.-P. Kim, T.-Y. Kim, and K.-H. Cho\*. "Attractor landscape analysis reveals a reversion switch in the transition of colorectal tumorigenesis". *Advanced Science, 12 (8), 2412503, pp. 1-18, Feb. 2025*. <https://doi.org/10.1002/advs.202412503>
- J.-R. Gong, C.-K. Lee, H.-M. Kim, J. Kim, J. Jeon, S. Park, and K.-H. Cho\*. "Control of cellular differentiation trajectories for cancer reversion". *Advanced Science, 12 (3), e2402132, pp. 1-17, Jan. 2025*. <https://doi.org/10.1002/advs.202402132>
- J.-M. Yang, C.-K. Lee, N. Kim, and K.-H. Cho\*. "Attractor-transition control of complex biological networks: A constant control approach". *IEEE Transactions on Cybernetics, 55 (1), pp. 24-37, Jan. 2025*. <https://doi.org/10.1109/tcyb.2024.3473945>

**2024**

- J. Kim, W. Lee, and K.-H. Cho\*. "Recursive self-composite approach towards structural understanding of Boolean networks". *IEEE/ACM Transactions on Computational Biology and Bioinformatics, 21 (6), pp. 1775-1783, Nov.-Dec. 2024*. <https://doi.org/10.1109/tcbb.2024.3415352>
- N. Kim, J. Lee, J. Kim, Y. Kim, and K.-H. Cho\*. "Canalizing kernel for cell fate determination". *Briefings in Bioinformatics, 25 (5), pp. 1-14, Aug. 2024*. <https://doi.org/10.1093/bib/bbae406>
- Y. Kim, Y. Han, C. Hopper, J. Lee, J. I. Joo, J.-R. Gong, C.-K. Lee, S.-H. Jang, J. Kang, T. Kim, and K.-H. Cho\*. "A gray box framework that optimizes a white box logical model using a black box optimizer for simulating cellular responses to perturbations". *Cell Reports Methods, 4 (5), pp. 1-17, May. 2024*. <https://doi.org/10.1016/j.crmeth.2024.100773>
- J. Lee, N. Kim, and K.-H. Cho\*. "Decoding the principle of cell-fate determination for its reverse control". *npj Systems Biology and Applications, 10 (47), pp. 1-11, May. 2024*. <https://doi.org/10.1038/s41540-024-00372-2>
- Y. Kim, S. R. Choi, and K.-H. Cho\*. "Reducing state conflicts between network motifs synergistically enhances cancer drug effects and overcomes adaptive resistance". *Cancers, 16(7), 1337, Mar. 2024*. <https://doi.org/10.3390/cancers16071337>
- D. Kim, C. Y. Hwang, and K.-H. Cho\*. "The fitness trade-off between growth and stress resistance determines the phenotypic landscape". *BMC Biology, 22, 62, Mar. 2024*. <https://doi.org/10.1186/s12915-024-01856-7>
- J.-M. Yang, C.-K. Lee, and K.-H. Cho\*. "Robust stabilizing control of perturbed biological networks via coordinate transformation and algebraic analysis". *IEEE Transactions on Neural Networks and Learning Systems, 35 (3), pp. 3450-3463, Mar. 2024*. <https://doi.org/10.1109/tnnls.2022.3192563>

**2023**

- S. M. Lee, Y. Han, and K.-H. Cho\*. "Deep learning untangles the resistance mechanism of p53 reactivator in lung cancer cells". *iScience, 26, 108377, Dec. 2023*. <https://doi.org/10.1016/j.isci.2023.108377>
- J. I. Joo, H.-J. Park, and K.-H. Cho\*. "Normalizing input-output relationships of cancer networks for reversion therapy". *Advanced Science, 2207322, pp. 1-13, Jun. 2023*. <https://doi.org/10.1002/advs.202207322>
- J. Kim, C. Hopper, and K.-H. Cho\*. "Statistical control of structural networks with limited interventions to minimize cellular phenotypic diversity represented by point attractors". *Scientific Reports, 13, 6275, pp.1-15, Apr. 2023*. <https://doi.org/10.1038/s41598-023-33346-1>
- S. An, S-Y. Jang, S.-M. Park, C.-K. Lee, H.-M. Kim, and K.-H. Cho\*. "Global stabilizing control of large-scale biomolecular regulatory networks". *Bioinformatics, 39, 1, Jan. 2023*. <https://doi.org/10.1093/bioinformatics/btad045>
- D. Shin and K.-H. Cho\*. "Critical Transition and Reversion of Tumorigenesis". *Experimental & Molecular Medicine, 55, pp. 692-705, Apr. 2023*. <https://doi.org/10.1038/s12276-023-00969-3>

**2022**

- M. Choi, S.-M. Park, and K.-H. Cho\*. "Evaluating a therapeutic window for precision medicine by integrating genomic profiles and p53 network dynamics". *Communications Biology, 5, 924, pp.1-13, Sep. 2022*. <https://doi.org/10.1038/s42003-022-03872-1>
- B. Lee, U. Kang, H. Chang, and K.-H. Cho\*. "The hidden community architecture of human brain networks". *Scientific Reports, 12, 3540, pp.1-8, Mar. 2022*. <https://doi.org/10.1038/s41598-022-07570-0>

## 수상과 선정

교수 이력과 연구실 소식·갤러리에 실린 수상·선정 항목이다. 날짜는 교수 이력의 수상 연월, 연구실 게시일 또는 게시 글에 명시된 선정 연도다.[^prof][^galleryaward][^engineeringaward][^researchday][^researchselection]

- 2025-02-27 · 여현수 박사과정 우수조교상 수상
- 2023-11-14 · 조광현 교수 제19회 한국공학상 수상
- 2022-05 · KAIST 연구상 수상
- 2022-04 · 과학기술정보통신부 기초연구진흥 유공 수상
- 2022 · KAIST 대표연구성과 선정(악성 유방암 세포 리프로그래밍 기술)

## 소식

연구실 소식 게시판이 전한 연구와 협력 소식이다. 날짜는 연구실 게시일이다.[^reversionnews][^news1][^news2][^news3][^news4][^news5]

- 2026-09-28 · 세포 상태의 변화를 유도하는 계산 기법 넛지 개발 소식
- 2026-08-24 · 세포가 이전 상태로 돌아가지 못하게 하는 조절망의 연결 구조를 찾는 연구 소개
- 2026-05-12 · 세포 노화의 가역화를 다루는 연구 소개
- 2025-08-29 · 변형된 유전자 조절망의 상태를 되돌리는 제어 연구 소개
- 2025-07-07 · 암세포 상태 가역화 연구 인터뷰
- 2025-04-09 · 폐암의 종양 면역 반응을 바꾸는 조절망 기반 연구 소개
- 2025-01-15 · 테라자인과 바이오리버트의 항암 신약 공동 연구개발 계약 소식
- 2024-12-23 · 세포 분화 경로를 조절하는 대장암 가역화 연구 소개
- 2024-06-04 · 암세포의 약물 반응을 예측하는 그레이박스 모형 개발 소식
- 2023-06-12 · 암세포에서 달라진 자극과 반응의 관계를 복원하는 연구 소개
- 2021-11-30 · 세포 노화 연구의 컴퓨터 모의 계산을 다룬 인터뷰

## 연락과 위치

- 교수 이메일: ckh@kaist.ac.kr[^prof][^contact]
- 전화: 교수실 +82-42-350-4325, 연구실 +82-42-350-4365, +82-42-350-5365[^prof][^contact]
- 위치: 대전광역시 유성구 대학로 291 KAIST, E16 1003호[^dept][^prof][^contact]
[^home]: 연구실 첫 화면과 영문명. <https://sbie.kaist.ac.kr/>. 관측 2026-12-07.
[^dept]: KAIST 바이오및뇌공학과 교수진, 조광현 교수. <https://bioeng.kaist.ac.kr/index.php?mid=bio_03_01&category=8951>. 관측 2026-12-07.
[^prof]: 연구실 Professor, 조광현 교수 이력·수상·연락처. <https://sbie.kaist.ac.kr/professor/>. 관측 2026-12-07.
[^pi]: 연구실 Principal Investigators. <https://sbie.kaist.ac.kr/principal-investigators/>. 관측 2026-12-07.
[^postdoc]: 연구실 Post-Doctoral Fellows. <https://sbie.kaist.ac.kr/post-doctoral-fellows/>. 관측 2026-12-07.
[^phd]: 연구실 Ph. D. students. <https://sbie.kaist.ac.kr/people/students/ph-d-students/>. 관측 2026-12-07.
[^ms]: 연구실 M. S. students. <https://sbie.kaist.ac.kr/people/students/m-s-students/>. 관측 2026-12-07.
[^visiting]: 연구실 Visiting Research Fellows. <https://sbie.kaist.ac.kr/people/associate-members/visiting-research-fellows/>. 관측 2026-12-07.
[^alumni]: 연구실 Alumni. <https://sbie.kaist.ac.kr/people/associate-members/alumni/>. 관측 2026-12-07.
[^intro]: 연구실 Introduction, 시스템생물학과 연구 방향. <https://sbie.kaist.ac.kr/research/introduction/>. 관측 2026-12-07.
[^focus]: 연구실 Research Focuses, 세포 조절망·단일세포·뇌 연결망·바이오영감공학. <https://sbie.kaist.ac.kr/research/research-focuses/>. 관측 2026-12-07.
[^bioinfo]: 연구실 Research Focuses 3·4항, 분자 조절망 모형 개발과 분석. <https://sbie.kaist.ac.kr/research/research-focuses/>. 관측 2026-12-07.
[^omics]: 연구실 Research Focuses 2항, 단일세포·공간전사체와 다중 분자 자료 분석. <https://sbie.kaist.ac.kr/research/research-focuses/>. 관측 2026-12-07.
[^control]: 연구실 Research Focuses 4·5항, 생물·뇌 연결망 제어 전략. <https://sbie.kaist.ac.kr/research/research-focuses/>. 관측 2026-12-07.
[^fate]: 연구실 Research Focuses 1·2항, 상태 변화와 세포 운명의 조절. <https://sbie.kaist.ac.kr/research/research-focuses/>. 관측 2026-12-07.
[^brain]: 연구실 Research Focuses 5항, 뇌영상에서 구축한 영역 연결망의 분석. <https://sbie.kaist.ac.kr/research/research-focuses/>. 관측 2026-12-07.
[^journals]: 연구실 International Journals. <https://sbie.kaist.ac.kr/publication/international-journals/>. 관측 2026-12-07.
[^news1]: 연구실 News 첫 쪽. <https://sbie.kaist.ac.kr/board/news/>. 관측 2026-12-07.
[^reversionnews]: 연구실 News, 비가역 세포 상태 전이 연구 관련 기사 모음. <https://sbie.kaist.ac.kr/board/news/?mod=document&uid=707>. 관측 2026-12-07.
[^news2]: 연구실 News 2쪽. <https://sbie.kaist.ac.kr/board/news/?mod=list&pageid=2>. 관측 2026-12-07.
[^news3]: 연구실 News 3쪽. <https://sbie.kaist.ac.kr/board/news/?pageid=3&mod=list>. 관측 2026-12-07.
[^news4]: 연구실 News 4쪽. <https://sbie.kaist.ac.kr/board/news/?pageid=4&mod=list>. 관측 2026-12-07.
[^news5]: 연구실 News 5쪽. <https://sbie.kaist.ac.kr/board/news/?pageid=5&mod=list>. 관측 2026-12-07.
[^galleryaward]: 연구실 Gallery, 여현수 박사과정 우수조교상 수상 글. <https://sbie.kaist.ac.kr/board/gallery/?pageid=2&mod=document&uid=673>. 관측 2026-12-07.
[^engineeringaward]: 연구실 News, 조광현 교수 제19회 한국공학상 수상 글. <https://sbie.kaist.ac.kr/board/news/?pageid=3&mod=document&uid=644>. 관측 2026-12-07.
[^researchday]: 연구실 News, 2023년 KAIST 리서치데이 수상식 글. <https://sbie.kaist.ac.kr/board/news/?pageid=4&mod=document&uid=638>. 관측 2026-12-07.
[^researchselection]: 연구실 News, 2022년 KAIST 대표연구성과 선정 글. <https://sbie.kaist.ac.kr/board/news/?pageid=4&mod=document&uid=640>. 관측 2026-12-07.
[^contact]: 연구실 Contact Info. <https://sbie.kaist.ac.kr/contact-info/>. 관측 2026-12-07.
[^p1]: J. Kim 외, K.-H. Cho, Proceedings of the National Academy of Sciences (2026). <https://doi.org/10.1073/pnas.2600800123> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
[^p2]: I. Jung 외, K.-H. Cho, Science Advances (2025). <https://doi.org/10.1126/sciadv.adw3995> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
[^p3]: N. Kim, K.-H. Cho, Journal of Molecular Cell Biology (2026). <https://doi.org/10.1093/jmcb/mjag027> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
[^p4]: Y. Kim 외, K.-H. Cho, Cell Reports Methods (2024). <https://doi.org/10.1016/j.crmeth.2024.100773> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
[^p5]: J.-R. Gong 외, K.-H. Cho, Advanced Science (2024). <https://doi.org/10.1002/advs.202402132> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
[^p6]: M.-S. Kim, C. Y. Hwang, K.-H. Cho, BMC Biology (2024). <https://doi.org/10.1186/s12915-024-01856-7> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
[^p7]: B. Lee, U. Kang, H. Chang, K.-H. Cho, Scientific Reports (2022). <https://doi.org/10.1038/s41598-022-07570-0> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5034286632,publication_year:2021-2026>. 관측 2026-12-07.
