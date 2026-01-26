* 목표 : RAG 파이프라인 구축
* Tools
* LangChain 1.2.7
* HuggingFaceEmbeddings : BAAI/bge-m3 (한국어 RAG에 최적화된 최신 임베딩 모델)
* VectorStore : FAISS (빠른 검색용 인덱스)
* LLM : Ollama 의 mistral 모델, ChatOllama 연결
* https://copilot.microsoft.com/shares/5ThCJ3Ci51n4vAKWM5MeF

---
* 소스 코드 
* https://github.com/[jupark33/firstllm](https://github.com/jupark33/firstllm)
* CPU i5-8400, MEM 16GB
```python
faiss VERSION : 1.13.2
1 문서 객체 리스트 반환 (경과 시간: 0.0810초)
2 문서 분할 (경과 시간: 0.0050초)
분할된 문서 갯수 : 339
3 Ollama Embeddings 초기화 (경과 시간: 10.1361초)
저장된 FAISS 인덱스 불러오기 완료 (경과 시간: 0.1246초)
현재 시간 : 2026-01-26 18:12:39
질문 : 헤이스케의 직업은 무엇인가?  Please answer in Korean
답변 : {'query': '헤이스케의 직업은 무엇인가?  Please answer in Korean', 'result': ' 헤이스케의 직업은 자동차 부품 제조업체의 생산공장에서 일하고 있습니다.'}
6 ChatOllama QA 실행 (경과 시간: 48.8072초)
현재 시간 : 2026-01-26 18:13:28
```
