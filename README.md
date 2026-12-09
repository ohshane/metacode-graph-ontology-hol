# Graph RAG & Ontology Hands-on Lab

Neo4j 기반 Graph RAG와 Apache Jena Fuseki 기반 OWL 추론을 단계별로 실습하는 노트북 자료.

## 구성

| 섹션 | 주제 | 내용 |
|---|---|---|
| Section 1 | Vector RAG 기본 | 텍스트 청킹 → 임베딩 → Neo4j `Chunk` 노드 적재 → 벡터 유사도 검색 |
| Section 2 | Parent–Child 청킹, Stepback | PDF를 제목 기준 섹션(Parent)과 하위 청크(Child)로 계층화, Stepback 질문으로 검색 적중률 개선 |
| Section 3 | Text2Cypher | 그래프 스키마와 few-shot 예시를 프롬프트에 넣어 자연어를 Cypher로 변환 |
| Section 4 | 도구 라우팅 | 벡터 검색·Cypher 검색 등 여러 도구 중 질문에 맞는 도구를 LLM이 선택 |
| Section 5 | Fuseki + OWL 추론 | 부품 포함 관계(추이적 `hasPart`)와 리콜 부품 정보로 리콜 영향 판매제품을 자동 분류 |

## 파일

| 파일 | 설명 |
|---|---|
| `main.ipynb` | 실습 노트북 |
| `utils.py` | Neo4j 드라이버, OpenAI 호환 클라이언트, 청킹·임베딩·채팅 헬퍼 |
| `schema_utils.py` | APOC로 Neo4j 그래프 스키마 추출 |
| `text2cypher.py` | Text2Cypher 프롬프트 구성 및 Cypher 생성 |
| `docker-compose.yml` | Neo4j 5.24(APOC 포함), Fuseki 서비스 정의 |
| `fuseki/` | Fuseki 6.2.0 이미지(`Dockerfile`)와 데이터셋 설정(`config.ttl`) |
| `images/` | 노트북에서 참조하는 결과 화면 |

## 사전 준비

- Python 3.10 이상
- Docker, Docker Compose
- OpenRouter 또는 OpenAI API 키

## 실행

```bash
# 1. 라이브러리 설치
pip install -r requirements.txt

# 2. 환경 변수 설정 (API_BASE, API_KEY 입력)
cp .env.example .env

# 3. Neo4j, Fuseki 실행
docker compose up -d

# 4. 노트북 실행
jupyter lab main.ipynb
```

`.env` 항목:

| 변수 | 예시 |
|---|---|
| `API_BASE` | `https://openrouter.ai/api/v1` 또는 `https://api.openai.com/v1` |
| `API_KEY` | 발급받은 API 키 |
| `NEO4J_URI` | `bolt://localhost:7687` |
| `NEO4J_USERNAME` / `NEO4J_PASSWORD` | `neo4j` / `password` (`docker-compose.yml`과 동일) |

## 접속 주소

- Neo4j Browser: http://localhost:7474 (Bolt `bolt://localhost:7687`, 계정 `neo4j` / `password`)
- Fuseki: http://localhost:3030

## 정리

```bash
docker compose down        # 컨테이너 중지
docker compose down -v     # 컨테이너와 Neo4j 데이터 볼륨 삭제
```
