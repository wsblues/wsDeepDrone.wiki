**Docker for Nvidia Trailnet Simulator !!**   

Nvidia Trailnet 시뮬레이션을 위한 docker [[Nvidia github 참고]](https://github.com/nvidia-jetson/redtail/wiki/testing-in-simulator)    
   

* Prerequisite   
  * Docker   
  * Nvidia Docker (v1)   
    (v2 issues: OpenGL driver etc.)
  * Downloaded file : "TensorRT 3.0.4 for Ubuntu 16.04 and CUDA 9.0 tar package"

### Building Docker image
우선, redtail/tools/simulation/docker 폴더로 이동 후, 다음과 같이 실행
```bash
./build_redtail_image.sh <path to TensorRT-3.0.4 tar file>   
ex) build_redtail_image.sh /home/downloads/TensorRT-3.0.2.Ubuntu-16.04.3.x86_64.cuda-9.0.cudnn7.0.tar.gz    
```   
      

빌딩이 완료된 후, docker 이미지 확인
```bash
$ docker images   
REPOSITORY                     TAG                            IMAGE ID            CREATED             SIZE   
nvidia-redtail-sim             kinetic-v2                     b23157eb05e7        21 hours ago        7.59GB   
```   

### Creating Container   
redtail/tools/simulation 폴더 내에 있는 run_redtail_docker.sh를 실행   
3개의 옵션 파라미터 존재
```Bash
run_redtail_docker.sh [container_name] [host_data_dir] [container_data_dir]
```
  * container_name     : 컨테이너 명(default: redtail-sim)   
  * host_data_dir      : 컨테이너에 마운트할 host 내의 폴더 전체 경로(default: /data)   
  * container_data_dir : host_data_dir이 맵핑될 컨테이너 내 폴더 전체 경로   

**Note** : 모든 장치는 컨테이너 시작전에 모두 연결되어야 함(e.g.: 카메라, 조이스틱)   

### Building Components   



