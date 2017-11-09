# 개요
 - MQTT는 경량의 Publish/Subscribe(Pub/Sub) 메시징 프로토콜이다.

# 특징
 - 발행/구독은 토픽(topic)을 기반으로 동작한다.
 - 토픽은 /를 이용한 계층적으로 구성할 수 있다. <br/>
   ```
    (1) sensors/tv/temperature/cpu
                              /memo
                              /disk

    (2) sendors/tv/#
    (3) sendors/+/+/cpu/#

    ```
  - QOS
     - 0: 메시지를 한번만 전달, 전달 여부 확인안함. 
     - 1: 메시지를 한번이상 전달, 전달 여부 확인
     - 2: 메시지를 한번만 전달, 전달 여부 보증함(TCP 4way)