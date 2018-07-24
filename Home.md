# DeepLearning 환경 셋팅
**Tool : Tensorflow 1.4 + CUDA 8.0 + cudnn 6.0**

### Nvidia Driver Setting
```bash 
$ sudo add-apt-repository ppa:graphics-drivers/ppa
$ sudo apt-get update
$ sudo apt-get install nvidia-367
```   

### CUDA + cudnn 설치
[참고](https://yunsangq.github.io/articles/2017-02/Ubuntu-16.04(64bit),-CUDA-8.0,-cuDNN-5.1-Install)   

### VirtualEnv + Tensorflow 설치
[참고](http://webnautes.tistory.com/1046)   

### Pycharm 설치
* gpu 에러 시   
```bash
$ sudo ldconfig /usr/local/cuda/lib64
```   

### Opencv 설치
[참고](http://webnautes.tistory.com/1030)   

### YOLO 설치
[참고](https://pjreddie.com/darknet/yolo/)
* opencv version : 3.4.0

### 한글셋팅
[참고](https://yunsangq.github.io/articles/2017-02/ubuntu-keyboard)