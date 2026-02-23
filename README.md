# 🎮 Mobile Game User Churn Prediction & Segmentation
> **"데이터로 증명한 매출의 비밀: '은퇴한 (Retired Pros)'를 깨워라"**

## 1. Project Overview
모바일 게임 시장에서 신규 유저 유치 비용(UA Cost)은 기존 유저 유지 비용보다 훨씬 높습니다. 본 프로젝트는 **Mobile In-App Purchase 데이터**를 활용하여 유저를 세분화(Segmentation)하고, 머신러닝을 통해 **이탈 가능성이 높은 유저를 조기에 예측**하여 맞춤형 리텐션 전략을 제안하는 것을 목표로 합니다.

* **진행 기간:** 2026.01.05 ~ 2026.01.30 (약 4주)
* **사용 언어:** Python (Pandas, Numpy, Seaborn, Scikit-learn, XGBoost)
* **주요 역할:** 데이터 전처리, RFM 기반 유저 등급 설계(Tier System), 이탈 예측 모델링, 비즈니스 액션 도출

## 2. Business Problem & Solution
* **Problem:** 획일적인 마케팅으로는 고과금 유저의 이탈을 막을 수 없으며, 이미 이탈한 뒤에는 되돌리기 어렵습니다.
* **Solution:**
    1.  **RFM 분석 & 게이미피케이션:** 유저를 'Grand Master'부터 'Unranked'까지 8단계 티어로 구분하여 직관적인 상태 정의.
    2.  **Churn Prediction:** 접속 횟수와 구매 패턴을 분석해 '이탈 위험군(Silver Tier)'으로 강등될 유저를 사전 예측.

## 3. Workflow
1.  **Preprocessing:** 결측치 처리(비구매자 로직), 로그 변환(매출 분포 보정), 파생 변수 생성.
2.  **EDA & Segmentation:** RFM 기법을 게임 랭크 시스템에 접목하여 8개 클러스터 생성.
3.  **Modeling:** XGBoost 기반의 이탈 예측 분류 모델(Binary Classification) 구축.
4.  **Evaluation:** Feature Importance 분석을 통한 핵심 이탈 요인 발굴 및 비즈니스 전략 수립.

## 4. Key Analysis : "Retired Pros"의 발견
단순히 유저 등급을 나누는 것을 넘어, **매출 기여도는 높지만 최근 활동이 없는 그룹**을 **'Retired Pros(은퇴한 고수)'**로 정의하고 분석했습니다.

| Tier Name | R (Recent) | F (Freq) | M (Money) | 특징 |
|:---:|:---:|:---:|:---:|:---|
| **Grand Master** | High | High | High | 현재 활동 중인 최상위 VIP |
| **Retired Pros** | **Low** | - | **High** | **과거엔 고과금이었으나 현재 이탈함** |
| **Silver** | Low | High | - | 활동은 많았으나 최근 접속 뜸함 (이탈 위험) |

> **💡 Insight:**
> 분석 결과, **'Retired Pros' 그룹의 평균 구매액이 현역 상위 그룹(Master)보다 약 2배 더 높음**을 발견했습니다. 이는 이탈 유저 복귀가 신규 유저 유치보다 매출에 훨씬 큰 임팩트를 줄 수 있음을 시사합니다.

## 5. Modeling Results
* **Target Definition:** Silver, Bronze, Retired Pros 등급을 '이탈(Churn)'로 정의.
* **Data Leakage Prevention:** 타겟 정의에 사용된 Recency 관련 변수(LastPurchaseDate 등)를 학습에서 배제하여 신뢰성 확보.
* **Model:** XGBoost Classifier (RandomizedSearchCV로 하이퍼파라미터 튜닝)
* **Performance:**
    * **Accuracy:** 71%
    * **Key Insight:** 모델 정확도보다 중요한 것은 이탈 징후의 발견.

### 🔍 Feature Importance (이탈 요인)
모델이 이탈을 예측하는 데 가장 중요하게 본 변수는 다음과 같습니다.

1.  **Session Count (1위):** 접속 횟수의 감소가 이탈의 가장 강력한 선행 지표.
2.  **In-App Purchase Amount (2위):** 과금 규모에 따라 이탈 확률이 유의미하게 달라짐.

## 6. Business Conclusion & Action Plan
데이터 분석 결과를 바탕으로 다음 3가지 액션 플랜을 제안합니다.

**① 골든 타임 방어 (Target: Silver)**
* `Session Count`가 평소 대비 급락하는 구간이 '이탈 골든 타임'입니다.
* 이 시기에 즉시 **접속 유도 푸시 알림**을 발송하여 습관 붕괴를 막아야 합니다.
* 이탈 골든 타임이라는 위기를 극복하면 유저 이탈을 막을 수 있고, 이는 수익의 증가로 이어집니다.

**② 큰손 복귀 프로젝트 (Target: Retired Pros)**
* 이들은 이미 게임에 대한 지불 용의(Willingness to Pay)가 증명된 VIP입니다.
* 일반 쿠폰이 아닌 **'복귀 유저 전용 한정판 스킨'**이나 **'80% 할인 패키지'**등 구미가 당길 만한 이벤트를 제안하여 복귀시켜야 합니다.
* 이들의 복귀는 4명의 신규 유저 유입보다 더 큰 효과를 만들어 냅니다.

**③ 뉴비 육성 (Target: Unranked)**
* 가입 초기(7일 이내) 첫 구매를 유도하여 'Bronze'가 아닌 'Gold' 등급으로 안착시키는 튜토리얼 개선이 필요합니다.
* 이들 중 몇몇은 'Grand Master'가 될 잠재력을 지닌 유저들입니다.

---
*이 프로젝트는 Kaggle의 Mobile Game In-App Purchase 데이터셋을 활용한 개인 프로젝트입니다.*