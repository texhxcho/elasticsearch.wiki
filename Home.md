Welcome to the elasticsearch wiki!

## 설치
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.2.2.zip

export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_121.jdk/Contents/Home/

### 실행
$ bin/elasticsearch

### 플러그인 설치
$ bin/elasticsearch-plugin install analysis-icu

모니터링
$ bin/elasticsearch-plugin install https://github.com/royrusso/elasticsearch-HQ/zipball/master

SQL 처럼 사용
$ bin/elasticsearch-plugin install https://github.com/NLPchina/elasticsearch-sql/releases/download/2.1.0/elasticsearch-sql-2.1.0.zip 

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


