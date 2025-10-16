## Login
username: hazen
password: ehab

## 1. Run the consumer
1. switch to project directory
```bash
cd ~/projects/sdaia-consumer
```
2. start the rocketmq broker
```bash
docker run --rm --name rmqbroker \
--network host \
-e NAMESRV_ADDR=10.1.10.239:9876 \         
-v $(pwd)/broker.conf:/broker.conf \
hazenai/experiments:rocketmq_4.9.3-alpine \
sh mqbroker -c /broker.conf
```
3. start the rocketmq name server
```bash
docker run --rm --name rmqnamesrv \
--network host \
hazenai/experiments:rocketmq_4.9.3-alpine \
sh mqnamesrv
```
4. start the consumer
```bash
./sdaia-consumer
```
The published images will be saved to ***published/*** 
##### Stop the broker
Interrupt 3 times
##### Stop the name server
Interrupt 3 times

## 2. Published results paths
1. results of original v0.3.53: ***~/projects/sdaia-consumer/published.v0353/***
2. results of updated code: ***~/projects/sdaia-consumer/published.250/***

## 3. Run local RTSP stream
```bash
cd ~/projects/gst_stream_handler
./scripts/run_rtsp_servers.sh ~/Downloads/test_video/AlHajj01.mp4
```