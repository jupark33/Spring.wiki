1. Slack 에서 새로운 앱 생성  
2. 앱 메뉴에서 Slash Commands 선택  
3. 명령어 (예 : /report) 를 등록하고 요청 URL을 설정한다. 봇이 실행될 서버의 Endpoint 이다.
4. 파이선으로 봇 코드 작성  
5. Slack Workspace에 앱 설치  
6. 파이선 봇 코드  

‘’‘python
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/slack/command', methods=['POST'])
def slack_command():
    data = request.form
    user_command = data.get('text')
    user_name = data.get('user_name')

    # 명령어 처리 논리
    response_message = f"Hello {user_name}, you entered: {user_command}"

    return jsonify({
        "response_type": "in_channel", # 응답을 공개적으로 보냅니다.
        "text": response_message
    })

if __name__ == "__main__":
    app.run(port=3000)

