# 악기 음향 및 트랜스듀서 연구실 (MATINE Lab)

**KAIST 문화기술대학원 · 이진우 조교수**

- 영문명: Musical Acoustics and Transducer Instrument Engineering Laboratory[^home][^labs]
- 분야: 악기 음향, 물리 기반 소리 계산, 음향 측정과 소리 합성, 악기·음향 장치 설계[^faculty][^research]
- 대분야: 기계·로봇·제조, 컴퓨팅·AI
- 태그: 음향·오디오 AI[^research], 전산역학·수치 해석[^research], 문화유산·예술 기술[^research]
- 홈페이지: <https://matine-kaist.github.io>
- 근거와 출처: [악기 음향 및 트랜스듀서 연구실 근거 페이지](matine-sources.md)

> 악기와 음향 장치가 내는 소리를 계산하고, 그 소리에서 물체의 성질을 알아낸다. 이 방법을 새 악기와 오디오 장치 설계, 역사 악기 보존에 연결한다.[^research][^about]

## 무엇을 연구하나

악기가 어떤 소리를 내는지는 물체의 모양과 재료에 달려 있다. MATINE Lab은 악기나 오디오 장치에서 소리가 만들어지는 과정을 계산해 소리를 합성하고, 측정한 소리의 파형을 분석해 물체의 성질을 거꾸로 추정하는 방법을 개발한다.[^home][^research]

첫 갈래는 물리 기반 시뮬레이션(물리 법칙을 담은 모형으로 현상을 계산하는 방법)이다. 물체의 진동(평형 위치 주변의 반복적인 움직임)이 어떻게 일어나고 소리로 퍼지는지 수치 계산으로 풀어, 악기 소리를 재현할 방법을 연구한다.[^research] 연구실은 악기와 오디오 장치의 소리를 다루기 위해 신호 처리와 소리 합성 방법을 연구한다.[^home][^research]

둘째 갈래는 새로운 악기와 트랜스듀서(한 형태의 에너지나 신호를 다른 형태로 바꾸는 장치)의 설계다. 연구 대상에는 전기 신호를 소리로 바꾸는 스피커와 소리를 전기 신호로 바꾸는 마이크가 포함된다. 연구실은 계산 결과를 실제 장치의 설계에 연결하기 위해 기계 구조, 전자 장치, 재료를 함께 다룬다.[^research]

셋째 갈래는 소리로부터 물체의 모양이나 물성을 알아내는 일이다. 소리로 관찰할 수 있는 결과에서 그 결과를 낸 원인을 찾는 역문제다. 연구실은 악기를 손상시키지 않고 측정한 소리에서 물체의 특성을 추정하는 방법을 연구하며, 이를 보존 가치가 높은 악기의 디지털 보존에 활용하는 것을 목표로 한다.[^research]

## 주요 연구 주제

### 1. 물리 모형으로 소리 만들기

2026년 9월 클라인 병 데모는 이진우 교수의 부임 전 MIT 소속 연구를 소개한다.[^klein][^dafx-klein] 경계를 이어 붙이는 방향이 뒤집히는 곡면에서 소리가 어떻게 울리는지 다룬다.[^dafx-klein] 연구팀은 곡면에서 나타날 수 있는 진동 패턴을 모형으로 표현하고, 이 모형으로 클라인 병과 뫼비우스 띠 등의 잔향을 합성하는 디지털 음향 효과를 시연했다.[^klein]

말소리 연구에서는 성도(성대에서 입과 코로 이어지며 목소리의 울림을 바꾸는 통로)를 관의 모형으로 놓고 소리가 통과하는 과정을 계산했다. 모형의 입력을 조금 바꿨을 때 출력이 얼마나 변하는지 계산할 수 있게 해, 말소리를 듣고 그 소리를 낸 성도의 모양을 추정하는 데 같은 모형을 사용했다.[^p1]

### 2. 악기와 음향 장치 설계

연구실은 음악을 연주하고 만드는 도구를 설계한다. 기계 장치와 전자 장치, 재료의 선택을 함께 다루며, 모형에서 얻은 소리를 실제로 구현할 수 있도록 장치를 설계하는 방법을 연구한다.[^research][^about]

교수의 KAIST 부임 전인 2024년 데모는 전기를 가하면 변형되는 탄성막(힘을 받으면 변형되고 힘이 사라지면 원래 모양으로 돌아가려는 막)을 스피커로 쓰는 연구다. 전기 입력에 따라 막이 얼마나 변형되는지 계산하는 모형을 만들고, 실제 막과 소리를 측정해 모형을 활용한 방법이 소리의 왜곡을 줄이는 것을 확인했다.[^dea]

### 3. 악기를 손상하지 않고 재고 복원하기

연구실은 물체가 내는 소리를 재고, 그 소리에서 원래 물체의 물리적 특성을 알아내는 방법을 연구한다. 악기에서 형상과 재료를 추정하기 어려울 때도 악기를 손상하지 않고 특성을 알아내고 디지털로 보존하는 것이 목표다.[^research]

교수의 KAIST 부임 전인 2026년 3월 데모는 매사추세츠공과대학교와 보스턴 미술관의 역사 악기 공동연구를 소개한다. 엑스선 컴퓨터 단층촬영(여러 방향으로 엑스선을 통과시켜 얻은 자료로 내부 단면을 계산하는 방법)으로 악기의 내부 모양을 기록하고, 악기가 내는 소리와 진동을 재어 컴퓨터 모형이 측정 결과를 재현하는지 살폈다. 연구진은 악기의 디지털 기록과 연주할 수 있는 복제품 제작을 함께 다뤘다.[^historic]

## 대표 논문

KAIST 부임 뒤 공개되었고 이진우 교수가 KAIST 소속을 함께 기재한 논문 가운데, 소리의 물리 모형과 성도 모양 추정을 보여 주는 한 편이다. ‘쉽게 말하면’ 칸은 사전 공개본의 초록만을 근거로 썼다.[^p1][^vocal-affiliation]

| 번호 | 연도 | 논문·발표처 | 쉽게 말하면 | 주요 저자 |
|---|---|---|---|---|
| 1 | 2026 | [Reconstructing the Vocal Tract with Differentiable Acoustic Simulation](https://doi.org/10.48550/arXiv.2609.36737) · Advances in Neural Information Processing Systems (채택), arXiv 사전 공개본[^p1] | 성도를 통과하는 소리를 계산해 음성을 합성하는 모형을 만들었다. 성도의 모양을 바꿀 때 소리가 어떻게 달라지는지 계산해, 주어진 말소리를 내는 성도의 모양을 찾았다. 자음을 합성할 수 있도록 불규칙한 공기 흐름을 모형에 포함했다.[^p1] | 1저자 Eric Ming Chen · 공동저자 이진우 · 마지막 저자 Vincent Sitzmann[^p1] |

## 교수와 전문 분야

이진우 조교수는 포항공과대학교에서 기계공학 학사를, 서울대학교에서 지능정보융합학 박사를 받았다. 매사추세츠공과대학교 전자연구소에서 박사후연구원으로 근무한 뒤 2026년 8월 KAIST 문화기술대학원에 부임했다. 전문 분야는 악기 음향, 물리 기반 소리 계산, 소리 합성, 음향 변환 장치 설계다.[^prof][^pi]

부임 전 연구에서는 현의 장력과 뻣뻣함, 현에 힘을 가하는 방식을 바꿔 현악기 소리를 계산했다. 또 기준값이 없는 녹음 자료에서도 음향 반향 제거 성능을 평가하는 방법과, 한 갈래로 된 말소리 신호 및 음원의 위치와 방향으로 양쪽 귀에 들리는 소리를 합성하는 방법을 연구했다.[^string][^echo][^binaural]

## 응용 분야

연주자와 악기 제작자가 새 악기와 연주 도구를 설계하는 데 물리 모형을 활용한다. 제작한 장치의 소리를 시험하거나, 박물관의 역사 악기를 디지털로 보존하고 연주 가능한 형태로 되살리는 데도 응용한다.[^about][^research] 연구실은 매사추세츠공과대학교, 스탠퍼드대학교, 오번대학교, 밀라노공과대학교, 메타 리얼리티 랩스 및 보스턴 미술관을 현재 또는 과거 공동연구 기관으로 소개한다.[^collab]

## 구성원

팀 안내에 게시된 책임교수 외 구성원이다. 대표 논문의 저자 목록에 같은 이름이 있을 때 참여 번호를 표시한다.[^team]

| 이름 | 과정 | 대표 논문 참여 |
|---|---|---|
| Kihong Kim | 석사과정 |  |
| Rahul Peter | 방문 학생 |  |
| Sujin Hyun | 연구 인턴 |  |

## 최근 논문 목록 (2021–2026)

연구실 논문 목록의 2021–2026년 구간 14편이다. 2022–2024년 7편은 이진우 교수가 2026년 8월 KAIST에 부임하기 전에 발표한 논문이다.[^pubs][^prof] 2026년 9월 DAFx26 논문집에 실린 3편은 부임 전 MIT 소속 연구다.[^dafx-klein][^dafx-alamode][^dafx-plate] 2026년 항목의 발표처는 연구실 표기를 따르며, 학회 채택을 밝힌 성도 연구는 사전 공개본을 표시했다.[^pubs][^p1]

**2026**

- Eric Ming Chen, Jin Woo Lee, Vincent Sitzmann. "Reconstructing the Vocal Tract with Differentiable Acoustic Simulation". *Advances in Neural Information Processing Systems* (채택). [arXiv 사전 공개본](https://arxiv.org/abs/2609.36737)[^p1]
- Jin Woo Lee, Mark Rau. "Modal Structure of Plate Boundaries and Klein Bottle Reverberation". *The 29th International Conference on Digital Audio Effects (DAFx26)*.
- Jin Woo Lee, Jatin Chowdhury, Facundo Franchino, Soohyun Kim, Mark Rau. "ALAMODE: Automated Learning of Acoustical Modal Parameters via Differential Evolution". *DAFx26 (Parameter Estimation Challenge, Task A)*.
- Facundo Franchino, Jatin Chowdhury, Jin Woo Lee, Soohyun Kim, Mark Rau. "Multi-View Subband Autoregressive Pole Harvesting for Modal Plate Identification". *DAFx26 (Parameter Estimation Challenge, Task B)*.
- Jin Woo Lee, Benjamin Sabatini, Jared Katz, Nate Steele, Mark Rau. "Numerical Study of Air-jet Instrument Sounds using Hydrodynamic-Acoustic Splitting". *Proceedings of Meetings on Acoustics* (연구실 기재).
- Anthony Wang, Irene Dong, Jared Katz, Jin Woo Lee, Benjamin Sabatini, Mark Rau. "Finite-Difference Time-Domain Modeling of a Historical Ocarina". *Proceedings of Meetings on Acoustics* (연구실 기재).
- Mark Rau, Jared Katz, Jin Woo Lee, Benjamin Sabatini, Nate Steele. "Studies of Historic Musical Instruments Using X-ray Computed Tomography and Acoustic Measurements". *Proceedings of Meetings on Acoustics* (연구실 기재).

**2024**

- Jin Woo Lee, Jaehyun Park, Min Jun Choi, Kyogu Lee. "Differentiable Modal Synthesis for Physical Modeling of Planar String Sound and Motion Simulation". *Advances in Neural Information Processing Systems 37 : 1058–1081*. DOI <https://doi.org/10.52202/079017-0032>
- Jin Woo Lee, Gwang Seok An, Jeong-Yun Sun, Kyogu Lee. "Inverse Nonlinearity Compensation of Dielectric Elastomers for Acoustic Actuation". *IEEE Access 12 : 164792–164802*. DOI <https://doi.org/10.1109/ACCESS.2024.3490554>
- Jin Woo Lee, Min Jun Choi, Kyogu Lee. "String Sound Synthesizer on GPU-accelerated Finite Difference Scheme". *ICASSP 2024-2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP) : 1491–1495*. DOI <https://doi.org/10.1109/ICASSP48485.2024.10448242>

**2023**

- Jin Woo Lee, Hyeong-Seok Choi, Kyogu Lee. "AECSQI: Referenceless Acoustic Echo Cancellation Measures Using Speech Quality and Intelligibility Improvement". *2023 IEEE Workshop on Applications of Signal Processing to Audio and Acoustics (WASPAA)*. DOI <https://doi.org/10.1109/WASPAA58266.2023.10248123>
- Jin Woo Lee, Sungho Lee, Kyogu Lee. "Global HRTF interpolation via learned affine transformation of hyper-conditioned features". *ICASSP 2023-2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)*. DOI <https://doi.org/10.1109/ICASSP49357.2023.10096144>
- Jin Woo Lee, Kyogu Lee. "Neural fourier shift for binaural speech rendering". *ICASSP 2023-2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)*. DOI <https://doi.org/10.1109/ICASSP49357.2023.10095685>

**2022**

- Jin Woo Lee, Eungbeom Kim, Junghyun Koo, Kyogu Lee. "Representation Selective Self-distillation and wav2vec 2.0 Feature Exploration for Spoof-aware Speaker Verification". *Interspeech 2022 : 2898–2902*. DOI <https://doi.org/10.21437/Interspeech.2022-11460>

## 소식

연구실 소식에 게시된 개설 안내다.[^news][^launch]

- 2026-08-10 · KAIST 문화기술대학원에 2026년 가을 MATINE Lab을 개설한다고 알렸다.[^launch]

## 연락과 위치

- 주소: (34141) 대전광역시 유성구 대학로 291, KAIST 문화기술대학원 N25동 3232호[^contact][^prof]
- 기관 전화: 042-350-2922[^prof]
- 교수 누리집: <https://jin-woo-lee.github.io>[^contact]
[^home]: MATINE Lab 첫 화면 <https://matine-kaist.github.io> (2026-11-26 관측).
[^faculty]: KAIST 문화기술대학원 교수 목록 <https://ct.kaist.ac.kr/boards/lists/faculty_board> (2026-11-26 관측).
[^prof]: KAIST 문화기술대학원 이진우 조교수 소개 <https://ct.kaist.ac.kr/boards/view/faculty_board/4332> (2026-11-26 관측).
[^labs]: KAIST 문화기술대학원 연구실 목록 <https://ct.kaist.ac.kr/boards/lists/lab_board> (2026-11-26 관측).
[^about]: MATINE Lab About <https://matine-kaist.github.io/about/> (2026-12-03 관측).
[^research]: MATINE Lab Research <https://matine-kaist.github.io/research/> (2026-12-03 관측).
[^pubs]: MATINE Lab Publications <https://matine-kaist.github.io/research/publications/> (2026-12-03 관측).
[^collab]: MATINE Lab Collaborations <https://matine-kaist.github.io/research/collaborations/> (2026-12-03 관측).
[^team]: MATINE Lab Team <https://matine-kaist.github.io/members/> (2026-12-03 관측).
[^news]: MATINE Lab News <https://matine-kaist.github.io/news/> (2026-12-03 관측).
[^contact]: MATINE Lab Contact <https://matine-kaist.github.io/contact/> (2026-12-03 관측).
[^launch]: MATINE Lab, Starting KAIST MATINE Laboratory! <https://matine-kaist.github.io/news/kaist-matine-lab/> (2026-12-03 관측).
[^klein]: MATINE Lab, Klein Bottle Reverberation <https://matine-kaist.github.io/demo/2026-dafx/> (2026-12-03 관측).
[^dafx-klein]: J. W. Lee, M. Rau, DAFx26 논문집, Modal Structure of Plate Boundaries and Klein Bottle Reverberation (2026년 9월 1–4일), 이진우 소속 MIT Research Laboratory of Electronics <https://dafx.de/paper-archive/2026/papers/DAFx26_paper_11.pdf> (2026-12-03 관측).
[^dafx-alamode]: J. W. Lee, J. Chowdhury, F. Franchino, S. Kim, M. Rau, DAFx26 논문집, ALAMODE (2026년 9월 1–4일), 이진우 소속 MIT Music Technology <https://dafx.de/paper-archive/2026/papers/DAFx26_challenge_79.pdf> (2026-12-03 관측).
[^dafx-plate]: F. Franchino, J. Chowdhury, J. W. Lee, S. Kim, M. Rau, DAFx26 논문집, Multi-View Subband Autoregressive Pole Harvesting for Modal Plate Identification (2026년 9월 1–4일), 이진우 소속 MIT Music Technology <https://dafx.de/paper-archive/2026/papers/DAFx26_challenge_88.pdf> (2026-12-03 관측).
[^historic]: MATINE Lab, Measuring, Modelling, and Re-creating Historic Instruments <https://matine-kaist.github.io/demo/2025-mfa/> (2026-12-03 관측).
[^dea]: MATINE Lab, Hyperelastic Acoustic Actuator <https://matine-kaist.github.io/demo/2024-dea/> (2026-12-03 관측).
[^pi]: MATINE Lab, Jin Woo Lee <https://matine-kaist.github.io/members/jin-woo-lee/> (2026-12-03 관측).
[^vocal-affiliation]: Reconstructing the Vocal Tract with Differentiable Acoustic Simulation, arXiv 사전 공개본의 저자 소속 <https://arxiv.org/html/2609.36737> (2026-12-03 관측).
[^string]: J. W. Lee, M. J. Choi, K. Lee, IEEE International Conference on Acoustics Speech and Signal Processing (2024). <https://doi.org/10.1109/ICASSP48485.2024.10448242> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100406454,publication_year:2021-2026> (2026-12-03 관측).
[^echo]: J. W. Lee, H.-S. Choi, K. Lee, IEEE Workshop on Applications of Signal Processing to Audio and Acoustics (WASPAA) (2023). <https://doi.org/10.1109/WASPAA58266.2023.10248123> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100406454,publication_year:2021-2026> (2026-12-03 관측).
[^binaural]: J. W. Lee, K. Lee, IEEE International Conference on Acoustics Speech and Signal Processing (2023). <https://doi.org/10.1109/ICASSP49357.2023.10095685> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5100406454,publication_year:2021-2026> (2026-12-03 관측).
[^p1]: E. M. Chen, J. W. Lee, V. Sitzmann, arXiv 사전 공개본 (온라인 2026-09-29). <https://doi.org/10.48550/arXiv.2609.36737> 초록 기준(arXiv 판). 초록 원문 <https://arxiv.org/abs/2609.36737> (2026-12-03 관측).
