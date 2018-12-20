ubuntu 관련 기본 설치 정보 및 이슈사항 정리

# ubuntu 기타 셋팅 관련
## 한글셋팅
[참고](https://yunsangq.github.io/articles/2017-02/ubuntu-keyboard)

## Docker 설치
Docker CE(개발자 위한 무료버전)   
[ref](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)
[ref2](https://hiseon.me/2018/02/19/install-docker/)   
   * 오래된 버전이 있는 경우 삭제   
    ```bash
    sudo apt-get remove docker docker-engine docker.io
    ```
#### Set up the repository   
1. apt 패키지 업데이트   
   ```bash
   sudo apt-get update && sudo apt-get install \
        apt-transport-https \
        ca-certificates \
        curl \
        software-properties-common
   ```
2. 도커 공식 GPG 키 추가   
   ```bash
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   ```
   아래와 같이 확인   
   ```bash
   sudo apt-key fingerprint 0EBFCD88   
   
   pub   4096R/0EBFCD88 2017-02-22   
         Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88   
   uid                  Docker Release (CE deb) <docker@docker.com>   
   sub   4096R/F273FCD8 2017-02-22   
   ```
3. 저장소 추가   
   ```bash
   sudo add-apt-repository \   
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \   
   $(lsb_release -cs) \   
   stable"   
   ```

#### Install Docker CE
1. 최신 docker CE 설치
   ```bash
   sudo apt-get update && sudo apt-get install docker-ce
   ```
   만약, 특정 버전 설치를 원하는 경우 [여기](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1) 참조   
   
2. 일반 사용자계정으로 docker 실행하기 위해 아래처럼 그룹 추가
   ```bash
   sudo usermod -aG docker $USER
   ```
   만약, 권한 에러가 있는 경우에는 다음을 실행 
   ```bash
   sudo snap connect docker:home   
   sudo addgroup --system docker   
   sudo adduser $USER docker   
   newgrp docker   
   sudo apt-get install snap   
   sudo snap disable docker   
   sudo snap enable docker     
   ```
3. docker ce를 제거할 경우에는 다음과 같이 실행
   ```bash
   sudo apt-get purge docker-ce
   ```
   이미지, 컨테이너 등은 자동으로 지워지지 않기 때문에, 다음과 같이 강제 삭제
   ```bash
   sudo rm -rf /var/lib/docker
   ``` 
#### 파일 복사 명령
1. host -> container   
`docker cp /path/파일 mycontainer:/path/파일`   
2. container -> host  
`docker cp mycontainer:/path/파일 /path/파일`   


# ubuntu 이슈 관련

* apt-get 이용관련 에러시 : 기존 리스트 정보 모드 삭제 후 재설치   
```bash
sudo rm -rf /var/lib/apt/lists/*
sudo apt-get update
```   
# av install 관련 해결
```bash
# Get PyAV from GitHub.   
$ git clone git@github.com:mikeboers/PyAV.git   
$ cd PyAV   
   
# Prep a virtualenv.   
$ source scripts/activate.sh   
   
# Install basic requirements.   
$ pip install -r tests/requirements.txt   
   
# Optionally build FFmpeg.   
$ ./scripts/build-deps   
   
# Build PyAV.   
$ make   
# or   
$ python setup.py build_ext --inplace   
```
Note: 위 방법으로 설치하였을 경우, 미리 셋팅되어있는 가상환경에 설치되므로, 관련 프로그램을 해당 가상환경에서 운용해야 함.   

# ffmpeg를 별도로 셋팅하고 싶은 경우
[ref](http://b1ix.net/184)