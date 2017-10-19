##  Mongo DB 이중화 

정의 

> 마스터 슬레이브 개념  

마스터 슬레이브 구조로 마스터에는 쓰기/읽기를 할수 있고 슬레이브는 쓰기만 할 수 있음.

<br/>
<br/>

작업 순서
```
 1. 서버3대 구성 (별도 또는 동일 장비에 구성)
 2. 리플리카셋 초기화 (3대를 묶는 설정)
 3. 리플리카셋 확인 (묶인 정보 확인)
 4. 이중화 테스트
```

1. 서버 3대 구성 
```
<1번 서버>
"C:\Program Files\MongoDB\Server\3.4\bin\mongod" --replSet group1 --port 40001 --logpath "C:\UMC\log\data1.log" --dbpath "C:\UMC\mongo-data1" 

<2번 서버>
"C:\Program Files\MongoDB\Server\3.4\bin\mongod" --replSet group1 --port 40002 --logpath "C:\UMC\log\data2.log" --dbpath "C:\UMC\mongo-data2" 

<3번서버>
"C:\Program Files\MongoDB\Server\3.4\bin\mongod" --replSet group1 --port 40003 --logpath "C:\UMC\log\data3.log" --dbpath "C:\UMC\mongo-data3" 
```
> --replSet : ```group1```은 리플리카 이름이 됨 <br/>
> -- port   : 포트 정보 <br/>
> --dbpath  : db 데이터 경로  <br/>
> --logpath : 로그 경로  <br/>

<br/>
<br/>

2. 리플리카셋 초기화 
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
> 이 명령어를 수행하면 리플리케이션 서버3대에 각각 정보가 설정됨.

<br/>
<br/>

3.각 서버에서 리플리카셋 구성정보 확인
```
group1:SECONDARY> rs.config()
{
        "_id" : "group1",
        "version" : 1,
        "protocolVersion" : NumberLong(1),
        "members" : [
                {
                        "_id" : 0,
                        "host" : "localhost:40001",
                        "arbiterOnly" : false,
                        "buildIndexes" : true,
                        "hidden" : false,
                        "priority" : 1,
                        "tags" : {

                        },
                        "slaveDelay" : NumberLong(0),
                        "votes" : 1
                },
                {
                        "_id" : 1,
                        "host" : "localhost:40002",
                        "arbiterOnly" : false,
                        "buildIndexes" : true,
                        "hidden" : false,
                        "priority" : 1,
                        "tags" : {

                        },
                        "slaveDelay" : NumberLong(0),
                        "votes" : 1
                },
                {
                        "_id" : 2,
                        "host" : "localhost:40003",
                        "arbiterOnly" : false,
                        "buildIndexes" : true,
                        "hidden" : false,
                        "priority" : 1,
                        "tags" : {

                        },
                        "slaveDelay" : NumberLong(0),
                        "votes" : 1
                }
        ],
        "settings" : {
                "chainingAllowed" : true,
                "heartbeatIntervalMillis" : 2000,
                "heartbeatTimeoutSecs" : 10,
                "electionTimeoutMillis" : 10000,
                "catchUpTimeoutMillis" : 60000,
                "getLastErrorModes" : {

                },
                "getLastErrorDefaults" : {
                        "w" : 1,
                        "wtimeout" : 0
                },
                "replicaSetId" : ObjectId("59e6f643369a21ffd6084473")
        }
}
group1:SECONDARY>
```
<br/> 
<br/>

4. 리플리카셋 설정 여부 확인
```
group1:SECONDARY> rs.status()
{
        "set" : "group1",
        "date" : ISODate("2017-10-18T07:04:22.583Z"),
        "myState" : 2,
        "term" : NumberLong(2),
        "syncingTo" : "localhost:40002",
        "heartbeatIntervalMillis" : NumberLong(2000),
        "optimes" : {
                "lastCommittedOpTime" : {
                        "ts" : Timestamp(1508310252, 1),
                        "t" : NumberLong(2)
                },
                "appliedOpTime" : {
                        "ts" : Timestamp(1508310252, 1),
                        "t" : NumberLong(2)
                },
                "durableOpTime" : {
                        "ts" : Timestamp(1508310252, 1),
                        "t" : NumberLong(2)
                }
        },
        "members" : [
                {
                        "_id" : 0,
                        "name" : "localhost:40001",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 960,
                        "optime" : {
                                "ts" : Timestamp(1508310252, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDurable" : {
                                "ts" : Timestamp(1508310252, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDate" : ISODate("2017-10-18T07:04:12Z"),
                        "optimeDurableDate" : ISODate("2017-10-18T07:04:12Z"),
                        "lastHeartbeat" : ISODate("2017-10-18T07:04:22.070Z"),
                        "lastHeartbeatRecv" : ISODate("2017-10-18T07:04:20.984Z"),
                        "pingMs" : NumberLong(0),
                        "syncingTo" : "localhost:40003",
                        "configVersion" : 1
                },
                {
                        "_id" : 1,
                        "name" : "localhost:40002",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 1168,
                        "optime" : {
                                "ts" : Timestamp(1508310252, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDurable" : {
                                "ts" : Timestamp(1508310252, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDate" : ISODate("2017-10-18T07:04:12Z"),
                        "optimeDurableDate" : ISODate("2017-10-18T07:04:12Z"),
                        "lastHeartbeat" : ISODate("2017-10-18T07:04:21.955Z"),
                        "lastHeartbeatRecv" : ISODate("2017-10-18T07:04:22.516Z"),
                        "pingMs" : NumberLong(0),
                        "electionTime" : Timestamp(1508309206, 1),
                        "electionDate" : ISODate("2017-10-18T06:46:46Z"),
                        "configVersion" : 1
                },
                {
                        "_id" : 2,
                        "name" : "localhost:40003",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 1171,
                        "optime" : {
                                "ts" : Timestamp(1508310252, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDate" : ISODate("2017-10-18T07:04:12Z"),
                        "syncingTo" : "localhost:40002",
                        "configVersion" : 1,
                        "self" : true
                }
        ],
        "ok" : 1
}
group1:SECONDARY>

```
<br/> 
<br/>

5. 테스트 (데이터 저장)
```
group1:PRIMARY>for (var i = 1; i <= 10; i++) {
...    db.test.insert( { x : i } )
... }
```
> 저장은 PRIMARY에서만 저장됨.

<br/> <br/>

7. 각서버에서 데이터 조회되는지 확인함. 
```
// SECONDARY에서 
group1:SECONDARY> db.test.find()
{ "_id" : ObjectId("59e6f8277abc46052b9b38f3"), "x" : 1 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f4"), "x" : 2 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f8"), "x" : 6 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38fb"), "x" : 9 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38fc"), "x" : 10 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38fa"), "x" : 8 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f5"), "x" : 3 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f6"), "x" : 4 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f9"), "x" : 7 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f7"), "x" : 5 }
{ "_id" : ObjectId("59e6f8517abc46052b9b38fe"), "x" : 11 }
{ "_id" : ObjectId("59e6f8517abc46052b9b3902"), "x" : 15 }
{ "_id" : ObjectId("59e6f8517abc46052b9b38fd"), "x" : 10 }
{ "_id" : ObjectId("59e6f8517abc46052b9b3901"), "x" : 14 }
{ "_id" : ObjectId("59e6f8517abc46052b9b3900"), "x" : 13 }
{ "_id" : ObjectId("59e6f8517abc46052b9b38ff"), "x" : 12 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b0"), "x" : 1 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b1"), "x" : 2 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b2"), "x" : 3 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b6"), "x" : 7 }
Type "it" for more
group1:SECONDARY>

// PRIMARY에서 
group1:PRIMARY> db.test.find()
{ "_id" : ObjectId("59e6f8277abc46052b9b38f3"), "x" : 1 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f4"), "x" : 2 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f5"), "x" : 3 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f6"), "x" : 4 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f8"), "x" : 6 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f7"), "x" : 5 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38f9"), "x" : 7 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38fb"), "x" : 9 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38fa"), "x" : 8 }
{ "_id" : ObjectId("59e6f8277abc46052b9b38fc"), "x" : 10 }
{ "_id" : ObjectId("59e6f8517abc46052b9b38fd"), "x" : 10 }
{ "_id" : ObjectId("59e6f8517abc46052b9b38fe"), "x" : 11 }
{ "_id" : ObjectId("59e6f8517abc46052b9b38ff"), "x" : 12 }
{ "_id" : ObjectId("59e6f8517abc46052b9b3902"), "x" : 15 }
{ "_id" : ObjectId("59e6f8517abc46052b9b3900"), "x" : 13 }
{ "_id" : ObjectId("59e6f8517abc46052b9b3901"), "x" : 14 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b0"), "x" : 1 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b1"), "x" : 2 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b2"), "x" : 3 }
{ "_id" : ObjectId("59e6f925281fda23d215f8b3"), "x" : 4 }
Type "it" for more
group1:PRIMARY>
```

> rs.slaveOk() 명령어를 수행하지 않은 경우 수행함. 


<hr/>

#1. 마스터 서버 확인 방법 
```
group1:PRIMARY> db.runCommand("ismaster")
{
        "hosts" : [
                "localhost:40001",
                "localhost:40002",
                "localhost:40003"
        ],
        "setName" : "group1",
        "setVersion" : 1,
        "ismaster" : true,
        "secondary" : false,
        "primary" : "localhost:40001",
        "me" : "localhost:40001",
        "electionId" : ObjectId("7fffffff0000000000000007"),
        "lastWrite" : {
                "opTime" : {
                        "ts" : Timestamp(1508376581, 1),
                        "t" : NumberLong(7)
                },
                "lastWriteDate" : ISODate("2017-10-19T01:29:41Z")
        },
        "maxBsonObjectSize" : 16777216,
        "maxMessageSizeBytes" : 48000000,
        "maxWriteBatchSize" : 1000,
        "localTime" : ISODate("2017-10-19T01:29:48.595Z"),
        "maxWireVersion" : 5,
        "minWireVersion" : 0,
        "readOnly" : false,
        "ok" : 1
}
group1:PRIMARY>
```

#2. 마스터 서버 확인 방법 
```
group1:PRIMARY> rs.status().members.find(r=>r.state===1).name
localhost:40001
group1:PRIMARY>
```

#3. 클라이언트에서 replica에 접속하는법 
```
var mongoose = require('mongoose');

var db = mongoose.connection;
db.on('error', console.error);
db.once('open', function(){
    // CONNECTED TO MONGODB SERVER
    console.log("Connected to mongod server");
});

mongoose.connect('mongodb://localhost:40003,localhost:40001,localhost:40002/{dbname}?replicaSet={replicaname}');
// mongoose.connect('mongodb://localhost:40003,localhost:40001,localhost:40002/mongodb_tutorial3?replicaSet=group1');
```
> dbname : DB명 <br/>
> replicaname: 리플리카 이름 </br> 
> 3대중 서버가 내려가면 자동으로 MASTER가 선출되는데 클라이언트에서는 자동으로 마스터에게 쿼리를 전송하여 저장한다.