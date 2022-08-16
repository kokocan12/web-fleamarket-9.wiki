<img width="960" alt="image" src="https://user-images.githubusercontent.com/49009864/184874639-100d04ab-15d8-4e01-a084-812bce63b0cf.png">


## 1. 프로젝트 Settings/Security/Actions/Repository secrets 설정.
<img width="1278" alt="image" src="https://user-images.githubusercontent.com/49009864/184825278-943fc99e-0ac1-4310-b2a1-f637978670a9.png">
<br/>

- HOST: AWS 퍼블릭 주소
- PRIVATE_KEY: aws 키 페어 값
- USER: ubuntu

## 2. 우분투 업데이트 커맨드
```sh
sudo apt update
sudo apt upgrade -y
sudo reboot
```

## 2. nginx 설치
```sh
sudo apt install nginx
```

## 2-1. nginx 포트 포워딩 설정
```sh
sudo vi /etc/nginx/nginx.conf
```
유저 ubuntu로 변경

기존 default 설정 제거
```
sudo rm /etc/nginx/sites-available/default
sudo rm /etc/nginx/sites-enabled/default
```

myapp.conf 생성 <br/>
sudo touch /etc/nginx/sites-available/myapp.conf
```
server {
  listen 80;
  location /api {
    proxy_pass http://127.0.0.1:4000/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
  location / {
    root   /home/ubuntu/web-fleamarket-9/client/build;
    index  index.html index.htm;
    try_files $uri /index.html;
  }
}
```

링크파일 생성
```
sudo ln -s /etc/nginx/sites-available/myapp.conf /etc/nginx/sites-enabled/myapp.conf
```
nginx재시작
```
sudo systemctl stop nginx
sudo systemctl start nginx
```

## 3. node 설치
```sh
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## 4. pm2 설치
```
sudo npm i pm2 -g 
```

## 5. server pm2 시작
```
sudo pm2 start npm --name "server" -- run start:prod
```


## 삽질의 흔적
![image](https://user-images.githubusercontent.com/6129764/184833173-7478f30a-27f8-4835-9714-8b098f29dd6d.png)
