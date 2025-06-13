
## 파일 복사
```shell
scp -i ~/.ssh/board-system.pem ~/data/article-view-counts.txt ubuntu@{ec2 퍼블릭 ip}:/home/ubuntu/
```

## EC2 -> ElastiCache
```shell
cat article-view-counts.txt | redis-cli -h board-system-elasticache-ro.1yjxwd.ng.0001.apn2.cache.amazonaws.com -p 6379
```
