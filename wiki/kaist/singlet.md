# Rhee Group (CPRL)

**KAIST 화학과 · 이영민 교수**

- 영문 이름: Computational Photodynamics Research Lab[^home]
- 분야: 이론·계산 물리화학, 광화학, 화학 계산용 양자 알고리즘[^home]
- 대분야: 화학, 물리·양자
- 태그: 분자 동역학 시뮬레이션[^immm], 양자 컴퓨팅[^quantum]
- 홈페이지: <https://singlet.kaist.ac.kr/>
- 근거와 출처: [Rhee Group (CPRL) 근거 페이지](singlet-sources.md)

> 분자에서 전자와 원자핵의 변화가 물질의 화학적 거동으로 이어지는 과정을 계산하고, 이를 예측할 방법을 개발한다.[^home]

## 무엇을 연구하나

연구실은 빛을 받은 분자(서로 결합한 원자들이 이루는 독립된 단위)에서 일어나는 변화를 이론과 계산으로 살핀다. 단백질 속에서 빛을 흡수하는 부분을 비롯해, 복잡한 분자 환경에서 일어나는 반응을 다룬다.[^research]

전자 상태(전자들의 에너지와 공간 분포를 나타내는 상태)가 바뀌면 빛을 흡수하는 부분과 주변의 상호작용도 달라질 수 있다. 연구실은 원자핵(원자 질량의 대부분이 모여 있는 중심부)의 움직임과 주변 환경의 변화를 함께 계산한다. 양자역학(물질과 빛의 상태 및 변화를 양자 상태와 확률로 설명하는 이론)을 바탕으로 분자의 변화가 관측할 수 있는 신호로 드러나는 과정을 설명하려 한다.[^research]

복잡한 분자계의 변화까지 다루려면 계산량이 커진다. 연구실은 전자 상태를 자세히 다루면서 주변의 영향도 함께 계산하는 모형을 만들고, 양자컴퓨터와 일반 컴퓨터에 계산을 나누어 맡기는 방법도 개발한다.[^research]

## 주요 연구 주제

### 퍼텐셜 에너지 표면 구성과 들뜬 상태의 움직임

퍼텐셜 에너지 표면은 주어진 전자 상태의 에너지를 원자핵 배치에 따라 나타낸 함수이다.[^research]

연구실은 분자 동역학 시뮬레이션(원자에 작용하는 힘으로 원자의 움직임을 시간에 따라 계산하는 방법)을 위해 보간 역학과 분자 역학을 결합한 방법(Interpolation Mechanics/Molecular Mechanics, IM/MM)을 개발한다.[^immm]

양자화학(양자역학으로 원자와 분자의 성질과 반응을 설명하는 분야)의 계산 결과에 보간(알려진 값 사이의 값을 추정하는 방법)을 적용해 퍼텐셜 에너지 표면을 만든다. 이 표면으로 빛에 반응하는 부분을 다루고, 주위는 분자 역학의 힘 모형으로 표현한다.[^research]

들뜬 상태(물질의 에너지가 허용된 최저값을 넘는 양자 상태)와 비단열 전이(원자핵의 움직임과 맞물려 전자 상태가 바뀌는 현상)를 다룰 수 있도록, 전자 상태에 따라 달라지는 전기적 상호작용과 주변의 전하(물체가 전기적 힘을 주고받는 성질을 나타내는 물리량) 분포 변화를 모형에 담는다.[^research]

연구실은 IM/MM 모형 구축을 빠르게 하려고 기계학습(자료에서 규칙을 학습해 새 입력에 대한 출력을 정하는 계산 방법) 기법을 결합하고 있다.[^research] 대표 논문 2에서는 기존 보간법과 신경망(서로 연결된 계산 단위로 자료의 패턴을 학습하는 모형)을 함께 썼다.[^p2]

### 화학계에서 나타나는 양자 효과의 반고전 모의

주변 분자가 열로 움직이거나 전자의 양자적 성질이 빠르게 약해지면 양자 효과를 실험에서 알아보기 어려울 수 있다. 연구실은 이 효과가 드러나는 화학계를 찾고, 전자의 변화와 원자핵의 움직임을 함께 다루는 반고전 모의 계산(고전 물리학의 운동 법칙을 이용해 양자계의 변화를 근사하는 계산)을 개발한다.[^dynamics]

푸아송 괄호 매핑 방정식은 양자 상태를 연속적으로 변하는 변수로 나타내고, 그 변화와 원자핵의 운동이 서로 미치는 영향을 계산하는 식이다. 연구실은 이 방정식의 변형을 개발해 원자핵의 움직임과 주변 환경의 변동이 전자의 시간 변화와 어떻게 연결되는지 살핀다.[^dynamics]

### 전자 구조와 분자의 시간 변화를 계산하는 양자 알고리즘

연구실은 전자 구조(물질 속 전자들의 에너지와 공간적 배열)를 구하는 양자 알고리즘(양자 상태를 조작하고 측정해 답을 얻는 계산 절차)을 개발한다. 장치의 제약을 고려해 양자컴퓨터와 일반 컴퓨터에 작업을 나누고 계산 부담이 큰 연산을 다시 설계한다.[^quantum]

분자의 양자 상태가 시간에 따라 어떻게 변하는지 모의하는 양자 알고리즘도 개발한다.[^quantum]

## 대표 논문

이영민 교수가 KAIST 재직 시기에 저자로 참여한 논문에서 연구 주제별로 두 편씩 골랐다. 「쉽게 말하면」 칸은 각 논문의 초록만을 근거로 썼다.

| 번호 | 연도 | 논문 | 발표처 | 주요 저자 | 쉽게 말하면 |
|---|---|---|---|---|---|
| 1 | 2024 | [Potential energy interpolation with target-customized weighting coordinates: application to excited-state dynamics of photoactive yellow protein chromophore in water](https://doi.org/10.1039/d3cp05643k)[^p1] | Physical Chemistry Chemical Physics | 1저자 Seung Soo Kim, 마지막 저자 Young Min Rhee | 일부 원자 배치의 에너지로 다른 배치의 에너지를 추정할 때, 대상 분자에 맞춰 중요한 내부 좌표에 가중치를 주는 방법을 개발했다. 적절한 좌표를 고르면 반응 경로를 따라 추정 오차가 줄었다. 빛을 흡수하는 단백질의 발색 부분을 예로 들어, 제한된 수의 데이터로 만든 표면에서 빛을 받은 뒤의 움직임을 계산했다. |
| 2 | 2026 | [Minimization of Disorder as a Key Design Principle for Natural Sizes of Light Harvesting 2 Complexes](https://doi.org/10.1021/acs.jpclett.6c00794)[^p2] | The Journal of Physical Chemistry Letters | 1저자 Kwang Hyun Cho, 마지막 저자 Young Min Rhee | 에너지 표면을 만드는 기존 보간법과 신경망을 결합해 자색세균의 광수확 복합체와 회전 대칭이 다른 두 모의 구조를 비교했다. 자연 구조에서 색소가 빛을 받아 들뜰 때 필요한 에너지의 불균일성이 더 작았고, 모의 구조에서는 수소 결합의 교란이 더 많았다. 결과를 토대로 이 불균일성이 에너지 전달 능력에 주는 영향을 분석했다. |
| 3 | 2025 | [Fermi’s Golden Rule Rate Expression for Transitions Due to Nonadiabatic Derivative Couplings in the Adiabatic Basis](https://doi.org/10.1021/acs.jctc.4c00590)[^p3] | Journal of Chemical Theory and Computation | 1저자 Seogjoo Jang, 마지막 저자 Young Min Rhee | 원자핵의 움직임 때문에 전자 상태가 바뀌는 속도를 계산하는 식을 유도했다. 원자핵과 환경의 움직임을 서로 연결된 진동으로 나타내는 모형에서 계산식을 정리했고, 아줄렌 분자가 들뜬 상태에서 빛을 내지 않고 에너지를 잃는 경우에 적용했다. |
| 4 | 2026 | [Effect of Perturbative Vibronic Correction for Spin–Orbit Coupling in Hot Exciton OLED Systems](https://doi.org/10.1021/acs.jpca.5c05378)[^p4] | The Journal of Physical Chemistry A | 1저자 Hyoju Choi, 마지막 저자 Young Min Rhee | 유기 발광 다이오드(Organic Light-Emitting Diode, OLED) 재료에서 분자의 진동을 고려하자 전자 상태 사이의 상호작용이 강해졌다. 시험한 분자들에서 발광에 관여하는 상태로 바뀌는 속도의 계산값도 커졌다. |
| 5 | 2024 | [Variational quantum eigensolver for closed-shell molecules with non-bosonic corrections](https://doi.org/10.1039/d3cp05570a)[^p5] | Physical Chemistry Chemical Physics | 1저자 Kyungmin Kim, 마지막 저자 Young Min Rhee | 변분 양자 고유값 풀이(Variational Quantum Eigensolver, VQE)로 분자의 가장 낮은 에너지를 추정했다. 전자쌍만으로 분자를 표현할 때 빠지는 기여를 보정했으며, 시험한 세 분자에서 에너지 추정치가 기준 계산과 잘 맞았다. |
| 6 | 2024 | [Enhancing the electron pair approximation with measurements on trapped-ion quantum computers](https://doi.org/10.1038/s41534-024-00871-4)[^p6] | npj Quantum Information | 1저자 Luning Zhao, 공동 저자 Young Min Rhee | 전자쌍 근사에서 빠지는 기여를 보정하는 방법을 분자의 결합 길이 변화와 화학 반응에 적용해 에너지 예측 오차를 줄였다. 이온을 가둬 계산하는 양자컴퓨터에서는 보정값이 장치 잡음의 영향을 적게 받았고, 기본 에너지 계산에 오류 완화를 적용한 뒤 최종 반응 에너지는 잡음 없는 모의 계산과 잘 맞았다. |

## 교수와 전문 분야

이영민(Young Min Rhee) 교수는 서울대학교에서 화학 학사와 석사를, 스탠퍼드대학교에서 화학 박사를 받았으며, 캘리포니아대학교 버클리에서 박사후 연구를 했다. 포항공과대학교 화학과와 기초과학연구원을 거쳐 2017년 KAIST 화학과 부교수로 부임했고, 2019년부터 교수로 재직하고 있다. 2023–2024년 스웨덴 왕립공과대 방문교수 이력도 있다.[^people]

전문 분야는 복잡한 분자계의 광화학 현상을 다루는 계산 물리화학이다. 에너지 표면을 보간해 들뜬 분자의 움직임을 계산하는 방법, 전자와 원자핵의 시간 변화를 함께 다루는 반고전 방법, 전자 구조와 분자 동역학 문제를 푸는 양자 알고리즘을 연구한다.[^research]

## 응용 분야

- 인공 광수확 시스템 설계에 참고할 수 있도록, 자색세균 광수확 복합체의 구조와 에너지 전달 사이의 관계를 분석한다.[^p2]
- 유기 발광 다이오드 후보 물질에서는 분자 진동이 발광에 관여하는 전자 상태의 변화에 어떤 영향을 주는지 계산한다.[^p4]
- 양자컴퓨터에서 분자 에너지와 반응 에너지를 구하는 계산법을 개발하고 시험한다.[^p5][^p6]

## 구성원

연구실 People에 게시된 박사과정(Ph.D. Candidate) 11명과 박사후연구원 2명이다. 시작 시점은 해당 과정 또는 직위의 KAIST 시작 연월이다. 대표 논문 참여는 같은 이름의 저자를 같은 사람으로 보아 표시한다.[^people]

| 이름 | 과정 | 시작 | 대표 논문 참여 |
|---|---|---|---|
| Jung Seok Lee | 박사과정 | 2020. 3 |  |
| Jiseung Kang | 박사과정 | 2021. 9 |  |
| Young Kyun Ahn | 박사과정 | 2022. 2 |  |
| Sowon Kim | 박사과정 | 2022. 9 |  |
| Hongseok Choi | 박사과정 | 2023. 3 |  |
| Seung Hun Choi | 박사과정 | 2023. 3 |  |
| Goun Kim | 박사과정 | 2024. 3 |  |
| So Yeon Kim | 박사과정 | 2024. 3 |  |
| Jeyun Ju | 박사과정 | 2024. 3 |  |
| Myeonggyun Choi | 박사과정 | 2026. 3 |  |
| Sungeun Hahm | 박사과정 | 2026. 9 |  |
| Mohammed Alamgir | 박사후연구원 | 2025. 11 |  |
| Jongkwon Ha | 박사후연구원 | 2026. 7 |  |

## 졸업생과 이전 구성원

연구실 People의 Alumni에 게시된 박사 13명, 석사 1명, 이전 박사후연구원 8명이다. 학위·과정, 연도와 진로는 연구실 표기다.[^people]

| 이름 | 학위·과정 (연도) | 랩이 적은 진로 |
|---|---|---|
| Hyoju Choi | Ph.D. (2026) | Samsung Display |
| Seung Soo Kim | Postdoc (2025) | Self-employed |
| Mahroof Kalathingal | Postdoc (2025) | Postdoc, BarIlan University (Israel) |
| Byeong Ki Min | Ph.D. (2025) | Samsung Display |
| Kyungmin Kim | Ph.D. (2024) | QUNOVA Computing |
| Kwang Hyun Cho | Ph.D. (2024) | Postdoc, Rochester University |
| Yeon Ju Go | Ph.D. (2024) | MOGAM Institute for Biomedical Research |
| Soowan Park | Ph.D. (2024) | Samsung Display |
| Jae Whee Park | Ph.D. (2024) | Samsung Display |
| Iulia Brumboiu | Postdoc (2023) | Nicolaus Copernicus University (Poland) |
| Wook Lee | Postdoc (2020) | Kangwon National University |
| Seyoung Chung | Ph.D. (2020) | LG Chem |
| Chang Woo Kim | Ph.D. (2018) | Chonnam National University |
| Weon-Gyu Lee | Ph.D. (2018) | inCerebro |
| Chang Jun Lee | Postdoc (2017) | Self-employed |
| Sun Mi Choi | Ph.D. (2017) | Samsung Display |
| Jae Woo Park | Ph.D. (2015) | Chungbuk National University |
| Hyun Woo Kim | Ph.D. (2014) | Gwangju Institute of Science and Technology (GIST) |
| Jianping Wang | Postdoc (2014) | Northwestern A&F University |
| Pandian Sokkar | Postdoc (2013) | Postdoc, MPI (Germany) |
| Aaron Kelly | Postdoc (2011) | Group Leader, MPI (Germany) |
| Chang-ik Song | M.S. (2011) | LG Chem |

## 최근 논문 목록 (2021–2026)

연구실 Publications의 2021–2026년 구역에 실린 논문 중 26편이다. 연도는 연구실의 연도 구역이며 제목·저자·발표처는 연구실 표기다.[^papers]

**2026**

- K. H. Cho, S. J. Jang, Y. M. Rhee. "Minimization of Disorder as a Key Design Principle for Natural Sizes of Light Harvesting 2 Complexes". *J. Phys. Chem. Lett. 17, 7028–7038 (2026)*. <https://doi.org/10.1021/acs.jpclett.6c00794>
- S. J. Jang, G. Kim, Y. M. Rhee. "Perspective of Fermi’s golden rule and its generalizations in chemical physics". *J. Chem. Phys. 164, 230901 (2026)*. <https://doi.org/10.1063/5.0336272>
- H. Choi, S. W. Park, Y. M. Rhee. "Effect of Perturbative Vibronic Correction for Spin–Orbit Coupling in Hot Exciton OLED Systems". *J. Phys. Chem. A 130, 758–766 (2026)*. <https://doi.org/10.1021/acs.jpca.5c05378>

**2025**

- K. H. Cho, S. Jang, Y. M. Rhee. "Hidden Effects of Anharmonic Bath on the Excitation Energy Transfer in the Light Harvesting 2 Complex of Purple Bacteria". *J. Phys. Chem. Lett. 16, 10473–10482 (2025)*. <https://doi.org/10.1021/acs.jpclett.5c02414>
- J. A. de Gracia Triviño, I. E. Brumboiu, ..., Y. M. Rhee, ..., M. S. G. Ahlquist. "VeloxChem Quantum–Classical Interoperability for Modeling of Complex Molecular Systems". *J. Phys. Chem. A 129, 7575–7587 (2025)*. <https://doi.org/10.1021/acs.jpca.5c03187>
- B. K. Min, J. K. Kang, J. W. Park, S. W. Park, ..., Y. M. Rhee. "Influence of Spin-Dependent Polaron Pair Charge Recombination Rates on Singlet Exciton Yields of Fluorescent Organic Light-Emitting Diode Materials". *J. Phys. Chem. A 129, 3445–3454 (2025)*. <https://doi.org/10.1021/acs.jpca.4c08704>
- S. Jang, B. K. Min, Y. M. Rhee. "Fermi’s Golden Rule Rate Expression for Transitions Due to Nonadiabatic Derivative Couplings in the Adiabatic Basis". *J. Chem. Theory Comput. 21, 1850–1864 (2025)*. <https://doi.org/10.1021/acs.jctc.4c00590>

**2024**

- I. Kim, ..., Y. M. Rhee, ..., H. Kim, ..., S. Kim, Y. Cho, ..., S. Lee, D. S. Kim. "Very-Large-Scale GPU-Accelerated Nuclear Gradient of Time-Dependent Density Functional Theory with Tamm–Dancoff Approximation and Range-Separated Hybrid Functionals". *J. Chem. Theory Comput. 20, 9018–9031 (2024)*. <https://doi.org/10.1021/acs.jctc.4c01003>
- L. Zhao, Q. Wang, ..., Y. M. Rhee, K. Kim. "Enhancing the electron pair approximation with measurements on trapped-ion quantum computers". *npj Quantum Inf. 10, 76 (2024)*. <https://doi.org/10.1038/s41534-024-00871-4>
- L. Zhang, ..., J. Lee, J. Kim, J. Lee, J. Park, ..., H. Kim, Y. M. Rhee, H. Lee, H. Lee. "Red Fluorescence from Organic Microdots: Leveraging Foldamer-Linked Azobenzene for Enhanced Stability and Intensity in Bioimaging Applications". *Small 20, e2401480 (2024)*. <https://doi.org/10.1002/smll.202401480>
- K. H. Cho, S. Jang, Y. M. Rhee. "Dynamic embedding of effective harmonic normal mode vibrations in all-atomistic energy gap fluctuations: Case study of light harvesting 2 complex". *J. Chem. Phys. 160, 184104 (2024)*. <https://doi.org/10.1063/5.0206944>
- S. S. Kim, Y. M. Rhee. "Potential energy interpolation with target-customized weighting coordinates: application to excited-state dynamics of photoactive yellow protein chromophore in water". *Phys. Chem. Chem. Phys. 26, 9021–9036 (2024)*. <https://doi.org/10.1039/d3cp05643k>
- K. Kim, ..., G. Lee, ..., J. K. Rhee, Y. M. Rhee. "Variational quantum eigensolver for closed-shell molecules with non-bosonic corrections". *Phys. Chem. Chem. Phys. 26, 8390–8396 (2024)*. <https://doi.org/10.1039/d3cp05570a>

**2023**

- D. H. Kang, K. H. Cho, J. Kim, H. J. Eun, Y. M. Rhee, S. K. Kim. "Electron-Binding Dynamics of the Dipole-Bound State: Correlation Effect on the Autodetachment Dynamics". *J. Am. Chem. Soc. 145, 25824–25833 (2023)*. <https://doi.org/10.1021/jacs.3c10099>
- B. K. Min, D. Kim, D. Kim, D. Kim, D. Kim, Y. M. Rhee. "Effect of choosing coordinate systems on computationally predicting nonradiative transition rates of flexible thermally activated delayed fluorescence molecules". *Bull. Korean Chem. Soc. 44, 989–1003 (2023)*. <https://doi.org/10.1002/bkcs.12785>
- S. W. Park, D. Kim, Y. M. Rhee. "Overcoming the Limitation of Spin Statistics in Organic Light Emitting Diodes (OLEDs): Hot Exciton Mechanism and Its Characterization". *Int. J. Mol. Sci. 24, 12362 (2023)*. <https://doi.org/10.3390/ijms241512362>
- S. Jang, Y. M. Rhee. "Modified Fermi’s golden rule rate expressions". *J. Chem. Phys. 159, 014101 (2023)*. <https://doi.org/10.1063/5.0152804>
- L. Zhao, ..., J. K. Rhee, Y. M. Rhee, ..., J. Kim, S. Johri. "Orbital-optimized pair-correlated electron simulations on trapped-ion quantum computers". *npj Quantum Inf. 9, 60 (2023)*. <https://doi.org/10.1038/s41534-023-00730-8>
- I. Kim, ..., Y. M. Rhee, ..., H. Choi, ..., D. S. Kim. "Kohn–Sham time-dependent density functional theory with Tamm–Dancoff approximation on massively parallel GPUs". *npj Comput. Mater. 9, 81 (2023)*. <https://doi.org/10.1038/s41524-023-01041-4>
- T. Fransson, ..., I. E. Brumboiu, ..., Y. M. Rhee, P. Norman. "eChem: A Notebook Exploration of Quantum Chemistry". *J. Chem. Educ. 100, 1664–1671 (2023)*. <https://doi.org/10.1021/acs.jchemed.2c01103>
- Y. J. Go, M. Kalathingal, Y. M. Rhee. "Elucidating activation and deactivation dynamics of VEGFR-2 transmembrane domain with coarse-grained molecular dynamics simulations". *PLoS ONE 18, e0281781 (2023)*. <https://doi.org/10.1371/journal.pone.0281781>

**2022**

- J. W. Park, K. H. Cho, Y. M. Rhee. "Mechanism of Ir(ppy)3 Guest Exciton Formation with the Exciplex-Forming TCTA:TPBI Cohost within a Phosphorescent Organic Light-Emitting Diode Environment". *Int. J. Mol. Sci. 23, 5940 (2022)*. <https://doi.org/10.3390/ijms23115940>
- H. Lee, ..., B. K. Min, Y. M. Rhee, Y. K. Kim, T. Kim, J. Y. Lee. "Nearly 100% Exciton Utilization via Hybridized Inter- and Intramolecular Triplet Exciton Harvesting Channels in Blue Fluorescent Organic Light-Emitting Diodes". *Adv. Opt. Mater. 10, 2200256 (2022)*. <https://doi.org/10.1002/adom.202200256>
- H. W. Kim, Y. M. Rhee. "Two-dimensional electronic spectrum simulation of simple photosynthetic complex models with semi-classical Poisson bracket mapping equation". *Bull. Korean Chem. Soc. 43, 355–363 (2022)*. <https://doi.org/10.1002/bkcs.12469>

**2021**

- K. H. Cho, Y. M. Rhee. "Computational elucidations on the role of vibrations in energy transfer processes of photosynthetic complexes". *Phys. Chem. Chem. Phys. 23, 26623–26639 (2021)*. <https://doi.org/10.1039/d1cp04615b>
- C. Lee, S. Chung, H. Song, Y. M. Rhee, E. Lee, T. Joo. "Excited State Proton Transfer of Quinone Cyanine 9: Implications on the Origin of Super-Photoacidity". *ChemPhotoChem 5, 245–252 (2021)*. <https://doi.org/10.1002/cptc.202000254>

## 수상과 선정

People의 교수 이력에 게시된 수상이다. 연도는 누리집의 연도 표기이고 날짜는 게시되어 있지 않다.[^people]

- 2022 · Creative Teaching Award, KAIST
- 2022 · Kook Joe Shin Academic Excellence Award, Korean Chemical Society

## 연락과 위치

- 주소: (34141) 대전광역시 유성구 대학로 291, KAIST 화학과[^contact]
- 기관 전화: +82-42-350-2823[^contact]
- 팩스: +82-42-350-2810[^contact]
[^home]: Rhee Group 첫 화면. <https://singlet.kaist.ac.kr/> (2026-12-07 관측).
[^research]: Rhee Group Research. <https://singlet.kaist.ac.kr/research/> (2026-12-07 관측).
[^immm]: Rhee Group Research, Building the Surface. <https://singlet.kaist.ac.kr/research/> (2026-12-07 관측).
[^dynamics]: Rhee Group Research, Simulations: Quantum Effects in Chemical Systems. <https://singlet.kaist.ac.kr/research/> (2026-12-07 관측).
[^quantum]: Rhee Group Research, Developing Quantum Computing Tools. <https://singlet.kaist.ac.kr/research/> (2026-12-07 관측).
[^contact]: Rhee Group Contact. <https://singlet.kaist.ac.kr/contact/> (2026-12-07 관측).
[^people]: Rhee Group People. <https://singlet.kaist.ac.kr/people/> (2026-12-07 관측).
[^papers]: Rhee Group Publications. <https://singlet.kaist.ac.kr/publications/> (2026-12-07 관측).

[^p1]: S. S. Kim, Y. M. Rhee, Physical Chemistry Chemical Physics (2024). <https://doi.org/10.1039/d3cp05643k> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5002710135,publication_year:2021-2026> (2026-12-07 관측).
[^p2]: K. H. Cho, S. Jang, Y. M. Rhee, The Journal of Physical Chemistry Letters (2026). <https://doi.org/10.1021/acs.jpclett.6c00794> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5002710135,publication_year:2021-2026> (2026-12-07 관측).
[^p3]: S. Jang, B. K. Min, Y. M. Rhee, Journal of Chemical Theory and Computation (2025). <https://doi.org/10.1021/acs.jctc.4c00590> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5002710135,publication_year:2021-2026> (2026-12-07 관측).
[^p4]: H. Choi, S. W. Park, Y. M. Rhee, The Journal of Physical Chemistry A (2026). <https://doi.org/10.1021/acs.jpca.5c05378> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5002710135,publication_year:2021-2026> (2026-12-07 관측).
[^p5]: K. Kim 외, Y. M. Rhee, Physical Chemistry Chemical Physics (2024). <https://doi.org/10.1039/d3cp05570a> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5002710135,publication_year:2021-2026> (2026-12-07 관측).
[^p6]: L. Zhao 외, K. Kim, npj Quantum Information (2024). <https://doi.org/10.1038/s41534-024-00871-4> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5002710135,publication_year:2021-2026> (2026-12-07 관측).
