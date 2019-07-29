## Idea

### Paper

0. (1826) Choi, H., & Varian, H. (2012). Predicting the present with Google Trends. Economic Record, 88, 2-9. https://onlinelibrary.wiley.com/doi/full/10.1111/j.1475-4932.2012.00809.x

1. (614) Preis, T., Moat, H. S., & Stanley, H. E. (2013). Quantifying trading behavior in financial markets using Google Trends. Scientific reports, 3, 1684. https://www.nature.com/articles/srep01684

2. (556) Goel, S., Hofman, J. M., Lahaie, S., Pennock, D. M., & Watts, D. J. (2010). Predicting consumer behavior with Web search. Proceedings of the National academy of sciences, 107(41), 17486-17490. https://www.pnas.org/content/107/41/17486.short

3. (222) Bank, M., Larch, M., & Peter, G. (2011). Google search volume and its influence on liquidity and returns of German stocks. Financial markets and portfolio management, 25(3), 239. https://link.springer.com/article/10.1007/s11408-011-0165-y

4. (214) Joseph, K., Wintoki, M. B., & Zhang, Z. (2011). Forecasting abnormal stock returns and trading volume using investor sentiment: Evidence from online search. International Journal of Forecasting, 27(4), 1116-1127. https://www.sciencedirect.com/science/article/pii/S0169207011000021

5. (191) Bordino, I., Battiston, S., Caldarelli, G., Cristelli, M., Ukkonen, A., & Weber, I. (2012). Web search queries can predict stock market volumes. PloS one, 7(7), e40014. https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0040014

6. (139) Curme, C., Preis, T., Stanley, H. E., & Moat, H. S. (2014). Quantifying the semantics of search behavior before stock market moves. Proceedings of the National Academy of Sciences, 111(32), 11600-11605. https://www.pnas.org/content/111/32/11600.short

7. (49) Bijl, L., Kringhaug, G., Molnár, P., & Sandvik, E. (2016). Google searches and stock returns. International Review of Financial Analysis, 45, 150-156. https://www.sciencedirect.com/science/article/pii/S105752191630045X

8. (20) Challet, D., & Ayed, A. B. H. (2013). Predicting financial markets with Google Trends and not so random keywords. arXiv preprint arXiv:1307.4643. https://arxiv.org/abs/1307.4643

9. (10) Kim, M., & Koo, P. (2013). A Study on Big Data Based Investment Strategy Using Internet Search Trends. Journal of the Korean Operations Research and Management Science Society, 38(4), 53-63. http://www.koreascience.or.kr/article/JAKO201301671904367.page

10. (7) Koo, P., & Kim, M. (2015). A Study on the Relationship between Internet Search Trends and Company’s Stock Price and Trading Volume. Journal of Society for e-Business Studies, 20(2). http://www.calsec.or.kr/jsebs/index.php/jsebs/article/view/175

11. (1) Jeon, S., Chung, Y., & Lee, D. (2016). The Relationship between Internet Search Volumes and Stock Price Changes: An Empirical Study on KOSDAQ Market. Journal of Intelligence and Information Systems, 22(2), 81-96. http://www.koreascience.or.kr/article/JAKO201620853199860.page

### Blog

1. Using Google Trends To Predict Stocks: https://seekingalpha.com/article/4191521-using-google-trends-predict-stocks

2. Using Google Trends as an Investing Tool: https://medium.com/datadriveninvestor/using-google-trends-as-an-investing-tool-bd66d27d6c38

## Infra

### Infra setting

1. How To Install Python 3 and Set Up a Programming Environment on Ubuntu 18.04 : https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-ubuntu-18-04-quickstart

2. How to set up PostgreSQL on Compute Engine: https://cloud.google.com/community/tutorials/setting-up-postgres

3. Compute Engine에서 psql 클라이언트 연결: https://cloud.google.com/sql/docs/postgres/connect-compute-engine

4. Using Google Cloud SQL with Compute Engine: https://www.youtube.com/watch?v=qkqnNVk9jEU

5. 파이썬에서 설정값 관리하기: https://mingrammer.com/ways-to-manage-the-configuration-in-python/

6. timezone 설정: https://spoqa.github.io/2019/02/15/python-timezone.html

### DB

1. Python Select Data from PostgreSQL Database Table: https://pynative.com/python-postgresql-select-data-from-table/

### Data Source

1. Naver Data lab API: https://developers.naver.com/docs/datalab/search/

2. Naver Ad Management System API:
- http://naver.github.io/searchad-apidoc/#/tags/RelKwdStat
- https://github.com/naver/searchad-apidoc/tree/master/python-sample

3. Google Keyword Planner API: https://developers.google.com/adwords/api/docs/guides/targeting-idea-service

4. Google Trend (Youtube): https://support.google.com/trends/answer/4365538?hl=en

### Crawler

1. Naver Ad API: https://github.com/naver/searchad-apidoc

2. 나만의 크롤러 만들기: https://beomi.github.io/gb-crawling/

3. Tutorial: Python Web Scraping Using BeautifulSoup: https://www.dataquest.io/blog/web-scraping-tutorial-python/

4. 잔재미 코딩: https://www.fun-coding.org/daveblog.html

5. 웹 스크래핑하면서 차단 방지하는 방법: https://advenoh.tistory.com/3

### Scheduler (~~airflow~~ celery & redis & supervisor)

~~1. 우분투(Ubuntu)에 아파치 에어플로우 (Apache Airflow) 설치: https://jungwoon.github.io/airflow/2019/02/26/Airflow/~~

~~2. Apache Airflow - Workflow 관리 도구(1): https://zzsza.github.io/data/2018/01/04/airflow-1/~~

**set up**

1. 혼자서 만드는 가상화폐 자동거래 시스템 - schedule job: https://wikidocs.net/11842

2. Celery beat을 사용하여 백그라운드 작업 스케쥴링하기: https://m.blog.naver.com/c_ist82/220777624611

**management with supervisor (daemon process)**

3. Celery Scheduler (Part 2): Managing Celery with Supervisor: https://medium.com/@channeng/celery-scheduler-part-2-managing-celery-with-supervisor-2a0c6e7f7a6e

4. 10분만에 익히는 supervisor 설치와 사용법: https://devlog.jwgo.kr/2016/11/07/how-to-use-supervisor-in-one-minute/

5. How to keep Celery running with supervisor: https://thomassileo.name/blog/2012/08/20/how-to-keep-celery-running-with-supervisor/

6. Supervisor. 프로세스 관리, 로그 확인: http://blog.kichul.co.kr/2017/04/10/2017-04-10-supervisor-python/

**dealing with error**

7. redis - kill redis-server in google cloud platform
: https://stackoverflow.com/questions/51381035/redis-kill-redis-server-in-google-cloud-platform

8. Celerybeat schedule executing task multiple times?
: https://stackoverflow.com/questions/25597898/celerybeat-schedule-executing-task-multiple-times

## Domain

### Naver

1. Naver, Daum 연관 검색어 원리: http://www.ezmeta.co.kr/page/?p=4084

### Google

### Youtube

1. 검색엔진으로서의 유튜브 가치(2018.03.15): http://bitly.kr/14K772
2. 유튜브의 검색시장 잠식(2018.08.21): http://monthly.appstory.co.kr/tech10996
3. 대세 미디어 유튜브(2018.03.07: http://newsjel.ly/archives/newsjelly-report/marketing-report/4566

## Analysis

### Ploting

1. plotly documentation for python: https://plot.ly/python/