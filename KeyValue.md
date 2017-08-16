## 키값 페어로 작업하기 

```
>>> lines = sc.textFile("README.md")
>>> pairs = lines.map(lambda x : (x.split(" ")[0], x))
>>> result = pairs.filter(lambda keyValue: len(keyValue[1]) < 5 )
>>> result.mapValues(lambda x : (x,1)).reduceByKey(lambda x,y : (x[0] + y[0], x[1] + y[1]))

```