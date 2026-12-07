# 재활인공지능연구실 (Assistive AI Lab)

**KAIST 데이터사이언스대학원·AI대학 AX학과(겸임) · 가현욱 교수**

- 분야: 재활보조공학, 정보 접근성, 인간–컴퓨터 상호작용, 인공지능의 공정성, 재활 로봇[^home][^interaction][^fairness][^robotics]
- 대분야: 컴퓨팅·AI, 기계·로봇·제조
- 태그: 재활·보조·접근성 기술[^assist], 인간–컴퓨터 상호작용[^interaction], 햅틱[^haptic], 책임 있는 AI·공정성[^fairness], 착용형 로봇·외골격[^robotics]
- 홈페이지: <https://aailab.kaist.ac.kr/ko>
- 근거와 출처: [재활인공지능연구실 근거 페이지](aailab-sources.md)

> 사람마다 다른 감각과 움직임, 의사소통 방식에 맞춰 디지털 정보를 읽고 표현하고 이용할 수 있도록 인공지능 기반 보조 기기와 시스템을 연구한다.[^home][^assist][^access]

## 무엇을 연구하나

가현욱 교수가 이끄는 연구실은 재활보조공학(장애 등으로 일상 활동에 제약이 있는 사람을 돕는 기기와 방법을 설계·평가하는 분야)과 인공지능(Artificial Intelligence, AI)을 연결한다. 이동, 일상 활동, 개인별 지원에 필요한 보조 시스템을 개발하고, 사용자와 협력해 접근성(사람의 능력과 사용 환경이 달라도 정보와 기능을 이용할 수 있는 성질)을 고려한 기술을 설계한다.[^home][^assist]

인간–컴퓨터 상호작용(Human–Computer Interaction, 사람이 컴퓨터를 이용할 때 정보를 주고받는 방식과 그 경험을 설계·평가하는 분야) 연구에서는 사용자의 요구에 맞춘 입력과 출력 방식을 개발하고 평가한다.[^interaction]
시선이나 말로 기기를 조작하는 방법과 햅틱 피드백(촉각 자극으로 사용자에게 정보를 전달하는 방식)을 연구한다.[^haptic]
정보 접근성 연구에서는 콘텐츠의 표현을 자동으로 조정하거나 글을 음성으로 바꿔 사용할 수 있게 하는 방법을 살핀다.[^access]

소수 집단이 만든 자료를 살피고, 자료를 공정하게 모으는 방법과 학습 자료 및 인공지능 모델의 편향(자료나 판단이 특정 사례나 집단에 지속해서 치우치는 성질)을 줄이는 기법을 연구한다.[^fairness]
또 돌봄 제공자가 자료를 바탕으로 지원하고 떨어진 곳에서도 도움을 줄 수 있도록 인공지능을 사용하는 방법을 살핀다.[^services]
재활 로봇 연구에서는 물리 치료를 보조하는 로봇 시스템과 착용형 외골격(몸 바깥에 착용해 몸을 지지하거나 움직임을 돕는 기계 구조)을 개발한다.[^robotics]

연구실이 공개한 장애인 페르소나 탐색기는 저서에 실린 페르소나(사용자 집단의 특성과 요구를 대표하도록 구성한 가상의 인물)를 장애 영역, 국가, 보조 기기 등의 조건으로 찾아볼 수 있게 한다. 디지털 제품과 정책을 설계할 때 서로 다른 사용 상황을 검토할 수 있도록 만든 참고 자료다.[^personas]

## 주요 연구 주제

### 대체 의사소통과 촉각 정보

보완대체의사소통(Augmentative and Alternative Communication, AAC)은 의사 표현이나 이해를 돕기 위해 말이나 글을 보완하거나 대신하는 방법이다. GenAAC는 생성형 인공지능(학습한 자료의 특성을 바탕으로 글·그림·소리 등 새 콘텐츠를 만드는 인공지능)으로 상황에 맞는 그림 기호를 만든다. 이미 만든 기호는 다시 사용할 수 있고, 사용자는 필요할 때 다른 그림 생성을 요청할 수 있다.[^p1] RainbowTact는 색을 만져 읽을 수 있도록 촉각 그래픽(그림의 정보를 촉감으로 전달하는 표현)으로 바꾼다. 색이 있는 부분과 무채색 부분을 구별하고 색의 종류와 채도(같은 밝기의 회색을 기준으로 한 색의 강도), 밝기를 서로 다른 무늬로 표현한다.[^p2]

### 영상 정보의 접근성

NarrAD는 영화 대본의 줄거리와 인물·장소 정보를 바탕으로 화면해설(영상의 주요 시각 정보를 말로 전달하는 설명)을 만들고, 등장인물의 대사와 겹치지 않게 배치한다.[^p3] 동영상 학습 연구에서는 경계선 지적 기능을 가진 이용자가 영상의 진행 속도와 정보량, 생략된 설명 때문에 어떤 어려움을 겪는지 살폈다. 그 결과를 영상 내용과 재생 화면의 설계에 어떻게 반영할지 논의했다.[^p4]

### 일상 안내와 음성 처리

실내 안내 연구는 이용자가 안내 기기를 찾아 조작하는 부담을 줄이기 위해 시스템이 먼저 안내를 제공하는 구조를 제안한다. 행동 양상으로 사용자를 알아보고, 음성 질문에 답하며, 화면을 투사하는 기능을 한 시스템에 넣었다.[^p5] 일상 발화 연구에서 제안한 Lingometer는 기기 안에서 목표 화자의 발화를 가려내고 단어 수를 추정한다. 음성을 기기에서 바로 처리하고 집계값만 저장하도록 설계했다.[^p6]

## 대표 논문

연구실이 소개하는 논문에서 대체 의사소통과 촉각 정보, 영상 접근성, 일상 안내와 음성 처리를 보여 주는 여섯 편을 골랐다.[^pubs] ‘쉽게 말하면’ 칸은 각 논문의 초록을 근거로 썼다.

| 번호 | 연도 | 논문 | 발표처 | 쉽게 말하면 | 주요 저자 |
|---|---|---|---|---|---|
| 1 | 2026 | [GenAAC: Generative AI-Based Dynamic AAC Symbol System for Overcoming Limitations of Static Databases](https://doi.org/10.1007/978-3-032-31285-3_61) | Lecture Notes in Computer Science | 미리 정의한 그림 목록의 제약을 줄이기 위해 필요한 기호를 그때그때 생성하는 시스템을 제안했다. 한 번 만든 기호를 다시 써서 일관성을 유지하며 사용자가 다른 그림을 요청할 수 있게 했다. 한국 표준 기호와 비교한 평가에서 그림의 복잡도가 낮았고, 전문가가 평가한 의사소통 적합성이 높았다.[^p1] | 1저자 가현욱 |
| 2 | 2024 | [RainbowTact: An Automatic Tactile Graphics Translation Technique that Brings the Full Spectrum of Color to the Visually Impaired](https://doi.org/10.1007/978-3-031-62846-7_33) | Springer LNCS/ICCHP 2024 | 색의 종류와 채도, 밝기를 물결과 점의 무늬로 바꿔 색을 손으로 구별하도록 했다. 예비 연구에서 과제 수행 효율이 높아졌고 참가자들이 이 방식을 선호했다. 처음 배우기 쉬운지에 관한 평점은 상대적으로 낮았다.[^p2] | 1저자 가현욱 |
| 3 | 2025 | [NarrAD: Automatic Generation of Audio Descriptions for Movies with Rich Narrative Context](https://doi.org/10.1109/wacv61041.2025.00050) | IEEE/WACV 2025 | 영화 대본에서 인물과 사건의 맥락을 얻고 설명을 넣을 수 있는 구간마다 전달할 시각 정보를 골라, 대사와 겹치지 않는 화면해설을 만드는 방법을 제안했다. 영상 자료로 평가한 결과, 영상 설명 평가 지표와 대형 언어 모델(많은 글을 학습해 언어를 이해하거나 생성하는 인공지능 모델) 기반 평가 지표 모두에서 기존 방법을 앞섰다.[^p3] | 1저자 Jaehyeong Park, 4번째 저자 가현욱 |
| 4 | 2026 | [I Can’t Keep Up: Accessibility Barriers in Video-Based Learning for Individuals with Borderline Intellectual Functioning](https://doi.org/10.1145/3772318.3790458) | Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems | 동영상 학습에서 내용이 빠르게 지나가거나 설명이 생략될 때 이용자가 겪는 어려움을 분석했다. 반복해서 보는 방법을 썼지만 기본적인 어려움은 남았고, 연구진은 영상 내용과 화면 조작 기능의 설계에 반영할 점을 논의했다.[^p4] | 1저자 Hyehyun Chu, 6번째 저자 가현욱 |
| 5 | 2026 | 능동적 정보 제공 패러다임 기반 실내 안내 시스템 (An Indoor Guidance System Based on Active Information Delivery Paradigm) | 학술대회 | 이용자가 안내 매체를 찾아 정보를 해석하는 부담을 줄이기 위해 시스템이 사용자에게 먼저 정보를 제공하는 방식을 제안했다. 사용자 인식, 음성 질의응답과 화면 투사를 합친 안내 시스템을 구현하고, 사용 상황을 바탕으로 한 인터뷰에서 실효성과 수용성을 살폈다.[^p5] | 1저자 유소현, 마지막 저자 가현욱 |
| 6 | 2026 | [Lingometer: On-Device Personal Speech Word Counting System](https://doi.org/10.1109/icassp55912.2026.11462907) | IEEE International Conference on Acoustics, Speech, and Signal Processing | 음성에서 목표 화자의 발화만 골라내고 그 사람이 말한 단어의 수를 같은 기기에서 추정한다. 음성 기록 대신 단어 수를 저장한다. 실제 대화 자료에서 기존 단어 수 추정 시스템보다 정확하고 모델 규모가 작았다.[^p6] | 1저자 Yuhwan Kim, 마지막 저자 가현욱 |

## 교수와 전문 분야

가현욱(Hyun W. Ka) 교수의 전문 분야는 지능형 재활보조공학, 다양한 사용 요구에 맞춘 인터페이스, 정보 접근성, 재활 로봇, 돌봄·지원에 쓰는 인공지능, 소수자 자료의 공정한 활용이다. 연구실 소개는 가 교수가 시각장애 당사자 경험과 재활과학·소프트웨어 개발 경험을 재활보조공학 연구에 연결한다고 설명한다. KAIST에 오기 전에는 미국 피츠버그대학교 재활과학기술학과와 인간공학연구소에서 컴퓨터 비전(영상에서 대상이나 장면에 대한 정보를 알아내는 기술)으로 보조 로봇 팔을 제어하는 방법을 연구했다.[^profile] KAIST는 2020년 11월 16일 기사에서 가 교수를 융합인재학부 교수로 소개했다.[^kaist2020]

연구실의 최근 기술로 문장의 구조와 맥락을 바탕으로 한글을 점자로 바꾸는 K-Braille을 소개한다. 교수 소개에 따르면 이 연구의 점자 변환 결과는 1만 7천여 문장을 사용한 검증에서 정확도 100%를 기록했고, 번역 기술은 무상 공개됐다. 가 교수는 인공지능을 활용한 재활보조공학 석·박사 교육연구 프로그램도 이끈다.[^profile]

## 응용 분야

일상 의사소통을 위한 그림 기호, 시각 정보에 접근하기 위한 점자·촉각 그래픽·화면해설, 실내 안내와 동영상 학습에 응용한다.[^access][^profile][^p1][^p2][^p3][^p4][^p5] 이동과 일상 활동을 돕는 보조 기기, 돌봄 제공자의 업무와 원격 지원, 물리 치료에 쓰는 재활 로봇도 연구 대상이다.[^assist][^services][^robotics]

## 최근 논문 목록 (2021–2026)

연구실 논문·저서 페이지에서 2021–2026년 연도 구역에 게시한 학술대회·학술지 논문 15편이다. 제목·저자·발표처는 연구실 표기다.[^pubs] 같은 논문의 등록 서지에서 확인한 DOI를 덧붙였다.[^works]

**2026**

- Hyun W. Ka & WooHyeon Jung. "GenAAC: Generative AI-Based Dynamic AAC Symbol System for Overcoming Limitations of Static Databases". <https://doi.org/10.1007/978-3-032-31285-3_61>
- Yuhwan Kim, Junghun Lee, Baek-Young Kim, Hyun W. Ka. "Lingometer: On-Device Personal Speech Word Counting System". *IEEE International Conference on Acoustics, Speech, and Signal Processing*. <https://doi.org/10.1109/icassp55912.2026.11462907>
- Hyehyun Chu, Seungju Kim, Chen Zhou, Yu-Kai Hung, Saelyne Yang, Hyun W. Ka, Juho Kim. "I Can’t Keep Up: Accessibility Barriers in Video-Based Learning for Individuals with Borderline Intellectual Functioning". *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*. <https://doi.org/10.1145/3772318.3790458>
- Yong-Joo Shin, Changyoon Lee, Eunsu Kim, Junho Myung, Kiwoong Park, Ji-Hyun Ha, Minje Choi, Bomi Kim, Hyun W. Ka, J. Woo, Alice Oh, H. Mcjeon. "ML-IAM v1.0: Emulating Integrated Assessment Models With Machine Learning". (학술대회로 연구실 기재)
- 유소현， 이재현， 양지웅， 가현욱. "능동적 정보 제공 패러다임 기반 실내 안내 시스템". (학술대회로 연구실 기재)

**2025**

- J Park, J Ye, S Lee, HW Ka, D Han. "NarrAD: Automatic Generation of Audio Descriptions for Movies with Rich Narrative Context". *IEEE/WACV 2025*. <https://doi.org/10.1109/wacv61041.2025.00050>

**2024**

- J Kim, I Chung, HW Ka. "Design of an Automatic Adaptive Video Caption Generation Technology for Users in Need of Linguistic Accommodation". *KIBME 2024*.
- HW Ka, R Kim. "RainbowTact: An Automatic Tactile Graphics Translation Technique that Brings the Full Spectrum of Color to the Visually Impaired". *Springer LNCS/ICCHP 2024*. <https://doi.org/10.1007/978-3-031-62846-7_33>

**2023**

- J Choi, HW Ka. "Empirical Evaluation of Metaverse Accessibility for People Who Use Alternative Input/Output Methods". *AAATE 2023*. <https://doi.org/10.3233/shti230646>
- J Choi, JS Kim, HW Ka. "Analysis of the Accessibility of Metaverse Platforms from the Perspective of Screen Reader Users". *Journal of Digital Contents Society (JDCS), 24(3), 473-488*. <https://doi.org/10.9728/dcs.2023.24.3.473>
- SS Kim, SE Kim, JH Ha, HW Ka. "Tantan: AI-Empowered Web-Based Automatic Agricultural Carbon Footprint Accounting Platform". *kOSECC 2023*.

**2022**

- YR Han, CM Lee, JH Eun, JW Jung, HW Ka. "Design of Deep Breathing Exercise Facilitation Technology as a Digital Cognitive Behavioral Therapeutic Intervention for Children with Attention Deficit Hyperactivity Disorder". *RESKO 2022*.
- J Lee, G Seo, HW Ka. "ATCam: Deep Neural Network-based Computer Vision Model of Detecting and Intervening Special Needs of Disabled People to Substantially Improve the Accessibility and Usability of Public Facilities". *KCC 2022*.
- JI Park, YJ Kim, HJ Lee, JW Park, HW Ka. "Social Alarm: Personal Social Network-Empowered Shared Alarm Clock Method to Effectively Overcome Sleep Inertia". *DCS 2022*.

**2021**

- HW Ka. "Add-on Units to Improve Power Wheelchair Driving Accessibility and Safety for People with Vision and Mobility Issues". *RESKO 2021*.

## 저서

연구실 논문·저서 페이지의 저서는 다섯 종이다. 출판사는 DLUX Press이며 저자는 Hyun W. Ka로 표기되어 있다.[^pubs]

- 2026년 · 장애인 페르소나: 포용적 디지털 디자인을 위한 근거 기반 안내서
- 2026년 · Minority-Generated Data in a Big Data Society: Imbalance, Fairness, and Trust in Machine Learning with and for Disabled People and Patients
- 2026년 · Disability Personas: A Compendium (Evidence-Based Personas for Inclusive Design and Policy, Global Edition)
- 2026년 · Assistive AI: From Traditional Assistive Technology to Intelligent Inclusive Systems (2nd Edition)
- 2025년 · Assistive AI: From Traditional Assistive Technology to Intelligent Inclusive Systems

## 연락과 위치

- 교수 업무 이메일 `hyun.ka@kaist.ac.kr`[^profile]
- 기관 전화 042-350-7061[^ax][^gsds]
- 연구실 (34141) 대전광역시 유성구 대학로 291, KAIST 행정분관(N2) 302호[^home][^ax]
[^home]: 재활인공지능연구실 첫 화면, <https://aailab.kaist.ac.kr/ko> (2026-12-07).
[^assist]: 재활인공지능연구실 연구 소개, 지능형 재활보조공학, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^interaction]: 재활인공지능연구실 연구 소개, 대안적 사용자 경험과 인터페이스 설계, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^haptic]: 재활인공지능연구실 연구 소개, 대안적 사용자 경험과 인터페이스 설계의 햅틱 피드백, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^access]: 재활인공지능연구실 연구 소개, 정보 접근성, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^fairness]: 재활인공지능연구실 연구 소개, 빅데이터 사회에서의 소수자 생성 데이터, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^services]: 재활인공지능연구실 연구 소개, 인공지능 기반 휴먼 서비스, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^robotics]: 재활인공지능연구실 연구 소개, 재활 로보틱스, <https://aailab.kaist.ac.kr/ko/research> (2026-12-07).
[^personas]: 재활인공지능연구실 장애인 페르소나 탐색기, <https://aailab.kaist.ac.kr/ko/personas> (2026-12-07).
[^profile]: 재활인공지능연구실 지도교수 소개, <https://aailab.kaist.ac.kr/ko/people> (2026-12-07).
[^pubs]: 재활인공지능연구실 논문·저서, <https://aailab.kaist.ac.kr/ko/publications> (2026-12-07).
[^works]: OpenAlex 등록 서지, 가현욱 교수 저자의 2021–2026년 저작 목록, <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5030310681,publication_year:2021-2026> (2026-12-07).
[^ax]: KAIST AI대학 AX학과 교수진, <https://aicollege.kaist.ac.kr/ax/faculty> (2026-12-07).
[^gsds]: KAIST 데이터사이언스대학원 교수진, <https://gsds.kaist.ac.kr/people> (2026-12-07).
[^kaist2020]: KAIST 홍보실, 가현욱·장영재 교수의 인공지능 교육과정 공동 개발 기사, 2020-11-16, <https://kaist.ac.kr/news/html/news/?GotoPage=1&mng_no=10932&mode=V&skey=keyword&sval=%EC%9E%A5%EC%98%81%EC%9E%AC> (2026-12-07).
[^p1]: H. W. Ka, W. Jung, Lecture notes in computer science (2026). <https://doi.org/10.1007/978-3-032-31285-3_61> 초록 기준(연구실 논문·저서 목록 게시 초록). 초록 원문 <https://aailab.kaist.ac.kr/ko/publications> (2026-12-07).
[^p2]: H. W. Ka, R. Kim, Springer LNCS/ICCHP 2024 (2024). <https://doi.org/10.1007/978-3-031-62846-7_33> 초록 기준(연구실 논문·저서 목록 게시 초록). 초록 원문 <https://aailab.kaist.ac.kr/ko/publications> (2026-12-07).
[^p3]: J. Park 외, D. Han, IEEE Winter Conference on Applications of Computer Vision (2025). <https://doi.org/10.1109/wacv61041.2025.00050> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5030310681,publication_year:2021-2026> (2026-12-07).
[^p4]: H. Chu 외, J. Kim, CHI Conference on Human Factors in Computing Systems (2026). <https://doi.org/10.1145/3772318.3790458> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5030310681,publication_year:2021-2026> (2026-12-07).
[^p5]: 유소현, 이재현, 양지웅, 가현욱, 학술대회 (2026). <https://aailab.kaist.ac.kr/ko/publications> 초록 기준(연구실 논문·저서 목록 게시 초록). 초록 원문 <https://aailab.kaist.ac.kr/ko/publications> (2026-12-07).
[^p6]: Y. Kim, J. Lee, B. Kim, H. W. Ka, IEEE International Conference on Acoustics Speech and Signal Processing (2026). <https://doi.org/10.1109/icassp55912.2026.11462907> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5030310681,publication_year:2021-2026> (2026-12-07).
