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