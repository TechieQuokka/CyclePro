# CyclePro 🚴‍♂️

사이클링 훈련 데이터 분석 및 FTP(Functional Threshold Power) 예측을 위한 머신러닝 시스템

## 📋 프로젝트 개요

CyclePro는 사이클리스트의 훈련 데이터를 분석하고, 머신러닝을 활용하여 미래의 FTP를 예측하는 시스템입니다. 훈련 부하, 체력 변화, 피로도 등을 종합적으로 분석하여 최적의 훈련 권장사항을 제공합니다.

## ✨ 주요 기능

### 1. 훈련 데이터 생성 및 분석
- 180일간의 사이클링 훈련 데이터 시뮬레이션
- 4가지 라이딩 타입: Recovery(회복), Endurance(지구력), Interval(인터벌), Race(레이스)
- 주요 지표: 파워, 심박수, TSS, 거리, 속도 등

### 2. 시계열 특성 분석
- **CTL (Chronic Training Load)**: 장기 체력 지표 (42일 지수이동평균)
- **ATL (Acute Training Load)**: 단기 피로 지표 (7일 지수이동평균)
- **TSB (Training Stress Balance)**: 현재 컨디션 (CTL - ATL)
- 7일/14일/28일 이동평균 TSS 분석

### 3. 데이터 시각화 (6개 그래프)
1. **FTP 변화 추이**: 시간에 따른 체력 발전 과정
2. **TSS 추이**: 훈련 부하 패턴 및 7일 평균
3. **CTL/ATL/TSB 분석**: 체력, 피로, 컨디션의 균형
4. **파워 vs 심박수**: 심폐 효율성 변화
5. **라이딩 타입 분포**: 훈련 구성 비율
6. **주간 TSS 합계**: 주간 훈련량 추이

### 4. 머신러닝 모델 (3가지)
- **Linear Regression**: 선형 회귀 모델로 각 특성의 영향력 분석
- **Random Forest**: 비선형 관계 포착 및 특성 중요도 분석
- **Gradient Boosting**: 최고 수준의 예측 정확도
- 자동 최적 모델 선택 및 미래 FTP 예측

### 5. 종합 훈련 권장사항
- TSB 수준에 따른 맞춤형 훈련 가이드
- 현재 컨디션 기반 다음 주 훈련 계획
- 과훈련 경고 및 회복 권장사항

## 🛠️ 기술 스택

- **Python 3.x**
- **데이터 분석**: NumPy, Pandas
- **시각화**: Matplotlib, Seaborn
- **머신러닝**: scikit-learn
  - RandomForestRegressor
  - GradientBoostingRegressor
  - LinearRegression
- **전처리**: StandardScaler
- **평가 지표**: MAE, RMSE, R² Score

## 📊 주요 지표 설명

### FTP (Functional Threshold Power)
1시간 동안 유지할 수 있는 최대 파워로, 사이클리스트의 체력을 나타내는 핵심 지표입니다.

### TSS (Training Stress Score)
각 라이딩의 훈련 부하를 정량화한 점수입니다. 강도와 시간을 모두 고려하여 계산됩니다.

**주간 TSS 가이드라인:**
- 초보자: 100-300
- 중급자: 300-600
- 상급자: 600-1000
- 프로: 1000+

### TSB (Training Stress Balance)
현재 컨디션을 나타내는 지표입니다:
- **TSB > 15**: 레이스 준비 완료
- **TSB 5~15**: 고강도 훈련 적기
- **TSB -5~5**: 일반 훈련 지속
- **TSB -15~-5**: 회복 주간 권장
- **TSB < -15**: 즉시 휴식 필요

## 🚀 사용 방법

### 설치

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 실행

Jupyter Notebook 또는 Jupyter Lab에서 [main.ipynb](main.ipynb)를 열어 실행하세요.

```bash
jupyter notebook main.ipynb
```

## 📈 모델 성능

프로젝트는 3가지 머신러닝 모델을 비교하고 최적의 모델을 자동으로 선택합니다:

- **Linear Regression**: 해석이 쉽고 빠른 학습 속도
- **Random Forest**: 비선형 관계 포착 및 과적합 방지
- **Gradient Boosting**: 최고 수준의 정확도

각 모델의 성능은 R² Score, MAE, RMSE로 평가되며, 가장 높은 R² Score를 가진 모델이 최종 예측에 사용됩니다.

## 📝 출력 예시

프로그램은 각 분석 단계마다 다음과 같은 정보를 제공합니다:

- 현재 상태 분석 및 수치
- 변화 추이 및 개선율
- 상세한 평가 및 해석
- 구체적인 훈련 권장사항
- 주의사항 및 팁

## 🔮 미래 FTP 예측

최적 모델을 사용하여 현재 훈련 데이터를 기반으로 미래의 FTP를 예측하고, 다음과 같은 평가를 제공합니다:

- 현재 FTP vs 예측 FTP
- 예상 변화량 (W 단위)
- 체력 향상/유지/감소 평가
- 권장 조치사항

## 🤝 기여

이슈 및 풀 리퀘스트는 언제나 환영합니다!

## 📄 라이선스

이 프로젝트는 자유롭게 사용 가능합니다.

## 📧 문의

프로젝트에 대한 질문이나 제안사항이 있으시면 이슈를 생성해 주세요.

---

**CyclePro** - 데이터 기반의 스마트한 사이클링 훈련 🚴‍♂️💨
