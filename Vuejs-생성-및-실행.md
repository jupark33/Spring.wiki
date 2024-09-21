* vuejs 생성, 실행 및 외부 접속 허용  
```console
npm create vue@latest
mkdir myapp
cd myapp
npm install
npm run dev -- --host
```
  
* Dockerfile
```txt
FROM node:latest
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
RUN npm install -g http-server
EXPOSE 8080
CMD [ "http-server", "dist" ]
```
  
* docker 이미지 빌드  
```console
docker build -t myapp .
```
  
* docker 컨테이너 실행
```console
docker run -d -p 8080:8080 --name myapp-c myapp
```
  
* 접속 성공  
![접속성공](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/k8s/01.docker_vuejs_%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%EC%8B%A4%ED%96%89%EC%84%B1%EA%B3%B5.PNG)