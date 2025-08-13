# House Prices: Advanced Regression Techniques

## 개요
- **목표:** Ames, Iowa의 주택 특성 데이터를 기반으로 주택의 최종 판매가격(**SalePrice**)을 예측하는 회귀 모델 구현
- **대회 링크:** [Kaggle Competition](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)
- **알고리즘 예시:** Ridge, Lasso, RF 등
- **핵심 포인트:**
  - 결측치 처리
  - 범주형/수치형 변수 전처리(one-hot-incoding, Scaling)
  - 변수의 분포도에 따른 전처리(왜도, 첨도)
  - 회귀 모델 학습 및 성능 비교

## 데이터 구성
### 1. train.csv
- 학습 데이터셋
- 총 **1460개 행**과 **81개 컬럼**
- **Target 변수:** `SalePrice` (주택 최종 판매 가격, 단위: USD)

### 2. test.csv
- 테스트 데이터셋
- 총 **1459개 행**과 **80개 컬럼**
- `SalePrice` 없음 (제출 시 예측해야 함)

### 3. sample_submission.csv
- 제출 양식
- `Id`, `SalePrice` 컬럼 포함
- 예측 결과를 `SalePrice`에 채워 제출

## 분석 과정
1. 데이터 로드 및 결측치 파악
2. 범주형/수치형 변수 분리
3. EDA (시각화, 분포 확인)
4. 로그 변환 및 이상치 처리
5. 범주형 인코딩 (One-Hot Encoding 등)
6. 모델 학습 및 튜닝
7. 성능평가 (RMSE, R²)
8. 제출 파일 생성 (`submission_baseline`)

## 실행 방법
1. `House_Price_Prediction.ipynb` 실행

## 프로젝트 파일 구조
ADVERTISING/  
├─ data/  
├─ utils/  
├─ .gitattributes  
├─ .gitignore  
├─ House_Price_Prediction.ipynb  
├─ README.md  
├─ requirements.txt  
└─ submission_baseline.csv  

## 결과물
submission_baseline.csv