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

### JSON 기반
- 스키마 없는 저장소
- NoSQL 과 유사

### 분산저장소
- 인덱스는 각가의 샤드마다 구성되며 샤드는 0개 이상의 복제본을 가진다
- 클러스터 가동시 하나의 노드가 메타데이터를 관리하는 마스터 노드로 선출된다
- 기본적으로 멀티캐스트로 자동 클러스터링 되며, 유니캐스트로 마스터 노드에 주소를 명시해주는 것을 권장함

### 주요 설정
~~~~
# 클러스터를 식별하기 위한 이름이므로 유일성과 의미를 가진 이름을 사용하자
cluster.name: es-cluster

# 노드 이름은 자동으로 생성되지만 호스트명과 같이 클러스터 내에서 식별 가능한 이름을 활용하는 것이 좋다.
node.name: "es-node1"

# 기본값은 아래 두 값이 모두 true다. node.master는 노드가 마스터가 될 수 있지에 대한 설정이고, node.data는 데이터를 저장하는 노드인지에 대한 설정이다. 보통은 두 값을 true로 설정하면 되고, 클러스터의 규모가 큰 경우에는 3가지 종류의 노드를 구성하기 위해 이 값을 노드별로 조정해 설정한다. 자세한 사항은 토폴로지(topology) 설정에서 다시 설명하겠다.
node.master: true  
node.data: true

# 샤드와 리플리카 수를 변경하는 설정이다. 아래 값은 기본값이다. 
index.number_of_shards: 5  
index.number_of_replicas: 1

#JVM의 스왑을 방지하려면 아래 설정 값을 true로 한다.
bootstrap.mlockall: true

# 클러스터 내의 각 노드의 상태 체크를 위한 타임아웃 값으로, 너무 작게 하면 노드가 클러스터에서 자주 이탈하는 문제가 발생할 수 있어 적절한 값을 설정한다. 기본값은 3초다.
discovery.zen.ping.timeout: 10s

# 기본값은 멀티캐스트를 사용하지만, 실환경에서는 다른 클러스터와 노드가 섞이는 위험이 발생할 수 있으므로 유니캐스트를 사용하고 두 번째 설정 값에 마스터가 될 수 있는 서버들의 목록을 나열하는 것이 좋다.
discovery.zen.ping.multicast.enabled: false  
discovery.zen.ping.unicast.hosts: ["host1", "host2:port", "host3[portX-portY]"]  
~~~~

참고 : https://www.elastic.co/kr/downloads/elasticsearch  https://www.elastic.co/guide/en/elasticsearch/reference/5.1/zip-targz.html  http://d2.naver.com/helloworld/273788  http://brownbears.tistory.com/66  http://bakyeono.net/post/2016-06-03-start-elasticsearch.html  https://www.slideshare.net/JunyiSong1/elasticsearch-45936425  
은전한잎 형태소: http://eunjeon.blogspot.kr/

