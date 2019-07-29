## General
#### 1. 서로 다른 데이터 소스를 활용하고, 각각에서 제공하는 정보의 격차가 존재할 때 어디에 기준을 두고 수집해야 하는가?
- 네이버 트렌드는 기기, 성별, 연령 정보까지 자세히 주지만, 구글 트렌드 (유튜브)는 해당 정보를 모두 제공하지 않음
- 일반적인 (모든 소스를 고려한) 분석에서는 당연히 작은 정보 제공에 기준을 맞춰야함
- 그렇다면 정보를 많이 제공하는 특정 데이터 소스 분석을 위해서 일단 해당 데이터도 모두 수집해놓는 것이 맞는가?
  - 일단 비용 측면에서는 비효율적임
  - 그러나 해당 데이터 소스가 우리나라 검색량의 70% 이상을 차지하는 네이버라 수집할 가치가 있다고 생각함
  - 또한, poc 단계에서 몇개의 샘플을 분석하여 해당 데이터가 가치가 있는지 판단할 수 있음
  - **Solution: 아직 어떻게 활용할지 완벽히 고려가 되지 않았으므로, 일단 수집하는 것으로 결정**

## Domain

### Search Trend

#### 1. 네이버 인기 검색어 (네이버 데이터랩 카테고리별 쇼핑 인사인트 기반)에서 검색어와 그 검색어가 연관된 기업 매핑을 어떻게 할지
- 매핑 구조를 다음과 같다고 볼 수 있음 (검색어 - 관련 상품 - 브랜드 - 기업)
- 특정 검색어를 네이버에서 검색하면, naver 쇼핑을 통해서 관련 상품과 브랜드를 어느정도 매핑할 수 있음
- 그러나 특정 브랜드에서 기업을 매핑하는 것은 쉽지 않음
- 대안을 생각해보면,
  - 사업보고서에서 제품-기업 매핑 가능한지 (검색어와 제품 매핑은 기존 naver 쇼핑 참고)
  - naver 쇼핑에서 카테고리 정보를 해당 제품의 산업 분류로 고려하여, 주식 종목 정보의 기업 산업 분류와 매핑 (기업 리스트 확보)
  - 위 접근법의 한계점은 검색어 마다 관련된 모든 기업 매핑 테이블을 추론해야함 (연산량 크고, 비효율적임) 또한 모든 경우가 가능한지 알기 어려움
- 참고
  - 코스피,코스닥 업종분류 리스트: http://blog.naver.com/PostView.nhn?blogId=clean820818&logNo=221300200224&categoryNo=183&parentCategoryNo=0&viewDate=&currentPage=1&postListTopCurrentPage=1&from=search&userTopListOpen=true&userTopListCount=30&userTopListManageOpen=false&userTopListCurrentPage=1

### Finance

#### 1. 주식 시장 특성에 따른 주말 처리

## Infra
#### 1. 외부에서 raw data를 가져올 때, File storage vs. RDB
- 일반적인 장단점 비교 및 본 프로젝트에서의 우선순위로 결정 필요
  - 데이터 소스에서 제공하는 데이터 형식이 바뀔 수 있으나, 빈도 매우 낮음
  - 기업이 아닌 학생 입장에서 비용은 가장 큰 고려사항임
  - 추후 분석에 활용할 수 있는 데이터는 최대한 raw 데이터 형태로 테이블에 저장
- **Solution: RDB 활용하기로 일단 결정 (2019.07.19)**
- File storage
  - 장점
    - 편리함 (바로 파일로 저장)
    - 형식에서 비교적 자유로움 (제공하는 데이터 형식이 바뀌면 쉽게 반영)
  - 단점
    - 비용 (저장, 조회 등 매 액션마다 비용 부과)
    - 분석시에 약간의 정제? 필요
- RDB
  - 장점
    - 비용 비교적 낮음 (저장 공간에 대해서만 부과됨)
    - 바로 분석 가능
  - 단점
    - 형식이 고정됨 (제공 데이터 형식 바뀌면, 새로운 테이블 생성 등 별도 처리 필요)
    - 데이터 저장시 전처리 필요

#### 2. airflow (scheduler)에서 각 task당 데이터 의존성이 있을 때, 어떻게 처리할지.
- 현재 데이터 플로우는, 검색엔진에서 데이터를 가져오고 그 데이터를 정제하고 db에 넣는 여러 단계로 구성되어 있음
- 따라서 이전 단계의 태스크의 데이터에 대하여 의존적임
- airflow에서 공식적으로 태스크 간 데이터 전달을 지원하는거 같지만 (xCom), 대량의 데이터 전달은 아닌거 같음
  - https://stackoverflow.com/questions/42762087/airflow-and-data-transfer-between-operators
  - http://airflow.apache.org/concepts.html#xcoms
- 따라서 고려할 수 있는 옵션은 각 태스크의 데이터를 별도 file storage (google cloud storage)에 저장하고, 다음 단계에서 로드해서 사용
  - 이 옵션은 추가적인 file storage 비용이 발생
  - 또한 새로운 인프라 세팅이 필요함
- **Solution: 계속 고민중임...**

#### 3. timezone 설정 문제
- 프로그래밍 및 컴퓨터의 기준 시각은 UTC 임
- 따라서 사람이 익숙한 (내가 이해하기 편한), 그리고 그에 따라 크롤링 및 데이터 처리 등이 이루어지기 위해서는 한국시각 (UTC +9)로 변환이 필요함
- **Solution: datetime.now()는 naive함, 명시적인 timezone 설정이 필요! utc.localize(datetime.utcnow()).astimezone(timezone('Asia/Seoul')**
- infra 중에서 영향을 받는 모듈 : crawler
- 참고: https://spoqa.github.io/2019/02/15/python-timezone.html