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
- 후보군
  - 건강식품 산업
    1. HL사이언스
  - 다이어트 식품 산업
    1. 푸드나무
  - ~~이니스프리: 특정 브랜드만 취급하나, 아모레퍼시픽 그룹 대비 매출 비중이 매우 낮음~~
  - ~~메가스터디: 특정 브랜드 취급 및 상장 기업이나, 검색어 집합의 변화가 존재~~
  - ~~Yes24: 온라인 매출 비중이 90% 이상이고 상장되어 있으나, 특정 브랜드가 아닌 책 판매~~
- ~~POC는 한정된 기간에 진행하므로, 메가스터디가 그나마 제일 적합하다고 판단~~


## 2. Data

### 2.1. Data Flow Scenario

### 2.2. Data Source
[Data Source](https://github.com/namdori61/FVID-sa/wiki/Data-Source)

### 2.3. Feasibility Check
#### Query limitation
- 일 1,000회
- 한도 이상 필요시, 제휴 신청해야 함
- https://developers.naver.com/apps/#/cooperation

1. 제휴 신청이 필요한 경우 : 제휴 신청 대상 API는 일 쿼리 사용량 제한이 있는 API들에 대해 신청가능하며, 그 외에 API 활용 관련해서 사업적으로 파트너십을 희망하실 경우는 네이버 제휴제안으로 문의 부탁드립니다. 애플리케이션에 적용한 네이버 오픈 API의 일 기준 쿼리량이 한도 초과 또는 초과 예상될 경우에만 신청해주세요.

2. 제휴 신청 반려 사유
- 실제 서비스에 반영된 API 사용량이 일 허용량 한도 이내인 경우
- API를 테스트 또는 학습의 목적으로 사용하는 경우
- 애플리케이션 정보에 기재된 API 사용처가 실제 서비스와 일치하지 않는 경우
- API 용도가 실제 서비스와 다르거나 약관상 허용하지 않는 목적으로 사용하는 경우
- API 결과 데이터의 추출 및 저장 목적
- BI 가이드 미준수