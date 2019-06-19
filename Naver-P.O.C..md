# P.O.C.

## 1. Target

### 1.1. Search Engine
- Naver 검색어 광고

### 1.2. Company
- 특정 브랜드 온라인 판매 기업 : 한정된 검색어 집합 필요
- KOSPI or KOSDAQ 상장 기업 : 기업 가치 공개 필요

## 2. Data

### 2.1. Naver 검색어 트렌드 : 일 단위 검색어별 상대적 검색량
https://developers.naver.com/docs/datalab/search/
- Query limitation : 일 1,000회
- 일별 데이터는 익일 8~10시간 후 결과에 반영
- 그래프는 네이버에서 해당검색어가 검색 및 클릭된 횟수를 일별/주별/월별 각각 합산하여 조회기간 내 최대 검색량을 100으로 표현하여 상대적인 변화를 나타냄
- 2016년 1월 이후 조회 가능
- 한 번의 query 에서 최대 5개의 단어 트렌드 조회 가능
- 타겟 분류 가능 : PC/Mo, M/F, Age(11 bins). 추후 타겟별 추이로 세분화 검토

### 2.2.Naver 광고관리시스템 : 월 단위 검색어별 절대적 검색량
https://naver.github.io/searchad-apidoc/#/tags/RelKwdStat

## 3. Keyword Set Generation
- Naver 연관 키워드 기반 확장
- 일정 Thresholds 이상만 취급 (분포 기반?)
- 평균 비딩가 기반 Threshold 설정? (가설 : 비딩가 높을수록 매출 연관성 높음)