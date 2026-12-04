# 시스템생물학·기계학습 연구실 (SBML)

**KAIST 공학생물학대학원 · 김동혁 부교수**

- 영문명: Systems Biology and Machine Learning Lab[^home][^faculty]
- 분야: 생물 자료 기계학습, 세균의 전사 조절, 유전체 규모 대사 모형, 미생물 생산 시스템, 항균제 내성[^research][^faculty]
- 대분야: 기초생명·생물물리, 화학공정·바이오공학
- 태그: 바이오정보학·계산생물학[^ml], 유전자 발현·전사 조절[^regulation], 합성생물학·DNA 합성[^cellfactory]
- 홈페이지: <https://sbml-lab.ai>
- 근거와 출처: [시스템생물학·기계학습 연구실 근거 페이지](sbml-lab-sources.md)

> 세균이 환경에 따라 어떤 유전자를 쓰고 물질을 어떻게 바꾸는지 계산 모형으로 연구한다. 이 모형을 만드는 분석 도구와 미생물을 이용해 화학 원료를 생산하는 방법도 개발한다.[^research][^faculty]

## 무엇을 연구하나

세균은 주변 조건이 달라지면 사용하는 유전자도 바꾼다. 전사는 세포가 유전 정보의 일부를 옮겨 적어 리보핵산을 만드는 과정이다. 이때 옮겨 적는 정보는 디옥시리보핵산에 들어 있다. 연구실은 전사 조절망(전사를 조절하는 요소와 그 영향을 받는 유전자 사이의 연결 관계)을 재구성해 세균이 환경 변화에 반응하는 원리를 연구한다.[^regulation]

연구실은 기계학습(계산 모형이 자료에서 규칙이나 특징을 학습해 주어진 작업을 수행하게 하는 방법)으로 생물 자료를 분석하는 방법을 개발한다.[^ml] 관심사는 유전자마다 전사된 양을 모아 놓은 자료를 해석하고 효소(자신은 반응에서 소모되지 않으면서 화학 반응의 속도를 높이는 생체 분자)의 기능을 예측하는 것이다. 전사 조절망을 재구성하는 데에도 자료 처리 소프트웨어를 개발한다.[^research][^faculty]

유전체(생물이나 바이러스가 지닌 유전 물질 전체)에 들어 있는 내용을 바탕으로 세균의 화학 반응들을 수학 모형으로 연결한다. 대사는 생물에서 물질을 만들고 분해하며 에너지를 얻고 쓰는 화학 반응 전체다. 유전체 규모 대사 모형은 여러 대사 경로(물질이 이어지는 반응을 거쳐 바뀌는 순서)를 함께 나타내고, 환경 조건에 따라 세균이 어떤 물질을 쓰거나 만들 수 있을지 예측한다.[^research] 연구실은 그 모형으로 대사 경로를 설계해 원하는 화학 원료를 생산하는 미생물 세포 공장을 연구한다.[^cellfactory]

항균제 내성은 미생물이 항균제의 증식 억제 작용을 견디고 자라는 성질이다. 연구실은 항균제 내성을 세포 전체의 조절 관계에서 살핀다. 세균의 내성을 이해하고 대응 방향을 찾는 것이 이 갈래의 목표다.[^research][^faculty]

## 주요 연구 주제

### 세균의 유전자 조절과 생물 자료 분석

전사 조절 단백질이 붙는 유전 정보 구간과 유전자마다 전사된 양을 기록한 자료를 함께 분석한다. 연구실은 여러 유전자의 작동이 어떻게 연결되는지 추정하도록 일련의 분석 단계와 딥러닝(여러 층의 인공 신경망을 이용해 자료의 특징을 단계적으로 학습하는 기계학습 방법) 소프트웨어를 개발한다.[^research] 산업용 세균에서 전사의 시작을 조절하는 단백질들이 조건에 따라 어떻게 함께 작동하는지 연구했다. 관련 리뷰는 유전 정보와 전사량 자료를 결합해 조절 관계를 알아내는 계산 방법을 정리했다.[^p2][^p3]

### 미생물의 대사 경로와 생산 시스템

연구실은 산업적으로 이용할 수 있는 세균의 반응을 모형으로 구성하고, 반응들을 어떻게 연결해야 원하는 대사 산물이 나오는지 연구한다.[^research][^faculty] 연구팀은 산업용 화학물질인 부탄다이올의 두 거울상 형태(서로 거울에 비친 관계이며 겹쳐지지 않는 두 형태)가 세균 안에서 다른 분해 경로를 거친다는 점을 밝혔다.[^p1] 6월에 공개된 논문은 그중 한 형태를 감지하는 바이오센서의 개발을 다룬다.[^juneabstract]

### 항균제 내성을 이해하는 계산 방법

세균에서 내성에 관계된 현상을 유전자 작동과 세포의 반응이 연결된 문제로 연구한다. 연구실은 내성의 변화를 예측하고 대응 전략을 탐색하는 데 계산 분석을 연결한다.[^resistance]

## 대표 논문

김동혁 교수의 KAIST 재직 시기에 공개된 연구 중 미생물 대사, 세균 전사 조절과 계산 방법, 식물의 수분 부족 반응을 다룬 네 편이다. ‘쉽게 말하면’ 칸은 각 논문의 초록만을 근거로 썼다.[^members][^p1][^p2][^p3][^p4]

| 번호 | 연도 | 논문·발표처 | 쉽게 말하면 | 주요 저자 |
|---|---|---|---|---|
| 1 | 2026 | [Degradation of (S)-1,3-butanediol in Pseudomonas putida KT2440 reveals a CoA-activation route and enantiomeric crosstalk between (R)- and (S)-3-hydroxybutyrate catabolism](https://doi.org/10.1128/aem.01295-26) · Applied and Environmental Microbiology[^p1] | 산소를 쓰는 세균에서 한 형태의 부탄다이올이 분해될 때, 첫 반응을 거친 뒤 다른 거울상 형태와는 다른 경로로 이어진다는 점을 밝혔다. 이 분해 과정에서 한쪽 거울상 형태에 선택적으로 작용하는 효소를 확인했다. 그 성질을 이용해 두 형태가 섞인 중간 물질에서 한쪽 형태를 얻었다.[^p1] | 1저자 Nandakumar Arumugam · 중간 저자 김동혁[^asmoct][^p1] |
| 2 | 2026 | [System-level reconstruction of RpoD, RpoS, and RpoN regulatory networks in Pseudomonas putida KT2440](https://doi.org/10.1186/s13036-026-00769-z) · Journal of Biological Engineering[^p2] | 산업용 세균에서 전사를 시작하게 하는 단백질들이 조절하는 유전자와 서로의 작동에 미치는 영향을 조사했다. 영양 환경이나 성장 단계에 따라 바뀌는 조절 관계를 밝혔다.[^p2] | 1저자 Linh Khanh Nong · 마지막 저자 김동혁(연구실 교신 표시)[^p2][^pubdata] |
| 3 | 2026 | [Decoding bacterial transcriptional regulatory networks through integrated multi-omics datasets for artificial intelligence-driven design of programmable biological systems](https://doi.org/10.1016/j.copbio.2026.103505) · Current Opinion in Biotechnology[^p3] | 세균의 유전 정보와 전사량 자료를 함께 읽어 어떤 유전자들이 함께 조절되는지 알아내는 방법을 정리했다. 유전자의 작동을 조절하는 구간을 찾아내고 설계하는 데 기계학습을 쓰는 연구도 검토했다.[^p3] | 등록 명단 1저자 Ina Bang · 마지막 저자 김동혁(연구실 교신 표시)[^p3byline][^pubdata] |
| 4 | 2026 | [Dehydration-induced condensation of AGO1 modulates miRNA functionality](https://doi.org/10.1093/plcell/koag155) · The Plant Cell[^p4] | 식물에서 물이 부족해지면 세포 안의 조절 단백질이 한데 모이고, 짧은 리보핵산에 의한 유전자 조절이 달라졌다. 다시 물을 공급하면 단백질이 모인 상태가 풀렸다.[^p4] | 등록 명단 1저자 Hyun Ju Jung · 중간 저자 김동혁[^p4] |

## 교수와 전문 분야

김동혁 부교수는 서울대학교에서 컴퓨터공학과 생명과학을 공부했고, 캘리포니아대학교 샌디에이고에서 생명공학 박사 학위를 받았다.[^faculty][^members] 2016년 3월–2018년 6월 경희대학교 유전공학과 조교수, 2018년 7월–2020년 8월 UNIST 에너지화학공학과 조교수, 2020년 9월–2026년 3월 같은 학과 부교수를 지냈다. 2026년 4월 KAIST 공학생물학대학원에 부임했다.[^members][^newsdata] 전문 분야는 세균 유전자 조절망의 재구성, 생물 자료의 기계학습 분석, 유전체 규모 대사 모형과 미생물 생산 시스템이다.[^faculty][^research]

## 응용 분야

연구실은 세균을 이용해 화학 원료와 효소를 생산하고, 환경이 바뀔 때 세균이 어느 반응으로 물질을 처리할지 예측하는 데 대사 모형을 연결한다. 항균제 내성 대응을 위해 세균의 반응을 계산으로 살피는 것도 적용 분야다.[^research][^faculty]

## 구성원

연구실이 게시한 박사후연구원 2명과 대학원생 6명이다. 두 사람은 InnoCORE 박사후연구원으로 게시돼 있다. 시작연도는 연구실 게시 표기를 따른다. 대표 논문 저자 목록에 같은 이름이 있으면 논문 번호를 표시했다.[^members][^p1][^p3byline]

| 이름 | 과정 | 시작 | 이메일 | 대표 논문 참여 |
|---|---|---|---|---|
| Ina Bang | 박사후연구원 | 2026- | inabang@kaist.ac.kr | 3 |
| Sunghong Park | 박사후연구원 | 2026- | sunghongpark.ai@kaist.ac.kr |  |
| Jaehyung Kim | 석박사통합과정 | 2020- | nick9703@unist.ac.kr | 3 |
| Jihoon Woo | 석박사통합과정 | 2021- | jihoonwoo@unist.ac.kr |  |
| Minchang Jang | 석박사통합과정 | 2022- | jmc93181104@kaist.ac.kr | 1, 3 |
| Jinwan Park | 석박사통합과정 | 2022- | wannni@kaist.ac.kr |  |
| Soyee Kim | 박사과정 | 2025- | s2kim@kaist.ac.kr |  |
| Chaelee Park | 박사과정 | 2026- | chaeleepark@kaist.ac.kr |  |

### 인턴 명단

연구실이 인턴 구획에 게시한 2016–2026년 활동 기록 37건이다. 프로그램, 역할과 진로는 게시된 경우에 적었다.[^members]

| 이름 | 활동 연도 | 프로그램 | 랩이 적은 역할·진로 |
|---|---|---|---|
| Kyusung Kim | 2026 | STAR |  |
| Minji You | 2026 | STAR |  |
| Juhyoung Oh | 2025 | U-SURF |  |
| Sejeong Hwang | 2025 | U-SURF |  |
| Sohee Yoon | 2025 | U-WURF |  |
| Gyuri Kim | 2024 | U-SURF |  |
| Taeyoung Lee | 2024 | U-SURF |  |
| Heesun Choi | 2024 | U-SURF |  |
| Chaeyeon Song | 2024 | U-WURF |  |
| Donghyun Kang | 2022 |  |  |
| Hayoun Song | 2021 |  |  |
| Jieun Heo | 2021 |  |  |
| Jinyoung Ko | 2021 |  |  |
| Yeonu Kim | 2020 |  |  |
| Jiun Jeong | 2020-2021 |  | Research Assistant |
| Gwangjong Ha | 2020 |  |  |
| Kyehyoung An | 2020 |  |  |
| Wonwoo Choi | 2020 |  |  |
| Jiyoung Park | 2020 |  |  |
| Wonpyo Hong | 2020 |  |  |
| Dohee Kim | 2020 |  |  |
| Junhyo Im | 2019 |  |  |
| Uiryeong Lee | 2018 |  |  |
| Eunhae Jo | 2018 |  | Graduate Student at UNIST |
| Minji Park | 2018 |  |  |
| Dongwon Park | 2018 |  |  |
| Jiseok Kim | 2018 |  |  |
| Ahyoung Kim | 2018 |  |  |
| Jisu Kim | 2018 |  |  |
| Kyunghwa Jeong | 2018 |  |  |
| Hyerim Jung | 2018 |  | Research Assistant |
| YouJin Ha | 2017 |  | Research Assistant · Assistant Professor at Hanyang University |
| JiIn An | 2017 |  |  |
| Hyunil Lee | 2017 |  |  |
| Eunbyeol Lee | 2017 |  |  |
| Minho Kim | 2016 |  | Graduate Student at Kyung Hee University |
| KyungSu Lee | 2016 |  | Graduate Student at UST |

## 졸업생과 이전 구성원

연구실의 Alumni 구획에 게시된 19명의 이력 20건이다. 활동 기간은 학위 취득연도와 별개다. 같은 이름에 과정과 기간을 달리한 두 이력이 게시된 경우 각각 표시했다.[^members]

| 이름 | 학위·과정·역할 (활동 기간) | 랩이 적은 진로 |
|---|---|---|
| Gyu Min Lee | Ph.D. (2017-2026) | Korea Research Institute of Bioscience and Biotechnology (KRIBB), Postdoc. |
| Yunseo Kim | M.S. (2023-2025) |  |
| Mingyu Kim | Ph. D. Student (2025) |  |
| Linh Khanh Nong | Ph.D. (2019-2026) | Illinois Advanced Research Center at Singapore (Illinois ARCS) |
| Seyoung Ko | Ph.D., Postdoc. (2017-2025) | Korea Food Research Institute (KFRI) |
| Joon Young Park | Ph.D., Postdoc. (2018-2025) | Korea Research Institute of Chemical Technology (KRICT), Senior Researcher |
| Gayeon Lee | Staff Scientist (2023-2024) |  |
| Seojoung Park | Ph.D., Postdoc. (2019-2024) | Samsung SDI, Staff Engineer |
| Jisu Jang | Research Assistant (2023-2024) |  |
| Ilyas Kabimoldayev | Ph.D. Student (2022-2024) |  |
| Sang-Mok Lee | Postdoc. (2021-2023) | Harvard Medical School, Postdoc. |
| Zoe Katherine Scott-Nevros | M.S. (2021-2023) |  |
| Nguyen Huynh Minh Triet | M.S. Student (2021-2022) |  |
| Khoi Nhat Pham | Ph.D. Student (2019-2021) |  |
| Hoa Thi Le | Ph.D. Student (2017-2021) |  |
| Jaewon Lim | M.S. (2018-2021) | Insilicogen |
| Ilyas Kabimoldayev | M.S. (2017-2020) |  |
| Hemraj Rimal | Postdoc. (2019) |  |
| Gayoung Nam | M.S.-Ph.D. Student (2019) | College of Pharmacy, Sookmyung Women's University |
| Assiya Taizhanova | M.S. (2017-2019) |  |

## 최근 논문 목록 (2021–2026)

연구실이 게시한 학술지 논문 35편과 학회 논문 1편이다. 제목, 저자, 발표처와 학술지 논문의 연도 구역은 연구실 표기를 따른다. 2026년 4월 KAIST 부임 전 발표 논문도 포함한다. 2026년 6월 부탄다이올 논문에는 김동혁 교수의 소속이 UNIST로, 8월 세균 전사 조절 논문에는 KAIST와 UNIST로, 10월 부탄다이올 논문에는 KAIST로 표시된다.[^pubdata][^members][^asmjune][^asmoct][^affiliation]

**2026**

- N Arumugam, T Islam, JY Park, M Jang, M Sankaranarayanan, D Kim, SK Lee, S Park. "Degradation of (S)-1,3-butanediol in Pseudomonas putida KT2440 reveals a CoA-activation route and enantiomeric crosstalk between (R)- and (S)-3-hydroxybutyrate catabolism". *Appl Environ Microbiol*. <https://doi.org/10.1128/aem.01295-26>
- LK Nong, D Kim. "System-level reconstruction of RpoD, RpoS, and RpoN regulatory networks in Pseudomonas putida KT2440". *J Biol Eng*. <https://doi.org/10.1186/s13036-026-00769-z>
- M Jang#, ZK Scott-Nevros, S Yoon, JY Park\*, D Kim\*. "Elucidation of the RpoD and RpoS sigmulons in Klebsiella pneumoniae MGH 78578 reveals distinct growth phase-specific gene regulation". *Biotechnol Bioprocess Eng*. <https://doi.org/10.1007/s12257-026-00314-1>
- N Arumugam, T Islam, JY Park, M Jang, M Sankaranarayanan, D Kim, SK Lee, S Park. "Degradation pathway of (R)-1,3-butanediol in Pseudomonas putida KT2440 and development of its biosensor". *Appl Environ Microbiol*. <https://doi.org/10.1128/aem.00900-26>
- TR Oh#, HJ Jung#, W Yang#, JE Kim, MK Han, Møller C, MY Ryu, Yadavalli HC, SW Choi, YK Oh, D Kim, JY Shin, TH Kim, JH Kim, T Chung, JH Jung, PH Lee, WT Kim\*, SK Cho\*, SW Yang\*. "Dehydration-induced condensation of AGO1 modulates miRNA functionality". *Plant Cell*. <https://doi.org/10.1093/plcell/koag155>
- I Bang#, J Kim#, M Jang, JY Park\*, D Kim\*. "Decoding Bacterial Transcriptional Regulatory Networks through Integrated Multi-Omics datasets for AI-Driven Design of Programmable Biological Systems". *Curr Opin Biotechnol*. <https://doi.org/10.1016/j.copbio.2026.103505>

**2025**

- S Park#, Y Kim#, R Yoo, Y Choi\*, D Kim\*. "Transformer-based framework for configuration-agnostic Li-ion battery SoH estimation by exploring novel health indicators". *Chem Eng J*. <https://doi.org/10.1016/j.cej.2025.172197>
- GM Lee, KN Pham, I Bang, S Ko\*, D Kim\*. "Integrated Genomic and Transcriptomic Insights into Methanol Tolerance Mechanisms in Methylorubrum extorquens AM1 for Biorefinery Applications". *J Biol Eng*. <https://doi.org/10.1186/s13036-025-00557-1>
- SJ Han#, JY Park#, YH Han#, I Bang, OK Lee, JS Hyung, JG Na\*, EY Lee\*, D Kim\*, SW Seo\*. "Genome-wide regulon of NtrC reveals genetic regulation under nitrogen limitation in Methylomonas sp. DH-1". *iScience*. <https://doi.org/10.1016/j.isci.2025.114322>
- LK Nong, Sathesh-Prabu C, SK Lee, D Kim. "Redefining HexR regulatory landscape in Pseudomonas putida KT2440 through integrative systems biology". *Metab Eng*. <https://doi.org/10.1016/j.ymben.2025.11.014>
- J Hwang#, YH Han#, I Bang, JY Park, D Kim, J Sung, SW Seo\*, S Jang\*, GY Jung\*. "Integrated Tn-seq and MAGE-assisted rapid genome engineering targeting in Escherichia coli". *Trends Biotechnol*. <https://doi.org/10.1016/j.tibtech.2025.10.009>
- C Park#, J Choi#, S Park#, HJ Kim, Y Kim, G Lim, J Lee, E Lee, S Jo, J Kim, J Kim, J Lim, T Kim, J Hong\*, D Kim\*, SK Jung\*. "Interfacial chemistry-driven reaction dynamics and resultant microstructural evolution in lithium-based all-solid-state batteries". *Nat Commun*. <https://doi.org/10.1038/s41467-025-63959-1>
- KH Boo#, YK Oh#, Møller C#, D Lee, GL Jeon, D Kim, Burow M, Großkinsky DK, J Kim, MY Ryu, B Lee, J Suh, CM Ha, Roitsch T, PO Lim, Berger F, JW Suh, SI Kim, TR Oh, SK Cho, W Kim, S Kim\*, KZ Riu\*, SW Yang\*. "Dasineura asteriae reprograms the flower gene expressions of vegetative organs to create flower-like gall in Aster scaber". *Plant Cell Environ*. <https://doi.org/10.1111/pce.70127>
- JH Moon#, J Woo#, JY Park, MH Noh\*, D Kim\*, GY Jung\*. "Biosensor-guided evolution boosts itaconic acid production, unveiling unique insights into the stringent response". *Bioresour Technol*. <https://doi.org/10.1016/j.biortech.2025.132326>
- JY Park#, M Jang#, E Choi, SM Lee, I Bang, J Woo, S Kim, EJ Lee\*, D Kim\*. "ChIP-mini: a low-input ChIP-exo protocol for elucidating DNA-binding protein dynamics in intracellular pathogens". *Nucleic Acids Res*. <https://doi.org/10.1093/nar/gkaf009>

**2024**

- YJ Sohn#, SY Hwang#, H Lee, S Jeon, JY Park, J Kim, D Kim, KJ Jeong, SY Lee, JC Joo\*, JB Park\*, SJ Park\*. "Metabolic engineering of Corynebacterium glutamicum for the production of 1,5-pentanediol". *Adv Sci*. <https://doi.org/10.1002/advs.202412670>
- J Kim#, J Woo#, JY Park, KJ Kim, D Kim. "Deep learning for NAD/NADP cofactor prediction and engineering using transformer attention analysis in enzymes". *Metab Eng*. <https://doi.org/10.1016/j.ymben.2024.11.007>
- M Jang#, JY Park#, G Lee, D Kim. "An Optimized Method for Reconstruction of Transcriptional Regulatory Networks in Bacteria Using ChIP-exo and RNA-seq Datasets". *J Microbiol*. <https://doi.org/10.1007/s12275-024-00181-6>
- JY Park#, M Jang#, SM Lee, J Woo, EJ Lee, D Kim. "Unveiling the novel regulatory roles of RpoD-family sigma factors in Salmonella Typhimurium heat shock response through systems biology approaches". *PLoS Genet*. <https://doi.org/10.1371/journal.pgen.1011464>
- C Son#, J Kim#, D Kang#, S Park#, S Jeong, S Ahn, S Lim, DW Lee, D Kim\*, J Kim\*, H Ko\*, J Lee\*. "Behavioral biometric optical tactile sensor for instantaneous decoupling of dynamic touch signals in real time". *Nat Commun*. <https://doi.org/10.1038/s41467-024-52331-4>
- S Ko, HMT Nguyen, W Lee, D Kim. "Developing the PIP-eco: An integrated genomic pipeline for identification and characterization of Escherichia coli pathotypes encompassing hybrid forms". *Comput Struct Biotechnol J*. <https://doi.org/10.1016/j.csbj.2024.07.017>
- TM Vo, JY Park, D Kim, S Park. "Use of acetate as substrate for sustainable production of homoserine and threonine by Escherichia coli W3110: A modular metabolic engineering approach". *Metab Eng*. <https://doi.org/10.1016/j.ymben.2024.05.004>

**2023**

- SM Lee#, HT Le#, A Taizhanova, LK Nong, JY Park, EJ Lee, BO Palsson, D Kim. "Experimental promoter identification of a food-borne pathogen Salmonella Enterica Subsp. Enterica Serovar Typhimurium with near single base-pair resolution". *Front Microbiol*. <https://doi.org/10.3389/fmicb.2023.1271121>
- S Ko#, J Kim#, J Lim, SM Lee, JY Park, J Woo, ZK Scott-Nevros, JR Kim, H Yoon, D Kim. "Blanket antimicrobial resistance gene database with structural information, BOARDS, provides insights on historical landscape of resistance prevalence and effects of mutations in enzyme structure". *mSystems*. <https://doi.org/10.1128/msystems.00943-23>
- S Park#, D Lim#, H Lee, D Jung, Y Choi\*, H Lim\*, D Kim\*. "A deep learning-based framework for battery reusability verification: one-step state-of-health estimation of pack and constituent modules using a generative algorithm and graphical representation". *J. Mater. Chem. A*. <https://doi.org/10.1039/D3TA03603K>
- E Seo, YN Choi, YR Shin, D Kim, JW Lee. "Design of synthetic promoters for cyanobacteria with generative deep-learning model". *Nucleic Acids Res*. <https://doi.org/10.1093/nar/gkad451>
- Sathesh-Prabu C#, J Woo#, Y Kim#, SM Kim, SB Lee, CO Jeon\*, D Kim\*, SK Lee\*. "Comparative genomic analysis and BTEX degradation pathways of a thermotolerant Cupriavidus cauae PHS1". *J Microbiol Biotechnol*. <https://doi.org/10.4014/jmb.2301.01011>
- Y Gao#, I Bang#, Y Seif, D Kim\*, BO Palsson\*. "The Escherichia coli Fur pan-regulon has few conserved but many unique regulatory targets". *Nucleic Acids Res*. <https://doi.org/10.1093/nar/gkad253>
- S Park#, H Lee#, ZK Scott-Nevros, D Lim, DH Seo, Y Choi\*, H Lim\*, D Kim\*. "Deep-learning based spatio-temporal generative model on assessing state-of-health for Li-ion batteries with partially-cycled profiles". *Mater Horiz*. <https://doi.org/10.1039/D3MH00013C>
- I Bang#, SM Lee#, S Park#, JY Park, LK Nong, Y Gao, BO Palsson, D Kim. "Deep-learning optimized DEOCSU suite provides an iterable pipeline for accurate ChIP-exo peak calling". *Brief Bioinform*. <https://doi.org/10.1093/bib/bbad024>
- JY Park, SM Lee, A Ebrahim, ZK Scott-Nevros, J Kim, L Yang, A Sastry, SW Seo\*, BO Palsson\*, D Kim\*. "Model-driven experimental design workflow expands understanding of regulatory role of Nac in Escherichia coli". *NAR Genom Bioinform*. <https://doi.org/10.1093/nargab/lqad006>

**2022**

- D Choe, U Kim, S Hwang, SW Seo, D Kim, S Cho, B Palsson, BK Cho. "Revealing Causes for False-Positive and False-Negative Calling of Gene Essentiality in Escherichia coli Using Transposon Insertion Sequencing". *mSystems*. <https://doi.org/10.1128/msystems.00896-22>
- I Bang#, LK Nong#, JY Park, HT Le, SM Lee, D Kim. "ChEAP: ChIP-exo Analysis Pipeline and the investigation of Escherichia coli RpoN protein-DNA interactions". *Comput Struct Biotechnol J*. <https://doi.org/10.1016/j.csbj.2022.11.053>
- YE Kim#, KH Cho#, I Bang#, CH Kim, YS Ryu, Y Kim, EM Choi, LK Nong, D Kim\*, SK Lee\*. "Characterization of an Entner–Doudoroff pathway-activated Escherichia coli". *Biotechnol Biofuels Bioprod*. <https://doi.org/10.1186/s13068-022-02219-6>
- K Decker#, Y Gao#, K Rychel#, Al Bulushi T, S Chauhan, D Kim, BK Cho, B Palsson. "proChIPdb: a chromatin immunoprecipitation database for prokaryotic organisms". *Nucleic Acids Res*. <https://doi.org/10.1093/nar/gkab1043>

**2021**

- M Byun, S Park, D Kim\*, H Lim\*. "Feasibility prediction model for hydrogen production system of methanol steam reforming with membrane filters by machine learning regression algorithm". *International Conference on Applied Energy*.

## 특허

연구실이 게시한 국내 특허 가운데 출원일 또는 등록일이 2021년 10월 13일에서 2026년 10월 13일 사이에 있는 11건이다. 이 목록은 KAIST 부임 전 출원·등록 이력이다.[^pubdata][^newsdata]

- Device and method for predicting coenzyme preference of enzyme based on artificial intelligence model (발명자 D Kim, J Kim, J Woo; 국가 Korean; 출원번호 UTP25106KR-00; 출원일 2025 Apr 09)
- Machine Learning-based Battery Healt State Estimation Method and Computing Device for Performing The Same (발명자 Y Choi, D Kim, S Park, Y Kim, R Yoo; 국가 Korean; 출원번호 10-2025-0046943; 출원일 2025 Apr 10)
- Battery state prediction system and battery state prediction method (발명자 H Lim, D Kim, Y Choi, S Park, H Lee; 국가 Korean; 출원번호 UTP23334KR-00; 출원일 2024 Feb 05)
- Battery SOC/SOH prediction system based on computational fluid dynamics and machine learning model and method thereof (발명자 H Lim, H Jeong, A Syauqi, U Hosanna, V Nagulapati, Y Choi, D Kim, H Kim, N Aleksey; 국가 Korean; 출원번호 10-2024-0032765; 출원일 2024 Mar 07; 등록번호 10-2870381; 등록일 2025 Oct 02)
- CFD and Machine Learning-Based Battery SOC/SOH Prediction System (발명자 H Lim, Y Choi, D Kim, H Kim, A Ni, H Uwitonze, NV Mohan, S Ahmad; 국가 Korean; 출원번호 UTP23504KR-00; 출원일 2023 Dec 06)
- CFD and Transfer Learning-Based Battery SOC/SOH Prediction System (발명자 H Lim, Y Choi, D Kim, H Kim, A Ni, H Uwitonze, NV Mohan, S Ahmad; 국가 Korean; 출원번호 UTP23505KR-00; 출원일 2023 Dec 06)
- Multiplex PCR kit for detecting vancomycin, methicillin, erythromycin and tetracycline resistant strains (발명자 D Kim, S Ko, H-Y Kim, H Yoon; 국가 Korean; 출원번호 10-2023-0068269; 출원일 2023 May 26; 등록번호 10-2939871; 등록일 2026 Mar 11)
- Multiplex PCR kit for detecting colistin and quinolone resistant strains (발명자 D Kim, S Ko, H-Y Kim, H Yoon; 국가 Korean; 출원번호 10-2022-0108902; 출원일 2022 Aug 30; 등록번호 10-2896299; 등록일 2025 Dec 02)
- Multiplex PCR kit for detecting ESBL resistant strains (발명자 D Kim, S Ko, H-Y Kim, H Yoon; 국가 Korean; 출원번호 10-2021-0192946; 출원일 2021 Dec 30; 등록번호 10-2784871; 등록일 2025 Mar 18)
- PCR primer set for detecting Salmonella serovars and uses thereof (발명자 H-Y Kim, S-M Yang, H Yoon, D Kim; 국가 Korean; 출원번호 10-2021-0119597; 출원일 2021 Dec 30; 등록번호 10-2635143; 등록일 2024 Feb 05)
- Biomarker for discrimination of Mycobacterium avium subsp. paratuberculosis subtype and use thereof (발명자 D Kim, J Lim, HS Yoo, H-T Park; 국가 Korean; 출원번호 10-2020-0115887; 출원일 2020 Sep 10; 등록번호 10-2359838; 등록일 2022 Feb 03)

## 수상과 선정

연구실이 2022년 6월부터 2026년 6월까지의 항목으로 게시한 수상 17건이다. 연구실이 게시한 연·월을 따르며, 2026년 4월 KAIST 부임 전 수상을 포함한다.[^newsdata]

- 2026-06 · 한국미생물·생명공학회 연례 학술대회에서 Soyee Kim이 포스터 발표 장려상을 받았다.
- 2025-11 · 한국공업화학회 추계 총회 및 학술대회에서 Linh Khanh Nong이 Best Poster Award를 받았다.
- 2025-11 · 한국공업화학회 추계 총회 및 학술대회에서 Minchang Jang이 Best Poster Award를 받았다.
- 2025-10 · 한국화학공학회 가을 총회 및 국제 학술대회에서 Jihoon Woo가 Best Poster Award를 받았다.
- 2025-09 · KSBB-AFOB Conference 포스터 세션에서 Ina Bang이 Best Paper Presentation Award를 받았다.
- 2025-06 · 한국공업화학회 춘계 총회 및 국제학술대회에서 Jaehyung Kim이 Best Poster Award를 받았다.
- 2025-06 · 한국공업화학회 춘계 총회 및 국제학술대회에서 Jihoon Woo가 Best Poster Award를 받았다.
- 2024-04 · 한국화학공학회 춘계 학술대회에서 Ina Bang이 Best Poster Award를 받았다.
- 2024-04 · 한국생물공학회 춘계 학술발표대회에서 Joon Young Park이 Best Poster Award를 받았다.
- 2023-11 · 한국공업화학회 추계 학술대회에서 Joon Young Park이 Best Poster Award를 받았다.
- 2023-10 · 한국생물공학회 추계학술발표대회 및 국제심포지엄에서 Joon Young Park이 Best Poster Award를 받았다.
- 2023-06 · 한국미생물·생명공학회 연례 학술대회 및 국제심포지엄에서 Ina Bang이 포스터 발표 장려상을 받았다.
- 2023-06 · 한국미생물·생명공학회 연례 학술대회 및 국제심포지엄에서 Joon Young Park이 Best Poster Award를 받았다.
- 2023-05 · 한국공업화학회 춘계 학술대회에서 Joon Young Park이 Best Poster Award를 받았다.
- 2022-09 · 한국생물공학회 추계학술발표대회 및 국제심포지엄에서 Minchang Jang이 Best Poster Award를 받았다.
- 2022-06 · 한국미생물·생명공학회 연례 학술대회 및 국제심포지엄에서 Sang-Mok Lee가 Best Poster Award를 받았다.
- 2022-06 · 한국미생물·생명공학회 연례 학술대회 및 국제심포지엄에서 Ina Bang이 Best Poster Award를 받았다.

## 소식

연구실이 게시한 이전과 연구비 지원 선정 소식이다. 연구비 지원 선정은 김동혁 교수가 KAIST에 부임하기 전의 일이다.[^newsdata]

- 2026-04 · 연구실이 KAIST로 옮겼다. 김동혁 교수가 공학생물학대학원에 부교수로 부임했다.
- 2023-09 · Ina Bang이 교육부가 지원하는 한국연구재단 기초과학 연구사업의 연구비 지원 대상으로 선정됐다.

## 연락과 위치

- 연구실 위치는 대전광역시 유성구 대학로 291, KAIST Meta Convergence1(W13) 6층 602-11호다.[^contact]
- 교수 기관 전화는 042-350-4416이다.[^faculty]
- 교수 업무 이메일은 donghyuk@kaist.ac.kr이다.[^members]
[^home]: Systems Biology and Machine Learning Lab 첫 화면. <https://sbml-lab.ai> (열람 2026-12-04).

[^faculty]: KAIST 공학생물학대학원 전임교수 김동혁 교수 소개. <https://eb.kaist.ac.kr/bbs/board.php?bo_table=sub2_1_a&wr_id=29> (열람 2026-12-04).

[^research]: SBML 연구 소개. <https://sbml-lab.ai/assets/js/data/research-data.js> (열람 2026-12-04).

[^ml]: SBML 연구 소개, Machine Learning for Biological Data. <https://sbml-lab.ai/assets/js/data/research-data.js> (열람 2026-12-04).

[^regulation]: SBML 연구 소개, Transcriptional Regulatory Network Reconstruction. <https://sbml-lab.ai/assets/js/data/research-data.js> (열람 2026-12-04).

[^cellfactory]: SBML 연구 소개, Genome-Scale Metabolic Modeling과 Characterization of High-Value Bacterial Strains. <https://sbml-lab.ai/assets/js/data/research-data.js> (열람 2026-12-04).

[^resistance]: SBML 연구 소개, Anti-Microbial Resistance. <https://sbml-lab.ai/assets/js/data/research-data.js> (열람 2026-12-04).

[^pubdata]: SBML Publications 논문·특허·학회 게시 목록. <https://sbml-lab.ai/assets/js/data/publications-data.js> (열람 2026-12-04).

[^newsdata]: SBML News 수상·소식 게시 목록. <https://sbml-lab.ai/assets/js/data/news-data.js> (열람 2026-12-04).

[^contact]: SBML Contact Us. <https://sbml-lab.ai/contact> (열람 2026-12-05).

[^asmoct]: Applied and Environmental Microbiology, 2026-10-08, 논문 서지와 저자 소속. <https://journals.asm.org/doi/abs/10.1128/aem.01295-26> (열람 2026-12-05).

[^asmjune]: Applied and Environmental Microbiology, 2026-06-22, 논문 서지와 저자 소속. <https://journals.asm.org/doi/abs/10.1128/aem.00900-26> (열람 2026-12-05).

[^members]: SBML Members의 교수·구성원·졸업생·인턴 공개 자료. <https://sbml-lab.ai/assets/js/data/members-data.js> (열람 2026-12-05).

[^affiliation]: OpenAlex A5085474028 논문 목록, 저자 소속. <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5085474028,publication_year:2021-2026> (열람 2026-12-04).

[^p3byline]: Current Opinion in Biotechnology 2026년 세균 전사 조절 리뷰의 Crossref 저자 명단·출판 월. <https://api.crossref.org/works/10.1016/j.copbio.2026.103505> (열람 2026-12-04).

[^juneabstract]: N. Arumugam 외, S. Park, Applied and Environmental Microbiology 92(7), e00900-26 (온라인 2026-06-22). <https://doi.org/10.1128/aem.00900-26> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5085474028,publication_year:2021-2026> (열람 2026-12-04).

[^p1]: N. Arumugam 외, S. Park, Applied and Environmental Microbiology, e01295-26 (온라인 2026-10-08). <https://doi.org/10.1128/aem.01295-26> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5085474028,publication_year:2021-2026> (열람 2026-12-04).

[^p2]: L. K. Nong, D. Kim, Journal of Biological Engineering (2026). <https://doi.org/10.1186/s13036-026-00769-z> 초록 기준(Crossref 등록 초록). 초록 원문 <https://api.crossref.org/works/10.1186/s13036-026-00769-z> (열람 2026-12-04).

[^p3]: I. Bang 외, D. Kim, Current Opinion in Biotechnology (2026). <https://doi.org/10.1016/j.copbio.2026.103505> 초록 기준(Semantic Scholar 등록 초록). 초록 원문 <https://api.semanticscholar.org/graph/v1/paper/DOI:10.1016/j.copbio.2026.103505?fields=title,abstract,venue,year,externalIds,publicationDate> (열람 2026-12-04).

[^p4]: H. J. Jung 외, S. W. Yang, The Plant Cell (2026). <https://doi.org/10.1093/plcell/koag155> 초록 기준(Crossref 등록 초록). 초록 원문 <https://api.crossref.org/works/10.1093/plcell/koag155> (열람 2026-12-04).
