* apt-get 이용관련 에러시 : 기존 리스트 정보 모드 삭제 후 재설치   
```basy
sudo rm -rf /var/lib/apt/lists/*
sudo apt-get update
```   