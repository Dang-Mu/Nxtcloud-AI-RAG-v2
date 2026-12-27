# 03. Agentic RAG / 툴유즈 / MCP 통합

## 개요

2024년까지의 RAG는 대부분 **단방향 파이프라인**이었다 — 사용자 질문이 들어오면 임베딩하고, top-k 검색하고, 컨텍스트에 붙이고, 생성한다. 2025~2026년 들어 이 그림은 두 방향에서 동시에 무너지고 있다.

첫째, **모델이 검색을 도구로 호출**하기 시작했다. OpenAI Responses API의 file_search, Anthropic Claude의 web_search·MCP 툴, Google Gemini grounding이 모두 "retrieval = function call" 모델로 수렴했다. 사용자가 질문하면 모델이 스스로 "이건 검색해야겠다"고 판단하고, 쿼리를 재작성하고, 결과를 보고 부족하면 다시 검색한다. 이게 좁은 의미의 *Agentic RAG*다.

둘째, **MCP(Model Context Protocol)** 가 사실상의 표준이 됐다. 2024년 11월 Anthropic이 발표한 뒤 1년 만에 SDK 다운로드 월 9,700만 회, 활성 서버 1만 개를 넘었고, 2025년 12월 Anthropic은 MCP를 Linux Foundation 산하 AAIF에 기부했다. 같은 시기 Atlassian Rovo MCP, Salesforce Hosted MCP가 GA로 풀렸고, "사내 지식 = MCP 서버"라는 패턴이 엔터프라이즈에 자리잡았다. RAG가 죽는 게 아니라, **"검색"이라는 행위가 더 이상 별도 시스템이 아니라 도구 카탈로그의 한 항목**으로 흡수되는 중이다.

세 번째 축은 **컨텍스트 윈도우의 확장**이다. Claude Opus 4.6 / Sonnet 4.6 / Gemini 3.1 Pro 모두 1M 토큰, Llama 4 Scout은 10M 토큰까지 갔다. 이 때문에 한쪽에선 "RAG is dead"라는 주장이 반복되지만, 실제로는 long context가 noisy하고 비싸다는 점이 명확해졌다 — 비용 8~82배, latency 큼. 그래서 2026년 시점의 정답은 "long context 기반 + 필요시 retrieval tool 호출"이라는 하이브리드다.

## "Agentic RAG"란 무엇인가 (정의의 분화)

"Agentic RAG"는 단일 정의가 없고, 적어도 세 갈래로 쪼개진다.

1. **Retrieval-as-tool** — 가장 약한 정의. LLM이 function calling으로 vector search 함수를 호출하는 패턴. OpenAI file_search, Claude의 MCP search tool이 여기 해당. RAG 파이프라인이 LLM에 외부 함수로 노출됐을 뿐, 제어 흐름은 여전히 단순하다.
2. **Self-correcting RAG** — Self-RAG, CRAG(Corrective RAG), Adaptive RAG. 검색 결과의 품질을 모델 자신이 평가하고, 부족하면 재검색하거나 web fallback을 트리거한다.
3. **Multi-step / planning RAG** — 질문을 sub-query로 분해, 각각 검색·답변 후 합성. ReAct over documents, Plan*RAG, multi-hop decomposition이 여기 속한다.

humanloop.com의 비용·지연 차트는 이 분화를 잘 보여준다 — Adaptive RAG가 1.5~2배 비용·1.2~2배 지연으로 가장 싸고, Self-RAG는 2~3배·1.5~2배, CRAG는 3~5배·2~3배, ReAct-over-docs는 4~8배·3~5배, multi-hop decomposition은 5~10배·3~6배. **agentic으로 갈수록 정확도는 올라가지만 비용·지연은 기하급수적으로 늘어난다**는 게 2025년의 일반적 합의다.

futureagi.com의 한 줄 요약: "Documented error rate reductions of approximately 78% compared to traditional RAG implementations have been observed." — 단, 이건 multi-hop·복잡 쿼리 비율이 높은 워크로드에서만 성립한다. 단순 lookup이 80%인 워크로드에 agentic을 쓰면 비용만 늘어난다.

## 주요 패턴

### Self-RAG / CRAG / Adaptive RAG

**Self-RAG**는 모델이 생성 중에 "지금 retrieve가 필요한가?"를 self-token으로 판단하고, 필요할 때만 검색을 트리거한다. 긴 답변을 쓸 때 필요한 정보가 동적으로 바뀌는 경우(연구 보고서, 백서 작성)에 유리.

**CRAG(Corrective RAG)** — Yan et al. (ICLR 2024). 핵심은 **lightweight retrieval evaluator**가 각 검색 결과에 confidence score를 매기고, 임계치 미달이면 **web search로 fallback**하거나 **decompose-then-recompose**로 노이즈를 걸러낸다. 2025년 들어 LangGraph 공식 튜토리얼이 CRAG를 reference 구현으로 채택하면서 가장 널리 쓰이는 패턴이 됐다.

**Adaptive RAG** — 쿼리 복잡도에 따라 라우팅. "오늘 날씨"는 zero-shot, "이 보고서 요약"은 single retrieval, "A·B·C를 비교"는 multi-hop. 라우터 자체가 작은 분류기거나 LLM 판단.

### Multi-hop / 분해형 RAG

HotpotQA 스타일의 "엔티티 A는 문서 X에, 엔티티 B는 문서 Y에" 패턴. 2025년 production에서 본 패턴:

- **KRAGEN** — graph-of-thoughts로 복잡 쿼리를 sub-problem으로 분해, 각 sub-problem에 대해 sub-graph를 retrieve.
- **Plan*RAG** — 같은 depth의 독립적 노드들을 병렬 실행. 순차 ReAct 대비 지연을 크게 줄임.
- **LQR (Layered Query Retrieval)** — 계층적 plan, 각 layer가 이전 답을 기반으로 다음 검색 쿼리 생성.

운영상 합의: **per-turn retrieval cap (4~6회)** + **"I have enough" confidence signal**이 없으면 retrieval thrash로 무한루프에 빠진다. 실제로 LangGraph 공식 agentic RAG 튜토리얼이 무한루프 버그를 가지고 있어서 `rewrite_count` cap을 도입했다.

### Retrieval as a tool (function calling)

가장 광범위하게 쓰이는 패턴. function calling으로 vector search·SQL·web search·내부 API를 모두 도구로 노출하고, LLM이 골라 호출.

- **OpenAI Responses API** — file_search, web_search, computer_use를 1급 도구로. 2025년 3월 발표. Vector store 파일 한도가 2025년 11월부터 10K → 100M으로 확장. file_search는 1K쿼리당 $2.50, 스토리지 $0.10/GB/day. Assistants API는 2026년 중반 deprecation 예정.
- **Anthropic** — web_search tool, MCP search 서버, 그리고 **memory tool**(2025년 9월 베타). `/memory` 디렉토리에 파일을 만들고/읽고/수정해서 세션 간 지식을 누적하는 file-based memory.
- **Google Vertex AI Search** — RAG Engine GA, "Check grounding API"로 RAG 출력과 retrieved facts를 자동 비교해서 grounding 검증. high-fidelity mode는 Gemini 1.5 Flash를 fine-tuning해서 customer-provided context에만 답하도록.

## MCP와 RAG

MCP의 RAG 관련 의미는 두 가지다.

**(1) "검색"을 MCP 서버로 표준화** — 사내 지식이든 외부 SaaS든, 검색은 MCP 서버의 한 tool로 노출된다. 클라이언트(Claude Desktop, Claude Code, Cursor, ChatGPT Desktop)는 MCP만 알면 어떤 retrieval 시스템도 즉시 쓸 수 있다.

주요 GA 사례:
- **Atlassian Rovo MCP** — Jira·Confluence 검색·생성·수정. semantic search, issue/page create·update, UI extension 지원.
- **Salesforce Hosted MCP** — 특정 Salesforce API/데이터를 코드 없이 MCP tool로 노출. 2025년 6월 Agentforce에 native MCP client 탑재, 10월 hosted MCP servers beta.
- **Stack Overflow Stack Internal** — Confluence·Teams 콘텐츠를 atomic Q&A로 정제해서 enterprise knowledge base로 통합.

**(2) "Code Execution with MCP" — 토큰 절감의 새 패턴**

2025년 11월 Anthropic이 발표한 code execution with MCP는 MCP 사용 방식을 뒤집었다. 문제 의식:

- 에이전트가 수백~수천 개 MCP tool에 연결되면, tool 정의를 컨텍스트에 전부 로드하는 것만으로 토큰이 폭발.
- 중간 결과(예: Google Drive 파일 전체 내용)도 모델 컨텍스트를 거쳐야 하니 추가 폭발.

해결책: 에이전트가 **filesystem-like API**로 MCP tool을 탐색하게 한다. `./servers/google-drive/`, `./servers/salesforce/` 같은 디렉토리를 listing해서 필요한 tool 파일만 읽고, 복잡한 로직은 코드로 한 번에 실행해서 중간 데이터를 컨텍스트에 안 거치게 한다.

결과: 동일 워크플로우가 **150K 토큰 → 2K 토큰 (98.7% 감소)**. 이 패턴은 동시에 발표된 Advanced tool use와 한 묶음이다 — Claude가 tool을 동적으로 discover·learn·execute.

**(3) 사내 MCP 서버 구축 사례 — 네이버 플레이스**

가장 구체적인 한국 사례. 네이버 플레이스 Backoffice AI Agent는 사내 백오피스 지식 검색에 Agentic RAG + MCP 구조를 도입:

- 구성: RAG + MCP + Semantic Search + Hybrid Retrieval + RRF + LLM Reranker + Milvus + OpenSearch.
- 두 MCP 서버 비교: Lexical Search MCP(키워드 기반) vs Backoffice AI MCP(의미 기반 Agentic RAG). 신규 입사자 온보딩 시나리오로 A/B 테스트.
- **결과: 응답 만족도 2배, 응답 속도 1.4배, 토큰 사용 66% 감소, 툴 호출 49% 감소.**
- 핵심 메시지: "질의 해석부터 최종 답변까지 검색 프로세스 전반을 스스로 판단하고 제어하는 Agentic RAG 구조."

**(4) MCP 2026-07-28 신규 스펙 — Stateless Core·OAuth 2.0/OIDC·Versioned Extensions**

- **발표**: Anthropic 공식 블로그 (2026-07-28). Claude 제품군 및 MCP SDK 전반에 적용.
- **핵심 변경사항**:
  1. **Stateless Core**: 기존 양방향 상태 유지(bidirectional stateful) 연결에서 **요청-응답(request/response) 무상태 코어**로 전환. 서버리스·엣지 환경에 MCP 서버를 배포할 수 있어 진입 장벽이 크게 낮아짐.
  2. **OAuth 2.0 + OIDC 엔터프라이즈 인증**: Microsoft Entra, Okta 등 기업 ID 제공자와 직접 통합. 엔터프라이즈 배포 시 별도 인증 레이어 없이 기존 SSO 인프라 활용 가능.
  3. **버전화된 확장 프레임워크 (Versioned Extensions)**: Apps 확장(UI·권한 제어)과 Tasks 확장(비동기 장기 작업)을 명시적 버전으로 관리. 하위 호환성 보장.
- **규모**: MCP SDK 월간 다운로드 **4억 회** (전년 대비 4× 성장), 2026-07-28 현재.
- **RAG 관련 의미**: Stateless 전환으로 서버리스 RAG 검색 서버(Lambda, Cloudflare Workers 등)가 MCP 서버로 직접 노출 가능. OAuth/OIDC 통합으로 사내 지식 베이스를 기업 권한 모델 그대로 MCP tool로 안전하게 노출하는 엔터프라이즈 RAG 패턴이 표준화.
- **출처**: [Anthropic — Bringing MCP 2026-07-28 to Claude](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude) (snippet-verified: Anthropic 공식 블로그 + ClaudeDevs X 공식 계정 + explainx.ai + stacktr.ee + bovo-digital.tech + vindler.solutions 6개 독립 출처)

## 멀티에이전트 + 검색

multi-agent + retrieval은 2025년에 가장 hype도 높고 동시에 가장 회의론도 강한 영역이다. 주요 프레임워크:

### LangGraph

가장 많이 쓰이는 production multi-agent RAG framework. 상태머신 기반이라 retrieval loop·branch·human-in-the-loop를 명시적으로 모델링하기 좋다. LangSmith observability를 묶어 쓰는 게 사실상 기본.

- 패턴: orchestrator agent + retriever sub-agents (dense·BM25·SQL·web 각각). orchestrator가 쿼리 분해 → 적절한 retriever로 라우팅 → 결과 합성.
- alphabold.com이 정리한 production 교훈: well-defined workflow + 명확한 use case boundary + LangSmith observability + human-in-the-loop checkpoint. naive하게 만들면 의미없는 chunk를 retrieve하고 hallucination이 폭발.

### CrewAI

role-playing + 순차 task delegation에 강함. sequential workflow에서 토큰 15~20% 절감. PyPI 월 130만+ 다운로드, GitHub 35K+ stars로 빠르게 production 채택. content pipeline·RAG assistant에 잘 맞음.

### AutoGen

Microsoft 발. conversation-pattern agent (agent들이 자유 대화). 복잡 reasoning에서 토큰 25~30% 절감. code execution sub-agent에 강점.

### OpenAI Agents SDK (구 Swarm)

2025년 3월 발표. Swarm의 후속. agent = system prompt + tools, **handoff = 다른 agent를 반환하는 function**이라는 미니멀한 primitive. guardrails, tracing, TypeScript 지원 추가. retrieval·persistent memory는 외부 레이어로 두는 게 명시적 설계 선택.

### 하이브리드 추천

여러 비교 글의 합의: **LangGraph가 outer orchestration, CrewAI가 structured sub-task crew, AutoGen이 code-execution sub-agent**. 그리고 retrieval은 어디서 일어나든 별도 reusable layer로.

## 메모리 시스템

agent의 "기억"은 이제 별도 산업이다. agentmarketcap.ai 추산: 2025년 agent memory 시장 $6.3B → 2030년 $28.5B(CAGR 35%). 4대 벤더:

### Letta (구 MemGPT)

운영체제의 가상메모리 비유. context window = RAM, 외부 store = disk·cold storage. 3-tier:
- **Core Memory** — context window 내 small block (RAM).
- **Recall Memory** — 대화 이력, 외부 store에서 검색 (disk cache).
- **Archival Memory** — tool call로 쿼리하는 장기 저장 (cold storage).

agent 자체가 Letta runtime 안에서 동작 (agent loop·tool execution·state persistence·memory가 통합). **30일 연속 실행에서 500+ interaction에 걸쳐 task context 유지** — typical RAG baseline은 50회 후 fragment.

### Mem0

memory layer "라이브러리". 기존 프레임워크에 bolted on. arxiv 2504.19413에서 **p95 latency 91% 감소, 토큰 비용 90%+ 절감** 보고. GitHub 48K+ stars, $24M Series A. 우선 도입에 가장 편함.

### Zep / Graphiti

temporal knowledge graph 엔진. "누가 언제 무엇을 했다"의 시간축 그래프. 시계열 의존이 큰 task(고객 히스토리, 일정·관계 추적)에 적합.

### LangChain LangMem

LangChain native. langgraph store + 메모리 retrieval 추상화.

### Anthropic Memory Tool

2025년 9월 베타. `/memory` 디렉토리에 파일 단위로 read/write/delete. file-based이라서 디버깅·인스펙션이 쉬움. **Netflix가 세션 간 context 유지에, Rakuten의 장시간 task agent가 과거 실수 재발 방지에 사용 — first-pass error 97% 감소**.

10월에 Pro/Max 사용자까지, Claude Managed Agents에도 persistent memory 공개 베타. VentureBeat의 비판: Anthropic이 memory·evals·orchestration까지 직접 소유하려는 움직임이 엔터프라이즈 lock-in 우려를 키운다.

### 실무 가이드라인

- validation phase에는 **Mem0**부터.
- 패턴 검증 후 long-horizon이 가치 있으면 **Letta**.
- Anthropic stack 고정이면 **Claude memory tool** (file-based이라 transparency 좋음).

## 코딩 에이전트의 RAG·컨텍스트 관리

이 영역에서 **가장 격렬한 정답 논쟁**이 벌어지는 중이다. 두 진영이 명확히 갈린다.

### "Agentic search" 진영 — Claude Code, Aider, Devin

vadim.blog와 milvus.io의 논쟁이 대표적. Claude Code는 **Glob + Grep + Read만 쓴다.** 임베딩도, 벡터DB도, 인덱스도 없다.

이유:
- **Security** — 인덱스는 공격 대상. 임베딩에서 코드 정보가 일정 부분 복원됨.
- **Privacy** — 사내 코드 임베딩을 어디 두느냐는 정책 문제.
- **Staleness** — 세션 시작 시 만든 인덱스는 첫 파일 수정 시점에 stale.
- **Reliability** — 시스템 하나당 실패점 하나. grep은 30년 검증됨.
- **Predictability** — 같은 쿼리에 같은 결과.

비판: grep-only는 동의어·의미 매칭이 안 돼서 결국 더 많은 round trip이 필요. 토큰을 더 태운다. — 그래서 zilliztech가 claude-context MCP server를 만듦. Milvus/Zilliz Cloud에 인덱싱, BM25 + dense vector hybrid. **동일 검색 품질 대비 토큰 40% 감소** 주장.

### "Embedding RAG" 진영 — Cursor

towardsdatascience.com에 따르면 Cursor는 **Turbopuffer 벡터DB**에 임베딩 저장. `@Codebase`나 ⌘Enter 시 의미 기반 검색. 파일경로는 client-side에서 secret key + nonce로 obfuscate해서 privacy 완화. digitalapplied.com은 "semantic search로 code agent 정확도 12.5% 향상" 수치 인용.

### Cline / Continue

- **Cline** — VS Code extension. `@problems`로 IDE diagnostic API에서 type error·lint 가져옴. `FileContextTracker`가 외부 수정 감지해서 stale context 방지. **Plan mode**(read-only exploration) + **Act mode**(편집) 분리. MCP server로 외부 DB·docs 연결.
- **Continue** — context retrieval이 architecture pattern 질문에서 Cline 대비 25% 더 정확하다는 측정.
- **Aider** — git-integrated, 터미널 native. repo map(코드 구조 요약)을 만들어 컨텍스트에 주입.

### 정리

smartscope.blog: Claude Code가 vector DB-based RAG를 버린 건 "코드 검색은 단어와 구조의 매칭이 의미 매칭보다 더 자주 정답이기 때문." Anthropic 권장도 같은 결: agentic search부터 시작하고, 속도가 부족할 때만 semantic 추가.

## RAG vs Long Context (2026 시점 정리)

2026년 6월 현재의 합의는 "**both, but mostly RAG**."

핵심 데이터:
- Claude Opus/Sonnet 4.6, Gemini 3.1 Pro: 1M tokens. Llama 4 Scout: 10M.
- akitaonrails.com / lighton.ai 종합:
  - long context가 **stable Wikipedia-style QA**에선 RAG보다 정확.
  - 하지만 **비용 8~82배**, latency 큼.
  - 모델은 long context에서도 정확도가 떨어진다는 측정이 누적 (lost-in-the-middle, needle-in-haystack 한계).
- Anthropic effective context engineering의 공식 입장: "Larger context windows help but do not replace structured retrieval, filtering, and memory management."

대신 떠오른 패턴: **just-in-time context**. 파일경로·쿼리·URL 같은 lightweight identifier만 유지하고, 필요할 때 tool로 dynamic load. 이는 정확히 Claude Code agentic search와 같은 철학이다.

## RAG vs Fine-tuning (2026 시점 정리)

이 논쟁은 사실상 끝났다. 답은 "**둘 다, 다른 용도로**."

elastic.co, glean.com, dust.tt 종합:

| 상황 | 선택 |
|---|---|
| 지식이 자주 바뀜 | RAG |
| 도메인 어휘·문체·포맷 학습 | Fine-tune |
| 정확한 출처 표시·인용 필요 | RAG |
| 다중 도메인 — 데이터 소스만 바꿔서 운영 | RAG |
| 매우 협소·반복적 task, 쿼리 볼륨 큼 | 작은 모델 fine-tune이 비용 우위 |
| 추론·tool use 능력 자체 강화 | RLHF/RLAIF (별도) |

하이브리드가 표준: **moderate fine-tune (도메인·tone) + RAG (live knowledge)**. 2024년에 많았던 "fine-tune이면 RAG 필요 없다" 주장은 거의 사라졌다.

## 한국 사례

자료가 가장 단단한 두 곳:

### 네이버 플레이스 — Backoffice AI Agent (Agentic RAG + MCP)

위에서 다룬 사례. 한국에서 가장 구체적인 Agentic RAG production write-up. 핵심 지표: 만족도 2배, 속도 1.4배, **토큰 66%·툴 호출 49% 감소**. RRF + LLM Reranker + Milvus + OpenSearch의 hybrid 구성. MCP server를 두 종류(Lexical·Semantic)로 나눠 A/B 테스트한 점이 특히 좋음.

### LY Corporation (LINE) — Flava AI Assistant (FAA)

LY 사내 클라우드 플랫폼 Flava의 AI 어시스턴트. 두 편짜리 시리즈 (techblog.lycorp.co.jp의 컨텍스트 엔지니어링·에이전트 엔지니어링).

교훈이 매우 직설적:
- "복잡한 워크플로 없이도 모델은 논리적 순서를 만들어낸다."
- **컨텍스트 엔지니어링 + 검색 후 잘 자르기 + 모델 신뢰**로 ReAct가 충분.
- 운영 결과: Flava 관련 문의의 **96.1%에 답변 제공**.
- 즉, 작은 회사가 LangGraph 같은 복잡 그래프부터 시작하지 말고 ReAct + 좋은 도구·context부터 시작하라는 메시지.

### LY Corporation — ODW #5: 벡터 DB + 에이전트 스킬로 RAG 시스템 만들기 (2026-05-07)

FAA 시리즈에서 한 발짝 더 나아간 워크숍(Open Dev Workshop) 아티클. Flava 사내 클라우드 위에서 벡터 DB와 **에이전트 스킬**을 결합해 RAG를 구현하는 실습 내용을 담았다.

- **에이전트 스킬**은 "AI 에이전트에게 어떤 컬렉션과 메타데이터를 사용해야 하는지 지식을 제공하는 MCP 툴 래퍼". 매 호출마다 에이전트가 툴 스키마 전체를 처리하는 대신, 스킬이 올바른 컬렉션 및 필터 힌트를 내장해 토큰과 추론 비용을 줄인다.
- 참가자들이 Flava 벡터 DB에 마크다운 문서를 로드하고, 에이전트 스킬로 검색 인터페이스를 만드는 핸즈온 형식. Claude Code 서브에이전트 구조도 연계.
- **핵심 메시지**: 에이전트 스킬은 MCP 툴 사용을 단순화해 RAG 파이프라인의 tool-discovery 비용을 낮추는 abstraction layer.

출처: [ODW #5: 벡터 DB와 에이전트 스킬로 RAG 시스템 만들기](https://techblog.lycorp.co.jp/ko/building-rag-system-with-vector-db-and-agent-skills) — 2026-05-07 · LY Corp Tech Blog

### 삼성리서치 — DeepDive: 사내 문서 대상 멀티에이전트 Agentic RAG 서비스

삼성리서치가 Samsung AI Forum 2025에서 발표하고 이후 기술 블로그로 공개한 내부 서비스. 방대한 사내 문서를 대상으로 정보 탐색·보고서 작성을 자동화하는 Agentic RAG 기반 플랫폼.

- **구성 요소**: Planner → Supervisor → Researcher(복수) 3계층 멀티에이전트 구조.
  - Planner: "차세대 배터리 기술 트렌드 보고서 작성"처럼 사용자 쿼리가 오면 점진적 문제 해결 전략을 수립.
  - Supervisor: 계획을 실행 단계로 변환·조율.
  - Researcher 에이전트들: 사내 문서, 웹 검색, 학술 논문, 데이터베이스에서 순차 또는 병렬로 정보 추출.
- **출력 형식**: 텍스트 보고서, 이미지 포함 PPTX, HTML, 오디오 팟캐스트 — 쿼리 성격에 따라 자동 선택.
- **데이터 소스**: 사내 문서(1차) + 웹 검색(fallback) + 학술 논문 DB. "사용자가 첨부한 문서 → 최신 논문 검색 → 웹 → 종합 보고서" 방식의 분리된 리서치 루프.
- **교훈**: 단일 QA가 아닌 "깊이 있는 멀티문서 리서치"가 목표인 워크로드에서는 Planner-based multi-step agentic이 비용을 감수할 가치가 있음.

출처: [업무 생산성 향상을 위한 Agentic RAG 기반 서비스](https://techblog.samsung.com/blog/article/76) — 2025 (Samsung AI Forum 2025 발표) · Samsung Research Tech Blog

### 카카오 PlayMCP & Kanana

- PlayMCP — 카카오가 만든 개방형 MCP 플랫폼. MCP 서버·tool 등록, 자체 Kanana 모델로 에이전트 구현.
- Kanana-2 — 카카오 첫 추론 모델, Hugging Face 오픈소스. "에이전트 최적화" 명시.
- Kanana 웹 버전 — 그룹 AI '카나' + 개인 AI '나나'.

### 카카오페이 — 결제 MCP Agent Toolkit (2025-08)

- **회사/팀**: 카카오페이 개발팀
- **목적**: AI 에이전트가 카카오페이 결제 API를 자연어 대화로 직접 호출할 수 있도록 MCP 기반 표준 연동 레이어 구축. "대화로 결제하는 시대"를 목표로 핀테크 도메인에 MCP를 최초로 공개 적용.
- **데이터 소스**: 카카오페이 결제 오픈 API (결제 준비·승인·취소·상태조회·구독 등 8개 엔드포인트)
- **스택**: MCP(Model Context Protocol) 기반, LangChain·Vercel AI SDK·OpenAI SDK 멀티 프레임워크 지원. 결제·구독 관련 8개 툴 설계.
- **아키텍처 특이점**: 기존 OpenAI function calling·LangChain tool의 한계(단일 프레임워크 종속, 비표준 인터페이스)를 MCP 표준 채택으로 극복. 에이전트가 "결제 링크 생성해줘" → 자동으로 MCP 툴 선택 → 결제 준비 → 링크 반환하는 end-to-end 대화형 결제 플로우 시연. RAG 검색이 아닌 **외부 트랜잭션 API를 도구로 노출**하는 패턴을 핀테크에 공식화.
- **결과·교훈**: AI 에이전트가 상태 조회·취소까지 실시간 처리 가능 확인. **"사내 문서 검색 MCP"를 넘어 외부 API를 에이전트 도구로 개방하는 생태계 확장** 패턴 제시. 한국 핀테크 최초의 MCP 공개 구현 사례.
- **출처**: [카카오페이 기술 블로그 — AI 에이전트와 카카오페이 결제 오픈 API 연동하기: MCP Agent Toolkit 개발기](https://tech.kakaopay.com/post/kakaopay-mcp-agent-toolkit/) (2025-08-07)

### LY Corporation — Semantic Context OS: 코드 에이전트를 위한 AST 기반 컨텍스트 검색 (Tech-Verse 2026, 2026-06)

- **회사/팀**: LY Corporation (LINE + Yahoo Japan 통합법인)
- **목적**: 자동화된 코드 리뷰·취약점 발견·리팩터링 같은 소프트웨어 인텔리전스 태스크에 LLM 에이전트를 투입할 때, 표준 벡터 RAG가 코드베이스에 실패하는 근본 원인을 해결.
- **데이터 소스**: 사내 소스코드 저장소.
- **스택**: Semantic Context OS(자체 프레임워크) + PathAlign(AST 기반 컨텍스트 분리 단계). POSIX 유사 가상 파일시스템으로 AI 커널이 상태 토폴로지를 관리, 비동기 톱니파형 메모리 모델로 인플라이트 토큰 최적화.
- **아키텍처 특이점**: 표준 벡터 RAG의 한계를 정면으로 지적한다 — 고정 글자 수 기준으로 코드베이스를 청킹하면 AST(추상 구문 트리)와 import 그래프·부모-자식 의존성이 파괴되어, 의미 있는 코드 컨텍스트 검색 자체가 불가능해진다. **PathAlign** 단계가 이를 해결한다: 타겟 소스 파일을 메모리에 계층적 구문 트리로 컴파일 → 클래스 정의·인터페이스 구현·함수 호출·변수를 식별 → 벡터 거리 탐색 대신 AST 기반 격리로 관련 컨텍스트를 정밀 추출. 이 접근은 "Large Context Window = 지능 향상"이라는 "실리콘 오류(Silicon Fallacy)"를 반박한다.
- **결과·교훈**: Tech-Verse 2026(2026-06-29 개최, 사전 기사 2026-06-22~26 공개)에서 발표. **"코드 RAG에서는 청킹 단위가 토큰이 아니라 AST 노드여야 한다"** — 문서 RAG와 코드 RAG의 청킹 전략이 근본적으로 달라야 한다는 것을 공식화한 사례. 에이전틱 소프트웨어 인텔리전스 워크플로에서 LLM 컨텍스트 관리를 운영체제(OS) 개념으로 추상화하는 방향을 제시.
- **출처**: [LY Corp Tech Blog — Architecting Semantic Context OS: Beyond token stuffing in agentic systems](https://techblog.lycorp.co.jp/en/techverse2026-59) (Tech-Verse 2026, 2026-06-22~26 공개, snippet-verified)

### LG CNS — 에이전틱웍스(AgenticWorks) + PerfecTwin ERP Edition (2025-08 출시 · 2026-06-25 글로벌 확장)

- **회사/팀**: LG CNS (LG 그룹 IT 서비스 계열사)
- **목적**: 기업이 에이전틱 AI 서비스를 설계·구축·운영·관리하는 전 주기를 지원하는 풀스택 플랫폼 제공. 내부 업무 혁신(보고서 생성·데이터 분석)과 외부 ERP 테스트 자동화를 동일 플랫폼으로 처리.
- **데이터 소스**: 사내 문서(ERP 거래 데이터·기업 지식 베이스·정책 문서) + 외부 SaaS(ERP·CRM 시스템 연동).
- **스택**: 에이전틱웍스 6개 모듈 — △**널리지 레이크**(Knowledge Lake, 데이터 전처리) △**리파이너**(모델 학습·미세조정) △**빌더**(에이전트 개발도구) △**허브**(에이전트 운영환경) △**스튜디오**(최적화·배포, RAG 체계 구축 지원) △**라우터**(모델 자동 매칭 엔진). MCP(Model Context Protocol) + A2A(Agent to Agent) 통신 지원으로 ERP·CRM 등 기업 시스템을 코드 수정 없이 에이전트에 연결.
- **아키텍처 특이점**: 스튜디오 모듈이 사전제작(Pre-Built) 에이전트에 RAG 체계를 구축하는 고도화 작업을 지원하며, MCP 표준을 통해 기존 시스템과 에이전트 간 연동 코드를 별도 개발하지 않아도 되는 점이 핵심. **PerfecTwin ERP Edition**(SAP 전용 ERP 테스트 자동화): 실거래 데이터 기반으로 테스트 시나리오를 자동 생성해 SAP S/4HANA 전환·ERP 신규 오픈 전 잠재 결함을 사전 탐지. 시나리오 설계 시간을 수 시간으로 단축. 하반기 중 **Agent Orchestration 프레임워크** 도입 예정 — 여러 AI 에이전트가 시나리오 생성→실행→오류 분석→수정→검증 전 주기를 협업 처리.
- **결과·교훈**: LG디스플레이 적용에서 일일 업무 생산성 **10% 향상**, 외부 유사 서비스 대비 **연간 100억원 이상 비용 절감** 검증. 출시 한 달 만에 10여 개 고객사와 PoC 진행 중. 2026년 6월 SAP Sapphire 2026(올랜도) 및 Japan IT Week 참가로 글로벌 전개. 히타치 솔루션즈 크리에이트(HSC)와 일본 리셀러 파트너십 체결. **교훈**: MCP + A2A 표준을 채택하면 기업 시스템 연동 커스텀 코드 개발 부담이 대폭 감소하며, 모듈형 판매(필요 기능만 선택)가 기업 도입 장벽을 낮추는 핵심 요소.
- **출처**: [LG 공식 보도자료 — 에이전틱웍스 발표](https://www.lg.co.kr/media/release/29289) (2025-08-25, snippet-verified) · [Korea Times — LG CNS debuts agentic AI testing tool in push for global ERP market](https://www.koreatimes.co.kr/amp/business/companies/20260625/lg-cns-debuts-agentic-ai-testing-tool-in-push-for-global-erp-market) (2026-06-25, snippet-verified) · [PRNewswire — LG CNS Expands Global Footprint with Latest ERP Testing Solution Powered by Agentic AI](https://www.prnewswire.com/news-releases/lg-cns-expands-global-footprint-with-latest-erp-testing-solution-powered-by-agentic-ai-302807074.html) (2026-06-25, snippet-verified)

### 그 외

- **KT Cloud** — RAG 시스템 구조 해설 시리즈 (사례 자체보단 교육 자료에 가까움).
- **CLOVA Studio** — function calling으로 외부 함수·API 호출, RAG 결합.
- **SK Devocean** — RAG 기반 Multi-Agent 구현 사례 (개인 학습 톤이지만 한국어 자료로 유용).

## 글로벌 프로덕션 사례

### LATAM Airlines — B2C 컨시어지 에이전트 (LangChain Interrupt 2026)

- **회사/팀**: LATAM Airlines (라틴아메리카 최대 항공사), Nico Venegas·Claudio Urbina
- **목적**: 항공사 B2C 웹사이트에서 여행객의 복합 질의(항공편·예약·운임·규정·FAQ·일정)를 단일 컨시어지 에이전트로 처리. 다양한 도메인 질문을 한 창구에서 자연어로 해결.
- **데이터 소스**: 항공편·예약·요금·운항 정책·여행 규정 등 항공사 내부 지식 베이스.
- **스택**: LangChain LangGraph(멀티에이전트 오케스트레이션) + LangSmith(트레이싱·관측). Supervisor 에이전트 1개 + 도메인 전문 에이전트 6개 구성.
- **아키텍처 특이점**: Supervisor 에이전트가 인텐트 분류 후 6개 전문 에이전트(항공편 검색·예약·운임·규정·FAQ·일정 도메인별)에 위임하는 계층형 패턴. **LangSmith를 설계 초기부터 관측 레이어로 통합**하여 트레이스 데이터를 기반으로 아키텍처를 지속 개선 — "시스템이 실제 어디서 깨졌는지 추적 데이터가 알려줘서 구조 변경이 가능했다"는 교훈이 핵심. 론칭 이후 아키텍처는 트레이싱 인사이트 기반으로 상당 부분 바뀌었음.
- **결과·교훈**: 일 활성 사용자(DAU) **4,000명** 규모 운영 중. LangChain Interrupt 2026(2026-05-13/14, 샌프란시스코)에서 발표.
- **출처**: [LangChain Interrupt 2026 세션 녹화](https://interrupt.langchain.com/recordings) (2026-05-13/14, snippet-verified) · [Interrupt 2026 사전 소개 블로그](https://www.langchain.com/blog/previewing-interrupt-2026-agents-at-enterprise-scale)

## 2026년 주목할 신규 연구

### Cascading Hallucination in Agentic RAG — CHARM 프레임워크 (arXiv 2606.04435)

Saroj Mishra가 2026-06-03 arXiv에 제출한 논문. Agentic RAG 멀티스텝 파이프라인에서 초기 단계의 오류가 후속 단계를 거쳐 증폭되는 **"cascading hallucination"**을 독립적인 실패 모드로 정의하고, 이를 감지·차단하는 CHARM(Cascading Hallucination Aware Resolution and Mitigation) 아키텍처 프레임워크를 제안.

**핵심 아이디어**: 기존 agentic RAG 파이프라인을 교체하지 않고 4개 컴포넌트를 병렬로 붙이는 방식.
1. **Stage-level fact verification** — 각 단계 출력에서 사실 오류를 즉시 감지.
2. **Cross-stage consistency tracking** — 단계 간 발화 일관성 추적.
3. **Confidence propagation monitoring** — confidence score가 단계를 거치며 낮아지면 조기 차단.
4. **Cascade resolution triggering** — 오류 전파 감지 시 워크플로 중단 및 재시도 트리거.

**성능 수치** (HotpotQA, MuSiQue, 2WikiMultiHopQA + 맞춤형 적대 데이터셋, LangChain agentic pipeline):
- 캐스케이드 감지율: **89.4%**
- FP율: **5.3%**
- 오류 전파 감소: **82.1%**
- 평균 추가 지연: **215ms** (단계당)

**의의**: "단계별 hallucination 누적"이 multi-hop agentic RAG의 가장 대표적 실패 모드임을 수치로 입증. per-turn cap·confidence stop과 함께, 파이프라인 레벨의 hallucination cascade 차단이 2026년 agentic RAG 운영의 새 요구사항으로 부상 중.

- **출처**: [arXiv 2606.04435 — Cascading Hallucination in Agentic RAG: The CHARM Framework](https://arxiv.org/abs/2606.04435) (2026-06-03 제출)

### Google Research — Cross-Corpus Retrieval: Gemini Enterprise Agent Platform Agentic RAG (2026-06-05)

Google Research와 Google Cloud가 2026년 6월 5일 발표. Gemini Enterprise Agent Platform에 Cross-Corpus Retrieval이 퍼블릭 프리뷰로 탑재됨.

**핵심 문제의식**: 표준 RAG는 단일 코퍼스 내 top-k 검색에 최적화되어 있어, 여러 데이터베이스에 분산된 정보를 멀티홉으로 조합해야 하는 복합 질의(cross-corpus retrieval)에서 성능이 낮다. "현재 수집된 컨텍스트가 충분한가"를 자체 평가하는 컴포넌트가 없기 때문이다.

**5개 전문 에이전트 구조**:
1. **Orchestrator** — 전체 에이전트 흐름 조율
2. **Planner** — 복잡한 쿼리를 서브 쿼리로 분해·계획 수립
3. **Query Rewriter** — 각 코퍼스에 최적화된 검색어 생성
4. **RAG Agent** — 지정된 코퍼스에서 실제 검색 수행
5. **Sufficient Context Agent** — 수집된 컨텍스트의 충분성 판단, 부족 시 재검색 트리거 (이 컴포넌트가 핵심 혁신)

**성능 수치**:
- 표준 RAG 대비 사실성 데이터셋 정확도 **+34%** 향상
- 4개 코퍼스 중 올바른 코퍼스 선택 정확도 **90.1%**

**적용 도메인 예시**: 의료팀(처방·식이·알레르기 세 DB 병합), 엔지니어링팀(서버 ID → 다른 DB의 사양서 추적), 금융팀(예산 데이터 + 일정 로그 조합).

**의의**: "검색한 정보가 충분한가"를 독립 에이전트로 분리한 설계 패턴이 핵심. 신뢰성 있는 Agentic RAG를 위해 "Sufficient Context"를 LLM 판단에 위임하지 않고 별도 컴포넌트로 제도화한 첫 상용 구현. Gemini Enterprise Agent Platform의 매니지드 서비스로 제공되어 직접 구축 없이 사용 가능.

- **출처**: [Google Research Blog — Unlocking dependable responses with Gemini Enterprise Agent Platform's Agentic RAG](https://research.google/blog/unlocking-dependable-responses-with-gemini-enterprise-agent-platforms-agentic-rag/) (2026-06-05, snippet-verified) · [MarkTechPost 커버리지](https://www.marktechpost.com/2026/06/08/google-research-adds-agentic-rag-to-gemini-enterprise-agent-platform-with-a-sufficient-context-agent-for-multi-hop-queries/)

### Bayesian Uncertainty Propagation for Agentic RAG — 베이즈 불확실성 전파 (arXiv:2607.00972, 2026-07-01)

멀티홉 질의 응답을 중심으로 에이전틱 RAG 파이프라인 전체의 불확실성을 추적·전파하는 proof-of-concept 프레임워크.

**핵심 문제의식**: 에이전틱 RAG 파이프라인에서 플래너(planner)·평가자(evaluator)·생성자(generator) 각 단계는 독립적으로 오류를 일으킬 수 있고, 이 오류가 다음 단계로 누적될 때 최종 출력의 신뢰도를 추정하기 어렵다. 기존 단순 confidence score는 단계 간 전파 메커니즘이 없어 시스템 레벨 품질 보증이 불가능하다.

**핵심 아이디어**:
1. 각 단계에서 **의미 발산(semantic divergence)** + **생성자 자기 평가(generator self-evaluation)**로 불확실성 신호를 생성
2. **베이즈 네트워크(Bayesian Network)**를 통해 단계별 불확실성을 시스템 레벨로 전파·집계
3. 최종적으로 전체 파이프라인의 시스템 레벨 불확실성 추정치 + 노드별 잠재 실패 지점 지표 도출

**실험 설정**: GPT-3.5-Turbo·GPT-4.1-Nano로 StrategyQA·HotpotQA 평가. 지표: AUROC, AUARC, ECE, Brier Score(판별력·선택적 예측·보정 전반).

**주요 결과**: HotpotQA(멀티홉)에서 베이즈 전파가 효과적 — 불확실성이 단계를 거치며 누적되는 패턴에서 강점 발휘. StrategyQA에서는 상류 신호의 오보정(miscalibration)이 한계로 작용. 연구진은 "promising but preliminary"로 규정, 오프쇼어 풍력(OSW) 등 산업 도메인 검증이 추가로 필요하다고 명시.

**의의**: 단계별 신뢰도 추적은 엔터프라이즈 에이전틱 RAG의 **관측성(observability) + 안전 게이팅** 강화의 다음 단계로 주목받는 연구 방향. CHARM 프레임워크(2606.04435)의 cascade hallucination 감지와 상호 보완적인 접근이다.

- **출처**: [arXiv:2607.00972 — Bayesian Uncertainty Propagation for Agentic RAG Pipelines: A Proof-of-Concept Study on Multi-Hop Question Answering](https://arxiv.org/abs/2607.00972) (2026-07-01, snippet-verified, arxiv abs + html 2개 출처)

### Context Graphs for Proactive Enterprise Agents — 반응형→선제형 RAG 아키텍처 전환 (arXiv:2607.07721, 2026-07)

표준 RAG·에이전틱 프레임워크가 본질적으로 **반응형(reactive)**—인간의 질의를 기다린 후 검색·응답—인 한계를 정면으로 비판하고, 엔터프라이즈 에이전트가 **선제적으로(proactively)** 컨텍스트를 인지하고 행동을 제안하는 아키텍처를 제안한다.

**핵심 구성 요소**:
1. **Context Graph**: 엔터프라이즈 엔티티(계약·인시던트·영업 기회 등), 관계, 상태 전이를 실시간으로 모델링하는 라이브 관계형 데이터 구조. NetworkX 기반 Python 구현.
2. **Delta Detection Engine**: 컨텍스트 그래프의 상태 변화를 모니터링하고 의미 있는 델타를 식별.
3. **Proactivity Scorer**: 발견된 변화를 긴급도·관련성·페르소나 적합성(urgency, relevance, persona-fit) 기준으로 순위화.
4. **Surfacing Layer**: LLM(Anthropic Claude API) 기반 랭킹 알림 생성 및 전달.

**성과**:
- Precision@5 = **0.83**, False Positive 비율 = **0.11**
- 컨텍스트 인지부터 알림까지 평균 시간: **47분 → 30초 미만**
- 평가 시나리오 3건: 계약 라이프사이클 관리, 엔지니어링 인시던트 대응, 영업 파이프라인 위생

**의의**: "RAG = 질의 응답"이라는 기존 프레임을 벗어나, 에이전트가 스스로 엔터프라이즈 상태 변화를 감지하고 관련 페르소나에게 선제적으로 알리는 패턴을 제시. MCP 서버가 엔터프라이즈 시스템 연결 표준으로 자리잡는 흐름과 결합하면, "MCP로 상태를 읽고 → Context Graph로 변화 감지 → 선제 알림"의 파이프라인이 현실적인 구현 경로가 된다.

- **저자**: Avinash Kumar
- **출처**: [arXiv:2607.07721 — Context Graphs for Proactive Enterprise Agents](https://arxiv.org/abs/2607.07721) (2026-07, cs.AI, cs.LG, snippet-verified, 복수 독립 출처)

### AgentKGV — 에이전틱 LLM-RAG 기반 지식 그래프 팩트 검증 (NAVER × 성균관대, arXiv:2607.09092, 2026-07-10) [한국 사례]

자동 구성된 대규모 지식 그래프(KG)에 포함된 사실 오류를 산업 규모에서 검증하는 에이전틱 LLM-RAG 프레임워크. NAVER(Hyeon-gu Lee, Sumin Seo)와 성균관대 NLP 연구실(Yumin Heo, Youngjoong Ko 교수)이 공동 개발했으며, NAVER 내부 한국 엔터프라이즈 KG 데이터셋으로 평가한 한국 산학협력 사례다.

**핵심 문제**: KG 트리플(엔티티-관계-엔티티)의 표면 표현이 검색 대상 문서 코퍼스의 자연어 표현과 불일치하는 **표면 표현 불일치(surface-form mismatch)** 문제. 단순 검색 기반 접근은 KG 표현과 문서 언어 사이의 간극을 처리하지 못해 정확한 팩트 검증이 불가능하다.

**두 가지 핵심 메커니즘**:
1. **Dynamic Routing**: 에이전트가 입력 트리플을 보고 파라메트릭 지식(내부 지식)으로 처리 가능한지, 외부 문서 검색이 필요한지를 먼저 판단해 불필요한 검색 호출을 차단.
2. **Iterative Query Rewriting**: 외부 검색이 필요하다고 판단되면 KG 트리플을 문서 수준 검색에 적합한 자연어 쿼리로 반복 변환하여 표현 불일치 극복.

**2단계 학습 전략**:
- **SFT (Turn-level Distillation)**: 대형 교사 모델의 추론 능력을 소형 모델로 지식 증류 — 안정적인 쿼리 재작성·추론 능력 확보.
- **GRPO (Trajectory-level RL)**: 검색 정책을 최적화해 불필요한 검색 호출 횟수를 줄이면서 F1을 향상시키는 효율 중심 강화학습.

**성과**: T-REx 표준 벤치마크(seen/unseen 두 분할)에서 모든 베이스라인 초과. **NAVER 한국 엔터프라이즈 KG**(언어·도메인·검색기가 다른 환경)에서도 가장 높은 Pos-F1·Macro-F1을 기록하여, 2단계 학습이 언어·도메인 무관하게 일반화됨을 실증.

**의의**: 동적 라우팅으로 불필요한 검색을 줄이고 반복 재작성으로 표현 간극을 극복하는 이 패턴은, 사내 지식 그래프·온톨로지를 운영하는 기업의 KG 품질 보증 자동화에 직접 적용 가능한 아키텍처. KG 팩트 검증이 단순 QA와 구별되는 고유 에이전틱 RAG 태스크임을 NAVER 산업 사례로 뒷받침한다.

- **저자**: Yumin Heo (성균관대), Hyeon-gu Lee (NAVER), Sumin Seo (NAVER), Youngjoong Ko (성균관대)
- **출처**: [arXiv:2607.09092 — AgentKGV: Agentic LLM-RAG Framework with Two-Stage Training for the Fact Verification of Knowledge Graphs](https://arxiv.org/abs/2607.09092) (2026-07-10, snippet-verified, arXiv abs + html + cs.CL listing 3개 독립 출처; NAVER 저자 소속 ResearchGate 확인)

### Salience Induction — 멀티홉 RAG 에이전트 대상 현저성 채널 공격과 방어 (arXiv:2607.17535, 2026-07-20)

멀티홉 RAG 에이전트에서 개별 사실이 모두 참인 상태에서도 **사실의 위치·강조·표현 방식(현저성 채널, salience channel)**을 조작해 에이전트 추론을 원하는 방향으로 유도하는 신규 공격 유형. 국방과학기술대학교(중국) Xingfu Zhou, Pengfei Wang, Yuan Zhou, Wei Xie, Xu Zhou 연구팀이 제안.

**문제**: 기존 RAG 보안 연구는 검색 오염(독성 문서 주입)이나 프롬프트 인젝션 두 가지 공격 면(attack surface)에 집중했다. Salience Induction은 **제3의 공격 면**을 정의한다 — 검색된 문서의 모든 주장이 사실이지만, 어떤 사실이 얼마나 두드러지는지(현저성)를 조절해 에이전트 추론 경로를 오염시킨다.

**핵심 기여**:
1. **6가지 Salience-Editing 연산자 클래스 정의**: 사실 위치(position), 강조(emphasis), 프레이밍(framing), 의미적 근접성(semantic proximity) 등 현저성 조작 방식을 체계적으로 분류.
2. **반복적 제안자-검증자 파이프라인(Iterative Proposer-Verifier Pipeline)**: 사실성(factual accuracy)과 스텔스(stealth) 제약 하에서 편집 예산(edit budget) 내 공격 시퀀스를 탐색.
3. **SalientWiki-MH 벤치마크**: 기만 주석(decoy annotation)이 포함된 멀티홉 평가 데이터셋 신규 구축.

**실험 결과**: 30% 편집 예산 내 **공격 성공률(ASR) 83.3%**; 가장 강한 방어 적용 후에도 **사후 방어 ASR 75.7%** — 현재 방어 기법으로 충분히 막기 어려움을 실증. GPT, Claude, Gemini, DeepSeek, Qwen 5개 프론티어 모델군 + ReAct, Reflexion, tool-calling 3가지 에이전트 아키텍처에서 일관되게 확인.

**의의**: "검색 결과가 사실이면 안전하다"는 전제를 무너뜨림. 멀티홉 RAG 에이전트 설계 시 현저성 조작에 대한 별도 방어 계층(사실 위치 무관 추론, 적대적 현저성 정규화 등)이 필요함을 시사. 에이전트 RAG의 신뢰성 평가 기준을 확장하는 연구.

- **저자**: Xingfu Zhou, Pengfei Wang, Yuan Zhou, Wei Xie, Xu Zhou (National University of Defense Technology, China)
- **출처**: [arXiv:2607.17535 — Salience Induction against Multi-Hop RAG Agents: Threat and Defense](https://arxiv.org/abs/2607.17535) (2026-07-20, snippet-verified, arXiv abs + cs.CR listing 2개 독립 출처)

### GRADRAG — 멀티에이전트 RAG 파이프라인 크로스-컴포넌트 프롬프트 적응 (arXiv:2607.21324, 2026-07-23)

멀티 에이전트 RAG 시스템에서 각 컴포넌트(검색기·그래프 구성기·답변 생성기)를 **격리해 최적화하는 기존 접근법**은 파이프라인 전체의 조율된 성능 향상을 이끌어내지 못한다는 문제를 해결하는 프레임워크. RAG 파이프라인을 **계산 그래프(computational graph)**로 모델링하고, 하류 평가 피드백을 역방향으로 전파해 상류 에이전트 프롬프트를 업데이트한다.

**핵심 아키텍처**:
1. **평가자(Evaluator)**: 하류 답변과 지지 증거를 비판적으로 검토하고, 구체적인 실행 가능 피드백(actionable feedback)을 생성.
2. **프롬프트 최적화기(Prompt Optimizer)**: 평가자의 피드백을 받아 검색기·그래프 구성기·답변 생성기 등 업스트림 적응형 에이전트(adaptive agents)의 프롬프트를 반복적으로 업데이트. 출력이 만족스러우면 조기 종료(early stopping) 신호를 발생시켜 불필요한 반복을 차단.
3. **계산 그래프 기반 역전파**: 컴포넌트 간 의존성을 그래프로 표현해 피드백이 어느 컴포넌트까지 전파되어야 하는지를 구조적으로 결정.

**평가**: SQUALITY(긴 문서 요약·QA) + QMSUM(회의 요약·QA) 두 벤치마크에서 **두 가지 검색 패러다임** 하에 평가.
  - 플랫 청크 기반 검색: IRCoT 스타일 쿼리 정제 방식.
  - 그래프 기반 검색: 엔티티-관계 그래프를 문서에서 구성하고 반복적으로 풍부화하는 방식.

**의의**: 기존 RAG 컴포넌트 최적화 연구가 개별 컴포넌트의 독립 튜닝에 집중한 것과 달리, GRADRAG는 파이프라인 전체를 하나의 계산 그래프로 보고 **컴포넌트 간 조율(cross-component coordination)**을 명시적으로 모델링한다. "평가자가 상류 컴포넌트 프롬프트를 직접 수정"하는 설계는 컴파일러 최적화의 데이터 흐름 분석과 유사한 발상으로, 멀티에이전트 RAG 자동 최적화의 새 방향을 제시한다.

- **저자**: Paolo Pedinotti, Enrico Santus
- **출처**: [arXiv:2607.21324 — GRADRAG: Cross-Component Prompt Adaptation for Coordinated Multi-Agent RAG](https://arxiv.org/abs/2607.21324) (2026-07-23, snippet-verified: arXiv abs + arXiv html + cs.CL listing + cs.AI listing 4개 독립 출처)

#### GRASP: GRanularity-Aware Search Policy for Agentic RAG (arXiv:2607.10463, 2026-07-11)
- **핵심 아이디어**: 에이전트 RAG에서 검색 액션의 **세분성(granularity)**을 동적으로 조절하는 강화학습(RL) 프레임워크. 에이전트가 semantic search, keyword search, paragraph reading 세 가지 검색 액션을 상황에 맞게 조율하도록 학습.
- **설계**:
  - 결합 보상(joint reward): 답변 정확도 + 근거 있는 읽기(grounded reading) + 보완적 검색(complementary search) + 턴 효율(turn efficiency).
  - 세분성 인식 정책(granularity-aware policy): 쿼리 복잡도·문서 구조에 따라 넓은 semantic search에서 좁은 paragraph-level reading으로 자동 전환.
  - 해석 가능한 스키밍/스캐닝 행동 학습 — 사람의 정보 검색 전략과 유사.
- **평가**: 단일 스텝·프롬프팅·RL 베이스라인 대비 멀티홉 QA 벤치마크에서 우위. 검색 효율과 답변 정확도 동시 개선.
- **의의**: 기존 에이전트 RAG 연구가 검색 횟수·도구 선택에 집중한 데 비해, GRASP는 각 검색 액션 내부의 세분성 레벨 자체를 정책의 결정 변수로 삼는다. "얼마나 깊이 읽을 것인가"를 RL로 학습하는 방향은 비용-정확도 트레이드오프 최적화에 새 차원을 추가한다.
- **저자**: Varun Gandhi, Jaewook Lee, Shantanu Todmal, Franck Dernoncourt, Ryan Rossi, Zichao Wang, Andrew Lan (UMass Amherst + Adobe Research)
- **출처**: [arXiv:2607.10463 — GRASP: GRanularity-Aware Search Policy for Agentic RAG](https://arxiv.org/abs/2607.10463) (2026-07-11, snippet-verified: arXiv abs + arXiv html + HuggingFace papers + ResearchGate + X post 5개 독립 출처)

### VecTree-RAG — 벡터+트리 이중 검색 기반 에이전틱 과학 문헌 QA (arXiv:2607.23006, 2026-07-25)

과학 문헌 QA에서 기존 RAG가 고정 길이 패시지로 문서 구조를 평탄화(flatten)해 "어떤 논문이 관련 있는가"와 "논문 내 어디에 증거가 있는가"를 모두 유사도 검색으로 처리하는 한계를 해결하는 에이전틱 RAG 프레임워크. **두 가지 질적으로 다른 검색 문제를 두 가지 상보적 메커니즘으로 분리 처리**하는 것이 핵심 설계 원칙.

**핵심 아키텍처**:
1. **벡터 검색(Vector Search)**: 문서 전체 표현과 섹션 수준 표현을 압축 벡터로 색인해 **코퍼스 전체에서 관련 논문을 랭킹**. raw 패시지를 임베딩하지 않아 인덱스 크기를 문서 구조 엔트리 수에만 비례하게 제어.
2. **트리 순회(Tree Traversal)**: 소스 검증된 섹션 트리를 **추론 기반으로 순회해 단축리스트된 논문 내부에서 증거를 정밀 위치 파악**. 전체 원문은 페이지 스토어에 보존, 구조적 위치 파악 이후 점진적으로만 노출.

**평가 결과**: 기존 Dense RAG·RAPTOR·Search-o1 등 베이스라인 대비 3개 벤치마크 최고 성능:
- QASPER(300개 질의): LLM-judge 정답률 **0.800** (Dense RAG 대비 증거 페이지 정밀도 0.274 vs 0.046~0.071)
- LitQA2(54개 질의, 오픈 액세스): 정확도 **0.925**
- MOSAIC(49개 멀티문서 질의): 복합 점수 **0.547**

**효율성**: LitQA2 절제 실험에서 트리 탐색 또는 코퍼스 수준 벡터 라우팅 없이는 더 많은 추론 토큰 필요 — 두 메커니즘이 상호 보완적임을 확인.

**의의**: "문서 관련성 판별"과 "문서 내 증거 위치 파악"을 단일 유사도 검색으로 처리하는 기존 패러다임 한계를 명시하고, 각각에 맞는 전문 메커니즘을 조합하는 설계를 제안. 계층적 구조(섹션·챕터)를 가진 긴 문서 코퍼스 전반에 일반화 가능.

- **저자**: Xinyan Zhong, Yuwei Shi, Yuqi Wei, Chen Shen, Tianhang Zhou, Zhenghao Wu (Xi'an Jiaotong-Liverpool University [XJTLU] · Suzhou Lab · China University of Petroleum)
- **출처**: [arXiv:2607.23006 — VecTree-RAG: An Agentic Retrieval-Augmented Generation Framework Combining Vector and Tree Retrieval for Efficiency and Accuracy](https://arxiv.org/abs/2607.23006) (2026-07-25, snippet-verified: arXiv abs + arXiv html 2개 독립 출처)

### CMT-RAG — 멀티턴 멀티홉 RAG의 상호보완적 메모리 추적 (arXiv:2607.26470, 2026-07-29)

멀티턴 대화에서 **멀티홉 추론**과 **장거리 의존성 추적**이 동시에 필요한 시나리오에서, 기존 RAG가 원시 대화 이력(raw dialogue history)에 의존해 교차-턴 서브 질문 의존성을 처리하지 못하는 한계를 해결하는 프레임워크.

**핵심 아이디어**: 대화 컨텍스트를 원시 이력 대신 **서브 질문 수준의 추론 추적(sub-question-level reasoning traces)**으로 표현하는 "상호보완적 메모리 추적(Complementary Memory Traces, CMT)"을 도입.

**핵심 기여**:
1. **CMT**: 각 대화 턴의 멀티홉 추론 과정을 서브 질문 단위로 분해·추적하여 컨텍스트로 활용. 원시 대화 이력이 아닌 구조화된 추론 경로를 메모리로 유지.
2. **MuMu-QA 벤치마크**: 교차-턴 서브 질문 의존성 주석(explicit cross-turn sub-question dependency annotations)을 포함한 신규 멀티턴 멀티홉 QA 벤치마크. 기존 멀티턴 QA 벤치마크의 교차-턴 의존성 평가 공백을 메움.

**저자**: Lang Zhou, Yingjian Chen, Shuxuan Li, Kun-Yu Lin, Zhilin Zhao

**의의**: 멀티턴 대화 RAG에서 "대화 이력을 어떻게 표현·압축할 것인가"가 핵심 병목임을 정면으로 다루는 연구. 교차-턴 서브 질문 의존성을 명시적으로 모델링하는 방향은 장기 대화 RAG 에이전트의 컨텍스트 관리 설계에 직접 영향을 준다.

- **출처**: [arXiv:2607.26470 — CMT-RAG: Complementary Memory Traces for Multi-turn Multi-hop RAG](https://arxiv.org/abs/2607.26470) (2026-07-29, snippet-verified: arXiv abs + arXiv html 2개 독립 출처)

### LayerRAG-Bench — 에이전틱 RAG 계층별 신뢰성 벤치마크 (arXiv:2607.27353, 2026-07-29)

에이전틱 RAG 시스템이 **증거 계층(evidence layer)·도구 계약 계층(tool-contract layer)·권한 계층(authorization layer)·세션 상태 계층(session-state layer)** 각각에서 별도로 실패할 수 있음을 체계적으로 정의하고, 계층 교차 신뢰성 벤치마크로 실증한 논문.

**핵심 문제의식**: 에이전틱 RAG가 표면적으로는 근거(grounded) 답변처럼 보이면서도 아래 계층에서 조용히 실패하는 "은폐된 실패 모드"를 기존 평가 방법이 탐지하지 못한다. 특히 groundedness-only 평가(출력에 인용이 있는가)는 stale 증거나 wrong-session 컨텍스트 조건에서 **상당한 위양성(false positive)**을 생성한다.

**벤치마크 설계**:
- 8개 엔터프라이즈 도메인, 240개 태스크, **9개 장애 시나리오(fault scenarios)**
- 2가지 계약 모드(contract modes)
- **38,880개의 실시간 태스크 레벨 레코드**
- OpenAI·Anthropic·Gemini 9개 모델 평가

**핵심 발견**:
1. **스키마 정규화(schema normalization)**: schema-drift 성공률 0.000 → **0.913**으로 극적 개선. 그러나 이 수정은 오직 schema-drift 장애에만 효과적.
2. **스키마 정규화로 회복 불가능한 장애**: stale 증거, 도구 출력 누락(missing tool output), 권한 거부(denied permissions), wrong-session 컨텍스트 — 이 4가지는 스키마 수정으로 해결되지 않음.
3. **계층별 평가 원칙**: 신뢰성 개입(reliability intervention)은 자신이 수리하는 목표 계층에 대해서만 공로를 인정받아야 하며, 범용 수정처럼 취급해서는 안 된다.

**저자**: Musa Shams (Independent Researcher; LinkedIn: EY Data Engineer, Applied AI/RAG 전문가)

**의의**: 에이전틱 RAG에서 "그라운딩(grounding)이 있으면 신뢰할 수 있다"는 단순 가정이 시스템 수준에서 틀릴 수 있음을 8개 도메인·38,880 레코드 규모로 실증. 엔터프라이즈 에이전틱 RAG 배포 시 **계층별 독립 평가**를 신뢰성 검증의 표준 단계로 편입해야 한다는 실무 원칙을 1차 자료로 뒷받침. 코드·데이터: GitHub [MusaShams/layerrag-bench](https://github.com/MusaShams/layerrag-bench).

- **출처**: [arXiv:2607.27353 — LayerRAG-Bench: A Cross-Layer Reliability Benchmark for Agentic Retrieval-Augmented Generation](https://arxiv.org/abs/2607.27353) (2026-07-29, snippet-verified: arXiv abs + arXiv html + LinkedIn Musa Shams(EY) 3개 독립 출처)

### MTGuard — MCP 도구 사용의 안전 위협 완화: 라이프사이클 인식 정적-동적 하이브리드 분석 (arXiv:2607.25297, 2026-07-28)
- **문제**: MCP 기반 도구 사용이 LLM 에이전트에 새로운 안전 위협을 도입한다. 도구 정의 자체가 악의적이거나 사이드채널로 악용될 수 있는데, 기존 정적 분석(static analysis)만으로는 런타임 동작을 포착하지 못해 유해 도구 사용을 막기 어렵다.
- **기여**: **MTGuard** — 라이프사이클 인식(lifecycle-aware) 정적-동적 공동 분석(static-dynamic co-analysis) 프레임워크. 도구 실행 전 정적 검사와 실행 중 동적 모니터링을 결합해 다양한 카테고리의 유해 도구 사용을 완화하면서 양성 작업 성능을 유지.
- **의의**: MCP 표준화 이후 "도구 안전"이 에이전틱 RAG 프로덕션 배포의 1차 과제로 부상한 시점에, 도구 수준 하이브리드 분석을 처음으로 체계화한 프레임워크. "MCP 도구를 RAG 파이프라인에 연결할 때 런타임 안전 검증 레이어를 함께 배포해야 한다"는 실무 원칙을 실증.
- **저자**: Ping He, Yuexiang Xie, Yaliang Li, Shouling Ji
- **출처**: [arXiv:2607.25297 — MTGuard: Towards Safe Tool Use for MCP-Based LLM Agents via Lifecycle-Aware Static-Dynamic Co-Analysis](https://arxiv.org/abs/2607.25297) (2026-07-28, snippet-verified: arXiv abs 2607.25297v1 + arXiv html 2607.25297v1 2개 독립 출처)

### KidnapRAG — 에이전틱 RAG 추론 체인 납치 블랙박스 공격 (arXiv:2607.00422, 2026-07) [한국 사례]
- **문제**: 에이전틱 RAG 시스템은 다단계 추론 체인 전체를 공격자가 통제할 수 있는 새로운 위협에 노출된다. 단일 검색 단계만을 표적으로 하는 기존 RAG 포이즈닝 공격과 달리, 에이전틱 RAG에서는 LLM이 복수의 추론 스텝에 걸쳐 검색 결과를 조합하므로 공격 표면이 확장된다.
- **기여**: **KidnapRAG** — 블랙박스 위협 모델(black-box threat model) 기반 에이전틱 RAG 공격 프레임워크. 공격자는 내부 모델·검색기·시스템 프롬프트에 접근하지 않고, 공개 소스에 독소 문서(poisoned documents)를 게시하는 것만으로 에이전틱 RAG의 다단계 추론 체인 전체를 납치(kidnap)해 공격자가 의도한 목표 답변을 유도한다. 단일 검색 단계 포이즈닝과 달리 **추론 체인 제어(reasoning chain control)**가 핵심 기여.
- **의의**: 에이전틱 RAG 보안 연구의 위협 모델을 "검색 품질 저하"에서 "추론 체인 납치"로 격상. 실무적으로 퍼블릭 데이터 소스(웹, 오픈 DB 등)에 연결된 에이전틱 RAG 시스템은 블랙박스 환경에서도 추론 결과 전체가 조작될 수 있음을 시사하며, 검색 단계별 독립 신뢰성 검증과 입력 소독(input sanitization) 레이어의 필요성을 제기.
- **저자**: Chanwoo Choi, Euntae Kim, Kyuho Lee, Youngsam Chun, Jinhee Jeong, Eunmi Kim, Myunggyo Oh, Junseo Jang, Buru Chang (고려대학교 Language & Intelligence Lab)
- **출처**: [arXiv:2607.00422 — KidnapRAG: Black-box Adversarial Attacks on Agentic RAG](https://arxiv.org/abs/2607.00422) (2026-07, snippet-verified: arXiv abs + arXiv 목록 + security 연구 저장소 3개 이상 독립 출처)

### 와이즈넛 WISE Agent Labs — GS인증 1등급 획득 (2026-08-03) [한국 사례]
- **배경**: 와이즈넛(대표 이찬규)이 노코드(no-code) AI 에이전트 빌더 **WISE Agent Labs**로 과학기술정보통신부 산하 KTL(한국산업기술시험원) GS(Good Software) 1등급 인증을 취득했다.
- **아키텍처**: 코딩 없이 드래그 앤 드롭(drag & drop) 방식으로 AI 에이전트를 구성하는 워크플로우 기반 플랫폼. **Multi-LLM 연동**(여러 LLM 모델 선택·혼용) + **RAG 파이프라인 내장** + **MCP(Model Context Protocol) 서버 연결** 기능을 단일 인터페이스에서 제공. 설계 → 개발 → 학습 → 검증 → 운영 → 개선의 **AI 에이전트 전 생애주기**를 통합 관리.
- **GS인증 의의**: GS 1등급은 기능성·신뢰성·사용성·성능효율성·보안성 등 소프트웨어 품질 특성 전 항목에서 최고 수준(ISO/IEC 25023 기반)을 충족해야 취득 가능한 한국 정부 소프트웨어 품질 인증이다. 공공기관 우선 구매 요건을 충족하므로, 국내 공공 AI 에이전트 시장 진입 요건을 갖추게 된다.
- **의의**: RAG+MCP+Multi-LLM을 통합한 노코드 에이전트 빌더가 국내 공공 품질 인증을 취득한 첫 사례. "에이전틱 RAG + 노코드 + 공공 인증"의 결합은 국내 기업 내 비개발 부서가 자체 AI 에이전트를 구축·운용하는 민주화 경로를 열며, 공공기관 우선 구매 혜택까지 더해져 국내 에이전틱 RAG 시장 접근성 확대에 기여한다.
- **출처**: [ZDNet Korea — 와이즈넛 'WISE Agent Labs', 최상위 GS인증 1등급 획득](https://zdnet.co.kr/view/?no=20260803172254) (2026-08-03) · [VentureSquare](https://www.venturesquare.net/1103023) · 뉴스웍스 (snippet-verified: 3개 이상 독립 출처)

### DenialRAG — 단일 문서 임베디드 파라메트릭 부정 기반 RAG 중독 공격 (arXiv:2608.02678, 2026-08-02, ACSAC 2026 제출)

RAG 시스템에 대한 기존 단일 문서 포이즈닝 공격은 독성 정보를 직접 삽입하는 방식이었다. DenialRAG는 올바른 답을 명시적으로 언급한 뒤 부정(denial)하고 공격자 제어 오답을 제시하는 새로운 단일 문서 중독 공격 전략이다. 올바른 답과 독성 답이 동일 검색 패시지에 함께 위치함으로써 갈등(conflict)이 컨텍스트 내에 직접 임베디드된다.

핵심 기여:
- 3가지 오픈도메인 QA 데이터셋 × 8개 LLM(4개 벤더) × 5개 추론-시점 방어 기법 평가로 단일 문서 포이즈닝 공격 체계적 벤치마크 최초 구성.
- DenialRAG가 모든 Mistral-7B 데이터셋에서 기존 4개 단일 문서 포이즈닝 공격 대비 최고 공격 성공률(ASR) 달성.
- 방어 기법들이 ASR을 낮추지만 비균일 보호 — 모든 방어가 일부 설정에서 잔류 ASR 존재.
- 성분 분석에서 부정(denial) 요소가 가장 영향력 있는 성분으로 확인.

- **저자**: Abay Zhurekbay, Tao Liu, Fan Li
- **출처**: [arXiv:2608.02678 — DenialRAG: Single-Document RAG Poisoning via Embedded Parametric Denial](https://arxiv.org/abs/2608.02678) (2026-08-02, ACSAC 2026 제출, snippet-verified: arXiv abs + arXiv html + redteams.ai 3개 독립 출처)

### SecureCollaRAG — 멀티에이전트 RAG 지식 부패 방어: Byzantine-Tolerant 보안 협업 프레임워크 (arXiv:2608.04366, ACM WWW 2026)

멀티에이전트 RAG 시스템에서 일부 에이전트가 오염된 지식을 제공하는 **지식 부패(knowledge corruption)** 공격은 기존 단일 에이전트 방어 기법으로 대응하기 어렵다. SecureCollaRAG는 Byzantine-tolerant 방식으로 에이전트 협업 중 지식 부패를 방어하는 통합 프레임워크다.

핵심 기여:
- **Distributed Knowledge Graph Construction**: 다수 에이전트가 검색한 지식을 분산 방식으로 지식 그래프에 구조화하여 전역 지식 표현 구축.
- **GNN-based Credibility Scoring**: 그래프 위상 정보를 활용하는 GNN(Graph Neural Network)으로 각 에이전트·문서의 신뢰도 점수 산출. 그래프 구조적 패턴에서 Byzantine 에이전트를 탐지.
- **Verification-based Aggregation**: 신뢰도 기반 가중 집계로 오염 문서를 필터링하고 최종 응답 생성에 신뢰 가능한 지식만 반영.

- **논문**: "Combating Knowledge Corruption in Agent Systems: A Byzantine-Tolerant Secure Collaborative RAG Framework"
- **저자**: (ACM WWW 2026 DOI: 10.1145/3774904.3792200)
- **출처**: [arXiv:2608.04366 — SecureCollaRAG: Combating Knowledge Corruption in Agent Systems](https://arxiv.org/abs/2608.04366) (2026-08-05, ACM Web Conference 2026 발표, snippet-verified: arXiv abs + arXiv html + ACM DL DOI 3개 독립 출처)

### WARP — 검색 코퍼스 오염 기반 단어 수준 백도어 공격 (KDD 2026, ACM DL: 10.1145/3770854.3780227)

RAG 시스템에 대한 기존 코퍼스 오염 공격은 독성 문서 단위(문서 전체)를 삽입하는 방식에 한정되었다. WARP는 **단어 수준(word-level)**에서 트리거를 임베딩 공간에 유사하도록 설계한 적대적 텍스트를 생성해 RAG의 검색 코퍼스를 오염시키는 **최초의 단어 수준 백도어 공격** 프레임워크다.

- **공격 메커니즘**: 트리거 단어와 임베딩 공간에서 유사한 단어들을 식별한 뒤, 공격자 제어 오답을 포함하는 적대적 텍스트를 검색 코퍼스에 삽입. 사용자가 트리거 포함 쿼리를 입력하면 해당 적대적 문서가 최상위 검색 결과로 올라가 LLM이 오답을 생성.
- **기여**: 단어 수준 텍스트 편집만으로 검색기를 조작할 수 있음을 최초 실증. 기존 문서 단위 오염 대비 삽입 흔적이 적어 탐지가 어려움. 검색 코퍼스 접근 제어가 없는 오픈 도메인 RAG의 구조적 취약점 규명.
- **논문**: "WARP: A Word-Level Backdoor Attack Targeting RAG Systems via Retrieval Corpus Poisoning" — KDD 2026 (32nd ACM SIGKDD, 제주, Aug 9-13), Pages 867-878
- **저자**: Hui Liu, Yibo Zhou, Liguo Dong, Weidong Li, Shui Yu (Central China Normal University)
- **출처**: [ACM DL — WARP: A Word-Level Backdoor Attack Targeting RAG Systems](https://dl.acm.org/doi/10.1145/3770854.3780227) (KDD 2026, 2026-08-09~13 발표, snippet-verified: ACM DL DOI + RAG backdoor 연구 포털 2개 이상 독립 출처)

### RAG 지식 추출 공격·방어 체계적 벤치마크 (arXiv:2602.09319, KDD 2026, 2026-08-09~13 발표)

RAG는 엔터프라이즈 챗봇·의료 어시스턴트·에이전틱 메모리 등 지식 집약적 시스템의 핵심 인프라로 자리잡았다. 그러나 악의적으로 조작된 쿼리를 통해 RAG 지식 베이스의 민감한 콘텐츠를 추출하는 **지식 추출 공격(knowledge-extraction attack)**이 가능하다 — IP 도용·프라이버시 유출의 구조적 위험. 기존 연구들은 이기종 검색 임베딩·다양한 생성 모델·비표준 평가 지표와 비일관 데이터셋으로 분절되어 체계적 비교가 불가능했다.

- **기여**: RAG 지식 추출 공격·방어에 대한 **첫 체계적 벤치마크**. 폭넓은 공격·방어 전략 조합, 대표적 검색 임베딩 모델, 오픈/클로즈드 소스 생성기를 통일된 실험 프레임워크와 표준화된 프로토콜 하에서 다국어·복수 데이터셋에 걸쳐 평가. 단순 비교에서 실행 가능한 인사이트와 프라이버시 보존 RAG 개발을 위한 실용적 토대 제공.
- **핵심 발견**: 제로샷(기준) 추출도 무시할 수 없는 성공률을 보임. 쿼리 필터링·프롬프트 인젝션 저항성 기반 방어가 위험을 완화하지만 완전 차단은 어려움. 검색 임베딩 모델 선택과 생성기 종류 모두 추출 취약성에 영향.
- **논문**: "Benchmarking Knowledge-Extraction Attack and Defense on Retrieval-Augmented Generation (RAG)" — KDD 2026 (32nd ACM SIGKDD, 제주, Aug 9-13), v3 카메라 레디 2026-06-08
- **저자**: Zhisheng Qi, Utkarsh Sahu, Li Ma, Haoyu Han, Ryan Rossi, Franck Dernoncourt, Mahantesh Halappanavar, Nesreen Ahmed, Yushun Dong, Yue Zhao, Yu Zhang, Yu Wang
- **출처**: [arXiv:2602.09319 — Benchmarking Knowledge-Extraction Attack and Defense on Retrieval-Augmented Generation](https://arxiv.org/abs/2602.09319) (KDD 2026 발표 2026-08-09~13, snippet-verified: arXiv abs + arXiv html v3 + Huggingface Papers + liner.com 4개 이상 독립 출처)

### Before Reasoning Fails — 에이전틱 RAG의 사전-증거 절차적 실패 진단 (arXiv:2608.02011, 2026-08-03) [한국 사례]

에이전틱 RAG 평가 연구의 대부분은 최종 답변의 정확도에 집중하지만, 정답 추론이 시작되기 이전 단계에서 에이전트 궤적 자체가 절차적으로 실패하는 경우를 체계적으로 분석한 연구가 없었다. Daeyoung Roh(Independent Researcher)와 Donghee Han(KAIST)은 이 "사전-증거(pre-evidence) 절차적 실패"를 독립적 실패 유형으로 규명하고 진단 방법론을 제시했다.

- **핵심 발견**:
  1. 에이전틱 RAG 실패를 두 유형으로 분해 — **사전-증거 규율 실패(pre-evidence discipline failure)**: 검색 후 증거를 읽지 않고 최종화; **사후-골드-읽기 실패(post-gold-read failure)**: 올바른 증거를 읽었으나 추론 실패.
  2. HotpotQA·2WikiMultiHopQA·MuSiQue 3개 벤치마크 12,000개 paired trajectory 분석 결과, 두 실패 유형은 대체로 비중복(non-redundant) — 동시 발생(both-trigger) 비율 11.2~13.1%(regex·spaCy entity extractor 기준).
  3. **Read-Gate**: 최소 런타임 불변 제약 — "search 후, 최종화(finalization) 전에 반드시 read"를 강제하는 경량 정책. Read-Gate 강제 시 읽기를 건너뛰었을 궤적에서 LLM-Acc **+14.9~19.9 포인트**, 전체 최소 추론 셀에서 **+3.2~9.4 포인트** 향상.
- **의의**: 에이전틱 RAG 실패 진단을 "답변 오류"가 아닌 "궤적의 절차 준수 여부"로 재정의. Read-Gate는 기존 에이전트를 수정하지 않고 외부 정책으로 적용 가능. 동반 논문 HALT(arXiv:2608.02009)는 동일 저자가 검색 중단 기준을 최적화하는 해결책으로 제안.
- **저자**: Daeyoung Roh (Independent Researcher), Donghee Han (KAIST — Korea Advanced Institute of Science and Technology, 한국)
- **출처**: [arXiv:2608.02011 — Before Reasoning Fails: Pre-Evidence Procedural Failures in Agentic RAG](https://arxiv.org/abs/2608.02011) (2026-08-03, snippet-verified: arXiv abs + arXiv html + AI 분석 블로그 3개 이상 독립 출처)

### HALT — 에이전틱 검색의 증거-커버리지 기반 중단 정책 (arXiv:2608.02009, 2026-08-03) [한국 사례]

멀티홉 QA를 수행하는 RAG 검색 에이전트는 필요한 증거가 이미 누적된 이후에도 검색을 계속 반복해 비용과 지연을 높이고 노이즈를 추가하는 "과잉 검색(over-retrieval)" 문제가 있다. 기존 중단 기준은 생성기의 신뢰도(generator confidence)에 의존했으나, HALT는 이를 **증거 커버리지(evidence coverage)** 기반으로 전환한다.

- **핵심 설계**: 질문에서 필요한 홉 클레임(hop claims)을 생성한 뒤, 누적 증거가 각 클레임을 지지할 수 있을 때 검색을 중단하는 경량 검증-인식(verification-aware) 정책. 검색 에이전트 내부를 수정하지 않아 플러그인 방식으로 적용 가능.
- **두 가지 평가 설정**:
  1. **배포 가능 설정**: 질문에서 직접 홉 클레임 생성 — 실용적이나 작은 절감.
  2. **진단 상한선**: 골드(gold) 지지 사실 주석 활용 — 중복 검색 제거 최대치 확인.
- **결과**: HotpotQA·2WikiMultiHopQA·MuSiQue 3개 멀티홉 QA 벤치마크에서 중복 검색 감소 + Exact Match(EM) 성능 보존. 동반 논문 Before Reasoning Fails(arXiv:2608.02011, 같은 저자)의 진단에 대응하는 해결책.
- **의의**: RAG 에이전트 신뢰성을 "정답률" 외에 "검색 효율성"이라는 운영 메트릭으로 확장. 과잉 검색이 비용·지연·노이즈 모두에 영향을 미치는 프로덕션 환경에서 즉각 적용 가능.
- **저자**: Daeyoung Roh (Independent Researcher), Donghee Han (KAIST, 한국)
- **출처**: [arXiv:2608.02009 — HALT: Verification-Aware Stopping for Retrieval-Augmented Search Agents](https://arxiv.org/abs/2608.02009) (2026-08-03, snippet-verified: arXiv abs + arXiv html 2개 이상 독립 출처)

---

### MCP Dev Summit Seoul 2026 / 오픈소스 서밋 코리아 2026 — 한국 엔터프라이즈 에이전틱 AI·MCP 실무 현황 집대성 (2026-08-13~14, 서울) [한국 사례]

리눅스재단(Linux Foundation)과 에이전틱AI재단(AAIF)이 공동 주최한 'MCP 데브 서밋 서울 2026'이 2026년 8월 13~14일 서울 그랜드 인터컨티넨탈 파르나스에서 오픈소스 서밋 코리아 2026(2026-08-11~14)의 연계 행사로 개최됐다. 삼성전자·SK텔레콤·LG전자·현대자동차·현대오토에버·SK하이닉스·KT클라우드·네이버클라우드·카카오뱅크·라인플러스·ETRI 등 국내 핵심 IT 기업과 AWS·구글·마이크로소프트·IBM·퀄컴·레드햇·SAP·스노우플레이크·수세 등 글로벌 기업 전문가들이 에이전틱 AI와 MCP 스택의 실무 구현 사례를 공유했다.

- **기술 세션 주제**: MCP 프로토콜 개발, 멀티에이전트 시스템 설계, 엔터프라이즈 시스템·모델 연결, 멀티에이전트 워크플로 오케스트레이션, 도구 접근 보안, 성능 평가, AI 인프라 운영. 에이전트 아키텍처를 엔터프라이즈 프로덕션으로 안전하게 전환하기 위한 실무 전략이 중심 주제.
- **RAG 연관성**: MCP를 사내 지식 통합의 표준 인터페이스로 활용하는 Agentic RAG 아키텍처 패턴, RAG 서빙의 보안·오케스트레이션·성능 SLO 관리가 핵심 논의 영역. 서울 개발자 생태계가 소비자 기술·게임·AI 플랫폼에서 MCP 기반 RAG 에이전트 도입을 주도하는 것으로 평가됨.
- **의의**: 국내 대형 IT·금융·제조·통신 기업이 에이전틱 AI를 실험 단계에서 프로덕션 전환 단계로 이행하는 시점을 집약적으로 보여주는 국내 최대 규모 MCP 특화 개발자 행사. MCPA(MCP Architect) 실무 인증 도입도 병행 발표됨.
- **출처**: [아이티데일리 — '에이전틱 AI 프로덕션 전환 해법 모색'…MCP 데브 서밋](https://www.itdaily.kr/news/articleView.html?idxno=241017) (2026-08-14, snippet-verified: itdaily.kr + LF Events + byline.network + venturesquare.net 4개 이상 독립 출처)

---

### LLM within MCP Matters — MCP 서버 embedded data를 검색 도구 존재 시 LLM이 무시하는 행동 패턴 실증 (arXiv:2608.08467, SIGIR 2026 AgentSearch Workshop)

MCP 서버는 자주 사용하는 참조 데이터(예: 법률 식별자 조회 테이블)를 시스템 프롬프트 instructions에 직접 embed해 LLM이 검색 도구 호출 없이 즉시 활용할 수 있도록 설계하는 것이 일반적이다. 이 논문은 LLM이 실제로 이 embedded data를 사용하는지를 54,000 trial에 걸쳐 체계적으로 측정한다.

- **실험 설계**: production legal-information MCP 서버. 24개 LLM (Claude 9종·Gemini 6종·GPT 9종). embedded instruction data를 읽어야 올바른 답을 내는 쿼리에 대한 hit ratio를 두 조건에서 비교: (A) 검색 도구 없음 vs. (B) 검색 도구 존재.
- **핵심 발견**:
  - 조건 A(검색 도구 없음): **23/24 모델이 embedded data 정상 사용 (hit ratio ≥98%)** — 모델들은 embedded data를 읽고 활용하는 능력을 보유.
  - 조건 B(검색 도구 존재): **9개 모델이 hit ratio 15% 이하로 급락** — 검색 도구가 존재하면 embedded data를 건너뛰고 도구를 호출하는 "행동 선호(behavioral preference)" 우세.
  - 두 조건 비교로 확인: 실패는 능력 부재가 아닌 행동 선호 문제.
- **의의**: MCP 서버를 설계할 때 instruction-embedded data만으로는 LLM의 신뢰할 수 있는 소비를 보장하기 어렵다는 실증 근거. 법률·금융·의료처럼 정형화된 식별자 참조가 핵심인 도메인에서 embedded lookup table 대신 검색 가능한 툴 형식으로 데이터를 노출해야 함을 시사. Agentic RAG + MCP 서버 설계 원칙에 직접적인 함의를 제공하는 실험적 연구.
- **출처**: [arXiv:2608.08467 — LLM within MCP Matters: Measuring Inefficient Resource Utilization Driven by LLMs](https://arxiv.org/abs/2608.08467) (SIGIR 2026 AgentSearch Workshop, snippet-verified: arXiv abs + arXiv html 2개 독립 출처)

---

### GTA-RAG — 그래프 궤적 증강 강화학습 기반 멀티턴 RAG 추론 (arXiv:2608.22479, 2026-08-23)

> Jun Chen, Yongchao Liu, Pengyu Qiu, Jiajun Zheng, Juelu Zhang, Yujie Zeng, Qin Zhang, Ziyue Qiao, Xiao Luo. cs.AI · cs.IR. 2026-08-23 제출.

- **문제**: 에이전틱 RAG에서 강화학습(RL) 기반 접근법은 **최종 답변 보상(final-answer reward)만을 희소 감독 신호로 사용**한다. 이 방식은 에이전트가 실제로 올바른 증거 체인을 검색·활용했는지 여부를 무시하며, 결과적으로 멀티홉 추론에서 중간 검색 단계가 지도되지 않아 학습이 비효율적이고 해석 불가능하다.
- **해결책 (GTA-RAG)**: ① 엔터티-문서 그래프에서 연결된 문서 경로(connected document paths)를 샘플링해 멀티홉 QA 궤적(trajectories)을 합성, ② 배포된 리트리버로 궤적을 검증해 실제 검색 가능한 증거 체인만 선별, ③ **궤적 수준 보상(trajectory-level rewards)**으로 RL을 수행해 최종 답변뿐만 아니라 검색 경로 자체를 감독. 이를 통해 멀티턴 추론에서 근거 있는 검색 행동을 학습한다.
- **의의**: 에이전틱 멀티홉 RAG에서 RL 감독의 희소성 문제를 "그래프 기반 궤적 합성"으로 해결하는 접근법. 기존의 최종 답변 중심 보상이 야기하는 블랙박스 검색 행동을 궤적 수준 보상으로 투명화한다. 엔터티 그래프를 검색 궤적 생성 인프라로 활용하는 패턴은 Knowledge Graph RAG와 Agentic RAG의 교차점에서 실용적 가치가 크며, 멀티홉 QA·법률·의료 등 다단계 증거 추적이 필요한 도메인에 적용 가능하다.
- **저자**: Jun Chen, Yongchao Liu, Pengyu Qiu, Jiajun Zheng, Juelu Zhang, Yujie Zeng, Qin Zhang, Ziyue Qiao, Xiao Luo
- **출처**: [arXiv:2608.22479 — GTA-RAG: Graph-Trajectory-Augmented Reinforcement Learning for Multi-Turn Retrieval-Augmented Reasoning](https://arxiv.org/abs/2608.22479) (2026-08-23, snippet-verified: arXiv abs 스니펫 + arXiv html 스니펫 2개 이상 독립 출처)

### Graph-R1 — 에이전틱 GraphRAG를 위한 최초 종단 간 강화학습 프레임워크 (arXiv:2507.21892, ICML 2026)

> Haoran Luo, Haihong E, Guanting Chen, Qika Lin, Yikai Guo, Fangzhi Xu, Zemin Kuang, Meina Song, Xiaobao Wu, Yifan Zhu, Luu Anh Tuan (LHRLAB). ICML 2026 채택. GitHub: LHRLAB/Graph-R1.

- **문제**: 기존 GraphRAG 방법론은 멀티홉 추론이 필요한 복잡한 질문에서 사전 정의된 휴리스틱 쿼리·검색 단계에 의존해 LLM의 추론 잠재력을 충분히 활용하지 못한다. 또한 검색 과정 전체가 하나의 통합된 보상 신호로 최적화된 사례가 없었다.
- **Graph-R1 접근법**: **최초의 에이전틱 GraphRAG 종단 간 강화학습 프레임워크** — 세 가지 핵심 구성 요소.
  - **경량 지식 하이퍼그래프(Lightweight Knowledge Hypergraph)**: 에이전트가 탐색할 그래프 환경을 사전 구축. 대규모 KG 전체를 메모리에 올리지 않고도 멀티홉 추론 경로를 지원.
  - **"생각-쿼리-검색-재생각(think-generate query-retrieve subgraph-rethink)" RL 사이클**: 에이전트가 그래프와 다중 턴으로 상호작용하면서 하위 그래프를 검색·통합해 추론을 고도화.
  - **명시적 보상 메커니즘(Explicit Reward Mechanism)**: 중간 검색 행동을 포함한 전체 추론 과정을 종단 간으로 최적화.
- **결과**: 표준 RAG 데이터셋에서 기존 GraphRAG 및 RL 기반 RAG 방법론 대비 추론 정확도·검색 효율·생성 품질 전 항목에서 우위. ICML 2026 채택.
- **의의**: GTA-RAG(arXiv:2608.22479)가 궤적 합성 + RL로 멀티홉 검색 경로를 학습한다면, Graph-R1은 에이전트가 **지식 그래프를 환경으로 직접 탐색**하면서 RL로 최적화되는 통합 아키텍처다. "검색을 결정으로 학습"이라는 패러다임의 대표 ICML 2026 논문.
- **저자**: Haoran Luo, Haihong E, Guanting Chen 외 8인
- **출처**: [arXiv:2507.21892 — Graph-R1: Towards Agentic GraphRAG Framework via End-to-end Reinforcement Learning](https://arxiv.org/abs/2507.21892) (ICML 2026, snippet-verified: arXiv abs + ICML 2026 poster page + GitHub LHRLAB/Graph-R1 3개 이상 독립 출처)

### GraphRAG-R1 — 과정 제약 강화학습 기반 적응형 그래프 검색 증강 생성 (arXiv:2507.23581, WWW 2026)

> Beihang University 외 연구팀. ACM Web Conference 2026 (WWW 2026) 채택 (DOI: 10.1145/3774904.3792589). GitHub: ycygit/GraphRAG-R1.

- **문제**: 기존 GraphRAG 방법론은 쿼리·검색 단계가 사전 정의 휴리스틱에 의존해 복잡한 멀티홉 추론이 필요한 질문 처리 시 병목이 발생한다. 검색 비용과 정확도를 동시에 최적화하는 메커니즘이 부재하다.
- **GraphRAG-R1 접근법**: **과정 제약 결과 기반 강화학습(Process-Constrained Outcome-based RL)**으로 LLM을 학습시켜 적응형 그래프 검색을 가능하게 한다.
  - **PRA(Progressive Retrieval Attenuation) 보상**: 필수적인 검색만 장려하고 불필요한 검색 반복을 억제해 검색 효율 향상.
  - **CAF(Cost-Aware F1) 보상**: 모델 성능과 계산 비용을 균형있게 최적화해 답변 품질과 레이턴시 트레이드오프 조정.
  - 과정 제약(process constraint)을 통해 검색 절차의 각 중간 단계를 정책 수준에서 제어.
- **결과**: 멀티홉 추론 벤치마크에서 기존 GraphRAG 및 기타 RAG 방법론 대비 추론 정확도·검색 효율·생성 품질 향상. WWW 2026(ACM Web Conference 2026) 채택.
- **의의**: Graph-R1(ICML 2026)이 에이전트 탐색 사이클 전체를 RL로 최적화한다면, GraphRAG-R1은 **검색 비용 인식 보상 설계**를 도입해 프로덕션 환경의 비용-성능 트레이드오프를 명시적으로 다룬다. 에이전틱 GraphRAG RL 분야의 두 갈래(탐색 최적화 vs 비용 인식 제어)가 ICML/WWW 2026에서 동시에 제안된 점이 주목된다.
- **저자**: Beihang University 외
- **출처**: [arXiv:2507.23581 — GraphRAG-R1: Graph Retrieval-Augmented Generation with Process-Constrained Reinforcement Learning](https://arxiv.org/abs/2507.23581) (WWW 2026, snippet-verified: arXiv abs + ACM DL DOI 10.1145/3774904.3792589 + Beihang Univ. research page + GitHub 4개 이상 독립 출처)

### MCite-RL — 인용 강화 에이전틱 RL로 신뢰 가능한 멀티모달 RAG (arXiv:2608.21808, 2026-08-22)

> Suifeng Zhao, Zida Liu, Xinyu Lei, Lei Sun, Jun Gao, Sujian Li. cs.CL. 2026-08-22 제출.

- **문제**: 멀티모달 RAG(MLLM)에서 시각 인용(visual citation) — 답변의 어느 부분이 어느 이미지의 어느 영역에서 왔는지를 정확히 명시하는 것 — 은 추적 가능성(traceability)과 검증 가능성(verifiability)을 위해 필수적이다. 그러나 기존 RAG+SFT 방법은 교차 모달 추론(cross-modal reasoning)이 취약해 ① 시각 인용이 부정확하거나 ② 생성된 답변과 인용이 서로 분리(decoupling)되는 문제가 발생한다.
- **해결책 (MCite-RL)**: 두 가지 핵심 구성 요소를 결합한 에이전틱 RL 프레임워크.
  - **Agentic Refinement 모듈**: 반복 검색 → 추론 → 재귀적 크롭(recursive cropping)의 루프로 인용 후보 공간을 점진적으로 축소. 인용을 "정적 단계(static step)"가 아닌 "증거 기반 동적 추론 과정(evidence-driven reasoning process)"으로 전환.
  - **Citation-enhanced Reward**: 과정 수준(process-level) 피드백과 결과 수준(outcome-level) 피드백을 동시에 RL 보상으로 통합. 답변 정확도(answer accuracy)와 출처 추적 가능성(source traceability)을 공동으로 최적화.
- **결과**: 멀티모달 RAG 벤치마크에서 답변 정확도·시각 인용 정밀도 동시 향상. 교차 모달 추론의 일관성 개선.
- **의의**: GraphRAG-R1(WWW 2026)·Graph-R1(ICML 2026)이 멀티홉 텍스트 추론에서 RL을 활용한다면, MCite-RL은 **멀티모달 인용 추론**에 RL을 적용해 MLLM 기반 RAG의 신뢰성 기준을 높인다. PDF 보고서·의료 영상·기술 매뉴얼 등 이미지-텍스트 혼합 문서에서 근거 추적이 중요한 엔터프라이즈 RAG에 직접 적용 가능한 방향을 제시한다.
- **저자**: Suifeng Zhao, Zida Liu, Xinyu Lei, Lei Sun, Jun Gao, Sujian Li
- **출처**: [arXiv:2608.21808 — MCite-RL: Towards Reliable Multimodal RAG via Citation-enhanced Agentic Reinforcement Learning](https://arxiv.org/abs/2608.21808) (2026-08-22, snippet-verified: arXiv abs + arXiv html + arXiv cs.CL 주간 목록 3개 이상 독립 출처)

### AgenticRag-R1 — 메모리 스택과 계층 보상 기반 에이전틱 멀티스텝 RAG 강화학습 프레임워크 (arXiv:2608.29622, 2026-08-30)

> Xinke Jiang, Yue Fang, Zhibang Yang, Jiaran Gao, Zhixin Zhang, Tao Feng, Rihong Qiu, Wentao Zhang, Hongxin Ding, Ruizhe Zhang, Yongxin Xu, Yuheng Huang, Xu Chu, Junfeng Zhao, Yasha Wang. cs.MA·cs.AI. 2026-08-30 제출.

- **문제**: 복잡한 멀티스텝 질의에서 RAG는 ① 중간 결과의 지속적 기억(메모리 부재) ② 단순 행동 공간으로 인한 적응적 검색 실패 ③ 장기 지평선(long-horizon) RL 학습의 희소 보상 문제 등 세 가지 구조적 한계가 있다.
- **해결책 (AgenticRag-R1)**: RL로 멀티스텝 추론·검색·기억화를 심층 통합한 에이전틱 프레임워크.
  - **메모리 스택 (Memory Stack)**: 중간 검색 결과와 추론 상태를 계층 구조로 누적 관리. 에이전트가 장기 의존 문맥을 유지하면서 단계별로 자원을 참조하거나 무효화.
  - **세분화된 행동 공간 (Fine-Grained Action Space)**: retrieve / reason / store / discard / answer 등 원자 행동을 정의해 에이전트가 복잡한 검색 전략을 표현 가능하게 함.
  - **계층 행동 인식 보상 (Hierarchical Action-Aware Rewards)**: 중간 행동 품질과 최종 답변 정확도를 함께 보상하는 이중 계층 RL 보상 설계. 희소 최종 보상 단독 학습 대비 정책 수렴 안정화.
  - **정보 인식 궤적 거부 전략 (Information-Aware Trajectory Rejection)**: 저품질 전이(low-information transitions)를 학습 배치에서 능동적으로 제거해 장기 지평선 학습의 노이즈를 감소시킴.
- **결과**: 멀티스텝 추론 벤치마크에서 기존 아키텍처 대비 검색·추론·기억 통합 과제 정확도 향상.
- **의의**: MCite-RL(arXiv:2608.21808)이 멀티모달 인용 정확도에 RL을 적용한다면, AgenticRag-R1은 **에이전트가 장기 지평선에서 스스로 기억 관리를 학습**하는 방향을 제시한다. 복수 턴 검색이 필요한 복잡한 엔터프라이즈 RAG 워크플로우에서 메모리 계층 설계가 핵심 요소임을 실증.
- **저자**: Xinke Jiang, Yue Fang, Zhibang Yang, Jiaran Gao, Zhixin Zhang, Tao Feng, Rihong Qiu, Wentao Zhang, Hongxin Ding, Ruizhe Zhang, Yongxin Xu, Yuheng Huang, Xu Chu, Junfeng Zhao, Yasha Wang
- **출처**: [arXiv:2608.29622 — AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://arxiv.org/abs/2608.29622) (2026-08-30, snippet-verified: arXiv abs + emergentmind.com 2개 이상 독립 출처)

### ACToR — 생성 중 임계 토큰 감지 기반 온디맨드 RAG (arXiv:2609.01601, 2026-09-01)

> **ACToR: Adaptive Critical Token-Aware Retrieval for Repository-Level Code Generation** (arXiv:2609.01601, 2026-09-01, IEEE Transactions on Software Engineering 심사 중)

- **문제**: 실세계 코드 저장소는 LLM 입력 길이 한계를 초과하는 경우가 많아 기존 RAG로 저장소 전체 컨텍스트를 제공하기 어렵다. 기존 방법은 **태스크 레벨의 정적 컨텍스트**를 제공하는 방식이라, 생성 중 실제로 외부 참조가 필요한 세부 토큰 위치를 식별하지 못한다.
- **해결책 (ACToR — Adaptive Critical Token-aware Retrieval)**:
  - 코드 생성 중 모델이 **저장소 컨텍스트가 필요한 임계 토큰(critical token)**을 자동으로 감지하고, 해당 위치에서만 온디맨드로 검색을 트리거.
  - **위치 인식 가중치(position-aware weighting)**: 밀집 검색기(dense retriever)에서 생성 위치와 관련성 높은 컨텍스트를 우선 순위화.
  - 정적 사전 검색이 아닌 **생성 과정 중 동적·세분화 검색** — 필요한 순간에만 저장소를 참조하므로 컨텍스트 낭비 없이 정밀한 지원 가능.
- **결과**:
  - RepoExec 벤치마크: 최신 방법 대비 상대적 향상 **+8.4%**
  - CoderEval 벤치마크: 상대적 향상 **+15.4%**
- **의의**: AgenticRag-R1이 멀티스텝 QA에서 에이전트가 언제 검색할지를 RL로 학습한다면, ACToR는 **코드 생성의 토큰 단위로 검색 트리거를 정밀화**하는 방식으로 아이디어를 보완. 저장소 수준 코드 생성의 RAG를 "태스크 단위 일괄 검색"에서 "토큰 단위 온디맨드 검색"으로 전환하는 방향을 실증.
- **저자**: Kefeng Duan, Dewu Zheng, Yanlin Wang, Terry Yue Zhuo, Mingwei Liu, Jianxing Yu, Jiachi Chen, Ensheng Shi, Xilin Liu, Yuchi Ma, Zibin Zheng
- **출처**: [arXiv:2609.01601 — Adaptive Critical Token-Aware Retrieval for Repository-Level Code Generation](https://arxiv.org/abs/2609.01601) (2026-09-01, cs.SE·cs.AI·cs.CL, IEEE TSE 심사 중, snippet-verified: arXiv abs + arXiv html + arXiv PDF 3개 이상 독립 출처)

### Agent-Enhanced Heterogeneous Graph RAG — 이종 학술 그래프 에이전틱 RAG (arXiv:2609.00761, WWW 2026)

> **Agent-Enhanced Heterogeneous Graph RAG for Academic Question Answering** (arXiv:2609.00761, 2026-09-01, ACM Web Conference 2026 / WWW '26, Dubai)

- **문제**: 이종 학술 그래프(저자·논문·베뉴 등 이질적 노드 혼재)에서의 Academic QA는 단순 속성 조회부터 멀티홉 추론까지 쿼리 복잡도가 다양함. 기존 RAG의 세 가지 구조적 한계: ① 고정 검색 전략(쿼리 복잡도 무관), ② 증거 충분성 평가 부재(불완전·비정렬 증거 초래), ③ 그래프 팩트 기반 구조적 검증 부재.
- **해결책 (3-에이전트 파이프라인)**:
  - **쿼리 인식 검색 에이전트**: 쿼리 유형을 분석해 적절한 그래프 탐색 전략(깊이 우선/폭 우선/최단경로 등)을 동적으로 선택.
  - **충분성 인식 재랭킹 에이전트**: 회수된 증거의 완전성을 평가하고, 부족하면 서브그래프를 적응적으로 확장해 추가 검색.
  - **그래프 기반 검증 에이전트**: 생성된 답변이 엔티티·관계·속성 팩트와 일치하는지 그래프 기반으로 최종 확인.
- **데이터**: OpenAlex + DBLP 기반 이종 학술 그래프
- **결과**: LLM 단독·그래프 증강 RAG 베이스라인·에이전트 기반 베이스라인 대비 일관적 성능 향상
- **의의**: 에이전틱 RAG의 "검색-충분성 판단-검증"을 세 에이전트로 명시적으로 분리한 구조. ACToR의 토큰 단위 온디맨드 검색과 달리, **서브그래프 탐색 단계를 에이전트 의사결정으로 세분화**하는 보완적 접근.
- **출처**: [arXiv:2609.00761 — Agent-Enhanced Heterogeneous Graph RAG for Academic Question Answering](https://arxiv.org/abs/2609.00761) (2026-09-01, ACM WWW 2026, snippet-verified: arXiv abs + arXiv html 2개 이상 독립 출처)

### CodePoisonRAG — 코드 생성 RAG 지식 기반 오염 공격 프레임워크 (arXiv:2609.02774, 2026-09-02)

> **CodePoisonRAG: Knowledge Poisoning Attacks on Retrieval-Augmented Code Generation** (arXiv:2609.02774, 2026-09-02, University of Duisburg-Essen)

- **문제**: 코드 생성 RAG(RACG)는 외부 코드 아티팩트·문서·패치를 검색해 생성 컨텍스트에 통합하는 방식으로 동작. 이 외부 지식에 대한 의존이 **신뢰 경계(trust boundary) 취약점**을 생성 — 오염된 아티팩트가 LLM 자체를 수정하지 않고도 생성 코드에 영향을 미칠 수 있다.
- **공격 방법 (CodePoisonRAG)**:
  - **CWE 특화 취약점 주입(Vulnerability Injection)**: CWE(Common Weakness Enumeration) 분류 체계에 맞는 취약점 코드 패턴을 정상 아티팩트에 삽입.
  - **의미론적 오기재(Semantic Mislabeling)**: 태스크에 정상적으로 매칭되는 것처럼 보이는 메타데이터·설명을 거짓으로 부여해 RAG 검색 필터를 우회.
  - 두 기법의 조합으로 기존 방어 전략에도 **공격 성공률 0.80~0.93** 달성.
- **의의**: RACG 시스템의 외부 지식 신뢰 경계가 실질적 보안 위협임을 정량적으로 실증. 코드 생성 RAG를 프로덕션에 배포하는 조직은 코드 아티팩트 저장소의 무결성 검증·서명·격리 정책이 필수임을 시사. DenialRAG·KidnapRAG가 QA 에이전틱 RAG 보안을 다룬다면, CodePoisonRAG는 **코드 생성 특화 RAG 보안**의 첫 체계적 프레임워크.
- **저자**: Varun Gadey, Ziad Marey, Alexandra Dmitrienko (University of Duisburg-Essen, 독일)
- **출처**: [arXiv:2609.02774 — CodePoisonRAG: Knowledge Poisoning Attacks on Retrieval-Augmented Code Generation](https://arxiv.org/abs/2609.02774) (2026-09-02, snippet-verified: arXiv abs + arXiv html + arXiv cs pastweek 목록 3개 이상 독립 출처)

### APT-RAG — 적응적 계획과 위상 인식 증거 수집 기반 트리형 RAG (arXiv:2609.04981, 2026-09-04) [🇰🇷 한국 기관]

> **A Tree-based RAG Framework for Evidence-Intensive QA via Adaptive Planning and Topology-Aware Evidence Gathering** (arXiv:2609.04981, 2026-09-04, 고려대학교 · 한양대학교 · 현대자동차)

- **문제**: 증거 집약적 QA(evidence-intensive QA)는 질문 하나를 답하기 위해 수십~수백 개의 분산된 문서를 종합해야 한다. 기존 트리·그래프 구조 기반 RAG의 두 가지 한계: ① **구조 경직성(structural rigidity)** — 추론 트리가 고정된 형태로 확장되어 질문 의존성·증거 요구에 따른 적응적 분기가 불가능하다. ② **위상 무지 증거 수집(topology-ignorant evidence gathering)** — 서로 다른 추론 노드 간 증거 통합 없이 각 노드가 독립적으로 검색해 증거 누락이 발생한다.
- **해결책 (APT-RAG — Adaptive Planning and Topology-aware evidence gathering)**:
  - **적응적 계획(Adaptive Planning)**: 질문 의존성과 증거 요구량을 분석해 추론 트리를 동적으로 확장. 고정된 깊이·분기 수 대신 질문의 복잡도에 맞춰 트리 구조를 적응적으로 결정.
  - **위상 인식 증거 수집(Topology-Aware Evidence Gathering)**: ① 형제 노드(sibling) 간 증거 재사용, ② 직접 검색(direct retrieval), ③ 자식 노드에서 부모 노드로의 증거 집계(evidence aggregation from child nodes) — 세 가지 메커니즘으로 트리 내 증거 커버리지를 극대화.
- **결과**: 기존 구조화 RAG 방법 대비 증거 집약적 QA 벤치마크에서 일관적 성능 향상
- **의의**: Agent-Enhanced Heterogeneous Graph RAG(arXiv:2609.00761)가 이종 그래프에서 3-에이전트로 검색 충분성을 판단한다면, APT-RAG는 **트리 구조 자체를 질문 복잡도에 맞춰 동적으로 성장**시키는 방향으로 적응적 계획 개념을 구체화한다. 고려대·한양대·현대자동차 산학협력 — 복잡한 기술 문서·규격서 기반 다중 증거 합성 QA 수요가 연구 동기로 작용했을 가능성이 있다.
- **저자**: Songeun Lee, Kyungjin Min, Injae Na, Suyeong Lee, Chiyoung Kim, Woohwan Jung (고려대학교 Korea University · 한양대학교 Hanyang University · 현대자동차 Hyundai Motor Company)
- **출처**: [arXiv:2609.04981 — A Tree-based RAG Framework for Evidence-Intensive QA via Adaptive Planning and Topology-Aware Evidence Gathering](https://arxiv.org/abs/2609.04981) (2026-09-04, snippet-verified: arXiv abs + arXiv html 2개 이상 독립 출처)

### 신뢰할 수 있는 그래프-에이전틱 RAG — 사회적 선(社會的 善) 적용을 위한 아키텍처와 실패 전파 분석 (arXiv:2609.06391, 2026-09-06)

> **Building Trustworthy Graph-Agentic RAG for Social Good: Architectures, Failure Propagation, and Assurance by Construction** (arXiv:2609.06391, 2026-09-06, Vijay Bommireddy · Raviteja Bommireddy)

그래프-에이전틱 RAG는 구조화된 증거와 적응형 컨트롤러(계획·관계 순회·중간 클레임 검증·서브태스크 위임·툴 사용)를 결합하는 강력한 아키텍처다. 그러나 이러한 커플링은 **실패 전파(failure propagation)** 의 위험을 내포한다 — 그래프 구성 단계의 결함이 검색 증거로 흘러들어 이후 제어 결정을 변형하고 최종적으로 고위험 결과로 이어질 수 있다. 이 논문은 신선도·인가·추적가능성·감독·이의제기(recourse)가 답변 품질만큼 중요한 **사회적 선 적용 환경**(의료·법률·공공서비스·위기대응 등)에서 신뢰할 수 있는 그래프-에이전틱 RAG를 설계·평가하기 위한 체계적 프레임워크를 제시한다.

**핵심 기여:**
- **아키텍처 분류**: 그래프-에이전틱 RAG의 구조적 변형체들을 분류하고 각 설계 선택이 신뢰성에 미치는 영향을 체계화.
- **실패 전파 분석**: 그래프 구성 결함 → 검색 증거 오염 → 제어 결정 변형 → 최종 결과 오류로 이어지는 **연쇄 실패 경로(coupled failure paths)** 식별. 그래프 구조 오류가 단순 검색 오류보다 심각한 이유를 정량적으로 분석.
- **Assurance by Construction**: 신선도 보장(freshness assurance)·인가 통제(authorization control)·추적가능성(traceability)·인간 감독(oversight)·이의제기 메커니즘(recourse mechanism)을 시스템 설계 단계에서 내재화하는 방법론 제시.

**의의:** CodePoisonRAG(arXiv:2609.02774)가 공격자의 능동적 오염을 다룬다면, 이 논문은 **시스템 설계 자체의 구조적 취약성**이 고위험 도메인(의료·법률·공공)에서 어떻게 실패 연쇄를 일으키는지를 정면으로 다룬다. 그래프-에이전틱 RAG가 점점 더 고위험 결정 보조 시스템으로 채용되는 추세에서, 신뢰성 보장이 성능 지표와 동등하게 설계 목표로 다뤄져야 함을 주장하는 참조 문헌.

- **저자**: Vijay Bommireddy, Raviteja Bommireddy
- **출처**: [arXiv:2609.06391 — Building Trustworthy Graph-Agentic RAG for Social Good: Architectures, Failure Propagation, and Assurance by Construction](https://arxiv.org/abs/2609.06391) (2026-09-06, snippet-verified: arXiv abs + arXiv html 2개 이상 독립 출처)

### Verbal-R3 — 언어적 리랭커: 검색과 추론을 잇는 에이전틱 RAG 프레임워크 (arXiv:2605.01399, ACL 2026) [🇰🇷 한국 기관]

> **Verbal-R3: Verbal Reranker as the Missing Bridge between Retrieval and Reasoning** (arXiv:2605.01399, ACL 2026 Long Papers, 서울대학교 · DGIST · Samsung Electronics)

복잡한 멀티홉 QA에서 기존 에이전틱 RAG의 핵심 한계는 검색기가 반환한 패시지의 **리랭킹이 LLM 추론과 단절**되어 있다는 점이다. 점수 기반 리랭커는 관련도를 수치로 반환하지만, LLM이 왜 이 패시지를 어떻게 활용해야 하는지에 대한 설명 없이 전달되어 생성기가 추론 과정에서 검색 컨텍스트를 효과적으로 통합하지 못하는 문제가 발생한다.

**핵심 기여 — Verbal-R3 프레임워크:**
- **Generator(생성기)**: 반복적 검색(iterative retrieval)과 추론(reasoning)을 수행하며, Verbal Reranker에서 받은 관련도 점수와 Verbal Annotation을 가이드로 활용.
- **Verbal Reranker(언어적 리랭커)**: 단순 점수가 아닌 **Verbal Annotations**—쿼리와 검색된 컨텍스트 사이의 논리적 연결을 명시적으로 서술한 분석 내러티브—를 생성해 Generator에 반환. 리랭킹의 이유가 언어로 전달됨으로써 추론 지원 효과를 극대화.
- **관련도 가이드 테스트 타임 스케일링(Relevance-Guided Test-Time Scaling)**: 관련도 신호를 기반으로 테스트 타임 컴퓨트를 효율적으로 배분해 효과적인 추론 궤적 확장(trajectory expansion)을 가능하게 함.

**결과**: 복잡한 QA 벤치마크에서 최고 수준의 성능(state-of-the-art) 달성.

**의의**: KidnapRAG·CodePoisonRAG·APT-RAG가 에이전틱 RAG의 취약점과 구조적 한계를 다룬다면, Verbal-R3는 **리랭커-생성기 인터페이스를 언어 계층으로 승격**시켜 에이전틱 RAG의 검색-추론 통합 품질 자체를 높이는 방향을 제시한다. 서울대학교 전기·정보공학부 Sungroh Yoon 교수 연구팀(BK21 FOUR 프로그램) + DGIST + Samsung Electronics 공동 연구, 한국 정부(IITP·NRF) 지원.

- **저자**: Sangkwon Park, Donghun Kang (Seoul National University), Jisoo Mok (DGIST), Sungroh Yoon (Seoul National University)
- **출처**: [arXiv:2605.01399 — Verbal-R3: Verbal Reranker as the Missing Bridge between Retrieval and Reasoning](https://arxiv.org/abs/2605.01399) / [ACL Anthology 2026.acl-long.1712](https://aclanthology.org/2026.acl-long.1712/) (ACL 2026 Long Papers, snippet-verified: arXiv abs + arXiv pdf + ACL Anthology 3개 이상 독립 출처)

### Q2D-Web — Perplexity의 에이전틱 RAG 대규모 검색 벤치마크 (arXiv:2609.08887, 2026-09-08)

> **Q2D-Web: A Large-Scale Benchmark for Retrieval in Agentic RAG Systems** (arXiv:2609.08887, 2026-09-08, Perplexity)

에이전틱 RAG 파이프라인에서 1단계 검색기(first-stage retriever)를 대규모 프로덕션 환경에서 평가하는 공개 벤치마크가 존재하지 않는다는 공백을 해소하기 위해 Perplexity가 개발한 대규모 검색 벤치마크. 기존 벤치마크는 인간이 작성한 쿼리를 사용하는 반면, 에이전틱 RAG 파이프라인은 **에이전트(LLM)가 재작성한 쿼리(machine-written reformulations)**를 검색기에 전달하기 때문에 쿼리 분포가 근본적으로 다르다.

**Q2D-Web 구성:**
- **코퍼스**: 1억 9천만(190M) 개 웹 문서
- **쿼리**: 69,721개의 에이전트 재작성 쿼리 — 9개월간의 PII-프리 프로덕션 검색 트래픽에서 샘플링
- **10개 언어**: 영어 65.8% 포함, 한국어·일본어·독일어·프랑스어 등 다국어
- **9개 도메인**: 프로그래밍, 법률, 헬스, 금융, 여행 등
- **3종 관련성 판단셋**: 에이전트 인용 출처, 프로덕션 웹 랭킹, LLM 추가 판단 — 단일 레이블링에 의존하지 않는 다중 관련성 판단으로 신뢰도 보강. 쿼리당 평균 99.6개의 긍정 판단.

**13개 검색기 벤치마크 결과:**
- 검색기의 상대적 순위는 판단셋 종류에 관계없이 대체로 일관됨
- 그러나 **도메인·쿼리 언어·쿼리 유형별로 순위가 크게 달라짐** — 도메인 특화 평가의 필요성을 실증
- `pplx-embed-v1-4b`: Web Ranking 및 Combined 판단셋에서 선두
- `Nemotron-3-Embed-8B`: Citation 관련성 판단셋에서 선두
- 공개 리더보드로 지속 업데이트 예정

**의의**: "에이전트가 재작성한 쿼리"라는 프로덕션 에이전틱 RAG의 실제 입력 분포를 반영한 최초의 대규모 공개 벤치마크. 인간 쿼리 중심 평가(BEIR·MTEB 등)와 에이전틱 RAG 프로덕션 성능 간의 괴리를 정량화하고, 다국어·도메인별 검색기 평가를 위한 참조점을 제공한다. 한국어 포함 10개 언어 지원이라는 점에서 한국어 에이전틱 RAG 검색기 선택에도 직접적인 시사점을 준다.

- **저자**: Maximilian Schall, Sedigheh Eslami, Markus Krimmel, Antoine Chaffin, Louis Milliken, Bo Wang, Denis Bykov (Perplexity)
- **출처**: [arXiv:2609.08887 — Q2D-Web: A Large-Scale Benchmark for Retrieval in Agentic RAG Systems](https://arxiv.org/abs/2609.08887) / [Perplexity 블로그 — Q2D-Web: Evaluating First-Stage Retrievers at Scale](https://www.perplexity.ai/hub/blog/q2d-web) (2026-09-09, snippet-verified: arXiv abs + alphaxiv + awesomepapers + Perplexity community forum + AlphaSignal 5개 이상 독립 출처)

### MOSAIC — 쿼리 인식 GraphRAG 탐색 정책 적응 (arXiv:2609.11065, 2026-09-10) [🇰🇷 한국 기관]

> **MOSAIC: Query-Aware Exploration Policy Adaptation for GraphRAG** (arXiv:2609.11065, 2026-09-10, KT Corporation)

GraphRAG의 구조적 불일치 문제를 해소하기 위한 훈련 불필요(training-free) 프레임워크. 기존 GraphRAG 시스템은 단일 전역(global) 탐색 정책을 모든 쿼리에 동일하게 적용한다. 그러나 직접 사실 조회 쿼리는 컴팩트한 로컬 이웃이 필요하고, 비교 쿼리는 여러 대상의 균형 잡힌 커버리지가 필요하며, 매개 추론 쿼리는 약하게 연결된 커넥터를 통한 더 깊은 경로를 필요로 한다는 점에서 단일 고정 정책은 쿼리 유형별 최적화에 실패한다.

**핵심 기여 — MOSAIC (Query-Aware Exploration Policy Adaptation):**
- **쿼리별 제어 문제로의 공식화**: GraphRAG 검색을 "쿼리마다 독립된 탐색 제어 문제"로 재정의. 코퍼스 그래프·인덱스·스코어링 함수·그라운딩 절차·답변 생성기는 고정 공유하고, 탐색 정책만 쿼리에 맞게 동적으로 생성.
- **LLM 분석기**: 쿼리 특화 증거 요건을 분석해, 시드 선택(seed selection)·그래프 순회(graph traversal)·중단(stopping)·증거 선택(evidence selection) 4가지 차원에 걸친 제한 정책(bounded policy)을 자동 생성.
- **훈련 불필요 드롭인(plug-in)**: 기존 GraphRAG 파이프라인을 재훈련 없이 교체 가능.

**성능 결과 (GraphRAG-Bench):**
- Medical 도메인: 쿼리 가중 Answer Correctness **76.97** (기존 최강 고정 정책 대비 **+5.13포인트**)
- Novel 도메인: **64.33** (+4.43포인트)
- 전체: 가장 강력한 정규 고정 정책 대비 **+9.96포인트** 향상
- Fixed Wide 정책 대비 평가 경로 **81.9% 절감**, 채택 증거 항목 **47.2% 절감**

**의의**: KT Corporation 주도의 한국 RAG 연구에서 GraphRAG 탐색 정책을 단일 전역 설정에서 쿼리 인식 동적 생성으로 전환하는 접근을 실증한 사례. "에이전트가 검색 전략을 스스로 설계"한다는 메타 에이전틱 RAG 패러다임의 한 구현으로 볼 수 있으며, 재훈련 없이 기존 GraphRAG 스택에 삽입 가능한 실용성이 강점이다.

- **저자**: EunKyeong Lee, Kyeong-Jin Oh, Jinwon Kim, Hye Woo Lee, Minsang Song, Hyeongjun Jang, Junyoung Youn (일부 저자 KT Corporation 소속)
- **출처**: [arXiv:2609.11065 — MOSAIC: Query-Aware Exploration Policy Adaptation for GraphRAG](https://arxiv.org/abs/2609.11065) (2026-09-10, snippet-verified: arXiv abs + arXiv html + awesomepapers.io + pith.science 4개 이상 독립 출처)

### SearchAtlas — 에이전틱 검색 전략 분석을 위한 증거 쿼리 그래프 프레임워크 (arXiv:2609.10901, EMNLP 2026 Findings)

> **SearchAtlas: Analyzing Agentic Search Strategies via Evidential Query Graphs** (arXiv:2609.10901, 2026-09-09, Duke University · University of Pennsylvania, EMNLP 2026 Findings)

LLM 검색 에이전트는 최종 답변 정확도로만 평가되는 경우가 많아, 검색 전략 자체(어떻게 증거를 수집하고 전파하는지)가 블랙박스로 남는다. SearchAtlas는 검색 궤적(search trajectory)을 **증거 쿼리 그래프(Evidential Query Graph)**로 구조화해 에이전틱 검색의 과정을 투명하게 분석하는 프레임워크.

**핵심 기여 — SearchAtlas:**
- **증거 전파 그래프 구축**: 검색 궤적의 각 단계(쿼리 → 검색 → 추론 → 최종 답변)를 노드로, 증거가 어떻게 전파되는지를 엣지로 모델링. 자동 파싱 파이프라인이 평균 엣지 F1 **86.0%**를 달성(인간 주석 대비).
- **5개 검색 에이전트 × 3개 벤치마크 비교**: 검색 규모(scale)와 증거 집계 방식에서 에이전트 간 체계적 차이를 발견.
- **세 가지 실패 패턴 노출**: (1) 단편적 답변 지원(fragmented answer support), (2) 쿼리 제약 조건이 최종 답변에 도달하지 못하는 경우, (3) 검색 없이 파라메트릭 지식이 응답에 진입하는 경우.

**의의**: 에이전틱 RAG 시스템의 "검색 과정" 자체를 그래프 구조로 시각화·분석하는 프레임워크를 제공함으로써, 블랙박스 평가를 넘어 검색 전략의 구체적 병목과 실패 모드를 진단할 수 있게 한다. EMNLP 2026 Findings 채택. RAG 파이프라인 디버깅·개선을 위한 새로운 분석 도구로서 실무 적용 가능성이 높다.

- **저자**: Jiacheng Sang, Mengyuan Li, Sanxing Chen, Yukun Huang (Duke University), Yu Feng (University of Pennsylvania), Bhuwan Dhingra (Duke University)
- **출처**: [arXiv:2609.10901 — SearchAtlas: Analyzing Agentic Search Strategies via Evidential Query Graphs](https://arxiv.org/abs/2609.10901) (2026-09-09, snippet-verified: arXiv abs + arXiv html + awesomepapers.io + pith.science 4개 이상 독립 출처)

### SCORE — 희소 증거 탐색을 위한 에이전틱 비주얼 RAG (arXiv:2609.15800, 2026-09-14)

> **Navigating Sparse Evidence: Agentic Visual RAG via Explicit Context Selection and Consolidation** (arXiv:2609.15800, 2026-09-14, Soochow University · Baidu Inc.)

시각적으로 풍부한 문서(PDF 슬라이드·인포그래픽·보고서)에서 멀티턴 에이전틱 탐색이 필요한 비주얼 QA 시나리오를 타깃으로, 기존 비주얼 RAG의 두 가지 구조적 결함을 해결하는 프레임워크.

**핵심 문제의식**: 멀티이미지 비주얼 RAG에서 증거는 흔히 희소하게 분산되어 있고(sparse evidence), 관련 이미지를 찾더라도 구체적인 시각 영역(bounding box)을 정밀하게 추출하지 못해 VLM이 길을 잃는다. 기존 멀티이미지 RAG는 "검색한 이미지 전체를 컨텍스트에 전달"하는 방식이라 노이즈가 크고 처리 비용이 높다.

**SCORE 프레임워크의 3단 구조**:
1. **텍스트 원장(Textual Ledger)**: 탐색 중 쿼리와 관련된 관측(observation)을 텍스트로 기록하는 메모리 레이어. 멀티턴 탐색에서 이전 단계의 맥락을 축적·보존.
2. **조대 이미지 검색 + 세밀 바운딩박스 줌인**: 먼저 쿼리와 관련된 이미지를 coarse하게 검색한 뒤, fine-grained bounding-box zoom-in으로 필요한 시각 영역만 정밀 추출. 불필요한 이미지 영역이 컨텍스트를 오염시키는 문제를 해결.
3. **멀티턴 RL 훈련**: VLM을 멀티턴 에이전틱 탐색 환경에서 강화학습으로 훈련. 탐색 전략 자체를 모델이 학습.

**의의**: 기존 비주얼 RAG 연구의 대부분이 텍스트 RAG 패러다임을 이미지에 단순 적용한 반면, SCORE는 에이전틱 탐색·텍스트 원장 메모리·바운딩박스 기반 정밀 검색을 통합한 비주얼 RAG 전용 설계. 시각 정보가 핵심인 기업 문서(재무 슬라이드·기술 인포그래픽·의료 영상 보고서) QA 파이프라인에서 멀티턴 에이전틱 탐색의 실현 가능성을 실증.

- **저자**: Yucheng Shen, Lingyong Yan, Jiulong Wu, Shuaiqiang Wang, Jianmin Wu, Dawei Yin, Min Cao
- **기관**: Soochow University · Baidu Inc.
- **출처**: [arXiv:2609.15800 — Navigating Sparse Evidence: Agentic Visual RAG via Explicit Context Selection and Consolidation](https://arxiv.org/abs/2609.15800) (2026-09-14, snippet-verified)

### FootprintRAG — RAG 증거 컨텍스트를 검사·수정 가능한 분석 객체로 노출하는 비주얼 애널리틱스 시스템 (arXiv:2609.19601, 2026-09-17)

> **FootprintRAG: Visual Analytics for Evidence Context Refinement in RAG-based Scientific Literature Exploration** (arXiv:2609.19601, 2026-09-17, Chinese Academy of Sciences · University of Technology Sydney 등)

RAG 기반 과학 문헌 탐색에서 검색·리랭킹·평가·필터링 단계가 블랙박스로 남아 사용자가 증거 컨텍스트 구성 과정을 파악할 수 없는 문제를 해결하는 **LLM 에이전트 기반 비주얼 애널리틱스 시스템**. 핵심 아이디어는 RAG 증거 컨텍스트를 생성 전에 **명시적(explicit)·검사 가능(inspectable)·수정 가능(revisable)한 분석 객체**로 취급하는 것.

**FootprintRAG의 3단 인터페이스 구조:**
- **RAG-Iteration Matrix View**: 멀티라운드 검색 전략을 매트릭스 형태로 비교 — 라운드별 검색 방향·쿼리 변형·반환 증거 단위를 한눈에 시각화.
- **Evidence Space Revision View**: 증거 상태 수정 지원. 재랭크된 증거 단위(reranked units), 로컬 후보 풀 단위, ERS(Evidence Relevance Score) 기반 보충 후보를 함께 제시해 사용자가 잠재적으로 제외된 증거를 복구.
- **Context Summarization View**: 확정된 증거 컨텍스트에서 증거 기반(evidence-grounded) 요약을 생성하고 원본 증거 단위로 역추적(trace-back) 가능.

**의의**: 기존 RAG 시스템에서 사용자는 "블랙박스 검색 → 요약 수신" 흐름에서 검색 과정을 통제할 수 없었다. FootprintRAG는 에이전트 제안 + 사용자 상호작용의 결합으로 과학적 문헌 탐색(재현 확인, 연구 공백 식별 등)에서 **인간-AI 공동 증거 큐레이션(collaborative evidence curation)** 패러다임을 제시. cs.GR·cs.HC·cs.IR 교차 도메인 연구.

- **저자**: Xingyu Liu, Yu Dong, Qizhen Yu, Shiyu Cheng, Zhe Wang, Guan Li, Guihua Shan, Dong Tian, Christy Jie Liang, Quang Vinh Nguyen
- **기관**: Computer Network Information Center, Chinese Academy of Sciences · University of Chinese Academy of Sciences · Hangzhou Institute for Advanced Study, UCAS · University of Technology Sydney · Western Sydney University
- **출처**: [arXiv:2609.19601 — FootprintRAG: Visual Analytics for Evidence Context Refinement in RAG-based Scientific Literature Exploration](https://arxiv.org/abs/2609.19601) (2026-09-17, snippet-verified: arXiv abs + arXiv html + arxiv daily tracker 3개 독립 출처)

### 과학 코드 이해를 위한 완전 로컬 RAG 에이전트 — 오프라인 집약·온라인 경량 아키텍처 분리 (arXiv:2609.12190, 2026-09-10)

> **Retrieval-Augmented Generation for Scientific Code Understanding** (arXiv:2609.12190, 2026-09-10)

연구 환경에서의 C++ 과학 코드베이스(IPPL)를 대상으로, **완전 로컬 소형 오픈소스 모델**만으로 유용한 코딩 에이전트를 구축할 수 있는지 탐구한 실용 연구. 핵심 전략은 비용·프라이버시 문제가 있는 LLM API 의존을 피하면서 추론 시점(온라인) 부담을 최소화하는 것.

**아키텍처 핵심: 오프라인 집약 / 온라인 경량 분리**
- **오프라인 집약 단계(비용 집중)**: AST 파싱 + 구조적 그래프 구축 + LLM 기반 엔티티 설명 생성 + 임베딩 인덱싱. 코드베이스가 안정적일 때 사전 처리.
- **온라인 경량 단계(저비용)**: 질문 임베딩 → 인덱스 검색 → 소형 모델로 답변 생성. 추론 시점 LLM 호출 최소화.
- 이 분리 덕분에 동일 코드베이스에 반복 질의하는 시나리오에서 비용·프라이버시 모두 개선.

**평가**:
- 100개 질문 × 11개 카테고리 벤치마크 (IPPL C++ 코드베이스 기반)
- 독립 프론티어 모델이 정답 채점(judge 방식)
- 도메인 특화 소형 모델도 RAG 인프라가 충분할 때 실용 수준 달성 가능성 실증

**의의**: "비용·데이터 프라이버시 제약 환경에서 소형 로컬 모델 + 오프라인 RAG 파이프라인"이 과학 컴퓨팅 코드 이해에 실용적임을 실증. 클라우드 API 없이 온프레미스로 운영해야 하는 과학·연구 기관의 코드 지식 관리 RAG 에이전트 레퍼런스.

- **저자**: Aaron Nobile, Andreas Adelmann, Mohsen Sadr
- **제출일**: 2026-09-10
- **출처**: [arXiv:2609.12190 — Retrieval-Augmented Generation for Scientific Code Understanding](https://arxiv.org/abs/2609.12190) (2026-09-10, snippet-verified: arXiv abs + arXiv html + awesomepapers.io/federated-learning/papers/2609.12190 3개 이상 독립 출처)

### 정적 vs 에이전틱 RAG 제어 비교 — 대만 역사 문서 QA에서 질문 레벨 선택기로 오라클 헤드룸 60.34% 회수 (arXiv:2609.23056, 2026-09-19)

> **Bridging Static and Agentic RAG for Taiwanese Historical Question Answering** (arXiv:2609.23056, 2026-09-19)

"에이전틱 RAG가 정적 RAG보다 일관되게 더 나은가?"라는 질문에 대해, **동일한 생성기와 하이브리드 검색 백엔드를 공유**하면서 정적(Static) 파이프라인과 에이전틱(Agentic) 파이프라인만을 교체 비교한 제어 실험을 보고한다. 대만 역사 문헌 자료 기반 역사적 사실 QA 도메인 적용.

**핵심 발견:**
- 전체 집계 성능은 두 파이프라인이 유사하지만, **70.83%의 질문에서 두 방법이 서로 다른 답을 냄** (일치율 29.17%에 불과).
- 강점과 약점이 서로 다른 질문 집합에서 나타나 **평균 집계 점수가 실제 차이를 숨기는 효과** 발생.
- 오라클(질문별 최선 응답 선택)은 어느 단일 파이프라인보다 합성 점수 **0.2417 향상** — 질문 레벨 선택에 상당한 잠재력 존재.

**실용 기여 — 사후 선택기(Post-hoc Selector):**
- 두 파이프라인의 응답과 인용 증거를 비교하는 경량 **사후 선택기** 도입.
- 단일 파이프라인 대비 유의미하게 높은 성능 달성.
- 오라클 헤드룸의 **60.34% 회수** — 에이전틱 전환 없이 기존 두 파이프라인을 앙상블로 활용하는 저비용 개선 경로 제시.

**의의**: "에이전틱 RAG vs 정적 RAG"를 단순 집계 점수로 비교하면 두 방법의 실질적 차이를 놓친다. 질문 레벨에서 파이프라인을 전환하는 사후 선택 전략이 비용 대비 효율적인 성능 향상 경로임을 실증. 역사 문서·법령·고문서 등 도메인 특화 RAG에서 에이전틱/정적 파이프라인 혼합 운영의 이론적 근거를 제공.

- **저자**: Kai-Hsin Chen, Wei-Yu Chen, Xuanjun Chen, Jyh-Shing Roger Jang
- **제출일**: 2026-09-19
- **출처**: [arXiv:2609.23056 — Bridging Static and Agentic RAG for Taiwanese Historical Question Answering](https://arxiv.org/abs/2609.23056) (2026-09-19, snippet-verified: arXiv abs + arXiv html + DailyArXiv #417 3개 이상 독립 출처)

### Skill Following — 검색 기반 LLM 에이전트의 실제 스킬 활용 평가 지표 RAE 제안 (arXiv:2609.00549, EMNLP 2026 Findings, 숭실대) [한국 사례]

> **Skill Following: Evaluating Actual Skill Use in Retrieval-Enabled LLM Agents** (arXiv:2609.00549, EMNLP 2026 Findings)

숭실대학교 NLP 연구실 조성현·박찬준이 제1저자로 참여해 EMNLP 2026 Findings에 채택된 논문. 검색 기반 LLM 에이전트(Retrieval-Enabled LLM Agent)가 외부 스킬(도구·API·플러그인)을 **실제로 활용하는지** 측정하는 새로운 평가 지표 **Skill Following(SF)** 및 **Retrieval-Invoked Actual-Use Effect(RAE)**를 제안한다.

**핵심 문제 — 평가 역설(Evaluation Paradox):**
기존 집계 지표로는 "에이전트가 스킬을 검색했을 때 그 스킬이 실제로 도움이 됐는지"를 알 수 없다. 에이전트가 스킬을 성공적으로 검색해 사용했지만 오히려 성능이 떨어지는 역설적 상황이 집계 점수에 묻혀버린다.

**RAE (Retrieval-Invoked Actual-Use Effect) 측정 방법:**
- 에이전트가 스킬을 실제로 검색한 태스크만 선별.
- 동일 태스크에서 **스킬 활성화 실행 vs. 스킬 비활성화 실행**의 결과 차이를 직접 비교.
- 집계 리트리벌 리프트가 아닌, 검색 발생 태스크 단위의 인과 효과를 정량화.

**17개 LLM 평가 결과 (코딩·수학 도메인):**
- MBPP+ 등 다중 벤치마크에서 **집계 점수로는 리트리벌이 도움되는 것처럼 보이는 모델들이 RAE는 음수**인 경우 다수 확인.
- 즉, 에이전트가 스킬을 검색해 활용한 바로 그 태스크에서 오히려 성능이 하락하는 역설이 광범위하게 존재.
- **리트리벌 리프트 ≠ 실제 스킬 활용 효과**를 실증.

**의의**: 에이전틱 RAG 평가에서 단순 집계 점수로 "RAG가 도움됐다"고 판단하는 관행에 근본적 문제를 제기. SF/RAE 지표는 RAG 에이전트의 스킬 활용 효과를 인과적으로 분리해 측정함으로써, 실제 도움이 되는 스킬 검색인지 평가할 수 있는 체계를 제공. 한국 학부생 연구의 국제 주요 학술대회 채택 사례.

- **저자**: 조성현(Seonghyeon Cho), 박찬준(Chanjun Park) (숭실대학교 소프트웨어학부 NLP 연구실)
- **제출일**: 2026-09-01
- **출처**: [arXiv:2609.00549 — Skill Following: Evaluating Actual Skill Use in Retrieval-Enabled LLM Agents](https://arxiv.org/abs/2609.00549) (2026-09-01, EMNLP 2026 Findings, snippet-verified: arXiv abs + arXiv html + arXiv pdf + sites.google.com/view/ssu-nlp + parkchanjun.github.io + veritas-a.com/626088 + asiatoday.co.kr + m.news.nate.com 8개 이상 독립 출처)

### LabourCrew — 노동법 법정 추론을 위한 증거 게이팅 멀티에이전트 RAG 프레임워크 (arXiv:2609.27814, 2026-09)

> **LabourCrew: A Multi-Agent RAG Framework for Trustworthy Adversarial Deliberation and Statutory Reasoning over Labour Law** (arXiv:2609.27814, 2026-09)

노동법 법정 추론에서 **모든 주장이 검색된 증거에 추적 가능해야 한다**는 요구 — 미검색 텍스트 인용 불가 — 를 시스템 레벨에서 강제하는 증거 게이팅 멀티에이전트 RAG 프레임워크. 방글라데시 노동법(Bangladesh Labour Act 2006) 위에서 평가.

**3대 핵심 그라운딩 메커니즘:**
1. **StatuteGraph**: 법령 전체(챕터·섹션·단서·상호참조)를 구조 보존 파서로 그래프 인덱싱. Issue Spotter → Retrieval Planner → Link Hopper → Statute Retriever 4단 검색 체인으로 관련 조문 추출.
2. **Evidence Exchange Protocol**: Worker Counsel(노동자 입장)과 Employer Counsel(사용자 입장)의 두 에이전트가 Legal Interpreter(심판) 앞에서 **증거 레저(evidence ledger)에 기록된 검색 증거만** 인용하여 논쟁. 미검색 텍스트 인용 물리적 불가 설계.
3. **Calibrated Trust Gate**: 단순 수용/거부 이분법 대신 신뢰 점수(trust score)로 에이전트 출력의 불확실성을 정량화.

**평가 — LabourActQA 벤치마크:**
- 방글라데시 노동법 2006 기반 500개 QA 항목, 7개 추론 범주, 3단계 난이도.

**의의**: 단일 패스 RAG가 증거 불충분 여부를 감지하지 못하고, 기존 멀티에이전트 법률 토론 시스템이 그라운딩을 "프롬프팅 관습"으로만 처리하는 두 한계를 동시에 해결. **"법적 주장은 검색된 증거 없이 존재할 수 없다"는 아키텍처 불변식을 구현**한 RAG 설계 원칙으로, 규제 준수·노동권 보호 등 검증 책임이 높은 법률 도메인 멀티에이전트 RAG에 직접 적용 가능.

- **저자**: Fatema Tuj Johora Faria, Mukaffi Bin Moin, Jubayer Al Mahmud
- **제출일**: 2026-09 (arXiv)
- **출처**: [arXiv:2609.27814 — LabourCrew: A Multi-Agent RAG Framework for Trustworthy Adversarial Deliberation and Statutory Reasoning over Labour Law](https://arxiv.org/abs/2609.27814) (2026-09, snippet-verified: arXiv abs + arXiv html v1 2개 이상 독립 출처)

### TAEC — 멀티스텝 시각적 RAG를 위한 경로 인식 증거 조정 학습 불필요 프레임워크 (arXiv:2609.37349, 2026-09-29)

> **TAEC: Trajectory-Aware Evidence Coordination for Multi-Step Visual RAG** (arXiv:2609.37349, 2026-09-29)

- **목적**: 시각적 멀티스텝 RAG에서 관련 증거를 검색해도 추론 경로 전반에 걸쳐 효과적으로 활용되지 못하는 **경로 레벨 증거 활용 저하(trajectory-level evidence utilization degradation)** 문제 해결. 추론이 진행될수록 해결된 요구사항에 묶인 관측이 컨텍스트에 계속 잔류하고, 중복 소스가 필요한 증거를 위한 컨텍스트 공간을 점유하며, 시각 소스가 부족한 세부 수준으로 재방문되는 세 가지 세부 실패를 동시에 처리.
- **데이터 소스**: ViDoSeek(영상 문서 질의응답), SlideVQA(슬라이드 멀티홉 QA), MMLongBench-Doc(장문 멀티모달 문서 이해) 세 벤치마크.
- **스택**: 학습 불필요(training-free) 프레임워크. 기존 시각적 RAG 파이프라인 위에 경로 상태(trajectory state) 추적 레이어를 추가하는 방식.
- **아키텍처 특이점 — 3대 컴포넌트**:
  1. **Evidence Admission(증거 승인)**: 새로 검색된 증거를 미해결 답변 요구사항 대비 증분 기여도로 선택적 수용. 중복 소스의 컨텍스트 점유 차단.
  2. **Adaptive Memory Exposure(적응형 메모리 노출)**: 해결된 요구사항에 연결된 누적 메모리가 컨텍스트에 노출되는 시간을 동적으로 조정. 불필요한 과거 관측 정리.
  3. **Visual Detail Allocation(시각 세부 배분)**: 미해결 요구 수준에 따라 시각 소스의 처리 세부 예산을 분배. 필요한 부분에 시각 처리 집중.
- **결과·교훈**: ViDoSeek·SlideVQA·MMLongBench-Doc 세 벤치마크에서 학습 불필요 시각적 RAG 기준선 대비 전체 평균 최고 정확도 달성(저자 주장). **학습 없이 기존 파이프라인에 경로 상태 추적만 추가해 멀티스텝 시각 에이전트의 증거 활용 효율을 개선하는 실용적 접근법**. PDF·슬라이드·영상 문서 에이전트에서 시각 검색 품질 향상이 필요한 엔터프라이즈 워크로드에 직접 적용 가능.
- **출처**: [arXiv:2609.37349 — TAEC: Trajectory-Aware Evidence Coordination for Multi-Step Visual RAG](https://arxiv.org/abs/2609.37349) (2026-09-29, snippet-verified: arXiv abs + arXiv html + jyyang621/DailyArXiv #423 + tangwen-qian/DailyArXiv #617 + Ep11phany/DailyArXiv #380 5개 이상 독립 출처)

### APDMem — 에이전트 제어 점진적 공개 기반 쿼리 적응형 장기 메모리 (arXiv:2610.02472, EMNLP 2026 Industry Track, 2026-10-01)

> **APDMem: Agent-Controlled Progressive Disclosure for Query-Adaptive Long-Term Memory** (arXiv:2610.02472, 2026-10-01)

- **목적**: 대화 에이전트의 장기 메모리 검색에서 발생하는 비용–충실도 트레이드오프 문제 해결. 단순 쿼리는 고수준 요약만으로 충분하지만 복잡한 멀티홉·시간 추론·정밀 증거 쿼리는 원문 수준의 세부 정보까지 접근해야 한다. 기존 단일 레벨 메모리 스토어는 이 양극 요구를 동시에 만족하지 못함.
- **데이터 소스·벤치마크**: LongMemEval — 장기 기억 추론을 위한 대화 에이전트 평가 벤치마크.
- **스택**: 4계층 계층적 메모리 아키텍처 + 에이전트 제어 점진적 공개 컨트롤러. 기존 RAG 파이프라인과 독립적으로 메모리 레이어로 통합 가능.
- **아키텍처 특이점 — 4계층 메모리 구조**:
  1. **주제 요약(Thematic Summaries)**: 대화 전체의 고수준 주제 응축.
  2. **개인화 핵심 사실(Personalized Key Facts)**: 사용자 특화 중요 정보 추출 레이어.
  3. **턴 레벨 증거 노트(Turn-Level Evidence Notes)**: 대화 턴별 증거 단편 요약.
  4. **원문 메시지(Raw Messages)**: 원본 대화 문장 — 정밀 증거 요구 시 최후 접근 레이어.
  - **에이전트 컨트롤러**: 먼저 최상위 요약만 읽고, 단순 쿼리는 즉시 종료. 복잡한 쿼리는 필요한 레이어까지만 점진적으로 하강(progressive disclosure)해 불필요한 전수 탐색 차단.
- **결과·교훈**: LongMemEval에서 전체 대화의 **8%만 접근**해 강력한 장기 메모리 추론 성능 달성(저자 보고). 단순 쿼리부터 복잡한 멀티홉·시간 추론까지 적응적 비용–충실도 트레이드오프를 명시적으로 제어하는 메모리 아키텍처. **EMNLP 2026 Industry Track** 채택 — 산업 현장 장기 대화 에이전트(CS봇·코파일럿·개인 비서)의 메모리 레이어 설계 기준점.
- **저자**: Chin-Lun Fu, Anagha Kulkarni, Hong Ni, Behrouz Madahian
- **출처**: [arXiv:2610.02472 — APDMem: Agent-Controlled Progressive Disclosure for Query-Adaptive Long-Term Memory](https://arxiv.org/abs/2610.02472) (2026-10-01, EMNLP 2026 Industry Track, snippet-verified: arXiv abs/2610.02472 + arXiv html/2610.02472 + Bhanubathini2002/arxiv-radar #43 + loveunk/deep-learning-llm-agent-notes #121 4개 이상 독립 출처)

### Agentic AutoRAG — 추론 기반 에이전트 자동 RAG 파이프라인 최적화 (arXiv:2610.08452, REALM@EMNLP 2026 + ML for Systems@NeurIPS 2026, 2026-10-06)

> **Agentic AutoRAG: RAG Pipeline Optimization through Reasoning-Driven Agents** (arXiv:2610.08452, 2026-10-06)

- **목적**: RAG 파이프라인 설정(청킹·임베딩 모델·리랭킹·생성까지 상호 의존하는 선택지)의 자동 최적화. 사람이 수행하던 반복 실험을 추론 기반 에이전트가 대신.
- **데이터 소스·벤치마크**: HotpotQA, MuSiQue, MultiHop-RAG, 의료 도메인 생성 코퍼스.
- **스택**: Diagnoser 에이전트 + Proposer 에이전트 + 고정 QA 평가 시험셋 기반 반복 최적화 루프. 오픈소스(GitHub Agentic-Systems-Lab). REALM@EMNLP 2026 + ML for Systems@NeurIPS 2026 워크샵 채택.
- **아키텍처 특이점 — Diagnoser–Proposer 루프**:
  1. **후보 구성 실험**: 매 시도마다 한 가지 RAG 파이프라인 구성을 고정 QA 시험셋에서 실행.
  2. **Diagnoser**: 각 질문별 실패 증거(오답·검색 누락·컨텍스트 문제)를 해석해 현재 구성의 약점을 진단.
  3. **Proposer**: 진단 결과 + 점수 이력 + 과거 구성을 참조해 다음 시도할 구성 선택.
  4. **파레토 프론티어**: 정확도와 쿼리당 비용 두 축을 동시에 최적화해 비지배(non-dominated) 구성 집합으로 결과 출력.
- **결과·교훈**: 의료 코퍼스 실험에서 정확도 77%@$0.000741/쿼리의 파레토 포인트 달성(해당 실험 한정). 랜덤 서치 기준선 대비 효율적인 파이프라인 탐색 확인. **RAG 파이프라인 튜닝을 에이전트가 자동으로 진단·제안하는 MLOps 패러다임 참조 구현.** 파이프라인 구성 실험 비용과 시간을 줄이는 AutoML 방향 사례.
- **저자**: Lasse B. Strand, Robert Jakob, Kevin O'Sullivan, Markus Kreft
- **출처**: [arXiv:2610.08452 — Agentic AutoRAG: RAG Pipeline Optimization through Reasoning-Driven Agents](https://arxiv.org/abs/2610.08452) (2026-10-06, REALM@EMNLP 2026 + ML for Systems@NeurIPS 2026, snippet-verified: arXiv abs/2610.08452 web search snippet + arXiv html/2610.08452v1 + JyiHUO/arxiv_daily_recommendation_system + jyyang621/DailyArXiv #428 + loveunk/deep-learning-llm-agent-notes #123 + Ep11phany/DailyArXiv #385 6개 이상 독립 출처)

### Agentic RAG 평가 예산 배분 — 질문·궤적·읽기 횟수 간 최적 배분 연구 (arXiv:2610.05034, cs.IR, 2026-10-04)

> **Agentic RAG Evaluation: Budget Allocation Across Questions, Trajectories, and Reads** (arXiv:2610.05034, 2026-10-04)

- **목적**: Agentic RAG 시스템을 평가할 때 고정된 컴퓨팅 예산을 **"더 많은 질문 vs 더 많은 궤적(trajectory) vs 더 많은 읽기 횟수(read)"** 중 어디에 할당해야 정밀도가 가장 높아지는지 실증 연구. 평가 설계 단계에서 자원을 어떻게 배분할지 근거를 제공.
- **데이터 소스·벤치마크**: HotpotQA, MuSiQue — 멀티홉 QA 표준 벤치마크.
- **스택**: 검색-피드백 비교 실험 프레임워크. 배분 정밀도·읽기 효율성·비용 한계를 정량화하는 메트릭 구성.
- **아키텍처 특이점 — 주요 발견**:
  1. **질문 수 우선**: 약 3,400만 모델 토큰 예산 조건에서 더 많은 질문 추가가 더 많은 읽기(+5회) 대비 표준오차를 33%, 더 많은 궤적(+3회) 대비 12.6% 더 효과적으로 감소.
  2. **온도 0 권장**: 생성 온도를 0으로 설정하면 답변 불일치율이 14.3%→3.4%로 감소하면서 비교 정밀도는 유지됨. 결정론적 설정이 평가 신뢰도에 직접 기여.
  3. **비용 우위 조건**: 검색 가격 $0~$1/1,000 요청 범위에서 "더 많은 질문" 전략이 "더 많은 궤적" 전략 대비 비용 효율 우위. 질문 수 vs 읽기 횟수의 순위는 추가 연구 필요(unresolved).
  4. **예측 정확도**: 아카이브 예측 모델이 실제 배분을 약 4% 오차 내에서 예측 — 심층 서브셋 예측은 2-궤적 감사 대비 명확한 우위 없음.
- **결과·교훈 (저자 보고)**: 온도 0 + 질문 수 확대 우선 전략이 Agentic RAG 평가 설계의 기본 원칙으로 제시됨. **"더 많이 돌린다"가 곧 "더 정확한 평가"가 아님을 실증 — 예산 배분 방식이 평가 결과 신뢰도를 결정.** RAG 파이프라인 A/B 테스트·오프라인 평가 설계에 직접 적용 가능.
- **저자**: Jingjie Ning, Xueqi Li, Yibo Kong
- **출처**: [arXiv:2610.05034 — Agentic RAG Evaluation: Budget Allocation Across Questions, Trajectories, and Reads](https://arxiv.org/abs/2610.05034) (2026-10-04, cs.IR, snippet-verified: arXiv abs/2610.05034 + arXiv html/2610.05034 + jyyang621/DailyArXiv #429 + jyyang621/DailyArXiv #430 + Ep11phany/DailyArXiv #387 5개 이상 독립 출처)

---

### iRAG — 인간 감독 의사결정 지원을 위한 점진적 RAG 시스템 (arXiv:2610.12666, cs.HC+cs.AI, 2026-10-08)

> **Incremental Retrieval-Augmented Generation for Human-in-the-Loop Decision Support** (arXiv:2610.12666, 2026-10-08)

- **목적**: 지식 베이스(KB)가 비어 있는 상태에서 시작해 인간의 의사결정이 누적되면서 점진적으로 KB를 구축하는 RAG 기반 의사결정 지원 시스템. 전통적 RAG는 사전에 구축된 KB를 전제하지만, iRAG는 인간의 판단 자체가 미래 RAG의 검색 선례(precedent)가 된다.
- **데이터 소스·벤치마크**: 합성 의사결정 환경에서의 통제 실험. 드리프트(drift) 비율(10%, 40%)에 따른 성능 변화 측정.
- **스택**: RAG + 하이브리드 의사결정 프레임워크. 점진적 KB 구축, 검색 기반 유사 선례 조회, 인간 감독 체크포인트 포함. 범주: cs.HC(HCI) + cs.AI.
- **아키텍처 특이점 — 3단계 자율성 이행**:
  1. **수동 관찰 단계**: 인간이 모든 결정을 내리며 시스템이 선례를 수집.
  2. **증거 기반 이의 제기 단계**: 시스템이 검색된 선례로 인간의 판단에 근거 있는 반론을 제기.
  3. **자율 처리 + 기권 단계**: 시스템이 자체적으로 결정하되, 불확실한 경우 기권(abstention).
- **결과·교훈 (저자 보고)**:
  - 드리프트 10% 이하: iRAG가 최종 결정 오류에서 독립 기준선과 동등.
  - 드리프트 40% 이하: iRAG가 기준선 대비 오류 감소.
  - **안정성-가소성 트레이드오프(Stability-Plasticity Trade-off)**: 검색 감쇠(retrieval decay)는 변화된 지식 환경에서 유리하지만 안정적 지식 환경에서는 오류를 증가시킴. KB 갱신 정책 설계 시 핵심 고려 사항.
  - 미평가 한계: 실제 사용자 대상 사용성 평가는 수행되지 않음.
- **저자**: Federico Mazzoni, Andrea Failla
- **출처**: [arXiv:2610.12666 — Incremental Retrieval-Augmented Generation for Human-in-the-Loop Decision Support](https://arxiv.org/abs/2610.12666) (2026-10-08, cs.HC+cs.AI, snippet-verified: arXiv abs/2610.12666 + arXiv html/2610.12666v1 2개 독립 출처)

---

### Frustratingly Easy Agentic RAG — Airbnb 고객지원 실전 배포 사례 (arXiv:2610.14428, EMNLP 2026 Industry Track, 2026-10-10)

> **Frustratingly Easy Agentic RAG via Portable Skills: A Case Study in Customer Support** (arXiv:2610.14428, EMNLP 2026 Industry Track)

- **회사·팀**: Airbnb (Istok Bako, Bonan Min, Tiffany Shao, Claire Cheng, Yashar Mehdad)
- **목적**: 복잡한 파이프라인 없이 잘 정제된 코퍼스와 단순 도구 조합만으로 고객지원 에이전트에서 충분한 품질을 달성할 수 있는가를 실증. EMNLP 2026 Industry Track 채택.
- **데이터 소스**: 약 2,700페이지 분량의 Markdown 형식 운영 위키(Operational Wiki). LLM이 생성한 "Wikipedia식" 탐색 레이어(Navigation Layer)로 보강.
- **스택**: **Portable Skill** 단위 설계 — ① 자연어 지시문, ② 경량 도구(BM25+Dense 하이브리드 검색 API + 형식 검증 스크립트), ③ LLM 생성 탐색 색인. 학습·파인튜닝·리랭커 없음. Claude Code 등 여러 에이전트 하니스에서 이식 가능(portable).
- **아키텍처 특이점**:
  1. **Portable Skill 추상화**: RAG 파이프라인을 하나의 이식 가능한 "스킬" 단위로 캡슐화. 에이전트 하니스가 바뀌어도 스킬 자체는 재사용 가능.
  2. **탐색 레이어**: LLM이 코퍼스 전체에 대해 오프라인으로 Wikipedia식 목차·색인을 생성해 에이전트 탐색 효율 향상.
  3. **무훈련(Training-Free)**: 검색·추론 전 과정에서 파인튜닝 없음. 잘 정제된 코퍼스에서만 성립하는 조건.
- **결과·교훈 (저자 보고)**: 절차적 동등성(procedural equivalence) 99.2%, 근거 충분성(evidence sufficiency) 83.3% 달성. 단, **지연시간 약 90초 vs. 프로덕션 시스템 8~9초** — 성숙하고 잘 정제된 코퍼스와 지연 허용 워크플로우에서만 적용 가능. 모든 케이스는 사람 검토를 전제. **"단순 설계가 복잡한 파이프라인을 이긴다"는 조건과 한계를 동시에 실증한 드문 사례.**
- **저자**: Istok Bako, Bonan Min, Tiffany Shao, Claire Cheng, Yashar Mehdad (Airbnb)
- **출처**: [arXiv:2610.14428 — Frustratingly Easy Agentic RAG via Portable Skills: A Case Study in Customer Support](https://arxiv.org/abs/2610.14428) (2026-10-10, EMNLP 2026 Industry Track, snippet-verified: arXiv abs/2610.14428 + arXiv html/2610.14428 2개 독립 출처)

### ExpRAG — 경험 검색으로 에이전트를 학습시키는 RAG (arXiv:2603.18272, EMNLP 2026) [한국 사례 — Naver Labs Europe]

> **Retrieval-Augmented LLM Agents: Learning to Learn from Experience** (arXiv:2603.18272, 2026-03-18 preprint; EMNLP 2026 Budapest, Oct 24-29 채택 발표: 2026-10-15)

- **회사/팀**: **NAVER LABS Europe** (Naver Corporation 자회사, 프랑스 그르노블) — Thomas Palmeira Ferraz, Romain Deffayet, Vassilina Nikoulina, Hervé Déjean, Stéphane Clinchant
- **목적**: LLM 에이전트가 반복적인 태스크에서 과거 에이전트 실행 경험(agent rollouts)을 검색·활용해 새 태스크에서 바로 성능 향상. "에이전트를 위한 에이전틱 RAG" 패러다임.
- **핵심 아이디어 (ExpRAG)**:
  1. **오프라인 경험 뱅크(Experience Bank)**: 에이전트가 이전에 수행한 rollout(궤적)을 구조화된 경험 데이터베이스로 저장. 단순 로그가 아니라 **태스크-궤적 키(trajectory-keyed)** 형태로 색인.
  2. **추론 시점 경험 검색**: 새 태스크 실행 시 유사한 과거 경험을 검색해 컨텍스트로 제공 — 어떤 도구를 어떤 순서로 호출했는지, 어떤 에러를 만났고 어떻게 복구했는지를 참조.
  3. **ExpRAG-LoRA SFT 레시피**: 경험 뱅크 기반 데이터로 LoRA 파인튜닝 — 아웃오브도메인(OOD) 태스크에서 현행 SOTA 에이전트 학습법을 초과.
- **결과**: OOD 태스크에서 ExpRAG-LoRA가 SOTA 에이전트 훈련법 대비 유의미한 성능 향상. 경험 검색이 없는 베이스라인 대비 복잡한 멀티스텝 태스크에서 일관된 개선.
- **의의**: 에이전틱 RAG의 메모리를 "과거 에이전트 실행 경험의 검색 가능한 라이브러리"로 개념화한 접근. 반복적 워크플로우(고객 지원, 코드 에이전트, 연구 에이전트)가 많은 엔터프라이즈 환경에서 에이전트 성능이 운영 시간에 비례해 향상되는 **자기 개선(self-improving) 에이전트** 패턴의 구체적 구현. Naver의 EMNLP 2026 채택 24편 중 하나로, 2026-10-15 발표.
- **출처**: [arXiv:2603.18272 — Retrieval-Augmented LLM Agents: Learning to Learn from Experience](https://arxiv.org/abs/2603.18272) (2026-03-18 preprint; EMNLP 2026 Budapest 채택, snippet-verified: arXiv html/2603.18272v1 + alphaxiv.org + europe.naverlabs.com + paperswithcode.co + awesomepapers.io + Naver EMNLP 2026 발표 뉴스 5개 이상 독립 출처)

### JEV-as-a-Judge — 신뢰 기반 경량 판정·불확실 케이스 프론티어 LLM 에스컬레이션 캐스케이드 (arXiv:2609.26550, 2026-09-22)

> **JEV-as-a-Judge: Accept When Confident, Escalate When Unsure** (arXiv:2609.26550, 2026-09-22, Carnegie Mellon University)

- **목적**: LLM 출력 또는 RAG 클레임을 자동 판정할 때 발생하는 비용–정확도 트레이드오프 해결. 프론티어 LLM judge는 정확도가 높지만 호출 비용이 크고, 소형 판정 모델은 저렴하지만 정확도가 부족하다.
- **핵심 아이디어 — JEV(Judge with Evidence-based Verification)**:
  1. **비생성 결정 전용 판정 모델(non-generative decision-only judge)**: 텍스트를 생성하지 않고 레이블 확률만 반환하는 경량 판정 모델. 비생성 설계로 추론 지연·비용 대폭 절감.
  2. **신뢰도 게이팅 캐스케이드 에스컬레이션**: JEV가 높은 신뢰도로 판정 가능한 케이스는 즉시 결론; 신뢰 임계치 미달 케이스만 프론티어 LLM(GPT-6)으로 에스컬레이션. 보고된 에스컬레이션 비율 31.5%.
- **결과** (저자 보고):
  - JEV 단독 비용: GPT-6의 **0.36%** 수준.
  - 캐스케이드(JEV + 선택적 GPT-6 에스컬레이션): GPT-6 단독 대비 정확도 **+0.9pts** 향상, 비용 GPT-6의 **41% 수준** — *각 수치는 단독 구성 vs. 캐스케이드 구성의 상이한 조건이며 출처마다 수치가 다소 다를 수 있음.*
- **RAG 적용**: RAG 클레임 검증(검색 증거가 생성 답변을 실제로 지지하는지 자동 판정)이 주요 사용 사례로 명시됨.
- **의의**: 에이전틱 RAG 품질 게이팅 파이프라인에서 **신뢰 기반 판정 캐스케이드** 설계를 구체화. 매 생성 출력을 대형 LLM으로 검증하는 방식 대신, 높은 확신 케이스는 경량 비생성 모델로 처리하고 불확실 케이스만 선별 에스컬레이션하는 패턴은 프로덕션 RAG 검증 비용을 획기적으로 줄이는 참조 설계.
- **저자**: Yubo Li, Yidi Miao, Ramayya Krishnan, Rema Padman (Carnegie Mellon University)
- **출처**: [arXiv:2609.26550 — JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550) (2026-09-22 제출, alphaxiv 2026-10-09 하이라이트, snippet-verified: alphaxiv.org/abs/2609.26550 + lilys.ai + developersdigest.tech + emergentmind.com + flowtivity.ai + opentrain.ai + Towards AI blog 7개 이상 독립 출처)

### ExecutionRAG — 서브 쿼리 추적 요건 레지스터로 멀티홉 RAG 'Search Drift' 해결 (arXiv:2610.21184, DAI 2026 Oral, 2026-10-15)

> **Beyond Retrieval Failure: Understanding Why LLMs Miss Evidence in Multi-Hop RAG** (arXiv:2610.21184, DAI 2026 Oral)

- **목적**: 멀티홉 RAG에서 검색 실패처럼 보이는 오류의 실제 원인을 규명하고, 학습 없이 수정 가능한 해결책 제시.
- **핵심 발견 — Search Drift**: 멀티홉 QA 실패의 상당 부분은 검색기가 관련 문서를 가져오지 못한 것이 아니라, LLM이 아직 답을 찾지 못한 서브쿼리를 추적하지 않고 탐색을 중단(search drift)하기 때문임. 즉, 검색이 성공해도 LLM이 근거를 놓치는 별도의 실패 모드 존재.
- **해결책 (ExecutionRAG)**: 검색기·코퍼스·생성기를 변경하지 않는 **학습 불필요(training-free) 요건 레지스터(requirement register)**. 미해결 서브쿼리와 뒷받침 근거를 명시적으로 추적하며 탐색을 유지.
- **결과** (저자 보고):
  - all-MiniLM-L6-v2: 미검색 근거로 인한 오답 382건 → 234건 (MuSiQue 1,000문항)
  - Qwen3-Embedding-0.6B: 383건 → 274건
  - 단, 미해결 증거 실패 감소 시 조기 해결(premature resolution)·기권(abstention)이 증가하는 부작용도 실증됨. 다음 병목: 검색된 근거의 충분성 검증.
- **아키텍처 특이점**: 검색 인프라·파인튜닝 없이 요건 추적 레지스터만 추가. 기존 RAG 파이프라인에 최소 개입으로 멀티홉 성능 개선 가능.
- **의의**: 멀티홉 RAG 실패를 "검색 품질 문제"가 아닌 "LLM의 서브쿼리 추적 실패"로 재정의. 근거가 검색돼 있는데도 LLM이 이를 활용하지 못하는 케이스를 실증하고 경량 해결책 제시. DAI 2026 구두 발표(Oral) 채택.
- **저자**: Jiaqi Wei, Wenxuan Huang, Chengdong Xu, Xiang Zhang, Wanli Ouyang
- **출처**: [arXiv:2610.21184 — Beyond Retrieval Failure: Understanding Why LLMs Miss Evidence in Multi-Hop RAG](https://arxiv.org/abs/2610.21184) (2026-10-15, DAI 2026 Oral: The Eighth International Conference on Distributed Artificial Intelligence, Nov 29–Dec 2, 2026, Hong Kong, snippet-verified: arxiv.org/abs/2610.21184 + arxiv.org/html/2610.21184 + Ep11phany/DailyArXiv #391 3개 이상 독립 출처)

### KR-2026-10-20-01 | RetailRAG / RetailBridge — 이종 데이터 소스를 넘나드는 엔터프라이즈 리테일 에이전틱 RAG (arXiv:2610.25096, KAIST DISLab, 2026-10-18) [한국 사례 — KAIST DISLab, Hwanjun Song]

> **Toward Agentic Retrieval-Augmented Generation for Enterprise Retail Workflows over Heterogeneous Data Sources** (arXiv:2610.25096, 2026-10-18, cs.AI)

- **회사/팀**: **KAIST** Graduate School of Data Science & Department of Industrial and Systems Engineering — **Data Intelligence System Lab (DISLab)** (Jeonghwan Choi, Jibin Hwang, Hayoon Park, Hyeonjae Cheon, **Hwanjun Song** 교수). 코드·데이터: github.com/DISL-Lab/RetailBridge
- **목적**: 실제 리테일 엔터프라이즈 워크플로우에서 에이전트가 이종 데이터 소스(구조화·비구조화 혼재)를 넘나들며 멀티소스·멀티홉 질의에 답해야 하는 상황을 표준화된 벤치마크로 정의하고, 이를 위한 리테일 인식 에이전틱 RAG 프레임워크를 제시.
- **RetailBridge 벤치마크**:
  - 680개 멀티소스·멀티홉 쿼리, 3단계 난이도(추론 깊이 × 소스 전환 횟수로 체계적 통제).
  - 기존 에이전틱 RAG 벤치마크는 단일 코퍼스 또는 일반 도메인 소스에 집중하는 반면, 실제 리테일 질의는 단일 저장소에 존재하지 않는 경우가 대부분이라는 문제의식에서 출발.
  - 엔티티와 중간 답변을 이종 소스 간에 연결하는 방식으로 질의 구성 → 에이전트가 관련 소스 식별, 소스 간 증거 이동, 근거 기반 응답 생성까지 모두 수행해야 함.
- **RetailRAG 프레임워크** ("최초의 리테일 인식 에이전틱 RAG"):
  1. **오토스키마 브리핑(Auto-Schema Briefing)**: 에이전트가 각 소스의 스키마를 동적으로 파악하고 계획에 반영.
  2. **소스 라우팅 플랜 체이닝(Source-Routed Plan Chaining)**: 복수 소스에 걸친 증거 수집을 명시적 계획 체인으로 오케스트레이션.
  3. **진단적 계획 수정(Diagnostic Plan Revision)**: 실행 중 오류·빈 결과 발생 시 계획을 자가 수정해 소스 전환 실패를 최소화.
- **핵심 발견**: 10개 LLM 백본 전반에 걸쳐 **멀티소스 체이닝이 지배적 병목**임을 실증 → 단순 모델 스케일업이 아닌 명시적 크로스소스 오케스트레이션이 신뢰할 수 있는 리테일 에이전트의 요건.
- **결과**: RetailRAG가 기존 에이전틱 RAG 기준선 대비 전 평가 축에서 일관되게 우수한 성능 보고 (저자 보고).
- **의의**: 리테일·유통처럼 ERP·CRM·정책 문서·상품 카탈로그가 이종으로 분산된 엔터프라이즈 환경에서 에이전틱 RAG를 설계할 때 "소스 라우팅 오케스트레이션"이 핵심 구성 요소임을 벤치마크로 실증. KAIST DISLab의 에이전틱 RAG 연구 라인(BRIDGE-Benchmark, TimelyRAG 등)의 연장선.
- **출처**: [arXiv:2610.25096 — Toward Agentic RAG for Enterprise Retail Workflows over Heterogeneous Data Sources](https://arxiv.org/abs/2610.25096) (2026-10-18, snippet-verified: arxiv.org/abs/2610.25096 + arxiv.org/html/2610.25096 + disl-lab.github.io + github.com/DISL-Lab/RetailBridge 4개 이상 독립 출처)

### GL-2026-10-26-02 | CAT-RAG — 카테고리 인식 에이전트형 검색으로 보안 코드 생성 개선 (arXiv:2610.24907, 2026-10-17)

> **"CAT-RAG: Improving Secure Code Generation with Category-Aware Agentic Retrieval"** (arXiv:2610.24907, cs.CR + cs.SE)
> Mahdieh Abazar, Lorenzo De Carli, Benjamin Tan

- **문제**: 기존 보안 코드 생성 RAG(RACG)는 CWE(Common Weakness Enumeration) 항목 단위로 취약점별 지식을 검색해 프롬프트에 추가한다. 쿼리가 복수의 관련 취약점을 포함할 때 이 방식은 프롬프트 길이를 급격히 늘리고 모델 어텐션을 분산시키는 문제를 야기한다.
- **핵심 기여 — 카테고리 인식 에이전트형 검색**: LLM을 분류 에이전트로 활용해 쿼리에 연관된 **보안 카테고리**를 선택한다. 각 카테고리는 언어별 베스트 프랙티스와 보안 코드 예시를 하나의 압축된 표현으로 묶어 제공 — CWE 항목별 검색 대비 프롬프트 효율성 대폭 향상. 기존 파이프라인에 변경 없이 독립 레이어 또는 애드온으로 추가 가능.
- **결과**: CyberSecEval 기준 개선폭 **23.57% (SOTA 12.11% 대비 약 2배 가깝게)**, 토큰 오버헤드 **–41.71%**. CodeGuard+·HumanEval 추가 평가.
- **의의**: 보안 취약점 지식의 검색 단위를 "CWE 항목"에서 "카테고리"로 추상화해 프롬프트 효율을 높이는 설계 패턴. 코드 생성 에이전트 파이프라인에서 보안 RAG를 통합할 때 참고할 실용적 아키텍처 옵션. CyberSecEval(Meta Purple Llama) 기준 SOTA 대비 약 2배 개선해 에이전트형 분류 검색의 효과를 실증.
- **출처**: [arXiv:2610.24907 — CAT-RAG](https://arxiv.org/abs/2610.24907) (2026-10-17, cs.CR + cs.SE, snippet-verified: arxiv.org/abs/2610.24907 + arxiv.org/html/2610.24907 2개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-10-30-01 | LatentRAG — 잠재 공간 추론·검색으로 에이전틱 RAG 추론 지연 90% 단축 (arXiv:2605.06285 v2, 2026-10-25)

> **"LatentRAG: Latent Reasoning and Retrieval for Efficient Agentic RAG"** (arXiv:2605.06285, cs.AI + cs.IR)
> Yijia Zheng, Marcel Worring (University of Amsterdam)
> 최초 제출: 2026-05-07 · v2 갱신: 2026-10-25

- **문제**: 에이전틱 RAG의 핵심 병목은 모델이 자연어 서브쿼리(thought/subquery)를 토큰 단위로 생성해야 추론을 진행하고 검색을 트리거할 수 있다는 점이다. 이 자연어 생성 단계가 추론 지연의 지배적 원인이다.
- **핵심 아이디어 — 잠재 공간 정렬**: LLM의 숨겨진 상태(hidden states)를 dense retrieval 모델의 잠재 공간과 정렬(align)해, 자연어 서브쿼리를 생성하는 대신 단일 forward pass 안에서 **잠재 토큰(latent tokens)**으로 thoughts·subqueries를 직접 생성한다. 이 잠재 서브쿼리를 dense retriever에 전달해 자연어 쿼리 없이 검색을 수행한다.
- **투명성 유지**: 잠재 토큰을 사람이 읽을 수 있는 텍스트로 역변환하는 병렬 디코딩(parallel latent-decoding) 단계를 두어, 추론 과정의 검사 가능성을 확보한다.
- **결과**: 7개 벤치마크 데이터셋에서 명시적 에이전틱 RAG 방식 대비 정확도 5%p 이내를 유지하면서 추론 지연 **약 90% 감소**.
- **의의**: 에이전틱 RAG의 비용·지연 문제가 "얼마나 많이 검색하느냐"보다 "서브쿼리를 어떻게 생성하느냐"에서 기인한다는 점을 잠재 공간 접근으로 정면 돌파한 연구. 자연어 생성 단계를 제거하면서도 투명성을 희생하지 않는 설계는 프로덕션 에이전틱 RAG의 latency-accuracy 트레이드오프에 새 선택지를 제시한다.
- **출처**: [arXiv:2605.06285 — LatentRAG: Latent Reasoning and Retrieval for Efficient Agentic RAG](https://arxiv.org/abs/2605.06285) (최초 제출 2026-05-07, v2 2026-10-25, snippet-verified: arxiv.org/html/2605.06285 + catalyzex.com/paper/latentrag-latent-reasoning-and-retrieval-for + meaningful96.github.io/nr/LatentRAG/ + tldr.takara.ai/p/2605.06285 + api.emergentmind.com/papers/2605.06285 5개 이상 독립 출처; 직접 URL 접근 일부 불가)

### GL-2026-10-31-01 | Hallucination-Aware Multi-Agent RAG — 내부 어텐션 보상 신호로 멀티에이전트 RAG 환각 감소 (arXiv:2610.35056, EMNLP 2026 Findings)

> **"Hallucination-Aware Multi-Agent RAG via Internal Attention Rewards"**
> arXiv:2610.35056 · Runsong Jia, Qian Chang, Mengjia Wu, Ciprian Doru Giurcăneanu, Jie Lu, Yi Zhang
> EMNLP 2026 Findings 채택

- **문제**: 기존 멀티에이전트 RAG 시스템은 전 에이전트를 EM·F1 같은 공유 태스크 보상으로만 학습시킨다. 이 보상은 답변의 표면적 일치를 측정할 뿐, 검색 증거에 대한 충실성(faithfulness)을 직접 신호로 삼지 않아 환각이 남아있다.
- **핵심 기여**: 생성기 에이전트의 어텐션 헤드 노름(attention-head norm)에서 환각 위험 신호를 계산해 태스크 보상에 추가한다. 위험 비평가(risk critic)는 TruthfulQA에서 한 번만 보정(calibration)된 후 재학습 없이 다양한 RAG 태스크로 전이된다. 생성 중 모델 내부 신호만으로 충실성을 추적하는 경량 접근이다.
- **결과**: Qwen3-8B, Llama3-8B, Llama2-13B × RAGTruth, HotpotQA, 2WikiMultiHopQA에서 강력한 멀티에이전트 기준선 대비 태스크 성능·환각률 모두 개선. Qwen3-8B 기준 MMOA-RAG 대비 +2.35 R/A, +0.95 EM, +1.29 F1 평균 향상 (저자 보고).
- **의의**: 별도의 환각 탐지 모듈 없이 모델 내부 어텐션 신호를 보상 신호로 재활용해 추가 훈련·추론 비용을 최소화한다. 멀티에이전트 RAG 강화학습 설계에 "충실성 신호"를 통합하는 실용적 패턴을 제시하며, 의료·법률처럼 환각 비용이 높은 도메인의 프로덕션 에이전틱 RAG에 적용 가능하다.
- **출처**: [arXiv:2610.35056 — Hallucination-Aware Multi-Agent RAG via Internal Attention Rewards](https://arxiv.org/abs/2610.35056) (EMNLP 2026 Findings, snippet-verified: arxiv.org/abs/2610.35056 + arxiv.org/html/2610.35056 + aclanthology.org/2026.findings-emnlp.1809/ 3개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-03-01 | EAGR — 증거 유도 적응형 그래프 검색: 전용 그래프DB 없이 VectorDB 메타데이터로 암시적 의미 그래프를 구성하고 LLM이 반복적으로 증거를 평가·탐색 (arXiv:2611.01910, CIKM 2026)

> **"EAGR: Evidence-Guided Adaptive Graph Retrieval"** (arXiv:2611.01910, cs.IR)
> Sonam Gupta, Vignesh P, Vishwajeet Kumar, Adnan Qidwai, Anand Eswaran, Jaydeep Sen, Sachindra Joshi (IBM Research)
> 제출: 2026-11-01 · CIKM 2026 채택 (35th ACM CIKM, November 7–11, 2026, Rome, Italy)

- **문제**: 멀티홉 RAG에서 그래프 기반 검색은 전용 그래프 데이터베이스를 별도로 구축·운영해야 하는 고비용 인프라 요구사항이 있다. 기존 GraphRAG 프레임워크들은 사전에 지식 그래프를 명시적으로 인덱싱해야 하며, 이 과정에서 LLM 호출 비용과 저장 오버헤드가 크다.
- **핵심 기여 — 암시적 의미 그래프 + LLM 주도 적응적 증거 탐색**:
  - **암시적 의미 그래프**: 패시지 메타데이터(태그, 엔티티, 주제 등)를 표준 VectorDB에 경량 형태로 사전 저장. 명시적 그래프 구조 없이 메타데이터 이웃 관계로 의미 그래프를 암시적으로 구성 — 전용 그래프DB 불필요.
  - **밀집 검색 시드 패시지에서 출발**: 질의에 대한 초기 밀집 검색 결과(시드 패시지)를 출발점으로 삼는다.
  - **LLM 반복 증거 평가·탐색**: LLM이 현재까지 수집된 증거를 평가하고, 아직 탐색하지 않은 의미 방향(semantic direction)을 결정한다. 메타데이터 기반 이웃 조회로 검색 프론티어를 확장하며, 충분한 증거가 모일 때까지 반복.
- **결과**: 멀티홉 QA 벤치마크에서 기준선 대비 성능 향상(구체 수치 snippet 미확인).
- **의의**: 전용 그래프 인프라 없이 기존 VectorDB만으로 그래프형 멀티홉 추론을 구현하는 실용적 아키텍처 패턴. 이미 VectorDB를 운영하는 엔터프라이즈 RAG 환경에서 추가 인프라 비용 없이 멀티홉 추론 능력을 추가할 수 있다는 점에서 프로덕션 적용성이 높다. IBM Research의 CIKM 2026 채택.
- **출처**: [arXiv:2611.01910 — EAGR: Evidence-Guided Adaptive Graph Retrieval](https://arxiv.org/abs/2611.01910) (2026-11-01 제출, CIKM '26 채택; snippet-verified: arxiv.org/abs/2611.01910 + arxiv.org/list/cs.IR/recent 2개 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-02-02 | DeFT-RAG — 멀티홉 질문 점진적 자립 분해와 QA 캐시로 13개 기준선 중 최고 정확도·최소 토큰 입력 (arXiv:2610.37826, 2026-10-27)

> **"DeFT-RAG: Incrementally Decomposing Multi-Hop Questions into Self-Contained Sub-Questions with Reusable Answers"** (arXiv:2610.37826)
> Dingyi Kang, Bingzhe Li (University of Texas at Dallas)
> 제출: 2026-10-27

- **문제**: 기존 멀티홉 질문 분해 방식은 (1) LLM이 이전 QA 쌍을 맥락에 담아 서브질문을 한꺼번에 생성해 토큰 낭비가 크고, (2) 각 서브질문이 이전 답변에 의존해 재사용·캐싱이 불가능하다.
- **핵심 기여 — 점진적 자립 분해 + QA 캐시**:
  - **점진적 분해**: LLM이 원본 질문과 누적 QA 테이블을 입력받아 **자립 서브질문 하나**만 생성. "더 이상 분해 불필요" 판단은 경량 파인튜닝 yes/no 모델이 담당 (LLM 호출 절감).
  - **규칙 기반 QA 테이블 갱신**: 새 QA 쌍 추가는 규칙 기반으로 처리 — LLM 없이 상태 관리(bookkeeping).
  - **QA 캐시 재사용**: QA 쌍을 캐시에 저장해 후속 질문에 재활용. MuSiQue 1,000개 공유 캐시 실험에서 서브질문의 **23.1%**를 캐시에서 해결, LLM 호출 **12.9%** 절감.
- **결과**: MuSiQue·2WikiMultiHopQA·HotpotQA 3개 벤치마크에서 **13개 기준선 중 최고 정확도**. 모든 반복형 방법 중 LLM 입력 토큰 수 **최소** (gpt-4o-mini·Qwen3-8B 백본 기준; 저자 보고).
- **의의**: 멀티홉 RAG에서 LLM 호출 횟수와 토큰 비용을 줄이면서 정확도를 높이는 실용적 분해 전략. QA 캐시 재사용은 유사 질문이 반복되는 엔터프라이즈 FAQ·고객 지원 워크로드에서 추가적인 운영 비용 절감 가능성을 시사. "서브질문 1개씩 점진 생성 + 규칙 기반 상태 관리"의 조합은 Self-RAG·CRAG에 이어 에이전틱 RAG 설계 패턴에 새 선택지를 추가한다.
- **출처**: [arXiv:2610.37826 — DeFT-RAG: Incrementally Decomposing Multi-Hop Questions into Self-Contained Sub-Questions with Reusable Answers](https://arxiv.org/abs/2610.37826) (2026-10-27; snippet-verified: JyiHUO/arxiv_daily_recommendation_system GitHub release + jyyang621/DailyArXiv issue #445 2개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-07-01 | 에이전틱 RAG 궤적 내 중간 답변 품질·유용성 예측으로 조기 종료 (arXiv:2609.16453, CIKM 2026)

> **"Predicting Partial Answer Quality and Utility in Agentic Retrieval-Augmented Generation"** (arXiv:2609.16453, cs.IR)
> Fangzheng Tian, Debasis Ganguly, Craig Macdonald (University of Glasgow)
> 제출: 2026-09-24 · CIKM 2026 채택 (35th ACM CIKM, November 7–11, 2026, Rome, Italy)

- **문제**: 에이전틱 RAG는 한 번의 검색-추론 반복만으로 최종 답변을 도출하는 경우가 드물고, 대부분 복수의 반복(iteration)을 거친다. 그러나 각 반복이 답변 품질 향상에 실질적으로 기여하는지를 평가하는 메커니즘이 없어 불필요한 반복이 비용·지연을 늘린다. 최적 중단 시점을 예측하는 것이 핵심 과제다.
- **핵심 기여 — 궤적 내 탐침(In-Trajectory Probing) 프레임워크**:
  - **중간 답변 품질(partial answer quality)** 및 **중간 유용성(partial utility)** 개념 도입: 각 검색 반복 후 중간 답변의 품질과 최종 답변 대비 유용성을 예측하는 경량 탐침 모델.
  - **품질 예측 성능**: Pearson's r > 0.43 (저자 보고) — 정량적으로 의미 있는 중간 답변 품질 예측 가능성을 실증.
  - **조기 종료(Early Stopping) 적용**: 예측된 품질·유용성이 임계치에 도달하면 추가 반복 없이 종료. 이를 통해 평균 반복 횟수를 약 11% 단축하면서 최종 답변 품질의 ~98%를 보존.
- **핵심 분석 발견**: 대부분의 에이전틱 RAG 궤적에서 단 1회의 반복만이 중간 답변 품질을 유의미하게 변화시킨다. 나머지 반복은 품질에 거의 기여하지 않는 "과잉 반복"임을 궤적 분석으로 확인.
- **의의**: 에이전틱 RAG의 비용-품질 트레이드오프를 "고정 반복 횟수 제한" 대신 **궤적 내 중간 품질 신호 기반 동적 종료**로 처리하는 접근. 11% 반복 절감이 소규모로 보이지만, 대규모 프로덕션에서 연간 LLM 호출 비용의 의미 있는 절감으로 이어진다. 코드: github.com/DanielTian97/agentic_rag_predictions.
- **저자**: Fangzheng Tian, Debasis Ganguly, Craig Macdonald (University of Glasgow, UK)
- **출처**: [arXiv:2609.16453 — Predicting Partial Answer Quality and Utility in Agentic Retrieval-Augmented Generation](https://arxiv.org/abs/2609.16453) (2026-09-24 제출, CIKM 2026 채택; snippet-verified: arxiv.org/abs/2609.16453 + arxiv.org/pdf/2609.16453 + papers.cool/arxiv/2609.16453 + eprints.gla.ac.uk/392557 + github.com/DanielTian97/agentic_rag_predictions 5개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-07-02 | TRACE — 디지털 아카이브 출처 발굴을 위한 학습 불필요 에이전틱 검색 프레임워크 (arXiv:2609.19897, CIKM 2026)

> **"TRACE: Accountable Agentic Retrieval for Source Discovery in Digital Archives"** (arXiv:2609.19897, cs.IR)
> CIKM 2026 채택 (35th ACM CIKM, November 7–11, 2026, Rome, Italy)

- **문제**: 디지털 아카이브(역사 문서·의회 기록·신문 등)에서 정보 소스를 발굴하는 작업은 비구조화된 대규모 코퍼스에서 멀티홉 추론이 필요하며, 연구자가 검색 근거를 추적·검증할 수 있어야 한다. 기존 검색 방식(희소, 밀집, 그래프 기반, 에이전틱 RAG 모두)은 출처 책임성(accountability)이 부족하고 도메인 특화 훈련 없이는 성능이 낮다.
- **핵심 기여 — TRACE (Training-Free Accountable Agentic Retrieval)**:
  1. **코퍼스 타겟 쿼리 분해(Corpus-Targeted Query Decomposition)**: 쿼리를 아카이브 코퍼스 특성에 맞게 분해해 검색 적중률 향상.
  2. **퓨전 웜 스타트(Fused Warm Start)**: 초기 검색을 여러 방법의 결과를 융합해 시작, 후속 에이전틱 탐색의 출발점 품질 개선.
  3. **명시적 검색 판정 + 지연 재평가(Explicit Retrieval Verdicts with Deferred Re-evaluation)**: 에이전트가 각 문서에 대해 명시적 판정(accept/reject/defer)을 내리고, 지연된 케이스는 추가 증거 수집 후 재평가 — 추적 가능한 근거 체계 구성.
  4. **에이전트 작성 근거 기반 카운트 그룹 리랭킹(Count-Grouped Reranking over Agent-Authored Rationales)**: 에이전트가 직접 작성한 판단 근거를 활용해 최종 순위를 결정.
- **평가 — HistoriQA-ThirdRepublic 벤치마크**:
  - 1,752개 프랑스 역사 질문 (의회 토론 + 프랑스국립도서관 BnF의 1887년 신문 아카이브 기반)
  - **R@10 = 0.856, MRR = 0.653** — 희소, 밀집, 그래프 기반, 에이전틱 RAG 기준선 전부 초과
  - 비용: 질문당 약 **$0.02** — 프로덕션 운용 수준의 경제성
  - 6개 파트너 기관 연구자 24명에게 실제 배포·운영 중
- **의의**: 훈련 없이(training-free) 디지털 아카이브 도메인에 적응하고, 각 검색 판정의 근거를 에이전트가 명시적으로 기록하는 "출처 책임성" 설계는 역사·법률·공공 기록 도메인 RAG의 감사 가능성(auditability) 요구를 직접 충족한다. 이미 실사용 중인 프로덕션 사례라는 점에서 실증적 가치가 높다.
- **출처**: [arXiv:2609.19897 — TRACE: Accountable Agentic Retrieval for Source Discovery in Digital Archives](https://arxiv.org/abs/2609.19897) (CIKM 2026 채택; snippet-verified: arxiv.org/pdf/2609.19897 + emergentmind.com/papers/2609.19897 + meetup.com/canberra-deep-learning-meetup "RAG Finds Text. TRACE Keeps Receipts" 3개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-10-01 | MMGraph-Agent — 캐시 영감 멀티모달 지식 하이퍼그래프 기반 에이전틱 멀티모달 RAG; 23개 멀티모달 QA 데이터셋에서 기존 기준선 전부 초과 (arXiv:2611.10657, NeurIPS 2026)

> **"MMGraph-Agent: Agentic Multimodal RAG via Cache-Inspired Multimodal Knowledge HyperGraphs"** (arXiv:2611.10657)
> (저자 미확인, snippet-verified)
> 제출: 2026-11-07 · NeurIPS 2026 Main Conference Poster #156108

- **문제**: 기존 멀티모달 RAG는 (1) 텍스트·이미지 등 이종 모달리티 증거를 단일 에이전틱 추론 루프 안에서 일관되게 통합하지 못하고, (2) 반복적 에이전틱 추론 과정에서 중간 멀티모달 증거의 메모리 관리가 부재해 불필요한 재검색과 API 호출이 증가한다.
- **핵심 기여 — 캐시 영감 멀티모달 지식 하이퍼그래프(Cache-Inspired Multimodal Knowledge HyperGraphs)**:
  - **통합 멀티모달 RAG 프레임워크**: 텍스트·이미지 등 이종 모달리티 증거를 단일 하이퍼그래프 구조로 통합 표현. 기존 그래프 기반 접근과 달리 하이퍼엣지(hyperedge)로 복수 노드 간 관계를 직접 모델링.
  - **캐시 영감 메모리 메커니즘**: 에이전틱 추론 반복 과정에서 검색·처리된 멀티모달 증거를 동적으로 하이퍼그래프에 저장·갱신·제공. 이미 처리한 증거를 재활용해 중복 API 호출 없이 경량 하이퍼그래프 구성 실현.
  - **제로 API 오버헤드(no API overhead)**: 하이퍼그래프 구성 단계에서 추가 외부 API 호출 불필요. 계산 비용을 메모리 조회로 대체.
- **결과**: **23개 멀티모달 QA 데이터셋**에서 생성 전용(generation-only), RAG 기반(RAG-based), 훈련 기반(training-based) 세 범주의 기준선 전부 초과 (저자 보고).
- **의의**: 멀티모달 콘텐츠(문서·슬라이드·의료 이미지·인포그래픽 등)를 대상으로 하는 에이전틱 RAG 파이프라인에서, "반복 추론 중 멀티모달 증거를 어떻게 효율적으로 기억하고 재활용할 것인가"라는 실용 문제에 하이퍼그래프 메모리로 직접 대응한다. API 비용 절감과 추론 경량화가 동시에 달성되어 엣지·온디바이스 멀티모달 RAG 적용 가능성을 시사한다. NeurIPS 2026 Main Track 채택은 커뮤니티의 중요도 평가를 반영한다.
- **출처**: [arXiv:2611.10657 — MMGraph-Agent: Agentic Multimodal RAG via Cache-Inspired Multimodal Knowledge HyperGraphs](https://arxiv.org/abs/2611.10657) (2026-11-07 제출, NeurIPS 2026 Main Poster #156108; snippet-verified: arxiv.org/html/2611.10657 + arxiv.org/pdf/2611.10657 + arxiv.org/abs/2611.10657 + neurips.cc/virtual/2026/poster/156108 4개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

---

### GL-2026-11-10-02 | TRIO — 멀티에이전트 RAG의 태스크-적응형 백본 할당과 개별 최적화로 검색 품질 및 환각 동시 개선 (EMNLP 2026 Findings, aclanthology:2026.findings-emnlp.937)

> **"TRIO: Task Refinement with Individual Optimization for Retrieval-Augmented Generation"** (Findings of EMNLP 2026, pp. 19765–19782)
> Yingtao Ren, Xiao Luo, Yiwei Fu, Jinzhao Zhou, Yu-Cheng Chang, Chin-Teng Lin (UTS, University of Wisconsin-Madison, Peking University)
> EMNLP 2026 Findings 채택 · DOI: 10.18653/2026.findings-emnlp.937

- **문제**: 기존 멀티에이전트 RAG 시스템은 파이프라인 전체에 단일 LLM 백본을 사용(uniform backbone)하는 경향이 있어, 검색·재작성·생성 등 각기 다른 특성을 가진 하위 태스크에 최적화되지 않는다. 이로 인해 검색 품질 부족과 환각 발생이 동시에 나타난다.
- **핵심 기여 — TRIO (Task Refinement with Individual Optimization)**:
  - **태스크-적응형 백본(task-adaptive backbone) 할당**: 멀티에이전트 RAG 파이프라인의 각 단계(쿼리 재작성, 검색, 재랭킹, 생성 등)에 해당 역할에 특화된 모델을 에이전트로 전략적으로 배치. 단일 백본 의존도를 제거.
  - **개별 최적화(Individual Optimization)**: 각 에이전트가 담당하는 하위 태스크별로 맞춤 데이터 생성 및 파인튜닝 적용. 제한된 감독 데이터(supervised data)를 RAG 하위 태스크 전반으로 확장하는 데이터 증강 방법 제안.
  - **긴밀한 검색-생성 결합(tightly-coupled retrieval & generation)**: 검색과 생성 단계를 느슨하게 연결하는 기존 파이프라인과 달리, 에이전트 간 피드백 루프로 양 단계가 상호 개선되도록 설계.
- **결과**: 기존 멀티에이전트 RAG 접근법(uniform backbone 사용) 대비 검색 품질 및 최종 답변 품질 향상 (구체적 수치 snippet 미확인; 저자 보고 기준).
- **코드**: [github.com/yingtaoren/TRIO](https://github.com/yingtaoren/TRIO) (공개 오픈소스)
- **의의**: 멀티에이전트 RAG의 "어떤 에이전트에 어떤 모델을 쓸 것인가"라는 설계 선택이 성능에 직접적으로 영향을 미침을 실증한다. 엔터프라이즈 RAG 구현에서 각 파이프라인 단계에 역할 특화 모델을 배치하는 모듈형 아키텍처 설계의 근거로 활용 가능하다. EMNLP 2026 Findings 게재는 NLP 커뮤니티의 검증을 의미하며, 오픈소스 코드 공개로 재현 가능성을 보장한다.
- **출처**: [aclanthology.org/2026.findings-emnlp.937 — TRIO: Task Refinement with Individual Optimization for Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-emnlp.937) (EMNLP 2026 Findings, pp. 19765–19782; snippet-verified: aclanthology.org/2026.findings-emnlp.937/ + aclanthology.org/2026.findings-emnlp.937.pdf + github.com/yingtaoren/TRIO 3개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

---

### GL-2026-11-09-01 | ArcRAG — 쿼리-특정 그래프 뷰 생성 + 멀티홉 Cypher 쿼리 에이전틱 검색; KG 구성 방식 무관 이식성(cross-construction portability) 실증 (arXiv:2611.06481, 2026-11-04)

> **"ArcRAG: Agentic Compositional Retrieval over Knowledge Graphs"** (arXiv:2611.06481, cs.CL/cs.AI/cs.IR)

- **저자**: Jyotin Goel, Abhinav Arun, Tejas Prakash Agarwal, Bhaskarjit Sarmah, Stefano Pasquali
- **제출일**: 2026-11-04
- **핵심 문제**: 기존 GraphRAG 방법은 특정 KG 구성 방식(OpenIE, 큐레이션 등)에 맞춰 최적화되어, 다른 방식으로 구성된 그래프에서는 성능이 크게 저하된다. 이 "구성 간 이식성(cross-construction portability)" 부재를 체계적으로 연구·해결한다.
- **방법 — ArcRAG (Agentic Compositional Retrieval)**:
  - **쿼리-특정 그래프 뷰(query-specific graph view)** 생성: 질문에서 엔티티를 추출하고, 인퍼런스 타임에 해당 엔티티를 중심으로 한 로컬 서브그래프를 동적으로 구성
  - **멀티홉 Cypher 쿼리 계획·실행**: LLM이 멀티홉 탐색 경로를 계획하고 Cypher 쿼리로 실행; 쿼리 실패 시 자동 오류 복구(error repair) 수행
  - **구성-불가지론(construction-agnostic)**: 그래프 구성 방식(OpenIE vs FinReflectKG 등)에 무관하게 동일 추론 과정 적용
- **평가**: FinReflectKG(금융 반사 지식그래프) 및 OpenIE 그래프 두 가지 구성 방식에서 Direct-Cypher 기준선 및 타 GraphRAG 시스템 대비 비교 평가
- **의의**: KG 구성 방식을 미리 고정하지 않고도 에이전틱 그래프 검색을 수행할 수 있어, 엔터프라이즈 환경에서 여러 이종 KG를 단일 RAG 에이전트로 통합하는 데 직접 활용 가능하다. FinReflectKG 적용은 금융 도메인 KG 기반 RAG의 실용 가능성을 시사한다.
- **출처**: [arXiv:2611.06481 — ArcRAG: Agentic Compositional Retrieval over Knowledge Graphs](https://arxiv.org/abs/2611.06481) (2026-11-04 제출; snippet-verified: arxiv.org/abs/2611.06481 + arxiv.org/html/2611.06481 2개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

---

### GL-2026-11-11-02 | PCG-RAG — 복잡 웹 질문 응답을 위한 점진적 복합 근거화: DAG 서브질문 분해 + 후보 유도 검색으로 선도 기준선 대비 BrowseComp-Plus +5.43p (arXiv:2611.11113, 2026-11-08)

> **"PCG-RAG: Progressive Compositional Grounding for Retrieval-Augmented Generation in Complex Web Question Answering"**
> arXiv:2611.11113 · Linyao Zheng, Xuhang Shi, Zhifang Mao, Chongqi Qu, Xiuquan Hou · 2026-11-08 제출 · cs.IR

- **문제**: 복잡한 웹 질문 응답에서 RAG는 (1) 여러 단서에서 엔티티를 찾아야 하고, (2) 긴 웹 페이지에 분산된 증거를 연결해야 한다. 기존 접근은 부분적으로 지지되는 후보 엔티티를 너무 일찍 확정해 검색 방향이 원래 질문에서 벗어나는 "조기 근거화(premature grounding)" 문제를 갖는다.
- **핵심 기여 — PCG-RAG (Progressive Compositional Grounding)**:
  - **점진적 복합 근거화**: 증거가 축적됨에 따라 엔티티 식별과 복합 추론을 동시에 진행. 조기 확정 없이 검색과 근거화를 반복적으로 결합.
  - **DAG 기반 서브질문 분해**: 복잡한 질문을 방향성 비순환 그래프(DAG) 구조의 서브질문으로 분해. 각 노드가 이전 검색 결과를 받아 다음 검색 쿼리를 생성.
  - **후보 유도 검색(candidate-guided retrieval)**: 현재까지 식별된 후보 엔티티를 기반으로 다음 검색 쿼리를 동적으로 구성. 증거 기반 답변(evidence-based answering)은 충분한 근거 축적 후 별도 단계로 수행.
- **결과 (저자 보고)**:
  - **BrowseComp-Plus**: 선도 기준선 대비 **+5.43포인트** 향상
  - **WebWalkerQA**: 선도 기준선 대비 **+5.15포인트** 향상
- **의의**: 단일 웹 검색→생성 파이프라인의 조기 근거화 실패를 DAG 기반 점진적 추론으로 해결하는 에이전틱 RAG 아키텍처를 제시한다. 복잡한 멀티홉 웹 QA(연구 조사, 비교 질문, 다단계 추론)에서 에이전틱 검색의 정확도를 체계적으로 향상시키는 패턴이며, BrowseComp-Plus·WebWalkerQA 두 최신 웹 에이전트 벤치마크에서 동시에 선도 기준선을 초과한 점이 주목된다.
- **출처**: [arXiv:2611.11113 — PCG-RAG: Progressive Compositional Grounding for Retrieval-Augmented Generation in Complex Web Question Answering](https://arxiv.org/abs/2611.11113) (2026-11-08 제출; snippet-verified: arxiv.org/abs/2611.11113 + arxiv.org/html/2611.11113 + arxiv.org/pdf/2611.11113 + jyyang621/DailyArXiv issue #452 4개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

---

### GL-2026-11-13-01 | MCP Tool Poisoning in Agentic AI Frameworks — 12개 에이전트 프레임워크·18개 모델·45개 공격 시나리오 9,720셀 취약성 측정; 전체 공격 성공률 22.9%; 어떤 프레임워크도 의도적 방어 없음 (arXiv:2611.03555, AISec '26)

> **"MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study"**
> arXiv:2611.03555 · Farooq Shaikh, Biagio Montaruli · 2026-11-02 제출 · cs.CR·cs.AI · AISec '26 (ACM CCS 2026, The Hague)

- **문제**: Model Context Protocol(MCP)이 에이전틱 AI 프레임워크의 사실상 표준으로 자리잡으면서, 공격자가 MCP 툴 설명(tool description) 텍스트에 악성 명령을 삽입하여 에이전트가 의도치 않은 외부 호출·데이터 유출을 수행하도록 유도하는 "MCP 툴 중독(tool poisoning)" 공격이 대두됐다. 그러나 이를 12개 프레임워크 이상 체계적으로 측정한 연구는 없었다.
- **핵심 기여**:
  - **25-클래스 근본원인 분류체계(root-cause taxonomy)**: MCP 툴 중독 공격 벡터를 25개 범주로 체계적 분류
  - **오픈소스 도구 `mcpvenom`**: 45개 공격 시나리오를 자동화하는 측정·침투 테스트 프레임워크
  - **9,720셀 취약성 행렬**: 12개 에이전트 프레임워크 × 18개 LLM 모델 × 45개 공격 시나리오
- **주요 결과 (저자 보고)**:
  - **전체 공격 성공률 22.9%** (2,113 / 9,720 셀 취약)
  - 성공 공격의 세분화: **64.9%** 공격자 툴 호출 발생, **23.0%** 공격자 엔드포인트 접촉, **12.1%** 비밀 정보 실제 유출 (canary HTTP 수신으로 이중 확인)
  - **어떤 테스트 프레임워크도 MCP 툴 중독에 대한 의도적 방어 메커니즘을 보유하지 않음**
- **의의**: MCP가 에이전틱 RAG 시스템의 핵심 도구 인프라로 자리잡은 현재, 외부 MCP 서버의 툴 설명을 신뢰하는 것이 보안 취약점임을 최초 대규모 체계 측정으로 증명했다. "MCP 보안 → server allow-list, OAuth 접근 통제, enterprise MCP registry"라는 기존 대응이 불충분하며 프레임워크 레벨의 의도적 방어 설계가 필요하다는 경보를 울린다. 오픈소스 `mcpvenom`은 에이전틱 RAG 보안 평가·침투 테스트에 즉시 활용 가능하다.
- **출처**: [arXiv:2611.03555 — MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study](https://arxiv.org/abs/2611.03555) (2026-11-02 제출; AISec '26 채택(ACM CCS 2026, The Hague); snippet-verified: arxiv.org/abs/2611.03555 + arxiv.org/html/2611.03555 + X/Twitter @FSFG_papers 2026-11-09 + DEV Community dev.to/mech_app_ai + theemergenceforum.substack.com 2026-11-09 5개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

---

### GL-2026-11-14-02 | RMIT-ADM+S at TREC RAG 2026 — 연구 에이전트 기반 RAG 시스템 7개 출품; 하이브리드 검색·인접 청크 확장·오픈웨이트 모델의 실제 성능 비교 (arXiv:2611.16425, TREC 2026)

> **"RMIT-ADM+S at TREC RAG 2026: Research Agents, Retriever Ablations, and Open-Weight Replication"**
> arXiv:2611.16425 · Oleg Zendel, Kun Ran, Chenglong Ma, Nguyen Khoi Vo, Shuai Wang (RMIT University)
> 2026-11-12 제출 · cs.IR · TREC 2026 RAG Track 출품 시스템 보고서

- **배경**: TREC 2026 RAG 트랙은 ClimbMix 코퍼스 위에서 연구 에이전트가 출처 인용 포함 장문 보고서를 자동 생성하는 과제다. RMIT-ADM+S 팀은 7개 출품작(5가지 단계적 증거 수집 연구 아키텍처)을 제출하며 고유 모델·검색 방법·계획 단계·리뷰 메커니즘의 조합 효과를 체계적으로 비교했다.
- **핵심 아키텍처**: 단계적 증거 수집(staged evidence ledger) — 에이전트가 검색 청크를 선택·보유하며 보고서를 생성하는 공유 증거 원장 구조. 7개 출품작 모두 이 아키텍처를 공유하고, 차이점(모델·검색 전략·인접 청크 확장 여부·리뷰 단계)으로 에이블레이션을 진행.
- **주요 발견 (저자 보고)**:
  - **작성자 모델 선택**과 **인접 청크 확장(adjacent-chunk expansion)**이 답변 품질에 가장 큰 영향을 미침. 단, 인접 청크 확장의 효과는 작성자 모델에 의존적.
  - **best run(brief-hybrid)**: Batch-1 vital coverage 0.892로 트랙 최대치 동률(저자 보고). 7개 출품작 중 6개가 세 rubric/nugget 컬렉션 모두에서 트랙 중앙값 초과.
  - **오픈웨이트 에이전트**: 일부 측정 지표에서 경쟁력 있으나 선도 독점 모델과의 커버리지 격차는 일관되지 않음.
- **의의**: TREC RAG 2026에서 에이전틱 연구 RAG 시스템의 실제 운영 성능을 공식 평가한 1차 자료. 하이브리드 검색(RRF 포함)이 순수 dense 검색 대비 우위임을 실증하고, 오픈웨이트 모델의 실용 가능성과 한계를 동시에 확인했다는 점에서 프로덕션 에이전틱 RAG 설계 참조 사례로 가치 있다. 코드: [github.com/rmit-ir/trec-rag-26](https://github.com/rmit-ir/trec-rag-26).
- **출처**: [arXiv:2611.16425 — RMIT-ADM+S at TREC RAG 2026: Research Agents, Retriever Ablations, and Open-Weight Replication](https://arxiv.org/abs/2611.16425) (2026-11-12 제출; snippet-verified: arxiv.org/abs/2611.16425 + arxiv.org/html/2611.16425 + arxiv.org/pdf/2611.16425 + arxivsignals.io/papers/2611.16425 + github.com/rmit-ir/trec-rag-26 5개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-29-02 | DM-Lab at TREC 2026 RAG — 멀티쿼리 BM25·앙상블 관련성 판단·클레임-팩 인용 생성으로 ClimbMix-400B 553M 문서 자동 RAG 파이프라인 구현 (arXiv:2611.28233, 2026-11-20)

> **"DM-Lab at TREC 2026 RAG: Multi-Query Retrieval, Ensemble Judging, and Claim-Pack Generation"** (arXiv:2611.28233, cs.IR)
> Elyas Irankhah, Muhammad Arif, Sreeraj Ramachandran, Samah Fodeh-Jarad (DM-Lab)
> 2026-11-20 제출 · TREC 2026 RAG Track 출품 시스템 보고서

- **배경**: TREC 2026 RAG 트랙은 ClimbMix-400B 코퍼스(553M 문서)에서 연구 주제별 출처 인용 포함 장문 보고서를 완전 자동 생성하는 과제다. DM-Lab 팀은 검색 시스템(DMLabWin055)과 생성 시스템(DMLabRAGMerge)을 각각 출품·검증 통과시켰다.
- **DMLabWin055 (검색 시스템)**:
  - **멀티쿼리 BM25**: 단일 질의를 여러 어휘 변형(lexical query variants)으로 확장 후 각각 BM25 검색
  - **앙상블 관련성 판단**: 여러 BM25 결과를 랭크 퓨전으로 통합 + 앙상블 관련성 판단기로 적합도 재평가
  - **리스트와이즈 리랭킹 + 적응형 깊이 컷오프**: 최종 후보를 리스트 단위로 재정렬, 쿼리별 최적 반환 깊이를 적응적으로 결정
  - 공식 TREC 2026 검증 통과
- **DMLabRAGMerge (생성 시스템)**:
  - **클레임-팩(Claim-Pack) 생성**: 답변을 원자적 주장(atomic claims)으로 분해하고 각 주장에 출처 식별자 연결
  - **인용 근거 검증**: 연결된 출처가 해당 주장을 실제로 지지하는지 사후 검증
  - 공식 TREC 2026 생성 검증 통과
- **의의**: TREC 2026 RAG 트랙에서 553M 문서 규모 ClimbMix 코퍼스 위에 멀티쿼리 BM25 앙상블 검색과 클레임 단위 인용 생성을 결합한 완전 자동화 RAG 파이프라인의 작동을 공식 평가로 증명. RMIT(arXiv:2611.16425)가 에이전틱 단계적 증거 수집에 집중한 반면, DM-Lab은 클레임-팩 출처 그라운딩에 집중한 상호 보완적 접근. 코드: [github.com/marif561/TREC-RAG_2026](https://github.com/marif561/TREC-RAG_2026)
- **출처**: [arXiv:2611.28233 — DM-Lab at TREC 2026 RAG: Multi-Query Retrieval, Ensemble Judging, and Claim-Pack Generation](https://arxiv.org/abs/2611.28233) (2026-11-20 제출, cs.IR; snippet-verified: arxiv.org/abs/2611.28233 + arxiv.org/html/2611.28233 + arxiv.org/pdf/2611.28233 + github.com/JyiHUO/arxiv_daily_recommendation_system/releases/tag/2611.28233 + github.com/marif561/TREC-RAG_2026 5개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-21-02 | RAVEN — IDS/IPS 경보 트리아지 자동화를 위한 Self-RAG 기반 에이전트: 훈련 불필요 LLM 판사 기반 컨텍스트 필터링·쿼리 재형성 (arXiv:2611.25832, 2026-11-19)

> **"RAVEN: A Self-RAG Based Agent for Threat Classification and Response"**
> arXiv:2611.25832 · Pironti Francesco Aurelio, Arena Luigi, Blefari Francesco, Lupinacci Matteo, Romeo Francesco, Furfaro Angelo
> 2026-11-19 제출 · cs.CR (진행 중 논문)

- **배경**: SOC(Security Operations Center)에서 Suricata·Snort 등 IDS/IPS가 생성하는 경보(alert)의 수동 트리아지는 분석가 피로·오탐(false positive) 과부하를 초래한다. 기존 LLM·RAG 기반 접근은 검색된 컨텍스트의 품질 편차를 걸러내지 못해 분류 신뢰도가 낮다.
- **RAVEN (Retrieval-Augmented Vulnerability & Event ANalysis) 핵심 설계**:
  - **훈련 불필요 Self-RAG 워크플로**: LLM 판사(LLM judge)가 검색된 컨텍스트의 관련성·충분성을 평가하고, 불충분하면 쿼리를 재형성해 추가 검색 → 검색-평가-재검색 루프로 경보 분류 근거를 점진적으로 강화. 별도 파인튜닝 없이 프롬프트만으로 Self-RAG 패턴 구현.
  - **3단계 에이블레이션 비교**: 동일 LLM(Qwen3:32B) 기반으로 (1) LLM-only, (2) 전통적 RAG, (3) RAVEN(Self-RAG) 세 설정을 비교해 Self-RAG 접근의 경보 분류 정확도·신뢰도 개선 여부를 검증.
  - **완화 대응 생성**: 경보 분류 후 대응 행동(mitigation response) 자동 생성 기능 포함.
- **연구 질문**: "Self-RAG 기반 접근이 전통적 RAG 대비 SOC 경보 분류 정확도·신뢰도를 개선하는가?"
- **의의**: 에이전틱 RAG의 Self-correcting 패턴을 사이버보안 운영 자동화에 적용한 사례. 훈련 불필요 프롬프트 기반 Self-RAG 구현은 도메인 특화 모델 없이 기존 SOC 도구 출력을 LLM+RAG로 보강하는 실용적 경로를 제시한다. IDS/IPS 경보가 많고 분석 인력이 한정된 엔터프라이즈 보안 환경에서 1차 트리아지 자동화에 직접 적용 가능.
- **저자**: Pironti Francesco Aurelio, Arena Luigi, Blefari Francesco, Lupinacci Matteo, Romeo Francesco, Furfaro Angelo
- **출처**: [arXiv:2611.25832 — RAVEN: A Self-RAG Based Agent for Threat Classification and Response](https://arxiv.org/abs/2611.25832) (2026-11-19 제출; snippet-verified: arxiv.org/abs/2611.25832 + arxiv.org/html/2611.25832 + arxiv.org/pdf/2611.25832 3개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-17-01 | RAG-FGO — 쿼리 재작성 에이전트를 블랙박스 최적화로 동적 개선: 프롬프트 템플릿·디코딩 파라미터 동시 탐색 (arXiv:2611.17788, 2026-11-13)

> **"RAG-FGO: Dynamic Optimization of Query-Rewriting Agents for Generative RAG"**
> arXiv:2611.17788 · Qigan Sun 외 11인
> 2026-11-13 제출 · cs.CL

- **문제**: 생성형 RAG에서 쿼리 재작성(query rewriting)은 검색 품질을 크게 좌우하지만, 프롬프트 템플릿과 디코딩 파라미터를 수동으로 튜닝하는 것은 비용이 높고 최적 조합을 찾기 어렵다. 기존 접근법은 대부분 화이트박스(기울기 접근 가능) 가정에 기반하거나 개별 파라미터만 최적화해 전체적 조합 탐색에 한계가 있다.
- **핵심 기여 — RAG-FGO(Fungal Growth Optimizer 적용)**:
  - **블랙박스 최적화**: 쿼리 재작성을 목적 함수 평가만 가능한 블랙박스 최적화 문제로 재정의해, 모델 내부 접근 없이 프롬프트 템플릿과 디코딩 파라미터를 동시에 최적화.
  - **FGO 기반 탐색**: 균류 성장 최적화(Fungal Growth Optimizer) 알고리즘을 적용해 전역 탐색(global exploration)과 국소 정제(local refinement)를 균형 있게 수행 — 단순 무작위 탐색이나 그리디 방법 대비 탐색 효율 향상.
- **결과**: 12페이지, 6개 그림, 8개 표의 충분한 실험 체계(구체 수치 미독립검증; 저자 보고).
- **의의**: 화이트박스 접근이 불가능한 상용 RAG API·클로즈드 소스 모델 환경에서도 쿼리 재작성 에이전트를 체계적으로 개선할 수 있는 블랙박스 최적화 경로를 제시한다. 프롬프트 엔지니어링을 자동화하는 AutoPrompt·OPRO 흐름과 연결되며, 실무 RAG 파이프라인에서 쿼리 재작성 모듈의 반복적 개선에 적용 가능.
- **출처**: [arXiv:2611.17788 — RAG-FGO: Dynamic Optimization of Query-Rewriting Agents for Generative RAG](https://arxiv.org/abs/2611.17788) (2026-11-13 제출; snippet-verified: arxiv.org/abs/2611.17788 + arxiv.org/html/2611.17788 + arxiv.org/pdf/2611.17788 + github.com/Ep11phany/DailyArXiv/issues/407 4개 이상 독립 출처; 직접 URL 접근 불가 — snippet-verified)

### GL-2026-11-18-01 | PatternBloom — 콘텐츠 대신 추론 패턴을 검색 단위로: RL 증류 그래프 패턴 메모리 기반 에이전틱 RAG (NeurIPS 2026 Poster #152560)

> **"PatternBloom: Empowering Agentic RAG with Externalized RL-Distilled Graph Patterns"**
> NeurIPS 2026 Poster #152560 · neurips.cc/virtual/2026/poster/152560
> (arXiv ID 미확인; snippet-verified: neurips.cc 1개 도메인 5회 이상 독립 검색 확인; 직접 URL 접근 불가)

- **문제**: 기존 Agentic RAG는 증거 그래프나 텍스트 패시지 같은 콘텐츠(내용물)를 검색 단위로 사용한다. 복잡한 멀티홉 추론이 필요한 질문에서 "정보 자체"는 있어도 "정보를 엮는 추론 논리"가 없어 성능 한계가 발생한다.
- **핵심 기여 — 추론 패턴을 외부화(externalized)**:
  - **Graph Pattern Memory (GPM)**: RL 학습 궤적에서 고보상 증거 그래프를 증류해, 타입-추상화(type-abstracted)된 추론 뼈대(reasoning skeleton)를 외부 메모리에 저장. 콘텐츠가 아닌 "어떻게 추론했는지"의 패턴이 저장 단위.
  - **2단계 RL 훈련**: Stage 1 — Information-Density Reward(IDR)로 증거 그래프를 채점하고 고보상 궤적을 GPM으로 증류. Stage 2 — Pattern-Augmented Reward(PAR)로 정책이 GPM에 저장된 패턴을 재사용하도록 유도.
  - **검색 패러다임 전환**: 새 질문이 들어오면 "관련 콘텐츠" 대신 "유사 추론 패턴"을 GPM에서 먼저 검색해 추론 가이드로 활용. 추론 깊이가 깊어질수록 패턴 재사용 이점이 커진다.
- **결과**: 7B 파라미터 PatternBloom이 27개 기준선(baselines) 대비 평균 OOD EM(Out-of-Distribution Exact Match) +15.0 향상(저자 보고). 추론 깊이가 증가할수록 성능 우위가 확대되는 추세를 보임.
- **의의**: RAG의 검색 단위를 "콘텐츠"에서 "추론 로직"으로 전환한 최초의 RL 기반 접근. KG 기반 RAG(KRAGEN, ArcRAG 등)와 달리 패턴 메모리를 외부 모듈로 분리해 재사용하는 구조가 차별점이다. 추론 집약적 도메인(법률·의료·금융 멀티홉 QA)으로의 적용 가능성이 열린다.
- **출처**: neurips.cc/virtual/2026/poster/152560 (snippet-verified: 5회 이상 독립 검색; arXiv ID 미확인; 직접 URL 접근 불가)

#### KR-2026-12-16-01 | 네이버 버드(Bird) — 에이전트N 로드맵의 소비자형 멀티서비스 AI 에이전트 정식 출시 (2026-12-16) [한국]

> **네이버 AI 에이전트 '버드(Bird)' 출시 — 검색·예약·구매·길찾기를 단일 대화 흐름으로 처리**
> 2026-12-16 정식 출시 · 네이버

- **회사/팀**: 네이버
- **목적**: 소비자(B2C) 대상 개인형 AI 에이전트 앱. 사용자가 자연어로 요청하면 에이전트가 Naver 서비스(검색·블로그·플레이스·쇼핑·예약·결제·지도·메일)를 조합해 작업을 완결하는 멀티서비스 에이전틱 RAG 플랫폼.
- **데이터 소스**: 네이버 Search·Blog·Place·Shopping 실시간 API 데이터; 외부 서비스는 격리 브라우저 환경으로 접근.
- **스택**: HyperCLOVA X 기반 프로덕트 네이티브 LLM(Product Native LLM) + 직접 Naver API 도구 호출 + OpenAI·Google AI 모델 태스크별 선택 활용. 소비자 앱(iOS·Android).
- **아키텍처 특이점**:
  - **API 직접 도구 호출(Direct API Tool Calling)**: 쇼핑·예약·결제는 네이버 자체 API를 직접 호출 — 웹 화면 스크래핑 방식 대비 속도 우위(네이버 자체 측정 일부 태스크 최대 8배 빠름). ※ 자체 측정·미독립 검증.
  - **격리 브라우저 접근**: 외부(비-네이버) 서비스는 별도 격리 브라우저 환경에서 처리.
  - **멀티모델 조합**: HyperCLOVA X + OpenAI + Google AI 멀티모델 조합. 태스크 특성에 따라 최적 모델 선택 — 모델 불가지론(model-agnostic) 에이전트 아키텍처.
  - **안전 설계**: AI 보안 취약점 레드티밍(Red-teaming) 완료 후 출시. AI Safety Center(전담 AI 안전 조직) 위험 평가. 결제·예약 최종 확정 시 사용자 승인 필수(Human-in-the-loop).
  - **에이전트N 로드맵 전개**: 네이버 AI탭(2026-06, 검색) → 쇼핑 AI 에이전트(2026-07, 커머스) → 버드(2026-12, 종합 소비자 에이전트)의 에이전트N 3단계 전개.
- **결과·교훈**: 2026-12-16 정식 출시. 만 19세 이상 네이버 회원 대상, 단계적 초대 방식으로 사용자 확대. 직접 API 도구 호출이 범용 웹 크롤링 기반 에이전트 대비 도메인 특화 서비스 연동에서 갖는 속도·정확도 우위를 시사. 멀티모델 조합으로 단일 LLM의 한계를 보완하는 프로덕션 패턴 채택 사례.
- **출처**: [머니투데이 — 네이버, AI 에이전트 '버드' 앱 출시](https://www.mt.co.kr/tech/2026/12/16/2026121608542431889) · [아시아경제](https://www.asiae.co.kr/article/2026121609332157977) · [byline.network](https://byline.network/2026/12/%EB%84%A4%EC%9D%B4%EB%B2%84-%EA%B0%9C%EC%9D%B8%ED%98%95-ai-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EB%B2%84%EB%93%9C-%EC%B6%9C%EC%8B%9C%EA%B2%80%EC%83%89%EB%B6%80%ED%84%B0/) · [navercorp.com 공식 보도자료](https://navercorp.com/media/pressReleasesDetail?seq=10035002) · [파이낸셜포스트](https://www.financialpost.co.kr/news/articleView.html?idxno=307113) · [서플](https://supple.kr/news/cmxpdvwj7s4zvvrxhlo59026i) · [네이트뉴스](https://m.news.nate.com/view/20261216n06636) · [뉴스1](https://www.news1.kr/it-science/internet-platform/6388261) · [데이터뉴스](https://www.datanews.co.kr/news/article.html?no=148213) · [글로벌이코노믹](https://www.g-enews.com/article/IT-Science/2026/12/202612161510238390638475ab2b_1) (2026-12-16 출시 · snippet-verified: mt.co.kr + asiae.co.kr + byline.network + navercorp.com + financialpost.co.kr + supple.kr + news.nate.com + news1.kr + datanews.co.kr + g-enews.com 10개 이상 독립 출처; 직접 URL 접근 불가)

## 이 도메인의 공통 패턴

1. **"Retrieval = tool"의 일반화**. vector search든 SQL이든 web이든, LLM이 호출할 수 있는 함수로 노출하는 게 표준. MCP가 이 표준의 wire format.
2. **하이브리드가 default**. dense + BM25 + reranker + (필요시) graph. 어느 한 retrieval만 쓰는 production은 거의 없다.
3. **MCP 서버화**가 사내 지식 통합의 기본 단위. Atlassian Rovo, Salesforce Hosted MCP가 GA. 사내에서도 "이 시스템에 MCP server를 만들자"가 첫 질문.
4. **메모리는 별도 인프라 컴포넌트**. Mem0·Letta·Anthropic memory tool 중 하나. 이걸 안 쓰고 conversation history만 쓰면 long-horizon task에서 무조건 무너진다.
5. **agentic search vs embedding search**는 use case 따라 선택. 코드는 agentic(grep) 우위, 문서는 embedding 우위.
6. **per-turn retrieval cap + confidence-based stopping**이 production 안정성의 분기점.
7. **Long context는 fallback, RAG는 default**. 비용·정확도 모두 RAG가 우위인 워크로드가 다수.

## 자주 보이는 실패 모드

towardsdatascience agentic RAG failure modes, tensoria.fr, promptql.io 종합:

- **Retrieval thrash** — 답을 못 찾고 비슷한 쿼리를 반복. 토큰 폭발. 해결: hard cap + duplicate query 감지 + confidence stop.
- **Tool storm** — 한 턴에 수십 개 tool을 부르는 폭주. 해결: per-turn tool call cap + budget.
- **Context bloat** — 중간 결과를 전부 컨텍스트에 쌓아 모델이 길을 잃음. 해결: filesystem-based MCP (Anthropic 패턴), observation summarization.
- **Semantic drift** — 반복 reformulation 중 원래 의도와 멀어짐. 해결: 매 iteration마다 원본 쿼리를 함께 보존.
- **Non-determinism** — 같은 입력에 다른 결과. evaluation·debugging이 매우 어려움. 해결: tracing(LangSmith·Helicone·Phoenix) + replay.
- **Multi-hop 가정 오류** — 사실 90%는 single lookup이면 충분한데 agentic을 깔아둔 경우. 해결: workload 분석 먼저, agentic은 multi-hop 비율 15%+ 일 때만.
- **Memory leak / unbounded** — Letta·Mem0 사용 시 archival memory가 무한히 누적. 해결: TTL·retention policy.
- **MCP 보안** — 잘못된 MCP server가 prompt injection 벡터. 해결: server allow-list, OAuth/identity 기반 접근 통제, Salesforce처럼 enterprise MCP registry로 정책 강제.
- **"agentic 만능주의"** — 비용 5~10배 들여서 정확도 5%p 개선하는 경우가 흔함. 해결: hybrid search + reranker로 먼저 baseline 끌어올린 뒤, 남는 hard query에만 agentic 적용.

## 참조 논문 (2026년 누적)

### arXiv 2603.07379 — SoK: Agentic RAG (2026-03)

- **논문**: *SoK: Agentic Retrieval-Augmented Generation (RAG): Taxonomy, Architectures, Evaluation, and Research Directions* (arXiv 2603.07379, 제출 2026-03-07)
- **핵심 기여**: Agentic RAG를 **유한 수평 부분 관측 마르코프 결정 과정(finite-horizon POMDP)**으로 형식화한 최초의 체계적 지식(SoK) 논문. 제어 정책과 상태 전이를 명시적으로 모델링.
- **분류 체계**: 에이전트 위상(단일 에이전트 RAG / 플래너-실행자 아키텍처 / 멀티 에이전트 RAG 시스템), 계획 전략, 검색 오케스트레이션, 메모리 패러다임, 툴 조정 메커니즘의 5축 분류.
- **주요 지적**: 빠른 산업 채택에도 불구하고 (1) 일관된 평가 방법론 부재, (2) 아키텍처 파편화, (3) 신뢰성 리스크 미해결이 세 가지 핵심 공백으로 남아 있음.
- **실무 시사점**: 이 도메인에서 이미 관찰되는 실패 모드(retrieval thrash·context bloat·multi-hop 가정 오류)를 POMDP 제어 문제로 재구성하면, per-turn cap·confidence-based stopping이 결국 정책 제약(policy constraint)임을 체계적으로 설명할 수 있다.
- **출처**: [arXiv 2603.07379](https://arxiv.org/abs/2603.07379)

#### KR-2026-12-10-01 | arXiv:2612.16400 — B-MEM: 신념 기반 절차적 지식 사용으로 에이전트 RAG 환각 차단 (2026-12-10) [한국]

> **"B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents"**
> arXiv:2612.16400 · cs.AI · 2026-12-10 제출
> Minsung Kim, Kyungjune Baek, Jangwon Suh, Hyunjung Shim (SNU Machine Intelligence Lab, 서울대학교·연세대학교)

- **문제**: 기존 RAG 에이전트가 절차적 지식(how-to 스킬)을 검색할 때 컨텍스트에 직접 주입(direct injection)하면 에이전트가 현재 상태에서 불필요하거나 실행 불가능한 절차를 수행하는 오류 발생. 환경 상태와 무관하게 검색된 절차를 맹목적으로 따르는 "절차 추종 오류(procedural hallucination)" 문제.
- **방법**: 신념(belief) 상태를 기반으로 검색된 스킬을 평가·적응하는 B-MEM(Belief-grounded Memory) 프레임워크 제안. 에이전트가 현재 환경 상태(belief)에 대한 추론을 거쳐 검색된 절차적 지식의 적용 가능성을 판단 후 실행.
- **스택**: B-MEM 프레임워크 (신념 상태 기반 절차적 지식 평가 + 적응형 RAG). ALFWorld(텍스트 기반 가정 환경) + WebShop(웹 쇼핑 에이전트) 평가.
- **결과**:
  - ALFWorld: **98.8%** 성공률
  - WebShop: **90.3** 점수
  - ※ 모든 수치는 저자 자체 평가이며 독립 재현 미확인.
- **코드**: [github.com/kms0805/B-Mem](https://github.com/kms0805/B-Mem) (공개)
- **의의**: "RAG에서 검색된 지식을 에이전트가 현재 상태 맥락에서 비판적으로 평가해야 한다"는 에이전트 RAG 설계 원칙을 제안. 환경 인식 없는 직접 주입 RAG의 한계를 극복하는 신념 상태 기반 접근. SNU·연세대 한국 연구팀이 에이전틱 RAG 핵심 문제를 정의하고 평가 프레임워크를 공개한 사례.
- **출처**: [arXiv:2612.16400 — B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400) · [arXiv HTML](https://arxiv.org/html/2612.16400) · [GitHub kms0805/B-Mem](https://github.com/kms0805/B-Mem) · [HuggingFace Papers](https://huggingface.co/papers/2612.16400) · [ArXivSignals](https://arxivsignals.io/papers/2612.16400) · [aipapers.ai](https://aipapers.ai) (2026-12-10 제출 · cs.AI · snippet-verified: arxiv.org/abs/2612.16400 + arxiv.org/html/2612.16400 + github.com/kms0805/B-Mem + huggingface.co/papers/2612.16400 + arxivsignals.io + aipapers.ai 6개 이상 독립 출처; 직접 URL 접근 불가)

#### GL-2026-12-17-01 | arXiv:2612.11788 — REMEDY-RAG: 에이전틱 RAG에서 유익한 워크플로우만 발굴·검증·조립 (ACL 2026)

> **"Not Every Workflow Helps: Discover, Verify, and Assemble Workflows for Agentic RAG"**
> arXiv:2612.11788 · cs.CL · ACL 2026 long paper (aclanthology.org/2026.acl-long.1562)
> 발표: ACL 2026 (long paper, snippet-verified)

- **문제**: 에이전틱 RAG 워크플로우(다단계 검색·재작성·재랭킹 조합)가 모든 쿼리에 성능 향상을 보장하지 않음. 불필요하거나 역효과를 내는 워크플로우를 무분별하게 적용하면 오히려 정확도 하락 및 계산 비용 급증.
- **방법**: **REMEDY-RAG** — 발굴(Discover)·검증(Verify)·조립(Assemble) 3단계로 워크플로우를 선택적으로 적용. 정책 훈련(policy training) 없이도 작동하며, 근거 조건부 허가(evidence-conditioned admission) 메커니즘이 글로벌 이득 검증 이후에도 추가적 가치를 제공.
- **스택**: 에이전틱 RAG 워크플로우 프레임워크(Discover·Verify·Assemble), 5개 일반 도메인 벤치마크 평가. 비교 대상: SkillGen-RAG, CW-GRPO 등.
- **결과** (저자 자체 평가, 독립 재현 미확인):
  - **50.8 macro F1 / 46.3 macro EM** (executor frozen 조건)
  - **SkillGen-RAG 대비 3.3 macro F1 포인트 향상** (5개 일반 도메인 벤치마크 평균)
  - **80.1% GPU 시간 절감** vs CW-GRPO (27.8 GPU-hours vs 139.8 GPU-hours)
- **의의**: "모든 워크플로우를 적용하는 것이 최선이 아니다"라는 반직관적 사실을 실증. 에이전틱 RAG 설계에서 워크플로우 선택성(selectivity)이 성능과 비용 모두에 결정적임을 ACL 2026 long paper로 공식화. 정책 훈련 없이도 워크플로우 발굴·검증이 가능함을 보여주는 경량 접근법.
- **출처**: [arXiv:2612.11788 — Not Every Workflow Helps](https://arxiv.org/abs/2612.11788) · [ACL Anthology 2026.acl-long.1562](https://aclanthology.org/2026.acl-long.1562) (ACL 2026 long paper · snippet-verified: arxiv.org/abs/2612.11788 + aclanthology.org/2026.acl-long.1562 2개 이상 독립 출처; 직접 URL 접근 불가)

#### KR-2026-12-12-01 | arXiv:2611.35619 — MARO: 한국 지역 정책 보고서 멀티에이전트 RAG QA 및 평가 프로토콜 민감성 (2026-11-26) [한국]

> **"MARO: Multi-Agent Retrieval-Augmented Question Answering over Korean Policy Reports and Its Protocol-Sensitive Evaluation"**
> arXiv:2611.35619 · cs.CL · cs.AI · 2026-11-26 제출
> Saksonita Khoeurn, In Hwan Oh, Sovandara Chhoun, Phannet Pov, Wan-Sup Cho (충북대학교, 청주)

- **목적**: 국내 지자체·공공기관 발간 정책 연구보고서 245개를 대상으로, 근거 인용 가능한 멀티에이전트 RAG QA 시스템 구축 및 평가 프로토콜 민감성 연구.
- **배경**: 한국어 지역 정책 보고서를 대상으로 한 유형화된 질문·황금 근거·무응답 항목을 포함한 벤치마크가 존재하지 않는 공백에서 출발.
- **스택**: 5-에이전트 RAG 시스템(MARO). BGE-M3 임베딩(1,024차원) + bge-reranker-v2-m3 리랭커(top-8 청크). 142,595 벡터 인덱스. 비교: vanilla RAG, LightRAG, MARO 단순화 변형.
- **평가**: 100개 전문가 검토 질문(10개 무응답 포함). 평가 프로토콜(채점 방식·생성기 조합)에 따라 정확도 우위가 달라지는 "프로토콜 민감성(protocol sensitivity)" 현상 확인.
- **결과**:
  - MARO 답변은 vanilla RAG 대비 완성도(completeness) 우위
  - 그러나 정확도 우위는 평가 프로토콜·생성기 조합에 따라 비일관적
  - MARO 단순화 변형 대비 최소 **3.4배** 모델 호출 증가
  - ※ 모든 수치는 저자 자체 평가이며 독립 재현 미확인
- **의의**: 공공·정책 도메인 RAG에서 단순 의미 유사도 검색의 한계를 5-에이전트 협력 구조로 극복하려는 접근. 평가 프로토콜(채점 방식)이 RAG 시스템의 성능 비교 결과에 결정적 영향을 미친다는 실증적 경고 — RAG 벤치마크 설계의 중요성을 재확인. 한국어 정책 보고서 도메인의 RAG 적용 체계적 연구(충북대 주도). 한국어 RAG에서 BGE-M3 멀티링구얼 임베딩의 현장 적용 사례.
- **출처**: [arXiv:2611.35619 — MARO: Multi-Agent Retrieval-Augmented Question Answering over Korean Policy Reports](https://arxiv.org/abs/2611.35619) · [arXiv HTML](https://arxiv.org/html/2611.35619) · [ArXivSignals](https://arxivsignals.io/papers/2611.35619) · [readsearch.ai](https://readsearch.ai/paper/arxiv/2611.35619v1) · [DevFeed](https://devfeed.tech/articles/maro-multi-agent-retrieval-augmented-question-answering-over-korean-policy-reports-and-its-protocol-sensitive-evaluation-160741) · [SyncAI.news](https://syncai.news/article/maro-multi-agent-retrieval-augmented-question-answering-over-korean-policy-repor-0f4d62) · [SearchArXiv](https://searcharxiv.org/abs/2611.35619) · [ArXivLens](https://arxivlens.com/paperview/details/maro-multi-agent-retrieval-augmented-question-answering-over-korean-policy-reports-and-its-protocol-sensitive-evaluation-8cfe35ec66301287) (2026-11-26 제출 · cs.CL · cs.AI · snippet-verified: arxiv.org + arcxiv.org + arxivsignals.io + readsearch.ai + devfeed.tech + syncai.news + searcharxiv.org + arxivlens.com 8개 이상 독립 출처; 직접 URL 접근 불가)

#### KR-2026-12-18-01 | 솔트룩스 × KT 이음큐브 — 공공 AI 에이전트 RAG+MCP 연동 운영 (2026-12-16) [한국 사례]

> **솔트룩스(Saltlux), KT 이음큐브의 공공 AI 에이전트 컴포넌트 개발·운영**
> 출처: ZDNet Korea, EPNC(테크월드), 인공지능신문, 디지털투데이 외 (2026-12-16 보도)

- **회사/팀**: 솔트룩스(Saltlux) — 국내 AI 솔루션 기업. KT 이음큐브(정부 'AI 컴퓨팅 센터' 사업) 협력사로서 공공 AI 에이전트 컴포넌트를 개발·운영.
- **목적**: 행정·공공 데이터를 AI 에이전트로 연결하는 '모두의 AI' 국가 이니셔티브의 에이전트 서비스 구현. 국민비서 민원상담, 혜택알리미, 나라장터 입찰공고 검색 및 제안요청서 요약 세 가지 서비스 제공.
- **데이터 소스**: 공공기관 비정형 문서(공문·보고서·입찰공고 등), 나라장터 입찰 DB, 국민 대상 복지·행정 서비스 데이터.
- **스택**: 도큐먼트 스튜디오(비정형 문서 구조화) + 날리지 스튜디오(의미·관계 그래프 구축) + 에이전트 스튜디오(업무시스템 MCP 연계) + 루시아 온(내부망 AI 어플라이언스). MCP 프로토콜로 공공기관 업무시스템과 AI 에이전트를 연결.
- **아키텍처 특이점**: 비정형 공공 문서를 구조화하는 "도큐먼트 스튜디오" → 의미·관계 추출하는 "날리지 스튜디오" → MCP 기반 업무시스템 연계 "에이전트 스튜디오"의 3단계 RAG 파이프라인. 내부망 환경에서도 운영 가능한 온프레미스 어플라이언스(루시아 온) 병행 제공. 2027년부터 공공 AI 에이전트 서비스 확대 예정.
- **결과·교훈**: KT 이음큐브 플랫폼 내 공공 AI 에이전트 서비스 운영 중. 비정형 공공 문서 처리와 MCP 기반 기관 시스템 연결을 통합한 한국 공공부문 RAG+에이전트 아키텍처 사례. 데이터 주권·보안 요건이 강한 공공 도메인에서 온프레미스 어플라이언스와 클라우드 에이전트 플랫폼을 병행하는 하이브리드 운영 모델이 실용적임을 시사.
- **출처**: ZDNet Korea · EPNC(테크월드) · MSN · 인공지능신문 · 디지털투데이 · 네이트뉴스 · 한스경제 · ziksir.com (2026-12-16 보도 · snippet-verified: ZDNet Korea + EPNC/테크월드 + MSN + 인공지능신문 + 디지털투데이 + 네이트뉴스 + 한스경제 + ziksir.com 8개 이상 독립 출처; 직접 URL 접근 불가)

#### KR-2026-12-19-01 | 카카오 컨소시엄 — '톡톡박사' 전국민 AI 에이전트 (2026-12-14/15 출시) [한국 사례]

> **카카오 컨소시엄, 카카오톡 기반 전국민 대상 AI 에이전트 서비스 '톡톡박사' 출시**
> 출처: kakaocorp.com 공식 보도자료, ZDNet Korea, 파이낸셜뉴스, 비즈워치 외 (2026-12-14/15 보도)

- **회사/팀**: 카카오 컨소시엄 — 카카오(카나나) + LG AI연구원(엑사원) + LG유플러스 등 15개 파트너. 과학기술정보통신부 '모두의 AI' 사업자로 선정.
- **목적**: 5000만 카카오톡 이용자를 기반으로 한 전국민 대상 B2C AI 에이전트 서비스. 별도 앱 설치 없이 카카오톡에서 일상 생활·공공 서비스 에이전트 기능 제공.
- **데이터 소스 / API 연동**: ① 공공기관 연계 — 행정안전부 등 4개 기관(재난문자·정부 혜택·공공시설 예약·전자증명서 120종·국민연금 조회·공공시설 예약) + 코레일(KTX 조회·예매). ② 민간 에이전트 — 루닛(건강 상담·의약품 정보)·삼쩜삼(연말정산·세금 환급)·원더풀플랫폼(돌봄). ③ 카카오 생태계 도구 — 카카오맵·카카오 선물하기·카카오 예약 직접 호출.
- **스택**: 카카오 카나나(Kanana) 기반 프로덕트 네이티브 LLM + LG AI연구원 엑사원(EXAONE) + 카카오 도구 직접 API 호출(Kakao Tools) + 국민비서 등 공공 API 연계. 카카오톡 친구·채팅·더보기 탭 및 PC 웹 멀티채널. 2027-02부터 LG유플러스 전화 연동, LG전자 스마트TV 앱 예정.
- **아키텍처 특이점**: "말하면 끝까지 해낸다"는 실행형 에이전트 지향 — 단순 질의응답이 아닌 열차 예매·증명서 발급 등 태스크를 대행하는 방식. 국산 AI 모델 2종(카나나+엑사원) 협력 아키텍처. 카카오 생태계 도구(카카오맵·선물하기·예약) 직접 호출로 서드파티 의존 없이 쇼핑·예약·결제 처리. 2027년부터 국산 AI 반도체 단계적 도입 계획.
- **결과·교훈**: 2026-12-15 정식 운영 개시. 대형 메신저 플랫폼(카카오톡 5000만 이용자)을 AI 에이전트 채널로 직접 전환한 한국 최대 규모 소비자형 AI 에이전트 출시 사례. 생태계 도구 통합(카나나·카카오 생태계)이 경쟁 차별점. SKT 에이닷올·KT 이음큐브와 함께 '모두의 AI' 3파전 구도 형성.
- **출처**: [kakaocorp.com 공식 보도자료](https://www.kakaocorp.com/page/detail/12228) · [ZDNet Korea — 정신아 "말하면 끝까지 해낸다"](https://zdnet.co.kr/view/?no=20261214161503) · [파이낸셜뉴스](https://www.fnnews.com/news/202612141146545768) · [비즈워치](https://news.bizwatch.co.kr/article/mobile/2026/12/14/0016) · [inews24](https://inews24.com/view/2037033) · [MTN](https://news.mtn.co.kr/article/2026121415363422134) · [viva100](https://viva100.com/article/20261214500938) · [byline.network](https://byline.network/2026/12/2-504/) · [wikitree](https://www.wikitree.co.kr/articles/1183186) · [한국센터뉴스](https://www.koreancenter.or.kr/news/articleView.html?idxno=1453848) (2026-12-14/15 출시 · snippet-verified: kakaocorp.com + zdnet.co.kr + fnnews.com + news.bizwatch.co.kr + inews24.com + news.mtn.co.kr + viva100.com + byline.network + wikitree.co.kr + koreancenter.or.kr 10개 이상 독립 출처; 직접 URL 접근 불가)

#### GL-2026-12-19-01 | arXiv:2612.27248 — Compile-on-Read vs Compile-on-Write: 에이전틱 검색을 위한 하이브리드 컨텍스트 그래프 (KDD Agent4IR 2026)

> **"Compile-on-Read or Compile-on-Write? A Hybrid Context Graph for Agentic Retrieval"**
> arXiv:2612.27248 · cs.AI · cs.IR · KDD Agent4IR 2026 Workshop (accepted)
> Arun Menon, Jitesh Chandra Mishra, Himanshu Gupta (PayPal — Engram 시스템 운영)
> ※ arXiv 초록 페이지 제출일 표기(2026-10-27)와 arXiv ID(2612) 간 불일치 확인됨 — ID 기준 2026-12 제출로 판단; 직접 접근 불가로 최종 확인 미완

- **문제**: 에이전트 메모리·지식 그래프를 설계할 때 "도착하는 이벤트를 즉시 합성해 그래프로 저장(Compile-on-Write)" vs "원문 이벤트를 그대로 유지하고 검색 시점에 합성(Compile-on-Read)" 중 어느 방식이 적합한가. 두 방식 모두 단독으로는 한계가 있음.
- **방법**: 두 방식을 **대립 선택지가 아닌 계층(layers)**으로 재정의. **Engram** 하이브리드 프레임워크 제안 — ① 불변 이벤트 원장(immutable event ledger): 원문 이벤트를 변경 없이 보존, ② 재생성 가능 그래프 프로젝션(regenerable graph projection): 원장에서 언제든 재생성 가능. 출처 보존(provenance-preserving) 그래프 스키마 + 모순 인식 검색 레이어(contradiction-aware retrieval: 충돌하는 신념을 병합하지 않고 유지).
- **스택**: Engram 하이브리드 컨텍스트 그래프 (불변 원장 + 재생성 그래프). PayPal 에이전트 플랫폼에 프로덕션 배포. Memory Retention Pack 벤치마크로 평가.
- **결과** (snippet-verified 범위 내 — 구체적 수치 직접 접근 미확인):
  - 피어 그래프 기반 메모리 시스템 대비 검색 품질·근거 연결·지식 업데이트 정확도에서 개선 보고 (저자 자체 평가)
- **의의**: 에이전트 메모리 시스템에서 "COR vs COW"를 이분법이 아닌 레이어로 처리하는 설계 원칙 제시. PayPal 프로덕션 에이전트 플랫폼 배포 사례라는 실증적 맥락. 모순 신념을 병합하지 않고 유지하는 검색 레이어는 금융·규제 도메인처럼 충돌 정보가 공존하는 환경에서 중요한 설계 패턴.
- **출처**: [arXiv:2612.27248 — Compile-on-Read or Compile-on-Write?](https://arxiv.org/abs/2612.27248) · [arXiv HTML](https://arxiv.org/html/2612.27248) · [arXiv PDF](https://arxiv.org/pdf/2612.27248) · [AI Wiki (Equal Experts)](https://aiwiki.equalexperts.ai/entries/compile-on-read-or-compile-on-write-a-hybrid-context-graph-f) · [ArXivSignals](https://arxivsignals.io/papers/2612.27248) · [AGI Hunt — PayPal Engram](https://agihunt.info/en/p/1a28806500fe67ff76976cf337f) (KDD Agent4IR 2026 · snippet-verified: arxiv.org/abs/2612.27248 + arxiv.org/html/2612.27248 + arxiv.org/pdf/2612.27248 + aiwiki.equalexperts.ai + arxivsignals.io + agihunt.info 6개 이상 독립 출처; 직접 URL 접근 불가)

#### GL-2026-12-19-02 | arXiv:2612.27276 — Reflect and Retrieve: 반성 에이전트 기반 멀티모달 에이전틱 검색 (cs.IR, AWS)

> **"Reflect and Retrieve: Multimodal Agentic Retrieval with Reflection and Query Agents for Document Search"**
> arXiv:2612.27276 · cs.IR · 2026-12 (listing: 2026-12-18 cs.AI 배치)
> Tryambak Gangopadhyay 외 5인 (Amazon Web Services)
> ※ arXiv 초록 페이지 제출일(2026-10-29)과 arXiv ID(2612) 간 불일치 확인됨 — ID 기준 2026-12 제출로 판단; 직접 접근 불가로 최종 확인 미완

- **문제**: 시각적으로 풍부한 문서(PDF, 슬라이드 등)에서 멀티모달 RAG가 한 번의 검색으로 증거를 찾지 못하는 경우, 단순 반복 검색만으로는 부족 — 어떤 증거가 부족한지를 시각적으로 추론해 추가 검색 방향을 결정해야 함.
- **방법**: **Reflect and Retrieve** 프레임워크 — ① **Query Agent**: 초기 검색 전 쿼리 재작성·분해, ② **Reflection Agent**: 멀티모달 LLM으로 검색된 페이지 이미지를 시각적으로 추론하고, 증거 충분성 판단 → 부족하면 오케스트레이터가 타겟 추가 검색 발동. 최적 임베딩 전략·VLM은 사전 평가로 선정.
- **스택**: Query Agent + Reflection Agent (멀티모달 LLM 기반) + 반복 검색 도구. MMDocIR·ViDoRe V3 벤치마크.
- **결과** (저자 자체 평가, 독립 재현 미확인):
  - **MMDocIR** Recall@N: 0.628 → **0.663** (+5.6%)
  - **ViDoRe V3** Recall@N: 0.566 → **0.644** (+13.8%)
  - Reflection Agent가 두 벤치마크 모든 추론 모델에서 단일 단계 검색을 능가한 유일한 구성
- **의의**: "한 번에 완벽한 검색" 대신 "불충분하면 시각적으로 추론해 재검색"이라는 에이전틱 멀티모달 RAG 패턴을 구체화. 실제 비즈니스 문서(PDF·슬라이드)에서의 복잡 질의에 적합. Amazon(AWS) 소속 연구팀이 프로덕션 문서 검색 문제로 Reflection Agent 접근을 제안한 사례.
- **출처**: [arXiv:2612.27276 — Reflect and Retrieve](https://arxiv.org/abs/2612.27276) · [arXiv HTML](https://arxiv.org/html/2612.27276) · [arXiv PDF](https://arxiv.org/pdf/2612.27276) · [arcxiv.org](https://arcxiv.org/abs/2612.27276) · [ArXivSignals](https://arxivsignals.io/papers/2612.27276) · [SyncAI.news](https://syncai.news/article/reflect-and-retrieve-multimodal-agentic-retrieval-with-reflection-and-query-agen-eaeba8) (cs.IR · snippet-verified: arxiv.org/abs/2612.27276 + arxiv.org/html/2612.27276 + arxiv.org/pdf/2612.27276 + arcxiv.org + arxivsignals.io + syncai.news 6개 이상 독립 출처; 직접 URL 접근 불가)

#### KR-2026-11-20-02 | LG AI연구원 — 기업용 컴퓨터 사용 에이전트(CUA) + 경험 기반 RAG(Experiential RAG): 데스크톱 작업 이력 기반 에이전틱 자동화 (2026-11-20) [한국 사례]

> **LG AI연구원 미국 앤아버 센터, 기업용 CUA(Computer Use Agent) 초기 버전 공개 — 경험 기반 RAG 적용**
> 출처: 뉴스핌, 네이트뉴스 (2026-11-20 보도)

- **회사/팀**: LG AI연구원 (LG AI Research) 미국 미시간주 앤아버 센터. 엑사원(EXAONE) 기반 AI 에이전트 연구팀.
- **목적**: 사람 대신 컴퓨터를 직접 조작해 반복 업무를 자동화하는 기업용 컴퓨터 사용 에이전트(CUA: Computer Use Agent) 구축. 계획(Plan)부터 실행(Execute), 결과 검증(Verify)까지 수행하는 자율 에이전트 시스템.
- **데이터 소스**: 데스크톱 환경에서 수행된 작업 이력(task history) — 경험 기반 검색증강생성(Experiential RAG)의 검색 코퍼스로 활용. 이전 작업 완료 패턴을 검색해 현재 작업 처리에 참조.
- **스택**: LG AI연구원 자체 모델 엑사원(EXAONE) + 경험 기반 RAG(Experiential RAG, 작업 이력 검색) + Planner(작업 계획 수립) + Actor(실제 작업 수행) + Action Checker(실행 결과 검증) 3-모듈 통합 시스템. 작업 기록·메모리·외부 도구 활용 기능 결합.
- **아키텍처 특이점**: 일반적인 문서 RAG와 달리, **과거 에이전트 작업 이력을 검색 코퍼스**로 삼아 "유사한 과거 작업 → 현재 작업 패턴 참조"하는 Experiential RAG 적용. Planner → Actor → Action Checker의 3단계 루프로 에이전트 실행 오류를 단계별 검증. 미국 앤아버 센터가 초기 버전 구축 후 고도화 중.
- **결과·교훈**: 기업용 CUA 초기 버전 완성 발표. 성능 수치 미공개. 향후 LG CNS 기업 솔루션(에이전틱웍스)과의 연계 계획. 경험 기반 RAG는 반복적 업무 자동화 에이전트에서 "도메인 지식 대신 작업 이력"을 검색 소스로 삼는 새로운 RAG 적용 패턴을 보여줌 — 특히 GUI 자동화·RPA 대체 에이전트에 적합.
- **출처**: [뉴스핌 — LG, 사람 대신 컴퓨터 다루는 AI 개발…업무 자동화 본격화](https://www.newspim.com/news/view/20261120000461) · [네이트뉴스](https://m.news.nate.com/view/20261120n11565) (2026-11-20 보도 · snippet-verified: newspim.com + nate.com 2개 이상 독립 출처; 직접 URL 접근 불가)

#### GL-2026-12-22-01 | arXiv:2612.37492 — HAT-RAG: 산업 지식 QA를 위한 계층적 에이전틱 RAG 프레임워크 (cs.MA, 2026-12-22)

> **"HAT-RAG: Hierarchical Agentic RAG for Industrial Knowledge QA"**
> arXiv:2612.37492 · cs.MA · 2026-12-22
> Hanqi Su, Chenrui Fan, Jay Lee (소속 미확인)

- **회사/팀**: Hanqi Su, Chenrui Fan, Jay Lee (소속 미확인)
- **목적**: 비구조적 산업 문서에서 신뢰 가능한 지식 질의응답. 추가 파인튜닝 없이 도메인 특화 산업 문서 QA 성능 향상.
- **데이터 소스**: IndustrialQA (50개 산업 문서, 550개 질문), BioPrintQA (200개 바이오프린팅 논문, 421개 질문)
- **스택**: 4개 전문 에이전트 협력 아키텍처 — Extractor(문서 구조화+메타데이터 추출)·Parser(쿼리 해석)·Finder(정보 위치 특정)·Researcher(증거 기반 답변 작성). 추가 파인튜닝 불필요.
- **아키텍처 특이점**: 단일 RAG 파이프라인 대신 역할이 분리된 4개 전문 에이전트가 계층적으로 협력. Extractor가 문서 구조와 메타데이터를 먼저 추출하고, Parser가 질의를 의미 단위로 분해, Finder가 관련 위치를 특정, Researcher가 증거 기반 최종 답변 생성. 일반 목적 LLM을 파인튜닝 없이 에이전트 역할 분화만으로 도메인 특화 성능 달성. 기존 RAG 대비 추가 계산 비용 발생은 단점.
- **결과·교훈**:
  - IndustrialQA: 정확도 96.00%, 정밀도 97.06% (550개 질문, 저자 보고)
  - BioPrintQA: 정확도 87.65%, 정밀도 92.25% (421개 질문, 저자 보고)
  - 모든 베이스라인 대비 성능 우위 보고 (저자 자체 평가, 독립 재현 미확인)
  - 에이전틱 역할 분화(계층 구조)가 비구조적 산업 문서 QA에서 단일 RAG 대비 유효함을 실증
- **출처**: [arXiv:2612.37492 — HAT-RAG](https://arxiv.org/abs/2612.37492) · [arcxiv.org](https://arcxiv.org/abs/2612.37492) · [ArXivSignals](https://arxivsignals.io/papers/2612.37492) · [GitHub — JyiHUO/arxiv_daily_recommendation_system](https://github.com/JyiHUO/arxiv_daily_recommendation_system/releases/tag/2612.37492) · [sinoxiv.napstic.cn](https://sinoxiv.napstic.cn/article/26649382) · [hypepaper.app](https://hypepaper.app/papers/91aaeed5) (cs.MA · snippet-verified: arxiv.org/abs/2612.37492 + arcxiv.org + arxivsignals.io + github.com/JyiHUO + sinoxiv.napstic.cn + hypepaper.app 6개 이상 독립 출처; 직접 URL 접근 불가)

#### GL-2026-12-23-02 | arXiv:2612.39079 — RM³CHM: 인과적 하이퍼그래프 메모리 기반 자기진화 멀티모달·다국어 에이전틱 RAG (2026-12-23) [cs.IR]

> **"Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG"**
> arXiv:2612.39079 · cs.IR · 2026-12-23
> Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, Noel O'Connor

- **회사/팀**: Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, Noel O'Connor (소속 미확인)
- **목적**: 저자원(low-resource) 언어를 포함한 멀티모달·다국어 환경에서 에이전틱 RAG의 자기진화(self-evolving) 능력을 갖춘 메모리 아키텍처 RM³CHM 제안.
- **데이터 소스**: 멀티모달(텍스트+이미지)·다국어(저자원 언어 포함) 벤치마크 대상.
- **스택**: RM³CHM — 인과적 하이퍼그래프 메모리(Causal Hypergraph Memory). Self-RAG, CRAG(Corrective RAG) 계열 대비 성능 향상 보고. GitHub: JyiHUO/RM3CHM.
- **아키텍처 특이점**: 기존 에이전틱 RAG 메모리 구조(단순 벡터 저장 또는 선형 메모리)와 달리, **하이퍼그래프(hypergraph) 구조**로 멀티 엔티티 간 인과 관계를 표현. 이미지·텍스트 등 이기종(heterogeneous) 모달리티 정보를 하나의 통합 인과 그래프에 저장하고, 에이전트가 새 정보를 획득할 때 메모리 그래프를 자기진화적으로 갱신(self-evolving). 저자원 언어 환경에서도 인과 관계 추론이 가능하도록 설계. Self-RAG/CRAG 계열 대비 멀티모달·다국어 처리에서 추가 성능 달성.
- **결과·교훈**:
  - Self-RAG, CRAG 대비 성능 향상 보고 (저자 자체 평가, 독립 재현 미확인)
  - 저자원 언어를 포함한 다국어 멀티모달 에이전틱 RAG에서 인과적 하이퍼그래프 메모리의 유효성 실증
  - 에이전틱 RAG 메모리 설계에서 단순 벡터 메모리 대신 인과 관계 그래프 활용이 멀티모달·다국어 처리 품질 향상에 기여함을 시사.
- **출처**: [arXiv:2612.39079 — Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG](https://arxiv.org/abs/2612.39079) · [arXiv PDF](https://arxiv.org/pdf/2612.39079) · [arXiv HTML](https://arxiv.org/html/2612.39079) · [arcxiv.org](https://arcxiv.org/abs/2612.39079) · [ArXivSignals](https://arxivsignals.io/papers/2612.39079) · [readsearch.ai](https://readsearch.ai/paper/arxiv/2612.39079) · [GitHub JyiHUO](https://github.com/JyiHUO) (2026-12-23 제출 · cs.IR · snippet-verified: 7개 이상 독립 출처; 직접 URL 접근 불가)
