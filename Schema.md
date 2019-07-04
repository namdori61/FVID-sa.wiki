DB Table Schema를 정리하는 페이지

## 1. Keyword Search Volume

## 2. Keyword Set

|Column|Data Type|Description|
|:---:|:---:|:---|
|keyword|string|keyword|
|monthlyPcQcCnt|int|Sum of PC query counts in recent 30 days.If the query count is less than 10, you get "<10".|
|monthlyMobileQcCnt|int|Sum of Mobile query counts in recent 30 days. If the query count is less than 10, you get "<10".|
|monthlyAvePcClkCnt|int|Average PC click counts per keyword's ad in recent 4 weeks. With no data, you get 0.|
|monthlyAveMobileClkCnt|int|Average Mobile click counts per keyword's ad in recent 4 weeks. With no data, you get 0.|
|monthlyAvePcCtr|float|Click-through rate of PC in recent 4 weeks. With no data, you get 0.|
|monthlyAveMobileCtr|float|Click-through rate of Mobile in recent 4 weeks. With no data, you get 0.|
|plAvgDepth|int|Average depth of PC ad in recent 4 weeks. With no data, you get 0.|
|compIdx|int|A competitiveness index based on PC ad. low: low competitiveness, mid: middle competitiveness, high: high competitiveness|