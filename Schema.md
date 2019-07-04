DB Table Schema를 정리하는 페이지

## 1. Keyword Search Volume

### 1.1. Naver

|Column|Data Type|Description|
|:---:|:---:|:---|
|date|varchar|Date(yyyymmdd type). After 20160101|
|device|varchar|검색 환경에 따른 조건입니다. 설정 안 함: 모든 환경 / pc: PC에서 검색 추이 / mo: 모바일에서 검색 추이|
|gender|varchar|검색 사용자의 성별에 따른 조건입니다. 설정 안 함: 모든 성별 / m: 남성 / f: 여성|
|age|varchar|검색 사용자의 연령에 따른 조건입니다. 설정 안 함: 모든 연령 / 1: 0∼12세 / 2: 13∼18세 / 3: 19∼24세 / 4: 25∼29세 / 5: 30∼34세 / 6: 35∼39세 / 7: 40∼44세 / 8: 45∼49세 / 9: 50∼54세 / 10: 55∼59세 / 11: 60세 이상|

## 2. Keyword Set

### 2.1. Naver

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

### 2.2. Google
|Column|Data Type|Description|
|:---:|:---:|:---|
|keyword|varchar||
|searchVolume|int||
|averageCpc|float||
|competition|float||