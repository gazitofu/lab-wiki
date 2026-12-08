# Energy Process Engineering Laboratory

**서울대학교 공과대학 화학생물공학부 · 이종민 교수**

- 분야: 공정시스템 및 에너지공정공학[^dept]
- 대분야: 기계·로봇·제조, 컴퓨팅·AI
- 태그: 스마트 제조[^smart], 제어 이론·제어 공학[^control], 강화학습[^rl], 이상·변화점 탐지[^anomaly], 설명 가능한 AI(XAI)[^explain], 연속학습[^continual]
- 홈페이지: <http://epel.snu.ac.kr/>
- 근거와 출처: [Energy Process Engineering Laboratory 근거 페이지](epel-sources.md)

> 화학 공장을 어떻게 설계하고 운영할지, 물리 법칙과 현장 데이터를 함께 써서 판단하는 방법을 연구한다.[^research]

## 무엇을 연구하나

화학 공정은 원료를 제품으로 바꾸기 위해 반응·분리 같은 작업을 이어 놓은 것이다. 이 연구실은 어떤 장치를 어떤 순서로 연결할지, 운전 중 무엇을 조절할지, 장비나 제품에 이상이 생겼음을 어떻게 알아낼지 연구한다. 공정 흐름도(장치와 장치 사이의 물질 흐름을 그린 도식)를 만드는 생성 인공지능(배운 패턴을 바탕으로 새 자료를 만드는 인공지능)을 조사하고, 물리 법칙에 따른 계산과 기계학습(데이터에서 패턴을 찾아 판단하는 계산 방법)을 결합한다.[^research]

제조 설비의 운전 데이터를 바탕으로 이상을 감시하고, 공정이 목표 상태를 유지하도록 입력을 자동으로 바꾸는 기술을 연구한다.[^smart]
연구실은 모델 예측 제어(Model Predictive Control, MPC, 새 측정값을 받을 때마다 제어 대상의 앞으로 일정 구간의 상태 변화를 예측해 목표에 맞는 입력을 다시 계산하고, 그중 첫 입력만 적용하는 제어 방법)의 설계와 성능을 연구한다.[^control]
모델 예측 제어와 강화학습(Reinforcement Learning, RL, 시행착오에서 얻는 보상을 키우는 행동을 배우는 방법)을 결합해 강화학습 제어의 신뢰성과 해석 가능성을 높이는 것을 목표로 연구한다.[^rl]

공장에서는 제품 품질이나 장치 내부 상태를 계속 직접 측정하기 어렵다. 연구실은 물리 법칙을 반영한 계산식과 운전 자료를 학습하는 모형을 결합해, 직접 측정할 수 없는 상태와 모형의 매개변수를 추정하는 방법을 개발한다. 물리 모형은 공정에 관한 지식을 반영하고 데이터 모형은 그 계산식에서 빠진 시간에 따른 변화를 보완한다.[^hybrid]

새로 설계한 공정은 설치·운전 비용과 환경 영향을 함께 평가한다. 기술경제성 분석(Techno-Economic Analysis, TEA)은 공정의 설계·운전 성능을 설비비와 운영비 같은 경제 지표로 환산하는 방법이다. 전과정평가(Life Cycle Assessment, LCA)는 원료부터 사용·처분까지 전 단계가 환경에 미치는 영향을 따지는 방법이다. 연구실은 공정 모사 결과를 환경 자료와 연결해 자원 소비와 온실가스 배출이 집중되는 단계를 찾고, 설계 대안을 비교한다.[^assessment]

## 주요 연구 주제

### 생성 인공지능을 이용한 공정 설계

연구실은 장치의 연결 구조를 만들어 내는 생성 모형을 설계 초기의 대안 탐색에 쓰는 방법을 연구한다. 대형 언어 모델(Large Language Models, LLMs, 많은 글을 학습해 글을 이해하고 생성하는 인공지능 모형)로 공정 모형을 구성하거나 운전 조건을 정하는 방법도 탐색한다.[^design] 대표 논문 1은 바깥쪽 계산에서 공정의 연결 구조 후보를 찾고, 안쪽 계산에서 후보별 운전 조건을 물리 기반 모사로 최적화하는 방법을 제안했다.[^p1]

### 자율 제어와 물리·데이터 결합 모형

공장에 들어오는 원료의 상태가 달라지는 등 외란이 생기거나, 공정의 반응을 충분히 설명하는 모형이 없을 때도 목표값을 유지하는 제어 방법을 연구한다. 모델 예측 제어와 강화학습을 결합해 예측 성능과 판단의 신뢰성을 높이는 제어 틀을 연구한다.[^research] 대표 논문 2는 운전 자료로 목표값에 이르는 경로와 그 경로 주변에서의 반응을 계산했다. 목표로 움직이는 구간과 정상 상태 구간에 각기 다른 모델 예측 제어를 적용했다.[^p2]

대표 논문 3은 고분자 제조에서 물리 모형이 계산한 값과 측정값을 결합해 용융 지수(정해진 온도와 하중에서 일정 시간 동안 흘러나온 고분자의 질량으로, 녹은 고분자를 규격화된 구멍에 통과시켜 잰 값)를 예측했다.[^p3] 대표 논문 4는 폴리에틸렌 테레프탈레이트(Polyethylene Terephthalate, PET)의 화학 재활용용 반응기를 모형화하고 반응물(화학 반응에서 소비되어 다른 물질로 바뀌는 물질)의 점도가 전환율에 미치는 영향을 분석했다.[^p4]

### 이상 탐지와 판단 근거 설명

공정 데이터가 평소와 다른 양상을 보이거나 새 고장 신호가 들어오는 것을 알아내는 이상 탐지 알고리즘을 개발한다.[^anomaly]
고장으로 판단한 근거와 고장의 원인을 사람이 이해할 수 있도록 설명 가능한 인공지능(Explainable Artificial Intelligence, XAI) 방법을 개발한다.[^explain]
새 고장이 나타날 때 운전 중 들어오는 자료로 진단 모형을 갱신하는 증분 학습 방법을 연구한다.[^continual]
서로 다른 종류의 자료에서 정보를 모으는 다중 양식 학습도 연구한다.[^research] 대표 논문 5는 처음 나타난 고장을 알아내고 진단 모형을 갱신하는 방법, 대표 논문 6은 반도체 제조 중 식각(표면에서 화학 반응을 일으키거나 입자를 쏘는 등의 방법으로 재료의 지정된 부위나 층을 제거하는 공정)의 종료 시점 판단 방법을 다룬다.[^p5][^p6]

### 에너지와 비용을 고려한 공정 평가

공정의 설치비·운전비·성능을 함께 살피며 장치 구성과 운전 조건을 탐색한다. 환경 평가에서는 에너지 소비와 온실가스 배출, 자원 사용을 공정 전 단계에 걸쳐 비교한다.[^assessment] 대표 논문 7은 액화천연가스(Liquefied Natural Gas, LNG) 운반선의 가스 재액화와 연료 공급을 나누어 평가하고, 두 계통의 조합이 항해 중 단위 시간에 탱크 안 액체가 기체로 바뀌는 비율에 따라 어떻게 달라지는지 비교했다.[^p7]

## 대표 논문

이종민 교수가 서울대에 재직하며 발표한 논문 중 공정 설계, 제어, 모델링, 감시와 에너지 공정 평가를 다룬 7편이다. ‘쉽게 말하면’ 칸은 각 논문의 초록만을 근거로 썼다. 연도는 연구실 목록의 분류다.

| 번호 | 연도 | 논문 | 쉽게 말하면 |
|---|---|---|---|
| 1 | 2026 | [Automated generative process synthesis via transformer-based dual-loop simulation and optimization](https://doi.org/10.1002/aic.70489)[^p1] | 학습 모형은 공정 장치의 연결 구조를 글자열로 받아 수치로 나타낸다. 바깥쪽 최적화는 구조를 수치로 나타낸 공간에서 후보를 찾고, 안쪽 계산은 물리 법칙에 따른 공정 모사로 각 후보의 운전 조건을 최적화한다. 세 가지 공정 사례에서 이미 쓰이는 구성을 다시 찾고 대안도 찾았다. |
| 2 | 2022 | [Data-driven model predictive control design for offset-free tracking of nonlinear systems](https://doi.org/10.1080/00207179.2022.2051074)[^p2] | 운전 자료로 목표까지 움직이는 경로를 개선한 뒤, 상태가 변하는 구간과 상태가 안정되는 구간에 서로 다른 제어 방식을 적용했다. 원료를 계속 넣고 빼면서 섞는 반응기를 모사해 주어진 운전 범위에서 목표값을 지속적인 오차 없이 따르고 외부 변화에도 대응함을 보였다. |
| 3 | 2022 | [Hybrid modeling approach for polymer melt index prediction](https://doi.org/10.1002/app.52987)[^p3] | 고분자 제조 중 반응 속도와 평균 분자량을 물리 모형으로 계산했다. 그 결과와 현장 측정값을 함께 학습해 제품의 용융 지수를 예측했다. 자료만 쓰는 방식과 물리 모형만 쓰는 방식에 비해 예측 정확도와 다른 조건에 적용하는 능력이 개선됐다. |
| 4 | 2025 | [Modeling and optimization of PET hydrogenolysis in a slurry bubble column reactor](https://doi.org/10.1021/acs.iecr.4c04608)[^p4] | 기체·액체·고체가 함께 있는 기포탑 반응기를 계산 모형으로 만들고, 재활용하려는 고분자가 반응해 다른 물질로 바뀌는 비율을 살폈다. 반응물의 점도와 촉매 크기, 투입 비율이 그 비율에 중요했다. |
| 5 | 2025 | [Unsupervised incremental learning framework for online fault diagnosis](https://doi.org/10.1021/acs.iecr.5c00949)[^p5] | 운전 중 들어오는 자료에서 이전에 본 적 없는 종류의 고장을 찾아 분류를 붙이고, 새 자료를 반영해 진단 모형을 계속 갱신했다. 화학 공정과 기계의 회전 부품에 관한 자료로 평가했다. |
| 6 | 2025 | [Adaptive learning strategies for addressing chamber variations in real-time endpoint detection of semiconductor plasma etching](https://doi.org/10.1007/s10845-025-02715-0)[^p6] | 여러 식각 장비에서 얻은 빛의 파장별 세기 자료를 썼다. 새 장비에서도 쓸 수 있는 자료에는 높은 비중을 주고, 새 장비 고유의 특성은 남기는 방식으로 종료 시점 감지 모형을 적응시켰다. 시험한 적응 조건 모두에서 감지 성능이 개선됐다. |
| 7 | 2025 | [Optimal design of BOG reliquefaction systems for LNG carriers: A focus on GMS performance during loaded voyages](https://doi.org/10.1007/s11814-024-00348-2)[^p7] | 운반선의 탱크에서 자연히 끓어 나오는 가스를 다시 액화하는 계통과, 연료로 보내는 계통을 나누어 평가했다. 증발하는 가스의 비율이 달라지면 전체 가스 관리에 유리한 계통 조합도 달라졌다. |

## 교수와 전문 분야

이종민 교수의 전공은 공정시스템 및 에너지공정공학이다. 서울대학교에서 화학공학 학사(1996년), 미국 조지아공과대학교에서 화학·생물분자공학 박사(2004년)를 받았다. 캐나다 앨버타대학교 조교수를 거쳐 2010년 9월 서울대학교 화학생물공학부에 부임했으며, 2018년 9월부터 교수로 재직 중이다. 연구실 교수 소개는 2017년 11월부터 서울대학교 공학전문대학원 겸임교수도 맡고 있다고 적는다.[^prof][^dept]

주요 연구 관심사는 인공지능을 이용한 화학 공정 설계, 자율 운전 제어, 물리와 데이터를 결합한 모델링, 공정 이상 감시, 공정의 환경성과 경제성 평가다.[^prof]

## 응용 분야

반도체 제조의 식각 종료 시점을 판단하고, 고분자 공정의 제품 품질이나 화학 공정의 고장을 운전 자료에서 알아내는 데 적용한다. 화학 재활용 반응기와 에너지 운반선의 가스 관리 공정처럼 장치 구성과 운전 조건을 함께 정해야 하는 문제도 다룬다.[^p3][^p4][^p5][^p6][^p7]

## 구성원

연구실 Current Members의 24명이다. 표의 과정 구분은 박사 후보(Ph.D. Candidate) 14명, 박사과정(Ph.D. Student) 8명, 석사과정 2명이다. 대표 논문 참여는 같은 이름의 저자를 같은 사람으로 보아 표시했다.[^members]

| 이름 | 과정 | 연구 주제 | 이메일 | 대표 논문 참여 |
|---|---|---|---|---|
| Joonsoo Park | 박사 후보(Ph.D. Candidate) | Reinforcement Learning | jsphero@snu.ac.kr |  |
| Jae Hwan Choi | 박사 후보(Ph.D. Candidate) | Process Modeling and Optimization | jeahun2@snu.ac.kr | 4 |
| Hae Rang Roh | 박사 후보(Ph.D. Candidate) | Data-driven Process Monitoring and Analysis | hryellow9867@snu.ac.kr | 6 |
| Hyejung Oh | 박사 후보(Ph.D. Candidate) | Fundamental Process Modeling and Data-driven Monitoring | 1998ohhaejung@snu.ac.kr |  |
| Haechang Kim | 박사 후보(Ph.D. Candidate) | Data-driven Process Control and Analysis | viendry@snu.ac.kr |  |
| Yeong Woo Son | 박사 후보(Ph.D. Candidate) | Data-driven Process Modeling | sonsure0609@snu.ac.kr | 1 |
| Jisung Byun | 박사 후보(Ph.D. Candidate) | Hybrid Modeling of Chemical Process for Control and Optimization | js991028@snu.ac.kr |  |
| Wonhyeok Choi | 박사 후보(Ph.D. Candidate) | Data-driven Process Control | hyeok115@snu.ac.kr |  |
| Chan Kim | 박사 후보(Ph.D. Candidate) | Physics integrated Data-driven Modeling | rlacks10@snu.ac.kr | 1, 4 |
| Ji Hun Pak | 박사 후보(Ph.D. Candidate) | Data-driven Process Modeling and Generative Model Applications | jihupark@snu.ac.kr | 1 |
| Gwanghyeon Kwon | 박사 후보(Ph.D. Candidate) | Data-driven Process Modeling and Design | ghkwon98@snu.ac.kr |  |
| Hyeong Ro Yoon | 박사 후보(Ph.D. Candidate) | Model Predictive Control and Data-driven Process Modeling | yhr0110@snu.ac.kr |  |
| Ji Young Yun | 박사 후보(Ph.D. Candidate) | Data-driven Process Modeling and Monitoring | yjy0459@snu.ac.kr |  |
| HyunJun Jang | 박사 후보(Ph.D. Candidate) | BMS Algorithm and Battery Fault Diagnosis | limitsinx@snu.ac.kr |  |
| Seokjin Yoon | 박사과정(Ph.D. Student) | Data-driven and Optimal Control Theory | sethyoon@snu.ac.kr |  |
| DongWoo Kim | 박사과정(Ph.D. Student) | Data-driven Process Modeling | tony9902@snu.ac.kr |  |
| Hoseong Lee | 박사과정(Ph.D. Student) | Data-driven Process Control and Reinforcement Learning | dan330@snu.ac.kr |  |
| Jong Yeop Lee | 박사과정(Ph.D. Student) | Process Modeling and Optimization | jyeop14@snu.ac.kr |  |
| Jongmin Ko | 박사과정(Ph.D. Student) |  | golong277@snu.ac.kr |  |
| Hain Lee | 박사과정(Ph.D. Student) | Process Modeling and Monitoring | hain.lee@snu.ac.kr | 1 |
| Seung Hyun Cho | 박사과정(Ph.D. Student) | Data-driven Process Modeling and Control | csha19@snu.ac.kr |  |
| Yunsung Jung | 박사과정(Ph.D. Student) | Data-driven Process Modeling and Optimization | wjddbstjd27@snu.ac.kr |  |
| Hyungsoo Lee | 석사과정 | Data-driven Process Modeling and Monitoring | billylee0423@snu.ac.kr |  |
| Minwoo Oh | 석사과정 | Data-driven Process Modeling | dhalsdn55@snu.ac.kr |  |

## 졸업생 진로

연구실 Alumni에 게시된 67명의 이름과 학위·과정, 학위 논문 제목이다. 학위·과정 뒤의 괄호에는 연구실이 적은 연월을 넣었다.[^alumni]

| 이름 | 학위·과정 (연도) | 랩이 적은 진로 | 학위 논문 |
|---|---|---|---|
| Seokyoung Hong | PostDoc. (2026.08.) |  |  |
| Sung Hyun Ju | Ph.D. (2026.08.) |  |  |
| Hyun Min Park | Ph.D. (2026.02.) |  | AI-driven stochastic control of energy systems |
| Junseop Shin | Ph.D. (2026.02.) |  | Data-efficient offline reinforcement learning for safe and explainable chemical process control |
| Chae Sun Kim | Ph.D. (2026.02.) |  | Adaptive and self-explainable AI framework for intelligent manufacturing systems |
| Youngseok Bak | Ph.D. (2025.08.) |  | Multi-timescale decision-making in renewable integrated process |
| Hyein Jung | Ph.D. (2025.08.) |  | Techno-economic-environmental analysis methodology of bio-fuel production process |
| Hyunjun Shin | Ph.D. (2025.02.) |  | Optimal design of gas management system integrated with reliquefaction process for LNG carrier |
| Suk Hoon Choi | Ph.D. (2025.02.) |  | Process monitoring with transformer integrating multimodal data, incremental updates, and explainability |
| Kyoungmin Lee | Ph.D. (2024.08.) |  | Robust adaptation strategies of data-driven models for chemical process system |
| Shikyung Yoon | Ph.D. (2024.08.) |  | Minimizing CO2 emission in the ironmaking process: A plant-scale model for an alternative ironmaking process based on fluidized bed reactors |
| Jae Jung Urm | Ph.D. (2024.02.) |  | Optimization modeling language-based framework for steady-state and dynamic simulation and superstructure optimization of large-scale processes .. |
| Jaehyun Shim | Ph.D. (2023.02.) |  | Techno-economic analysis and energy management system for renewable energy micro-grid under climatic variability |
| Sanha Lim | Ph.D. (2023.02.) |  | Model calibration and composition search for catalytic system |
| Min Jun Song | Ph.D. (2023.02.) |  | Data-driven soft sensor development for multi-grade and time-varying processes |
| Shinyoung Bae | Ph.D. (2023.02.) |  | Acceleration of high-performance catalyst development using machine learning techniques |
| Tae Hoon Oh | Ph.D. (2022.02.) |  | Model predictive control for uncertain systems and its integration with reinforcement learning |
| Hye Ji Lee | Ph.D. (2022.02.) |  | Online synchronization for data-based monitoring and control of uneven batch process |
| Solji Choi | Ph.D. (2022.02.) |  | Computationally efficient modeling strategies for chemical reactor system |
| Cheolwon Eo | Ph.D. (2022.02.) |  | Reliability assessment-based safety distance analysis for high-pressure gas pipelines |
| Ja-Ryoung Han | Ph.D. (2022.02.) |  | Optimal design of reactor via multi-scale modeling for distributed hydrogen production |
| Damdae Park | Ph.D. (2021.08.) |  | Probabilistic machine learning approach to process systems engineering through parametric distribution approximation |
| Dongwoo Lee | Ph.D. (2021.08.) |  | Simulation-based framework to improve feasibility of intensified eco-friendly chemical processes |
| Hodong Lee | Ph.D. (2021.08.) |  | Data-driven fault detection and diagnosis using machine learning techniques and information theory |
| Jaehan Bae | Ph.D. (2021.02.) |  | Construction and online adaptation of nonlinear semi-batch process model for digital twin under limited data |
| Byungjun Park | Ph.D. (2021.02.) |  | Computationally efficient multilinear model-based control combined with data-driven trajectory optimization |
| Minjun Kim | Ph.D. (2020.08.) |  | Long-time dynamic simulation of industrial-scale multiphase chemical reactor using computational fluid dynamics |
| Sang Hwan Son | Ph.D. (2020.02.) |  | Optimality enhancement in move-blocked model predictive control and offset-free model predictive control |
| Jong Woo Kim | Ph.D. (2020.02.) |  | Model-based reinforcement learning for process control and optimization |
| Changhwan Huh | Ph.D. (2020.02.) |  | Risk-based inherent safety approach to process design and optimization |
| Seongeon Park | Ph.D. (2020.02.) |  | Computationally efficient simulation and optimization strategies for design of multiphase chemical reactors with complex dynamics |
| Jung Hun Kim | Ph.D. (2019.08.) |  | Model-based experimental design for computationally efficient parameter estimation of fed-batch bioreactors |
| Yeonsoo Kim | Ph.D. (2019.08.) |  | Backstepping model predictive control and stability-oriented learning algorithm for nonlinear optimal control |
| Sungho Kim | Ph.D. (2018.08.) |  | Modeling, simulation, structural analysis and feed characterization of a fluid catalytic cracking process |
| Taekyoon Park | Ph.D. (2018.08.) |  | Genetic algorithm using d-θ clustering, entropy analysis and Z-control |
| Wonje Lee | Ph.D. (2018.08.) |  | Design and optimization of industrial-scale compression system for its efficient and robust operation |
| Seok Goo Lee | Ph.D. (2018.02.) |  | Optimal design and operation of transcritical CO2 vapor compression system for ship transport in CCS chain |
| Gobong Choi | Ph.D. (2018.02.) |  | Integration of planning and scheduling using approximate dynamic programming |
| Dae Shik Kim | Ph.D. (2018.02.) |  | Data-driven approaches to fault detection and diagnosis under multiple faults |
| Dong Hwi Jeong | Ph.D. (2018.02.) |  | Modifier adaptation schemes for data-driven optimization of chemical and biological processes under model-plant mismatch |
| Se-Kyu Oh | Ph.D. (2017.02.) |  | (A) novel iterative learning control method combined with model predictive control for tracking specific points |
| Shinje Lee | Ph.D. (2017.02.) |  | Cooperative estimation and control of large-scale proceses networks |
| Yu Kyung Lim | Ph.D. (2017.02.) |  | Optimal control strategies for gas cooling systems using geometric design and model predictive control |
| Hyuncheol Ryu | Ph.D. (2016.08.) |  | Optimal design and control of silane off-gas recovery process with dividing wall column under periodic disturbances from parallel batch reactors.. |
| Sung Jin Yoo | Ph.D. (2015.08.) |  | Near real-time estimation and optimization of microalga photobioreactor system for productivity improvement |
| Yu Yang | Ph.D. (2011.08.) |  |  |
| Hee Sung Kim | M.S. (2024.08.) |  | Deep learning-augmented genetic algorithm for hydrogen liquefaction optimization |
| Hae Rang Roh | M.S. (2023.08.) |  | Development of robust fault detection algorithm using clustering method for multivariate time-series process data |
| Joonsoo Park | M.S. (2023.02.) |  | Machine learning based approaches to estimation of quality variables in batch processes |
| Youngseok Bak | M.S. (2021.08.) |  | Integration of population balance model with computational fluid dynamics for estimation of oxygen mass transfer rate in bioreactor |
| Jae Jung Urm | M.S. (2020.02.) |  | Process flowsheeting program development for hydrogen isotope separation system |
| Byungjun Lee | M.S. (2020.02.) |  | Model predictive control for reducing NOx emissions from diesel exhaust aftertreatment system |
| Saejin Park | M.S. (2019.02.) |  | Fault diagnosis of an industrial plant using maintenance record and multivariate analysis |
| Sang Hwan Son | M.S. (2016.02.) |  | Fundamental modeling and experimental investigation of polymer washing batch process |
| Hyunjun Shin | M.S. (2015.02.) |  | Model predictive control of mixed refrigerant liquefaction process for stable and economic operation in FLNG |
| Jung Hun Kim | M.S. (2015.02.) |  | Temperature and pressure control scheme for precooling process of carbon dioxide storage tank |
| Taekyoon Park | M.S. (2014.08.) |  | Integrated simulation and optimization for the whole chain of CCS |
| Dae Shik Kim | M.S. (2014.02.) |  | A bayesian approach to robust parameter estimation of physiologically based pharmacokinetics model with drug dissolution model |
| Seok Goo Lee | M.S. (2013.08.) |  | Optimal design and operation of CO2 liquefaction process considering variation in cooling water temperature |
| Sungho Kim | M.S. (2013.08.) |  | Design of gas antisolvent recrystallization process |
| Se-Kyu Oh | M.S. (2013.02.) |  | Development of soft sensor based on Raman spectroscopy for on-line monitoring of glucose concentrations in microalgal production system .. |
| Shinje Lee | M.S. (2013.02.) |  | Nonlinear model predictive control for gas antisolvent recrystallization process |
| Lena Abbasi Brujeni | M.S. (2010.04.) |  |  |
| Hussam Nosair | M.S. (2009.06.) |  |  |
| Qi (Ray) Li | M.S. (2009.04.) |  |  |
| Chang Jun Lee | Postdoc. |  |  |
| Sungho Shin | Undergraduate |  |  |

## 최근 5년 논문 목록

2021년 10월 22일–2026년 10월 22일 기준으로 연구실 Paper 게시판의 연도 분류에서 옮긴 논문 63편이다. 연도는 연구실의 분류를 따르며, 2026년 분류에는 그해 10월 22일 뒤에 출판된 논문도 들어 있다. 저자 이름 뒤 별표는 연구실 표기다.[^papers]

**2026**

- Yeong Woo Son, Ji Hun Pak, Chan Kim, Hyungsoo Lee, Jong Min Lee\*. "Integrating rigorous techno-economic analysis into generative process synthesis for economic optimization". *AIChE Journal, e70758*.
- Shikyung Yoon, Jae Hwan Choi, Sunyoung Kim, Myung Kyun Shin, Jong Min Lee\*. "Decarbonization of brownfield coal-based ironmaking via hydrogen enrichment and carbon capture: A techno-economic case study of the 2.0 Mtpy FINEX process". *Journal of Cleaner Production, 149154*.
- Sung Hyun Ju, Jisung Byun, Seokjin Yoon, Heesung Kim, Unpil Hwang, Minji Kim, Mina Kong, Jong Min Lee\*. "Comparative techno-economic analysis and optimization of CO2 liquefaction processes using Bayesian optimization". *Computers & Chemical Engineering, 109770*.
- Joonsoo Park, Junseop Shin, Jaehyun Shim, Jong Min Lee\*. "An analysis of the impact of dataset distribution on offline reinforcement learning in process control". *Computers & Chemical Engineering, 109748*.
- Tae Hoon Oh, Jong Woo Kim, Yeonsoo Kim, Jong Min Lee\*. "Probability density function-based stochastic nonlinear model predictive control using Fokker–Planck equation". *Automatica, 113150*.
- Yeong Woo Son, Chan Kim, Ji Hun Pak, Hain Lee, Jong Min Lee\*. "Automated generative process synthesis via transformer-based dual-loop simulation and optimization". *AIChE Journal, e70489*.
- Haechang Kim, Hao Chen, Can Li\*, Jong Min Lee\*. "TalkToAgent: A multi-agent LLM Framework for natural language explanation of reinforcement learning policies". *Computers & Chemical Engineering, 109672*.
- Hyun Min Park, Tae Hoon Oh, Jong Min Lee\*. "Q-learning-based stochastic model predictive control for green ammonia production". *Journal of Process Control, 103672*.
- Joonsoo Park, Wonhyeok Choi, Dong Il Kim, Ha El Park, Jong Min Lee\*. "Real-world implementation of offline reinforcement learning for process control in industrial dividing wall column". *Computers & Chemical Engineering, 109383*.
- Gwanghyeon Kwon, Yeong Woo Son, Jae-Uk Lee, Min Ho Chang, Jae Jung Urm, Jong Min Lee\*. "Steady-state modeling and simulation of the integrated isotope separation and water detritiation systems: Parametric studies and performance analysis". *Fusion Engineering and Design, 115513*.
- Sung Hyun Ju, Kyengmin Min, DongWoo Kim, Jaewook Nam\*, Jong Min Lee\*. "Surrogate modeling of slot-die coating manifold for lithium-ion battery manufacturing using mode extraction methods". *Chemical Engineering Science, 122459*.
- Yeong Woo Son, Ji Hun Pak, Chan Kim, Jong Min Lee\*. "Generative transformer-based deep hierarchical VAE model for the automated generation of chemical process topologies". *Computers & Chemical Engineering, 109431*.

**2025**

- Chae Sun Kim, Hae Rang Roh, Yongseok Lee, Yongsin Park, Chanmin Lee, Jong Min Lee\*. "Adaptive learning strategies for addressing chamber variations in real-time endpoint detection of semiconductor plasma etching". *Journal of Intelligent Manufacturing*.
- Haechang Kim, Ji Young Yun, Eunjoo Jung, Bora Lee, Hyeongseok Kim, Jong Min Lee\*. "Decoding industrial-scale battery manufacturing process through integration of causal graphs into explainable artificial intelligence". *Engineering Applications of Artificial Intelligence, 111657*.
- Suk Hoon Choi, Kyoungmin Lee, Jong Min Lee\*. "Unsupervised incremental learning framework for online fault diagnosis". *Industrial & Engineering Chemistry Research, 12087-12097*.
- Suk Hoon Choi, Jong Min Lee\*. "Multimodal learning with missing modality for chemical process system". *Computers & Chemical Engineering, 109196*.
- Hyun Min Park, Se-Kyu Oh, Jinsung Kim, Jong Min Lee\*. "Computationally efficient model predictive control for hybrid electric vehicle using driving pattern recognition network". *International Journal of Control, Automation, and Systems, 1851-1859*.
- Junseop Shin, Joonsoo Park, Jaehyun Shim, Jong Min Lee\*. "ChemDT: A stochastic decision transformer for chemical process control". *Computers & Chemical Engineering, 109155*.
- Hyun Min Park, Jong Min Lee\*, Tae Hoon Oh\*. "Techno-economic assessment and feature importance analysis of gas hydrate-based carbon capture processes". *Energy, 136260*.
- Yeong Woo Son, Jong Min Lee\*. "A diffusion-attention-based algorithm for optimal spatio-temporal sensor placement in distributed parameter systems". *Computers & Chemical Engineering, 109163*.
- Jae Hwan Choi, Chan Kim, Jong Min Lee\*. "Modeling and optimization of PET hydrogenolysis in a slurry bubble column reactor". *Industrial & Engineering Chemistry Research, 9303-9314*.
- Hae Rang Roh, Chae Sun Kim, Yongseok Lee, Jong Min Lee\*. "Dimensionality reduction for clustering of nonlinear industrial data: A tutorial". *Korean Journal of Chemical Engineering, 987-1001*.
- Hyunjun Shin, Dongchan Kim, Wonjae Choi, Jong Min Lee\*. "Optimal design of BOG reliquefaction systems for LNG carriers: A focus on GMS performance during loaded voyages". *Korean Journal of Chemical Engineering, 901-921*.
- Youngseok Bak, Hyuncheol Ryu, Gobong Choi, Dongwoo Lee, Jong Min Lee\*. "Optimization of operational strategies for industrial applications of solar-based green hydrogen". *Applied Energy, 124693*.
- Joonsoo Park, Hyein Jung, Jong Woo Kim\*, Jong Min Lee\*. "Reinforcement learning for process control: Review and benchmark problems". *International Journal of Control, Automation, and Systems, 1-40*.
- Hyein Jung, Jong Woo Kim\*, Jong Min Lee\*. "Two-stage dynamic real-time optimization framework using parameter-dependent differential dynamic programming". *Computers & Chemical Engineering, 108896*.
- Jae Hwan Choi, Shikyung Yoon, Sunyoung Kim, Myung Kyun Shin, Jong Min Lee\*. "Modeling, parameter estimation and optimization of fluidized bed-based alternative ironmaking process for CO2 emission reduction". *Journal of Industrial and Engineering Chemistry, 592-604*.
- Chae Sun Kim, Han Bit Kim, Jong Min Lee\*. "Self-explanatory fault diagnosis framework for industrial processes using graph attention". *IEEE Transactions on Industrial Informatics, 3396-3405*.

**2024**

- Sanha Lim, Hwangho Lee, Hyun Sub Kim, Jun Seop Shin, Jong Min Lee\*, Do Heui Kim\*. "Bayesian-optimization-based design of highly active and stable Fe-Cu/SSZ-13 catalysts for the selective catalytic reduction of NOx with NH3". *Reaction Chemistry & Engineering, 3029-3037*.
- Chae Sun Kim, Hae Rang Roh, Yongseok Lee, Taekyoon Park, Chanmin Lee, Jong Min Lee\*. "Plasma etching endpoint detection in the presence of chamber variations through nonlinear manifold learning and density-based clustering". *IEEE Transactions on Semiconductor Manufacturing, 553-566*.
- Kyoungmin Lee, Suk Hoon Choi, Ji Hun Pak, Jeonghwan Lee, Jong Min Lee\*. "LSTM-based hybrid model and refractive index fault detection for terpolymerization in CSTR". *Industrial & Engineering Chemistry Research, 14700-14711*.
- Junseop Shin, Hyejung Oh, Hyunjoon Jung, Nayeon Park, Jaewook Nam\*, Jong Min Lee\*. "Data-driven analysis of temporal evolution of battery slurry in pipe systems". *Journal of Power Sources, 234834*.
- Nathan P. Lawrence, Seshu Kumar Damarla, Jong Woo Kim, Aditya Tulsyan, Faraz Amjad, Kai Wang, Benoit Chachuat, Jong Min Lee, Biao Huang, R. Bhushan Gopaluni\*. "Machine learning for industrial sensing and control: A survey and practical perspective". *Control Engineering Practice, 105841*.
- Shikyung Yoon, Changkuk Ko, Myung Kyun Shin, Jong Min Lee\*. "Experimental investigation of lab-scale fluidized bed for fine iron ore drying application under constant bed temperature condition". *Advanced Powder Technology, 104443*.
- Kyoungmin Lee, Jong Min Lee\*. "Optimization of Fischer-Tropsch microchannel reactor using computational fluid dynamics and enveloped Bayesian optimization". *Computers & Chemical Engineering, 108658*.
- Shinyoung Bae, Dongjae Shin, Haechang Kim, Jeong Woo Han\*, Jong Min Lee\*. "Accelerated structural optimization for the supported metal system based on hybrid approach combining Bayesian optimization with local search". *Journal of Chemical Theory and Computation, 2284-2296*.
- Yeong Woo Son, Jae Jung Urm, Gwanghyeon Kwon, Jae-Uk Lee, Min Ho Chang, Jong Min Lee\*. "Liquid phase catalytic exchange column of water detritiation system: Steady-state modeling, simulation, and optimization". *Fusion Engineering and Design, 114222*.

**2023**

- Jae Jung Urm, Jae Hwan Choi, Chan Kim, Jong Min Lee\*. "Techno-economic analysis and process optimization of a PET chemical recycling process based on Bayesian optimization". *Computers & Chemical Engineering, 108451*.
- Shinyoung Bae, Tae Hoon Oh, Jong Woo Kim, Yeonsoo Kim\*, Jong Min Lee\*. "Integrating path integral control with backstepping control to regulate stochastic system". *International Journal of Control, Automation, and Systems, 2124-2138*.
- Chae Sun Kim, Hye Ji Lee, Hae Rang Roh, Taekyoon Park, Yongseok Lee, Jewoo Han, Sungun Kwon, Chanmin Lee, Jongwoo Sun, Kukhan Yoon, Jong Min Lee\*. "Improvement of plasma etching endpoint detection with data-driven wavelength selection and Gaussian mixture model". *IEEE Transactions on Semiconductor Manufacturing, 389-39*.
- Min Jun Song, Sung Hyun Ju, Jong Min Lee\*. "Soft sensor development based on just-in-time learning and dynamic time warping for multi-grade processes". *Korean Journal of Chemical Engineering, 1023-1036*.
- Suk Hoon Choi, Dong Hwi Jeong\*, Jong Min Lee\*. "Development of a physics-based surrogate model using two-dimensional first principle equations and optimization of open rack vaporizer". *Applied Thermal Engineering, 120262*.
- Junseop Shin, Yeonsoo Kim\*, Jong Min Lee\*. "Feature construction for on-board early prediction of electric vehicle battery cycle life". *Korean Journal of Chemical Engineering, 1850-1862*.
- Sanha Lim, Jong Min Lee\*. "Model-based fault detecting strategy of urea-selective catalytic reduction (SCR) for diesel vehicles". *Korean Journal of Chemical Engineering, 1616-1622*.

**2022**

- Ja-Ryoung Han, So-Jin Park, Hyoungtae Kim, Shinje Lee\*, Jong Min Lee\*. "Centralized and distributed hydrogen production using steam reforming: challenges and perspectives". *Sustainable Energy Fuels, 1923-1939*.
- Ja-Ryoung Han, Jae Jung Urm, Shinje Lee\*, Jong Min Lee\*. "Simultaneous analysis of hydrogen productivity and thermal efficiency of hydrogen production process using steam reforming via integrated process design and 3D CFD modeling". *Chemical Engineering Reserach and Design, 466-477*.
- Cheolwon Eo, Shikyung Yoon, Jong Min Lee\*. "Analysis of the effect of pipe rupture on adjacent pipes using CFD". *Journal of Loss Prevention in the Process Industries, 104720*.
- Tae Hoon Oh, Hyun Min Park, Jong Woo Kim, Jong Min Lee\*. "Integration of reinforcement learning and model predictive control to optimize semi-batch bioreactor". *AIChE Journal, e17658*.
- Damdae Park, Sangwon Ryu, Gon-Ho Kim, Jong Min Lee\*. "Sparse Bayesian long short-term memory networks for computationally efficient stochastic modeling of plasma etch processes". *Computers & Chemical Engineering, 107696*.
- Jaehyun Shim, Damdae Park, Hoon Taek Chung, Hyuncheol Ryu, Gobong Choi, Jong Min Lee\*. "Techno-economic analysis of micro-grid system design through climate region clustering". *Energy Conversion and Management, 116411*.
- Jong Woo Kim, Tae Hoon Oh, Sang Hwan Son, Jong Min Lee\*. "Primal-dual differential dynamic programming: A model-based reinforcement learning for constrained dynamic optimization". *Computers & Chemical Engineering, 108004*.
- Tae Hoon Oh, Jong Woo Kim, Sang Hwan Son, Dong Hwi Jeong\*, Jong Min Lee\*. "Multi-strategy control to extend the feasibility region for robust model predictive control". *Journal of Process Control, 25-33*.
- Sang Hwan Son, Jong Woo Kim, Tae Hoon Oh, Dong Hwi Jeong, Jong Min Lee\*. "Learning of model-plant mismatch map via neural network modeling and its application to offset-free model predictive control". *Journal of Process Control, 112-122*.
- Sang Hwan Son, Se-Kyu Oh, Byung Jun Park, Min Jun Song, Jong Min Lee\*. "Idle speed control with low-complexity offset-free explicit model predictive control in presence of system delay". *Control Engineering Practice, 104990*.
- Sanha Lim, Byungjun Lee, Sungmu Choi, Yeonsoo Kim\*, Jong Min Lee\*. "Automated Model Calibration for Urea-SCR Systems Using Test-Rig Data". *Industrial & Engineering Chemistry Research, 13523-13531*.
- Min Jun Song, Sung Hyun Ju, Sungkyu Kim, Seung Hwan Oh, Jong Min Lee\*. "Hybrid modeling approach for polymer melt index prediction". *Journal of Applied Polymer Science, e52987*.
- Solji Choi, Ikhwan Jung, Haeun Kim, Jonggeol Na\*, Jong Min Lee\*. "Physics-informed deep learning for data-driven solutions of computational fluid dynamics". *Korean Journal of Chemical Engineering, 515-528*.
- Solji Choi, Yongkyu Lee, Seongho Park, Jong Min Lee\*. "Molecular weight distribution modeling of LDPE in a continuous stirred-tank reactor using coupled deterministic and stochastic approach". *Korean Journal of Chemical Engineering, 798-810*.
- Hye Ji Lee, Shinje Lee\*, Jong Min Lee\*. "Online synchronization in latent variable model predictive control for trajectory tracking of an uneven batch process". *Industrial & Engineering Chemistry Research, 594-604*.
- Shinyoung Bae, Hwangho Lee, Junseop Shin, Hyun Sub Kim, Yeonsoo Kim, Do Heui Kim\*, Jong Min Lee\*. "Data-driven inference of synthesis guidelines for high-performance zeolite-based selective catalytic reduction catalysts at low temperatures". *Chemistry of Materials, 7761-7773*.
- Cheolwon Eo, Jong Min Lee\*. "Safety distance analysis to prevent pipeline chain accidents". *Korean Journal of Chemical Engineering, 1158-1164*.
- Ja-Ryoung Han, Shinje Lee\*, Jong Min Lee\*. "Development of 3D CFD model of compact steam methane reforming process for standalone applications". *Korean Journal of Chemical Engineering, 1182-1193*.
- Byungjun Park, Jong Woo Kim\*, Jong Min Lee\*. "Data-driven model predictive control design for offset-free tracking of nonlinear systems". *International Journal of Control, 1408-1423*.

## 특허

2021년 10월 22일–2026년 10월 22일에 등록된 연구실 게시 특허 11건이다. 같은 제목이라도 등록 국가나 번호가 다르면 등록 건별로 적었다.[^patents]

- 스위트 스팟 분류 및 분석 방법 (등록일 2026-09-09; 상태 등록; 등록번호 10-3018895; 국가 대한민국; 발명자 이종민, 김해창, 배신영, 임산하, 신준섭)
- 촉매 설계 방법 (등록일 2025-07-07; 상태 등록; 등록번호 10-2832908; 국가 대한민국; 발명자 이종민, 김도희, 임산하, 배신영, 신준섭, 이황호)
- 배터리 수명 예측 방법 (등록일 2025-07-02; 상태 등록; 등록번호 10-2830880; 국가 대한민국; 발명자 이종민，신준섭，김연수)
- 촉매 설계 방법 (등록일 2024-10-08; 상태 등록; 등록번호 10-2716953; 국가 대한민국; 발명자 이종민, 배신영, 임산하, 신준섭, 김도희, 이황호)
- 원자 단위 구조 최적화 방법 (등록일 2024-07-08; 상태 등록; 등록번호 10-2684179; 국가 대한민국; 발명자 이종민, 배신영, 임산하, 신준섭, 한정우, 신동재)
- 생물반응기의 운전 조건을 결정하는 장치 및 방법 (등록일 2024-03-08; 상태 등록; 등록번호 ZL202080013906.0; 국가 중국; 발명자 김대식, 방성은, 신종환, 김일출, 박선미, 이종민, 배재한, 이혜지, 김정훈)
- 최적화 계산 장치 및 방법 (등록일 2024-02-27; 상태 등록; 등록번호 11,915,155; 국가 미국; 발명자 이종민, 이관영, 김연수, 박태균, 최고봉)
- 생물반응기의 운전 조건을 결정하는 장치 및 방법 (등록일 2023-10-05; 상태 등록; 등록번호 7361351; 국가 일본; 발명자 김대식, 방성은, 신종환, 김일출, 박선미, 이종민, 배재한, 이혜지, 김정훈)
- 배기가스 후처리 시스템의 이상 진단 방법 (등록일 2022-11-10; 상태 등록; 등록번호 10-2467132; 국가 대한민국; 발명자 이종민, 임산하, 배신영, 김연수)
- 공정 이상 진단 방법 (등록일 2022-06-10; 상태 등록; 등록번호 10-2409184; 국가 대한민국; 발명자 이종민, 이호동, 임산하, 배신영)
- 배기가스 후처리 시스템 제어 장치 (등록일 2022-05-31; 상태 등록; 등록번호 10-2405841; 국가 대한민국; 발명자 이종민, 배신영, 임산하, 김연수)

## 과제

수행 기간이 2021년 10월 22일–2026년 10월 22일과 겹치는 과제 1건이다.[^project]

- [민간 과제] 반도체 폐수 처리 시설의 데이터 기반 모델링 및 실시간 최적 제어 실증 관련 과제 (기간 2026-02-02–2026-12-31)

## 수상과 선정

연구실 소식의 수상·선정 게시 19건과 학부 교수 소개에 실린 이종민 교수의 수상 2건이다. 연구실 소식은 게시일, 학부 소개는 연도 표기다.[^news][^dept]

- 2026-09-21 · 윤지영 학생이 2026 IFAC 2008 참여기금상 수상자로 선정되었습니다.
- 2026-09-08 · 손영우 학생이 서울대학교 화학생물공학부 동진우수논문상 수상자로 선정되었습니다.
- 2026-09-08 · 심규성, 황건, 이종승,채민규 학생이 제2회 전국 환경안전 설계 경진대회에서 대상을 수상하였습니다.
- 2026-04-24 · 권광현 학생과 김해창 학생이 2026년도 한국화학공학회 봄 학술대회에서 각각 우수 구두 발표상과 우수 포스터 발표상을 수상했습니다.
- 2025-11-06 · 이호성 학생이 The 25th International Conference on Control, Automation and Systems (ICCAS 2025)에서 Outstanding Paper Award를 수상했습니다.
- 2025-10-17 · 김찬 학생, 정윤성 학생, 김해창 학생이 2025년 한국화학공학회 가을 학술대회에서 각각 우수 구두 발표상, 우수 포스터 발표상, 회명 대학원 연구상을 수상했습니다.
- 2025-04-25 · 손영우 학생이 2025년도 한국화학공학회 봄 학술대회에서 우수 구두 발표상을 수상했습니다.
- 2024-10-18 · 김동우 학생이 2024년도 한국화학공학회 가을 학술대회에서 우수 포스터 발표상을 수상했습니다.
- 2024-06-19 · 김채선 학생이 서울대학교 BK21 4단계 대학원혁신사업단 제8회 BK21 콜로키움에서 우수대학원생으로 선정되었습니다.
- 2024-05-13 · 김채선 학생이 2024년도 한국화학공학회 봄 학술대회에서 우수 구두 발표상을 수상했습니다.
- 2023-11-21 · 김해창 학생과 신준섭 학생이 산학프로젝트챌린지 2023에서 한국산업기술진흥원장상을 수상했습니다.
- 2023-10-27 · 신준섭 학생, 권광현 학생, 윤지영 학생이 2023년도 한국화학공학회 가을 학술대회에서 각각 DL케미칼 대학원 논문상 최우수상, 우수 포스터 발표상, 우수 구두 발표상을 수상했습니다.
- 2023-07-23 · 배신영 박사가 서울대학교 화학생물공학부 동진우수논문상을 수상했습니다.
- 2023-07-17 · 윤지영 학생이 제1회 LG에너지솔루션 산학협력 컨퍼런스에서 우수 포스터 발표상을 수상했습니다.
- 2023-04-21 · 김찬 학생과 정혜인 학생이 2023년도 한국화학공학회 봄 학술대회에서 각각 우수 포스터 발표상과 우수 구두 발표상을 수상했습니다.
- 2022-10-28 · 이경민 학생이 2022년도 한국화학공학회 가을 학술대회에서 우수 구두 발표상을 수상했습니다.
- 2022-08-26 · 김해창 학생이 MCARE 2022에서 Poster Award: Honorable Mention(입선)을 수상했습니다.
- 2022-04-22 · 송민준 학생과 박준수 학생이 2022년도 한국화학공학회 봄 학술대회에서 각각 우수 구두 발표상과 우수 포스터 발표상을 수상했습니다.
- 2021-10-29 · 오태훈 학생과 최재환 학생이 2021년도 한국화학공학회 가을 학술대회에서 각각 회명 대학원 연구상과 우수 포스터 발표상을 수상했습니다.
- 2022 · 이종민 교수가 제14회 화학산업의 날 화학산업유공자 대통령표창을 받았다.
- 2022 · 이종민 교수가 제32회 과학기술우수논문상을 받았다.

## 소식

연구실 News 게시판에서 연구 주제를 소개한 글 19건이다. 날짜는 글의 게시일이다.[^news]

- 2025-10-01 · 실제 운전 자료로 냉동시스템의 물리 모형을 보정해 안전하고 효율적인 운전을 연구하는 민간 과제를 소개했다.
- 2025-08-01 · 물리정보 신경망 모형과 제조 데이터를 결합하고 실증하는 과학기술정보통신부 과제를 소개했다.
- 2025-07-01 · 에틸렌·초산비닐 공중합체 제조 반응기의 디지털 트윈을 구축하고 운전 조건을 최적화하는 민간 과제를 소개했다.
- 2025-06-30 · 재생에너지 연계 공정의 에너지 관리와 최적 운전에 인공지능을 적용하는 민간 과제를 소개했다.
- 2024-12-31 · 국제핵융합실험로의 물 탈삼중수소 계통 기술을 추적하고, 수소 동위원소 분리 계통과 함께 모사하는 프로그램을 개발하는 한국핵융합에너지연구원 과제를 소개했다.
- 2024-09-09 · 회전 충전층을 이용한 이산화탄소 포집 공정을 모사하는 플랫폼 구축 민간 과제를 소개했다.
- 2024-07-08 · 이산화탄소 액화 공정의 구조와 운전 조건을 비교해 비용을 최적화하는 민간 과제를 소개했다.
- 2024-05-01 · 생성 인공지능으로 적응형 공정 설계 플랫폼을 개발하는 과학기술정보통신부 중견연구 과제를 소개했다.
- 2024-03-19 · 수소 동위원소를 분리하는 초저온 증류 설계에 쓸 기계학습 대체 모형을 개발하는 한국핵융합에너지연구원 과제를 소개했다.
- 2024-02-29 · 분자 수준부터 전체 공정까지 통합해 모사하는 플랫폼을 개발하는 과학기술정보통신부 중견연구 과제를 소개했다.
- 2023-07-01 · 배터리 관리 시스템에 적용할 강화학습 기반 충전 알고리즘 개발 민간 과제를 소개했다.
- 2023-06-01 · 기존 운전 자료로 제어 방식을 학습하는 오프라인 강화학습 기반 공정 제어 민간 과제를 소개했다.
- 2022-12-15 · 배터리 양산 공정의 편차를 줄이기 위해 제조 데이터에서 품질을 예측하는 모형을 개발하는 민간 과제를 소개했다.
- 2022-06-27 · 물리 모형과 운전 자료로 보정한 값을 결합해 전기차 냉난방의 에너지 사용량을 줄이는 제어 기술 개발 민간 과제를 소개했다.
- 2022-05-24 · 벤젠·톨루엔·자일렌의 분리·정제 시스템을 개발하고 제조 반응기를 최적 설계하는 과제를 소개했다.
- 2022-04-18 · 운전 조건의 확률적 변화에 대응하면서 비용을 줄이는 모델 예측 제어를 하이브리드 전기차의 동력 배분에 적용하는 민간 과제를 소개했다.
- 2022-04-01 · 액화천연가스 재액화 공정을 기계학습으로 나타내고 탱크 압력을 모델 예측 제어로 조절하는 민간 과제를 소개했다.
- 2022-02-01 · 고분자 공정의 디지털 트윈과 데이터 기반 품질 예측 모형을 구축하는 민간 과제를 소개했다.
- 2022-02-01 · 메타크릴산메틸·부타디엔·스티렌 고분자 배치 생산의 디지털 트윈과 품질 예측 모형을 구축하는 민간 과제를 소개했다.

## 연락과 위치

- 연구실 주소 서울특별시 관악구 관악로 1, 서울대학교 302동 713호[^contact][^home]
- 교수 호실 302동 723호[^contact][^dept]
- 연구실 전화 02-880-1504[^contact][^home]
- 교수 전화 02-880-1878[^contact][^prof][^dept]
- 교수 이메일 jongmin@snu.ac.kr[^contact][^prof]
[^dept]: 서울대학교 화학생물공학부 교수진, 이종민 교수 자료. <http://cbe.snu.ac.kr/cbe/pgm/professorMng/listScrollAjax.json?pageIndex=3&menuNo=300015&profCate=66&techCate=&orderName=PROF_NAME>. 2026-12-07 관측.
[^home]: Energy Process Engineering Laboratory 첫 화면. <http://epel.snu.ac.kr/>. 2026-12-07 관측.
[^research]: 연구실 Research, 연구 개요와 주제 01–05. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^smart]: 연구실 Research, 주제 02 Autonomous Process Control 및 04 Intelligent Process Monitoring and Data Analytics. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^control]: 연구실 Research, 주제 02 Autonomous Process Control. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^rl]: 연구실 Research, 주제 02 Autonomous Process Control. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^anomaly]: 연구실 Research, 주제 04 Intelligent Process Monitoring and Data Analytics. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^explain]: 연구실 Research, 주제 04 Intelligent Process Monitoring and Data Analytics. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^continual]: 연구실 Research, 주제 04 Intelligent Process Monitoring and Data Analytics. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^hybrid]: 연구실 Research, 주제 03 Data-Enhanced Modeling of Complex Systems. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^design]: 연구실 Research, 주제 01 AI-Driven Acceleration in Chemical Process Design. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^assessment]: 연구실 Research, 주제 05 Sustainability and Economic Assessment in Process Systems. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub2_1>. 2026-12-07 관측.
[^prof]: 연구실 Professor, Jong Min Lee. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub1_1>. 2026-12-07 관측.
[^members]: 연구실 Current Members. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub1_2>. 2026-12-07 관측.
[^alumni]: 연구실 Alumni. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub1_3>. 2026-12-07 관측.
[^papers]: 연구실 Paper, 연도별 분류는 근거 페이지의 논문 자료 표 참조. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub3_1>. 2026-12-07 관측.
[^patents]: 연구실 Patent, 연도별 분류는 근거 페이지의 특허 자료 표 참조. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub3_2>. 2026-12-07 관측.
[^news]: 연구실 News, 각 쪽은 근거 페이지의 소식 자료 표 참조. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub4_1>. 2026-12-07 관측.
[^contact]: 연구실 Contact, 교수와 연구실의 호실·전화 및 교수 이메일. <https://epel.snu.ac.kr/bbs/board.php?bo_table=sub5_1>. 2026-12-07 관측.
[^project]: 연구실 게시 글, 반도체 폐수 처리 시설의 데이터 기반 모델링 및 실시간 최적 제어 실증 관련 과제. <http://epel.snu.ac.kr/bbs/board.php?bo_table=sub4_1&wr_id=124&page=2>. 2026-12-07 관측.
[^p1]: Y. W. Son 외, J. M. Lee, AIChE Journal (2026). <https://doi.org/10.1002/aic.70489> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
[^p2]: B.-J. Park, J. W. Kim, J. M. Lee, International Journal of Control (2022). <https://doi.org/10.1080/00207179.2022.2051074> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
[^p3]: M. J. Song 외, J. M. Lee, Journal of Applied Polymer Science (2022). <https://doi.org/10.1002/app.52987> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
[^p4]: J. H. Choi, C. Kim, J. M. Lee, Industrial & Engineering Chemistry Research (2025). <https://doi.org/10.1021/acs.iecr.4c04608> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
[^p5]: S. H. Choi, K. Lee, J. M. Lee, Industrial & Engineering Chemistry Research (2025). <https://doi.org/10.1021/acs.iecr.5c00949> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
[^p6]: C. S. Kim 외, J. M. Lee, Journal of Intelligent Manufacturing (2025). <https://doi.org/10.1007/s10845-025-02715-0> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
[^p7]: H. Shin, D. Kim, W. Choi, J. M. Lee, Korean Journal of Chemical Engineering (2024). <https://doi.org/10.1007/s11814-024-00348-2> 초록 기준(OpenAlex 등록 초록). 연구실 목록은 2025년 분류에 둔다. 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100382860,publication_year:2021-2026>. 2026-12-07 관측.
