
## 모니터링 셋팅
- EC2
- RDS

---

## EC2에 CloudWatch Agent 역할 부여
![image](https://github.com/user-attachments/assets/d6181c56-6690-4b9c-8c51-1babb17e332d)

![image](https://github.com/user-attachments/assets/4a687b1c-8cd9-43f6-a9de-5ca2755a4687)

![image](https://github.com/user-attachments/assets/c3e448bf-5e36-4043-ad94-85739693b3ef)

![image](https://github.com/user-attachments/assets/f474663e-45ca-40c1-ae98-856345c99f74)

![image](https://github.com/user-attachments/assets/1aa7efad-82e7-4436-b5e2-27d3d9c0c61b)

---

## EC2에 CloudWatch Agent 설치
```shell
# Ubuntu x86-64 Cloudwatch Agent 다운로드
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb

# 다운받은 패키지 설치
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```

---

## EC2 Cloud Watch Agent 설정
```shell
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```
```shell
================================================================
= Welcome to the Amazon CloudWatch Agent Configuration Manager =
=                                                              =
= CloudWatch Agent allows you to collect metrics and logs from =
= your host and send them to CloudWatch. Additional CloudWatch =
= charges may apply.                                           =
================================================================
On which OS are you planning to use the agent?
1. linux
2. windows
3. darwin
default choice: [1]:
1
Trying to fetch the default region based on ec2 metadata...
I! imds retry client will retry 1 timesAre you using EC2 or On-Premises hosts?
1. EC2
2. On-Premises
default choice: [1]:
1
Which user are you planning to run the agent?
1. cwagent
2. root
3. others
default choice: [1]:
2
Do you want to turn on StatsD daemon?
1. yes
2. no
default choice: [1]:
2
Do you want to monitor metrics from CollectD? WARNING: CollectD must be installed or the Agent will fail to start
1. yes
2. no
default choice: [1]:
2
Do you want to monitor any host metrics? e.g. CPU, memory, etc.
1. yes
2. no
default choice: [1]:
1
Do you want to monitor cpu metrics per core?
1. yes
2. no
default choice: [1]:
1
Do you want to add ec2 dimensions (ImageId, InstanceId, InstanceType, AutoScalingGroupName) into all of your metrics if the info is available?
1. yes
2. no
default choice: [1]:
1
Do you want to aggregate ec2 dimensions (InstanceId)?
1. yes
2. no
default choice: [1]:
1
Would you like to collect your metrics at high resolution (sub-minute resolution)? This enables sub-minute resolution for all metrics, but you can customize for specific metrics in the output json file.
1. 1s
2. 10s
3. 30s
4. 60s
default choice: [4]:
4
Which default metrics config do you want?
1. Basic
2. Standard
3. Advanced
4. None
default choice: [1]:
1
Current config as follows:
{
        "agent": {
                "metrics_collection_interval": 60,
                "run_as_user": "root"
        },
        "metrics": {
                "aggregation_dimensions": [
                        [
                                "InstanceId"
                        ]
                ],
                "append_dimensions": {
                        "AutoScalingGroupName": "${aws:AutoScalingGroupName}",
                        "ImageId": "${aws:ImageId}",
                        "InstanceId": "${aws:InstanceId}",
                        "InstanceType": "${aws:InstanceType}"
                },
                "metrics_collected": {
                        "disk": {
                                "measurement": [
                                        "used_percent"
                                ],
                                "metrics_collection_interval": 60,
                                "resources": [
                                        "*"
                                ]
                        },
                        "mem": {
                                "measurement": [
                                        "mem_used_percent"
                                ],
                                "metrics_collection_interval": 60
                        }
                }
        }
}
Are you satisfied with the above config? Note: it can be manually customized after the wizard completes to add additional items.
1. yes
2. no
default choice: [1]:
1
Do you have any existing CloudWatch Log Agent (http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AgentReference.html) configuration file to import for migration?
1. yes
2. no
default choice: [2]:
2
Do you want to monitor any log files?
1. yes
2. no
default choice: [1]:
2
Do you want the CloudWatch agent to also retrieve X-ray traces?
1. yes
2. no
default choice: [1]:
2
Existing config JSON identified and copied to:  /opt/aws/amazon-cloudwatch-agent/etc/backup-configs
Saved config file to /opt/aws/amazon-cloudwatch-agent/bin/config.json successfully.
Current config as follows:
{
        "agent": {
                "metrics_collection_interval": 60,
                "run_as_user": "root"
        },
        "metrics": {
                "aggregation_dimensions": [
                        [
                                "InstanceId"
                        ]
                ],
                "append_dimensions": {
                        "AutoScalingGroupName": "${aws:AutoScalingGroupName}",
                        "ImageId": "${aws:ImageId}",
                        "InstanceId": "${aws:InstanceId}",
                        "InstanceType": "${aws:InstanceType}"
                },
                "metrics_collected": {
                        "disk": {
                                "measurement": [
                                        "used_percent"
                                ],
                                "metrics_collection_interval": 60,
                                "resources": [
                                        "*"
                                ]
                        },
                        "mem": {
                                "measurement": [
                                        "mem_used_percent"
                                ],
                                "metrics_collection_interval": 60
                        }
                }
        }
}
Please check the above content of the config.
The config file is also located at /opt/aws/amazon-cloudwatch-agent/bin/config.json.
Edit it manually if needed.
Do you want to store the config in the SSM parameter store?
1. yes
2. no
default choice: [1]:
2
Program exits now.
```

---

## EC2 Cloud Watch Agent 실행
```shell
## 실행
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json

## 실행 확인
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status
```

---

## Cloud Watch 에서 EC2 관련 메트릭이 잘 수집되는지 확인
![image](https://github.com/user-attachments/assets/616ccbb9-942d-41c5-b3ce-bc2c88275161)

- CloudWatch -> 지표 -> 모든 지표

![image](https://github.com/user-attachments/assets/3580219d-d596-497d-9542-4b2f5b087fde)

- InstanceId

![image](https://github.com/user-attachments/assets/10d0c46a-1387-450f-a4b3-469ba05654dd)

---

## EC2 세부 모니터링 설정
- EC2에 기본적으로 설정되어 있는 모니터링은 5분 간격으로 메트릭(CPU 등)을 수집한다.
- 부하 테스트를 통해 정확한 모니터링을 하기 위해 5분 간격이 아닌 1분 간격으로 메트릭을 수집하게끔 바꿔야한다.

![image](https://github.com/user-attachments/assets/3316a92e-06c2-4944-b81b-1fbd6ad6e75a)

- EC2 인스턴스 -> 모니터링 -> 세부모니터링 관리

![image](https://github.com/user-attachments/assets/24fd748c-c710-4d95-91bf-286c068b105b)

- 활성화


---

## RDS 모니터링은?
- EC2와 비슷하게 RDS도 생성하면 기본적으로 수집하는 지표들이 있다.
  - CPU 사용률 (CPUUtilization)
  - FreeableMemory (사용 가능한 메모리 용량)
  - 등등

![image](https://github.com/user-attachments/assets/ae050415-1448-41a9-9e61-097a3b716c24)

RDS는 별도의 설정을 하지 않더라도 1분 간격으로 지표를 수집하기 때문에 별도의 설정을 추가적으로 해주지 않아도 된다. 

---


