Docker for Nvidia Trailnet Simulator !!   
[참고](https://github.com/nvidia-jetson/redtail/wiki/testing-in-simulator)   
Nvidia Trailnet 시뮬레이션을 위한 docker   

Prerequisite   
* Docker   
* Nvidia Docker (v1)   
  (v2 issues: OpenGL driver etc.)
* Downloaded file : "TensorRT 3.0.4 for Ubuntu 16.04 and CUDA 9.0 tar package"

### Redtail Docker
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
