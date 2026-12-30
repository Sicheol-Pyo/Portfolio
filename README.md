# 표시철 | 임상 데이터 품질 관리 · 헬스케어 AI·AX 솔루션 기획

**[웹 포트폴리오 보기](https://sicheol-pyo.github.io/Portfolio/)** · [English portfolio](https://sicheol-pyo.github.io/Portfolio/en.html)

**임상연구 8년 · 임상 데이터 관리 6년 6개월 · 연구 39건 · 국가 R&D 과제 2건**

간호학을 전공하고 병원과 임상시험수탁기관에서 연구 데이터를 수집·검증했습니다. 연구자와 오류의 원인을 찾고, 서로 다른 시스템에서 같은 기준으로 정보를 기록할 수 있도록 조율했습니다. 지금은 이 경험을 바탕으로 AI가 처리한 결과를 사람이 언제, 어떻게 확인해야 하는지 설계합니다.

[프로젝트](#프로젝트) · [임상 경력](#임상-경력) · [분석 도구와 학습](#분석-도구와-학습) · [이메일](mailto:gogumagoon@naver.com)

## 프로젝트

| 프로젝트 | 내가 맡은 일 | 살펴볼 내용 |
|---|---|---|
| [모두의 건강검진](#모두의-건강검진) | 분석 설계와 모델 결과 검토 | BMI만 쓸 때와 검진 전 정보 7개를 쓸 때의 차이 |
| [실손보험 5세대 전환 분석](#실손보험-5세대-전환-분석) | 데이터·모델링 점검, 시스템 검토 | 의료비 지출, 청구, 보험금 수령을 구분한 이유 |
| [질병관리청 민원 분류](https://github.com/Sicheol-Pyo/Aiffel_Project_4) | 로컬 LLM 실행 설계와 분류 화면 구현 | 재검토 후 일치율이 같아도 개별 판정이 달라진 사례 |
| [스타벅스 오퍼 분석](https://github.com/Sicheol-Pyo/Aiffel_Project_2) | 팀장 · 가설 검증, 대시보드 설계, 발표 | [오퍼 유형별 대시보드](https://sicheol-pyo.github.io/Aiffel_Project_2/starbucks_offer_dashboard.html) |
| [궁·능 관람객 예측](https://github.com/Sicheol-Pyo/Aiffel_Project_3) | 전처리, 예측 변수 설계, 발표 | [인력 배치 비용 시뮬레이션](https://github.com/Sicheol-Pyo/Aiffel_Project_3/blob/main/outputs/final_operational_delivery/tables/07_fva_cost_comparison.csv) |
| [서울시 요식업 폐업률](https://github.com/Sicheol-Pyo/Aiffel_Project_1) | 팀장 · 상권 유형과 자치구별 분석 | 예측력이 낮을 때 모니터링 기준을 제안한 과정 |
| [2026 빅콘테스트](#기후위기에-흔들리지-않는-서울-생활상권) | 공간 분석, 위험 분류, 3D 지도, 정책 제안 | 서울 상권의 침수 노출과 현장 점검 우선순위 |

### AIFFEL 최종 프로젝트

**Project Final · 팀 프로젝트 · 2026년 12월 기준 발표 준비 중**

건강검진과 실손보험을 주제로, 분석 대상과 평가 기준을 바꿀 때 결과의 의미가 어떻게 달라지는지 검토했습니다. 두 과제의 근거 자료를 조사하고 팀 보고서와 발표자료 초안을 준비하고 있습니다.

#### 모두의 건강검진

**검진 전에 알 수 있는 정보로 검사 이상 소견을 어느 정도 구별할 수 있을까?**

팀은 국민건강보험공단의 2023년 건강검진 자료에서 BMI 단독 모형과 연령대·성별·신장·체중·허리둘레·흡연·음주 정보를 쓰는 모형을 비교했습니다. 저는 추가 분석 설계와 모델링 결과를 검토하고, 대시보드에서 검사별 평가 대상과 비교 기준이 드러나는지 점검했습니다.

연령대와 성별, 체격, 생활 습관을 더할 때 혈당·혈압·간기능·지질의 이상 소견을 구별하는 능력이 어떻게 달라지는지 평가했습니다. 입력 항목을 늘려 얻는 성능과 정보를 입력하는 사람의 부담도 함께 검토했습니다.

수검자 자료에서 관찰한 결과입니다. 미수검자의 검진 참여를 높이는 효과나 개인의 질병을 진단하는 성능은 평가하지 않았습니다. 지질은 관련 검사를 받은 사람만 분석했습니다.

#### 실손보험 5세대 전환 분석

**보험료가 줄어드는 만큼 보장도 달라진다면 무엇을 비교해야 할까?**

팀은 한국의료패널 자료에서 초기 1·2세대 실손보험 가입자의 의료비 지출, 청구, 보험금 수령을 구분했습니다. 저는 데이터와 모델링 결과를 점검하고 보험료 할인 중과 종료 후의 비교 화면, 용어와 계산 흐름을 검토했습니다.

의료비를 지출한 사람이 모두 보험금을 청구하거나 수령하지는 않습니다. 팀은 다음 해 보험금 수령 여부와 수령액을 나눠 모델링하고, 할인 기간별로 보험료 절감액과 예상 보장 축소액을 비교했습니다.

대표 약관과 가정을 적용한 교육용 시나리오입니다. 개인별 전환 권고나 실제 계약의 보장액으로 해석할 수 없습니다.

### 질병관리청 민원 분류와 결과 검증

**전체 일치율은 같았지만 22건의 판정이 달라졌습니다.**

17,642통화의 민원 상담을 분석한 학습 프로젝트입니다. 저는 통화 원문을 외부에 보내지 않는 환경을 가정해 로컬 LLM 실행 방식을 비교하고, PC 사양에 맞는 설정을 선택하는 분류 화면을 구현했습니다.

팀은 AI가 작성한 평가 라벨 초안을 그대로 수용한 사례를 발견했습니다. 144건을 초안 없이 다시 검토해 31건의 세부 코드를 고쳤습니다. BERTopic의 분류 결과와 일치하던 11건이 불일치로, 불일치하던 11건이 일치로 바뀌었습니다. 전체 지표만 보면 놓치기 쉬운 변화였습니다.

| 신규 표본 150건의 평가 기준 | 일치 결과 |
|---|---:|
| 코드가 배정된 138건의 세부 코드 | 107건 · **77.5%** |
| 같은 138건의 대분류 | 128건 · **92.8%** |
| 미배정 12건도 불일치로 포함한 세부 코드 | 107건 · **71.3%** |

세부 코드 일치율의 95% 신뢰구간은 69.9~83.7%로 하한이 목표 70%에 미달했습니다. 한 사람이 라벨을 작성했고 이전에 초안을 본 적이 있어 독립적인 정답으로 보기 어렵습니다. 로컬 LLM과 결합한 성능은 별도 검증이 필요합니다.

[재라벨링 검증표](https://github.com/Sicheol-Pyo/Aiffel_Project_4/blob/main/01_Project_4/06_validation/reports/06_validation_04_eval.md?plain=1#L189-L204) · [LLM 단독 시험](https://github.com/Sicheol-Pyo/Aiffel_Project_4/blob/main/01_Project_4/04_llm/04_handoff_bertopic.md?plain=1#L112-L122) · [화면 점검 기록](https://github.com/Sicheol-Pyo/Aiffel_Project_4/blob/main/01_Project_4/04_llm/screenshots/program_ui_20261106/README.md)

### 고객 행동과 운영 데이터 분석

<details>
<summary><strong>스타벅스 오퍼 76,277건에서 발송과 열람을 구분한 이유</strong></summary>

팀장으로 가설과 지표를 정리하고 통계 검증, 대시보드 설계와 발표를 맡았습니다. 17,000명의 프로모션 시뮬레이션 로그에서 가설 12개를 검토했습니다.

| 유형 | 발송 대비 전체 완료율(상환율) | 열람 후 완료율 |
|---|---:|---:|
| Discount | 58.6% | 58.7% |
| BOGO | 51.4% | 43.8% |

두 유형의 완료 33,579건 중 8,649건은 열람 기록 없이 발생했습니다. 완료를 모두 프로모션 효과로 해석하기 어려워 오퍼 유형과 메시지를 바꿔 비교하는 A/B 테스트를 제안했습니다.

[대시보드 열기](https://sicheol-pyo.github.io/Aiffel_Project_2/starbucks_offer_dashboard.html) · [가설별 결과](https://github.com/Sicheol-Pyo/Aiffel_Project_2)

</details>

<details>
<summary><strong>궁·능 23곳의 방문객 예측과 인력 배치 비용 비교</strong></summary>

14일 앞 방문객을 예측하기 위해 공휴일·무료개방 정보를 설계하고 전처리와 최종 발표를 맡았습니다. 팀은 2025년 27개 시점에서 14개 모델을 비교했습니다. Chronos-2에 공휴일·무료개방 정보를 추가하니 예측 오차(WAPE)가 33.57%에서 29.35%로 낮아졌습니다.

부족한 인력의 비용을 남는 인력의 4배로 가정했습니다. 직전 7일 평균을 그대로 쓰던 기준에서 모델과 배치 방식을 함께 바꾸면 **모의 비용은 15.66억 원에서 8.58억 원으로 45.2% 감소**했습니다. 양쪽에 같은 80분위수(q80) 기준을 적용하고 모델만 바꿨을 때의 차이는 **35.6%**였습니다. 실제 근무표와 인건비는 운영 조건에 따라 달라집니다.

[모델과 배치 기준별 비교표](https://github.com/Sicheol-Pyo/Aiffel_Project_3/blob/main/outputs/final_operational_delivery/tables/07_fva_cost_comparison.csv)

</details>

<details>
<summary><strong>서울 요식업의 폐업률 예측과 소규모 상권 모니터링</strong></summary>

팀장으로 일정을 관리하고 25개 자치구·10개 업종의 상권별 폐업률을 분석했습니다. 6개 모델 중 통합 선형회귀의 RMSE가 가장 낮았지만 홀드아웃 R²는 0.016에 그쳤습니다. 점포 수가 적으면 몇 건의 폐업으로도 비율이 크게 변해, 30개 미만 상권은 별도 모니터링을 제안했습니다.

[통계 검정과 모델 비교](https://github.com/Sicheol-Pyo/Aiffel_Project_1)

</details>

### 기후위기에 흔들리지 않는 서울 생활상권

**2026 빅콘테스트 · AI데이터 분석 분야 참가작**

기상·소비·상권 자료를 결합해 위험 분류 모델과 3D 침수지도를 만들고 정책을 제안했습니다. 강남구와 춘천시 자료를 시간순으로 평가했을 때 기상 정보를 추가한 모형의 ROC-AUC는 0.629에서 0.672로 높아졌습니다. 강수 시간대 위험을 낮게 추정하는 경향이 있어 점검 순위를 정하는 참고 자료로 한정했습니다.

| 서울 현장 점검 후보를 좁힌 과정 | 상권 수 |
|---|---:|
| 서울 전체 상권 | 1,568 |
| 2022~2025년 침수흔적이 있는 상권 | 798 |
| 노출·민감도·영향 규모를 종합한 우선점검 후보 | **160** |

상인 건강안전망, 의료동행 모빌리티, 이동식 차수체계를 제안했습니다. 점검 후보는 법정 위험등급과 구별됩니다. 대회 제공 자료와 분석 코드는 공개하지 않습니다.

## 임상 경력

간호학 학사 · 간호사 면허(2014) · Certified MedDRA Coder(2023)

| 기간 | 기관 | 역할 |
|:---:|---|---|
| 2024.01 ~ 2026.05 | DreamCIS | CDA (Clinical Data Associate, 2024.01 ~) · CDPL (Clinical Data Project Leader, 2024.12 ~) |
| 2019.11 ~ 2023.11 | PROCURATIO | CDM (Clinical Data Manager) |
| 2018.02 ~ 2019.10 | 서울아산병원 | CRC (Clinical Research Coordinator) |

서울아산병원에서 1년 9개월간 임상시험을 지원했습니다. 이후 임상 데이터를 관리하며 여러 연구의 일정, 품질, 위험을 조율하는 프로젝트 리더 역할까지 맡았습니다.

### 국가 R&D 참여 과제

PROCURATIO 재직 중 참여연구원으로 수행한 업무입니다.

- [뇌질환 코호트 연계활용을 위한 임상연구 DB 표준화 연구](https://scienceon.kisti.re.kr/srch/selectPORSrchReport.do?cn=TRKO202300014605) · 삼성서울병원, 질병관리청(2022) — 데이터 수집·저장 구조를 관리하고 통계 분석에 앞서 데이터 품질을 점검했습니다.
- [이상반응 관리 솔루션 프로케어노트](https://scienceon.kisti.re.kr/srch/selectPORSrchReport.do?cn=TRKO202300025206) · 프로큐라티오, 중소벤처기업부(2020~2021) — 이상반응 데이터를 전자증례기록서(eCRF)에 연동하기 위한 DB 관리와 품질 검증을 맡았습니다.

<details>
<summary><strong>임상연구 39건의 유형 및 전문 교육</strong></summary>

| 유형 | 건수 |
|---|:---:|
| 연구자 주도 임상시험 (IIT) | 17 |
| 시판 후 조사 (PMS) | 9 |
| 의뢰자 주도 임상연구 (SIT) — 레지스트리 · NGS · 체외진단기기 등 | 5 |
| 1상 · 1/2상 | 4 |
| 2상 | 3 |
| 관찰연구 (OS) | 1 |

- **영역:** 종양(폐암 중심, 간암 · 전립선암 포함) · 심혈관 · 대사(고혈압 · 이상지질혈증 · 당뇨 · GLP-1) · 희귀질환 · 신경계(파킨슨병 등) · 골다공증 · 체외진단기기 · 디지털 헬스케어

| 분야 | 내용 |
|---|---|
| 의료 용어 표준 | MedDRA 코딩 기초 · 심화 · 투약 오류 코딩 · SMQ (MSSO, 2022~2023) |
| 데이터 관리 · 표준 | 데이터 관리 기초 · 심화 (LSK Global PS), 중급 과정 (KONECT), CDISC Korea Summit (2019) |
| 통계 | 임상시험 생물통계 기초 (16시간, KONECT, 2021) |
| 임상시험 품질 · 규정 | GCP 교육 (CRC 과정 · 보수교육), 의료기기 임상시험 프로젝트 과정, 체외 모니터링요원 과정 |
| 프로젝트 관리 | 신임 PM 과정 (2025), 임상시험 프로젝트 품질 · 리스크 관리 (KONECT, 2025) |

</details>

## 분석 도구와 학습

AIFFEL 데이터인텔리전스 1기에서 Python과 SQL을 활용한 분석, 통계 검정, 모델 평가와 시각화를 학습했습니다. [학습 노트와 보고서](https://github.com/Sicheol-Pyo/ai-data-bootcamp)

**AI 에이전트 활용** · Claude Code와 Codex에 작업 목적, 입력 범위, 검증 기준을 먼저 전달했습니다. 민원 프로젝트에서는 정제 이후 단계를 팀 내부에서 재실행해 토픽과 코드 배정을 대조했습니다. 빅콘테스트에서는 분석 스크립트 약 40개와 데이터 사전, 실행 가이드를 정리하고 제출 전 원본 값과 산출표를 확인했습니다. 공개 저장소에서는 민원 원문과 공용 실행 도구를 제외한 [코드와 내부 대조 기록](https://github.com/Sicheol-Pyo/Aiffel_Project_4/blob/main/01_Project_4/07_pipeline/07_handoff_pipeline.md)을 볼 수 있습니다.

<details>
<summary><strong>기술 스택과 AI 교육 이수 내역</strong></summary>

| 영역 | 도구 · 기법 |
|---|---|
| 언어 · 환경 | `Python` · `SQL` · `Jupyter Notebook` · `Git / GitHub` |
| 데이터 처리 | `pandas` · `numpy` · `Polars` · 청크 처리 · 데이터 랭글링 |
| 수집 | `requests` · `BeautifulSoup` · `Selenium` · 윤리적 크롤링 |
| 시각화 | `matplotlib` · `seaborn` · `Plotly` · HTML 인터랙티브 대시보드 |
| 통계 | 가설검정 · Kruskal-Wallis / Dunn · 로지스틱 회귀 · 카이제곱 · 신뢰구간 · A/B 테스트 · 부트스트랩 · 베이즈 · GLM · MCMC |
| 머신러닝 | 선형 · 로지스틱 회귀 · 의사결정나무 · RandomForest · XGBoost · 군집화 · 차원축소 · SHAP |
| 시계열 | ARIMA · SARIMA · `Chronos-2` · 순차 백테스트 · split conformal |
| 텍스트 · LLM | `BERTopic` · `KURE-v1` 임베딩 · 로컬 LLM(`llama.cpp`) |
| 공간분석 · 지도 | `shapely` · `pyproj` · `pyshp` · 침수도형 × 상권 중첩 · `deck.gl` 인터랙티브 3D 지도 |
| AI 에이전트 | `Claude Code` · `Codex` 등 AI 코딩 에이전트 활용 · 작업 기준 문서 · 단계별 검증 |

| 인증 | 발급 기관 | 발급일 | 확인 |
|---|---|:---:|---|
| **Apply AI at Work** — Pathway Completion Certificate *(3개 과정 평가 각 80% 이상 통과)* | OpenAI Academy | 2026.12 | Credential ID `203005670` (유효 ~2027.06) |
| **Claude Code in Action** — Course Completion Badge | Claude Academy (Anthropic) | 2026.12 | [검증 링크](https://academy.claude.com/verify/35249735e1582571e2adb084b8bf5943) |
| **Claude Code 101** — Course Completion Badge | Claude Academy (Anthropic) | 2026.12 | [검증 링크](https://academy.claude.com/verify/ff4b666af6de23f4cf8e67fe23e91233) |
| **Claude 101** — Course Completion Badge | Claude Academy (Anthropic) | 2026.12 | [검증 링크](https://academy.claude.com/verify/bbe74f54a2016c734eef5c62dcff3023) |

</details>

---

[GitHub @Sicheol-Pyo](https://github.com/Sicheol-Pyo) · [gogumagoon@naver.com](mailto:gogumagoon@naver.com)
