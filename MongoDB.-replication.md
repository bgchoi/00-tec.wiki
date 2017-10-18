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
4. 리플리카셋 확인(각 서버에서 확인)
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