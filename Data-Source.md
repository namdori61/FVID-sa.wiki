# Naver

### 1. Naver 검색어 트렌드 : 일 단위 검색어별 상대적 검색량
https://developers.naver.com/docs/datalab/search/
- Query limitation : 일 1,000회
- 일별 데이터는 익일 8~10시간 후 결과에 반영
- 그래프는 네이버에서 해당검색어가 검색 및 클릭된 횟수를 일별/주별/월별 각각 합산하여 조회기간 내 최대 검색량을 100으로 표현하여 상대적인 변화를 나타냄
- 2016년 1월 이후 조회 가능
- 한 번의 query 에서 최대 5개의 단어 트렌드 조회 가능
- 타겟 분류 가능 : PC/Mo, M/F, Age(11 bins). 추후 타겟별 추이로 세분화 검토

### 2. Naver 광고관리시스템 : 월 단위 검색어별 절대적 검색량
https://naver.github.io/searchad-apidoc/#/tags/RelKwdStat

### 3. Keyword Set Generation
#### 3.1. Naver 연관 키워드 기반 확장
- 크롤링 필요 (몇 단계 까지?)
- 검색량 Thresholds 이상 (가설 : 전환율(CVR)이 유사하다면, 검색량이 높을 수록 매출 기여도가 큼)
- 평균 비딩가 Threshold 이상 (가설 : 비딩가 높을수록 매출 연관성 높음)

#### 3.2. Naver 광고관리시스템 키워드 도구


