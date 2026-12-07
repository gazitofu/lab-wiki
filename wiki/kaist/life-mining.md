# 라이프 마이닝/디자인 연구실 (Life Mining & Design Lab)

**공학생물학대학원 · 이선재 조교수**

- 분야: 생명정보학, 시스템 생물학, 장내 미생물 자료 분석, 대사 모형 개발[^faculty][^research]
- 대분야: 기초생명·생물물리, 컴퓨팅·AI
- 태그: 바이오정보학·계산생물학[^faculty][^research], 과학·공학 AI[^faculty], 합성생물학·DNA 합성[^faculty], 미생물 군집·마이크로바이옴[^research]
- 홈페이지: <https://sites.google.com/view/kaist-life-mining-lab/home>
- 근거와 출처: [라이프 마이닝/디자인 연구실 근거 페이지](life-mining-sources.md)

> 사람의 몸과 그 안에 사는 미생물의 자료를 분석하고, 장내 미생물과 세포의 물질 변화를 설명하는 계산 모형을 개발한다.[^research][^faculty]

## 무엇을 연구하나

사람의 유전 정보와 몸에 사는 미생물의 유전 정보를 함께 읽어, 장내 마이크로바이옴(장에 사는 미생물 군집과 그 유전 정보 및 활동)을 조사한다. 관심사는 어떤 미생물이 함께 사는지와 이들이 몸속 물질 변화에 어떻게 관여하는지다. 연구실은 생명 현상을 여러 요소의 상호작용으로 설명하는 시스템 생물학의 관점에서 이 복잡한 관계를 계산할 수 있는 모형으로 나타낸다.[^research]

여러 사람에게서 얻은 자료를 비교하려면 측정값을 공통 기준에 맞추고, 미생물의 종류와 각 군집이 할 수 있는 일을 자료에서 찾아야 한다. 이선재 교수는 이전 소속에서 여러 표본을 기준으로 유전자 발현(유전자에 담긴 정보를 이용해 기능을 하는 리보핵산이나 단백질을 만드는 과정)의 측정값을 맞추는 정규화 방법을 공동 개발했다. 장내 미생물의 구성과 기능을 지역과 조사 집단별로 살펴볼 수 있는 공개 자료 지도도 만들었다.[^history-method][^atlas]

다른 연구 갈래는 대사(생물이 물질을 만들거나 분해하고 에너지를 얻고 쓰는 화학 반응 전체)의 계산 모형이다. 세포가 물질을 만들고 쓰는 개별 반응을 연결해 놓고, 생물 자료로 각 반응의 가능한 범위를 좁혀 반응이 얼마나 진행되는지 추정한다. 대표 논문은 조직과 시료(분석을 위해 채취한 물질의 일부)마다 조건을 달리 주는 방법을 만들고, 계산값을 측정값과 비교했다.[^faculty][^p1]

## 주요 연구 주제

### 장내 미생물 자료 분석

연구실은 유전 정보, 유전자 발현량, 대사 물질처럼 서로 다른 층위에서 분자 정보를 폭넓게 측정한 자료를 통합하는 멀티오믹스 분석법을 개발한다. 이렇게 미생물 군집에 어떤 구성원이 있는지와 그 군집이 어떤 기능을 할 수 있는지를 함께 살핀다.[^faculty][^research] Metacontam 사전 공개본은 미생물 유전 정보 자료에서 오염으로 생긴 신호를 가려내는 계산 방법을 제안했다.[^p2]

### 대사 반응의 계산 모형

연구실은 원하는 기능을 지닌 미생물 균주와 세포 대사 시스템을 설계하기 위해 인공지능 기반 세포 모형을 개발하는 것을 목표로 한다.[^faculty]

## 대표 논문

KAIST 재직 시기의 연구 가운데 대사 모형, 미생물 자료 분석법, 조직의 정량 측정을 보여 주는 논문을 골랐다. 사전 공개본은 발표처에 표시했다. '쉽게 말하면' 칸은 각 논문의 초록만을 근거로 썼다.

| # | 연도 | 논문 · 학술지 | 쉽게 말하면 | 주요 저자 |
|---|---|---|---|---|
| 1 | 2026 | [M-SCAN: Multi-Scale Constrained Analysis of Metabolic Networks for Genome-Scale Flux Inference in Pan-Cancer Cohorts](https://doi.org/10.1093/gigascience/giag104) · GigaScience | 세포의 대사 반응이 진행되는 양을 시료별로 계산하는 방법을 개발했다. 여러 조직에 공통인 반응 목록을 바탕으로, 유전자 발현량과 반응을 돕는 단백질의 작동 속도에 관한 추정값, 조직에서 쓸 수 있는 영양분을 반영해 시료별 계산 조건을 정했다. 계산한 값과 실제 측정값이 얼마나 함께 변하는지 평가했다. 이 방법을 적용해 조직별 대사 특성을 찾고 암 조직과 정상 조직을 구분했다.[^p1] | 1저자 Songwon Lim, 마지막 저자 이선재 |
| 2 | 2026 | [Metacontam: A Negative Control-Free Decontamination Method for Metagenomic Analysis](https://doi.org/10.64898/2026.04.26.720876) · bioRxiv 사전 공개본 | 시료에 섞인 외부 DNA는 분석 자료에 오염 신호를 남길 수 있다. 자료에서 종이 함께 나타나는 양상과 유전 정보의 유사성을 이용해 별도의 대조 시료 없이 오염 신호가 나타난 종을 가려내는 방법을 제안했다.[^p2] | 1저자 Junwoo Jo, 마지막 저자 이선재 |
| 3 | 2026 | [Nuclear Enlargement as a Histological Hallmark of Skeletal Muscle Aging, Revealed by Deep Learning-Driven Analysis and Validated in Inflammatory Myopathies](https://doi.org/10.1111/acel.70577) · Aging Cell | 골격근 조직 영상에서 세포핵(세포의 유전 정보가 주로 담긴 구조)의 크기와 밀도를 인공지능으로 재고, 사람이 검토한 결과와 대조했다. 나이가 많을수록 세포핵의 지름이 커지는 관계를 관찰했다. 별도로 살핀 소아 염증성 근육 질환의 조직 영상에서도 노화한 근육과 비슷한 세포핵 크기 증가가 나타났다.[^p3] | 1저자 Tam Dao, 중간 저자 이선재 |

## 교수와 전문 분야

이선재 조교수는 KAIST 바이오및뇌공학과에서 박사학위를 받았다. 연구실은 스웨덴과 영국에서 시스템 생물학과 마이크로바이옴 연구를 수행했다고 소개한다. 광주과학기술원 생명과학부를 거쳐 KAIST 공학생물학대학원으로 연구실을 옮겼다. 2026년 2월 KAIST가 이선재 교수 연구실의 채용 공고를 게시했다.[^kaist-hiring] 사람과 장내 미생물의 자료를 계산으로 해석하고 세포 대사 모형으로 연결하는 분야를 연구한다.[^faculty][^people][^news][^home][^seminar]

## 응용 분야

장내 미생물군의 구성과 기능이 건강 상태에 따라 어떻게 달라지는지 살피고, 서로 다른 조직에서 세포가 물질을 사용하는 방식을 비교한다. 연구실은 이런 분석과 모형을 생물 시스템 설계에 사용하는 것을 목표로 한다.[^faculty][^atlas][^p1]

## 구성원

연구실 People에 게시된 이름, 과정, 시작 연도와 연구 주제를 적었다. 시작은 게시된 학위 과정의 시작 연도이며, 석박사통합과정 1명은 2027년 시작으로 표시했다. 대표 논문 참여 칸은 같은 이름의 저자를 같은 사람으로 보아 표시했다.[^people]

| 이름 | 과정 | 시작 | 연구 주제 | 이메일 | 대표 논문 참여 |
|---|---|---|---|---|---|
| Kirtipal Nikhil | 박사후연구원 |  | multi-omics · microbiome dynamics |  |  |
| Vikas Singh | 박사후연구원 |  | analyzing gene expression data using machine learning and fuzzy learning · genome-scale modeling to understand the genotype-phenotype relationship |  | 2 |
| Shin Young Park | 박사후연구원 |  | how the gut microbiome shapes human health |  | 1 |
| Jaewoo Baek | 박사후연구원 |  | AI for microbiome analysis · multi-omics data integration · gut–brain axis · machine learning-based biomarker discovery · metagenomics · metabolomics · microbiome therapeutics | jwbaek9506@kaist.ac.kr |  |
| Youngchang Seo | 박사과정 | 2023 | Microbiome genome-scale metabolic modeling · Microbiome and type 2 diabetes |  |  |
| Junwoo Jo | 박사과정 | 2023 | Microbiome · Bioinformatics tool development |  | 1, 2 |
| Songwon Lim | 박사과정 | 2023 | Pan-cancer analysis · Cancer biology · Host-microbiome interaction with genome-scale metabolic modeling |  | 1 |
| Nayeon Park | 석박사통합과정 | 2022 | Systems biology · AI-driven drug & target discovery · Multi-omics integration · Metabolic diseases and genome-scale metabolic modeling |  | 1 |
| Suyeon Lee | 석박사통합과정 | 2023 | Microbiome and Alzheimer disease | suyeonlee@kaist.ac.kr | 2 |
| Changpyo Hong | 박사과정 | 2026 | Microbiome and Inflammatory bowel disease (IBD) · Microbiome genome-scale metabolic modeling · Microbiome network analysis | changpyohong2026@kaist.ac.kr |  |
| Tae lyun Ko | 박사과정 | 2026 | Genome-scale metabolic modeling of host–microbiome interactions |  |  |
| Younghun Koh | 석박사통합과정 | 2027년 시작 예정(누리집 표기) | Systems Biology |  |  |
| Eunji Park | 박사과정 (part-time) |  |  |  |  |
| Ingyu Song | 방문 학생 (M.S. - Ph.D., GIST) |  | Metabolism, Brain-Gut-Microbiome axis, Drosophila | rsm971025@gm.gist.ac.kr |  |

## 졸업생 진로

연구실 Alumni에 게시된 졸업생·인턴·방문 연구원과 진로를 적었다.[^alumni]

| 이름 | 학위·과정 (연도) | 랩이 적은 진로 |
|---|---|---|
| Seohyun Hong | Intern | KAIST |
| Dohyun Kim | Intern | Yonsei university |
| Woojin Kim | Intern | GIST |
| Hanje Kim | Intern | GIST |
| Song-don Lee | Intern | GIST |
| Byeong-uk Lee | Intern | KEFRONBIO |
| Jiyeon Lyu | Intern | GIST |
| Hyunsoo Seo | Intern | UC Davis, USA |
| Minseo Park | M.S. | Korea Research Institute of Bioscience and Biotechnology (KRIBB) |
| Hyeongjoon Ahn | M.S. | GIST |
| Jihun Jeung | M.S. | University of Washington, USA |
| Minjun  Kim | M.S. | company |
| Byeongsop Song |  | company |
| Tam dao |  | GIST |
| Kyeongseo  Yi |  | GIST |
| Jinwoo Choi |  | company |
| Haizhang Cai |  | King's College London |
| Byeongchang Sim |  | Samsung medical Center |
| Baeki Kang |  | Sungkyunkwan  University |
| Jaehong Kim |  | KAIST |
| Jihyun  Kim |  | POSTECH |
| Seunghee Jung |  | company |
| Channy  Park |  | GIST |
| Gyuho Jang |  | GIST |
| Jaetaek  Hwang |  | GIST |
| Suheyon Park |  | GIST |
| Ji Beom Lee |  | GIST |
| Gichang Kim | Visiting researcher | NIAS |
| Soyoung Lee | Visiting researcher | Pulmuone Institute of Technology |

## 최근 5년 논문 목록

연구실 Publications의 연도 구역과 저자·제목·발표처 표기를 따랐다. 이 목록에는 KAIST 부임 전 광주과학기술원 소속으로 발표한 논문도 들어 있다. 2026년에 발표된 논문 중에는 광주과학기술원 소속으로 적힌 논문과 KAIST 소속으로 적힌 논문이 함께 있다.[^papers][^bibliography] 누리집에서 게재 승인으로 표시한 Gut 논문의 온라인 출판일은 2026-11-30이다.[^gut-publication]

**2026**

- Donghyeok Seol et al., "Tumor-resident Helicobacter pylori contributes to immunotherapy resistance in gastric cancer", Gut · 온라인 출판 2026-11-30 <https://doi.org/10.1136/gutjnl-2025-337753>
- Tam Dao et al., "Nuclear Enlargement as a Histological Hallmark of Skeletal Muscle Aging, Revealed by Deep Learning-Driven Analysis and Validated in Inflammatroy Myopathies", Aging Cell <https://doi.org/10.1111/acel.70577>

**2025**

- Sizhe Chen et al., "Identification of antimicrobial peptides from ancient gut microbiomes", Nature Communications <https://doi.org/10.1038/s41467-026-68495-0>
- Won-Chang Soh et al., "Cdc42 defect reveals insights into microvilli organization and function in T cell immunity", PNAS <https://doi.org/10.1073/pnas.2505291122>
- Seong-jin Kim et al., "A sexually transmitted sugar orchestrates reproductive responses to nutritional stress", Nature Communications <https://doi.org/10.1038/s41467-024-52807-3>

**2024**

- Sunjae Lee et al., “Transient colonising microbes promote gut dysbiosis and disease pathology”, NPJ Biofilms and Microbiomes <https://doi.org/10.1038/s41522-024-00561-1>
- Sunjae Lee et al., "Global compositional and functional state of the human gut microbiome in health and disease", Genome Research <https://doi.org/10.1101/gr.278637.123>
- Seunghyun Wang et al.,  "Predicting herb-disease associations using network-based measures in human protein interactome",  BMC Complementary Medicine and Therapies  (Supplement) <https://doi.org/10.1186/s12906-024-04503-4>
- Vikas Singh et al., "Normalization of RNA-Seq Data using Adaptive Trimmed Mean with Multi-reference", Briefings in Bioinformatics <https://doi.org/10.1093/bib/bbae241>

**2023**

- Jeong-Su Park et al., "Trogocytic molting of T cell microvilli upregulates T cell receptor surface expression and promotes clonal expansion", Nature Communications <https://doi.org/10.1038/s41467-023-38707-y>

**2022**

- Namjeong Choi, Ha Na Jang, Jagyeong Oh, Jiyeon Ha, Hyungbin Park, Xuexiu Zheng, Sunjae Lee#, Haihong Shen#, "SRSF6 regulates alternative splicing of apoptotic Fas gene by targeting a novel RNA sequence", Cancers <https://doi.org/10.3390/cancers14081990>
- So-Young Yoon, Eunhong Jang, Naho Ko, Minseok Kim, Su Yoon Kim, Yeojin Moon, Jeong-Seok Nam, Sunjae Lee, Youngsoo Jun, "A Genome-Wide Screen Reveals That Endocytic Genes Are Important for Pma1p Asymmetry during Cell Division in Saccharomyces cerevisiae",  International Journal of Molecular Sciences (IJMS) <https://doi.org/10.3390/ijms23042364>

**2021**

- Jinmyung Jung, Yongdeuk Hwang, Hongryul Ahn, Sunjae Lee# and Sunyong Yoo#, "Precise Characterization of Genetic Interactions in Cancer via Molecular Network Refining Processes", International Journal of Molecular Sciences (IJMS) <https://doi.org/10.3390/ijms222011114>

## 수상과 선정

연구실 소식과 갤러리에 게시된 수상·선정이다. 광주과학기술원 소속 시기의 기록이 포함돼 있다. 일자가 표시된 상은 해당 날짜를 적고, 연도만 게시된 선정은 연도로 표시했다.[^news][^gallery]

- 2025-11-20 · 백재우, 이수연, 안형준이 SKT DEVOCEAN AI Fellowship 7기 최우수연구상을 받았다.
- 2023 · Youngchang Seo와 Junwoo Jo가 GIST Presidential Fellowship에 선정됐다.

## 연락과 위치

- 교수 이메일: leesunjae@kaist.ac.kr[^people]
- 교수 전화: 042-350-4414[^faculty]
- 주소: 34141 대전광역시 유성구 대학로 291 한국과학기술원(KAIST)[^home]
[^home]: 라이프 마이닝/디자인 연구실 Home. <https://sites.google.com/view/kaist-life-mining-lab/home> (관측 2026-12-04).
[^faculty]: KAIST 공학생물학대학원 이선재 전임교수 소개. <https://eb.kaist.ac.kr/bbs/board.php?bo_table=sub2_1_a&wr_id=28> (관측 2026-12-04).
[^research]: 라이프 마이닝/디자인 연구실 Research. <https://sites.google.com/view/kaist-life-mining-lab/home/research> (관측 2026-12-04).
[^people]: 라이프 마이닝/디자인 연구실 People. <https://sites.google.com/view/kaist-life-mining-lab/home/people> (관측 2026-12-04).
[^alumni]: 라이프 마이닝/디자인 연구실 Alumni. <https://sites.google.com/view/kaist-life-mining-lab/home/alumni> (관측 2026-12-04).
[^papers]: 라이프 마이닝/디자인 연구실 Publications. <https://sites.google.com/view/kaist-life-mining-lab/home/publications> (관측 2026-12-04).
[^news]: 라이프 마이닝/디자인 연구실 News. <https://sites.google.com/view/kaist-life-mining-lab/home/news> (관측 2026-12-04).
[^gallery]: 라이프 마이닝/디자인 연구실 Gallery. <https://sites.google.com/view/kaist-life-mining-lab/home/gallery> (관측 2026-12-04).
[^seminar]: KAIST 공학생물학대학원 2026-06-15 세미나 안내. <https://eb.kaist.ac.kr/bbs/board.php?bo_table=eng7_3&wr_id=15> (관측 2026-12-05).
[^bibliography]: 이선재의 2021–2026년 논문 등록 서지와 저자 소속. <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5081247408,publication_year:2021-2026> (관측 2026-12-04).
[^history-method]: V. Singh 외, S. Lee, Briefings in Bioinformatics (2024). <https://doi.org/10.1093/bib/bbae241> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5081247408,publication_year:2021-2026> (관측 2026-12-04).
[^atlas]: S. Lee 외, S. Shoaie, Genome Research (2024). <https://doi.org/10.1101/gr.278637.123> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5081247408,publication_year:2021-2026> (관측 2026-12-04).
[^kaist-hiring]: KAIST 이선재 교수 연구실 채용 공고(공고 시작 2026-02-25). <https://kaist.ac.kr/kr/html/footer/0814.html?GotoPage=20&mode=V&no=4d07af53f960867854c68f0e26bd33e2> (관측 2026-12-05).
[^gut-publication]: D. Seol 외, Y.-S. Suh, Gut (온라인 2026-11-30). <https://api.crossref.org/works/10.1136/gutjnl-2025-337753> (Crossref 등록 서지, 관측 2026-12-05).
[^p1]: S. Lim 외, S. Lee, GigaScience (2026). <https://doi.org/10.1093/gigascience/giag104> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5081247408,publication_year:2021-2026> (관측 2026-12-04).
[^p2]: J. Jo 외, S. Lee, bioRxiv 사전 공개본 (온라인 2026-04-29). <https://doi.org/10.64898/2026.04.26.720876> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5081247408,publication_year:2021-2026> (관측 2026-12-04).
[^p3]: T. Dao 외, D. Ryu, Aging Cell 25(6), e70577 (온라인 2026-06-15). <https://doi.org/10.1111/acel.70577> 초록 기준(Crossref 등록 초록). 초록 원문 <https://api.crossref.org/works/10.1111/acel.70577> (관측 2026-12-05).
