# DeepLearning 환경 셋팅
**Tool : Tensorflow 1.4 + CUDA 8.0 + cudnn 6.0**

### Nvidia Driver Setting
```bash 
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-367
```   

### CUDA + cudnn 설치
[참고[CUDA8.0+cudnn6.0]](https://yunsangq.github.io/articles/2017-02/Ubuntu-16.04(64bit),-CUDA-8.0,-cuDNN-5.1-Install)  
[참고[CUDA9.0+cudnn7.1]](http://yahwang.tk/posts/37) 
[참고2[CUDA9.0+cudnn7.1]](http://goodtogreate.tistory.com/entry/TensorFlow-GPU-%EB%B2%84%EC%A0%84-%EC%9A%B0%EB%B6%84%ED%88%AC-1604%EC%97%90-%EC%84%A4%EC%B9%98-%ED%95%98%EA%B8%B0)

### VirtualEnv + Tensorflow 설치
[참고](http://webnautes.tistory.com/1046)   
* Virtual Environment 설명 [참고](https://dojang.io/mod/page/view.php?id=1168)   

### Pycharm 설치
* gpu 에러 시   
```bash
sudo ldconfig /usr/local/cuda/lib64
```   

### OpenCV 설치
[참고](http://webnautes.tistory.com/1030)   
* python3 에서 import cv2 에러시, 해당파일(/opt/ros/kinetic/lib/python2.7/dist-packages/cv2.so) 삭제
* or, [참고](https://stackoverflow.com/questions/48039563/import-error-ros-python3-opencv)   

### YOLO 설치
[참고](https://pjreddie.com/darknet/yolo/)
* opencv version : 3.4.0
* custom object training 방법 [참고](https://timebutt.github.io/static/how-to-train-yolov2-to-detect-custom-objects/)


### Docker 설치
[ref](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)
[ref2](https://hiseon.me/2018/02/19/install-docker/)
* Error case even after sending command related to 'authority'    
  ```bash
     sudo snap connect docker:home   
     sudo addgroup --system docker   
     sudo adduser $USER docker   
     newgrp docker   
     sudo apt-get install snap   
     sudo snap disable docker   
     sudo snap enable docker     
   ```

### 한글셋팅
[참고](https://yunsangq.github.io/articles/2017-02/ubuntu-keyboard)
