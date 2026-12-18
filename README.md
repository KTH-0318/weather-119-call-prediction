# 날씨 기반 119 신고 건수 예측

기상청 날씨 빅데이터로 부산 구별·일별 119 신고 건수를 예측한 프로젝트.
태풍일 이상치 제거, 신고 급증일 가중치, 날씨·시계열 파생변수를 설계하고 XGBoost·RandomForest·CatBoost 앙상블에
TimeSeriesSplit 5분할 교차검증을 적용했습니다. 2024년은 자기회귀 순차 예측으로 생성. (RMSE 5.7 · R² 0.64)

2025 날씨 빅데이터 콘테스트 출품 · 4인 팀(조장) · 데이터 전처리 · 파생변수 설계 · 앙상블 모델링 · 최종 예측 담당

 **프로젝트 상세 → [Notion 포트폴리오](https://zany-meeting-aba.notion.site/87683f9aaedb83a99d71810b3d57d6ed)**

**발표 자료 · 보고서 → [Google Drive](https://drive.google.com/drive/folders/1V-xof9kgxZZG_J8-XrSHNTcOBENae9Bi)**

## 핵심 포인트
- 이상치: 태풍 마이삭(2020-09-03) 등 `is_typhoon` 조건으로 제거
- 가중치: 신고 상위 5% `is_spike_day` 가중치 2.0
- 변수: 불쾌지수·열대야·뇌전 등 날씨 파생 + lag1/lag2/roll7 시계열
- 검증: K-Fold 대신 TimeSeriesSplit 5분할 (미래 정보 누수 방지)

## 결과
| 단계 | RMSE | R² |
|---|---|---|
| 앙상블 | 5.8 | 0.62 |
| 튜닝 + 교차검증 | 5.7 | 0.64 |

## 파일 구성
| 파일 | 내용 |
|---|---|
| 분석코드.ipynb | 전처리 · 파생변수 · 모델 비교 · 튜닝 · 2024 순차 예측 |

## 기술 스택
Python · pandas · XGBoost · RandomForest · CatBoost · LightGBM · scikit-learn
