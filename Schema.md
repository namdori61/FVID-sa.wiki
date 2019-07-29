DB Table Schema를 정리하는 페이지

## 1. Corporate Data

### 1.1. company_info (meta table)
|Column|Data Type|Description|
|:---:|:---:|:---|
|company_code|varchar|회사 종목 코드|
|market|varchar|거래 시장|
|company|varchar|회사명|
|industry|varchar|업종 (한국 거래소 기준)|

### 1.2. company_value

|Column|Data Type|Description|
|:---:|:---:|:---|
|date|varchar|Date(yyyymmdd type)|
|company_code|varchar|회사 종목 코드|
|market|varchar|거래 시장|
|company|varchar|회사명|
|close|float|종가|
|open|float|시가|
|high|float|고가|
|low|float|저가|
|volume|float|거래량|

### 1.3. company_keyword_set

|Column|Data Type|Description|
|:---:|:---:|:---|
|date|varchar|Date(yyyymmdd type)|
|company|varchar|회사명|
|brand|varchar|브랜드|
|keyword|varchar|검색어|

## 2. Search Trend

### 2.1. keyword_trend
- Naver의 검색 조건 (기기, 성별, 연령)이 고려되지 않은 데이터 (타 매체 제공 수준에 맞추기 위하여)

|Column|Data Type|Description|
|:---:|:---:|:---|
|date|varchar|Date(yyyymmdd type)|
|source|varchar|매체|
|keyword|varchar|검색어|
|query|float|검색량|

### 2.1.2. naver_keyword_trend

|Column|Data Type|Description|
|:---:|:---:|:---|
|date|varchar|Date(yyyymmdd type). After 20160101|
|device|varchar|검색 환경에 따른 조건입니다. 설정 안 함: 모든 환경 / pc: PC에서 검색 추이 / mo: 모바일에서 검색 추이|
|gender|varchar|검색 사용자의 성별에 따른 조건입니다. 설정 안 함: 모든 성별 / m: 남성 / f: 여성|
|age|varchar|검색 사용자의 연령에 따른 조건입니다. 설정 안 함: 모든 연령 / 1: 0∼12세 / 2: 13∼18세 / 3: 19∼24세 / 4: 25∼29세 / 5: 30∼34세 / 6: 35∼39세 / 7: 40∼44세 / 8: 45∼49세 / 9: 50∼54세 / 10: 55∼59세 / 11: 60세 이상|

### 2.2. Keyword Stats

#### 2.2.1. naver_keyword_stats

|Column|Data Type|Description|
|:---:|:---:|:---|
|keyword|varchar|keyword|
|monthlyPcQcCnt|int|Sum of PC query counts in recent 30 days.If the query count is less than 10, you get "<10".|
|monthlyMobileQcCnt|int|Sum of Mobile query counts in recent 30 days. If the query count is less than 10, you get "<10".|
|monthlyAvePcClkCnt|int|Average PC click counts per keyword's ad in recent 4 weeks. With no data, you get 0.|
|monthlyAveMobileClkCnt|int|Average Mobile click counts per keyword's ad in recent 4 weeks. With no data, you get 0.|
|monthlyAvePcCtr|float|Click-through rate of PC in recent 4 weeks. With no data, you get 0.|
|monthlyAveMobileCtr|float|Click-through rate of Mobile in recent 4 weeks. With no data, you get 0.|
|plAvgDepth|int|Average depth of PC ad in recent 4 weeks. With no data, you get 0.|
|compIdx|int|A competitiveness index based on PC ad. low: low competitiveness, mid: middle competitiveness, high: high competitiveness|

#### 2.2.2. google_keyword_stats
|Column|Data Type|Description|
|:---:|:---:|:---|
|keyword|varchar||
|searchVolume|int||
|averageCpc|float||
|competition|float||