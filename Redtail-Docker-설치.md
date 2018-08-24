**Docker for Nvidia Trailnet Simulator !!**   

Nvidia Trailnet 시뮬레이션을 위한 docker [[Nvidia github 참고]](https://github.com/nvidia-jetson/redtail/wiki/testing-in-simulator)    
   

* Prerequisites   
  * Docker   
  * Nvidia Docker (v1)   
    (v2 issues: OpenGL driver etc.)
  * Downloaded file : "TensorRT 3.0.4 for Ubuntu 16.04 and CUDA 9.0 tar package"

## Building Docker image   

우선, [redtail github](https://github.com/NVIDIA-Jetson/redtail)에서 코드 다운로드      
redtail/tools/simulation/docker 폴더로 이동 후, 다음과 같이 실행
```bash
./build_redtail_image.sh <path to TensorRT-3.0.4 tar file>   
ex) ./build_redtail_image.sh /home/wsblues/Downloads/TensorRT-3.0.4.Ubuntu-16.04.3.x86_64.cuda-9.0.cudnn7.0.tar.gz       
```   
      

빌드 완료 후, docker 이미지 확인
```bash
$ docker images   
REPOSITORY                     TAG                            IMAGE ID            CREATED             SIZE   
nvidia-redtail-sim             kinetic-v2                     b23157eb05e7        21 hours ago        7.59GB   
```   

## Creating Container   

redtail/tools/simulation 폴더 내에 있는 run_redtail_docker.sh를 실행   
(데이터 볼륨을 통해 host_data_dir을 container_data_dir에 공유)
```Bash
./run_redtail_docker.sh [container_name] [host_data_dir] [container_data_dir]   
ex) ./run_redtail_docker.sh redtail-sim /home/wsblues/Works/TrailNet/redtail-master /root   
```
  * container_name     : 컨테이너 명(default: redtail-sim)   
  * host_data_dir      : 컨테이너에 마운트할 host 내의 폴더 전체 경로  
  * container_data_dir : host_data_dir이 맵핑될 컨테이너 내 폴더 전체 경로   

**Note** : 컨테이너 /root 디렉토리에서 파일들이 공유되었는지 확인   

**Note** : 모든 장치는 컨테이너 시작 전에 모두 연결되어야 함(e.g. 카메라, 조이스틱 등)   

## Building Components   
symlink 생성 및 component 빌드하기 위해 다음과 같이 실행   
```bash
~/build_redtail.sh <path to redtail folder in the container>
ex) ~/build_redtail.sh /root
```
(위는 다음과 같이 Symlink를 위한 용도 
`ln -s ${path}/ros/packages/caffe_ros ${CATKIN_WS}/src/`)   

## Running Components   
각 component들을 실행하기 위해, 각자 별도의 터미널을 이용하여 실행(동일한 컨테이너 연결)   

### Running Gazebo simulator   
```bash
cd ~/px4/Firmware/   
make posix_sitl_default gazebo   
```
빌드가 완료된 후, Gazebo 활성화 됨.   
**Note** : Gazebo 실행이 안되는 경우, [여기](/wsblues/wsDeepDrone/wiki/Redtail-Docker-설치#gazebo-실행-시-그래픽-이슈)를 참고

### Running MAVROS
새로운 터미널에서, 컨테이너 실행 `docker exec -it container_name bash`   

컨테이너에서 다음을 실행
```bash
cd ${CATKIN_WS}/
roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557" gcs_url:="udp://@172.17.0.1"   
```
**Note** : ifconfig or ip addr show (check Docker host IP)   
host에서 QGroundControl을 실행하면, 연결이 완료되는 것을 확인 가능.     
아래와 같은 간단한 테스트기동으로 연결 확인.   
Test 하기 위해 gazebo 컨테이너에서 엔터친 후 다음 실행(`pxh> 프롬프트 활성화`)   
```bash
commander takeoff
commander land
```


### Running Redtail Components ###
새 터미널에서 컨테이너에 접속 후, 조이스틱 연결이 되어 있는 지 확인   
(컨테이너 시작 전부터 연결이 되어 있지 않으면 확인 안됨)   
`ls /dev/input/js*`   
확인된 후 다음을 실행   
```bash
cd ${CATKIN_WS}/
rosrun joy joy_node _dev:=/dev/input/js0 _autorepeat_rate:=30 &
rosrun px4_controller px4_controller_node _altitude_gain:=2
```
Gazebo 창에서 드론 컨트롤 가능함. 
`rostopic echo /joy` : 토픽 확인 가능   

### Running DNN and controller nodes ###
가상 영상을 활용하여 DNN으로 운영하기 위해, 다음을 실행.    
1. Create catkin workspace mappings and build nodes (위 Building Components단계가 잘 된 경우, skip 가능)   
   ```bash
   ln -s /ros/packages/caffe_ros ${CATKIN_WS}/src/ # (공유된 컨테이너 디렉토리 안에서의 symlink : host-container 간 아님)
   ln -s /ros/packages/image_pub ${CATKIN_WS}/src/
   cd ${CATKIN_WS}
   catkin_make
   source devel/setup.bash
   ```
   위는 한번만 실행   
2. image publisher node(from a video)
   ```bash 
   rosrun image_pub image_pub_node _img_path:=/data/videos/trail_test.mp4   
   ```
   (연속 이미지 publish @ 30fps)
   ```bash
   rosrun image_pub image_pub_node _img_path:=/data/downloads/images/trail_right.png _pub_rate:=30 _repeat:=true   
   ```
   topic list로 토픽 확인.   
   또는 `rostopic echo -n 1 /camera/image_raw`.     

   **Note** : host에서 불러오지 못하는 경우, 컨테이너로 복사 후 실행    
3.  DNN node 실행
    ```bash
    rosrun caffe_ros caffe_ros_node __name:=trails_dnn _prototxt_path:=/root/models/TrailNet_SResNet-18.prototxt _model_path:=/root/models/TrailNet_SResNet-18.caffemodel _output_layer:=out
    ```
    **Note** : host에서 불러오지 못하는 경우, 컨테이너로 해당 파일들을 복사 후 실행   

    topic list로 /trails_dnn/network/output 토픽 확인.   
    또는, `rostopic echo /trails_dnn/network/output`.   
    여기서, data 포맷을 보기 편하도록 하기 위해 다음 python 스크립트 사용   
    ```bash
    import struct   
    data = bytearray([110, 74, 230, 58, 135, 125, 95, 60, 228, 14, 124, 63, 133, 26, 6, 61, 156, 75, 115, 63, 91, 87, 138, 60])   # <- from topic list 
    print(struct.unpack('<%df' % (len(data) / 4), data))   
    ```
    6개의 출력확인 가능(2 heads, 3-way softmax each)   

4.  DNN 활성화   
    호버 중인 드론의 모드 전환 필요   
    조이스틱 A 버튼 : DNN activated   
    조이스틱 B 버튼 : DNN disabled

## Gazebo 실행 시 그래픽 이슈
1. 다음과 같은 에러는 Graphic driver 이슈임.
   ```bash
   libGL error: failed to load driver: swrast
   ```
   이 경우, host와 동일한 드라이버를 다음과 같이 내부에 설치.    
   ```bash
   ./NVIDIA-DRIVER.run -a -N --ui=none --no-kernel-module
   ```
   **Note** : 그렇지 않으면, 인스톨러가 host 모듈을 보고 진행 중단 가능   
   **Note** : 필요 시, 파일을 실행 가능하도록 권한 설정   
   `chmod +x ./your-nvidia-file.run`   
   `nvidia-smi`로 버전 확인   

2. 또는 다음과 같은 display 에러 발생 가능
   ```bash 
   No protocol specified
   Error: couldn't open display unix:0
   ```
   이 경우, host 에서 docker file을 실행시키기 전 다음을 실행(또는, bashrc에 추가)   
   ```bash
   xhost +local:root
   ```
