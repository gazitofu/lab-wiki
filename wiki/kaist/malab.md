# 초고주파 및 안테나 연구실 (Microwave and Antenna Laboratory, MALAB)

**KAIST 전기및전자공학부 · 박성욱 교수(KAIST ICT 석좌교수)**

- 교수 영문 이름: Seong-Ook Park[^pi]
- 분야: 초고주파 및 안테나, 무선 채널 측정, 위성 영상 레이다, 드론 탐지와 분류[^about][^projects]
- 대분야: 전기전자·반도체·광학, 컴퓨팅·AI
- 태그: 무선·이동통신[^wireless], 위성 원격탐사[^sar], 과학·공학 AI[^radar-ai]
- 홈페이지: <http://ma.kaist.ac.kr>
- 근거와 출처: [MALAB 근거 페이지](malab-sources.md)

> 전파를 원하는 방향으로 보내고 받는 안테나를 만들고, 전파로 통신하거나 멀리 있는 대상을 관측하는 장치와 분석 방법을 연구한다.[^about]

## 무엇을 연구하나

박성욱 교수가 이끄는 연구실은 마이크로파(파장이 밀리미터에서 미터 안팎에 걸치는 전파)와 안테나(전기 신호를 전파로 내보내거나 들어온 전파를 전기 신호로 바꾸는 장치)를 연구한다.[^dept][^about] 주파수는 파동이 단위 시간에 진동하는 횟수다. 나노미터는 미터의 십억분의 일이다. 연구실은 새 안테나 설계에 활용하기 위해 나노소재(구성 요소나 내부 구조에 나노미터 단위의 특징이 있는 소재)와 인공 표면 구조가 일으키는 전자기 현상을 이론과 수치 해석으로 살핀다.[^about]

5세대와 6세대 이동통신에 쓸 안테나와 무선 채널 측정 장치를 연구한다. 무선 채널은 송신기에서 수신기까지 신호가 전파되는 경로와 그 경로에서 신호에 일어나는 변화를 뜻한다. 연구실은 밀리미터파(한 파동이 반복되는 간격인 파장이 밀리미터 단위인 전파) 대역에서 이 변화를 측정하고, 측정값이 기준에 맞게 나오도록 보정하는 방법을 개발한다. 저궤도(지구에 가까운 궤도) 통신 위성과 지상의 통신망을 연결할 지상 장치도 개발한다.[^about][^wireless]

레이다(전파를 보내고 돌아오는 전파로 대상의 위치나 움직임 등을 알아내는 장치)에서는 드론 탐지와 영상 제작을 다룬다. 위성 원격탐사(위성에 실은 센서로 대상에 직접 닿지 않고 관측하는 기술)를 위해 여러 위치에서 받은 반사파의 위상(파동의 한 주기 안에서의 위치)을 맞춰 결합해 넓은 안테나로 관측한 효과를 내고 관측 대상의 영상을 만드는 합성개구레이다(Synthetic Aperture Radar, SAR)와 영상 처리 방법을 연구한다.[^about][^sar][^p6] 반사파는 파동이 경계에 닿아 들어온 쪽으로 되돌아가는 파동이다.

드론 탐지에서는 주변 환경에서 돌아온 전파가 섞인 상태에서 드론을 찾는 레이다를 개발한다.[^about][^projects][^p7] 연구실은 딥러닝을 이용한 레이다 대상 분류 방법을 개발한다.[^radar-ai] 드론 기종과 조류 종을 식별할 수 있는 레이다도 과제로 연구한다.[^projects] 딥러닝은 여러 층의 신경망을 통해 자료의 표현을 단계적으로 학습하는 분야다. 신경망은 서로 연결된 계산 단위가 자료에서 입력과 출력의 관계를 학습하는 모형이다.

## 주요 연구 주제

- **안테나와 전파 제어**. 빔(특정 방향으로 모아 보내거나 받는 전파)의 방향을 바꾸는 안테나를 연구한다. 액정(흐르면서 구성 분자의 방향 배열에 질서가 있는 물질 상태)으로 여러 빔을 제어하거나, 메타표면(파장보다 작은 인공 구조를 배열해 파동의 성질을 조절하는 표면)을 조합해 빔 방향과 이득을 조절한다. 이득은 두 안테나에 같은 입력 전력을 공급했을 때, 특정 방향에서 잰 안테나의 전파 세기를 같은 방향과 거리에서 잰 기준 안테나의 전파 세기로 나눈 값이다.[^about][^p1][^p2]
- **이동통신 채널과 위성통신 수신**. 이동통신 장치 설계에 필요한 전파의 도달 시간과 주파수 변화의 분포를 재는 방법을 개발한다. 수신기가 여러 방향의 신호를 받도록 아날로그 회로 단계와 디지털 계산 단계에서 빔을 조절하는 방식을 시험한다.[^about][^p3][^p4]
- **위성 영상 레이다와 영상 복원**. 레이다가 같은 영역을 집중 관측해 얻은 자료에서 영상을 만드는 방법을 개발한다. 위성에서 지표나 바다 표면까지의 거리를 재는 고도계 자료로 해양 영상을 만드는 계산법도 연구했다.[^sar][^p5][^p6]
- **드론과 조류를 구분하는 레이다**. 움직이는 대상에 반사된 전파의 주파수가 달라지는 현상을 이용해, 레이다에 잡힌 드론과 조류를 구분하는 방법을 개발한다.[^about][^projects][^p7]

## 대표 논문

KAIST 재직 시기의 논문 중 안테나 설계, 통신 측정과 위성 수신, 영상 레이다, 드론·조류 분류를 보여주는 일곱 편을 골랐다. ‘쉽게 말하면’은 각 논문의 초록을 근거로 썼다.

| 번호 | 연도 | 논문 · 발표처 | 쉽게 말하면 | 주요 저자 |
|---|---|---|---|---|
| 1 | 2025 | [Reconfigurable Multibeam Holographic Antenna Based on Liquid-Crystal Technology for Ka-Band LEO Satellite Application](https://doi.org/10.1109/access.2025.3538044) · IEEE Access | 낮은 고도로 지구를 도는 통신 위성을 겨냥해, 액정을 넣은 안테나로 여러 방향에 빔을 보내는 설계를 제안했다. 안테나 표면의 작은 구성 단위마다 전기적으로 동작을 바꿔 빔의 방향을 각각 조절하고, 빔 사이의 이득 차이도 보정할 수 있음을 보였다.[^p1] | 1저자 Youngin Yoo, 마지막 저자 박성욱 |
| 2 | 2022 | [Compact electromagnetic lens antennas using cascaded metasurfaces for gain enhancement and beam steering applications](https://doi.org/10.1002/mmce.23327) · International Journal of RF and Microwave Computer-Aided Engineering | 메타표면 두 장을 조합한 전자기 렌즈 안테나의 두 설계를 제안했다. 송신 안테나 앞의 렌즈로 이득을 높이고, 메타표면을 옆으로 움직여 빔 방향을 조절할 수 있는지 시제품을 만들어 시험했다.[^p2] | 1저자 Rao Shahid Aziz, 공저자 박성욱 |
| 3 | 2024 | [A Novel Channel Sounding Method Based on Pulsed LFM Signal for mm-Wave Application: Instrumentation, Measurement, and Analysis](https://doi.org/10.1109/tim.2024.3522635) · IEEE Transactions on Instrumentation and Measurement | 주파수가 시간에 따라 일정한 속도로 바뀌는 짧은 전파 신호로 무선 채널을 재는 방법을 제안했다. 전파가 여러 경로로 퍼지는 환경을 시험 공간에서 모사하고, 도달 시간과 주파수 변화가 어느 범위에 흩어지는지 측정했다.[^p3] | 1저자 Kyung-Bin Bae, 마지막 저자 박성욱 |
| 4 | 2023 | [Hybrid Multibeamforming Receiver With High-Precision Beam Steering for Low Earth Orbit Satellite Communication](https://doi.org/10.1109/tap.2023.3277195) · IEEE Transactions on Antennas and Propagation | 저궤도 위성통신용으로 아날로그와 디지털 방식의 빔 제어를 함께 쓰거나 골라 쓸 수 있는 수신기를 설계하고 시험했다. 시험에서는 아날로그 방식으로 빔 방향을 정밀하게 바꾸고, 디지털 방식으로 방향을 빠르게 전환할 수 있었다.[^p4] | 1저자 Ye‐Eun Chi, 마지막 저자 박성욱 |
| 5 | 2026 | [A Tailored Frequency Scaling Algorithm for De-ramped Staring Spotlight Synthetic Aperture Radar Data Processing](https://doi.org/10.26866/jees.2026.4.r.377) · Journal of Electromagnetic Engineering and Science | 한 지역에 전파를 집중해 관측한 레이다 자료를 영상으로 만드는 알고리즘(문제를 해결하기 위한 계산 절차)을 제안했다. 서로 다른 신호 성분이 자료에서 구분되지 않고 겹치는 왜곡을 피하기 위한 조건을 제시했다. 모의실험과 실제 레이다 자료로 검증했고, 영상 생성만이 목적일 때 관측 진행 방향의 별도 후처리가 필요하지 않음을 보였다.[^p5] | 1저자 Young-Geun Kang, 마지막 저자 박성욱 |
| 6 | 2022 | [Ocean Image Formation Algorithm Using Altimeter Data for Next Generation Satellite SAR](https://doi.org/10.26866/jees.2022.2.r.64) · Journal of Electromagnetic Engineering and Science | 위성 고도계가 연달아 보낸 짧은 전파 신호의 기록으로 해양 영상을 만드는 계산법을 제안했다. 점으로 나타낸 관측 대상을 놓고 모의실험을 해 영상 생성 방법을 평가했다.[^p6] | 1저자 Young-Geun Kang, 마지막 저자 박성욱 |
| 7 | 2025 | [Enhanced UAV Detection and Classification With Birds Using NLFM Pulse-Doppler Radar](https://doi.org/10.1109/access.2025.3572507) · IEEE Access | 주파수를 일정하지 않은 속도로 바꾸는 전파 신호를 써서 주변 환경에서 온 신호에 섞인 드론의 반사를 탐지했다. 레이다가 받은 신호의 주파수 변화 양상을 신경망에 넣어 드론과 조류를 분류하고, 제안한 방식의 탐지 성능을 비교 평가했다.[^p7] | 1저자 Ju-Hong Park, 마지막 저자 박성욱 |

## 교수와 전문 분야

박성욱 교수는 KAIST에서 전기공학 석사, Arizona State University에서 전기공학 박사 학위를 받았다. 연구실 이력은 2008년 9월부터 KAIST 전기공학 분야 정교수로, 2016년 2월부터 2018년 1월까지 KAIST Satellite Research Center 소장으로 일했다고 적는다. 전기및전자공학부 전임교수 명단은 교수의 직위를 KAIST ICT 석좌교수로, 주요 연구 분야를 Microwave and Antenna Research로 적는다.[^pi][^dept]

대표 연구는 안테나가 전파를 내보내는 방향과 세기를 제어하는 설계, 밀리미터파가 어떻게 퍼지는지 재는 방법, 영상 레이다 자료를 그림으로 바꾸는 계산에 걸쳐 있다. 안테나에서 보내고 받은 전파를 통신 수신기와 영상 처리에서 어떻게 다룰지 함께 연구한다.[^p1][^p2][^p3][^p4][^p5][^p6]

## 응용 분야

연구실은 저궤도 위성통신을 항공기와 해상 선박 등에서 이용할 수 있도록 단말과 지상 연결 기술을 연구한다.[^wireless] 소형 위성 여러 대를 이용한 지표 영상 관측을 개발하고, 그 영상으로 자연재해를 예측하고 감시하는 것을 목표로 삼았다.[^sar] 드론 탐지 연구는 드론 기종과 조류의 구분을 목표로 한다.[^projects]

## 구성원

2026년 12월 7일 연구실의 박사과정 15명과 석사과정 7명이다. ‘대표 논문 참여’는 위 표의 번호이며, 같은 이름의 저자를 같은 사람으로 보아 표시했다.[^phd][^ms]

| 이름 | 과정 | 이메일 | 대표 논문 참여 |
|---|---|---|---|
| Ji-Sang Yoon (윤지상) | 박사과정 | jisangyoon@kaist.ac.kr |  |
| Yoo-Ho Jang (장유호) | 박사과정 | yoohjang@kaist.ac.kr | 7 |
| Fathul Mu'in (파술) | 박사과정 | fathul.muin@kaist.ac.kr |  |
| Jin-Woo Park (박진우) | 박사과정 | jinwoopark@kaist.ac.kr |  |
| Joon-Yong Park (박준용) | 박사과정 | jy_park@kaist.ac.kr |  |
| Young-In Yoo (유영인) | 박사과정 | dbduddls@kaist.ac.kr |  |
| Eunsung Kim (김은성) | 박사과정 (Lab manager) | kess0912@kaist.ac.kr |  |
| Ju-Hong Park (박주홍) | 박사과정 | pjh21610@kaist.ac.kr | 7 |
| Chan-Gyu Lee (이찬규) | 박사과정 | chglee@kaist.ac.kr |  |
| Jinuk Lee (이진욱) | 박사과정 | dbgodrk17@kaist.ac.kr |  |
| Inhwan Jeong (정인환) | 박사과정 | ihjeong1@kaist.ac.kr |  |
| Sanghoon Kang (강상훈) | 박사과정 | wpchel@kaist.ac.kr |  |
| Musadiq Hussain (무사디크 후세인) | 박사과정 | musadiq.hussain@kaist.ac.kr |  |
| JaeYoung Sim (심재용) | 박사과정 | jaeysim@kaist.ac.kr |  |
| Yoonseok Oh (오윤석) | 박사과정 | samdori5@kaist.ac.kr |  |
| Hyunwoo Park (박현우) | 석사과정 | favoritedrink@kaist.ac.kr |  |
| Moonsoo Kim (김문수) | 석사과정 | moonsoo@kaist.ac.kr |  |
| Zhengje Zhou (주정걸) | 석사과정 | zachary_zhou@kaist.ac.kr |  |
| Konrad Jasiak (콘라드 야샥) | 석사과정 | kjasiak@kaist.ac.kr |  |
| Fahad Haqique (파하드 하키쿠) | 석사과정 | fhaqique@kaist.ac.kr |  |
| Seonggyun Kim (김성균) | 석사과정 | seonggyun@kaist.ac.kr |  |
| Yangwon Kim (김양원) | 석사과정 | yangwon.kim@kaist.ac.kr |  |

## 졸업생 진로

연구실 Alumni의 석사, 박사, 박사후연구원, 연구원 구획을 옮겼다. 학위·과정 열의 연도는 게시 이름 옆에 붙은 연도다. 진로는 연구실이 게시한 표기다.[^alumni] 연구원 구획의 연구 주제로는 여러 공간 규모를 함께 다루는 수치 해석과 유한차분 시간영역법이 있다.[^alumni]

| 이름 | 학위·과정 (연도) | 랩이 적은 진로 |
|---|---|---|
| 박경빈 | 석사 (2000) |  |
| 정영배 | 석사 (2001) | Professor at Hanbat Univ. |
| 채찬병 | 석사 (2001) | Professor at Yonsei Univ. |
| 이종필 | 석사 (2002) | Samsung Electronics |
| 임대식 | 석사 (2003) | Samsung Electronics |
| 김진우 | 석사 (2004) | Samsung Electronics |
| 박정민 | 석사 (2004) | Samsung Electronics |
| 조영일 | 석사 (2004) | LS Cable Ltd. |
| 심동욱 | 석사 (2004) | ETRI |
| 권영배 | 석사 (2004) | LG Electronics |
| 이치헌 | 석사 (2005) | ADD |
| 황정만 | 석사 (2005) | LG Electronics |
| 황순호 | 석사 (2005) | Samsung Electronics |
| 장길두 | 석사 (2005) | 광주 도시철도공사 |
| 조영준 | 석사 (2006) | Samsung Electronics |
| 김기학 | 석사 (2006) | ETRI |
| 오세근 | 석사 (2007) | Hanhwa |
| 윤형식 | 석사 (2008) | KORPA |
| 채성호 | 석사 (2008) |  |
| 최민구 | 석사 (2009) | EO Technics |
| 정용우 | 석사 (2010) | Samsung Electronics |
| 이진영 | 석사 (2010) |  |
| 이순규 | 석사 (2011) | University of Wisconsin Ph. D Candidate |
| 이상익 | 석사 (2011) | Military officer |
| 이시화 | 석사 (2011) | KAIST OSE Ph.D Candidate |
| Aditya Aprabaswara | 석사 | KAUST |
| 최일도 | 석사 | KAIST ITC |
| 김영국 | 석사 | KI (KAIST Institute) |
| 노윤석 | 석사 | KAIST ITC |
| 김기범 | 석사 | KAIST Ph.D candidate |
| 서준석 | 석사 | KAIST Ph.D Candidate |
| 김도훈 | 석사 | Samsung Electronics |
| 정찬용 | 석사 | KAIST Ph.D Candidate |
| 권준호 | 석사 | PSU Ph.D Candidate |
| 최재현 | 석사 | Republic of Korea Air Force |
| Usman Iqbal | 석사 |  |
| 양동하 | 석사 | PSU Ph.D Candidate |
| Hamed Radpour | 석사 | Austrian Institute of Technology |
| 맹지열 | 석사 | Samsung Electronics |
| 문정익 | 박사 (2004) | ETRI |
| 성낙선 | 박사 (2006) | ETRI |
| 최동혁 | 박사 (2006) | Samsung Electronics |
| 이영환 | 박사 (2007) | ETRI |
| 신용선 | 박사 | Samsung Electronics |
| 최정환 | 박사 | Samsung Electronics |
| 정영배 | 박사 | Professor at Hanbat Univ. |
| Rashid Ahmad | 박사 |  |
| 김병찬 | 박사 | ETRI |
| 류한철 | 박사 | ETRI |
| 형창희 | 박사 | ETRI |
| 김병남 | 박사 | ACE Antenna |
| 임윤택 | 박사 | KAERI |
| 엄상진 | 박사 | Samsung Electronics |
| 이지훈 | 박사 | Samsung Electronics |
| Tuan Dao Manh | 박사 | Samsung Electronics |
| Viet Anh Nguyen | 박사 |  |
| 황정환 | 박사 | ETRI |
| 박병용 | 박사 | LG Electronics |
| 신동헌 | 박사 | Hyundai Mobis |
| 정명훈 | 박사 | Samsung Electronics |
| 김병관 | 박사 | Professor at Chungnam Univ. |
| 박성진 | 박사 | Samsung Electronics |
| 김태완 | 박사 | ADD |
| Rao Shahid Aziz | 박사 |  |
| 정대환 | 박사 | Samsung Electronics |
| Muhammad Tayyab | 박사 |  |
| 박준형 | 박사 | KRISS |
| 강현성 | 박사 | ADD |
| 김철기 | 박사 | Professor at Soongsil Univ. |
| 김동찬 | 박사 | Samsung Electronics |
| Laxmikant Minz | 박사 |  |
| 배경빈 | 박사 |  |
| 지예은 | 박사 | Samsung Electronics |
| 박준성 | 박사 | Samsung Electronics |
| 강영근 | 박사 | Professor at Korea Aerospace Univ. |
| 박승운 | 박사 |  |
| 박진기 | 박사 | Samsung Electronics |
| 채명호 | 박사 | ADD |
| 김한솔 | 박사 | Samsung Electronics |
| Tommi Hariyadi | 박사 |  |
| Huang Jing | 박사 |  |
| Kai Li | 박사후연구원 (2002) | Professor at Zhejiang Univ. China |
| 김종성 | 박사후연구원 (2005) | Professor at Kyungsung Univ |
| Maifuz Ali | 박사후연구원 | Tokyo Institute of Technology |
| Ashwini Kumar Arya | 박사후연구원 | Professor in India |
| Amit Kumar Singh | 박사후연구원 | Professor in India |
| Ashish Kumar Singh | 박사후연구원 | Professor in India |
| 공기복 (Ki-Bok Kong) | 연구원 |  |

## 최근 5년 논문 목록

KAIST 재직 시기에 연구실이 게시한 국제 학술지 및 국내외 학술대회 논문이다. 2021년 행은 10월 13일 이후 날짜의 논문과 발표를 담았다. 제목·저자·발표처는 연구실 게시 표기다.[^journals][^intconf][^domconf]

**2025**

- Young-Geun Kang; Seungwoon Park; Eunsung Kim; Jinuk Lee; Kyeongrok Kim; Sangtae Kim; Seong-Ook Park. "Ground-Moving Target Indication Using Along Track SAR Interferometer Designed with Triangular Frequency-Modulated Continuous Wave Radar". *IEEE Transactions on Instrumentation and Measurement, n (n), pp. 1-1, 2025, ISSN: 1557-9662*. <https://doi.org/10.1109/TIM.2025.3541704>
- Youngin Yoo; Jinki Park; Changjae Lee; Dongki Yoon; Seong Ook Park. "Reconfigurable Multibeam Holographic Antenna Based on Liquid-Crystal Technology for Ka-Band LEO Satellite Application". *IEEE Access, 13 , pp. 27141-27149, 2025, ISSN: 2169-3536*. <https://doi.org/10.1109/ACCESS.2025.3538044>

**2024**

- Kyung-Bin Bae; Youngin Yoo; Seungwoon Park; SeongOok Park. "A Novel Channel Sounding Method Based on Pulsed LFM Signal for mm-Wave Application Instrumentation Measurement and Analysis". *IEEE Transactions on Instrumentation and Measurement, 74 (8501216), 2024, ISSN: 1557-9662*. <https://doi.org/10.1109/TIM.2024.3522635>
- Jinki Park; Youngin Yoo; Changjae Lee; Dong Ki Yoon; Seong-Ook Park. "Liquid-Crystal-Based Beam Steering Guided-Wave Metasurface Antenna at Millimeter-Wave Band". *IEEE Antennas and Wireless Propagation Letters, 2024*. <https://doi.org/10.1109/LAWP.2024.3439587>
- Jing Huang; Seung-Joo Jo; Chang-Won Seo; Si-A Lee; Seong-Sik Yoon; Seong-Ook Park. "Electrical Performance Analysis and Prediction for Complex Mesh based on Model Angles". *IEEE Access, 2024*. <https://doi.org/10.1109/ACCESS.2024.3431037>
- Han-Sol Kim; Jiyeol Meang; Ju-Hye Kim; Dong-Sik Ko; Seong-Ho Seo; Muhammad Tayyab Azim; Seong-Ook Park. "Miniaturized 24GHz FMCW Radar Leakage Mitigation with Synchronized Subtraction". *IEEE Sensors Journal, 2024*. <https://doi.org/10.1109/JSEN.2024.3422397>
- Changjae Lee; Jinki Park; Ye-Eun Chi; Youngin Yoo; Seong-Ook Park; Dong Ki Yoon. "Ultralow-Voltage Frequency Tunning of Liquid Crystal-Based GHz Antenna via Nanoscratching Method". *Advanced Materials Technologies, 9 (7), pp. 2301859, 2024*. <https://doi.org/10.1002/admt.202301859>
- Myoung-Ho Chae; Seong-Ook Park; Seung-Ho Choi; Chae-Taek Choi. "Reinforcement Learning-Based Counter Fixed-Wing Drone System Using GNSS Deception". *IEEE Access, 12 , pp. 16549 - 16558, 2024*. <https://doi.org/10.1109/ACCESS.2024.3358211>
- Han-Sol Kim; Eunsung Kim; JuHong Park; Changyu Lee; Yoo-Ho Jang; Seong-Ook Park. "AI 알고리즘을 활용한 4-D 레이다 신호 처리 방법에 대한 연구". *2024년 한국전자파학회 하계종합학술대회, 2024*.
- Han-Sol Kim; Seong-Ook Park. "소형 FMCW 레이다 누출 완화를 위한 위상 동기화 차감 방법". *2024년 한국전자파학회 하계종합학술대회, 2024*.
- Seong-Ook Park. "SAR 위성 RAW영상 압축 전송기술 및 군 적용방안". *2024년 한국전자파학회 동계종합학술대회, 2024*.
- JuHong Park; Jaekyung Lee; Taewon Kim; Seong-Ook Park. "변전소 환경에서 무인 이동체 탐지에 대한 분석". *2024년 한국전자파학회 동계종합학술대회, 2024*.

**2023**

- Young-Geun Kang; Seong-Ook Park. "A Full-Aperture Frequency Scaling Algorithm for Processing Dechirped Sliding Spotlight SAR Data". *IEEE Access, 11 , pp. 92550-92564, 2023*. <https://doi.org/10.1109/ACCESS.2023.3308906>
- Young-Geun Kang; Seungwoon Park; Eunsung Kim; Kyeongrok Kim; Seong-Ook Park. "Multichannel Along-Track Interferometric SAR System Implementation Using FMCW Radar". *IEEE Geoscience and Remote Sensing Letters, 20 , pp. 4009405, 2023*. <https://doi.org/10.1109/LGRS.2023.3307187>
- Ye-Eun Chi; Jinki Park; Seong-Ook Park. "Hybrid Multibeamforming Receiver with High-Precision Beam Steering for Low Earth Orbit Satellite Communication". *IEEE Transactions on Antennas and Propagation, 71 (7), pp. 5695-5707, 2023*. <https://doi.org/10.1109/TAP.2023.3277195>
- Jun Sung Park; Chul Ki Kim; Seong Ook Park. "A Stretched Deramping Radar Technique for High-Resolution SAR Processing in Ka-Band Using the Extended Integration Time". *IEEE Transactions on Instrumentation and Measurement, 72 , 2023*. <https://doi.org/10.1109/TIM.2023.3264048>
- Myoung-Ho Chae; Seong-Ook Park; Seung-Ho Choi; Chae-Taek Choi. "Commercial Fixed-Wing Drone Redirection System using GNSS Deception". *IEEE Transactions on Aerospace and Electronic Systems, 59 (5), pp. 5699-5713, 2023*. <https://doi.org/10.1109/TAES.2023.3264193>
- Fathul Muin; Tommi Hariyadi; Seong-Ook Park. "Design and Evaluation of mmWave Backscatter Tag System for Internet of Things Applications". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.23919/ursigass57860.2023.10265662>
- Ye-Eun Chi; Jinki Park; Seong-Ook Park. "Beamforming Transmitter for Millimeter-wave Band using Phase Detector System". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.46620/ursigass.2023.1474.icrz3580>
- Jinki Park; Ye-Eun Chi; Seong-Ook Park. "Liquid Crystal-Based Linear Array Element Control for Tunable Polarization RLSA Antenna Design". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.46620/ursigass.2023.1431.tmtk3993>
- Kim Hansol; Dong-Sik Ko; Ju-hye Kim; Seong-Ook Park. "FMCW Proximity sensor that minimizes the influence of leakage signal". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.46620/ursigass.2023.2473.oora2022>
- JuHong Park; SeongOok Park. "Micro Doppler Extraction for classification Using X-Band Chirp pulse Radar". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.46620/ursigass.2023.2555.uyac2533>
- Kyung-Bin Bae; Eun-Seong Kim; Seong-Ook Park. "Linear Chirp Pulse Radar System Design and Detecting Ability Verification for Small Drone Detection". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.23919/ursigass57860.2023.10265636>
- JunSung Park; SeongOok Park. "Drone Classification Model Using AI Algorithm". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.46620/ursigass.2023.2947.nvsv8362>
- Changyu Lee; Kyungbin Bae; Ashishi Singh; Seong-Ook Park. "C-band NLFM Pulse Radar System Design and Predistortion Technique to detect SDR based Transponder". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.23919/ursigass57860.2023.10265507>
- Yooho Jang; SeongOok Park. "Drone Detection and Speed Estimation Algorithm through Singular Vector in LFM Chirp Pulse Radar". *XXXVth URSI General Assembly and Scientific Symposium (URSI GASS 2023), 2023*. <https://doi.org/10.46620/ursigass.2023.2539.hmgk1303>
- Kyung-Bin Bae; Seungwook Lee; Seong-Ook Park. "비허가 소형 무인이동체 재밍을 위한 드론 탑재형 재밍 시스템 개발 및 실증". *2023년 한국전자파학회 추계학술대회, 2023*.
- Youngin Yoo; Jinki Park; Seong-Ook Park. "Ka 대역용 이득이 증가된 가변형 액정기반 누설파 홀로그래픽 안테나". *2023년 한국전자파학회 하계종합학술대회, 2023*.
- Kyung-Bin Bae; Jinuk Lee; Seong-Ook Park. "소형 드론 재밍을 위한 초경량 다중 대역 재밍시스템". *2023년 한국전자파학회 하계종합학술대회, 2023*.
- Fathul Mu'in; Tommi Hariyadi; Seong-Ook Park. "FSK Backscatter Tag System for RFID Applications". *2023년 한국전자파학회 동계종합학술대회, 2023*.
- Jun-Sung Park; Seong-Ook Park. "AI 알고리즘을 활용한 드론 고도 추정 알고리즘". *2023년 한국전자파학회 동계종합학술대회, 2023*.
- Yoo-Ho Jang; Seong-Ook Park. "Low-speed drone detection and speed estimation method through singular value decomposition in LFM pulse radar". *2023년 한국전자파학회 동계종합학술대회, 2023*.
- Kyung-Bin Bae; Seong-Ook Park. "불법 소형 무인이동체 재밍을 위한 다중 대역 재머 설계 및 성능 검증". *2023년 한국전자파학회 동계종합학술대회, 2023*.
- Jinki Park; Ye-Eun Chi; Seong-Ook Park. "마이크로스트립에 내장된 액정의 비등방 유전 특성 계산". *2023년 한국전자파학회 동계종합학술대회, 2023*.

**2022**

- Laxmikant Minz; Ye-eun Chi; Kyunghoon Kwon; Min-Seon Yun; Young-Chan Moon; Duk-Yong Kim; Seong-Ook Park. "Utilizing Non-Orthogonal Polarization With Polarization Reuse Technique for 4 × 4 MIMO Capacity Enhancement". *IEEE Access, 10 , pp. 131952-131964, 2022*. <https://doi.org/10.1109/ACCESS.2022.3228043>
- Rao Shahid Aziz; Amit Kumar Singh; Jun-Sung Park; Seong-Ook Park; Slawomir Koziel. "Compact electromagnetic lens antennas using cascaded metasurfaces for gain enhancement and beam steering applications". *Internatioinal Journal of RF and Microwave Computer-Aided Engieering, 32 (11), pp. e23327, 2022*. <https://doi.org/10.1002/mmce.23327>
- Young-Geun Kang; Dae-Hwan Jung; Goo-Hwan Shin; Chul-Ki Kim; Seong-Ook Park. "A Study on the Feasibility of Stop-and-Go Approximation in FMCW SAR". *Journal of Electromagnetic Engineering and Science, 22 (3), pp. 210-217, 2022*. <https://doi.org/10.26866/jees.2022.3.r.79>
- Young-Geun Kang; Chul-Ki Kim; Seong-Ook Park. "Ocean Image Formation Algorithm Using Altimeter Data for Next Generation Satellite SAR". *Journal of Electromagnetic Engineering and Science, 22 (2), pp. 85-94, 2022*. <https://doi.org/10.26866/jees.2022.2.r.64>
- Chul-Ki Kim; Mi-Young Park; Goo-Hwan Shin; Seong-Ook Park. "An Improved Technique for Single-Channel Video-SAR Based on Fractional Fourier Transform". *IEEE Transactions on Aerospace and Electronic Systems, 2022*. <https://doi.org/10.1109/TAES.2022.3157657>
- Young-Geun Kang; Goo-Hwan Shin; Seong-Ook Park. "Validation of the feasibility of implementing spotlight SAR mode in the NEXTSat-2 and Ka-Band Satellite". *The 14th Global Symposium on Millimeter-Waves & Terahertz(GSMM 2022), Korea, 2022*.
- Jun-Sung Park; Chul-Ki Kim; Seong-Ook Park. "A Stretched De-Ramping Radar System for High-Quality SAR Image in Ka-Band". *The 14th Global Symposium on Millimeter-Waves & Terahertz(GSMM 2022), Korea, 2022*.
- Ye-Eun Chi; Jinki Park; Seong-Ook Park. "A Novel Phase Detection System Applicable to Calibration Techniques". *The 14th Global Symposium on Millimeter-Waves & Terahertz(GSMM 2022), Korea, 2022*.
- Jun-Sung Park; Seong-Ook Park. "드론 탐지 레이다 현황 및 기술 소개". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Young-Geun Kang; Mi-Young Park; Seong-Ook Park. "차세대 소형위성 2호에서의 Spotlight SAR mode 구현 가능성 검증". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Jun-Sung Park; Seong-Ook Park. "Ka-band SAR 영상 획득 알고리즘". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Ji-Sang Yoon; Mi-Young Park; Seong-Ook Park. "소형위성 SAR 신호처리를 위한 데이터기반 도플러 파라미터 추출 알고리즘 구현". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Seungwoon Park; Seong-Ook Park. "Ku 밴드 FMCW 트라리앵귤러 첩을 활용한 SAR 이미지 처리". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Han-Sol Kim; Seong-Ook Park. "누설신호 제거 기법이 적용된 잡음 영향 및 Clutter 영향을 최소화하는 FMCW Sensor". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Kyung-Bin Bae; Dong-Ha Yang; Seong-Ook Park. "Chirp Pulse Radar에 적용 가능한 특이 값 분해를 이용한 Clutter 제거 기법 및 이를 이용한 소형 드론 탐지". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Ye-eun Chi; Jinki Park; Seong-Ook Park. "위상 검출 시스템을 이용한 밀리미터파 대역 빔포밍 송신기". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Dong-Chan Kim; Seong-Ook Park. "DDS를 이용한 고해상도 빔포밍 시스템". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Dong-Ha Yang; Seong-Ook Park. "Sinusoidally modulated leaky wave antenna on Ka-band". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Young-In Yoo; Seong-Ook Park. "네마틱 액정 기반 밀리미터파 가변형 빔포밍 Reflectarray 설계". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Jiyeol Meang; Laxmikant Minz; Seong-Ook Park. "K-band Wideband Circular Waveguide to Microstrip Transition for Detecting Targets and Anti-jamming". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Jinki Park; Ye-eun Chi; Seong-Ook Park. "밀리미터파 대역 액정 기반 빔 조향 SIW 누설파 안테나 설계". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Yoo-Ho Jang; Seong-Ook Park. "Leakywave antenna capable of omnidirectional beamforming". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Ashish Kumar Singh; Jun-Sung Park; Seong-Ook Park. "Generation of Nonlinear Frequency Modulated Chirp Signal using Window Function". *2022년 한국전자파학회 동계종합학술대회, 2022*.
- Laxmikant Minz; Ashish Kumar Singh; Seong-Ook Park. "Side lobe Reduction with Non-uniform Antenna Array using Genetic Algorith". *2022년 한국전자파학회 동계종합학술대회, 2022*.

**2021**

- Kyei Anim; Patrick Danuor; Seong-Ook Park; Young-Bae Jung. "High-Efficiency Broadband Planar Array Antenna with Suspended Microstrip Slab for X-Band SAR Onboard Small Satellites". *Sensors, 22 (1), pp. 252, 2021*. <https://doi.org/10.3390/s22010252>
- Young-Geun Kang; Dae-Hwan Jung; Seong-Ook Park. "Validity of Stop-and-Go Approximation in High-Resolution Ku-band FMCW SAR with High-Velocity Platform". *2021 7th Asia-Pacific Conference on Synthetic Aperture Radar (APSAR), Indonesia, 2021*. <https://doi.org/10.1109/apsar52370.2021.9688527>
- Jinki Park; Ye-eun Chi; Seong-Ook Park. "액정 기반 개구결합 마이크로스트립 패치 안테나". *2021 정보통신설비 추계학술대회, 2021*.
- Dong-Ha Yang; Seong-Ook Park. "Ka-band 고효율 리플렉트 어레이에 관한 연구". *2021 정보통신설비 추계학술대회, 2021*.
- Dong-Chan Kim; Seong-Ook Park. "5G 이동통신 대역에서 빔포밍을 위한 실시간 보정 기법". *2021년 한국전자파학회 추계학술대회, 2021*.
- Kyung-Bin Bae; Seong-Ook Park. "IF단 스위칭을 이용한 Chirp Pulse 레이다의 탐지 성능 검증 및 이를 이용한 소형 드론 탐지". *2021년 한국전자파학회 추계학술대회, 2021*.

## 과제

연구실 과제 페이지에 게시된 과제 중 수행 기간이 2021년 10월 13일부터 2026년 10월 13일까지의 구간과 겹치는 과제다.[^projects]

- 고고도 민관군겸용 무인기 탑재용 초고해상도 전방위 관측 안테나 기술 개발 (지원 산업통상자원부; 기간 2024.07.01–2028.12.31)
- 드론 기종과 조류 별 식별이 가능한 AI 용 레이다 개발 연구 (지원 한국연구재단 (과학기술정보통신부); 기간 2024.05.01–2029.04.30)
- 3GPP 표준기반 저궤도 위성통신 단말 핵심기술 개발 (지원 정보통신기획평가원 (과학기술정보통신부); 기간 2024.04.01–2026.12.31)
- 네트워크 기반 보이스피싱 탐지 및 추적 기술 개발 (지원 경찰청; 기간 2022.04.01–2024.12.31)
- 무기체계 소형경량화를 위한 액정 기반 다목적 밀리미터파 빔포밍 안테나 시스템 개발 (지원 국방과학연구소; 기간 2022.01.03–2026.11.30)
- 주변 Clutter 및 잡음 영향을 최소화하는 FMCW 방식의 센서 시스템 연구개발 (지원 풍산방산기술연구원; 기간 2021.02.09–2025.12.31)
- 무인이동체 탐지대응 기술 개발 (지원 한국연구재단 (과학기술정보통신부); 기간 2020.05.15–2027.03.31)
- 차세대 위성 SAR 핵심기술 개발 (초소형 군집위성 SAR 연구센터) (지원 정보통신기획평가원 (과학기술정보통신부); 기간 2018.07.01–2024.12.29)

## 수상과 선정

지도교수 소개에 실린 학술대회 수상 기록이다.[^pi]

- 2021년 11월 · KIEES 동계학술대회 우수논문상 수상

## 소식

연구실 첫 화면에 실린 과제 선정 소식이다.[^home]

- 2024년 7월 1일 · 휴니드테크놀러지스와 박성욱 교수 연구실의 고고도 무인기용 관측 안테나 기술 개발 과제가 선정됐다.

## 연락과 위치

- 연구실은 대전광역시 유성구 대학로 291, KAIST 전기및전자공학부동(E3-2) 5208호에 있다. 연구실 안내에 적힌 기관 전화는 042-350-7614와 042-350-7514이다.[^contact]
- 박성욱 교수 사무실은 전기및전자공학부동(E3-2) 서 5206호다. 학부 명단의 연락처 표기는 7414이며, 교수 업무 이메일은 soparky@kaist.ac.kr이다.[^dept][^pi]
- 문지캠퍼스 진리관에 무반향실(벽면에서 전파가 반사되어 측정에 영향을 주는 일을 줄인 방)이 있다. 연구실은 여기에서 안테나의 방향별 전파 세기, 편파(전파의 전기장이 진동하는 방향의 특성), 이득을 측정한다.[^facility]
[^home]: MALAB 첫 화면과 Featured Posts. <http://ma.kaist.ac.kr> (2026-12-07 관측).
[^about]: MALAB About us, Microwave & Antenna Lab Introduction. <http://ma.kaist.ac.kr/introduction/about-us/> (2026-12-07 관측).
[^pi]: MALAB Professor, 박성욱 교수의 학력·이력·수상과 연락처. <http://ma.kaist.ac.kr/professor/> (2026-12-07 관측).
[^dept]: KAIST 전기및전자공학부 전임교수 명단, 박성욱 항목. <https://ee.kaist.ac.kr/professor-s1/> (2026-12-07 관측).
[^phd]: MALAB Ph.D Candidates. <http://ma.kaist.ac.kr/people/ph-d-candidates/> (2026-12-07 관측).
[^ms]: MALAB M.S. Candidates. <http://ma.kaist.ac.kr/people/m-s-candidates/> (2026-12-07 관측).
[^alumni]: MALAB Alumni. <http://ma.kaist.ac.kr/people/alumni/> (2026-12-07 관측).
[^projects]: MALAB Ongoing Projects, 과제명·기간·지원 기관과 설명. <http://ma.kaist.ac.kr/project/> (2026-12-07 관측).
[^wireless]: MALAB Ongoing Projects, 3GPP 표준기반 저궤도 위성통신 단말 핵심기술 개발 설명. <http://ma.kaist.ac.kr/project/> (2026-12-07 관측).
[^sar]: MALAB Ongoing Projects, 차세대 위성 SAR 핵심기술 개발 설명. <http://ma.kaist.ac.kr/project/> (2026-12-07 관측).
[^radar-ai]: MALAB About us의 딥러닝 기반 레이다 대상 분류 방법 개발. <http://ma.kaist.ac.kr/introduction/about-us/> (2026-12-07 관측).
[^journals]: MALAB International Journals, 1–4쪽. <http://ma.kaist.ac.kr/publications/international-journals/> · <http://ma.kaist.ac.kr/publications/international-journals/?limit=2&> · <http://ma.kaist.ac.kr/publications/international-journals/?limit=3&> · <http://ma.kaist.ac.kr/publications/international-journals/?limit=4&> (2026-12-07 관측).
[^intconf]: MALAB International Conferences, 1–3쪽. <http://ma.kaist.ac.kr/publications/international-conferences/> · <http://ma.kaist.ac.kr/publications/international-conferences/?limit=2&> · <http://ma.kaist.ac.kr/publications/international-conferences/?limit=3&> (2026-12-07 관측).
[^domconf]: MALAB Domestic Conferences, 1–2쪽. <http://ma.kaist.ac.kr/publications/domestic-conferences/> · <http://ma.kaist.ac.kr/publications/domestic-conferences/?limit=2&> (2026-12-07 관측).
[^contact]: MALAB Contact us, 연구실 국문명·주소와 기관 전화. <http://ma.kaist.ac.kr/introduction/contact-us/> (2026-12-07 관측).
[^facility]: MALAB Facilities, 문지캠퍼스 무반향실. <http://ma.kaist.ac.kr/introduction/facilities/> (2026-12-07 관측).
[^p1]: Y. Yoo 외, S.-O. Park, IEEE Access (2025). <https://doi.org/10.1109/access.2025.3538044> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
[^p2]: R. S. Aziz 외, S. M. Koziel, International Journal of RF and Microwave Computer-Aided Engineering (2022). <https://doi.org/10.1002/mmce.23327> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
[^p3]: K.-B. Bae, Y. Yoo, S. Park, S.-O. Park, IEEE Transactions on Instrumentation and Measurement (2024). <https://doi.org/10.1109/tim.2024.3522635> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
[^p4]: Y.-E. Chi, J.-K. Park, S.-O. Park, IEEE Transactions on Antennas and Propagation (2023). <https://doi.org/10.1109/tap.2023.3277195> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
[^p5]: Y.-G. Kang, S.-O. Park, Journal of electromagnetic engineering and science (2026). <https://doi.org/10.26866/jees.2026.4.r.377> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
[^p6]: Y.-G. Kang, C.-K. Kim, S.-O. Park, Journal of electromagnetic engineering and science (2022). <https://doi.org/10.26866/jees.2022.2.r.64> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
[^p7]: J.-H. Park 외, S.-O. Park, IEEE Access (2025). <https://doi.org/10.1109/access.2025.3572507> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5008254626,publication_year:2021-2026> (2026-12-07 관측).
