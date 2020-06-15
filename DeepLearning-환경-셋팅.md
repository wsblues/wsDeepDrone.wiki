# DeepLearning 환경 셋팅
**Tool : CUDA 10.0 + cudnn 7.6**   
[Autoinstall Ref](https://smprlab.tistory.com/29)   

## Nvidia Driver Setting
```bash 
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-440
```   

## CUDA & Cudnn Setting 
[참고[CUDA10.2+cudnn7.6.5]](https://leesh0523.tistory.com/entry/NDIVIA-Driver-CUDA-cuDNN-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)    
* Instead of autoinstall, apply apt get.      
* After installation, add following comments into .bashrc.   
```bash   
export PATH=/usr/local/cuda-10.1/bin${PATH:+:${PATH}}   
export LD_LIBRARY_PATH=/usr/local/cuda-10.1/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}   
```    
* To check the path setting   
```bash   
$PATH   
```


* Verification of CUDA
```bash
cat /usr/local/cuda/version.txt   
or   
nvcc --version   
```
* Verification of cudnn   
```bash
cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2   
or   
cat /usr/include/cudnn.h | grep CUDNN_MAJOR -A 2   
```
   
## Docker Setting
[Docker Ref](https://hiseon.me/linux/ubuntu/install-docker/)   


**Tool : Tensorflow 1.4 + CUDA 8.0 + cudnn 6.0**

## CUDA + cudnn 설치
[참고[CUDA8.0+cudnn6.0]](https://yunsangq.github.io/articles/2017-02/Ubuntu-16.04(64bit),-CUDA-8.0,-cuDNN-5.1-Install)  
[참고[CUDA9.0+cudnn7.1]](http://yahwang.tk/posts/37) 
[참고2[CUDA9.0+cudnn7.1]](http://goodtogreate.tistory.com/entry/TensorFlow-GPU-%EB%B2%84%EC%A0%84-%EC%9A%B0%EB%B6%84%ED%88%AC-1604%EC%97%90-%EC%84%A4%EC%B9%98-%ED%95%98%EA%B8%B0)

## VirtualEnv + Tensorflow 설치
[참고](http://webnautes.tistory.com/1046)   
* Virtual Environment 설명 [참고](https://dojang.io/mod/page/view.php?id=1168)   
* VirtualEnv 사용법   
   * 설치 : `$ pip3 install virtualenv # for 3.5`
   * 생성 : `$ virtualenv [venv명] --python=python3.5 # (or, --python=python3)`   
   * 활성화 : `$ . ~/venv명/bin/activate`   
   * 모듈 리스트 저장 : `$ pip freeze > requirements.txt`  
   * 종료 : `$ deactivate` 

## Pycharm 설치
* gpu 에러 시   
```bash
sudo ldconfig /usr/local/cuda/lib64
```   

## OpenCV 설치
[참고](http://webnautes.tistory.com/1030)   
* python3 에서 import cv2 에러시   
   * 임시로 해당 파이썬 파일에서 경로변경   
     ```bash
     sys.path.remove('/opt/ros/kinetic/lib/python2.7/dist-packages')   
     ```
   * 또는 해당파일(/opt/ros/kinetic/lib/python2.7/dist-packages/cv2.so) 삭제
   * 또는 [참고](https://stackoverflow.com/questions/48039563/import-error-ros-python3-opencv)   

## YOLO 설치
[참고](https://pjreddie.com/darknet/yolo/)
* opencv version : 3.4.0
* custom object training 방법 [참고](https://timebutt.github.io/static/how-to-train-yolov2-to-detect-custom-objects/)
* url 경우: ... cfg/coco.data cfg/yolo.cfg yolo.weights http://192.168.0.61:8080/video?dummy=param.mjpg -i 0

## caffe 설치
[[참고]](https://chunml.github.io/ChunML.github.io/project/Installing-Caffe-Ubuntu/)   
[설치 에러 시 참고1](https://github.com/Hahnnz/Caffe_Tutorial/wiki/0.-Caffe-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95)   
[설치 에러시 참고2](http://iamyoonkim.tistory.com/6)
### * hdf5 에러
```bash
cd /usr/lib/x86_64-linux-gnu   
ln -s libhdf5_serial.so.8.0.2 libhdf5.so   
ln -s libhdf5_serial_hl.so.8.0.2 libhdf5_hl.so   
(caffe root directory로 이동)
gedit Makefile.config
(아래와 같이 코드를 수정)
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial/ 
LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/lib/x86_64-linux-gnu/hdf5/serial/
```

### * nvcc fatal : Unsupported gpu architecture 'compute_20'    
```bash
: remove the line -gencode arch=compute_20,code=sm_20 and -gencode arch=compute_20,code=sm_21 in Makefile.config.
```

### import 에러(google.protobuf, skimage)
```bash
pip install protobuf   
pip install scikit-image
```




