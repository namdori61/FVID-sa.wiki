### Data Flow
<img width="697" alt="Screen Shot 2019-07-19 at 3 18 12 PM" src="https://user-images.githubusercontent.com/20228736/61513556-750a2380-aa38-11e9-9939-a110c778213e.png">

# Search Trend
## Naver

### 1. Naver 쇼핑 인사이트 : 산업별 쇼핑 Top 검색어
https://datalab.naver.com/shoppingInsight/sCategory.naver
- Public API 제공 O
- Query limitation : 일 1,000회 (계정 내의 클라이언트 당, 한 계정당 최대 클라이언트 수는 추가 확인 필요)
- 산업별 상위 검색 키워드를 기반으로 관련 기업에 역으로 매핑

## Google

## Youtube 검색어 트렌드
https://trends.google.com/trends/explore
- Public API 제공 X (csv파일 파싱 필요, https://support.google.com/trends/answer/4365538?hl=en)
- 특정 검색어에 대한 상대적 검색량 제공
- 국가/기간(커스텀 가능)/카테고리(컨텐츠별)/유튜브 (외 웹/이미지/뉴스/구글 쇼핑 가능) 필터 제공
- 특정 검색어 미선택시, 트렌드 확인 가능
- 트렌드 검색 조건: Top, Rising
  - Top: The most popular search queries. Scoring is on a relative scale where a value of 100 is the most commonly searched query, 50 is a query searched half as often as the most popular query, and so on.
  - Rising: Queries with the biggest increase in search frequency since the last time period. Results marked "Breakout" had a tremendous increase (more than 5000%), probably because these queries are new and had few (if any) prior searches.

# Search keywords
## Naver

### 1. Naver 검색어 트렌드 : 일 단위 검색어별 상대적 검색량
https://developers.naver.com/docs/datalab/search/
- Public API 제공 O
- Query limitation : 일 1,000회 (계정 내의 클라이언트 당, 한 계정당 최대 클라이언트 수는 추가 확인 필요)
- 네이버 오픈API의 하루 사용량은 0시~1시에 초기화
- 일별 데이터는 익일 8~10시간 후 결과에 반영
- 그래프는 네이버에서 해당검색어가 검색 및 클릭된 횟수를 일별/주별/월별 각각 합산하여 조회기간 내 최대 검색량을 100으로 표현하여 상대적인 변화를 나타냄
- 2016년 1월 이후 조회 가능
- 한 번의 query 에서 최대 5개의 단어 트렌드 조회 가능
- 타겟 분류 가능 : PC/Mo, M/F, Age(11 bins). 추후 타겟별 추이로 세분화 검토
- 제공 Data format 예시 : {'startDate': '2019-07-06', 'endDate': '2019-07-08', 'timeUnit': 'date', 'results': [{'title': '이니스프리', 'keywords': ['이니스프리'], 'data': [{'period': '2019-07-06', 'ratio': 91.81904}, {'period': '2019-07-07', 'ratio': 95.96295}, {'period': '2019-07-08', 'ratio': 100}]}]}

### 2. Naver 광고관리시스템 : 월 단위 검색어별 절대적 검색량
https://naver.github.io/searchad-apidoc/#/tags/RelKwdStat

https://github.com/naver/searchad-apidoc/tree/master/python-sample

- Public API 제공 O
- Naver 광고관리시스템 키워드 도구 : Seed 키워드 기반, 연관 키워드 및 실적 제공
- 한 번의 query 에서 최대 5개의 단어 가능
- 최근 한 달간 절대적 검색량 PC/MO 구분하여 제공
- 제공 Data format 예시 :[{'relKeyword': '싼화장품', 'monthlyPcQcCnt': 10, 'monthlyMobileQcCnt': 50, 'monthlyAvePcClkCnt': 0.1, 'monthlyAveMobileClkCnt': 1.7, 'monthlyAvePcCtr': 0.46, 'monthlyAveMobileCtr': 3.09, 'plAvgDepth': 15, 'compIdx': '높음'}, ...]

### 3. Keyword Set Generation
#### 3.1. Naver 연관 키워드 기반 확장
- 연관검색어란? 이용자의 검색 추이도와 검색 이용 행태, 연관도 등을 시스템이 자동으로 분석하여 제공하는 서비스
- https://help.naver.com/support/contents/contents.help?serviceNo=605&categoryNo=1997
- Public API 제공 X
- 크롤링 필요 (몇 단계 까지?)
- 검색량 Thresholds 이상 (가설 : 전환율(CVR)이 유사하다면, 검색량이 높을 수록 매출 기여도가 큼)
- 평균 비딩가 Threshold 이상 (가설 : 비딩가 높을수록 매출 연관성 높음)

#### 3.2. Naver 컨텍스트 자동완성 검색어
- 컨텍스트 자동완성 검색어란? ‘컨텍스트 자동완성’은 빅 데이터 분석기술로 시간대별/연령별/남녀별 사용자 그룹의 관심사를 분석하여 로그인 사용자와 같은 또래의 사용자 그룹, 관심사 그룹에 맞춰 제공됩니다. 로그인 하지 않은 사용자에게는 전 세대 공통의 일반 자동완성이 노출됩니다.
- https://help.naver.com/support/contents/contents.help?serviceNo=606&categoryNo=16658
- Public API 제공 X
- 크롤링 필요

#### 3.3. Naver 광고관리시스템 키워드 도구
- Seed 키워드 기반, 광고주 웹사이트/업종/시즌 월/시즌 테마 설정에 따라 연관 키워드 조회
- Public API 제공 O : http://naver.github.io/searchad-apidoc/#/tags/RelKwdStat
- 특정 검색어는 연관 키워드가 안나오는 경우도 있음
- 최근 한달간 검색수 외에, 클릭수, 클릭율, 경쟁 정도 등 제공

## Google

### 1. Google Trend

### 2. Keyword Set Generation
#### 2.1. Google Ads Keyword Planner
- Google 및 검색파트너 기반, 연관 키워드 제공 서비스
- Seed 키워드 기반, 위치/언어/검색 네트워크 (Google, 검색 파트너)/기간/필터 등 설정에 따라 연관 키워드 조회
- Public API 제공 O : https://developers.google.com/adwords/api/docs/guides/targeting-idea-service
- 키워드 관련, 월간 평균 검색량/경쟁정도/입찰가 정보 제공

# Corporate data

## Corporate list

### 1. 증권거래소 (KRX)
- KOSPI, KOSDAQ, KONEX
- http://marketdata.krx.co.kr/mdi#document=040601

## Stock value

### 1. 증권사