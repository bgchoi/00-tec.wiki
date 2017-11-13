# 패스워드 설정 방법 

1. p2.txt파일을 만든다.
```
]$ vi p2.txt

bong:bong1234
admin:admin1234

```

2. 패스워드를 암호화 한다.
```
]$ mosquitto_passwd -U p2.txt
```

3. 패스워드 파일을 확인해 보면 암호화 되었음을 알 수 있다.
```
bong:$6$01jxhL9HFYyDhmpf$N2Z+CsiZpIjXKh20fUk1Vd9743aQJT7F8D4WaCs4XInArxZ/gUfA******
```

4. 사용자 추가 및 삭제 
```
]$ mosquitto_passwd -c p2.txt admin
]$ mosquitto_passwd -D p2.txt admin
```

5. 구성파일에 p2.txt 적용하기 
```
]$ vi  mosquitto.conf

# 수정 사항 
password_file=/home/bkchoi/software/mosquitto-install/etc/mosquitto/p2.tx
allow_anonymous false
```

6. 구성파일 정보 재로딩 
```
]$ kill -HUP {PID} # 구성파일 정보 재로딩 
]$ kill -USR1 {PID} # database disk에 적제
]$ kill -USR2 {PID} # 현재 구독 트리를 출력 
```