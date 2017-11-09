# 개요
 - MQTT는 경량의 Publish/Subscribe(Pub/Sub) 메시징 프로토콜이다.

# 특징
 - 발행/구독은 토픽(topic)을 기반으로 동작한다.
 - 토픽은 /를 이용한 계층적으로 구성할 수 있다. <br/>
   ex) 
   ```
    (1) sensors/tv/temperature/cpu
                              /memo
                              /disk

    (2) sendors/tv/#
    (3) sendors/+/+/cpu/#

    ```
