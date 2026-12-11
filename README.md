# 한국·일본 지역별 합계출산율 비교와 머신러닝 예측

한국 17개 시도와 일본 47개 도도부현의 2000~2025년 자료로 출산율 요인을 비교하고, 2026년 지역별 출산율과 2030년까지의 국가 출산율을 예측한 프로젝트입니다.

## 결과물
| 파일 | 내용 |
|---|---|
| `한일출산율_보고서.docx` | 최종 보고서 (18쪽, 그림 16개, 표 9개) |
| `powerbi/한일출산율_대시보드.pbix` | Power BI 대시보드 3페이지 (개요 / 지역 요인 탐색 / 머신러닝 예측) |
| `notebooks/한일출산율_ML분석.ipynb` | 전처리부터 예측까지 전 과정 노트북 (실행 결과 포함) |
| `sql/fertility_db.sql` | MySQL Workbench용 DB 생성 + 데이터 입력 + 분석 쿼리 5개 |

## 폴더 구성
```
raw/        원자료 17개 (KOSIS 통계표, e-Stat 통계 대시보드 API, World Bank API)
data/       전처리 결과 (지역×연도 패널, 국가 시계열, 지역 마스터)
scripts/    01_preprocess.py  전처리
            02_model.py       EDA · 모델 학습 · SHAP · 예측 · Power BI용 테이블
            03_build_powerbi.py  Power BI 보고서 정의(PBIP) 생성
            04_build_report.js   Word 보고서 생성
            05_build_sql.py      MySQL 스크립트 생성
            06_build_notebook.py 노트북 생성
            extract_raw.py, kosis_helpers.js  (수집할 때 쓴 보조 코드)
notebooks/  분석 노트북
results/    모델 성능, 변수 중요도, SHAP 값, 예측 결과 CSV
figures/    보고서 그림 (figures/pbi = 대시보드 캡처)
models/     학습된 XGBoost 모델 (joblib)
sql/        MySQL 스크립트
powerbi/    .pbix, Power BI 원본 데이터(fertility_powerbi_data.xlsx), 테이블 CSV
FertilityDashboard.pbip / .Report / .SemanticModel   대시보드의 Power BI 프로젝트 원본
```

## 다시 실행하는 방법
1. Anaconda Prompt에서 패키지 설치: `pip install xgboost shap statsmodels`
2. VS Code에서 `notebooks/한일출산율_ML분석.ipynb`를 열고 전체 실행 (raw → data → results → figures 순서로 다시 만들어짐)
3. MySQL Workbench에서 `sql/fertility_db.sql`을 열고 전체 실행 → `fertility_kr_jp` DB 생성

## Power BI 참고
- 대시보드는 `powerbi/fertility_powerbi_data.xlsx`를 읽습니다. 프로젝트 폴더를 다른 곳으로 옮기면 Power BI에서 [데이터 변환] → [데이터 원본 설정]에서 파일 경로만 바꿔 주세요.
- `powerbi/pbip_source/` 폴더는 작업 중에 생긴 임시본이라 지워도 됩니다.

## 데이터 출처 (수집일 2026-11-10)
- KOSIS 국가통계포털: 시도별 합계출산율(DT_1B81A21), 인구동태건수·동태율(DT_1B8000H), 평균초혼연령(DT_1B83A05), 1인당 지역소득(DT_1C96), 경제활동인구(DT_1DA7014S), 모의 평균출산연령(DT_1B81A20), 주민등록연앙인구(DT_1B040M5, DT_1B040M5_1), 인구이동률(DT_1B26006), 인구밀도(DT_1B08024), 사교육비(DT_1PE105), 어린이집 현황(DT_15407_NN003), 주택매매가격지수(DT_40803_N0001)
- e-Stat 統計ダッシュボード API (総務省統計局): 合計特殊出生率, 婚姻件数, 平均婚姻年齢, 人口推計, 人口密度, 転入超過率, 1人当たり県民所得, 保育所数, 待機児童数, 有効求人倍率
- World Bank WDI API: SP.DYN.TFRT.IN 외
