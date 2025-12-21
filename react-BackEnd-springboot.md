* spring boot 소스코드  
[spring boot 프로젝트 소스](https://github.com/jupark33/react_backend.git)

* vscode에서 spring boot 프로젝트 생성  
vscode 에서 springboot 개발 환경 https://chick-it.tistory.com/41  
springboot sqlite https://yjh5369.tistory.com/entry/spring-boot-jpa%EC%97%90%EC%84%9C-SQLite-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95  
springboot java 버전 호환성 https://minisiri.tistory.com/113  
java 17  

* vscode에서 spring boot 개발환경 성공  
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/31_vscode_springboot_%EC%8B%A4%ED%96%89%EC%84%B1%EA%B3%B5.JPG)

* spring boot /hello URL 추가 성공  
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/32_springboot_hello%EC%B6%94%EA%B0%80%EC%84%B1%EA%B3%B5.JPG)

* vscode 에서 REST API 호출을 위한 extention 설치  
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/33_rest_client_extension%EC%84%A4%EC%B9%98.JPG)

* spring boot 로그인 POST 호출을 위한 신규 파일 생성 rest_call.http  
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/34_post%ED%98%B8%EC%B6%9C%EC%9D%84%EC%9C%84%ED%95%9C_%EA%B2%BD%EB%A1%9C%EC%99%80%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0.JPG)

* /login REST API 코드 추가 ( https://github.com/jupark33/react_backend.git )
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/35_login%EC%B2%98%EB%A6%AC%EB%A5%BC_%EC%9C%84%ED%95%9C%EC%BD%94%EB%93%9C_%EC%9E%91%EC%84%B1.JPG)

* 로그인 REST API 호출 성공
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/36_%EB%A1%9C%EA%B7%B8%EC%9D%B8post%ED%98%B8%EC%B6%9C_%EC%84%B1%EA%B3%B5.JPG)

* SPRING BOOT 3.5.9 mybatis 로 sqlite 연동 https://copilot.microsoft.com/shares/ZwiSj4gEJ5U8i2u15sjJU  

* 로그인 검증 https://copilot.microsoft.com/shares/8Fj8WiMhz9yTBBgb6Eqjp  

* sqlite 설치 - https://www.sqlite.org/download.html ,  sqlite-tools-win-x64-3510100.zip  

* spring 프로젝트 경로 F:\projects\react\demo  
```console
F:\projects\react\begin-react>sqlite3 --version
3.23.1 2018-04-10 17:39:29 4bb2294022060e61de7da5c227a69ccd846ba330e31626ebcd59a94efd14alt2
설치성공 

 F:\projects\react\demo>sqlite3
 SQLite version 3.23.1 2018-04-10 17:39:29
 Enter ".help" for usage hints.
 Connected to a transient in-memory database.
 Use ".open FILENAME" to reopen on a persistent database.
 sqlite> .open sample.db

 위의 ".open sample.db" 입력하고 엔터키 누르면 프로젝트 루트에 "sample.db" 파일이 생성됨 
```
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/37_sqlite3_db%ED%8C%8C%EC%9D%BC%EC%83%9D%EC%84%B1.JPG)

* spring boot에서 sqlite 연동위한 코드 추가  
* 하기 캡처에서 "Hikari Connection Pool"을 통해서 SQLITE에 정상 연결된 모습을 볼 수 있음  
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/38_application_properties%EC%88%98%EC%A0%95%ED%9B%84_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%A2%85%EB%A3%8C_%EA%B8%B0%EB%8F%99.JPG)

* /register REST API 호출 성공후, SQLITE DB의 테이블을 조회하여, 정상 INSERT 되었는지 확인  
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/39_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EA%B0%80_%EC%8B%9C%EC%9E%91%EB%90%98%EB%A9%B4%EC%84%9C_sqlite%EC%97%B0%EB%8F%99%EB%B0%8F_%ED%85%8C%EC%9D%B4%EB%B8%94%EC%83%9D%EC%84%B1%EC%84%B1%EA%B3%B5.JPG)
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/45_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85_REST%ED%98%B8%EC%B6%9C_%EC%84%B1%EA%B3%B5_db_%EC%A1%B0%ED%9A%8C%EC%84%B1%EA%B3%B5.JPG)

* react에서 백엔드 spring boot 호출을 위한 axios 라이브러리 설치
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/45_%EB%A6%AC%EC%95%A1%ED%8A%B8%EC%97%90%EC%84%9C_%EB%B0%B1%EC%97%94%EB%93%9C%ED%98%B8%EC%B6%9C%EC%9C%84%ED%95%9C_%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC%EC%84%A4%EC%B9%98.JPG)

* 비밀번호 복잡도 조건에 맞는 회원등록 후 로그인 시도
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/47_%EB%B9%84%EB%B2%88%EB%B3%B5%EC%9E%A1%EB%8F%84%EB%A7%9E%EB%8A%94%ED%9A%8C%EC%9B%90%EC%83%9D%EC%84%B1%ED%9B%84_%EB%A1%9C%EA%B7%B8%EC%9D%B8%EC%86%93.JPG)

* react에서 백엔드 spring boot 호출을 위한 proxy 라이브러리 설치
```console
npm install http-proxy-middleware --save
```
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/48_react%EC%99%80springboot_%EC%97%B0%EB%8F%99%EC%9C%84%ED%95%9C_proxy%EC%84%A4%EC%A0%95.JPG)

* 로그인 시도하면 CORS 오류 발생
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/49_cors_%EC%98%A4%EB%A5%98%EC%9E%84.JPG)

* react 의 소스 추가/수정  
https://github.com/jupark33/reactfirst.git

* spring boot의 cors 허용 ( WebConfig.java )  
전체 소스 코드 확인 후 적용 https://github.com/jupark33/react_backend.git  

* CORS 해결 됨. 로그인 성공.
![alt](https://raw.githubusercontent.com/jupark33/Spring/refs/heads/master/react/50_CORS%ED%95%B4%EA%B2%B0%EB%90%A8_%EB%A1%9C%EA%B7%B8%EC%9D%B8%EC%84%B1%EA%B3%B5.JPG)
