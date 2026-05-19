# my_ml_kit

scikit-learn 기반의 간단한 머신러닝 실험 자동화 툴킷입니다.

반복되는 ML workflow를 함수 단위로 구조화하여:

- Pipeline 생성
- Cross Validation
- Classification / Regression 평가
- 모델 비교
- Baseline 실험 자동화

등을 빠르게 수행할 수 있도록 설계했습니다.

---

# 주요 기능

## Pipeline 자동 생성

```python
pipe = make_pipe(preprocessor, model)
```

전처리기와 모델을 하나의 Pipeline으로 묶어
데이터 누수(leakage)를 방지합니다.

---

## Classification / Regression 공통 구조

```python
task_type="classification"
task_type="regression"
```

하나의 workflow로:

- 분류 문제
- 회귀 문제

모두 처리 가능합니다.

---

## 모델 후보 자동 반복 실험

```python
run_model_candidates(...)
```

여러 모델 후보를 자동으로 반복 평가합니다.

---

## 결과 비교 자동화

```python
compare_results(results)
```

모델별 성능을 DataFrame 형태로 정리 및 정렬합니다.

---

# Workflow 구조

```text
run_model_candidates()
├── make_pipe()
├── evaluate_model()
│   ├── get_default_scoring()
│   ├── cross_validate()
│   ├── summarize_cv_scores()
│   ├── fit()
│   ├── predict()
│   └── evaluate_test_metrics()
├── compare_results()
└── print_test_report()
```

---

# 사용 예시

## Classification Example

```python
results, trained_pipes, predictions = run_model_candidates(
    models=classification_basic_models,
    preprocessor=preprocessor,
    task_type="classification",
    **data_split
)

display(compare_results(results))
```

---

# 향후 개선 예정

- Train vs Validation Gap 분석
- Overfitting 진단 기능
- Optuna 연동
- Feature Importance Utility
- Ensemble / Stacking 지원

---

# 프로젝트 목표

이 프로젝트는 단순히 모델을 학습시키는 것이 아니라,

```text
반복되는 머신러닝 실험 구조를
재사용 가능하게 만드는 것
```

을 목표로 제작되었습니다.