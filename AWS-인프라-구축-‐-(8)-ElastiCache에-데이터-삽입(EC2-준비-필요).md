
## 조건
- EC2 환경을 구축하고나서 할 것

---

## EC2 로 파일 복사
```shell
scp -i ~/.ssh/board-system.pem ~/data/article-view-counts.txt ubuntu@{ec2 퍼블릭 ip}:/home/ubuntu/
```

## EC2 -> ElastiCache
```shell
cat article-view-counts.txt | redis-cli -h [ElastiCache 주소] -p 6379
```

---

