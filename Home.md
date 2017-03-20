Welcome to the elasticsearch wiki!

# ElasticSearch 란?
- Shay Banon 이 Lucene 을 바탕으로 개발한 분산 검색 엔진임
- 시스템 검색 기능 필요시 적극 권장
- 검색 대상 용량 증가시 대응 수월

### 설치
- 사전조건 : Jdk 1.8 사용
~~~~
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_121.jdk/Contents/Home/
~~~~
- 최신 버전은 5.2.2 인데 plugin 을 고려했을 때 5.1.2 를 설치한다.
~~~~
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.1.2.zip
~~~~

### 실행
~~~~
$ bin/elasticsearch
~~~~
- Cluster Health
~~~~
GET /_cat/health?v
~~~~
- Node 확인
~~~~
GET /_cat/nodes?v
~~~~
- 인덱스 확인
~~~~
GET /_cat/indices?v
~~~~

### 플러그인
- 설치 예
~~~~
$ bin/elasticsearch-plugin install analysis-icu
~~~~
- API Extension Plugins 사이트 참조
https://www.elastic.co/guide/en/elasticsearch/plugins/current/api.html

### SQL Plugin 사용 예제
- https://github.com/NLPchina/elasticsearch-sql/  
- 주의사항 : 버전에 맞게 다운로드 해야 함  
~~~~
bin/elasticsearch-plugin install https://github.com/NLPchina/elasticsearch-sql/releases/download/5.1.2.0/elasticsearch-sql-5.1.2.0.zip
~~~~
- 기본 사용 법
~~~~
http://localhost:9200/_plugin/sql/
~~~~
- NLPchina 가 개발한 조회 화면
~~~~
curl -O https://github.com/NLPchina/elasticsearch-sql/releases/download/5.0.1/es-sql-site-standalone.zip
압축해제 후
cd site-server
npm install express --save
node node-server.js 
~~~~

## 특징
### 관계형 DB 와 ElasticSearch 용어 비교
|관계형 데이터베이스|elasticsearch|
|---|---|
|Database|Index|
|Table|Type|
|Row|Document|
|Column|Field|
|Schema|Mapping|
|Index|Everything is indexed|
|SQL|Query DSL|



