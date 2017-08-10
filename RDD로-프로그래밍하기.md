## RDD로 프로그래밍하기 

**RDD(Resilient Distributed Dataset)란**

: 분산되어 있는 변경불가능한 객체 모음 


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