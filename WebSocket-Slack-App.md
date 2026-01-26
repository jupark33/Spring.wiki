* 공개된 웹서버 불필요
* WebSocket 방식으로 동작하므로, Slack 서버가 Slack App을 호출하는 REST API URL이 불필요
* 핵심 기능은 DB조회이며 DB 부하 최소화를 위해 대기열을 만들고 동시에 1건만 조회 
* [소스코드](https://github.com/[jupark33/echobot](https://github.com/jupark33/echobot))