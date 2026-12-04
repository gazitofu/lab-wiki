# Satellite Meteorology Laboratory

**서울대학교 자연과학대학 지구환경과학부 · 이상무 부교수**

- 국문 이름: 인공위성기상기후연구실[^faculty]
- 분야: 위성기상학[^faculty], 위성 원격탐사와 자료동화[^home][^about]
- 대분야: 에너지·환경·지구, 컴퓨팅·AI
- 태그: 위성 원격탐사[^faculty][^home], 상태 추정·필터링(데이터 동화)[^assim][^p3], 과학·공학 AI[^ai]
- 홈페이지: <https://sml.snu.ac.kr>
- 근거와 출처: [Satellite Meteorology Laboratory 근거 페이지](sml-sources.md)

> 위성 신호에서 바다 얼음과 비, 가뭄의 상태를 읽는 방법을 개발하고 위성 관측을 날씨와 바다 얼음 예측에 반영한다.[^home][^about]

## 무엇을 연구하나

이상무 교수가 이끄는 Satellite Meteorology Laboratory(SML)는 위성 원격탐사(위성에 실은 장치가 대상과 접촉하지 않고 받은 신호로 대상의 성질을 알아내는 방법)를 연구한다. 위성·항공기·지상에서 얻은 관측을 바탕으로 기온, 습도, 구름, 비처럼 위성이 직접 재지 않는 값도 추정하는 계산 절차를 개발하고 평가한다.[^prof][^faculty][^home]

위성의 가시광 센서는 지표와 구름이 반사하는 햇빛의 세기를 잰다. 연구실은 적외선과 마이크로파 관측에서 파장에 따라 신호가 달라지는 특성을 이용해 높이별 기온과 습도를 구한다. 가시광과 근적외선(가시광에 가까운 파장 범위의 적외선) 영상을 처리하는 방법도 연구한다. 해빙(바닷물이 얼어 만들어진 얼음)을 지도에 표시하는 데 여러 파장의 관측과 기계학습(자료나 경험에서 규칙을 익혀 주어진 일을 수행하는 계산 방법)도 활용한다.[^about]

위성 신호를 해석하려면 지표와 대기가 신호를 어떻게 만들고 바꾸는지 알아야 한다. 연구실은 복사전달(빛을 포함한 전자기파가 이동하면서 물질에 흡수되거나, 물질에서 방출되거나, 물질에 부딪혀 여러 방향으로 퍼지는 과정)을 계산하는 모형을 연구한다. 해빙, 바다, 육지의 방출률(같은 온도에서 완전히 빛을 흡수하는 이상적인 물체의 방출량을 기준으로 한 실제 물체의 방출량 비율)을 계산하는 모형도 다룬다.[^about]

연구실은 자료동화(관측과 계산 모형의 값을 각 자료의 오차를 고려해 결합하여 대상의 상태를 다시 추정하는 방법)를 이용해 위성으로 잰 신호나 위성에서 계산한 지구환경 자료를 수치예보(대기 상태가 시간에 따라 변하는 과정을 계산해 미래의 날씨를 예측하는 방법)와 기후 예측에 반영하는 방법을 연구한다.[^assim] 해빙 연구에서는 얼음이 차지하는 면적 비율과 얼음 두께의 관측을 예측 계산의 시작 상태에 어떻게 반영할지 시험한다.[^about][^p3]

## 주요 연구 주제

### 위성 신호에서 해빙과 바다 상태 읽기

연구실은 위성 사진에서 얼음과 물을 가려내고, 일정 구역에서 얼음이 덮인 비율인 해빙 점유율을 계산한다. 북극의 Landsat-8 영상으로 구축한 기준 자료는 다른 위성 해빙 자료를 평가하는 데 쓸 수 있다.[^about][^p1] 바다에서는 고성능 마이크로파 주사 복사계(Advanced Microwave Scanning Radiometer 2, AMSR2)가 측정한 밝기온도의 편향(측정값의 평균이 기준값에서 한 방향으로 벗어나는 차이)을 보정해 해수면 거칠기를 추정한다.[^p2]

### 위성 관측을 해빙·날씨 예측에 반영하기

해빙 계산에 쓰는 로스앨러모스 해빙 모형 버전 5(Los Alamos Sea Ice Model version 5, CICE5)와 자료동화 시험 도구(Data Assimilation Research Testbed, DART)를 이용해 관측의 영향이 미치는 거리를 시험한다. 해빙 관측값을 한 종류씩 넣는 경우와 여러 종류를 함께 넣는 경우에 적합한 거리가 달랐다.[^p3] 대기 예보에서는 구름 속 얼음이나 물방울 때문에 마이크로파가 여러 방향으로 퍼진 관측을 골라내는 방법을 평가했다. 구름 가장자리나 낮은 구름 부근에서 영향을 적게 받은 관측을 더 반영해 예보의 시작 상태를 바꾸고, 단기 강수량의 편향을 줄였다.[^p4]

### 강수·대기 운동과 가뭄 살피기

연구실은 전 지구 강수 관측 임무(Global Precipitation Measurement, GPM)의 이중 주파수 강수 레이더(Dual-frequency Precipitation Radar, DPR)로 약한 비의 유형과 분포를 분석한다. 레이더는 물체에서 반사되거나 퍼진 전파를 감지해 위치나 움직임을 알아내는 장치다.[^about][^p5] 또 동아시아 상공에서 대류(유체가 이동하며 열을 옮기는 과정) 주변에 생기는 난류(유체의 속도와 방향이 불규칙하게 변하는 흐름)를 위성 영상과 항공기 관측을 함께 써서 분석했다.[^p6] 급속 가뭄(짧은 기간에 가뭄이 발생하거나 빠르게 심해지는 현상) 연구는 중간 해상도 영상 분광계(Moderate Resolution Imaging Spectroradiometer, MODIS)의 광학 관측값으로 가뭄의 진행을 감시할 수 있는지 살핀다.[^about][^seminar][^p7]

### 인공지능을 이용한 위성 자료 해석

연구실은 적외선·마이크로파 관측을 이용해 높이별 대기 온도와 습도를 추정하는 기계학습 계산 절차를 개발한다. 가시광·적외선·마이크로파 자료로 해빙을 찾고 가시광·적외선 자료로 구름을 찾는 기계학습 방법도 연구한다.[^ai] 계산 단위들을 연결하여 입력과 출력의 관계를 배우는 인공신경망(Artificial Neural Network, ANN)의 구조 자체도 연구 주제다.[^home][^about]

## 대표 논문

이상무 교수가 2022년 3월 부임한 이후 서울대 소속으로 참여한 논문 가운데 위성 관측 추정과 보정, 자료동화, 강수·난류·가뭄을 다룬 논문을 골랐다. ‘쉽게 말하면’ 칸은 각 논문의 초록만을 근거로 썼다.[^cv][^journal]

| 번호 | 연도 | 논문 | 주요 저자 | 쉽게 말하면 |
|---|---|---|---|---|
| 1 | 2025 | [An Arctic sea ice concentration data record on a 6.25 km polar stereographic grid from 3 years of Landsat-8 imagery](https://doi.org/10.5194/essd-17-233-2025)[^p1] | 1저자 Hee-Sung Jung, 교신저자 이상무 | Landsat-8 영상에서 구름을 가리고 얼음과 물을 나눈 뒤, 북극을 격자로 나누고, Landsat-8 영상이 면적의 99%를 넘게 덮은 칸에서 얼음 면적 비율을 계산했다. 이 자료는 다른 위성 해빙 자료를 평가하는 기준으로 쓸 수 있다. |
| 2 | 2025 | [A Bias Correction Method for AMSR2 Brightness Temperature Over Global Ocean and Its Impact on Ocean Surface Roughness Estimation](https://doi.org/10.1109/lgrs.2025.3555515)[^p2] | 1저자 Kyungsoo Lee, 교신저자 이상무 | 기존 보정 후에도 잔잔한 해역 위에서 남은 위성 간 밝기온도 차이를 구역별로 보정했다. 보정 뒤 관측과 계산의 차이가 줄었고 바다 표면의 거칠기 추정값은 물리적으로 예상한 값과 들어맞았다. |
| 3 | 2025 | [Optimal localization radius of data assimilation for Arctic sea ice initialization using CICE5/DART](https://doi.org/10.1186/s40562-025-00440-3)[^p3] | 1저자 Ji-Soo Kim, 교신저자 이상무 | 위성에서 구한 해빙 점유율과 두께를 예측 계산에 넣을 때 관측의 영향을 어디까지 미치게 할지 시험했다. 해빙의 시작 상태가 대체로 개선됐고, 적합한 영향 거리는 관측 변수 하나를 넣을 때와 여러 변수를 함께 넣을 때 달랐다. |
| 4 | 2026 | [Improved Scattering Cloud Detection for Assimilating Microwave Humidity Sounder Observation: Impact on Numerical Weather Forecasts](https://doi.org/10.1007/s13143-026-00461-8)[^p4] | 1저자 Ji-Soo Kim, 교신저자 이상무 | 구름 속 물·얼음에 의해 신호가 퍼진 관측을 가려내는 지표 두 가지를 결합했다. 예보에 쓸 수 있는 관측을 더 남긴 결과, 예보의 시작 상태에서 습도가 높아졌고 강수 예측의 편향이 줄었다. |
| 5 | 2025 | [Characteristics of Global Light Rain System From GPM/DPR Measurements](https://doi.org/10.1029/2024jd042434)[^p5] | 1저자 Seoeun Choi, 교신저자 이상무 | 전 지구 위성 관측에서 빗방울 크기와 구름 높이 등의 특성을 기준으로 약한 비를 네 유형으로 나눴다. 유형에 따라 높은 곳까지 올라가는 대류, 지형에 막힌 습한 바닷바람, 아열대 고기압 등과 관련되는 양상이 달랐다. |
| 6 | 2024 | [Characteristics of Convectively Induced Turbulence in East Asia Using Geostationary Korea Multi‐Purpose Satellite‐2A (GK‐2A) and In Situ Aircraft Data](https://doi.org/10.1029/2024jd041671)[^p6] | 1저자 Sung‐Ho Baek, 교신저자 Jung‐Hoon Kim, 공저자 이상무 | 위성 적외선 자료로 대류가 높이까지 발달한 곳을 찾고, 주변을 비행한 항공기의 관측으로 난류를 판별했다. 동아시아에서 전체 난류 중 대류에 따른 난류의 비율은 여름에 가장 높았고 겨울이 그다음이었다. |
| 7 | 2026 | [Evaluating the applicability of exclusively optical sensors in flash drought monitoring with MODIS observations](https://doi.org/10.1016/j.isprsjprs.2025.10.031)[^p7] | 1저자 Ngoc My Nguyen, 교신저자 이상무 | 위성의 광학 관측값에서 지표가 물을 증발시키는 데 받는 제약을 나타내는 지표를 계산했다. 미국 미네소타주 남동부와 위스콘신주 중부의 2012년 가뭄이 언제 어느 곳에서 심해졌는지 파악했고, 조기 경보에 활용할 가능성을 제시했다. |

## 교수와 전문 분야

이상무 교수는 서울대학교 지구환경과학부에서 학사(2011), 위성기상학으로 박사(2018)를 받았다. 콜로라도대학교 볼더에서 2019년 9월부터 2022년 2월까지 박사후 연구를 한 뒤 2022년 3월 서울대학교 지구환경과학부 조교수로 부임했다. 2026년 3월부터 부교수로 재직하고 있다.[^faculty][^cv]

전문 분야는 위성 원격탐사와 위성 신호를 해석하는 계산 방법이다. 특히 마이크로파 관측에 따른 해수면·극지 해빙 추정, 위성 기반 해빙 기준 자료 구축, 관측 자료를 예보에 반영할 때 생기는 오차를 다룬다.[^faculty][^p1][^p2][^p3][^p4]

## 응용 분야

위성 자료에서 얻은 온도·습도·구름·강수량은 대기 상태를 감시하고 기후 모형의 계산 결과를 확인하는 데 쓰인다. 관측을 날씨 예측에 반영할 때는 구름의 영향을 받은 값을 가려내는 절차가 중요하다.[^faculty][^p4] 해빙 면적의 기준 지도는 위성 제품 간 차이를 확인하는 데 활용할 수 있다.[^p1] 열을 재는 관측이 없는 위성 자료도 지역 규모의 급속 가뭄을 감시하는 대안이 될 수 있다.[^p7]

## 구성원

2026년 12월 4일 관측한 구성원 18명이다. 이상무 교수가 연구책임자이고 교수 명단에는 손병주(Byung-Ju Sohn) 명예교수도 올라 있다. Student에서 박사학위 후보자(Ph.D. Candidate)로 표기한 학생은 Kyungsoo Lee, Seoeun Choi, Sanghee Jun이다. ‘대표 논문 참여’는 위 표의 번호이며 같은 이름의 저자를 같은 사람으로 보아 표시했다.[^about][^prof][^staff][^students]

| 이름 | 과정 | 시작 | 대표 논문 참여 |
|---|---|---|---|
| Byung-Ju Sohn | Professor Emeritus |  | 5 |
| Jisoo Kim | 박사후연구원 | Mar. 2024~ | 7 |
| Guyeon Kim | 연구원 |  |  |
| Ngoc My Nguyen | 연구원 | Apr. 2024~ | 7 |
| Kyungsoo Lee | 박사과정 | Sep. 2022 | 1, 2 |
| Seoeun Choi | 박사과정 | Mar. 2023 | 5 |
| Joonhee Kim | 박사과정 | Sep. 2025 |  |
| Sanghee Jun | 박사과정 | Sep. 2023 |  |
| Minjeong Im | 박사과정 | Sep. 2026 |  |
| Sejik Kim | 박사과정 | Mar. 2025 |  |
| Yegang Lee | 석사과정 | Mar. 2025 |  |
| Minyoung Kim | 박사과정 | Mar. 2025 |  |
| Jiwon Kim | 석사과정 | Mar. 2025 |  |
| Dahyun Kang | 석사과정 | Jul. 2025 |  |
| Jaeyeon Park | 석박사통합과정 | Mar. 2026 |  |
| Dongjun Lee | 인턴 |  |  |
| Jaehee Kim | 인턴 |  |  |
| Junhyuk Park | 인턴 |  |  |

## 졸업생 진로

석사 졸업생 3명의 학위 연도와 학위 논문이다.[^former]

| 이름 | 학위·과정 (연도) | 랩이 적은 진로 | 학위 논문 |
|---|---|---|---|
| Inchae Chung | M.Sc. (2025) |  | Satellite sea ice data assimilation with CICE5 and producing long-term sea ice reanalysis |
| Joonhee Kim | M.Sc. (2025) |  | Development of cloud-screening-based postprocessing framework for GOCI-II aerosol optical depth: Evaluation of retrieval errors |
| Minjeong Im | M.Sc. (2026) |  | Mapping Antarctic sea ice using optical imagery: An entropy-based approach |

### 이전 연구진과 인턴

연구실이 게시한 이전 연구진 2건과 2022–2026년 인턴 기록 19건이다.[^former]

| 이름 | 역할 | 기간 |
|---|---|---|
| Hoyeon Shi | 박사후연구원 | Mar. 2022 - Feb. 2023 |
| Heesung Jung | 연구보조·인턴 | Jun. 2023 - Nov. 2024 |
| Inchae Chung | 인턴 | May 2022 - Feb. 2023 |
| Kyungsoo Lee | 인턴 | Jun. - Aug., 2022 |
| Seoeun Choi | 인턴 | Jun. 2022 - Feb. 2023 |
| Joonhee Kim | 인턴 | Sep. 2022 - Aug. 2023 |
| Heesung Jung | 인턴 | Sep. - Dec. 2022 |
| Junghan Yoon | 인턴 | Dec. 2022 - Feb. 2023 |
| Sungho Park | 인턴 | Dec. 2022 - Feb. 2023 |
| Dayeon Yoon | 인턴 | Dec. 2022 - Aug. 2023 |
| Do-Yeon Kim | 인턴 | Mar. - Jun. 2023 & Sep. 2023 - Feb. 2024 |
| Jaeeon Kim | 인턴 | Mar. - Dec. 2023 |
| Heesung Jung | 인턴 | Jun. 2023 ~ Feb. 2024 |
| Minjeong Lim | 인턴 | Dec. 2023 ~ Aug. 2024 |
| Yegang Lee | 인턴 | Jan. 2024 ~ Feb. 2025 |
| Young-In Cho | 인턴 | Jun. - Aug. 2024 |
| Dayeon Yoon | 인턴 | Sep. 2024 - Jan. 2025 |
| Jun-Kyung Lee | 인턴 | Jan. ~ Feb. 2025 |
| Dahyun Kang | 인턴 | Mar. 2025 ~ Jun. 2025 |
| Jaeyeon Park | 인턴 | Aug. 2025 ~ Feb. 2026 |
| Chaebeom Pyun | 인턴 | Mar. ~ Jun. 2026 |

## 최근 5년 논문 목록

학술지 논문 18편과 학회 발표 56건이다. 연도마다 연구실의 학술지 논문, 국제 학회 발표, 국내 학회 발표 순으로 실었다. 이상무 교수의 서울대 부임 시점은 2022년 3월이며, 학술지 목록에는 부임 전 논문도 포함된다. 연구실이 붙인 별표는 교신저자, †는 지도를 받은 학생 또는 연구원이다.[^journal][^talks][^cv]

**2026**

- Kim, J.-S.†, M.-H. Ahn, J.-H. Kim, B.-I. Lee, J.-H. Heo, E. Sohn, Y. Shin, and S.-M. Lee\*, 2026: Improved scattering cloud detection for assimilating microwave humidity sounder observation: Impact on numerical weather forecasts, Asia-Pacific Journal of Atmospheric Sciences, 62, 40, doi:10.1007/s13143-026-00461-8
- Baek, S.-H., J.-H. Kim\*, Y.-J. Noh, S.-M. Lee, D. Kim, and H.-Y. Chun, 2026: Distinct characteristics of convectively induced turbulence (CIT) and non-CIT in the western Pacific from using in situ aircraft data and GK-2A satellite data, Geophysical Research Letters, 53, e2026GL125211, doi:10.1029/2026GL125211
- Kim, J.†, U. Jeong, S.-W. Kim, Y. Lee, T. Kim, H.-A. Kwon\*, and S.-M. Lee\*, 2026: A cloud screening preprocessing framework for GOCI-II aerosol optical depth: Development and impact on retrieval errors, Journal of Geophysical Research Atmospheres, 131, e2025JD045038, doi:10.1029/2025JD045038
- Nguyen, N. M.†, S.-M. Lee\*, and J.-S. Kim†, 2026: Evaluating the applicability of exclusively optical sensors in flash drought monitoring with MODIS observations, ISPRS Journal of Photogrammetry and Remote Sensing, 231, 376-393, doi:10.1016/j.isprsjprs.2025.10.031
- Kim, J.-S., and S.-M. Lee, 2026: Prescribing observation errors for satellite-derived sea ice concentration data assimilation: Impact on CICE5 model performance, Climate and Cryosphere Open Science Conference 2026, Wellington, New Zealand, 9-12 February 2026.
- Kim, M.-Y., S.-M. Lee, and J.-S. Kim, 2026: Seasonal Arctic sea ice forecasting with CICE5/DART: Multivariate assimilation of SIC, SIT, and snow depth, Climate and Cryosphere Open Science Conference 2026, Wellington, New Zealand, 9-12 February 2026.
- Im, M., and S.-M. Lee, 2026: Constructing high-resolution Antarctic sea ice-water classification data records using Landsat-8 imagery, Climate and Cryosphere Open Science Conference 2026, Wellington, New Zealand, 9-12 February 2026.
- 이상무, 2026: 인공위성 마이크로파 관측자료를 활용한 북극 해빙 모니터링, 2026년 한국기상학회 봄학술대회, 부산, 2026년 5월 11일-12일, 초청강연
- 임민정, 이상무, 2026: Landsat-8 OLI 영상과 확률론적 임계값 분포를 활용한 남극 웨델해 및 로스해의 해빙/해수 구분 알고리즘 개발, 2026년 한국기상학회 봄학술대회, 부산, 2026년 5월 11일-12일
- 김지수, 시호연, Suman Singha, Emy Alerskans, Stephanie Guedj, 이상무, 2026: OSI SAF 해빙 산출물의 수치예보모델 활용 및 영향 평가, 2026년 한국기상학회 봄학술대회, 부산, 2026년 5월 11일-12일

**2025**

- Kim J.-S.†, I. Chung†, Y.-C. Noh, Y. Choi, J.-H. Kim, J.-G. Lee, and S.-M. Lee\*, 2025: Optimal localization radius of data assimilation for Arctic sea ice initialization using CICE5/DART, Geoscience Letters, 12, doi:10.1186/s40562-025-00440-3
- Sandells, M.\*, C. Mätzler, G. Arduini, I. de Gélis, S. English, S. Kern, S.-M. Lee, A. Macfarlane, J. Meloche, G. Picard, C. Prigent, J. Rückert, G. Spreen, R. Tonboe, C. Vuyovich, and F. Weng, 2025: Snow and sea ice reference-quality emission and backscatter modeling, Bulletin of the American Meteorological Society, 106, E1972-E1980, doi:10.1175/BAMS-D-25-0148.1
- Lee, J.-G., D. Kang, J.-H. Kim, J.-M. Kim, S.-M. Lee\*, and Y.-G. Ham\*, 2025: Data assimilation of satellite-derived sea ice thickness during boreal summer, IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 18, 11330-11341, doi:10.1109/JSTARS.2025.3561257
- Choi. S.†, J. Ryu, S.-M. Lee\*, and B.-J. Sohn, 2025: Characteristics of global light rain system from GPM/DPR measurements, Journal of Geophysical Research Atmospheres, 130, e2024JD042434, doi:10.1029/2024JD042434
- Kim, J.-M., H.-C. Kim\*, J.-W. Park, J. Park, M. Seo, and S.-M. Lee, 2025: Advanced algorithm for continuous melt onset detection on Arctic sea ice, IEEE Transactions on Geoscience and Remote Sensing, 63, 1-14, doi:10.1109/TGRS.2025.3560261
- Lee, K.†, S.-M. Lee\*, and J.-S. Kim†, 2025: A bias correction method for AMSR2 brightness temperatures over global ocean and its impact on ocean surface roughness estimation, IEEE Geoscience Remote Sensing Letters, 22, 4501005, doi:10.1109/LGRS.2025.3555515
- Jung, H.†, S.-M. Lee\*, J.-H. Kim, and K. Lee†, 2025: An Arctic sea ice concentration data record on a 6.25 km polar stereographic grid from 3 years Landsat-8 imagery, Earth System Science Data, 17, 233-258, doi:10.5194/essd-17-233-2025
- Lee, S.-M., H. Jung, J.-S. Kim, and J.-H. Kim, 2025: Three-year (2020-2022) reference sea ice concentration dataset from Landsat-8 imagery and its application in evaluating passive microwave-based sea ice concentration, IEEE International Geoscience and Remote Sensing Symposium (IGARSS 2025), Brisbane, Australia, 3 - 8 August 2025.
- Kim, J.-S., and S.-M. Lee, 2025: Retrieval of vertical sea ice and snow temperature profiles using machine learning for assimilation in the CICE5 model, 2025 IEEE International Geoscience and Remote Sensing Symposium (IGARSS 2025), Brisbane, Australia, 3 - 8 August 2025.
- Kim, J.-M., H.-C. Kim, and S.-M. Lee, 2025: Summer Arctic ice draft variability and trends: 2003-2021, BACO2025, Busan, Korea, 21-25 July 2025.
- Lee, J., D. Kang, J.-H. Kim, J.-M. Kim, S.-M. Lee, and Y.-G. Ham, 2025: Data assimilation of Arctic sea ice thickness during the boreal summer, BACO2025, Busan, Korea, 21-25 July 2025.
- Shi, H., J.-M. Kim, S.-M. Lee, and S. Singha, 2025: Long-term record of snow depth on Arctic sea ice from combined thermal infrared and microwave observations, BACO2025, Busan, Korea, 21-25 July 2025.
- Lee, S.-M., H. Jung, and J.-H. Kim, 2025: Reference sea ice concentration data records from Landsat-8 imagery and its applications, BACO2025, Busan, Korea, 21-25 July 2025.
- Kim, J.-S., and S.-M. Lee, 2025: Machine-learning-based retrieval of sea ice temperature lapse rate using microwave observations, BACO2025, Busan, Korea, 21-25 July 2025.
- Kim, J.-S., S.-M. Lee, I. Chung, H.-S. Jung, Y.-C. Noh, Y. Choi, and J.-H. Kim, 2025: Assimilation of satellite-derived sea ice concentration into the CICE5 system with regionally varying observation errors, BACO2025, Busan, Korea, 21-25 July 2025.
- Kim, J., S.-M. Lee, and H.-A. Kwon, 2025: Diagnosis and mitigation of aerosol optical depth retrieval errors of GOCI-II, BACO2025, Busan, Korea, 21-25 July 2025.
- Im, M., S.-M. Lee, 2025: Constructing reference Antarctic sea ice concentration from Landsat-8, BACO2025, Busan, Korea, 21-25 July 2025.
- Choi, S., S.-M. Lee, and B.-J. Sohn, 2025: Tracking water vapor transport in boreal summer and the role of North Pacific High using satellite observations, BACO2025, Busan, Korea, 21-25 July 2025.
- 임민정, 이상무, 2025: Landsat-8 위성을 활용한 남극 웨델 해역의 해빙/해수 구분 (2020-2024), 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 김세직, 이상무, 2025: AWS 강수자료를 활용한 여름철 인공위성 기반 고해상도 강수 자료 정확도 분석, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 강다현, 이상무, 2025: 방출률 변화를 물리적으로 고려한 해수면 온도 산출 방법 개발: STSTR을 이용한 새로운 접근, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 최서은, 이상무, 손병주, 2025: 총수증기량 특성을 통한 북서태평양 고기압 변동성 분석, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 이예강, 이상무, Nguyen, N.-M., 2025: 전천 영역에서의 인공지능 기반 온습도 프로파일 산출 체계 구축, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 백관구, 이상무, 2025: 마이크로파 편광 복사전달모델의 대기수상체 소산 영향 검증, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 김지원, 이상무, 2025: GK-2A AMI를 활용한 AI 기반 전천수 대기 온습도 프로파일 산출, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 김민영, 이상무, 김지수, 2025: CICE5/DART를 이용한 계절별 북극 해빙 예측: SIC-only, SIT-only, SIC-SIT 동화 비교, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- Nguyen, N.-M., 이상무, 2025: Estimation of atmospheric profiles using a deep neural network with Geostationary Interferometric Infrared Sounder (GIIRS), 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일
- 이경수, 이상무, 2025: 해양 파동 스펙트럼에 따른 해수면 마이크로파 방출률 모의 영향 분석, 2025년 한국기상학회 가을학술대회, 창원, 2025년 11월 4일-7일

**2024**

- Baek, S.-H., J.-H. Kim\*, S.-H. Kim, Y. Lee, Y.-J. Noh, and S.-M. Lee, 2024: Characteristics of convectively induced turbulence in East Asia using Geostationary Korea multi-purpose satellite-2A (GK-2A) and in situ aircraft data, Journal of Geophysical Research Atmospheres, 129, e2024JD041671, doi:10.1029/2024JD041671
- Shi. H.\*, R. Tonboe, S.-M. Lee, G. Dybkjær, B.-J. Sohn, S. Singha, and F. Baordo, 2024: A simple and robust CryoSat-2 radar freeboard correction method dedicated to TFMRA50 for the Arctic winter snow depth and sea ice thickness retrieval, Earth and Space Science, 11, e2024EA003715, doi:10.1029/2024EA003715
- Nguyen, N. M., and S.-M. Lee, 2024: A straightforward and efficient framework for regional flash drought detection using exclusively optical sensors, American Geophysical Union (AGU) Annual Meeting 2024, Washington D.C., USA, 9-13 December 2024.
- Kim, J.-S., S.-M. Lee, I. Chung, H. Jung, J.-H. Kim, Y.-C. Noh, 2024: Assimilation of satellite-derived sea ice concentration into CICE5 system with regionally varying observation errors, American Geophysical Union (AGU) Annual Meeting 2024, Washington D.C., USA, 9-13 December 2024.
- Lee, S.-M., K. Lee, H.-S. Jung, and J. Heo, 2024: Machine-learning-based estimation on atmospheric temperature and humidity profiles over all-sky using FY-4B GIIRS radiance spectrum, SPIE Asia-Pacific Remote Sensing, Kaohsiung, Taiwan, 1-5 December 2024.
- Lee, K., and S.-M. Lee, 2024: A bias correction method for AMSR2 brightness temperatures over global ocean, SPIE Asia-Pacific Remote Sensing, Kaohsiung, Taiwan, 1-5 December 2024.
- Kim, J.-S., S.-M. Lee, and M.-H. Ahn, 2024: Bias correction method for assimilation of microwave sounder observations over Arctic winter sea ice in a numerical weather prediction system, EUMETSAT Meteorological Satellite Conference 2024, Wurzburg, Germany, 30 September - 4 October 2024.
- Choi, S., S.-M. Lee, J. Ryu, and B. J. Sohn, 2024: Characteristics of light rain types determined from GPM/DPR measurements, 11th Workshop of International Precipitation Working Group (IPWG-11), Tokyo, Japan, 15-18 July 2024.
- Choi, S., S.-M. Lee, J. Ryu, E. Kang, and B. J. Sohn, 2024: Analysis of global light rain system from GPM/DPR observation and its seasonal variations, Asia Oceania Geosciences Society (AOGS) 21st Annual Meeting, Pyeongchang, Gangwon-do, Korea, 23 - 28 June 2024.
- Chung, I., S.-M. Lee, J.-G. Lee, Y.-C. Noh, J.-H. Kim, E. Kang, J.-S. Kim, 2024: Assimilating satellite-measured sea ice properties into CICE5 with DART system, Asia Oceania Geosciences Society (AOGS) 21st Annual Meeting, Pyeongchang, Gangwon-do, Korea, 23 - 28 June 2024.
- Kim, J., S.-M. Lee, and H.-A. Kwon, 2024: Regional Characteristics of aerosol optical depth from GOCI-II over East Asia, Asia Oceania Geosciences Society (AOGS) 21st Annual Meeting, Pyeongchang, Gangwon-do, Korea, 23 - 28 June 2024.
- Lee, K., S.-M. Lee, J. Kim, J. Heo, B.-I Lee, H. Shi, B. J. Sohn, 2024: Atmospheric temperature and humidity profiles from FY4B-GIIRS measurements: Physical algorithm AAP vs. ANN-based algorithm, Asia Oceania Geosciences Society (AOGS) 21st Annual Meeting, Pyeongchang, Gangwon-do, Korea, 23 - 28 June 2024.
- 최서은, 이상무, 2024: TRMM, GPM 위성의 강우레이더 기반 구름 미세물리 산출물 특성 차이 분석, 2024년 한국기상학회 가을학술대회, 대구, 2024년 10월 27일-30일.
- 김준희, 이상무, 권형안, 정욱교 2024: 동아시아 지역 GOCI-II 에어로졸 광학 두께 산출물의 오차 특성 연구, 2024년 한국기상학회 가을학술대회, 대구, 2024년 10월 27일-30일.
- 임민정, 이상무, 2024: 북극 해빙역에서 위성마이크로파 밝기온도와 해빙점유율의 상관관계 분석, 2024년 한국기상학회 가을학술대회, 대구, 2024년 10월 27일-30일.

**2023**

- Kim, J., M.-H. Ahn\*, and S.-M. Lee, 2023: A new bias correction approach for better assimilation of microwave sounding data over winter sea ice in the Korean Integrated Model, IEEE Transactions on Geoscience and Remote Sensing, 61, 1-12, doi:10.1109/TGRS.2023.3335930
- Kim, J.-M.†, S.-W. Kim, B.-J. Sohn, H.-C. Kim, S.-M. Lee\*, Y.-J. Kwon, and H. Shi†, 2023: Estimation of summer pan-Arctic ice draft from satellite passive microwave observations, Remote Sensing of Environment, 295, 113662, doi:10.1016/j.rse.2023.113662.
- Shi, H.†, S.-M. Lee\*, B.-J. Sohn, A. J. Gasiewski, W. N. Meier, G. Dybkjær, S.-W. Kim, 2023: Estimation of Arctic winter snow depth, sea ice thickness and bulk density, and ice freeboard by combining CryoSat-2, AVHRR, and AMSR measurements, IEEE Transactions on Geoscience and Remote Sensing, 61, 4300718, doi:10.1109/TGRS.2023.3265274.
- Lee, S.-M., and J.-M. Kim, 2023: Estimating summer sea ice thickness from AMSR2 measurements, American Geophysical Union (AGU) Annual Meeting 2023, San Francisco, CA, USA, 11-15 December 2023
- Lee, K., and S.-M. Lee, 2023: Estimating ocean surface wind speed from surface roughness estimated from Advanced Microwave Scanning Radiometer 2 (AMSR2), American Geophysical Union (AGU) Annual Meeting 2023, San Francisco, CA, USA, 11-15 December 2023
- Choi, S., S.-M. Lee, J. Ryu, and E.-J. Kang, 2023: Analysis of size distribution and cloud depth of global light rain for boreal summer from GPM DPR observation, American Geophysical Union (AGU) Annual Meeting 2023, San Francisco, CA, USA, 11-15 December 2023
- Lee, S.-M., and K. Lee, 2023: Development of an algorithm for estimating ocean surface wind speed from passive microwave observation, AERSS annual meeting 2023, Wuhan, China, 16-19 September 2023, invited.
- Shi. H, G. Dybkjaer, S.-M. Lee, S. Singha, F. Baordo, B.-J. Sohn, 2023: Daily snow depth and sea ice thickness obtained from the combined CryoSat-2, AVHRR, and AMSR measurements, IGS Symposium on Sea Ice, Bremerhaven, Germany, 4-9 June 2023
- Lee, S.-M., J.-M. Kim, B.-J. Sohn, S.-W. Kim, H.-C. Kim, H. Shi, and A. Pnyushkov, 2023: Estimating summer sea ice thickness from satellite passive microwave measurements, IGS Symposium on Sea Ice, Bremerhaven, Germany, 4-9 June 2023
- Lee, S.-M., H. Shi, B.-J. Sohn, A. Gasiewski, W. N. Meier, G. Dybkjaer, and S.-W. Kim, 2023: Variability of Arctic sea ice thickness and snow depth on sea ice from satellite passive radiometer measurements, Americal Meteorological Society (AMS) 103rd Annual Meeting, Denver, Colorado, USA, 8-12 January 2023.
- 김도연, 이상무, 2023: 마이크로파 위성 관측 자료를 이용한 눈 밀도(snow density) 산출, 2023년 한국기상학회 가을학술대회, 부산, 2023년 11월 1일-3일.
- 정희성, 이상무, 김주홍, 2023: Landsat-8 관측을 이용한 해빙점유율 자료, 2023년 한국기상학회 가을학술대회, 부산, 2023년 11월 1일-3일.
- 김종민, 김현철, 박정원, 박진구, 서민지, 이상무, 2023: 위성자료를 이용한 북극해 해빙의 용융 시작일(melt onset date)의 향상된 탐지 기법, 2023 한국기상학회 가을학술대회, 부산, 2023년 11월 1일-3일.
- 정인채, 이상무, 하지현, 전형욱, 조영순, 손지영, 2023: 한국형수치예보모델의 버전별 개선에 따른 분석장 및 예보오차 진단, 2023년 한국기상학회 봄학술대회, 부산, 2023년 4월 19일-21일.
- 이경수, 이상무, 2023: 인공위성 수동 마이크로파 관측을 이용한 해수면 거칠기 및 바람 복원, 2023년 한국기상학회 봄학술대회, 부산, 2023년 4월 19일-21일

**2022**

- Kim, J.-M., B.-J. Sohn, S.-M. Lee, H. Shi, Y.-J. Kwon, S.-W. Kim, and H.-C. Kim\*, 2022: The estimation of the total freeboard of Arctic sea ice in winter using passive microwave satellite measurements, Journal of Atmospheric and Oceanic Technology, 39, 1611-1627, doi:10.1175/JTECH-D-21-0105.1.
- Lee, S.-M.\*, and A. J. Gasiewski, 2022: A physically-based two-scale ocean surface emissivity model tuned to WindSat and SSM/I polarimetric brightness temperatures, IEEE Transactions on Geoscience and Remote Sensing, 60, 4205523, doi:10.1109/TGRS.2021.3133852.
- Lee, S.-M., 2022: Estimating ocean surface wind speeds from Advanced Microwave Scanning Radiometer 2 measurements, Asian Conference on Meteorology (ACM) 2022, online, 24 November 2022, invited.
- Lee, S.-M., 2022: Wintertime snow depth and sea ice thickness records over Arctic Ocean from AMSR and AVHRR measurements, IAMAS ECS special conference, online, 11-14 July 2022, invited.
- 이상무, 시호연, 손병주, 이경수, 2022: 적외초분광센서 CrIS, GIIRS를 활용한 대기 온습도 프로파일 산출, 2022년 한국기상학회 가을학술대회, 광주, 2022년 10월 19일-22일.
- 정인채, 이상무, 전형욱, 조영순, 하지현, 2022: 한국형수치예보모델의 자료동화 개선에 따른 예보 오차 진단, 2022년 한국기상학회 가을학술대회, 광주, 2022년 10월 19일-22일.

## 수상과 선정

연구실 소식에 게시된 수상 4건이다. 학회 수상 날짜는 해당 게시물에 적힌 학회 기간이다.[^news]

- 2025년 12월 31일 · 이상무 교수가 기후에너지환경부 장관상을 받았다.
- 2025년 11월 4–7일 · Kwan-gu Baek이 한국기상학회 가을학술대회에서 Best Post Presentation을 받았다.
- 2024년 10월 27–30일 · Minjeong Im이 한국기상학회 가을학술대회에서 Best Post Presentation을 받았다.
- 2024년 9월 13일 · 이상무 교수가 서울대학교 자연과학대학 Research Achievement Award를 받았다.

## 소식

연구실 소식에 게시된 연구 교류 1건이다.[^news]

- 2024년 10월 7–8일 · 이상무 교수가 덴마크 기상연구소에서 Landsat-8 영상으로 해빙 점유율 기준 자료를 구축하는 연구를 소개하고, 연구소 과학자들과 협력하기로 뜻을 모았다.

## 연락과 위치

- 교수 연구실은 서울대학교 501동 420호에 있다. 전화 02-880-4205.[^faculty][^prof]
- 실험실은 서울대학교 501동 403호에 있다. 전화 02-880-4206.[^faculty][^home]
- 주소는 서울특별시 관악구 관악로 1 서울대학교, 우편번호 08826이다.[^faculty][^prof]
[^faculty]: 서울대학교 지구환경과학부 교수 상세, 이상무. <https://sees.snu.ac.kr/research-faculty/faculty/fulltime?mode=view&profidx=83> (관측 2026-12-04).
[^home]: Satellite Meteorology Laboratory, Home의 연구 주제와 실험실 안내. <https://sml.snu.ac.kr/home> (관측 2026-12-04).
[^about]: Satellite Meteorology Laboratory, About Us의 연구 갈래와 구성원 요약. <https://sml.snu.ac.kr/about-us> (관측 2026-12-04).
[^prof]: Satellite Meteorology Laboratory, Professor의 이상무 부교수와 손병주 명예교수. <https://sml.snu.ac.kr/about-us/professor> (관측 2026-12-04).
[^cv]: Satellite Meteorology Laboratory, 이상무 교수 CV. <https://sml.snu.ac.kr/cv> (관측 2026-12-04).
[^staff]: Satellite Meteorology Laboratory, Research Staff. <https://sml.snu.ac.kr/about-us/research-staff> (관측 2026-12-04).
[^students]: Satellite Meteorology Laboratory, Student. <https://sml.snu.ac.kr/about-us/student> (관측 2026-12-04).
[^former]: Satellite Meteorology Laboratory, Former Member. <https://sml.snu.ac.kr/about-us/former-member> (관측 2026-12-04).
[^journal]: Satellite Meteorology Laboratory, Journal Publications. <https://sml.snu.ac.kr/publications/journal-publications> (관측 2026-12-04).
[^talks]: Satellite Meteorology Laboratory, Presentations. <https://sml.snu.ac.kr/publications/presentations> (관측 2026-12-04).
[^seminar]: Satellite Meteorology Laboratory, Lab. Seminar. <https://sml.snu.ac.kr/lab-seminar> (관측 2026-12-04).
[^news]: Satellite Meteorology Laboratory, News. <https://sml.snu.ac.kr/news> (관측 2026-12-04).
[^assim]: Satellite Meteorology Laboratory, About Us의 수치예보·대기질 예측·기후 예측 자료동화 연구. <https://sml.snu.ac.kr/about-us> (관측 2026-12-04).
[^ai]: Satellite Meteorology Laboratory, Home의 인공지능 위성 알고리즘 개발과 About Us의 온습도·해빙·구름 연구. <https://sml.snu.ac.kr/home> 및 <https://sml.snu.ac.kr/about-us> (관측 2026-12-04).
[^p1]: H.-S. Jung, S.-M. Lee, J.-H. Kim, K. Lee, Earth system science data (2025). <https://doi.org/10.5194/essd-17-233-2025> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
[^p2]: K. Lee, S.-M. Lee, J.-S. Kim, IEEE Geoscience and Remote Sensing Letters (2025). <https://doi.org/10.1109/lgrs.2025.3555515> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
[^p3]: J.-S. Kim 외, S.-M. Lee, Geoscience Letters (2025). <https://doi.org/10.1186/s40562-025-00440-3> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
[^p4]: J.-S. Kim 외, S.-M. Lee, Asia-Pacific Journal of Atmospheric Sciences (2026). <https://doi.org/10.1007/s13143-026-00461-8> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
[^p5]: S. Choi, J. Ryu, S.-M. Lee, B.-J. Sohn, Journal of Geophysical Research Atmospheres (2025). <https://doi.org/10.1029/2024jd042434> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
[^p6]: S.-H. Baek 외, S.-M. Lee, Journal of Geophysical Research Atmospheres (2024). <https://doi.org/10.1029/2024jd041671> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
[^p7]: N. M. Nguyen, S.-M. Lee, J. Kim, ISPRS Journal of Photogrammetry and Remote Sensing (2025). <https://doi.org/10.1016/j.isprsjprs.2025.10.031> 초록 기준(OpenAlex 등록 초록). 초록 원문 <https://api.openalex.org/works?per-page=200&page=1&sort=publication_date:desc&select=id,doi,title,publication_year,publication_date,type,primary_location,authorships,abstract_inverted_index&filter=author.id:A5071330722,publication_year:2021-2026> (관측 2026-12-04).
