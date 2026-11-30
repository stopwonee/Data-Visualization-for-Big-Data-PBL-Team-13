# 순열 중요도 기반 특성 축소가 피싱 웹사이트 탐지 성능과 개별 예측에 미치는 영향
> **Effects of Permutation-Importance-Based Feature Reduction on Phishing Website Detection and Individual Predictions**


- **학술대회**: (사)ICT플랫폼학회 학술대회
- **논문 제목**: 순열 중요도 기반 특성 축소가 피싱 웹사이트 탐지 성능과 개별 예측에 미치는 영향 (*Effects of Permutation-Importance-Based Feature Reduction on Phishing Website Detection and Individual Predictions*)
- **저자**: 고다은(1저자), 정지원(2저자), 문지훈(교신저자) · 덕성여자대학교 데이터사이언스학과 (Team 13)
- **Keywords**: `Phishing Website Detection`, `Feature Selection`, `Random Forest`, `SHAP`, `LIME`

---

## 1. 연구 배경 및 문제 정의

- **문제 배경**: 개인정보 및 금융정보를 탈취하는 피싱 웹사이트 탐지를 위해 URL 구조, 도메인, 웹페이지 관련 다수의 특성을 활용한 머신러닝 연구가 활발히 수행되고 있습니다. 그러나 입력 특성 수가 증가한다고 반드시 탐지 성능이 향상되는 것은 아니며, 특성별 예측 기여도에 따라 불필요한 정보가 포함되고 실시간 연산 비용이 커지는 한계가 존재합니다.
- **기존 연구의 한계**: 기존 연구는 특성 선택에 따른 전체 평균 분류 성능 변화 평가에 주로 초점을 맞추어, 특성 축소 과정에서 개별 웹사이트의 예측 결과와 변수 기여도가 어떻게 달라지는지(신규 미탐 발생 vs 기존 오분류 개선)를 함께 분석할 필요가 있습니다.
- **연구 목적**:
  1. 순열 중요도(Permutation Importance) 기반으로 특성을 단계적으로 축소(81개 → 20·10·5개)했을 때 **탐지 성능(Accuracy, Precision, Recall, F1) 및 교차검증 변동성**을 평가합니다.
  2. **혼동행렬(Confusion Matrix)과 URL별 예측 변화**를 비교하여 신규 미탐(New FN)과 기존 미탐의 개선(Recovered FN) 양상을 정량적으로 규명합니다.
  3. **SHAP 및 LIME** 기반 설명 가능 인공지능(XAI) 기법을 통해 개별 개선 사례(Case 1~3)의 피싱 예측확률 변화와 주요 특성의 기여도 변화를 해석합니다.

---

## 2. 데이터 및 전처리 (`data/`)

- **데이터셋 파일**: `data/dataset_B_05_2020.csv`
- **데이터 출처**: A. Hannousse and S. Yahiouche, *"Web page phishing detection,"* Mendeley Data, Version 3, 2021 (`https://doi.org/10.17632/c2gw7fy2j4.3`)
- **데이터 구성 및 전처리**:
  - **원본 데이터**: 총 **11,430건**의 웹사이트 URL, **89개** 열 (`url`, 87개 URL·구조·도메인·웹페이지 특성, 정답 라벨 `status`: `legitimate` 5,715건 / `phishing` 5,715건)
  - **중복 URL 제거**: 동일 URL을 분석 단위로 일치시키기 위해 중복 URL 1건(첫 번째 행 유지) 제외
  - **상수 특성 제거**: 모든 행에서 단일 값만 가져 분류에 기여하지 않는 6개 특성(`nb_or`, `ratio_nullHyperlinks`, `ratio_intRedirection`, `ratio_intErrors`, `submit_email`, `sfh`) 제외
  - **최종 분석 데이터**: 총 **11,429건** 고유 URL, **81개** 입력 특성 (`legitimate`: 5,715건, `phishing`: 5,714건)

---

## 3. 연구 방법 및 파이프라인 (`code/`)

전체 분석·실험·표·시각화 코드는 `code/data-viz-phishing-detection.ipynb`에 단계별로 구현되어 있습니다.

1. **데이터 분할 (Stratified Split)**:
   - 전체 11,429건을 **개발 데이터(80%, 9,143건: 학습 60% + 검증 20%)**와 **최종 테스트 데이터(20%, 2,286건)**로 층화 분할(`random_state=42`)
2. **탐지 모델 및 순열 중요도 기반 특성 축소**:
   - 다수 특성 간 비선형적 관계와 상호작용 학습을 위해 **랜덤 포레스트(`RandomForestClassifier(n_estimators=300, random_state=42)`)** 구축
   - F1 점수 기준 순열 중요도(`n_repeats=10`)를 산출하고, 중요도 순위에 따라 상위 **20개, 10개, 5개** 특성을 선정하여 **81개 전체 특성 모델**과 비교
3. **5-Fold 교차검증 (Nested-style 5-Fold CV)**:
   - 각 Fold의 바깥쪽 학습 데이터를 다시 내부 학습(80%)/내부 검증(20%)으로 분할해 특성 순위를 산출하고, 바깥쪽 검증 데이터에서 4개 모델의 평균 성능과 표준편차를 평가
4. **혼동행렬·오분류 변화 및 XAI(SHAP·LIME) 해석**:
   - 독립된 테스트셋(2,286건)에서 4개 모델의 혼동행렬 및 URL별 예측 변화(신규 미탐 vs 개선 사례) 분석
   - 81개 모델에서 정상으로 오분류되었으나 20개 모델에서 피싱으로 올바르게 개선된 3개 사례를 선정해 **LIME**(국소 설명모형 적합도 $R^2$ 검증) 및 **SHAP**(특성별 기여 방향·크기 변화) 심층 분석

---

## 4. 주요 실험 결과 (`visualization/`)

### ① 순열 중요도 및 5-Fold 교차검증 탐지 성능 비교
- **핵심 상위 특성**: 5개 Fold 모두에서 상위 20위 안에 일관되게 포함된 핵심 특성은 `google_index`, `page_rank`, `web_traffic`, `nb_hyperlinks`, `domain_age`, `nb_www`, `phish_hints` 등 7개입니다.
- **특성 축소 균형점**: **20개 특성 모델**은 전체 특성의 **75.3%를 축소**하고도 81개 전체 특성 모델과 평균 F1 점수 차이가 약 **0.32%p**에 불과하며(Fold 3 기준 0.10%p), 교차검증 표준편차(`0.0045`) 역시 81개 모델(`0.0046`)과 유사한 안정성을 유지했습니다. 반면 5개 특성 모델은 표준편차가 `0.0085`로 커져 분할에 따른 변동성이 크게 나타났습니다.

| 모델 구분 | 특성 축소율 | Accuracy (Mean ± SD) | Precision (Mean ± SD) | Recall (Mean ± SD) | F1 Score (Mean ± SD) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **81개 특성 (전체)** | 기준 (0%) | 0.9654 ± 0.0046 | 0.9653 ± 0.0059 | 0.9657 ± 0.0074 | **0.9654 ± 0.0046** |
| **20개 특성 (최적 균형)** | **75.3% ↓** | 0.9622 ± 0.0045 | 0.9604 ± 0.0058 | 0.9641 ± 0.0062 | **0.9622 ± 0.0045** |
| **10개 특성** | 87.7% ↓ | 0.9545 ± 0.0032 | 0.9523 ± 0.0027 | 0.9569 ± 0.0049 | 0.9546 ± 0.0032 |
| **5개 특성** | 93.8% ↓ | 0.9374 ± 0.0083 | 0.9340 ± 0.0065 | 0.9414 ± 0.0137 | 0.9376 ± 0.0085 |

### ② 혼동행렬(Confusion Matrix) 및 미탐(FN) 변화 분석
- **81개 특성**: 정상 1,102 / FP 41 / **FN 42** / 피싱 1,101
- **20개 특성**: 정상 1,102 / FP 41 / **FN 45** / 피싱 1,098 (81개 대비 **신규 미탐 6건**, **기존 미탐 개선 3건**)
- **10개 특성**: 정상 1,094 / FP 49 / **FN 46** / 피싱 1,097 (81개 대비 **신규 미탐 11건**, **기존 미탐 개선 7건**)
- **5개 특성**: 정상 1,069 / FP 74 / **FN 62** / 피싱 1,081 (81개 대비 **신규 미탐 29건**, **기존 미탐 개선 9건**)
- 과도한 특성 축소(10개·5개)는 피싱 미탐 증가로 이어지는 반면, **20개 특성 모델**은 신규 미탐 발생이 가장 적어 경량화와 보안성 사이의 최적 균형을 보였습니다.

### ③ SHAP 및 LIME 기반 개별 예측 기여도 분석
- **LIME 국소 설명 적합도**: 평균 $R^2$가 81개 모델 `0.4003`, 20개 모델 `0.4637`로 나타나 LIME은 보조 해석에 활용하고, 구체적 기여도 변화는 SHAP을 중심으로 분석했습니다.
- **SHAP 기여도 변화(20개 − 81개 특성)**: 개선된 3개 피싱 사례에서 **`nb_www`**와 **`nb_hyperlinks`**가 공통적으로 피싱 예측 방향 기여도가 증가했으며(평균 기여도 변화량 각각 **+0.0347**, **+0.0290**), 세 사례의 평균 피싱 예측확률은 **0.4485 → 0.5800**으로 상승했습니다. 반면 `page_rank`, `safe_anchor`, `length_hostname` 등은 사례별로 기여 방향과 크기가 다르게 나타났습니다.

### ④ 시각화 및 학회 발표자료 목록 (`visualization/`)
- `top20_feature_importance_burgundy.png`: 랜덤 포레스트의 순열 중요도 기반 주요 특성 비교 (논문 그림 1)
- `model_performance_comparison.png`: 특성 수에 따른 5-Fold 교차검증 탐지 성능 비교 (논문 그림 2)
- `confusion_matrix_comparison.png`: 특성 수에 따른 피싱 웹사이트 탐지 모델의 혼동행렬 비교 (논문 그림 3)
- `fn_changes_comparison.png`: 전체 특성 모델 대비 특성 축소 모델의 신규 미탐 및 기존 미탐 개선 사례 비교 (논문 그림 4)
- `case001_SHAP_contribution_change.png`: Case 1 (`http://attys.yolasite.com/`) SHAP 기여도 변화 (논문 그림 5(a))
- `case002_SHAP_contribution_change.png`: Case 2 (`chserviceemployeedesk.moonfruit.com`) SHAP 기여도 변화 (논문 그림 5(b))
- `case003_SHAP_contribution_change.png`: Case 3 (`http://tny.im/a6p~`) SHAP 기여도 변화 (논문 그림 5(c))
- *[학회 발표자료 PDF 파일 수정 완료 후 업로드하겠습니다!]*

---

## 5. 디렉터리 구조

```text
Data-Visualization-for-Big-Data-PBL-Team-13/
├── README.md                                      # 연구 배경, 방법, 결과, 실행 가이드
├── data/
│   └── dataset_B_05_2020.csv                      # Mendeley 피싱 웹사이트 데이터셋 (11,430 × 89)
├── code/
│   └── data-viz-phishing-detection.ipynb          # 전처리, 5-Fold CV, 혼동행렬, LIME·SHAP 전체 코드
└── visualization/
    ├── top20_feature_importance_burgundy.png      # 그림 1: 상위 20개 순열 중요도
    ├── model_performance_comparison.png           # 그림 2: 5-Fold 교차검증 성능 비교
    ├── confusion_matrix_comparison.png            # 그림 3: 모델별 혼동행렬 비교
    ├── fn_changes_comparison.png                  # 그림 4: 신규 미탐 및 개선 사례 비교
    ├── case001_SHAP_contribution_change.png       # 그림 5(a): Case 1 SHAP 기여도 변화
    ├── case002_SHAP_contribution_change.png       # 그림 5(b): Case 2 SHAP 기여도 변화
    ├── case003_SHAP_contribution_change.png       # 그림 5(c): Case 3 SHAP 기여도 변화
    └── [학회발표자료].pdf                          # (사)ICT플랫폼학회 학술대회 발표자료 PDF 
