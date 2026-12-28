# Notifications

## Steps

```bash
cd /root/lab3
docker compose up -d
sleep 10
./notify.sh
sleep 2
docker compose logs push-worker email-worker | grep SENT
```

```bash
cd /root/lab3
./notify.sh --crash
sleep 8
docker compose logs push-worker | grep -E 'SENT|CRASH'
```

```bash
cd /root/lab3
docker compose up -d push-worker email-worker
sleep 3
./notify.sh --crash
sleep 8
docker compose logs push-worker | grep -E 'SENT|CRASH|DUPLICATE'
```

```bash
cd /root/lab3
./notify.sh --crash-claim
sleep 8
docker compose logs push-worker | tail -6
```

```bash
cd /root/lab3
docker compose up -d push-worker email-worker
sleep 3
./notify.sh --crash-claim
sleep 8
docker compose logs push-worker | tail -6
```

```bash
cd /root/lab3
./notify.sh --bad-token
sleep 6
docker compose logs push-worker | grep -E 'RETRY|DEAD-LETTER'
docker exec rabbitmq rabbitmqctl list_queues name messages
```