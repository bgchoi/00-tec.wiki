## Mongo DB 이중화 

정의 

> 마스터 슬레이브 개념  

마스터 슬레이브 구조로 마스터에는 쓰기/읽기를 할수 있고 슬레이브는 쓰기만 할 수 있음.


1. 순서
 - 서버3대 구성 
 - 리플리카셋 초기화 
 - 리플리카셋 확인
 - 서버를 한대씩 재기동하여 데이터 동기화및 마스터가 어떻게 변경되는지 확인

2. 서버 3대 구성 
```
"C:\Program Files\MongoDB\Server\3.4\bin\mongod" --replSet group1 --port 40001 --logpath "C:\UMC\log\data1.log" --dbpath "C:\UMC\mongo-data1"
"C:\Program Files\MongoDB\Server\3.4\bin\mongod" --replSet group1 --port 40002 --logpath "C:\UMC\log\data2.log" --dbpath "C:\UMC\mongo-data2"
"C:\Program Files\MongoDB\Server\3.4\bin\mongod" --replSet group1 --port 40003 --logpath "C:\UMC\log\data3.log" --dbpath "C:\UMC\mongo-data3"
```

3. 리플리카셋 초기화 
```
> config = {  
	_id: 'group1', 
		members: [
		  {_id: 0, host: 'localhost:40001'},
		  {_id: 1, host: 'localhost:40002'},
		  {_id: 2, host: 'localhost:40003'}
		]
}
> rs.initiate(config);
```