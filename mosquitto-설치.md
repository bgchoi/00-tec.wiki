# mosquitto 설치 
- centos7

1. download 

```
]$ wget http://mosquitto.org/files/source/mosquitto-1.4.14.tar.gz
]$ tar xvfz mosquitto-1.4.14.tar.gz
]$ cd mosquitto-1.4.14
```

2. modify config.mk WITH_SVR, prefix부분 수정
```
#WITH_SRV:=yes
WITH_SRV:=no

#prefix=/usr/local
prefix=/home/bkchoi/software/mosquitto-install
```

3. modify Makefile 상단에 아래 내용 추가함.
```
DESTDIR=/home/bkchoi/software/mosquitto-install
```

4. 컴파일 
```
]$ make
]$ make install
```

5. 환경변수 설정
```
vi .bashrc
MOSQUITTO_HOME=/home/bkchoi/software/mosquitto-install
PATH=$PATH:$MOSQUITTO_HOME/bin:$MOSQUITTO_HOME/sbin:$MOSQUITTO_HOME/lib
LD_LIBRARY_PATH=$MOSQUITTO_HOME/lib

```

6. 실행 및 테스트  
```
# mosquitto broker 실행
]$ mosquitto  -c /home/bkchoi/software/mosquitto-install/etc/mosquitto/mosquitto.conf

# publisher 실행 
]$ mosquitto_pub -h "localhost" -t siSampleTopic/200 -m "Hello world" -u admin -P admin1234

# producer 실행 
]$ mosquitto-install]$ mosquitto_sub -h localhost -t siSampleTopic/# -u admin -P admin1234
```

7.  방화벽 오픈
```
]$ iptables -I INPUT -m tcp -p tcp --dport 1883 -j ACCEPT

```
