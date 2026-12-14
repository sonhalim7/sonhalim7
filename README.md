<p align="center">
  <img src="banner.svg" alt="데이터로 현장의 문제를 푸는 사람" width="100%">
</p>

## 청약의 문턱, 어디가 가장 높은가

지역별 경쟁률·당첨 가점 분석으로 본 청약 쏠림 진단과 분산 과제

청약홈 공개 자료로 단지별 경쟁률과 최저 당첨 가점을 모아, 접수가 어디에 몰리고 어디가 미달인지 살펴본 분석입니다. 수집·분석 코드, 인터랙티브 지도, 그래프, 보고서와 정책 제안서를 [cheongyak-analysis](https://github.com/sonhalim7/cheongyak-analysis)에 올려 두었습니다.

### 확인한 것

일반공급 경쟁률이 있는 2,531단지, 공고일 2020-02-03~2026-11-27 기준입니다.

| 항목 | 값 | 표본 |
|---|---|---|
| 접수 상위 10% 단지의 1순위 접수 비중 | 69.1% (공급세대 비중 12.3%, 95% 부트스트랩 범위 66.0~71.9%) | 254/2,531단지 |
| 서울의 접수 비중 / 공급 비중 | 18.8% / 3.3%, 미달 단지 0 | 177단지 |
| 비수도권의 접수 비중 / 공급 비중 | 43.5% / 58.1%, 미달 단지 39.0% | 1,448단지 |
| 단지 경쟁률 중앙값 | 서울 45.98, 비수도권 1.33 | 177 / 1,448단지 |
| 최저 당첨 가점 중앙값 | 서울 54.0, 비수도권 32.0 | 171 / 811단지 |

접수 비중은 1순위 접수합 기준이고, 미달 단지는 1순위와 2순위 접수를 합해도 공급세대보다 적은 단지입니다. 최저 당첨 가점의 811단지는 가점이 기록된 비수도권 단지 전체이며, 일반 경쟁률 단지와 겹치는 805단지로 좁혀도 중앙값은 32.0입니다. 접수는 신청 건수이고, 가점은 가점제 물량 기준입니다. 쏠림의 원인은 이 자료로 가를 수 없고, 개인의 당첨 여부를 예측하는 분석도 아닙니다.

### 바로 보기

- [정책 제안서 (PDF, 1쪽)](https://github.com/sonhalim7/cheongyak-analysis/blob/main/proposal/2026-12-14_%EC%B2%AD%EC%95%BD_%EC%A0%95%EC%B1%85%EC%A0%9C%EC%95%88%EC%84%9C_v07.pdf)
- [분석 보고서 요약본 (PDF, 21쪽)](https://github.com/sonhalim7/cheongyak-analysis/blob/main/report/2026-12-14_%EC%B2%AD%EC%95%BD_%EB%B6%84%EC%84%9D%EB%B3%B4%EA%B3%A0%EC%84%9C_%EC%9A%94%EC%95%BD%EB%B3%B8_v06.pdf)
- [저장소 전체](https://github.com/sonhalim7/cheongyak-analysis)

## 대표 프로젝트

### [OIBC 2026 · 태양광 발전량 예측과 집합자원 최적화](https://github.com/sonhalim7/OIBC-2026-Solar-Forecasting-Optimization)
POSTECH·KAIST·UNIST AI & 데이터사이언스 경진대회 참가작입니다.
253개 태양광 발전소를 2개 집합자원으로 나누고, 예측 오차에 따른 정산금 페널티를 최소화하는 파이프라인을 만들었습니다.

- 예측: LightGBM, L1 손실에 SMP 가중치 적용
- 최적화: 시뮬레이티드 어닐링으로 발전소를 G1/G2에 배분
- 성과: 검증 가중 오차 -2.86%, 구성 최적화만으로 정산금 +3,191,100원

### [스마트 제지공장 용지 끊김 예지보전](https://github.com/sonhalim7/paper-mill-predictive-maintenance)
제지공정에서 종이가 끊기는 사고를 센서 데이터로 미리 알 수 있는지 살펴본 개인 프로젝트입니다.

- 데이터: 제지설비 1곳의 센서 61개, 2분 간격 18,398행(1999-05-01~05-29), 끊김 124건(0.67%)
- 방법: 시간순 분할, 미래 값 누출 점검, 신뢰구간과 우연 기준선 함께 표시, LightGBM
- 원인 분석 결과: 같은 시점 센서로 끊김을 맞히는 분석은 우연보다 높았습니다(PR-AUC 0.336, 기준선 0.008). 다만 이 센서 값은 끊김의 원인이 아니라 끊김의 결과로 변한 값일 수 있습니다.
- 조기경보 결과: 우연과 뚜렷이 구분되지 않았습니다(PR-AUC 0.032, 기준선 0.015)
- 한계: 설비 1곳·4주 데이터이고, 경보로 쓸 수준은 아니었습니다

### [제조 데이터 분석 학습 기록](https://github.com/sonhalim7/KNA_smart_maintenance_4th)
2026.10.20 ~ 11.13, 날짜순으로 쌓은 학습 저장소입니다.

`Python 기초` → `자료구조·함수` → `파일·예외 처리` → `NumPy` → `Pandas`

## 지금 하는 일

| | 내용 |
|---|---|
| 공공데이터 분석 | 청약홈 경쟁률·당첨 가점 분석 |
| 제조 데이터 분석 | 설비 데이터를 Python, NumPy, Pandas로 다루며 학습 중 |
| 발전량 예측 · 최적화 | 태양광 하루 전 발전량 예측과 집합자원 구성 최적화 (OIBC 2026) |
| 설비 예지보전 | 제지공정 용지 끊김을 센서 데이터로 미리 알 수 있는지 LightGBM으로 실험 |

## 기술 스택

![Python](https://img.shields.io/badge/Python-0f766e?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-b45309?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0e7490?style=for-the-badge&logo=numpy&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-15803d?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-c2410c?style=for-the-badge&logo=git&logoColor=white)

## 저장소

| 저장소 | 한 줄 소개 |
|---|---|
| [cheongyak-analysis](https://github.com/sonhalim7/cheongyak-analysis) | 청약 경쟁률·당첨 가점 분석 코드, 지도, 보고서 |
| [OIBC-2026-Solar-Forecasting-Optimization](https://github.com/sonhalim7/OIBC-2026-Solar-Forecasting-Optimization) | 발전량 예측 + 집합자원 최적화 파이프라인 |
| [paper-mill-predictive-maintenance](https://github.com/sonhalim7/paper-mill-predictive-maintenance) | 제지공정 용지 끊김 예지보전 분석·LightGBM 실험 코드 |
| [KNA_smart_maintenance_4th](https://github.com/sonhalim7/KNA_smart_maintenance_4th) | 제조 데이터 분석 학습 기록 |
| [data-analysis-4](https://github.com/sonhalim7/data-analysis-4) | NumPy·Pandas·시각화 실습과 Python 문제 풀이 |
