# Sdaia Development [![Build Status](https://img.shields.io/travis/npm/npm/latest.svg?style=flat-square)](https://travis-ci.org/npm/npm) [![npm](https://img.shields.io/npm/v/npm.svg?style=flat-square)](https://www.npmjs.com/package/npm)[![Build status](https://badge.buildkite.com/9d47704d03d4c9c2341a9017b000d2e14fabc97ef788edf1cb.svg?branch=main)](https://buildkite.com/hazenai/sdaia-dev)

> Repository containing all development work for Sdaia project
<img src="./images/logo.png" alt="Logo of the project" align="right">
## Github Guidelines

1. Branches will always branch out from develop branch.
2. Update your local develop branch and do an interactive rebase before pushing your feature and making a Pull Request. [merging vs rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
3. Use feature branches. [Feature Branches](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow)
4. Before making a Pull Request, make sure your feature branch builds successfully and passes all tests.
5. Write meaningful description of all Pull Requests.
6. Write meaningful commit messages and use commit description where helpful.

## Resources
1. You can browse the available engines at `sftp://khurram@10.1.10.30/Data/ToDropbox/Packages/SerializationPipeline/serialized_engines/TRT85017_CU118/x86/T4/`.
2. You can browse the engines used in releases at `sftp://khurram@10.1.10.30/Data/ToDropbox/Packages/dependencies/sdaia/`.
3. You can see Sdaia's mermaid diagram at `hazen@10.1.10.239:/home/hazen/notes/notes/Sdaia Diagram.md`.

## Engine Seralization
Engine(s) need to be separately seiralized for each device. To serialize an engine for your own machine, follow these steps:
1. Run the image:
```bash
docker run --privileged --name serialization-vhl-lp --ipc host --gpus all -it --shm-size=12g -v /home/hazen/projects/serialization/:/workspace hazenai/experiments:trt85017_cu118_py38_x86
```
2. Download the weights (.pt) file from **ftp://khurram:khurram\@hazaennas.local/Data/ToDropbox/Packages/SerializationPipeline/serialized_engines/TRT85017_CU118/x86/T4/** and place in **torch_weights/**
3. Go to the correct commit (see the readme.txt file from where you got .pt weights)
4. Run **./utils/setup.sh**
5. Run **./utils/create_artifacts.sh <path/to/weights>**
6. Encrypt (optional):
```bash
openssl enc -aes-256-cbc -nosalt -in <serialized.trt> -out <encrypted> -K <key> -iv <IV> -p
```

## Development

> ***Note:*** You wll need access to *nvcr.io* and *us-central1-docker.pkg.dev* to build the container.

The end-to-end Sdaia pipeline consists of four distinct components:
1. The rocketmq client
2. The core pipeline
3. The RTSP server(s)
4. The HTTP request client

Follow these steps to run each of them separately:

### RocketMQ Client
The core pipeline will publish vehicle crops to this client. You need to run the broker, the nameserver and the consumer program.  
1. Download the image:
```bash
docker pull hazenai/experiments:rocketmq_4.9.3-alpine
```
1. Clone the consumer program:
```bash
git clone https://github.com/hazenai/devops-utils.git
cd devops-utils/utils/rocketmq
```
2. Change the `brokerIP1` in *broker.conf* to your machines local ip.
3. To run the broker:
```bash
docker run -d --rm --name rmqbroker \
--network host \
-e NAMESRV_ADDR=10.1.10.239:9876 \
-e JAVA_OPT_EXT="-server -Xms4g -Xmx4g -XX:MaxDirectMemorySize=8g" \
-v $(pwd)/broker.conf:/broker.conf \
hazenai/experiments:rocketmq_4.9.3-alpine \
sh mqbroker -c /broker.conf
```
2. To run the nameserver:
```bash
docker run -d --rm --name rmqnamesrv \
--network host \
hazenai/experiments:rocketmq_4.9.3-alpine \
sh mqnamesrv
```
3. Run the consumer program:
```bash
go build .
./consumer
```

> ***Note:*** The consumer program may exit if the "test_sdaia" topic does not exist. The topic will be created when the core pipeline runs.

### Core Pipeline
The core reads frames from the RTSP server and publishes crops of vehicles to the RocketMQ client. To run the core pipeline locally, follow these steps:
1. Clone the repository:
```bash
git clone https://github.com/hazenai/Sdaia_Dev.git
```
2. Checkout to the desired branch
3. Install the Nvidia container toolkit (refer to the [install guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html))
4. Open VSCode. Install the [VSCode Devcontainers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) if not already installed, run the **Dev Containers: Open Folder in Container...** command, and select the root of Sdaia_Dev.
5. Once the container is built, navigate to */workspace/core/build* and run:
```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j$(nproc) corerunner
```
5. Define the required shell environment variables:
```bash
export HOST_NAME=10.1.10.1
export DOCKER_ENV=development
export LOW_FPS_TIMEOUT=30
export HOST_PORT=8000
export TASK_NAME=algorithm
export KEEPALIVE_TIME=30
export MQ_NAMESRV=10.1.10.1:9876
export LOW_FPS_THRESHOLD=10
export STREAM_STOPPED_TIMEOUT=10
export APP_VERSION="Sdaia_Vehicle_Counting:Dev"
export MAX_RETRY_STREAM_STOPPED=15
export MAX_RETRY_STREAM_NOT_OPENED=3
export COUNT_INTERVAL=15
export ANNOTATE_RESULT=true
export LICENCE_SERVER_ADDR=192.168.122.33
export DUPLICATE_TIMEOUT_SECS=300
export CONFIDENCE_THR_OVERRIDE=0.6
export MQ_TOPIC_NAME="340833232343243243"
export LOW_PLATE_SCORE_DEFAULT=0
export LOW_PLATE_SCORE_THRESH=0.5
```
> ***Note:*** `MQ_NAMESRV` must match the `ip:port` of the RocketMQ client in step 1. The default port for rocketmq is 9876.

6. Run the core pipeline:
```
./src/corerunner
```

7. View the logs:
```bash
/Nanolog/runtime/decompressor decompress ../../logs/nano_log
```

### RTSP Servers
To run RTSP streams locally:
```bash
cd sdaia-utils/rtsp-server
./build.sh
./run_rtsp_servers.sh <file1.mp4> [file2.mp4 ...]
```

Verify that the streams are working correctly:
```bash
gst-launch-1.0 -v rtspsrc location=rtsp://127.0.0.1:8554/stream ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! autovideosink
```

> ***Note:*** The streams will also be accessible from local network using your machine's local ip.

### HTTP Client
This client is used to initiate a video processing request. The request contains URL of an RTSP stream.  
Edit *video_request_config.json* as required, then run:
```bash
cd sdaia-utils/http-client
python3 video_request.py
```

## Profiling

### Hz Monitor
Hz monitor is a porgram to measure the resource consumption of a process. It creates a *monitor.log* file which contains information about the system and a *metrics.csv* file which contains resource usage metrics (metrics are appending periodically). See the [hz-monitor README]() for insallation steps.

### Resource Consumption Report
*sdaia-utils/resource-consumption-report* creates a pdf report that contains resource consumption metrics, number of published results and metrics related to framerate of the inference system.  
To create a report, run the core pipeline with *sdaia-utils/hz-monitor* as follows:
```bash
hz-monitor ./src/corerunner 1
```

Then follow the steps in [Getting Started guide](#Development) to process an RTSP stream.
After running for the desried duration, terminate the core pipeline and create a *log.txt* file:
```bash
/Nanolog/runtime/decompressor decompress nano_logs > log.txt
```

Finally, generate the pdf report:
```bash
cd sdaia-utils/resource-consumption-report
pip install -r requirements.txt
python3 make_pdf_report.py <path/to/metrics.csv> <path/to/monitor.log> <path/to/log.txt>
```

| ***Note:*** You may replace *monitor.log* in the above command with any text file that should be added to the report in its entirety.

### Visualization
To only visualize the framerate of the inference system over time, first write all nano logs to a text file, then run:
```bash
cd sdaia-utils/visualization
pip install -r requirements.txt
python3 viz_fps log.txt 1.25
```

To only visualize the number of published results over time, first write all nano logs to a text file, then run:
```bash
cd sdaia-utils/visualization
pip install -r requirements.txt
python3 viz_pulished_results.py log.txt
```

## Testing

To run a test, first build the test binary:
```bash
cd core/build
make -j$(nproc) TestBin
```

Run a specific test case:
```bash
./test/unit/TestBin --gtest_filter="<test identifier>"
```

> ***Note:*** Unlike the core pipeline, all tests write nano logs to a *compressedLog* file in the current working directory.

### Frame Annotator
The frame annotator (drawer consumer of *InferneceSytemTest.MP4Debugger*) takes an mp4 file and writes annotated frames to a directory. This has the benefit of guaranteeing that no frames will be dropped. It can also be useful for manual verifying the inference pipeline.  
The *InferneceSytemTest.MP4Debugger* test can also run a metrics consumer that logs metrics related to good and potential tracks or a save consumer that saves all detections to a binary file for future use.

### Inference Stress Test
The inference stress test (*InferenceSytemTest.Stress*) runs the preprocessor, inference system and the post processor, and counts the number of frames produced, dropped and the number of result produced.  
This test can be extremely useful when used in conjunction with *hz-monitor* for gaining insight on the upper limit of framerate that the inference system can handle.

## Releases

You can view all releases on [Sdaia Releases](https://github.com/hazenai/Sdaia_Dev/releases/).

To create a new release, follow these steps:
1. Encrypt the engine:
```bash
openssl enc -aes-256-cbc -nosalt -in <serialized.trt> -out <encrypted> -K <key> -iv <IV> -p
```
2. Copy the release dependencies from `sftp://khurram@10.1.10.30/Data/ToDropbox/Packages/SerializationPipeline/serialized_engines/TRT85017_CU118/x86/T4/<engine>/`to `sftp://khurram@10.1.10.30/Data/ToDropbox/Packages/dependencies/sdaia/<engine>/` along with the encrpted engine.
3. Update dockerfile and config.yaml and push to github.
4. Create a new release in github [link](https://github.com/hazenai/Sdaia_Dev/releases/new).
5. Buildkite will start building the release image automatically [link](https://buildkite.com/hazenai/sdaia-dev).
6. Pull the new image (**hazenai/experiments:sdaia-\<tag\>**) and test on T4.
7. Save the image to a tar file:
```bash
docker save myimage | gzip > myimage.tar.gz
```
Use the naming convention `sdaia_video_<version>[_testing].tar.gz`. For example `sdaia_video_0353.tar.gz` and `sdaia_video_0353_testing.tar.gz` for releases `v0.3.53` and `v0.3.53_testing` respectively.

8. Copy the zipped image to `hasnain@10.1.10.8:/media/hasnain/Data1/hasnain/Sdaia.TarFiles/sdaia.release/` and update `hasnain@10.1.10.8:/media/hasnain/Data1/hasnain/Sdaia.TarFiles/sdaia.release/Release Notes.md`. Get the shasum of the zipped image as:
```bash
sha256sum myimage.tar.gz
```
9. Update Hasnain

## Configuration

There are two separate parts of core pipeline's configuration. The first is shell environment variables which is explained in the [Development section](#Development). The second is the *Sdaia_Dev/core/config.yaml* file which contains some release specific parameters (e.g; engine path which implicitly defines the engine version), and other general parameters which may be tuned any time (e.g; thresholds, fps_limit etc).

## Style Guide

Follow the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) for coding guidelines.
Any exceptions/deviations from it are listed below:

1. Indentation size: 4 spaces