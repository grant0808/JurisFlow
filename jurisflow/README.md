# JurisFlow — 근로기준법 판례 RAG 계획서

근로기준법 관련 판례 1,000건을 대상으로 **Agentic RAG + CRAG + 인용 그래프 확장 + 근거 검증** 파이프라인을 구축하고, RAGAS 4축 + 도메인 메트릭(인용 판례 실제성)으로 평가한다.

---

## 1. 기술 스택

| 구분 | 선택 |
|---|---|
| 데이터 소스 | 국가법령정보 공동활용 API (`lawSearch.do`, `lawService.do`, `target=prec`) |
| LLM | Ollama `qwen3:8b` |
| 임베딩 (dense) | Ollama `bge-m3` (1024차원) |
| Sparse 검색 | Kiwi 형태소 분석 → BM25 (Qdrant sparse vector + IDF modifier) |
| 리랭커 | `BAAI/bge-reranker-v2-m3` (`sentence-transformers` `CrossEncoder`, GPU 있으면 cuda) |
| Vector DB | Qdrant (Docker) |
| 그래프 DB | Neo4j Desktop (Python `neo4j` 드라이버) |
| 에이전트 프레임워크 | LangGraph |
| API | FastAPI |
| UI | Streamlit |
| 평가 | RAGAS 4축 (judge: `qwen3:8b`) + 인용 판례 실제성 (커스텀) |
| Golden dataset | 300문항 |
| 운영 모니터링 | Prometheus + Grafana |
| 트레이싱 | Langfuse (self-host) |

---

## 2. 폴더 구조

```
jurisflow/
├── README.md            # 본 계획서
├── data/
│   ├── raw/             # API 원본 JSON (판례 1건 = 파일 1개)
│   └── processed/       # 전처리·청킹 결과 (jsonl)
├── ingest/              # 수집 → 전처리 → 청킹
├── indexing/            # dense 임베딩 + Kiwi BM25 sparse → Qdrant 적재
├── graph/               # 참조판례·참조조문 인용 그래프 → Neo4j
├── retrieval/           # 하이브리드 검색 + 리랭크
├── agent/               # LangGraph 파이프라인 노드
├── api/                 # FastAPI 서버 (+ Prometheus /metrics)
├── ui/                  # Streamlit (질의 화면 + 평가 결과 페이지)
├── monitoring/          # Prometheus·Grafana 설정, docker-compose
└── evaluation/
    ├── golden/          # golden dataset 300문항
    └── results/         # 실험별 평가 결과 (CSV/JSON)
```

---

## 3. 파이프라인

```
질문
 → [1. 쟁점 분해 / 법률용어 질의 재작성]           ← Agentic
 → [2. 하이브리드 검색 (dense + sparse) + 리랭크]
 → [3. 관련성 평가: 관련 / 애매 / 무관]             ← CRAG
       무관 → 질의 재작성 후 재검색 (최대 2회)
       애매 → 인용 그래프 1-hop 확장 후 재평가      ← Graph
 → [4. 답변 생성 (사건번호 인용 필수)]
 → [5. 근거 검증: 각 주장이 인용 판례에 근거하는가] ← Self-RAG식
       실패 → 4로 재생성 (최대 1회)
 → 답변 + 인용 판례 목록
```
- 원본 CRAG의 웹검색 fallback은 사용하지 않는다 (평가 범위를 코퍼스로 고정). 재검색 한도 초과 시 "관련 판례를 찾지 못함"으로 응답.

---

## 4. 단계별 계획

### Phase 0. 인프라 (`monitoring/`)
- `docker-compose.yml`: Qdrant, Prometheus, Grafana, Langfuse.
- Ollama, Neo4j Desktop은 로컬 앱으로 별도 실행.
- 접속 정보는 `.env`로 관리 (`API_KEY`, `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`, `LANGFUSE_*`).

**완료 기준**: 모든 서비스 health check 통과.

### Phase 1. 데이터 수집 (`ingest/`)
- 선정 기준
  - 검색어 `근로기준법`, **본문 검색**(`search=2`)
  - **대법원 우선**, 1,000건에 못 미치면 하급심으로 채움
  - **선고일 최신순**
- `lawSearch.do`로 목록 검색 → `lawService.do`로 본문 상세 조회.
- 1페이지 최대 100건(`display=100`)이므로 페이지 순회로 수집.
- 국세법령정보시스템 등 **본문 미제공 출처는 skip** (실험 노트북에서 확인됨) → skip분만큼 더 순회.
- 원본은 `data/raw/{판례일련번호}.json`으로 저장 → 재실행 시 API 재호출 없이 캐시 사용.
- 수집 필드: `판례일련번호, 사건번호, 사건명, 법원명, 선고일자, 사건종류명, 판시사항, 판결요지, 참조조문, 참조판례, 판례내용`
- 인덱싱 대상은 **판례만** (근로기준법 조문 원문은 제외, 참조조문 필드로 그래프에만 반영).

**완료 기준**: 본문이 있는 판례 1,000건 저장, 법원별 건수 리포트.

### Phase 2. 전처리·청킹 (`ingest/`)
- 전처리: `experiments/data_load_chunking.ipynb`의 `clean()` 이관 (`<br/>` → 줄바꿈, 태그/엔티티 제거, `【주    문】` → `【주문】` 정규화).
- 청킹: **Structural + Recursive**
  1. 판시사항 / 판결요지 / 판례내용의 `【...】` 섹션 단위로 분할
  2. 섹션이 길면 빈 줄 → 줄바꿈 → 문장 → 공백 순으로 재귀 분할
- 청크 크기 **512자 / overlap 50자** (글자 수 기준, 노트북 `800/100`에서 변경).
- 청크 메타데이터: `chunk_id, 판례일련번호, 사건번호, 법원명, 선고일자, 사건종류명, section`
- Parent-child: 검색은 청크 단위, 생성 단계에는 같은 판례의 해당 섹션 원문 전달.

**완료 기준**: `data/processed/chunks.jsonl` 생성, 청크 수·섹션 분포 통계 출력.

### Phase 3. 인덱싱 (`indexing/`)
- Qdrant 컬렉션 1개에 named vector 2종:
  - `dense`: Ollama `bge-m3` 임베딩 (cosine)
  - `sparse`: Kiwi 형태소 분석(명사·동사·형용사 어간 등) → term frequency 벡터, Qdrant `Modifier.IDF`로 BM25식 IDF 적용
- payload = 청크 메타데이터. `법원명`, `선고일자`, `사건종류명`에 payload index 생성.

**완료 기준**: 포인트 수 = 청크 수, 샘플 질의 5개의 dense/sparse 검색 결과 육안 확인.

### Phase 4. 인용 그래프 (`graph/`)
- 사건번호/조문은 정규식으로 파싱 (예: `\d{2,4}[가-힣]{1,3}\d+`).
- **Neo4j Desktop** 로컬 DB에 `MERGE`로 멱등 적재.
  - 노드: `(:Case {사건번호, 판례일련번호, 법원명, 선고일자, in_corpus})`, `(:Article {법령명, 조문})`
  - 관계: `(:Case)-[:CITES]->(:Case)` (참조판례), `(:Case)-[:REFERS]->(:Article)` (참조조문)
  - 1-hop 확장: `MATCH (c:Case {사건번호:$no})-[:CITES]-(n:Case {in_corpus:true}) RETURN n`
- 코퍼스 밖 판례는 `in_corpus=false`로 남김.

**완료 기준**: 노드·관계 수, 참조판례 필드 보유 비율 리포트.

### Phase 5. 검색 (`retrieval/`)
- Dense + Sparse 검색 → Qdrant Query API의 RRF fusion → `bge-reranker-v2-m3` 리랭크 → top-k.
- 리랭크 후보 수(top-N)와 최종 top-k는 baseline 측정으로 결정.
- 메타데이터 필터: 법원명, 선고일자, 사건종류명.

**완료 기준**: golden dataset 기준 Recall@k, MRR 측정 (baseline 기록).

### Phase 6. 에이전트 파이프라인 (`agent/`)
3장 파이프라인을 **LangGraph `StateGraph`**로 구현. 각 노드는 `qwen3:8b` 호출.
- State: `question, sub_queries, documents, grades, answer, citations, retry_count, regen_count`
- CRAG 분기와 근거 검증 실패 시 재생성은 conditional edge로 구성. 재검색 2회 / 재생성 1회 상한.
- 구조화 출력(JSON/라벨) 파싱 실패 시 1회 재시도 후 보수적 기본값(무관 / 검증 실패) 적용.

| 노드 | 입력 → 출력 | thinking |
|---|---|---|
| 쟁점 분해 | 질문 → 하위 질의 리스트 (법률용어로 재작성) | off |
| 관련성 평가 (CRAG) | (질의, 청크) → 관련 / 애매 / 무관 | off |
| 그래프 확장 | 판례 → 1-hop 인용 판례 청크 (LLM 없음) | — |
| 답변 생성 | (질문, 근거 청크) → 사건번호를 인용한 답변 | on |
| 근거 검증 | (답변, 근거) → 주장별 근거 여부 | on |

- Langfuse callback으로 노드별 입출력·지연 트레이싱.

**완료 기준**: golden dataset 300문항 end-to-end 실행, 실패(파싱 오류·무한 루프) 0건.

### Phase 7. 서비스 (`api/`, `ui/`)
- **FastAPI**: `POST /query` → `answer, citations, 근거 청크`. `GET /metrics`로 Prometheus 지표 노출.
- **Streamlit**: API만 호출 (파이프라인 직접 import 금지).
  - 질의 페이지: 질문 입력 → 답변 + 인용 판례(사건번호, 법원, 선고일, 근거 청크 펼쳐보기).
  - 평가 페이지: `evaluation/results/` 읽어 실험 A~E 비교표 + 문항별 점수·실패 사례 조회.

**완료 기준**: Streamlit에서 질문 → API 경유 답변·인용 판례 표시, 평가 페이지에서 결과 조회.

### Phase 8. 모니터링 (`monitoring/`)
운영(온라인) 지표만 Prometheus로 수집. 오프라인 평가 결과는 Prometheus에 넣지 않는다.

| 지표 | 타입 |
|---|---|
| 요청 수·에러 수 | Counter |
| 전체·노드별 지연 시간 | Histogram |
| CRAG 판정 분포 (관련/애매/무관) | Counter (label: grade) |
| 재검색·재생성 횟수 | Counter |
| 근거 검증 실패율 | Counter |
| 인용 판례 실제성 (요청 단위) | Histogram |

- Grafana 대시보드 JSON을 `monitoring/`에 저장 (provisioning).

**완료 기준**: 부하 10건 이상 후 Grafana 대시보드에 지표 표시.

### Phase 9. 평가 (`evaluation/`)

#### Golden dataset (300문항)
- 생성: 판례 청크를 근거로 `qwen3:8b`가 질문·정답 초안 생성 → **사람 검수**.
- 스키마: `question, ground_truth, reference_contexts, reference_cases(정답 사건번호 목록), type`
- 유형 분포

| 유형 | 비율 | 문항 수 |
|---|---|---|
| 단일 판례 사실형 | 40% | 120 |
| 다중 판례 종합형 | 30% | 90 |
| 일상어 질의형 | 20% | 60 |
| 답 없는 질문 (코퍼스에 근거 없음) | 10% | 30 |

- 답 없는 질문 30문항은 RAGAS 대신 **거절률**(근거 없음으로 응답한 비율)로 평가.

#### 메트릭
| 메트릭 | 측정 대상 |
|---|---|
| Faithfulness | 답변이 검색 근거에 충실한가 |
| Answer Relevancy | 답변이 질문에 맞는가 |
| Context Precision | 검색 결과 상위에 관련 청크가 있는가 |
| Context Recall | 정답에 필요한 근거를 검색했는가 |
| **인용 판례 실제성** | 답변이 인용한 사건번호가 코퍼스(1,000건)에 존재하는가 = LLM이 지어냈는가 |

- RAGAS judge LLM: `qwen3:8b`. NaN(파싱 실패) 비율을 메트릭별로 함께 기록.

#### 인용 판례 실제성
- 답변에서 사건번호를 정규식으로 추출 → 코퍼스 사건번호 집합에 있으면 실존.
- **점수 = 실존 인용 수 / 전체 인용 수**
- 인용 0건 답변은 평가에서 제외하고 **인용 0건 비율**을 별도 기록.
- 한계: 실존하지만 코퍼스 밖인 판례도 "지어냄"으로 집계됨.

#### Ablation (단계별 기여도)
| 실험 | 구성 |
|---|---|
| A | Dense only |
| B | Hybrid + 리랭크 |
| C | B + CRAG |
| D | C + 인용 그래프 |
| E | D + 쟁점 분해 + 근거 검증 (전체) |

- 결과는 `evaluation/results/{실험}_{날짜}.csv`(문항별) + `summary.json`(집계)으로 저장 → Streamlit 평가 페이지에서 조회.

**완료 기준**: A~E 메트릭 표 + 실패 사례 분석.

---

## 리스크
- **Python 3.14**: `ragas`, `qdrant-client`, `kiwipiepy`, `langgraph`, `torch`, `sentence-transformers`, `neo4j`, `langfuse`, `prometheus-client` 등의 3.14 지원 여부 미확인. 설치 실패 시 3.12/3.13으로 내려야 할 수 있음.
- **qwen3:8b 구조화 출력**: CRAG 평가·근거 검증 노드는 JSON/라벨 출력에 의존 → 재시도·기본값 처리 필요.
- **qwen3:8b 자기평가**: 생성·judge가 같은 모델 → RAGAS 점수가 실제보다 높게 나올 수 있음.
- **리랭커 CPU 실행**: GPU가 없으면 후보 50개 리랭크에 수 초 소요 → top-N 축소 필요.
- **Langfuse self-host**: v3는 Postgres·ClickHouse·Redis·MinIO를 함께 띄워야 해서 로컬 자원 부담이 큼. 부담되면 Langfuse Cloud 무료 플랜 또는 제외 검토.
- **Neo4j Desktop**: 로컬 GUI 앱이라 DB가 켜져 있어야 파이프라인 동작. 다른 환경 재현 시 Docker 이미지로 대체 필요.
- **하급심 메타데이터 부족**: 판시사항·참조판례가 비어있는 판례는 그래프 확장 효과가 제한됨.
