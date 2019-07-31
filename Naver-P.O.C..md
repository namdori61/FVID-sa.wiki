# P.O.C.

## 1. Target

### 1.1. Search Engine
- Naver

### 1.2. Company
- 선정 기준 (기업 기반 Top-down -> 인기 검색 제품 기반 Bottom-up 으로 변경)
  - 특정 브랜드 온라인 판매 기업 : 한정된 검색어 집합 필요
  - KOSPI or KOSDAQ 상장 기업 : 기업 가치 공개 필요
  - 온라인 매출 비중이 높은 기업
  - **산업별로 Naver 검색어 트렌드에서 상위권 위주로 역 매핑** (https://datalab.naver.com/shoppingInsight/sCategory.naver)
- 후보군 (2019.06.26 - 2019.07.26 한달 간, 네이버 쇼핑인사이트 분류 기준별 Top 검색어로 선정)
  - 건강식품 산업 (네이버 쇼핑인사이트 분류 기준, 식품 - 건강식품)
    1. HL사이언스(KOSDAQ): 새싹보리(1위), 보리새싹(3위)
  - 냉동/간편조리식품 산업 (네이버 쇼핑인사이트 분류 기준, 식품 - 냉동/간편조리식품)
    1. 푸드나무 (KOSDAQ): 다이어트 도시락(1위)
  - ~~이니스프리: 특정 브랜드만 취급하나, 아모레퍼시픽 그룹 대비 매출 비중이 매우 낮음~~
  - ~~메가스터디: 특정 브랜드 취급 및 상장 기업이나, 검색어 집합의 변화가 존재~~
  - ~~Yes24: 온라인 매출 비중이 90% 이상이고 상장되어 있으나, 특정 브랜드가 아닌 책 판매~~
- ~~POC는 한정된 기간에 진행하므로, 메가스터디가 그나마 제일 적합하다고 판단~~


## 2. Data

### 2.1. Data Flow Scenario & Source
[Data Source](https://github.com/namdori61/FVID-sa/wiki/Data-Source)

### 2.2. Feasibility Check
#### Query limitation
- 일 1,000회
- 한도 이상 필요시, 제휴 신청해야 함
- https://developers.naver.com/apps/#/cooperation

## 3. Logic

### 3.1. User Scenario
<img width="773" alt="Screen Shot 2019-07-19 at 2 53 50 PM" src="https://user-images.githubusercontent.com/20228736/61512494-1ee7b100-aa35-11e9-94b6-704304b39fd8.png">

- 브랜드와 기업의 매핑 방안 고려 필요

### 3.3. Analysis logic