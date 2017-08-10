## RDD로 프로그래밍하기 

**RDD(Resilient Distributed Dataset)란**

: `분산되어 있는 변경불가능한 객체 모음`이다. 스파크에서의 모든 작업은 새로운 RDD를 만들거나, 존재하는 RDD를 변형하거나, 결과 계산을 위해 RDD에서 연산을 호출하는 것 중의 하나로 표현한다. 그리고 내부적으로 스파크는 자동으로 RDD에 있는 데이터들을 클러스터에 분배하여 클러스터 위에서 수행하는 연산들을 병렬화한다.


- RDD 두가지 타입의 연산 

  - 트랜스 포메이션
    ```
      RDD1에서 표현시과 일치하는 데이터를 걸러내어 RDD2를 만들어 내는것
      ex) lines = sc.textFile("README.md") 
    ```
  - 액션
    ```
      RDD를 기초로 요청 프로그램에게 돌려주거나 외부 스토리지에 저장하는것 
      ex) out = lines.filter(lambda line: "Python" in line)
    ```

- 