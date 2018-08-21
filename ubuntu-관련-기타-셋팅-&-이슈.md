Guide for ubuntu biginners!!

## ubuntu 기타 셋팅 관련
### 한글셋팅
[참고](https://yunsangq.github.io/articles/2017-02/ubuntu-keyboard)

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


## ubuntu 이슈 관련

* apt-get 이용관련 에러시 : 기존 리스트 정보 모드 삭제 후 재설치   
```basy
sudo rm -rf /var/lib/apt/lists/*
sudo apt-get update
```   