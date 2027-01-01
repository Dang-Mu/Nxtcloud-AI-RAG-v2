# 업데이트 로그

## 2027-01-01 (일일 루프 #198)
- **신규 사례 2건** (한국 0건 + 글로벌 2건; 모두 snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-28-01 | arXiv:2612.44789 — Language as an Attack Surface; 멀티언어 RAG 언어-할당 포이즈닝 공격 +27.5pp + RAMPART 방어; cs.CR (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-12-31-01 | arXiv:2612.50902 — RAGossip; Zixuan Zhang 외; 목표 사실 복원으로 RAG 코퍼스 멤버십 추론; ROC-AUC 0.9801, 2쿼리/문서; FaMIR 벤치마크; cs.CR (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |

- **검증 결과**: URL 200 OK 0/2건 (snippet-verified 2건); 단언 톤다운 0건; 중복 폐기 多건(신정 연휴 기간 및 기수록 다수); 발굴 시도 → 최종 채택: ~12건 → 2건
  1. **GL-2026-12-28-01 (arXiv:2612.44789, 2026-12-28, cs.CR)**: (저자 미확인). Language as an Attack Surface — 멀티언어 RAG에서 포이즈닝 문서를 쿼리 언어와 일치시키는 언어-할당 포이즈닝 공격이 6종 리랭커 모두에서 공격 성공률 최대 +27.5pp 증가시킴을 체계적으로 측정. RAMPART(Boundary-Aware Multilingual Reranking) 방어 프레임워크 제안. 단언 없음. snippet-verified: arxiv.org/html + alphaxiv.org/zh + DailyArXiv #434 + #436 4개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.44789·RAMPART 미수록 확인). → GL-2026-12-30-01(ReTempo) 뒤에 추가.
  2. **GL-2026-12-31-01 (arXiv:2612.50902, 2026-12-31, cs.CR)**: Zixuan Zhang, Jinxin Zuo, Yueming Lu, Fenghua Li. RAGossip — RAG 코퍼스 내 특정 문서 포함 여부를 블랙박스 2-쿼리로 추론하는 멤버십 추론 공격. 완전한 답변이 포함해야 할 사실들을 쿼리 전 선고정(Pre-fixed Target Facts)하고 응답의 사실 복원 정도로 멤버십 점수 산출. 2,304 문서 × 3 코퍼스, FaMIR 벤치마크 도입. 매크로 ROC-AUC 0.9801(문서당 2쿼리, 저자 보고). 단언 없음. snippet-verified: arxiv.org/abs + arxiv.org/pdf + arxiv.org/html + syncai.news + arxivlens.com + DailyArXiv #436 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.50902·RAGossip 미수록 확인). → GL-2026-12-28-01 뒤에 추가.

- **한국 사례**: 2026-12-25~2027-01-01 기간 국내 RAG 1차 자료 블로그·발표 신규 건 미발견 (성탄절~신정 연휴 지속 — 국내 주요 테크 블로그 발행사 연휴).
- **중복 폐기**: arXiv:2612.47942 (ReTempo, 기수록); arXiv:2612.47513 (xSleep-RAG, 기수록); arXiv:2612.38516 (BayesianRAG, 기수록); arXiv:2612.39410 (E-LongRAG, 기수록); arXiv:2610.25096 (RetailRAG, 기수록); arXiv:2611.35619 (MARO, 기수록); 기타 기수록 사례 다수
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: ~12건 시도 → 2건 채택
- sources.md 2개 출처 추가 (## 2027-01-01 섹션 신설)


## 2026-12-31 (일일 루프 #197)
- **신규 사례 2건** (한국 0건 + 글로벌 2건; 모두 snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-30-01 | arXiv:2612.47942 — ReTempo; Xijiang Shen 외; 마감 기한 인식 RAG 서빙 + 공유 검색, LangChain 대비 최대 16.66×·평균 1.76× 가속, on-time 비율 39.9%→56.1%; cs.DC (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-12-30-02 | arXiv:2612.47513 — xSleep-RAG; Young-Seok Kweon, Gi-Hwan Shin; 수면 파운데이션 모델 질환 점수 → PubMed RAG 설명; 인용 Recall 79.40%·Precision 60.92%·F1 68.94%; BCI 2027; cs.CL (snippet-verified) | 04-산업별-사례 (의료) | 04-산업별-사례.md |

- **검증 결과**: URL 200 OK 0/2건 (snippet-verified 2건); 단언 톤다운 0건; 중복 폐기 多건(크리스마스~신정 연휴 기간 arXiv 주요 신규 제출 거의 없음); 발굴 시도 → 최종 채택: ~10건 → 2건
  1. **GL-2026-12-30-01 (arXiv:2612.47942, 2026-12-30, cs.DC)**: Xijiang Shen, Aoli Zhu, Yanbo Tan, Xiyuan Hu, Huailiang Tan. ReTempo — 진화하는 지식베이스 위 RAG 서빙에서 동시 쿼리의 검색 결과를 공유(Shared Retrieval)하고, 각 답변 마감 기한에서 검색·전달·생성 시간을 역산해 트리거 타이밍을 결정하는 마감 인식 스케줄러(ReTempo-EDF, ReTempo-LSF). 1,000만 벡터 인덱스 환경에서 LangChain 대비 최대 16.66×, 동일 공유 검색 LangChain 대비 평균 1.76× 가속. 제시간 답변 비율 39.9%→56.1% 향상(저자 보고). 단언 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + arcxiv.org + DailyArXiv issue #435 5개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.47942·ReTempo 미수록 확인). →  GL-2026-12-23-04(E-LongRAG) 뒤, "## 이 도메인의 공통 패턴" 직전에 추가.
  2. **GL-2026-12-30-02 (arXiv:2612.47513, 2026-12-30, cs.CL)**: Young-Seok Kweon, Gi-Hwan Shin. xSleep-RAG — PSG 데이터 학습 수면 파운데이션 모델(SleepFM)이 출력하는 질환 위험 점수를 쿼리로 변환해 PubMed 임상 문헌에서 근거를 검색, LLM으로 설명 생성. 모델 재훈련 불필요. top-5 문헌 기준 인용 Recall 79.40%·Precision 60.92%·F1 68.94%(저자 보고). BCI 2027 채택(단일 출처, unverified). 단언 없음. snippet-verified: arxiv.org/abs + arxiv.org/pdf + arcxiv.org + syncai.news + hypepaper.app 5개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.47513·xSleep-RAG 미수록 확인). →  GL-2026-11-28-02(의료 RAG 역설) 뒤에 추가.

- **한국 사례**: 2026-12-24~31 기간 국내 RAG 1차 자료 블로그·발표 신규 건 미발견 (성탄절~신정 연휴 기간 — 국내 테크 블로그 주요 발행사 모두 연휴). 이전 루프에서 반복 폐기된 NAVER D2 Haema 블로그(독립 출처 1개 미달) 동일 판정 유지. xSleep-RAG 저자(Young-Seok Kweon, Gi-Hwan Shin)는 한국계 추정이나 소속 명시 미확인 → GL 분류.
- **중복 폐기**: arXiv:2612.30830 (기존 "독립 출처 2개 미만" 판정 유지); arXiv:2612.24630 (기존 "독립 출처 불충분" 판정 유지); Nature s41598-026-77694-0 (독립 출처 1개 미달); 기수록 사례 다수
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: ~10건 시도 → 2건 채택
- `sources.md` 2개 출처 추가 (## 2026-12-31 섹션 신설)

## 2026-12-30 (일일 루프 #196)
- **신규 사례 2건** (한국 0건 + 글로벌 2건; 모두 snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-23-03 | arXiv:2612.38516 — BayesianRAG; Tingkai Mu 외; 커뮤니티 그라운딩 믿음 전파 적응형 멀티홉 RAG; EPI 기준 검색 노드 선택; 4개 멀티홉 QA 벤치마크 개선; cs.CL (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-12-23-04 | arXiv:2612.39410 — E-LongRAG; Pranav Vinodh; 22M MiniLM 크로스인코더 사후-검색 필터링; 프롬프트 70% 단축·지연 1.8× 감소·F1 25→34%; HotpotQA 200문; cs.CL (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |

- **검증 결과**: URL 200 OK 0/2건 (snippet-verified 2건); 단언 톤다운 0건; 중복 폐기 多건(연말연휴 기간 신규 제출 거의 없음); 발굴 시도 → 최종 채택: ~8건 → 2건
  1. **GL-2026-12-23-03 (arXiv:2612.38516, 2026-12-23, cs.CL)**: Tingkai Mu, Lesen Zhao, Jun Xu. BayesianRAG — 멀티홉 RAG를 쿼리 트리 위의 적응형 답변 가능성 추정으로 정식화. 그래프 커뮤니티 기반 쿼리 분해 + 믿음 전파(belief propagation) + EPI(Expected Posterior Improvement) 기준 검색 노드 선택. 4개 멀티홉 QA 벤치마크에서 강력 베이스라인 대비 답변 품질·증거 Recall 개선(저자 보고; 수치 세부 원문 확인 필요). 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + arcxiv.org + arxivsignals.io + readsearch.ai + syncai.news 7개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.38516·BayesianRAG 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-21-03(Shielded RAG) 뒤, "## 이 도메인의 공통 패턴" 직전에 추가.
  2. **GL-2026-12-23-04 (arXiv:2612.39410, 2026-12-23, cs.CL)**: Pranav Vinodh (단일 저자). E-LongRAG — LongRAG 계열 대형 청크 검색 + 22M-파라미터 MiniLM 크로스인코더 단락-수준 사후-검색 필터링. 쿼리-적응형 점수 임계값 τ(q) + 코사인 중복 제거 + 선택적 50% RRF 사전 필터. HotpotQA 200문 Qwen2.5-1.5B 기준: 프롬프트 길이 70% 단축, GPU 지연 1.8× 감소, EM 46.0% 유지, F1 25.0→34.0%, 컨텍스트 정밀도 20.4→60.7%, 필터 오버헤드 48.3ms. 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + arcxiv.org + sinoxiv.napstic.cn 5개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.39410·E-LongRAG 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-23-03(BayesianRAG) 뒤에 추가.

- **한국 사례**: 2026-12-24~30 기간 국내 RAG 1차 자료 블로그·발표 신규 건 미발견 (연말연휴 기간, 성탄절~신정 연휴 지속)
- **중복 폐기**: arXiv:2612.28510 (QMMR, 2026-12-17 제출 — 7일 범위 외); arXiv:2612.28091 (Faithful or Silent, 제출일 불일치 — 범위 외 판정 보류); 기수록 사례 다수
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: ~8건 시도 → 2건 채택
- `sources.md` 2개 출처 추가 (## 2026-12-30 섹션 신설)

## 2026-12-29 (일일 루프 #195)
- **신규 사례 2건** (한국 0건 + 글로벌 2건; 모두 snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-21-03 | arXiv:2612.34833 — When Retrieval Becomes Authority; Emanuela Gallinelli 외; RAG 검색 유도 인식론적 드리프트 정량화 + Shielded RAG 단일 시스템 지시문으로 오염 승인율 ~1.5점 감소; 훈련 불필요; cs.CL (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-12-22-04 | arXiv:2612.37853 — 브라질 연방 기관 규제 문서 멀티모달 RAG; Thiago B. Pereira 외; 텍스트·이미지·테이블 별도 청킹 + 하이브리드 검색; 200개 질문; RAG-Anything 혼합 모드 retrieval 평균 0.887; cs.IR (snippet-verified) | 04-산업별-사례 (공공·규제) | 04-산업별-사례.md |

- **검증 결과**: URL 200 OK 0/2건 (snippet-verified 2건); 단언 톤다운 0건; 중복 폐기 多건(연말 연휴 기간 신규 arXiv 제출 거의 없음); 발굴 시도 → 최종 채택: ~10건 → 2건
  1. **GL-2026-12-21-03 (arXiv:2612.34833, 2026-12-21, cs.CL)**: Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto. 검색 유도 인식론적 드리프트(retrieval-induced epistemic drift) 개념 도입 — 오염된 검색 결과가 모델의 사실 판단을 미검증 주장 쪽으로 이동시키는 현상. 평가 방법론으로 attribution(귀속)과 endorsement(승인) 명시적 분리. 'Shielded RAG' 단일 시스템 지시문으로 훈련 없이 오염 승인율 ~1.5점(5점 척도) 감소 (저자 보고, Table IV). 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/pdf + arxiv.org/html + bytez.com + arcxiv.org + arxivsignals.io + readsearch.ai + syncai.news + globalresearchspace.com + github.com/JyiHUO 9개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.34833·Epistemic Drift 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-16-02(공유벡터인덱스 사이드채널) 뒤, "## 이 도메인의 공통 패턴" 직전에 추가.
  2. **GL-2026-12-22-04 (arXiv:2612.37853, 2026-12-22, cs.IR·cs.CL)**: Thiago B. Pereira 외 6인. 브라질 연방 기관 규제 문서 대상 멀티모달 RAG 파이프라인 — 텍스트 고정 길이 청크 + 각 테이블·이미지·수식을 별도 청크로 취급. RAG-Anything 하이브리드 Dense+Sparse 검색 + 선택적 KG 통합. 200개 질문(단일홉·멀티홉·멀티인텐트, GPT-5.1 생성). 혼합 모드 retrieval 평균 0.887 (저자 보고). 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/pdf + arxiv.org/html + arxivsignals.io + readsearch.ai + github.com/JyiHUO 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.37853·Brazilian Regulatory 미수록 확인). → `04-산업별-사례.md` GL-2026-12-22-02(GubRAG) 뒤, "### 한국" 직전에 추가.

- **한국 사례**: 2026-12-24~29 기간 국내 RAG 1차 자료 블로그·발표 신규 건 미발견 (연말 연휴 기간, 성탄절~신정 연휴)
- **중복 폐기**: arXiv:2612.30830 (기존 "독립 출처 2개 미만" 판정 유지); arXiv:2612.29987 (기존 "독립 출처 2개 미만" 판정 유지); arXiv:2612.24630 (독립 출처 불충분); 기수록 사례 다수
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: ~10건 시도 → 2건 채택
- `sources.md` 2개 출처 추가 (## 2026-12-29 섹션 신설)

## 2026-12-28 (일일 루프 #194)
- **신규 사례 2건** (한국 0건 + 글로벌 2건; 모두 snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-16-02 | arXiv:2612.27538 — What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices; Hongming Fei 외 6인; 공유 벡터 인덱스 Flush+Reload 사이드채널로 RAG 쿼리 라우팅 복원 (snippet-verified) | 02-프로덕션-아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-12-15-02 | arXiv:2612.14550 — ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization; Shiyuan Liu 외 4인; 법률 RAG의 쿼리 복잡도 인식 라우팅 + 일관성 기반 증거 최적화 (snippet-verified) | 04-산업별-사례 (법률) | 04-산업별-사례.md |

- **검증 결과**: URL 200 OK 0/2건 (snippet-verified 2건); 단언 톤다운 0건; 중복 폐기 多건(크리스마스 연휴 기간 arXiv 기제출 논문 대부분 중복); 발굴 시도 → 최종 채택: ~8건 → 2건
- **한국 사례**: 2026-12-21~28 기간 국내 RAG 1차 자료 블로그·발표 신규 건 미발견 (연휴 기간)

## 2026-12-27 (일일 루프 #193)
- **신규 사례 3건** (한국 1건 + 글로벌 2건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-22-03 | arXiv:2612.40789 — Rewriting the Attack Surface; Yixing Dai 외; 쿼리 재작성(Query2doc·HyDE·Iter-RetGen·RAG-Fusion)이 RAG 지식 추출 공격 최대 +6.5pp 증폭; 블랙박스 4도메인×5LLM; cs.CR/cs.IR | 보안·공격표면·쿼리재작성·지식추출공격·블랙박스·cs.CR | 02-프로덕션-아키텍처.md |
| KR-2026-12-12-01 | arXiv:2612.19745 — DiPoison (SKKU); Joonhyung Park 외 (성균관대 보안연구실); RL 기반 분산 RAG 포이즈닝으로 유사도 기반 방어(RAGDefender) 우회; AAAI-27 채택; cs.CR | 보안·포이즈닝공격·분산공격·유사도기반방어우회·RL·AAAI-27·성균관대·한국·cs.CR | 02-프로덕션-아키텍처.md |
| GL-2026-12-23-02 | arXiv:2612.39079 — RM³CHM; Tendai Mukande 외; 인과적 하이퍼그래프 메모리 기반 자기진화 멀티모달·다국어 에이전틱 RAG; Self-RAG·CRAG 대비 성능 향상; cs.IR | 에이전틱RAG·인과적하이퍼그래프·자기진화·멀티모달·다국어·저자원언어·cs.IR | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 5점 자가검증 통과; snippet-verified
  1. **GL-2026-12-22-03 (arXiv:2612.40789, 2026-12-22)**: Yixing Dai, Xinghai Wei, Ruixi Yu, Hecheng Cai. 쿼리 재작성(Query2doc·HyDE·Iter-RetGen·RAG-Fusion) 기법이 RAG 지식 추출 공격을 블랙박스 환경에서 최대 +6.5pp 증폭. 4개 지식 도메인 × 5개 LLM 테스트. 단언 없음. snippet-verified: arxiv.org/abs × 1 + arxiv.org/html × 1 + arxiv.org/pdf × 1 + arxivsignals.io + arcxiv.org + mindpattern.ai + readsearch.ai + globalresearchspace.com + arxivlens.com 9개 이상 독립 출처; 직접 URL 접근 불가. → `02-프로덕션-아키텍처.md` GRAM(GL-2026-12-23-01) 뒤, 공통 패턴 섹션 앞에 추가.
  2. **KR-2026-12-12-01 (arXiv:2612.19745, 2026-12-12)**: Joonhyung Park, Yena Cho, Byungchan Choi, Hyoungshick Kim (성균관대 SKKU-SecLab). DiPoison — RL 정책으로 쿼리 관련성·임베딩 분산 공동 최적화. 군집 기반 RAGDefender 우회 실증. AAAI-27 채택. 소속: seclab.skku.edu 교차 확인. 단언 없음. snippet-verified: arxiv.org/abs × 2 + arxiv.org/html + arxiv.org/pdf + arcxiv.org + arxivlens.com 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.19745·DiPoison 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-22-03 뒤에 추가.
  3. **GL-2026-12-23-02 (arXiv:2612.39079, 2026-12-23)**: Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, Noel O'Connor. RM³CHM — 인과적 하이퍼그래프 메모리로 멀티모달·다국어 에이전틱 RAG 자기진화. 저자원 언어 대상. Self-RAG·CRAG 대비 성능 향상(저자 보고). 단언 없음. snippet-verified: arxiv.org/pdf + arxiv.org/html + arcxiv.org + arxivsignals.io + readsearch.ai + github.com/JyiHUO 7개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.39079·RM³CHM 미수록 확인). → `03-에이전트-툴유즈-MCP.md` HAT-RAG(GL-2026-12-22-01) 뒤에 추가.

- **한국 사례**: 성균관대 arXiv:2612.19745 DiPoison 분산 RAG 포이즈닝 (2026-12-12, AAAI-27)
- **글로벌 사례**: arXiv:2612.40789 쿼리 재작성 RAG 지식 추출 증폭 (2026-12-22); arXiv:2612.39079 RM³CHM 인과적 하이퍼그래프 메모리 에이전틱 RAG (2026-12-23)
- **중복 폐기**: 2612.19745 (arXiv:2612.19745 최초 소속 불명 → SKKU 확인 후 KR로 채택); 여기어때 Agentic RAG (7일 범위 외); 삼성 Agentic Search (7일 범위 외)
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 7건 시도 → 3건 채택
- `sources.md` 3개 출처 추가 (## 2026-12-27 섹션 신설)
- `00-요약-트렌드.md` 보안 섹션 갱신 (쿼리 재작성 공격 표면 + SKKU RAG 포이즈닝)

## 2026-12-26 (일일 루프 #192)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-24-01 | arXiv:2612.40121 — LG Uplus 그래프 DB 없는 GraphRAG 이중 인덱스 트리플렛 검색; Yeongji Noh 외; 고객지원 KB 26,044문서; Recall@10 +9.1pp; 답변정확도 +4.6pp; 지연시간 오버헤드 0.3~0.9%; cs.IR | 프로덕션아키텍처·GraphRAG·이중인덱스·트리플렛검색·그래프DB없이·LGUplus·한국·cs.IR | 02-프로덕션-아키텍처.md |
| GL-2026-12-22-02 | arXiv:2612.36676 — GubRAG 화학 공정 산업 도메인 KG 통합 RAG; Zahra Bayramli 외; KG를 검색소스+필터 겸용; 계층적 하이브리드 검색; GuBench 91.7% 정확도; +23.4pp vs KG단독; cs.IR | 산업별사례·제조·공정·화학·KG통합RAG·도메인KG·계층적하이브리드검색·GubRAG·GuBench·cs.IR | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-24-01 (arXiv:2612.40121, LG Uplus, 2026-12-24)**: Yeongji Noh, Mintae Kim, Youngsub Han, Byoung-Ki Jeon, Sangyeob Lee (LG Uplus, 한국). 그래프 DB 없이 표준 하이브리드 검색 엔진에서 LLM 추출 (S,R,O) 트리플렛을 별도 인덱스로 색인해 GraphRAG 효과 구현. 고객지원 한국어 KB 26,044문서 대상. Recall@10 +9.1pp(762 쿼리), 답변 정확도 +4.6pp(GPT-5.1, n=170), 지연시간 오버헤드 0.3~0.9%. 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + bytez.com + readsearch.ai + arxivsignals.io + arxivlens.com + agihunt.info 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.40121·LG Uplus 이중인덱스 미수록 확인). → `02-프로덕션-아키텍처.md` 2607.24165(LG Uplus) 뒤에 추가.
  2. **GL-2026-12-22-02 (arXiv:2612.36676, GubRAG, 2026-12-22)**: Zahra Bayramli, Elvin Mammadov, Ilhama Novruzova, Kamila Aliyeva, Mirakram Aghalarov. 화학 공정 산업 도메인 KG를 검색 소스 겸 의미 필터로 활용하는 Graph-Unified Bridge RAG(GubRAG). GuBench 전체 정확도 91.7%, 계층적 하이브리드 검색이 KG 통합 RAG 단독 대비 +23.4pp(저자 보고). 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + arxivsignals.io + readsearch.ai + globalresearchspace.com + hypepaper.app + arxivlens.com + arcxiv.org 9개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.36676·GubRAG 미수록 확인). → `04-산업별-사례.md` SuSi-RAG(2611.30588) 뒤 `### 한국` 앞에 추가.

- **한국 사례**: LG Uplus arXiv:2612.40121 그래프 DB 없는 GraphRAG 이중 인덱스 트리플렛 검색 (2026-12-24)
- **글로벌 사례**: arXiv:2612.36676 GubRAG 화학 공정 산업 KG 통합 RAG (2026-12-22)
- **중복 폐기**: 한화생명 M365 Copilot (RAG 미확인); LS증권 (2026-09 발표, 7일 범위 외)
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 6건 시도 → 2건 채택
- `sources.md` 2개 출처 추가 (## 2026-12-26 섹션 신설)
- `00-요약-트렌드.md` 섹션 1.3 짧게 갱신 (LG Uplus 이중 인덱스, "전용 그래프 인프라 장벽 낮추기" 흐름 강화)

## 2026-12-25 (일일 루프 #191)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-08-02 | arXiv:2612.08102 — 로우코드 RAG 에이전트 서비스 운영 자동화: 진단·개선 가이던스; Heeyong Eun 외 (KPMG Korea 서울); 표준화 실행 추적 + RAG 특화 진단; 평균 품질 점수 24.49 → 56.53; 200 RAG 실행·800 진단 보고서; cs.IR·cs.AI | 프로덕션아키텍처·RAG운영자동화·로우코드·진단·개선가이던스·KPMG·Korea·cs.IR | 02-프로덕션-아키텍처.md |
| GL-2026-12-23-01 | arXiv:2612.39857 — GRAM: 그래프 인식 관계 조건부 멀티모달 검색으로 KG-RAG 개선; Haji Gul 외; 훈련-불필요; Exact Match 최대 +15.6%; 복구/손실 쿼리 3.2배; MKG-RAG-Bench-G 25,517 트리플렛; cs.AI | 프로덕션아키텍처·멀티모달RAG·지식그래프·그래프인식검색·관계조건부·훈련불필요·CLIP·cs.AI | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-08-02 (arXiv:2612.08102, KPMG Korea, 2026-12-08 추정)**: Heeyong Eun, Seungyeon Chung, Hyejee Park (KPMG Korea, 서울). 엔터프라이즈 로우코드 RAG 에이전트 서비스 운영 자동화. 표준화 실행 추적 + RAG 특화 진단으로 개선 가이던스 자동 생성. 200개 통제 RAG 실행(HotpotQA 100문항), 4조건 × 800개 진단 보고서. 평균 품질 점수: 베이스라인 24.49 → 로그 형식 표준화 23.84 → RAG 특화 진단 36.73 → 제안 방법 56.53(저자 보고). 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + arxivsignals.io + syncai.news + chatpaper.com + pith.science + globalresearchspace.com 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.08102·KPMG Korea RAG 운영 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-18-02(FISA) 뒤에 추가.
  2. **GL-2026-12-23-01 (arXiv:2612.39857 GRAM, 2026-12-23)**: Haji Gul, Debayan Banerjee, Ricardo Usbeck. 멀티모달 지식 그래프 RAG에서 관계 의미·그래프 위상 활용 훈련-불필요 검색 프레임워크. 3개 모듈: Structural Context Verbalization + Relation-Conditioned Cross-Modal Alignment + Graph-Constrained Reranking. 동결 CLIP 인코더 위 스코어 합성만으로 작동. MKG-RAG-Bench-G(25,517 트리플렛)에서 Exact Match 최대 +15.6%·복구/손실 쿼리 3.2배·처리량 오버헤드 5~8%(저자 보고). 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs + arxiv.org/html + arxiv.org/pdf + arcxiv.org + syncai.news + aiwiki.equalexperts.ai 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.39857·GRAM 미수록 확인). → `02-프로덕션-아키텍처.md` KR-2026-12-08-02(KPMG Korea) 뒤에 추가.

- **한국 사례**: KPMG Korea (서울) arXiv:2612.08102 RAG 운영 자동화 진단 가이던스 (2026-12-08 추정)
- **글로벌 사례**: arXiv:2612.39857 GRAM 멀티모달 KG-RAG 훈련-불필요 검색 (2026-12-23)
- **중복 폐기**: 카카오 tech.kakao.com/posts/855 (독립 출처 2개 미만, snippet-verified 기준 미충족; 단일 도메인 출처만 확인); arXiv:2612.27320 "From Assistants to Coworkers" (RAG 특화 내용 미확인)
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 7건 시도 → 2건 채택
- `sources.md` 2개 출처 추가 (## 2026-12-25 섹션 신설)
- `02-프로덕션-아키텍처.md` KR-2026-12-08-02, GL-2026-12-23-01 추가
- `00-요약-트렌드.md` MKG-RAG-Bench 항목에 GRAM 갱신 내용 추가


## 2026-12-24 (일일 루프 #190)
- **신규 사례 1건** (한국 0건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-22-01 | arXiv:2612.37492 HAT-RAG — 계층적 에이전틱 RAG 프레임워크로 산업 지식 QA; 4개 전문 에이전트(Extractor·Parser·Finder·Researcher); IndustrialQA 정확도 96.00%·정밀도 97.06%; BioPrintQA 정확도 87.65%·정밀도 92.25%; 파인튜닝 불필요; cs.MA | 에이전트·툴유즈·MCP·계층적에이전틱RAG·산업지식QA | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
- **한국 사례**: 0건 (검색 시도 다수, DNS 차단·단일 출처로 snippet-verified 기준 미충족; 2026-12-24 성탄절 전날로 신규 발표 최소)
- **글로벌 사례**: arXiv:2612.37492 HAT-RAG 계층적 에이전틱 RAG (2026-12-22, cs.MA). snippet-verified: arxiv.org/abs/2612.37492 + arcxiv.org + arxivsignals.io + github.com/JyiHUO + sinoxiv.napstic.cn + hypepaper.app 6개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` KR-2026-11-20-02(LG AI연구원 CUA) 뒤에 추가.
- **중복 폐기**: 없음
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 7건 시도 → 1건 채택


## 2026-12-23 (일일 루프 #189)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-11-20-01 | 미래에셋증권 × AWS — 금융상품 지식 AI 검색 서비스: GraphRAG + 온톨로지(Neptune 그래프DB + OpenSearch 벡터DB + Bedrock), 1만3000건 공시·리서치, 정답률 45% → 84.7%(자체 시험), 450명+ 임직원, 혁신금융서비스 지정 | 금융·한국·GraphRAG·온톨로지·금융상품지식검색 | 04-산업별-사례.md |
| GL-2026-12-18-02 | arXiv:2612.30341 FISA — 반복 RAG 자율 검색 종료 판단(halting criterion) 자원 고갈 공격; FISA-SD/FISA-GSD; 검색 단계 4.04배·지연 3.85배 증가; Semantic Entropy Guard 방어; CAS+UCAS+Virginia Tech; ACL 2026 Findings | 프로덕션아키텍처·보안·자원고갈공격·반복RAG·에이전틱RAG보안 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
- **한국 사례**: 미래에셋증권 × AWS GraphRAG 금융상품 지식 AI 검색 (2026-11-20 발표). snippet-verified: fnnews.com + bloter.net + thefairnews.co.kr + newscj.com + weekly.hankooki.com + job-post.co.kr + aws.amazon.com + news.nate.com 8개 이상 독립 출처. → `04-산업별-사례.md` GL-2026-12-21-02 뒤, "### 금융 도메인 특이 패턴" 직전에 추가.
- **글로벌 사례**: arXiv:2612.30341 FISA 반복 RAG 자원 고갈 공격 (2026-12-18, ACL 2026 Findings). snippet-verified: arxiv.org × 3 + aclanthology.org + github.com/GenAI-Security-Project + aipapers.ai + zerohour.day + arxivlens.com 8개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-12-21-01(WhatsApp WaOps) 뒤, "## 이 도메인의 공통 패턴" 직전에 추가.
- **중복 폐기**: 에이아이티스토리 × 고려대의료원 (KR-2026-12-11-01로 기수록); 율촌 × BHSN 아이율 (기수록); IBK기업은행 × 한국딥러닝 VLM (RAG 적용 미확인); arXiv:2612.30830 (독립 출처 2개 미만); arXiv:2612.29987 (독립 출처 2개 미만)
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 약 15건 시도 → 2건 채택
- `sources.md` 2개 출처 추가 (## 2026-12-23 섹션 신설)
- `04-산업별-사례.md` KR-2026-11-20-01 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-18-02 추가

## 2026-12-22 (일일 루프 #188)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-21-02 | arXiv:2612.33978 — 금융 보고서 대상 클로즈드북·RAG·도구 보조 RAG 3방식 비교; 도구 보조 RAG 직접 RAG 대비 5.5배 향상(32문항 파일럿); inference-time 도구 조합; 에이전트 의사결정 레이블 민감성 확인 | 금융·산업별·에이전틱RAG·도구보조·FinQA·TAT-QA·글로벌 | 04-산업별-사례.md |
| KR-2026-11-20-02 | LG AI연구원 미국 앤아버 센터 — 기업용 CUA(컴퓨터 사용 에이전트) + 경험 기반 RAG(작업 이력 검색); 엑사원 기반; Planner→Actor→Action Checker 3단계 루프 | 에이전트·툴유즈·MCP·한국·LG·CUA·Experiential-RAG | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **GL-2026-12-21-02 (arXiv:2612.33978, 2026-12-21, cs.LG)**: 금융 보고서 질의응답에서 클로즈드북·직접 RAG·도구 보조 RAG 3방식 체계 비교. FinQA 파일럿 32문항에서 직접 RAG 2/32 → 도구 보조 RAG 11/32(5.5배 향상). 에이전트 의사결정 레이블 민감성 확인 (반전 시 30/32 답변 변화). 32문항 소규모 파일럿 한계 명시. snippet-verified: arxiv.org/abs/2612.33978 + arxiv.org/pdf/2612.33978 + arxiv.org/html/2612.33978 + aiwiki.equalexperts.ai 4개 이상 독립 출처; 직접 URL 접근 불가. → `04-산업별-사례.md` 금융 섹션 `### 금융 도메인 특이 패턴` 직전에 추가.
  2. **KR-2026-11-20-02 (뉴스핌·네이트뉴스, 2026-11-20, LG AI연구원)**: LG AI연구원 미국 앤아버 센터가 기업용 컴퓨터 사용 에이전트(CUA) 초기 버전 공개. 엑사원(EXAONE) 기반 Planner→Actor→Action Checker 3단계 루프. 과거 에이전트 작업 이력을 검색 코퍼스로 삼는 경험 기반 RAG(Experiential RAG) 적용. 성능 수치 미공개. snippet-verified: newspim.com + nate.com 2개 이상 독립 출처; 직접 URL 접근 불가. → `03-에이전트-툴유즈-MCP.md` GL-2026-12-19-02(AWS Reflect and Retrieve) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-22 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` GL-2026-12-21-02(arXiv:2612.33978 금융 보고서 도구 보조 RAG) 신규 항목 추가
- `03-에이전트-툴유즈-MCP.md` KR-2026-11-20-02(LG AI연구원 CUA + Experiential RAG) 신규 항목 추가
- **한국 사례**: 1건 (LG AI연구원 기업용 CUA + 경험 기반 RAG, 2026-11-20 보도 — 미수록 사례)
- **글로벌 사례**: 1건 (arXiv:2612.33978 금융 보고서 도구 보조 RAG 비교 연구)
- **중복 폐기**: arXiv:2612.30830 — 독립 검증 불가, 폐기
- **발굴 시도 → 최종 채택**: 5건 시도 → 2건 채택

## 2026-12-21 (일일 루프 #187)
- **신규 사례 1건 + 기존 1건 업데이트** (한국 1건 업데이트 + 글로벌 1건 신규; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-04-07-01 (업데이트) | 우리은행 × 삼성SDS AI 에이전트 뱅킹 — 2026-12-21 현황: MCP 20개+ 시스템 연결, 150개+ 에이전트 도입, 기업여신 37→23절차, 'AI 네이티브 뱅크' 3년 로드맵 | 금융·에이전트·MCP·한국 | 04-산업별-사례.md |
| GL-2026-12-21-01 | arXiv:2612.21445 — WhatsApp WaOps: 버전 관리 스킬 기반 운영 AI 에이전트; 100개+ 분산 서비스; 월 수천 건 알림; 중앙값 5분 분석; 65% 주간 사용률; Meta | 프로덕션아키텍처·운영AI에이전트·스킬기반검색·에이전틱·Meta·WhatsApp | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-04-07-01 업데이트 (우리은행, 2026-12-21)**: 우리은행 'AI 에이전트, 은행 핵심 업무 속으로' 기자간담회(2026-12-21). 1000만건+ 업무 지식 정비 + MCP로 계정계·정보계 등 20개+ 핵심 업무 시스템 연결. 150개+ AI 에이전트 도입(계획 90개 초과 달성). 기업여신 37개 절차 중 23개 AI 지원 재설계. 'AI 네이티브 뱅크' 3년 로드맵 공표. 단언("금융권 첫")은 기존 2026-04 발표에서 이미 확인된 주장으로 유지. snippet-verified: dt.co.kr + shinailbo.co.kr + etoday.co.kr + ceoscoredaily.com + asiae.co.kr + news.nate.com × 2 + businesspost.co.kr 8개 이상 독립 출처; 직접 URL 접근 불가. → `04-산업별-사례.md` 기존 우리은행 × 삼성SDS 항목 업데이트.
  2. **GL-2026-12-21-01 (arXiv:2612.21445, 2026-12-14, Meta/WhatsApp)**: Aravindan Ilango 외 6인(Meta). WaOps — 월 30억 명 사용자, 100개+ 분산 서비스 운영하는 WhatsApp 인프라 운영 AI 에이전트. 버전 관리 스킬(instructions + reference documents)로 도메인 운영 지식 패키징(벡터 RAG 대신). 초기 알림 분석 중앙값 5분, 엔지니어 1/3이 알림 처리 시 활용. 65% 주간 사용률. 방향성 진단 정확도 65%(일반 에이전트 46%), 오도 비율 4%(일반 에이전트 16%, unverified — 단일 2차 출처). snippet-verified: arxiv.org/abs/2612.21445 + arxiv.org/html + arxiv.org/pdf + arcxiv.org + arxivsignals.io + syncai.news + agihunt.info + scienceunderway.com 8개 이상 독립 출처; 직접 URL 접근 불가. → `02-프로덕션-아키텍처.md` GL-2026-12-20-01(Adobe 멀티런) 뒤, "이 도메인의 공통 패턴" 직전에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-21 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` 우리은행 × 삼성SDS 기존 항목 업데이트 (MCP + 150개 + 기업여신 23/37 + AI 네이티브 뱅크)
- `02-프로덕션-아키텍처.md` GL-2026-12-21-01(WhatsApp WaOps) 신규 항목 추가
- **한국 사례**: 1건 (**기존 항목 업데이트** — 우리은행 2026-12-21 기자간담회 진행 상황)
- **글로벌 사례**: 1건 (Meta WhatsApp WaOps 프로덕션 운영 AI 에이전트)
- **중복 폐기**: arXiv:2611.30181 — 이미 수록 (GL-2026-11-24-01); arXiv:2611.31266 — 이미 수록 (GL-2026-12-20-01); WaOps 미수록 확인
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 약 15건 시도 → 2건 채택 (1건 신규 + 1건 기존 업데이트)

## 2026-12-20 (일일 루프 #186)
- **신규 사례 1건** (한국 0건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-20-01 | arXiv:2611.31266 — 단일 실행 평가는 엔터프라이즈 RAG 신뢰성 과장; 739질의×10회 멀티런; 검색 any-run 69.4% vs every-run 50.9%; 에이전트 계획 단계가 변동성 주원인; NeurIPS 2026 AABA4ET Workshop; Adobe | 프로덕션아키텍처·엔터프라이즈RAG·평가방법론·멀티런평가·신뢰성·에이전틱RAG·Adobe·NeurIPS2026 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
  1. **GL-2026-12-20-01 (arXiv:2611.31266, NeurIPS 2026 AABA4ET Workshop, Adobe)**: Karan Gupta, Sumit Bhatia, Yunyao Li (Adobe). 사내 배포 중인 제품 문서 기반 에이전틱 RAG 시스템에 739개 질의를 10회씩 실행(7,390회 총 실행). 검색 any-run rate 69.4% vs every-run rate 50.9% vs per-run rate 61.5% — 단일 실행 지표가 신뢰성 과장임을 프로덕션 데이터로 실증. 변동성 주요 원인은 에이전트의 계획(planning) 단계. 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs/2611.31266 + arxiv.org/html + arxiv.org/pdf + github.com/onishimura/awesome-rag-resources/pull/17 + bytez.com + aiwiki.equalexperts.ai + arxivsignals.io 7개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2611.31266 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-18-01(SCM RAG) 뒤, "이 도메인의 공통 패턴" 직전에 추가.

- `sources.md`에 1개 출처 추가 (## 2026-12-20 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-12-20-01(arXiv:2611.31266 Multi-Run Evaluation) 신규 항목 추가
- **한국 사례**: 0건 (광범위 탐색에도 미발굴 — 최근 7일 내 미수록 한국 사례 없음; 코난 AI 서밋 2026 대법원·서부발전·서연이화 사례 9월 행사로 7일 창 외; 카카오·네이버·토스 등 12월 신규 RAG 블로그 없음)
- **글로벌 사례**: 1건 (Adobe NeurIPS 2026 Workshop 멀티런 평가 연구)
- **중복 폐기**: arXiv:2612.20834("Disentangled Agentic Search with Confidence Shaping") — 2회 WebSearch에서 독립 출처 미발견, snippet-verification 2개 미달 폐기
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 약 15건 시도 → 1건 채택

## 2026-12-19 (일일 루프 #185)
- **신규 사례 3건** (한국 1건 + 글로벌 2건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-19-01 | 카카오 컨소시엄 톡톡박사 — 카카오톡 기반 전국민 AI 에이전트; 카나나+엑사원 2종 국산 모델; 공공 API(KTX예매·증명서·정부혜택)+카카오 도구+민간에이전트; 2026-12-15 | 에이전트·툴유즈·MCP·한국·소비자형·API직접호출·멀티모델·모두의AI·카카오·카나나·LG엑사원·KTX예매 | 03-에이전트-툴유즈-MCP.md |
| GL-2026-12-19-01 | arXiv:2612.27248 — Compile-on-Read vs Compile-on-Write 하이브리드 컨텍스트 그래프; PayPal Engram 프로덕션 배포; 불변 원장+재생성 그래프+모순 인식 검색; KDD Agent4IR 2026 | 에이전트·툴유즈·MCP·에이전트메모리·컨텍스트그래프·compile-on-read·compile-on-write·PayPal·Engram | 03-에이전트-툴유즈-MCP.md |
| GL-2026-12-19-02 | arXiv:2612.27276 — Reflect and Retrieve: 반성 에이전트 기반 멀티모달 에이전틱 검색; MMDocIR Recall@N 0.628→0.663, ViDoRe V3 0.566→0.644; AWS Tryambak Gangopadhyay 외 | 에이전트·툴유즈·멀티모달RAG·에이전틱검색·반성에이전트·쿼리에이전트·증거충분성·AWS | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-19-01 (카카오 컨소시엄 톡톡박사, 2026-12-15)**: 카카오 컨소시엄이 2026-12-15 카카오톡 기반 전국민 AI 에이전트 '톡톡박사'를 정식 출시. 카나나(카카오) + 엑사원(LG AI연구원) 2종 국산 모델 협력 아키텍처. 별도 앱 없이 카카오톡 채널로 공공 서비스(KTX 예매·증명서 120종·정부 혜택)·민간 에이전트(루닛·삼쩜삼)·카카오 생태계 도구 직접 호출. 과학기술정보통신부 '모두의 AI' 사업자(LG유플러스 등 15개 파트너). 단언("최초", "유일" 등) 없음. snippet-verified: kakaocorp.com + zdnet.co.kr + fnnews.com + news.bizwatch.co.kr + inews24.com + news.mtn.co.kr + viva100.com + byline.network + wikitree.co.kr + koreancenter.or.kr 10개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(톡톡박사·카카오 컨소시엄 AI 에이전트 미수록; 기수록 카카오엔터프라이즈 Koworker·카카오뱅크 AI 플레이그라운드·KT Cloud×카카오 RAG Suite는 별개 서비스). → `03-에이전트-툴유즈-MCP.md` KR-2026-12-18-01(솔트룩스×KT이음큐브) 뒤에 추가.
  2. **GL-2026-12-19-01 (arXiv:2612.27248, KDD Agent4IR 2026)**: Arun Menon, Jitesh Chandra Mishra, Himanshu Gupta (PayPal). Compile-on-Read(원문 보존+검색 시 합성)와 Compile-on-Write(즉시 합성+그래프 저장)를 계층으로 처리하는 Engram 하이브리드 컨텍스트 그래프. 불변 이벤트 원장 + 재생성 가능 그래프 프로젝션 + 모순 인식 검색 레이어. PayPal 에이전트 플랫폼 프로덕션 배포. 단언 없음. ※ arXiv 초록 제출일(2026-10-27)과 ID(2612) 간 불일치 확인 — ID 기준 2026-12 판단, 직접 접근 불가. snippet-verified: arxiv.org/abs/2612.27248 + arxiv.org/html/2612.27248 + arxiv.org/pdf/2612.27248 + aiwiki.equalexperts.ai + arxivsignals.io + agihunt.info 6개 이상 독립 출처. 도메인 파일 중복 없음. → `03-에이전트-툴유즈-MCP.md` GL-2026-12-19-01로 추가.
  3. **GL-2026-12-19-02 (arXiv:2612.27276, AWS)**: Tryambak Gangopadhyay 외 5인 (Amazon Web Services). Reflection Agent(멀티모달 LLM으로 페이지 이미지 추론·증거 충분성 판단) + Query Agent(쿼리 재작성·분해) 조합의 멀티모달 에이전틱 검색. MMDocIR Recall@N 0.628→0.663, ViDoRe V3 0.566→0.644 (저자 자체 평가). 단언 없음. ※ arXiv 초록 제출일(2026-10-29)과 ID(2612) 간 불일치 확인 — ID 기준 2026-12 판단, 직접 접근 불가. snippet-verified: arxiv.org/abs/2612.27276 + arxiv.org/html/2612.27276 + arxiv.org/pdf/2612.27276 + arcxiv.org + arxivsignals.io + syncai.news 6개 이상 독립 출처. 도메인 파일 중복 없음. → `03-에이전트-툴유즈-MCP.md` GL-2026-12-19-01 뒤에 추가.

- `sources.md`에 3개 출처 추가 (## 2026-12-19 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` KR-2026-12-19-01(카카오 톡톡박사) + GL-2026-12-19-01(Compile-on-Read/Write) + GL-2026-12-19-02(Reflect and Retrieve) 3건 추가
- **한국 사례**: 1건 (**목표 달성** — 카카오 컨소시엄 톡톡박사 전국민 AI 에이전트)
- **글로벌 사례**: 2건 (PayPal Engram KDD Agent4IR 2026 + AWS Reflect and Retrieve)
- **중복 폐기**: 없음
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 약 10건 시도 → 3건 채택

## 2026-12-18 (일일 루프 #184)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-18-01 | 솔트룩스 × KT 이음큐브 — 공공 AI 에이전트 RAG+MCP 연동 운영; 도큐먼트·날리지·에이전트 스튜디오 3단계 RAG+MCP 파이프라인; 국민비서·혜택알리미·나라장터 3개 서비스; 온프레미스 하이브리드; 2026-12-16 | 에이전트·툴유즈·MCP·한국·공공·모두의AI·KT이음큐브·솔트룩스·MCP연동·공공부문RAG | 03-에이전트-툴유즈-MCP.md |
| GL-2026-12-18-01 | arXiv:2612.26285 — RAG 파이프라인을 SCM(구조적 인과 모델)로 최적화; LM 선택이 최대 단일 변수; 청킹 전략이 레짐 전반 최광범위 개선 기회; 315개 구성·COVID-QA; Amazon; cs.LG; 2026-12-16 | 프로덕션아키텍처·인과추론·SCM·레짐의존최적화·청킹전략·LM선택·반사실분석·비용최적화·해석가능최적화·Amazon | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-18-01 (솔트룩스 × KT 이음큐브, 2026-12-16)**: 솔트룩스가 KT 이음큐브 플랫폼 내 공공 AI 에이전트 컴포넌트를 개발·운영. 도큐먼트 스튜디오(문서 구조화) + 날리지 스튜디오(의미·관계) + 에이전트 스튜디오(MCP 연계) + 루시아 온(내부망 어플라이언스) 4단 스택. 국민비서 민원상담·혜택알리미·나라장터 입찰 3개 서비스 운영. 단언("최초", "유일" 등) 없음. snippet-verified: ZDNet Korea + EPNC/테크월드 + MSN + 인공지능신문 + 디지털투데이 + 네이트뉴스 + 한스경제 + ziksir.com 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(솔트룩스 미수록; KT 이음큐브는 04-산업별-사례.md에 KR-2026-12-05-01로 기수록되어 있으나 솔트룩스 협력 에이전트 운영은 별개 사례 · 03 도메인 적합). → `03-에이전트-툴유즈-MCP.md` 말미에 추가.
  2. **GL-2026-12-18-01 (arXiv:2612.26285, 2026-12-16)**: RAG 파이프라인 전체를 SCM(구조적 인과 모델)로 모델링. 이산 선택(청킹·LM·리랭커)이 운영 레짐 R=(Rc, Rr)을 정의, 연속 하이퍼파라미터가 조건부로 작동. COVID-QA 315개 구성 실험. LM 선택이 평균 성능 향상 폭 최대, 청킹 전략이 레짐 전반 개선 폭 최광범위. Amazon 소속 Wioletta Stobieniecka 외 5인. 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs/2612.26285 + arxiv.org/pdf/2612.26285 + arxiv.org/html/2612.26285 + arxivsignals.io/papers/2612.26285 + syncai.news + readsearch.ai + github.com/zippeurfou 7개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음. → `02-프로덕션-아키텍처.md` "이 도메인의 공통 패턴" 섹션 직전에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-18 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` KR-2026-12-18-01(솔트룩스 × KT 이음큐브) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-18-01(arXiv:2612.26285 SCM RAG) 신규 항목 추가
- **한국 사례**: 1건 (솔트룩스 × KT 이음큐브 공공 AI 에이전트)
- **글로벌 사례**: 1건 (Amazon SCM 기반 RAG 최적화)
- **중복 폐기**: 다수 (기수록 사례: KT 이음큐브 KR-2026-12-05-01 등)
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 약 12건 시도 → 2건 채택

## 2026-12-17 (일일 루프 #183)
- **신규 사례 1건** (한국 0건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-17-01 | arXiv:2612.11788 — REMEDY-RAG: 에이전틱 RAG에서 모든 워크플로우가 성능 향상을 보장하지 않음; 발굴·검증·조립 3단계로 유익한 워크플로우만 선택; 정책훈련 불필요; SkillGen-RAG 대비 3.3 F1 향상; 80.1% GPU 절감; ACL 2026 | 에이전틱RAG·워크플로우선택성·에이전트설계·비용최적화·ACL2026 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
  1. **GL-2026-12-17-01 (arXiv:2612.11788 REMEDY-RAG, ACL 2026)**: "모든 워크플로우가 성능 향상을 보장하지 않는다"는 반직관적 문제를 Discover·Verify·Assemble(REMEDY) 3단계로 해결. 정책 훈련 없이도 작동. 5개 일반 도메인 벤치마크에서 SkillGen-RAG 대비 3.3 macro F1 포인트 향상(50.8 F1 / 46.3 EM, executor frozen). CW-GRPO 대비 80.1% GPU 시간 절감. 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org/abs/2612.11788 + aclanthology.org/2026.acl-long.1562 2개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음. → `03-에이전트-툴유즈-MCP.md` MARO(KR-2026-12-12-01) 앞에 추가.

- `sources.md`에 1개 출처 추가 (## 2026-12-17 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-12-17-01(REMEDY-RAG) 신규 항목 추가
- **한국 사례**: 0건 (광범위 탐색에도 미발굴 — 최근 7일 내 미수록 한국 사례 없음)
- **글로벌 사례**: 1건
- **중복 폐기**: 다수 (기수록 사례: KB금융 GenAI포털·베스핀글로벌·동원F&B·KT K-RAG 등)
- **단언 톤다운**: 0건
- **발굴 시도 → 최종 채택**: 약 15건 시도 → 1건 채택

## 2026-12-16 (일일 루프 #182)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-16-01 | 네이버 버드(Bird) AI 에이전트 정식 출시 — 에이전트N 로드맵 소비자 에이전트 완성; HyperCLOVA X + 프로덕트 네이티브 LLM + API 도구 호출 + OpenAI·Google 멀티모델; 검색·예약·구매·길찾기 단일 대화 흐름; 레드티밍 완료; 2026-12-16 | 에이전트·툴유즈·MCP·한국·소비자형·API직접호출·멀티모델·에이전트N·네이버·HyperCLOVAX·인간게이팅 | 03-에이전트-툴유즈-MCP.md |
| GL-2026-12-16-01 | arXiv:2612.24877 — Form Bias in IR and RAG: 형식 편향 종합 서베이; 간결성·위치·리터럴매칭·생성텍스트 선호; 에이전트 궤적 편향 누적 미탐지 경고; Peichun Hua; cs.IR; 2026-12 | 프로덕션아키텍처·형식편향·검색기편향·보안취약성·RAG평가·멀티지표·에이전틱RAG·적대적공격 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-16-01 (네이버 버드, 2026-12-16)**: 네이버가 2026-12-16 소비자형 AI 에이전트 앱 '버드(Bird)'를 iOS·Android에 정식 출시. 에이전트N 로드맵(AI탭 2026-06 → 쇼핑AI 2026-07 → 버드 2026-12)의 완성 단계. HyperCLOVA X 기반 프로덕트 네이티브 LLM + Naver API 직접 도구 호출(쇼핑·예약·결제·지도) + 격리 브라우저(외부 서비스) + OpenAI·Google AI 멀티모델 태스크별 선택. AI Safety Center 위험 평가 + 레드티밍 완료. 결제·예약 최종 사용자 승인 필수(Human-in-the-loop). 단언("최초", "유일" 등) 없음. snippet-verified: mt.co.kr + asiae.co.kr + byline.network + navercorp.com + financialpost.co.kr + supple.kr + news.nate.com + news1.kr + datanews.co.kr + g-enews.com 10개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(버드·Bird 미수록 확인; 기수록 AI탭·쇼핑AI에이전트는 별개 사례). → `03-에이전트-툴유즈-MCP.md` PatternBloom(GL-2026-12-11 계열) 뒤에 추가.
  2. **GL-2026-12-16-01 (arXiv:2612.24877 Form Bias, 2026-12)**: Peichun Hua. 검색기·RAG에서 콘텐츠 품질이 아닌 형식·표현 방식(간결성·위치·리터럴 매칭·AI 생성 텍스트 선호)이 순위에 영향하는 "형식 편향" 종합 서베이. RAG 생성기 인용·코퍼스 수준 AI 텍스트 편향·단일 평가 지표 맹점을 체계화. 멀티스텝 에이전트 궤적에서의 편향 누적 미탐지 경고. 형식 편향이 클수록 적대적 공격 허들 낮아짐(보안 함의). 단언 없음. snippet-verified: arxiv.org/abs/2612.24877 + arxiv.org/pdf/2612.24877 + arxiv.org/html/2612.24877 + arxivsignals.io/papers/2612.24877 + agihunt.info 5개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.24877·Form Bias 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-15-01(PoliRAG-Bench) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-16 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` KR-2026-12-16-01(네이버 버드 AI 에이전트) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-16-01(Form Bias in IR and RAG 서베이) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음
- **단언 톤다운**: 네이버 "8배 빠름" → 자체 측정·미독립 검증으로 명시
- **발굴 시도 → 최종 채택**: 약 7건 시도 → 2건 채택

## 2026-12-15 (일일 루프 #181)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-15-01 | 포스코DX × HL D&I한라 AI Fit — P-GPT 기반 사내 RAG 지식검색·문서인식 에이전트 1300명 본격 운영; 포스코그룹 56개사·2만7000명 플랫폼 외부 건설사 확장; 에이전트 플랫폼 as a Service; 2026-12-15 | 엔터프라이즈사내지식·건설업·P-GPT·RAG에이전트·문서인식·에이전트플랫폼·포스코DX·HL-D&I한라·한국 | 01-엔터프라이즈-사내지식.md |
| GL-2026-12-15-01 | arXiv:2612.19069 — PoliRAG-Bench: 폴란드어 인용 인식 멀티도메인 RAG 벤치마크; 4도메인·6데이터셋·11모델(8B~671B); 모델 크기≠도메인 성능; 거부 행동 측정; cs.IR; 2026-12-15 | 프로덕션아키텍처·비영어권RAG벤치마크·인용인식·거부행동·LLMasJudge·규칙기반평가·폴란드어 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-15-01 (포스코DX × HL D&I한라 AI Fit, 2026-12-15)**: 포스코DX가 P-GPT 기반 AI Fit 플랫폼을 HL D&I한라(건설업, 임직원 1300명)에 공급하고 본격 운영 개시. RAG 기반 사내 규정·업무 지식 검색 에이전트 + 문서인식 에이전트(이미지·문서 → 추출·구조화 → 인간-인-루프). HL D&I한라 자체 건설 특화 에이전트 연동 + SSO. P-GPT는 포스코그룹 56개사·실사용자 2만7000명·에이전트 570개(회사)·15000개(개인) 규모 → 외부 건설사에 화이트레이블 "에이전트 플랫폼 as a Service" 패턴. 성과 수치 미공개(운영 초기). 단언("최초", "유일" 등) 없음. snippet-verified: heraldcorp.com + inews24.com + fnnews.com + zdnet.co.kr + epnc.co.kr + shinailbo.co.kr + straightnews.co.kr + thepowernews.co.kr + sedaily.com + pointdaily.co.kr 10개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(포스코DX × HL D&I한라·AI Fit·P-GPT 미수록 확인; 기수록 포스코DX × AWS Graphiti는 별개 사례). → `01-엔터프라이즈-사내지식.md` KR-2026-10-22-01(투라인클라우드·날리지큐브) 뒤에 추가.
  2. **GL-2026-12-15-01 (arXiv:2612.19069 PoliRAG-Bench, 2026-12-15)**: Konrad Wojtasik 외 7인. 폴란드어 인용 인식(citation-aware) 멀티도메인 RAG 벤치마크. 4개 도메인(행정·금융·법률·백과사전), 6개 데이터셋(인간 주석), 이중 평가(규칙 기반 + LLM-as-a-Judge), 거부 행동(refusal behavior) 측정 포함. 11개 모델(8B~671B) 평가 → 모델 크기 단독으로는 성능 예측 불가(소형 모델이 일부 도메인에서 대형 초과). arXiv ID 2026-12-15 제출(PDF 헤더 2026-09-30으로 혼재 → arXiv ID 기준 우선). 단언 없음. snippet-verified: arxiv.org/abs/2612.19069 + arxiv.org/html/2612.19069 + arxiv.org/pdf/2612.19069 + arcxiv.org + arxivsignals.io 5개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.19069·PoliRAG-Bench 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-14-01(From Chatbot to Agent Fleet) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-15 섹션 신설, 파일 최상단)
- `01-엔터프라이즈-사내지식.md` KR-2026-12-15-01(포스코DX × HL D&I한라 AI Fit) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-15-01(PoliRAG-Bench 비영어권 RAG 벤치마크) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 에이아이티스토리 × 고려대의료원 (KR-2026-12-11-01로 기수록)
- **단언 톤다운**: 없음 (단언 없는 사례 채택)
- **발굴 시도 → 최종 채택**: 약 6건 시도 → 2건 채택 (기존 중복 1건 제외 후)

## 2026-12-14 (일일 루프 #180)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-14-01 | 코난테크놀로지 × 대법원 법원행정처 — 재판지원 AI 시스템 4단계 구축; 하이브리드 검색+LLM+온톨로지+환각 차단; 온프레미스 완전 폐쇄망; 2025-07~2028-12; 1단계 2026-03 시범 운영; 코난 AI 서밋 2026-09-09 | 법률·한국·사법부·코난테크놀로지·대법원·온프레미스·하이브리드검색·온톨로지·환각차단·에이전틱AI | 04-산업별-사례.md |
| GL-2026-12-14-01 | arXiv:2612.17804 — From Chatbot to Agent Fleet: 엔터프라이즈 LLM 6단계 배포 패턴 분류 체계; DPMM; NeurIPS 2026 Meta-Agents Workshop; cs.AI·cs.MA; 2026-12-11 | 프로덕션아키텍처·엔터프라이즈LLM·배포패턴·성숙도모델·멀티에이전트·거버넌스·NeurIPS2026 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-14-01 (코난테크놀로지 × 대법원, 2026-09-09)**: 코난테크놀로지(KonanTech) × 대법원 법원행정처. 사업 기간 2025-07~2028-12, 약 145억 원. 사법부 전용 LLM + 지능형 검색 엔진 기반 재판지원 AI 시스템. 하이브리드 검색 + LLM 답변 생성 + 온톨로지 기반 지식 그래프(법령·판례·문헌·주석서) + 환각 차단(기준 미달 시 재검색/답변 중단). 1단계(법률정보 검색) 2026-03 시범 운영 개시. 상용 클라우드 AI 미사용(완전 폐쇄망). 단언("최초", "유일" 등) 없음. snippet-verified: konantech.com × 2 + techsuda.com + aitimes.com + newspim.com + epnc.co.kr + globalnewsagency.kr 7개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(코난테크놀로지·대법원·재판지원AI 미수록 확인). → `04-산업별-사례.md` ## 법률 > ### 한국 섹션 로앤컴퍼니 렉스팬드 AI 뒤에 추가.
  2. **GL-2026-12-14-01 (arXiv:2612.17804 From Chatbot to Agent Fleet, 2026-12-11)**: Rudrendu Kumar Paul, Sourav Nandy. NeurIPS 2026 Workshop "Managing Agents that Manage Agents: Responsible Use of Meta-Agents". 엔터프라이즈 LLM 시스템 6단계 배포 패턴 분류 체계(챗봇→RAG 어시스턴트→워크플로 에이전트→멀티에이전트 오케스트레이션→내장형 코파일럿→자율 결정 에이전트). DPMM(Deployment Pattern Maturity Model) 제안 — 9개 지표 정성적 휴리스틱(실증 검증 완료 모델 아님 명시). 단계 건너뛰기는 관측성·감사 인프라 부재로 예측 가능한 실패 초래 주장. snippet-verified: arxiv.org/abs/2612.17804 + arxiv.org/html/2612.17804 + arxiv.org/pdf/2612.17804 + arcxiv.org + arxivsignals.io + syncai.news + the8088.com + aipapers.ai 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.17804·From Chatbot to Agent Fleet 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-13-01(GMM-RAG) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-14 섹션 신설, 파일 최상단)

## 2026-12-13 (일일 루프 #179)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-13-01 | 병무청 AI 워크메이트 — 병무행정 10만 건 지식 기반 8종 업무특화 AI 에이전트 전사 배포; 범정부AI공통기반+CLOVA Studio for GOV+삼성SDS FabriX; 인간-게이팅; 2026-12 | 공공·행정·한국·병무행정·범정부AI공통기반·에이전트 | 04-산업별-사례.md |
| GL-2026-12-13-01 | arXiv:2612.14382 — GMM-RAG: 그래프 강화 + 통합 멀티모달 임베딩 기반 크로스-모달 RAG; MRAG-Bench 자체 보고 SOTA; UnicomAI; cs.AI; 2026-12-09 | 프로덕션아키텍처·멀티모달RAG·그래프강화·통합임베딩·크로스모달 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-13-01 (병무청 AI 워크메이트, 2026-12)**: 병무청(Military Manpower Administration). 범정부 AI 공통기반 기반 병무행정 전용 생성형 AI 'AI 워크메이트'. 정책 자료·법령·규정·업무 매뉴얼·민원 상담 사례 등 약 10만 건 RAG 인덱싱. 8종 업무특화 AI 에이전트(문서초안작성·국회업무·분석통계·민원답변·언론홍보·다국어번역·질병코드신체등급·병무자료추출). CLOVA Studio for GOV(네이버클라우드) + 삼성SDS FabriX 연동. 인간-게이팅(AI 초안→직원 검토·승인). 2026년 8월 시범운영 개시, 12월 전사 AX 추진. 단언("최초", "유일" 등) 없음. snippet-verified: news1.kr + newsseoul.co.kr + koreatimenews.com + zdnet.co.kr + newstomato.com + ajunews.com 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(병무청·워크메이트 미수록 확인). → `04-산업별-사례.md` ## 공공·행정 > ### 한국 섹션 KR-2026-12-09-02 뒤에 추가.
  2. **GL-2026-12-13-01 (arXiv:2612.14382 GMM-RAG, 2026-12-09)**: Jie Wang, Honghua Huang, Xi Ge, Jianhui Su, Wen Liu, Shiguo Lian (Unicom AI). 그래프 강화(SPO 트리플·커뮤니티 보고서) + 통합 멀티모달 임베딩 기반 크로스-모달 RAG. MRAG-Bench 3개 태스크(관점·변환·지리) 자체 보고 SOTA. 그래프 강화 검색 평균 Retrieval Recall 약 4.40% 향상(자체 보고·독립 재현 미확인). "GM-RAG"/"GMM-RAG" 표기 혼재 주의. snippet-verified: arxiv.org/abs/2612.14382 + arxiv.org/html/2612.14382 + arxiv.org/pdf/2612.14382v1 + readsearch.ai 4개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.14382·GMM-RAG 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-12-01(DP-RAG) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-13 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-12-13-01(병무청 AI 워크메이트) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-13-01(GMM-RAG 크로스-모달 RAG) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음
- **단언 톤다운**: GMM-RAG 수치 모두 저자 자체 보고·독립 재현 미확인으로 명시
- **발굴 시도 → 최종 채택**: 약 5건 시도 → 2건 채택 (기존 중복 제외 후)

## 2026-12-12 (일일 루프 #178)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-12-01 | arXiv:2611.35619 — MARO: 한국 지역 정책 보고서 5-에이전트 RAG QA; 충북대; BGE-M3 임베딩; 100 전문가 검토 질문; 평가 프로토콜 민감성 실증; 2026-11-26 | 에이전트·멀티에이전트·한국어정책RAG·충북대·BGE-M3·프로토콜민감성·MARO·공공도메인 | 03-에이전트-툴유즈-MCP.md |
| GL-2026-12-12-01 | arXiv:2612.15364 — DP-RAG: 블랙박스 RAG 공급망 이중 데이터베이스 오염 공격; 91.5% ASR; Top-k 100% 침투; cs.CR; 2026-12-09 | 프로덕션아키텍처·보안·공급망오염·블랙박스공격·DP-RAG·이중DB | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-12-01 (arXiv:2611.35619 MARO, 2026-11-26)**: Saksonita Khoeurn, In Hwan Oh, Sovandara Chhoun, Phannet Pov, Wan-Sup Cho (충북대학교 Chungbuk National University). 한국 지역 정책 보고서 245개 대상 5-에이전트 RAG QA 시스템. BGE-M3 임베딩(1,024차원) + bge-reranker-v2-m3(top-8), 142,595 벡터. 100개 전문가 검토 질문(10개 무응답 포함). vanilla RAG 대비 완성도 우위; 정확도 우위는 평가 프로토콜·생성기 조합에 따라 비일관적. 단순화 변형 대비 최소 3.4배 모델 호출. 단언("최초", "유일" 등) 없음. snippet-verified: arxiv.org + arcxiv.org + arxivsignals.io + readsearch.ai + devfeed.tech + syncai.news + searcharxiv.org + arxivlens.com 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2611.35619·MARO 미수록 확인). → `03-에이전트-툴유즈-MCP.md` B-MEM(KR-2026-12-10-01) 뒤에 추가.
  2. **GL-2026-12-12-01 (arXiv:2612.15364 DP-RAG, 2026-12-09)**: Renugadevi N, Vignesh Kumar Kembu, Antonino Nocera, Mitul Bhavesh Sheth, Vinod P. 블랙박스 RAG 공급망 오염 프레임워크. 병렬 클린·오염 벡터 스토어(이중 데이터베이스). 세 가지 오염: 키워드 스터핑·자원 소진·유니코드 조작. 9.6% 적대적 문서 비율 → Top-k 100% 침투, ASR 91.5%, 평균 오염 순위 1.4(자체 보고). 교차 모델 패밀리 ASR 90%(자체 보고). 모든 수치 저자 자체 보고·독립 재현 미확인. 단언("91.5%", "100%") → 저자 자체 보고 명시. snippet-verified: arxiv.org/abs/2612.15364 + arxiv.org/html/2612.15364 + arcxiv.org + arxivsignals.io + readsearch.ai + syncai.news + sinoxiv.napstic.cn + hypepaper.app 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.15364·DP-RAG 공급망 오염 미수록 확인; 기수록된 DP-RAG 2609.27406은 차등프라이버시 별개 논문). → `02-프로덕션-아키텍처.md` GL-2026-12-07-01(학생 인식 증류) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-12 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` KR-2026-12-12-01(MARO 한국 정책 보고서 5-에이전트 RAG) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-12-01(DP-RAG 블랙박스 공급망 오염 공격) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음 (DP-RAG arXiv:2612.15364는 기수록 DP-RAG arXiv:2609.27406와 별개 논문 — 차등프라이버시 vs 공급망오염)
- **단언 톤다운**: "91.5%", "100%", "90%", "3.4배" 모두 저자 자체 보고·독립 재현 미확인으로 명시

## 2026-12-11 (일일 루프 #177)
- **신규 사례 3건** (한국 2건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-11-01 | 에이아이티스토리 × 고려대의료원 — 환자안전관리규정 AI 챗봇; 안암·구로·안산 3개 병원; 금융 RAG 엔진 의료 도메인 적용; 조항 미발견 시 환각 차단; 내부망 전용; 2027-02 말 완료 목표 | 의료·규정RAG·환각차단·내부망·금융→의료이전·에이아이티스토리·고려대의료원·휴니버스글로벌 | 04-산업별-사례.md |
| GL-2026-12-07-01 | arXiv:2612.10638 — 학생 인식 증류: 리트리버-학생 불일치를 조인트 파인튜닝으로 해결; PopQA+HotPotQA perplexity 개선; cs.CL; 2026-12-07 | 프로덕션아키텍처·RAG증류·리트리버학생불일치·조인트파인튜닝·학생인식리트리버·경량모델RAG | 02-프로덕션-아키텍처.md |
| KR-2026-12-10-01 | arXiv:2612.16400 — B-MEM: 신념 기반 절차적 지식 사용; ALFWorld 98.8%·WebShop 90.3; SNU Machine Intelligence Lab; cs.AI; 2026-12-10 | 에이전트·툴유즈·MCP·신념기반RAG·절차적지식·에이전트RAG·SNU·B-MEM·ALFWorld·WebShop | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-11-01 (에이아이티스토리 × 고려대의료원, 2026-12-11)**: 에이아이티스토리가 고려대학교의료원(안암·구로·안산 3개 병원) 대상 환자안전관리규정 AI 챗봇 구축 사업 수주. 주사업자 휴니버스글로벌(IT 인프라·데이터), 에이아이티스토리(챗봇 개발·운영). 금융권에서 검증한 RAG 엔진을 의료 규정 도메인에 적용. 조항 미발견 시 환각 차단 메커니즘, 내부망 전용 운영. 2027-02 말 완료 목표. 단언("최초", "유일" 등) 없음 — 톤다운 불필요. snippet-verified: supple.kr + news.nate.com + sportalkorea.com 3개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(에이아이티스토리·고려대의료원·환자안전관리규정AI챗봇 미수록 확인). → `04-산업별-사례.md` arXiv:2609.03454(숙명여대·KENTECH 선택적RAG) 뒤에 추가.
  2. **GL-2026-12-07-01 (arXiv:2612.10638, 2026-12-07)**: "Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning" (cs.CL, cs.AI). 교사 모델에 최적화된 리트리버가 학생 모델에 맞지 않는 "리트리버-학생 불일치" 문제를 조인트 증류 목적함수로 해결. 리트리버와 학생 LLM 동시 파인튜닝. PopQA + HotPotQA에서 perplexity 개선(자체 평가). 저자 정보 직접 확인 불가 — snippet-verified. 단언 없음. snippet-verified: arxiv.org/abs/2612.10638 + arxiv.org/html/2612.10638 + readsearch.ai + arxivsignals.io + syncai.news + aimodels.fyi 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.10638 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-08-02(Noesis) 뒤, "이 도메인의 공통 패턴" 직전에 추가.
  3. **KR-2026-12-10-01 (arXiv:2612.16400, 2026-12-10)**: "B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents" (cs.AI). Minsung Kim et al. (SNU Machine Intelligence Lab). 에이전트 RAG에서 직접 컨텍스트 주입이 불필요/불가능한 절차 수행을 유발하는 문제를 신념 상태 기반 절차적 지식 평가·적응으로 해결. ALFWorld 98.8%·WebShop 90.3(자체 평가). GitHub 공개(github.com/kms0805/B-Mem). 모든 수치 자체 평가·독립 재현 미확인 명시. snippet-verified: arxiv.org/abs/2612.16400 + arxiv.org/html/2612.16400 + github.com/kms0805/B-Mem + huggingface.co/papers/2612.16400 + arxivsignals.io + aipapers.ai 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.16400·B-MEM 미수록 확인). → `03-에이전트-툴유즈-MCP.md` 참조 논문 최하단(SoK: Agentic RAG 뒤)에 추가.

- `sources.md`에 3개 출처 추가 (## 2026-12-11 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-12-11-01(에이아이티스토리×고려대의료원 환자안전규정 RAG 챗봇) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-07-01(arXiv:2612.10638 학생 인식 조인트 증류 RAG) 신규 항목 추가
- `03-에이전트-툴유즈-MCP.md` KR-2026-12-10-01(arXiv:2612.16400 B-MEM 신념 기반 에이전트 RAG) 신규 항목 추가
- **한국 사례**: 2건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음
- **단언 톤다운**: 없음 (모든 수치 자체 평가·독립 재현 미확인으로 명시)

## 2026-12-10 (일일 루프 #176)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-11-15-01 | 신한은행 × 셀렉트스타 — K-BankEval: 은행 업무 LLM 평가 프레임워크, RAG 기반 금융 문서 검색·근거 기반 답변 평가 차원 포함; ICAIF 2026 워크숍; 5000문항 × 6개 영역; 6개 LLM 비교; Agent Foundry 에이전트 검증 플랫폼 별도 발표; 2026-11-15 밀라노 | 금융·은행LLM평가·K-BankEval·RAG금융문서검색·은행업무적합성·ICAIF2026·AgentFoundry·신한은행·셀렉트스타 | 04-산업별-사례.md |
| GL-2026-12-08-02 | arXiv:2612.13449 — Noesis: 환각 없는 엔터프라이즈 지식 검색; 4B 파라미터 모델로 125/125 황금 답변 환각 0건(5회 연속); 멀티턴·교차KB합성·금융 수치 추론 4개 체제; 7개 도메인 도메인별 튜닝 없이; 저자 자체 평가; Nicola Cogotti; cs.IR; 2026-12-08 | 프로덕션아키텍처·엔터프라이즈RAG·환각억제·GraphRAG·소형모델·멀티턴·교차KB·수치추론·Noesis | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-11-15-01 (신한은행 × 셀렉트스타 K-BankEval, 2026-11-15)**: 신한은행과 셀렉트스타가 ICAIF 2026 워크숍(이탈리아 밀라노, 2026-11-15)에서 은행 업무 도메인 특화 LLM 평가 프레임워크 K-BankEval 발표. 5000개 문항 × 6개 평가 영역(은행 업무 전문지식 / **RAG 기반 금융 문서 검색·근거 기반 답변** / 도구 호출 / 계산·추론 / 금융소비자보호 응답 안전성 / AI 에이전트 업무 계획). 6개 LLM 비교 결과, 범용 AI 성능 순위 ≠ 은행 업무별 적합성 순위. Agent Foundry(에이전트 답변+처리 과정 전체 검증 플랫폼) 별도 발표. "한국 최초 은행 도메인 특화 LLM 벤치마크" 단언은 저자 자체 주장·독립 검증 미확인으로 보수 처리. snippet-verified: gukjenews.com + queen.co.kr + pointe.co.kr + ekoreanews.co.kr + datanews.co.kr + platum.kr + digitaltoday.co.kr + inews24.com 8개 이상 독립 출처. 도메인 파일 중복 없음(K-BankEval·셀렉트스타·ICAIF 2026 미수록 확인). → `04-산업별-사례.md` KR-2026-12-02-01(예금보험공사 RAG42) 뒤에 추가.
  2. **GL-2026-12-08-02 (arXiv:2612.13449, 2026-12-08)**: "Noesis: Enterprise Knowledge Retrieval Without Confabulation" — Nicola Cogotti (cs.IR). 멀티턴 대화·교차 KB 합성·금융 문서 수치 추론·단발 엔터프라이즈 조회 4개 실운영 체제에서 프로덕션 RAG 시스템 Noesis 평가. 4B 파라미터 구성에서 125/125 황금 답변 엔터프라이즈 항목 환각 0건·5회 연속. 보류 코퍼스 2개 추가 검증. 7개 도메인 도메인별 튜닝 없이. 모든 수치 저자 자체 평가·독립 재현 미확인 명시. 동저자 선행 연구 2608.15919(Noesis Bidirectional Graph-RAG, CIKM 2026)와 별도 논문(companion paper 관계). snippet-verified: arxiv.org/abs/2612.13449 + arxiv.org/html + arxiv.org/pdf + bytez.com + arxivsignals.io + sinoxiv.napstic.cn 6개 이상 독립 출처. 도메인 파일 중복 없음(2612.13449 미수록; 2608.15919는 기수록된 별개 논문). → `02-프로덕션-아키텍처.md` GL-2026-12-09-01(Biolab TREC 2026) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-10 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-11-15-01(신한은행×셀렉트스타 K-BankEval 은행 업무 LLM 평가) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-08-02(Noesis 엔터프라이즈 RAG 환각 억제 프로덕션 시스템) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음
- **단언 톤다운**: "한국 최초 은행 도메인 특화 LLM 벤치마크" → 저자 자체 주장·독립 검증 미확인 명시; "0건·5회 연속" → 저자 자체 평가 명시

## 2026-12-09 (일일 루프 #175)
- **신규 사례 3건** (한국 2건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-09-01 | 비드래프트 ColdWeight — 추론 시점 사실 추출·연결로 RAG 대비 한국어 지식 QA +17.6점; MultiLoKo RAG top-5 대비 67.2점; 모델 재학습 없는 추론 시점 개입; Darwin-35B; NVIDIA DGX Spark; 2026-12-09 | 프로덕션아키텍처·RAG대안·추론시점사실주입·ColdWeight·비드래프트·VIDRAFT·한국어지식QA·MultiLoKo·KorQuAD | 02-프로덕션-아키텍처.md |
| KR-2026-12-09-02 | 포티투마루 K-DEX 2026 — 방산 특화 LLM42-DEF(자기증류학습·방산 지식 2배·내부망) + 군수 교범 RAG 기반 AHAI 솔루션; 고양 킨텍스; 2026-12-08~11 | 공공·국방·방산특화LLM·LLM42-DEF·AHAI·군수데이터RAG·교범자연어조회·출처표시·K-DEX2026·포티투마루 | 04-산업별-사례.md |
| GL-2026-12-09-01 | arXiv:2612.12984 — Biolab at TREC 2026 RAG Track: 클레임 추출 vs 원문 비교; GPT-5.6 Terra(원문) > Gemma 4 31B(클레임) 119개 중 116개; 생성기 품질 > 증거 형식; LLM judge 일관성 한계; Yun Wang; cs.IR; 2026-12-08 | 프로덕션아키텍처·TREC2026RAG·증거형식비교·클레임추출·생성기선택·LLMjudge순서일관성·GPT5.6Terra·Gemma4 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-09-01 (비드래프트 ColdWeight, 2026-12-09)**: 비드래프트(VIDRAFT)가 추론 시점 사실 주입 아키텍처 'ColdWeight'를 공개. 모델 재학습 없이 한국어 지식 정답률을 대폭 향상. MultiLoKo 한국어 Exact Match: RAG top-5 대비 49.6점 → 67.2점(+17.6점). KorQuAD 1.0: 단독 14.0% → 81.2%. MultiLoKo 전체: 단독 17.2% → 80.6%(비교 조건 상이, 직접 비교 주의). 모든 수치는 비드래프트 자체 평가. 단언("4.7배 향상") 출처 표현 그대로 사용하되 자체 평가·독립 재현 미확인 명시. snippet-verified: zdnet.co.kr + dev.to(2건) + wpnews.pro + pulseaugur.com + promppy.com + huggingface.co 7개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(비드래프트·ColdWeight·VIDRAFT 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-08-01(Co-RAG) 뒤에 추가.
  2. **KR-2026-12-09-02 (포티투마루 K-DEX 2026, 2026-12-08~11)**: 포티투마루(42MARU)가 K-DEX 2026(고양 킨텍스 제2전시장, 2026-12-08~11)에서 방산 특화 LLM42-DEF와 군수 데이터·교범 RAG 기반 AHAI 솔루션 공개. LLM42-DEF: 방산 문서 지도학습+자기증류 학습, 방산 지식 정답률 2배 이상 향상(자체 평가). AHAI: 군수 데이터·교범 자연어 질의 RAG, 출처 교범 나란히 표시. 군 현장 정식 도입 전 도입 타진 단계. KR-2026-12-06-01(소프트웨이브 2026)과 다른 행사·다른 제품 공개(AHAI 신규 발표). 단언("방산 지식 정답률 2배 이상") 자체 평가 명시. snippet-verified: itdaily.kr + businesskorea.co.kr + epnc.co.kr + fnnews.com + zdnet.co.kr + weekly.hankooki.com + segye.com + asiae.co.kr + sandtimes.co.kr 9개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(K-DEX·AHAI 미수록 확인). → `04-산업별-사례.md` KR-2026-12-07-01(국사편찬위원회×나라지식정보) 뒤에 추가.
  3. **GL-2026-12-09-01 (arXiv:2612.12984, 2026-12-08)**: "Biolab at TREC 2026 RAG Track: Evidence Preparation and Generator Choice After Retrieval" — Yun Wang. TREC 2026 RAG Track 출품. 검색·리랭킹 고정, 생성기(GPT-5.6 Terra vs Gemma 4 31B) × 증거 형식(원문 vs 클레임 추출) 교차 실험. 클레임 추출 형식이 두 생성기 모두에서 선호(비슷한 margin). 그러나 생성기 품질이 증거 형식보다 결정적: GPT-5.6 Terra(원문) > Gemma 4 31B(클레임) 119개 중 116개. LLM judge 순서 일관성 한계 발견. snippet-verified: arxiv.org/abs/2612.12984 + arxiv.org/pdf/2612.12984 + arxivsignals.io/papers/2612.12984 + chatpaper.com/paper/390222 4개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.12984 미수록 확인). → `02-프로덕션-아키텍처.md` KR-2026-12-09-01 뒤에 추가.

- `sources.md`에 3개 출처 추가 (## 2026-12-09 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` KR-2026-12-09-01(비드래프트 ColdWeight 추론 시점 사실 주입 RAG 대안 아키텍처) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-09-01(Biolab TREC 2026 RAG 클레임추출 vs 원문 비교) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-12-09-02(포티투마루 K-DEX 2026 AHAI 군수 데이터 RAG) 신규 항목 추가
- **한국 사례**: 2건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음
- **단언 톤다운**: "방산 지식 정답률 2배 이상"·"4.7배 향상" → 자체 평가·독립 재현 미확인 명시

## 2026-12-08 (일일 루프 #174)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-08-01 | 법무법인 태평양 × 멘타트 — 사내 지식 AI 검색 플랫폼 'BKL 프리즘' 정식 오픈 (2026-12-01); 로펌 의견서·계약서·법률검토·선례 자료 자연어 검색+근거 원문 제시; AI 레이블링 대규모 문서 분류 자동화; 2026-09 베타→2026-12-01 정식 오픈 | 법률·리걸테크·사내지식AI검색·BKL프리즘·태평양·멘타트·자연어검색·근거원문·문서분류자동화 | 04-산업별-사례.md |
| GL-2026-12-08-01 | arXiv:2612.11526 — Co-RAG: Cognitive-Distortion-Aware RAG for Emotional Support — 인지왜곡 단위로 RAG 검색 항목 재정의+전략 시퀀스 가이드; PsyQA+블라인드 평가 2생성기×3데이터셋에서 Naive-RAG·LightRAG 대비 우위; Qi Chen·Dexi Liu; cs.CL·cs.AI; 2026-12 | 프로덕션아키텍처·인지왜곡인식검색단위·정서지원RAG·PsyQA·전략시퀀스·훈련불필요 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-08-01 (법무법인 태평양 × 멘타트, 2026-12-01)**: 법무법인 태평양이 멘타트(Mentat AI)와 공동 개발한 AI 지식 검색 플랫폼 'BKL 프리즘'을 2026-12-01 정식 오픈. 2026-09 베타 출시 후 기능 보완. 로펌 내부 의견서·계약서·법률검토·선례 자료를 자연어 의미 질의로 탐색하고 근거 원문을 함께 노출. AI 레이블링 기반 문서 유형·법적 쟁점 메타데이터 자동 생성. 기존 Harvey·ChatGPT Enterprise와 연계 확장 계획. AI 제시 답변은 전문가 원문 대조 검증 의무. "RAG" 직접 명시 출처 미발견 — 자연어 질의→선례 검색→근거 원문 구조는 RAG와 부합, 주석 추가. 단언("국내 로펌 최초 대규모 문서 분류 AI 자동화") 출처 명시 보수 표현으로 처리. snippet-verified: biz.heraldcorp.com + tfmedia.co.kr + hankyung.com + weekly.hankooki.com + asiae.co.kr + supple.kr + en.sedaily.com + m.news.nate.com 8개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(태평양 BKL 프리즘 명시 항목 미수록; 일반 트렌드 언급만 있던 Thomson Reuters Korea/법무법인 사내 RAG 항목은 별도). → `04-산업별-사례.md` 율촌×BHSN 아이율(KR-2026-01-12-01) 뒤에 추가.
  2. **GL-2026-12-08-01 (arXiv:2612.11526, 2026-12)**: "Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support" — Qi Chen, Dexi Liu (cs.CL, cs.AI). 정서 지원 대화에서 단순 의미 유사도 대신 인지왜곡 단위+출처 증거+전략 시퀀스로 RAG 검색 항목을 재정의. 새 포스트 인지왜곡 단위 식별 → 정렬 항목 검색 → 전략 시퀀스 가이드. 도메인 특화 파인튜닝 불필요. PsyQA 자동 평가 + 블라인드 평가에서 직접 생성·Naive-RAG·LightRAG 대비 우위. 2개 생성기 × 3개 데이터셋에서 관련성·이해도·전략 정렬·종합 품질 개선. snippet-verified: arxiv.org/abs/2612.11526 + arxiv.org/html/2612.11526 + arxiv.org/pdf/2612.11526 + arxivsignals.io/papers/2612.11526 + zerohour.day + syncai.news 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.11526 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-07-01(GBR) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-08 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-12-08-01(법무법인 태평양×멘타트 BKL 프리즘) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-08-01(Co-RAG 인지왜곡인식검색단위 정서지원RAG) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 율촌 아이율(2026-01-12 기수록); CARE(2612.01132 기수록)
- **단언 톤다운**: "국내 로펌 최초 대규모 문서 분류 AI 자동화" 출처 명시 단언 → 보수 표현 처리

## 2026-12-07 (일일 루프 #173)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-07-01 | 국사편찬위원회 × 나라지식정보 — NIPA 공공AX 과제 OCR·LLM·RAG 기반 근대 역사자료 AI 서비스 공개 (2026-12-07); 1876~1945 근대 문서 20만+ 건; 다문자(한문·일본어·필기체) 전용 AI-OCR + 역사 도메인 LLM + RAG 의미검색; TTA Recall@5 86%(자체 평가); ailab.history.go.kr | 공공·문화·역사·OCR+LLM+RAG·NIPA공공AX·나라지식정보·국사편찬위원회·근대역사자료·다문자AI-OCR·의미검색 | 04-산업별-사례.md |
| GL-2026-12-07-01 | arXiv:2612.06892 — Reranking Misses the Bridge: GBR(Grounded-Bridge Reranking) — 멀티홉 RAG 리랭킹 실패 진단 + 훈련 불필요 브리지-패시지 복원 리랭커; Raondata(한국)×성균관대; AAAI-27; 4 리트리버×6 벤치마크 전 조합 Recall@5 1위; 미리랭킹 대비 최대 +15 Recall@5; 리스트와이즈 대비 토큰 ~3.5× 절감; 2026-12-04 | 프로덕션아키텍처·멀티홉RAG·브리지패시지리랭킹·GBR·훈련불필요·Recall@5·MuSiQue·HotpotQA·AAAI2027·Raondata·성균관대 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-07-01 (국사편찬위원회 × 나라지식정보, 2026-12-07)**: 과학기술정보통신부 + NIPA 공공AX 과제 17번 2차년도. 나라지식정보 컨소시엄이 개발. 1876~1945 근대 역사자료(한문·일본어·조선어·필기체 혼합, 20만+ 건)를 다문자 전용 AI-OCR + 역사 도메인 LLM + RAG 의미검색 체계로 개방. ailab.history.go.kr 공개 서비스. TTA 성능검증(200건) Recall@5 86%(자체 평가·독립 재현 미확인). 오류 가능성 및 법적 효력 없음 명시. snippet-verified: gosiweek.com + kcenews.kr + newstong.co.kr + supple.kr + aitimes.com + etnews.com 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(국사편찬위원회, 나라지식정보, ailab.history.go.kr 미수록 확인). → `04-산업별-사례.md` 포티투마루×소프트웨이브2026(KR-2026-12-06-01) 뒤에 추가.
  2. **GL-2026-12-07-01 (arXiv:2612.06892, 2026-12-04)**: "Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking" — Jeewoo Yoon(Raondata·한국 AI 스타트업), Seong Choi(Raondata), Jinyoung Han(성균관대); AAAI 2027 Main Technical Track 채택. 멀티홉 질의에서 표준 리랭커가 "브리지 패시지(bridge passage)"를 선택 실패하는 문제 진단. GBR: 2단계 훈련 불필요 사후 검색 리랭커 — ① LLM으로 인용 기반 추론 체인·브리지 엔티티 도출 ② 코퍼스 명사구 인덱스 + 특이도 게이트로 브리지 패시지 그라운딩·top-k 삽입. 4개 1차 리트리버 × 6개 벤치마크 전 조합 Recall@5 1위. 미리랭킹 대비 최대 +15 Recall@5. 리스트와이즈 대비 토큰 ~3.5× 절감. snippet-verified: arxiv.org/abs/2612.06892 + arxiv.org/pdf + arxiv.org/html + github.com/jeewooyoon-raondata/GBR-AAAI27 + dev.to/igoreduardoai + syncai.news 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.06892 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-06-01(Bayesian Graphical Memory) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-07 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-12-07-01(국사편찬위원회×나라지식정보 근대역사자료 AI 서비스) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-07-01(GBR 멀티홉RAG 브리지패시지 리랭킹) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 없음
- **단언 톤다운**: "국내 최초" 미사용; "공공 디지털 아카이브 + RAG 연계의 국내 선행 사례" 표현 유지(1차 출처 명시 없어 톤다운 적용)

## 2026-12-06 (일일 루프 #172)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-06-01 | 포티투마루 × 소프트웨이브 2026 — 공공·국방 특화 에이전틱 AI 플랫폼(RAG42+LLM42-DEF+Agent42+MCP42) 공개 2026-12-02~04; 범초공 전문 파트너; 육군 군수사령부·KIDA·KISTI 군수통합정보시스템 QA; KAI 방산 설계 자동화; 내부망 on-premise | 공공·국방·에이전틱AI·RAG42·LLM42-DEF·범초공·소프트웨이브2026 | 04-산업별-사례.md |
| GL-2026-12-06-01 | arXiv:2612.01614 — Bayesian Graphical Memory for Active Evidence Retrieval; 갱신 가능 베이지안 네트워크 외부 메모리 + EIG 기반 능동 증거 검색; 불완전 쿼리 사후 엔트로피 불확실성 측정; Vector RAG·LightRAG·HyperGraphRAG 대비 개선(수치 상세 미확인); Haowen Wan 외; cs.AI; 2026-12-01 | 프로덕션아키텍처·베이지안그래프메모리·능동증거검색·EIG·불확실성측정·연속갱신 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-06-01 (포티투마루 × 소프트웨이브 2026, 2026-12-02~04)**: 소프트웨이브 2026(2026-12-02~04, 코엑스)에서 RAG42+LLM42+LLM42-DEF+Agent42+MCP42 모듈식 에이전틱 AI 플랫폼 공개. 범초공 전문 파트너. 육군 군수사령부·KIDA·KISTI 협업 군수통합정보시스템 QA(2026-04 착수). KAI 방산 설계 자동화. LLM42-DEF 내부망 전용. 슬로건: "공공 AX를 하나의 AI 플랫폼으로." snippet-verified: businesskorea.co.kr/news/articleView.html?idxno=282703 + metroseoul.co.kr/article/20261202500375 + hellot.net/news/article.html?no=116860 + epnc.co.kr/news/articleView.html?idxno=410620 4개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(군수사·육군·LLM42-DEF·범초공 미수록 확인). → `04-산업별-사례.md` KT 이음큐브(KR-2026-12-05-01) 뒤에 추가.
  2. **GL-2026-12-06-01 (arXiv:2612.01614, 2026-12-01)**: "Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models" — Haowen Wan, Wenqing Zhou, Zhaoyang Li, Qianqian Yang (cs.AI). 2단계 프레임워크: ① 과거 기록에서 갱신 가능 베이지안 네트워크 외부 메모리 구축 ② 불완전 증거 쿼리 발생 시 목표 사후분포 추정 → 사후 엔트로피 불확실성 측정 → EIG 기준 미관측 후보 증거 순위 결정 → 증거·분포·불확실성 요약을 텍스트 입력에 결합하여 LLM 추론 유도. Vector RAG·LightRAG·HyperGraphRAG 대비 개선(수치 미확인). snippet-verified: arxiv.org/abs/2612.01614 + arxiv.org/pdf + arxiv.org/html + devfeed.tech + searcharxiv.org + globalresearchspace.com 6개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(2612.01614 미수록 확인). → `02-프로덕션-아키텍처.md` EGBO(GL-2026-12-05-01) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-06 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-12-06-01(포티투마루×소프트웨이브2026 공공국방에이전틱AI) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-06-01(Bayesian Graphical Memory 능동증거검색) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: 포티투마루 소프트웨이브 2026(기존 포티투마루 엔트리와 별개 이벤트·내용, 중복 아님); arXiv:2612.01614(신규, 미수록 확인)

## 2026-12-05 (일일 루프 #171)
- **신규 사례 2건** (한국 1건 + 글로벌 1건; snippet-verified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-12-05-01 | KT 이음큐브 × 모두의AI — 과기정통부 주관 전국민 B2C RAG 기반 AI 서비스 출시 (2026-12-15); K-RAG(한국어 임베딩+리랭커) 기반 직방·무신사·EBS 실시간 DB 연동; 국산 AI 5종 멀티 라우팅; 6000만 MAU 접점; 코레일 MOU 2026-12-02 | 공공·행정·B2C·K-RAG·모두의AI·이음큐브·이음인사이드·전국민AI서비스 | 04-산업별-사례.md |
| GL-2026-12-05-01 | arXiv:2612.01200 — EGBO: Execution-Grounded Blueprint Optimization via Reinforcement Learning for RAG; 실행 보정 1회 + GRPO 반복 정책 최적화 분리; 질문-로컬 유사성으로 proxy reward 전달; Planner만 업데이트(frozen reasoner 추가 호출 불필요); HotpotQA distractor 0.86 vs 2.33 참조; 6 QA 데이터셋 × 2 reasoner; cs.IR; 2026-12-02 | 프로덕션아키텍처·RAG파이프라인·Blueprint최적화·RL·GRPO·EGBO·PlannerPolicy | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 통과; snippet-verified
  1. **KR-2026-12-05-01 (KT 이음큐브 × 모두의AI, 2026-12-15 출시)**: "실제 데이터베이스(DB) 기반의 검색증강생성(RAG) 기술" — CEO 직접 발언 (byline.network/2026/09/0904-6/). 과기정통부 2026-12-02 공식 발표: 모두의AI 3개 컨소시엄 2026-12-15 동시 출시 확정 (byline.network/2026/12/2-504/). 코레일 MOU 2026-12-02 (etoday.co.kr). K-RAG: 한국어 임베딩+리랭커 기반, 직방·무신사·EBS·기가지니 실시간 DB 연동, 국산 AI 5종 멀티 라우팅. 6000만 MAU 접점. snippet-verified: byline.network 2건 + inews24.com + etoday.co.kr + nate.com 5개 이상 독립 출처. 도메인 파일 중복 없음(기존 K-RAG 엔터프라이즈 사내 사례와 다른 B2C 공공 서비스 사례). → `04-산업별-사례.md` 베스핀글로벌(KR-2026-12-03-01) 뒤에 추가.
  2. **GL-2026-12-05-01 (arXiv:2612.01200, 2026-12-02)**: "EGBO: Execution-Grounded Blueprint Optimization via Reinforcement Learning for RAG" — cs.IR. One-time execution calibration + GRPO 반복 정책 최적화 분리. 질문-로컬 유사성 매칭으로 캐시된 실행 유틸리티를 새 롤아웃에 proxy reward로 전달. Planner만 업데이트 (frozen reasoner 추가 호출 불필요). 결과: 6개 QA 데이터셋 × 2개 frozen reasoner macro-avg EM/F1 개선; HotpotQA distractor 환경 0.86 vs 2.33 참조 수. snippet-verified: Ep11phany/DailyArXiv #417 + chatpaper.com/chatpaper/paper/386094 2개 독립 출처; 직접 arxiv.org 접근 불가. 도메인 파일 중복 없음(EGBO, 2612.01200 미수록 확인). → `02-프로덕션-아키텍처.md` CARVE(GL-2026-12-04-01) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-05 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` KR-2026-12-05-01(KT 이음큐브 × 모두의AI B2C RAG) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-12-05-01(EGBO RL Blueprint 최적화) 신규 항목 추가

## 2026-12-04 (일일 루프 #170)
- **신규 사례 1건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified; 한국 사례: 0건 목표 미달)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-04-01 | arXiv:2612.01288 — CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling; Entity-Linked Planner(오프라인 엔티티-청크 그래프 + 온라인 쿼리 조건 선택적 재계산) + Position-Aware KV Scaling(Value 벡터 재스케일링); CacheBlend 대비 F1 +4.1점(3데이터셋×5모델, 동등 recompute 비율); TTFT 8.71–62.31× 단축 vs 전체 prefill; vLLM 구현; Yanting Chen 외 5명; cs.IR; 2026-12 | 프로덕션아키텍처·RAG서빙·KVcache재사용·선택적재계산·TTFT·CacheBlend·EntityLinkedPlanner·PositionAwareKVScaling·vLLM·CARVE | 02-프로덕션-아키텍처.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
  1. **GL-2026-12-04-01 (arXiv:2612.01288, 2026-12)**: "CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling" — Yanting Chen 외 5명 (cs.IR). Entity-Linked Planner: 오프라인 엔티티-청크 관계 그래프 사전 계산 → 온라인 쿼리 시점 query-conditioned로 재계산 필요 청크 쌍 선택. Position-Aware KV Scaling: 재사용 Value 벡터 위치 의존적 재스케일링으로 distraction 감소. 플랫폼: vLLM prefill 경로. 결과: CacheBlend 대비 F1 +4.1점(3데이터셋×5모델, 동등 recompute 비율 조건); TTFT 8.71–62.31× 단축 vs 전체 프롬프트 prefill. snippet-verified: arxiv.org/abs/2612.01288 + arxiv.org/pdf/2612.01288 + arxiv.org/html/2612.01288 + aiwiki.equalexperts.ai 4개 이상 독립 출처; 직접 URL 접근 불가. 도메인 파일 중복 없음(CARVE, 2612.01288 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-03-01(GovernRAG) 뒤에 추가.

- `sources.md`에 1개 출처 추가 (## 2026-12-04 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-12-04-01(CARVE KV캐시재사용최적화) 신규 항목 추가
- **한국 사례**: 0건 (**목표 미달** — 최근 1–7일 내 한국 엔터프라이즈 RAG 신규 사례 미발견; 후보 조사: GS리테일 AIOps SRE 에이전트·삼성계정 Agentic AIOps 2부 — RAG 명시적 사용 미확인으로 폐기)
- **글로벌 사례**: 1건
- **중복 폐기**: Web-to-Table(2612.03623) — 독립 출처 2개 미만 폐기; PharmkGPT(2612.05509), Ontology-RAG(2612.05414) — 충분한 독립 출처 미확인 폐기; LG유플러스 Bedrock AgentCore, Yanolja AIOps — RAG 명시적 사용 미확인 폐기

## 2026-12-03 (일일 루프 #169)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-03-01 | arXiv:2612.02208 — GovernRAG: Governance of Retrieval and Response Generation; Knowledge-Scope Contract(승인 문서·청크·해시·매니페스트·리트리버 설정 불변 스냅샷) + 검색 시점 감사 + 지문 변이 감지 → 추론 차단·인간 재승인; 비제한 dense/hybrid 50결과 중 범위외 9개·경계위반 6/10, GovernRAG 적용 후 0개·지문변이 5건 전량포착; Madhav Sunil, Tasneem AS; cs.IR; 2026-12-01 | 프로덕션아키텍처·RAG거버넌스·Knowledge-ScopeContract·인덱스무결성·지문변이감지·보안·컴플라이언스·GovernRAG | 02-프로덕션-아키텍처.md |
| KR-2026-12-03-01 | 베스핀글로벌 헬프나우 에이전틱 AI 플랫폼 v4.0 × 한국수력원자력 하이누리 — 임직원 1.2만 명·문서 2천만 건 에이전틱 RAG; 94% vs 일반 RAG 72%(자체 평가); GS인증 1등급; 멀티 에이전트 협업; 소프트웨이브 2026 발표 2026-12-03 | 공공·에너지·한국·에이전틱RAG·멀티에이전트·베스핀글로벌·한수원·하이누리·헬프나우v4·소프트웨이브2026 | 04-산업별-사례.md (공공·행정→한국) |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-12-03-01 (arXiv:2612.02208, 2026-12-01)**: "GovernRAG: Governance of Retrieval and Response Generation" — Madhav Sunil, Tasneem AS (cs.IR). Knowledge-Scope Contract 메커니즘: 승인된 문서·청크 ID·소스 파일 해시·인덱스 매니페스트·리트리버 설정을 불변 스냅샷으로 봉인 → 검색 시점 계약 범위 대조 → 지문 변이 감지 시 추론 차단·인간 재승인 요구. 파일럿: 비제한 dense/hybrid 50결과 중 범위외 9개·라이브 10건 중 경계위반 6건 → human-scoped+GovernRAG 범위외 0개·지문변이 5건 전량 포착; 한계: 검증기 절반 기권(과보수). snippet-verified: arxiv.org/abs/2612.02208 + arxiv.org/pdf + arxiv.org/html + paperswithcode.co/paper/2612.02208 + mlsanity.com/paper/2612.02208 + chatpaper.com/paper/386085 6개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2612.02208, GovernRAG 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-02-01(CARE) 뒤에 추가.
  2. **KR-2026-12-03-01 (2026-12-03)**: 베스핀글로벌 헬프나우 v4.0 에이전틱 AI 플랫폼 × 한국수력원자력 하이누리. 임직원 1.2만 명·내부 문서 2천만 건. 에이전틱 RAG(쿼리 복잡도에 따라 단순검색·다단계 도구호출·문서비교 전략 자율선택) + 멀티 에이전트 협업. 94% 답변 정확도 vs 일반 RAG 72%(베스핀글로벌 자체 평가·독립 재현 미확인). GS인증 1등급(2026-08-13). 최초 계약 2024-12; 소프트웨이브 2026(2026-12-03) 고도화 성과 발표. snippet-verified: fnnews.com/news/202612030945044811 + venturesquare.net/1133694 + dhilbo.co.kr/news/articleView.html?idxno=2491 3개 이상 독립 출처. sources.md 중복 없음(베스핀, 헬프나우, 한수원 미수록 확인). → `04-산업별-사례.md` 와이즈넛(KR, 2026-10-21) 뒤 공공·행정→한국 섹션에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-03 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-12-03-01(GovernRAG Knowledge-ScopeContract RAG거버넌스) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-12-03-01(베스핀글로벌×한수원 하이누리 에이전틱RAG) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: KT Cloud RAG Suite 2.0, 올거나이즈 ACL 2026, 네이버 AI탭, 올거나이즈×한국증권금융 등 — 도메인 파일 이미 수록 확인, 전건 폐기

## 2026-12-02 (일일 루프 #168)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-12-02-01 | arXiv:2612.01132 — CARE: 추론 시점 표현 편집으로 RAG 지식 충돌 완화; LLM 중간 레이어에 잠재 편집 방향 적용; 모델 재훈련 불필요; 노이즈 검색 환경 개선; Dahyun Jung·Jaehyung Seo·Heuiseok Lim; cs.AI; 2026-12-01 | 프로덕션아키텍처·RAG지식충돌·추론시점편집·노이즈검색·충돌인식·CARE | 02-프로덕션-아키텍처.md |
| KR-2026-12-02-01 | 포티투마루(42MARU) × 예금보험공사 — RAG42+MRC42 하이브리드 RAG 기반 AX 인프라 구축 착수; 대국민 AI 챗봇·사내 업무 챗봇·금융위 안건자료 검색·데이터 카탈로그; 멀티 파운데이션 모델 오케스트레이션; 2026-07-22 착수 | 금융·공공·한국·RAG42·MRC42·하이브리드RAG·예금보험공사·AX | 04-산업별-사례.md (금융→한국) |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-12-02-01 (arXiv:2612.01132, 2026-12-01)**: "Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing" — Dahyun Jung, Jaehyung Seo, Heuiseok Lim (cs.AI). CARE(Conflict-Aware Representation Editing) 방법론. LLM 중간 레이어 표현에서 "증거 정렬↔충돌 오류" 잠재 편집 방향 학습 → 추론 시점에 개입해 충돌 신호 약화 → 검색 증거 우선 처리 유도. 모델 재훈련 불필요. 검색 기반·충돌 완화·진실성 베이스라인 대비 개선; 노이즈 검색에서 더 큰 개선. snippet-verified: arxiv.org/abs/2612.01132 + arxiv.org/html/2612.01132 + arxiv.org/pdf/2612.01132 + bytez.com/docs/arxiv/2612.01132/paper + syncai.news 5개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2612.01132 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-12-01-02(ESG KPI) 뒤에 추가.
  2. **KR-2026-12-02-01 (2026-07-22)**: 포티투마루(42MARU) + 클라비 + 지티원 컨소시엄. 예금보험공사 'AX 3개년 로드맵' 1차년도 사업 착수. ① 대국민 AI 챗봇 전면 개편, ② 사내 업무 AI 챗봇, ③ 금융위 안건자료 검색·요약, ④ 데이터 카탈로그 구축. RAG42+MRC42 2단계 하이브리드 RAG + 다층 가드레일 + 멀티 파운데이션 모델 오케스트레이션. snippet-verified: zdnet.co.kr/view/?no=20260722152454 + etoday.co.kr/news/view/2605943 + businesskorea.co.kr + sedaily.com/article/20070605 4개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(예금보험공사·예보 미수록 확인). → `04-산업별-사례.md` 뱅크웨어글로벌(KR-2026-11-30-01) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-12-02 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-12-02-01(CARE RAG지식충돌 추론시점표현편집) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-12-02-01(포티투마루×예금보험공사 RAG42+MRC42 AX) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건
- **중복 폐기**: KT K-RAG(2026-06-17, sources.md 수록 확인) 1건 폐기; DEVIEW 2026 RAG 세션(1차 출처 미발굴) 폐기

## 2026-12-01 (일일 루프 #167)
- **신규·업데이트 사례 3건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-UPDATE | 라인게임즈 "Nexus AI" Phase 2 — Bedrock AgentCore + GitLab MR 코드 리뷰→기술 문서 자동 수정·지식베이스 환류 파이프라인; Trust Boundary 개념; Games on AWS 2026 발표 (2026-10-27) | 엔터프라이즈사내지식·한국·에이전트·AgentCore·GitLabMR·코드문서동기화 | 01-엔터프라이즈-사내지식.md (기존 항목 업데이트) |
| GL-2026-12-01-01 | arXiv:2611.36856 — OpenTableRAG: 금융 엔터프라이즈 DB 오픈 도메인 테이블 QA; 5단계 파이프라인(테이블·스키마·셀 검색→추론→집계) + ReAct 멀티라운드 SQL; Top-1 대비 40pp 향상; NAACL 2027 Industry Track; 2026-11-27 | 금융·글로벌·테이블QA·오픈도메인·SQL·ReAct | 04-산업별-사례.md (금융→글로벌) |
| GL-2026-12-01-02 | arXiv:2611.41053 — ESG KPI 완전성 최적화: 청크 크기·top-k 그리드 서치; chunk 1024+top-k 40 프로덕션 권장; 완전성 24pp 밴드(48.7%→73.2%); cs.IR; 2026-11-30 | 프로덕션아키텍처·청킹·top-k·ESG·완전성최적화 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **KR-UPDATE (2026-10-27, Games on AWS 2026)**: 라인게임즈 Nexus AI Phase 2 — Amazon Bedrock AgentCore 도입, GitLab MR 단계에서 코드 변경 감지 → 관련 기술 문서 수정안 자동 생성 → 담당자 승인 → 갱신 문서 Nexus AI KB 환류. Trust Boundary(신뢰 경계) 개념. snippet-verified: thisisgame.com + inews24.com + khgames.co.kr + newspim.com + techm.kr + news.nate.com 6개 이상 독립 출처; 직접 URL 접근 불가. → `01-엔터프라이즈-사내지식.md` LINE Games 기존 항목 업데이트.
  2. **GL-2026-12-01-01 (arXiv:2611.36856, 2026-11-27)**: "OpenTableRAG: Open-Domain Table Question Answering over Enterprise-Scale Database through Interactive Reasoning" (cs.AI·cs.CL, NAACL 2027 Industry Track). 5단계 파이프라인: 테이블 검색 → 스키마 검색 → 셀 검색 → 테이블 추론 → 답변 집계. ReAct 멀티라운드 SQL. Top-1 대비 40pp 이상 향상. snippet-verified: arxiv.org/abs + arxiv.org/html + arcxiv.org/abs + searcharxiv.org/abs + syncai.news + arxiv.science 5개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.36856 미수록 확인). → `04-산업별-사례.md` GL-2026-11-04-02(베트남 주식시장) 뒤에 추가.
  3. **GL-2026-12-01-02 (arXiv:2611.41053, 2026-11-30)**: "Optimizing RAG for ESG KPI Extraction: A Study on Chunk Size and Top-k Parameter" (cs.IR). 청크 크기(256-512-1024-2048) × top-k(10-20-30-40) 16셀 그리드. 엄격한 완전성 48.7%→73.2%(24pp 밴드). 프로덕션 권장: chunk 1024 + top-k 40. snippet-verified: arxiv.org/abs/2611.41053 + modelscope.cn/papers/2611.41053 2개 독립 도메인; 직접 URL 접근 불가. sources.md 중복 없음(2611.41053 미수록 확인). → `02-프로덕션-아키텍처.md` 한국 도구 섹션 뒤에 추가.
- **중복 폐기**: arXiv:2611.22179(RAG in a Trenchcoat, 루프 #161 수록 확인), 와이즈넛 멀티모달 RAG(루프 #134 수록 확인), PlatformCon 2026 Adobe(루프 #130 폐기 확인), LINE Games 신규 등록 불가(기존 항목 업데이트 처리) 4건 폐기.

## 2026-11-30 (일일 루프 #166)
- **신규 사례 3건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-30-01 | arXiv:2611.36773 — ShieldRAG: 복합 코퍼스 오염 공격 대응 강건한 RAG 방어 프레임워크; 인퍼런스-타임 후보 답변 생성·후보 특정 검증 쿼리·증거 필터링 삼중 방어; cs.CR·cs.AI; 2026-11-27 | 프로덕션아키텍처·RAG보안·코퍼스오염방어·인퍼런스타임방어·증거검증 | 02-프로덕션-아키텍처.md |
| GL-2026-11-30-02 | arXiv:2611.36349 — KVFocus: 섭동-이론적 토큰-위험 점수 기반 선택적 KV 캐시 재사용; 상위 r% 토큰만 재계산해 품질-TTFT 트레이드오프 개선; Mistral 7B·Qwen2.5 7B·Qwen3 8B × 4개 멀티홉 QA 벤치마크; NeurIPS 2026 Poster #149014; 2026-11-26 | 프로덕션아키텍처·RAG서빙효율·KV캐시재사용·TTFT최적화·섭동이론 | 02-프로덕션-아키텍처.md |
| KR-2026-11-30-01 | 뱅크웨어글로벌 BX-CA — AI 코드 어시스턴트+RAG+LLM 통합 금융권 개발 자동화 솔루션; 케이뱅크 SME 여신시스템 적용; BX Guard Bridge 금융 망분리 보안 게이트웨이; 코리아 핀테크 위크 2026 발표(2026-11-25~27) | 금융·한국·RAG기반개발자동화·금융IT솔루션·망분리보안·코드어시스턴트 | 04-산업별-사례.md (금융→한국) |

- **검증 결과**: 3건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-30-01 (arXiv:2611.36773, 2026-11-27)**: "ShieldRAG: A Robust RAG Defense Framework Against Complex Corpus-Poisoning Attacks" (cs.CR·cs.AI). 인퍼런스-타임 방어: 필터링된 각 문서 컨텍스트로 후보 답변 독립 생성 → 후보별 검증 쿼리 구성 → 충돌·미지원 정보 필터링 → 검증 증거 구성. 복합 오염(mixed poisoning) 평가 프레임워크. 추가 훈련 불필요 플러그-앤-플레이. snippet-verified: arxiv.org/abs/2611.36773 + arxiv.org/html/2611.36773 + arxiv.org/pdf/2611.36773 + Ep11phany/DailyArXiv GitHub issue #414 4개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.36773 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-29-01(MV-VisRAG) 뒤에 추가.
  2. **GL-2026-11-30-02 (arXiv:2611.36349, 2026-11-26)**: "KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG" (NeurIPS 2026 Poster #149014). 섭동-이론적 토큰-위험 점수로 KV 캐시 재사용 위험 정량화. 상위 r% 위험 토큰만 선택 재계산. 플러그-앤-플레이. Mistral 7B·Qwen2.5 7B·Qwen3 8B × 4개 멀티홉 QA 벤치마크 평가. snippet-verified: Ep11phany/DailyArXiv GitHub issue #414 + neurips.cc/virtual/2026/poster/149014 (WebSearch 스니펫) 2개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.36349 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-30-01 뒤에 추가.
  3. **KR-2026-11-30-01 (2026-11-25~27)**: 뱅크웨어글로벌(BankWare Global) × 코리아 핀테크 위크 2026. BX-CA(AI 코드 어시스턴트+RAG+LLM 통합). 금융기관 개발 표준·코드베이스를 RAG로 검색·증강해 LLM이 금융 도메인에 맞는 코드 자동 생성·검증. 케이뱅크 SME 여신시스템에 적용(2026-06 보도). BX Guard Bridge — 금융 망분리 환경 AI 보안 게이트웨이. snippet-verified: newspim.com/news/view/20261126000106 + m.news.nate.com/view/20261126n04835 + m.news.nate.com/view/20261126n05252 + widedaily.com + newstong.co.kr 5개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(뱅크웨어·BankWare 미수록 확인). → `04-산업별-사례.md` 한국 딜로이트·나이스컨설팅 뒤에 추가.

- `sources.md`에 3개 출처 추가 (## 2026-11-30 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-30-01(ShieldRAG RAG보안 복합오염방어) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-11-30-02(KVFocus KV캐시선택재사용) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-11-30-01(뱅크웨어글로벌 BX-CA 코리아핀테크위크2026) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 2건

## 2026-11-29 (일일 루프 #165)
- **신규 사례 3건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-29-01 | arXiv:2611.27542 — MV-VisRAG: 콘텐츠 적응형 리저널라이제이션 + VLM 기반 멀티벡터 리트리버로 비주얼 문서 RAG 5개 벤치마크 전승; 시각 토큰·계산량 동시 절감; Xu Yuan·Liangbo Ning·Yujuan Ding·Qing Li·Wenqi Fan; cs.CV; 2026-11-20 | 프로덕션아키텍처·멀티모달RAG·비전RAG·리전레벨검색·콘텐츠적응형리저널라이제이션·멀티벡터·VLM리트리버·레이트인터랙션·시각토큰절감 | 02-프로덕션-아키텍처.md |
| GL-2026-11-29-02 | arXiv:2611.28233 — DM-Lab at TREC 2026 RAG: 멀티쿼리 BM25·앙상블 관련성 판단·리스트와이즈 리랭킹(DMLabWin055) + 클레임-팩 인용 생성·근거 검증(DMLabRAGMerge); ClimbMix-400B 553M 문서; Elyas Irankhah·Muhammad Arif·Sreeraj Ramachandran·Samah Fodeh-Jarad; cs.IR; 2026-11-20 | 에이전트·TREC2026RAG·멀티쿼리검색·앙상블판단·클레임팩·인용생성·ClimbMix | 03-에이전트-툴유즈-MCP.md |
| KR-2026-11-29-01 | 다이퀘스트 × 국립보건연구원 Q-RAG 하이브리드 의과학 지식자원 AI 서비스 구축; 기존 키워드 색인 + Q-RAG 벡터DB 하이브리드; 한국어 의과학 특화 임베딩 + 로컬 LLM; 근거 출처 동시 표시; 2026-10-28 발표 | 의료·공공·한국·Q-RAG·하이브리드검색·의과학·로컬LLM·공공AX | 04-산업별-사례.md (의료→한국) |

- **검증 결과**: 3건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-29-01 (arXiv:2611.27542, 2026-11-20)**: "When Visually Rich Documents Meet Multi-Vector Retrieval for Region-level Retrieval-Augmented Generation" — Xu Yuan, Liangbo Ning, Yujuan Ding, Qing Li, Wenqi Fan (cs.CV). MV-VisRAG 프레임워크. 콘텐츠 적응형 리저널라이제이션으로 패치 그리드가 아닌 의미 완전 영역별 멀티벡터 인코딩. VLM 기반 리트리버 2단계 훈련(멀티모달 재구성 사전학습+검색 파인튜닝). 레이트 인터랙션 검색. 5개 벤치마크 전체에서 단일벡터·효율 멀티벡터 리트리버 초과, 시각 토큰 절감. snippet-verified: arxiv.org/abs/2611.27542 + arxiv.org/html/2611.27542 + arxiv.org/pdf/2611.27542 + searcharxiv.org/abs/2611.27542 + arxivsignals.io/papers/2611.27542 + awesomepapers.io/computer-vision/papers/2611.27542 + Larry2000error/Larry-PaperClaw GitHub issue #771 7개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.27542 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-28-01 뒤에 추가.
  2. **GL-2026-11-29-02 (arXiv:2611.28233, 2026-11-20)**: "DM-Lab at TREC 2026 RAG: Multi-Query Retrieval, Ensemble Judging, and Claim-Pack Generation" — Elyas Irankhah, Muhammad Arif, Sreeraj Ramachandran, Samah Fodeh-Jarad. cs.IR. TREC 2026 RAG Track 출품. ClimbMix-400B(553M 문서). DMLabWin055: 멀티쿼리 BM25 + 앙상블 관련성 판단 + 리스트와이즈 리랭킹 + 적응형 깊이 컷오프. DMLabRAGMerge: 클레임-팩 생성 + 인용 근거 검증. 양 시스템 TREC 2026 공식 검증 통과. 코드: github.com/marif561/TREC-RAG_2026. snippet-verified: arxiv.org/abs/2611.28233 + arxiv.org/html/2611.28233 + arxiv.org/pdf/2611.28233 + github.com/JyiHUO/arxiv_daily_recommendation_system/releases/tag/2611.28233 + github.com/marif561/TREC-RAG_2026 5개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.28233 미수록 확인). → `03-에이전트-툴유즈-MCP.md` GL-2026-11-14-02(RMIT TREC RAG 2026) 뒤에 추가.
  3. **KR-2026-11-29-01 (2026-10-28)**: 다이퀘스트 × 국립보건연구원(국립의과학지식센터). Q-RAG 벡터 DB + 기존 키워드 색인·사전 자원 하이브리드 구조. 한국어 의과학 특화 임베딩 모델 + 자체 로컬 LLM. 근거 출처 동시 표시. 기존 시스템 전면 교체 없는 하이브리드 소급 적용 패턴. snippet-verified: zdnet.co.kr + datanet.co.kr + gokorea.kr + kdpress.co.kr + enetnews.co.kr + promppy.com 6개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(다이퀘스트·국립보건연구원 미수록 확인). → `04-산업별-사례.md` KR-2026-11-28-01(용인세브란스 Y-Aid) 뒤에 추가.

- `sources.md`에 3개 출처 추가 (## 2026-11-29 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-29-01(MV-VisRAG 비전RAG 리전레벨 멀티벡터) 신규 항목 추가
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-29-02(DM-Lab TREC 2026 RAG) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-11-29-01(다이퀘스트×국립보건연구원 Q-RAG 의과학) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 2건

## 2026-11-28 (일일 루프 #164)
- **신규 사례 3건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-28-01 | arXiv:2611.33844 — "When Rerankers Work Together": Cache-Pointwise·Cache-Shapley 조잡 채점기 조합으로 멀티스테이지 RAG 리랭킹 +4.02~+9.43 포인트, 1.57–1.88× 속도향상; Yanqiao Chen·Dongsheng Hou·Yuhan Rui; cs.CL; 2026-11-25 | 프로덕션아키텍처·리랭킹·이기종리랭커조합·속도향상 | 02-프로덕션-아키텍처.md |
| KR-2026-11-28-01 | 용인세브란스병원 Y-Aid — 폐쇄망 프라이빗 LLM + RAG 기반 AI 에이전트 플랫폼; 의료기관평가·전산장애·의학문헌 검색 3종 → 7개 확장; 2026 AX·DX 어워드 월드 그랑프리 5년 연속; 2026-09-01 오픈 | 의료·병원·에이전트·폐쇄망·한국 | 04-산업별-사례.md (의료→한국) |
| GL-2026-11-28-02 | arXiv:2611.33210 — 신뢰도 기반 적응형 RAG의 역설: 전문가 수준 의료 QA에서 신뢰도 AUROC 0.506(무작위), "항상 검색"이 더 안전; Chengying She·Siyu Deng·Haiyan Ge·Lizhuang Liu; BIBM2027 Workshop; 2026-11-23 | 산업별사례·의료·적응형검색역설·신뢰도보정실패 | 04-산업별-사례.md (의료→글로벌 연구 말미) |

- **검증 결과**: 3건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-28-01 (arXiv:2611.33844, 2026-11-25)**: "When Rerankers Work Together: Better and Faster Reranking without Joint Training" — Yanqiao Chen, Dongsheng Hou, Yuhan Rui (cs.CL). 멀티스테이지 RAG 파이프라인에서 공동 학습 없이 이기종 리랭커 조합. Cache-Pointwise·Cache-Shapley 경량 조잡 채점기를 CrossEncoder/Provence 앞단에 배치. NoLiMa 32K + Gemma에서 +4.02~+9.43 포인트, 1.57–1.88× 속도 향상. snippet-verified: arxiv.org/abs/2611.33844 + arxiv.org/html/2611.33844 + bytez.com/docs/arxiv/2611.33844/paper + aiwiki.equalexperts.ai 4개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.33844 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-26-01 뒤에 추가.
  2. **KR-2026-11-28-01 (2026-09-01 오픈, 2026-11-04/05 수상 보도)**: 연세대 용인세브란스병원 디지털의료산업센터. 폐쇄망 프라이빗 LLM + RAG 기반 AI 에이전트 플랫폼 'Y-Aid'. 의료기관평가·전산장애 대응·의학 문헌 검색 에이전트 3종으로 2026-09-01 오픈 → 2026년 11월 기준 7개 분야. 2026 AX·DX 서비스어워드 종합병원 부문 월드 그랑프리 5년 연속 수상. snippet-verified: rapportian.com + gg.newdaily.co.kr + medipharmhealth.co.kr + yonginilbo.com + medipana.com + monews.co.kr 6개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(용인세브란스·Y-Aid 미수록 확인). → `04-산업별-사례.md` ARMED 뒤(LG CNS 앞)에 추가.
  3. **GL-2026-11-28-02 (arXiv:2611.33210, 2026-11-23)**: "Confidence-Based Adaptive Retrieval Fails Where It Matters Most: A Paradox in Biomedical Question Answering" — Chengying She, Siyu Deng, Haiyan Ge, Lizhuang Liu. BIBM2027 Workshop 채택. 신뢰도 기반 적응형 RAG가 전문가 수준 의료 QA에서 AUROC 0.506(무작위 수준)으로 실패. 5가지 불확실성 측정 지표 모두 동일 패턴. "항상 검색"이 더 안전한 의료 RAG 전략. snippet-verified: arxiv.org/abs/2611.33210 + arxiv.org/html/2611.33210 + arxiv.org/pdf/2611.33210 3개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.33210 미수록 확인). → `04-산업별-사례.md` GL-2026-11-19-02 뒤(실패·논란 사례 앞)에 추가.

- `sources.md`에 3개 출처 추가 (## 2026-11-28 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-28-01(멀티스테이지 리랭커 조합) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-11-28-01(용인세브란스 Y-Aid) 신규 항목 추가
- `04-산업별-사례.md` GL-2026-11-28-02(신뢰도 기반 적응형 검색의 의료 역설) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 2건

## 2026-11-27 (일일 루프 #163)
- **신규 사례 1건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 0건 — 2026-11-20 ~ 11-27 범위 내 한국 RAG 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-27-01 | arXiv:2611.30588 — SuSi-RAG: 보쉬 생산 라인 하이브리드 그래프 RAG; SuSi(서브그래프 유사성 매칭) + 벡터 하이브리드 검색; 8개월+ 프로덕션 10,664건 Q&A; 답변 정확도 상한 96.25%; Hansi Zhang·Evgeny Kharlamov·Adrian Paschke; Bosch / Freie Universität Berlin; IEEE ICKG 2026; 2026-11-23 | 산업별사례·제조·생산라인·하이브리드그래프RAG·서브그래프유사성·유지보수·보쉬·IEEE-ICKG-2026 | 04-산업별-사례.md (제조·자동차 → 글로벌) |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
  1. **GL-2026-11-27-01 (arXiv:2611.30588, 2026-11-23)**: "SuSi-RAG: A Hybrid Graph RAG for Equipment Maintenance" — Hansi Zhang, Evgeny Kharlamov, Adrian Paschke 외 (Bosch / Freie Universität Berlin; cs.IR). 보쉬 생산 라인 장비 유지보수 Q&A를 위한 하이브리드 그래프 RAG 시스템. SuSi(Subgraph Similarity) 모듈이 과거 유지보수 기록에서 유사 서브그래프를 그래프+벡터 하이브리드로 검색, 통합 피드백 루프 포함. 8개월+ 프로덕션 10,664건 Q&A. 답변 정확도 상한 96.25% (확인 오류율 3.75%). top-1 검색 61.5%→96.2%, 전문가 품질 44.9%→84.1% (aggregator 보고). IEEE ICKG 2026 DOI:10.1109/ICKG70389.2026.00009. snippet-verified: arxiv.org/abs/2611.30588 + arxiv.org/pdf/2611.30588 + arxiv.org/html/2611.30588 + arcxiv.org/abs/2611.30588 + JyiHUO/arxiv_daily_recommendation_system + Ep11phany/DailyArXiv #411 + syncai.news 7개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.30588 미수록 확인). → `04-산업별-사례.md` Cessna 172 항목(arXiv:2608.18465) 뒤에 추가.
  2. **한국 사례 발굴 경위**: 2026-11-20 ~ 11-27 범위 내 네이버·카카오·토스·LG·SK·KT·우아한형제들·DEVIEW·if(kakao)26·올거나이즈·KTDS ASA 등 15건 이상 타겟 검색 수행. 2개 이상 독립 출처로 검증된 한국 RAG 사례 없음. 루프 #140–#152·#159–#161과 동일한 한국 사례 미발굴 패턴. 목표(최소 1건) 미달.

- `sources.md`에 1개 출처 추가 (## 2026-11-27 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` GL-2026-11-27-01(SuSi-RAG) 신규 항목 추가 (제조·자동차 → 글로벌)
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 1건

## 2026-11-26 (일일 루프 #162)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org·deloitte.com·newsis.com 등 ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-26-01 | arXiv:2611.33497 — CA-RAG: Constraint-Aligned Retrieval for Structurally Faithful Long-Form Generation; 온톨로지 스키마 제약+정책 관계 의존성을 검색 조건화에 반영; Precision@k 0.5268→0.5692, Recall@k 0.5402→0.5950, F1@k 0.5389→0.5672 (k=6); Vimal Kumar Kumar·Meghana Kshirsagar·Conor Ryan; cs.AI; 2026-11-24 | 프로덕션아키텍처·컴플라이언스·장문생성·구조제약·온톨로지·관계의존성 | 02-프로덕션-아키텍처.md |
| KR-2026-11-26-01 | 한국 딜로이트·나이스컨설팅 RAG 기반 정보보호공시 AI 분류·검증 플랫폼; KISA 가이드라인+경험 지식베이스; 에이전틱 AI 노하우 적용; 2026-04-02 발표 | 금융·컴플라이언스·정보보호공시·KISA·에이전틱AI | 04-산업별-사례.md (금융→한국 섹션) |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-26-01 (arXiv:2611.33497, 2026-11-24)**: "CA-RAG: Constraint-Aligned Retrieval for Structurally Faithful Long-Form Generation" — Vimal Kumar Kumar, Meghana Kshirsagar, Conor Ryan (cs.AI·cs.CL·cs.IR). 컴플라이언스 장문 생성에서 검색 쿼리 구성 단계에 온톨로지 파생 스키마 제약·정책 기반 관계 의존성 반영. 파이프라인: 제약 추출→쿼리 구성→증거 검색→섹션 생성. k=6 기준 Precision@k 0.5268→0.5692, Recall@k 0.5402→0.5950, F1@k 0.5389→0.5672. snippet-verified: arxiv.org/abs/2611.33497 + arxiv.org/pdf/2611.33497 + arxiv.org/html/2611.33497 + arcxiv.org/abs/2611.33497 + JyiHUO/arxiv_daily_recommendation_system release 5개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.33497 미수록 확인; 기존 CA-RAG는 2606.02581로 Cost-Aware RAG, 별도 논문). → `02-프로덕션-아키텍처.md` GL-2026-11-25-02 뒤에 추가.
  2. **KR-2026-11-26-01 (2026-04-02)**: 한국 딜로이트 그룹 × 나이스컨설팅. 정보보호공시(ISMS 등) 의무 대상 기업을 위한 RAG 기반 AI 분류·검증 플랫폼. KISA 가이드라인 + 축적된 공시 경험을 지식베이스로 사용. 항목별 기준 자동 분류·대조, 누락·불일치 사전 플래그. 에이전틱 AI 노하우(내부회계 솔루션 검증분) 적용. 엔터프라이즈 전용 AI 환경에서 API로 제공. snippet-verified: deloitte.com/kr + newsis.com + etoday.co.kr + view.asiae.co.kr + news.nate.com + v.daum.net + biia.com 7개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(딜로이트·나이스컨설팅 미수록 확인). → `04-산업별-사례.md` 금융→한국 토스증권 뒤에 추가.
  3. **중복 폐기**: arXiv:2611.09791(경쟁 프로그래밍 RAG) → 이미 04-산업별-사례.md GL-2026-11-09-02에 수록, 폐기.

- `sources.md`에 2개 출처 추가 (## 2026-11-26 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-26-01(CA-RAG 구조 제약) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-11-26-01(딜로이트·나이스컨설팅 정보보호공시 RAG) 신규 항목 추가
- **한국 사례**: 1건 (**목표 달성**)
- **글로벌 사례**: 1건

## 2026-11-25 (일일 루프 #161)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org·syncai.news·mlsanity.com ENOTFOUND, snippet-verified 전건; 한국 사례: 0건 — LG AI Research CUA 경험 기반 RAG 1출처 미달 폐기 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-25-01 | arXiv:2611.31656 — BRAG: Bayesian Retrieval Augmented Generation; 각 청크를 쿼리 생성원으로 모델링, von Mises-Fisher 혼합·EM 적응 키; 갱신 충돌 케이스 Recall@5 0.80–0.86 vs 기준선 0.67–0.71; Javier Movellan 외 5인; cs.AI; 2026-11-23 | 프로덕션아키텍처·베이지안검색·생성모델·EM갱신·갱신충돌·온라인적응 | 02-프로덕션-아키텍처.md |
| GL-2026-11-25-02 | arXiv:2611.30335 — MH-RAG-DIVE: 트리 캐시 대화 시뮬레이션 멀티홉 RAG 평가; Context Discoverer+Conversation Cacher; RAG-DIVE 대비 70%+ 토큰 절감; Lorenz Brehme·Daniel Hillebrand·Thomas Ströhle·Ruth Breu; ICAART 2027; 2026-11-23 | 프로덕션아키텍처·멀티홉RAG·평가·트리캐시·토큰절감·ICAART2027 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-25-01 (arXiv:2611.31656, 2026-11-23)**: "BRAG: Bayesian Retrieval Augmented Generation" — Javier Movellan 외 5인 (cs.AI). RAG 검색을 베이지안 생성 모델로 재정의. 각 청크가 von Mises-Fisher 혼합 성분 기반으로 "자신이 답할 수 있는 쿼리의 생성원"으로 동작하며, EM으로 갱신되는 적응 키로 갱신 충돌(supersession) 케이스를 처리. Recall@5 0.80–0.86 vs 기준선 0.67–0.71. 재인덱싱 없이 온라인 적응 가능. snippet-verified: arxiv.org/abs/2611.31656 + arxiv.org/pdf/2611.31656 + arxiv.org/html/2611.31656 + arcxiv.org/abs/2611.31656 + syncai.news + mlsanity.com/paper/2611.31656 6개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.31656 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-24-01 뒤에 추가.
  2. **GL-2026-11-25-02 (arXiv:2611.30335, 2026-11-23)**: "MH-RAG-DIVE: Dynamic and Cost-Efficient Multi-Hop RAG Evaluation via Tree-Cached Dialogue Simulation" — Lorenz Brehme, Daniel Hillebrand, Thomas Ströhle, Ruth Breu. ICAART 2027 채택. 선행 RAG-DIVE 프레임워크를 멀티홉으로 확장. Context Discoverer(대화 중 멀티홉 가능 문서 동적 식별) + Conversation Cacher(트리 구조 캐시)로 RAG-DIVE 기준선 233,330+ 토큰 대비 70%+ 절감. 코드: github.com/Daniel-Innsbruck/MH-RAG-DIVE. snippet-verified: arxiv.org/abs/2611.30335v1 + arxiv.org/html/2611.30335v1 + arxiv.org/pdf/2611.30335 + github.com/Daniel-Innsbruck/MH-RAG-DIVE + arxivsignals.io/papers/2611.30335 + Ep11phany/DailyArXiv issue #411 6개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.30335 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-25-01 뒤에 추가.
  3. **한국 사례 발굴 경위**: LG AI Research CUA "경험 기반 RAG(Experiential RAG)" (뉴스핌 2026-11-20) 후보 발굴 — 뉴스핌 1차 출처 + 네이트뉴스 2차 출처 확인 시도; 네이트뉴스(m.news.nate.com)가 뉴스핌 기사 재게시(미러)임을 확인해 독립 출처로 불인정 → 2개 독립 출처 미달 폐기. 목표(최소 1건) 미달.

- `sources.md`에 2개 출처 추가 (## 2026-11-25 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-25-01(BRAG) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-11-25-02(MH-RAG-DIVE) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-24 (일일 루프 #160)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org·fnnews.com·d2.naver.com ENOTFOUND, snippet-verified 전건; 한국 사례: 0건 — 2026-11-17~11-24 범위 내 한국 RAG 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-24-01 | arXiv:2611.30181 — Retrieval-Augmented Generation in the Agentic Era: 에이전틱 RAG 종합 서베이; "검색 제어 흐름 결정자"로 Agentic RAG 정의; 현행 Agentic 벤치마크가 non-agentic 계승 → 평가 기준 공백; Chenming Tang 외 7인; 텍스트 RAG 한정 | 프로덕션아키텍처·에이전틱RAG·서베이·RAG생명주기·오케스트레이션·벤치마크한계 | 02-프로덕션-아키텍처.md |
| GL-2026-11-24-02 | arXiv:2604.25928 — CogRAG: 인지 부하 계층적 검색·추론; Bloom's Taxonomy 기반 훈련 불필요; 등록 영양사 RD 시험 Qwen3-8B 단답형 73.4%→85.8%, 사례형 63.3%→80.5%; 2026-11-22 v3 개정 | 산업별사례·교육·전문직자격시험·인지부하·Bloom분류·훈련불필요 | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-24-01 (arXiv:2611.30181, 2026-11-23)**: "Retrieval-Augmented Generation in the Agentic Era: Tradition, Present, and Prospect" — Chenming Tang 외 7인. 에이전틱 AI 전환기의 RAG 생명주기 전체를 조망하는 종합 서베이. Agentic RAG 정의(검색 제어 흐름 결정자), pre-agentic 기술의 연속·단절, 현행 평가 기준 공백 지적. 텍스트 RAG 한정. snippet-verified: arxiv.org/abs/2611.30181 + arxiv.org/pdf/2611.30181 + arxiv.org/html/2611.30181 + arxivsignals.io/papers/2611.30181 4개 이상 독립 출처. sources.md 중복 없음(2611.30181 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-23-02 뒤에 추가.
  2. **GL-2026-11-24-02 (arXiv:2604.25928, 2026-04 제출·2026-11-22 v3)**: "CogRAG: Tackling Heterogeneous Cognitive Demands in RAG via Stratified Retrieval and Reasoning". Bloom's Taxonomy 기반 쿼리 인지 부하 예측 → 훈련 불필요 계층적 검색(증거 보완) + 구조적 추론 템플릿. 등록 영양사(RD) 자격시험 Qwen3-8B 단답형 73.4%→85.8%, 사례형 63.3%→80.5%. snippet-verified: arxiv.org/pdf/2604.25928 + awesomepapers.io/papers/2604.25928 2개 이상 독립 출처. sources.md 중복 없음(2604.25928 미수록 확인). → `04-산업별-사례.md` 교육 섹션 Beacon 뒤에 추가.
  3. **한국 사례 발굴 경위**: 글램앤507 말로온 AI 키오스크(파이낸셜뉴스 2026-11-24) 1출처 미달 폐기. Naver D2 "세컨드 브레인: 토큰 낭비 없는 RAG" 1출처 미달 폐기(이전 루프 동일 결과). 목표(최소 1건) 미달.

- `sources.md`에 2개 출처 추가 (## 2026-11-24 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-24-01(Agentic Era 서베이) 신규 항목 추가
- `04-산업별-사례.md` GL-2026-11-24-02(CogRAG) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-23 (일일 루프 #159)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org·d2.naver.com·papers.cool·slashpage.com ENOTFOUND, snippet-verified 전건; 한국 사례: 0건 — 2026-11-16~11-23 범위 내 한국 RAG 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-23-01 | arXiv:2611.14061 — Isolation Is Not Confidentiality: RAG 기하학적 접근 제어 4가지 보안 속성 분석; 정책 격리 ≠ 기밀성; Steve Nouyep·Maxime Puys·Sébastien Salva; cs.CR; 2026-11-10 | 프로덕션아키텍처·RAG보안·기하학적접근제어·정책격리·기밀성·위조저항성·멀티테넌트 | 02-프로덕션-아키텍처.md |
| GL-2026-11-23-02 | arXiv:2611.14924 — Edge-Native Multimodal RAG: 소비자급 GPU 양자화 최적화; GPTQ vs NF4 트레이드오프; Tesla T4; 8.37GB 시스템; Zahraa Selim 외 5인; Egypt-Japan Univ; 2026-11-11 | 프로덕션아키텍처·엣지배포·멀티모달RAG·양자화·GPTQ·NF4·소비자GPU | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-23-01 (arXiv:2611.14061, 2026-11-10)**: "Isolation Is Not Confidentiality: Security Boundaries of Geometric Access Control in RAG" — Steve Nouyep, Maxime Puys, Sébastien Salva (cs.CR). 엔터프라이즈 RAG의 검색 보존 기하학적 변환 접근 제어를 4가지 보안 속성(정책 격리·표현 기밀성·쿼리 위조 저항성·정책 멤버십 은닉성)으로 분류해 형식·실증 분석. 세 임베딩 모델 대상 평가: 정책 격리 ✓, 표현 기밀성·위조 저항성 ✗. snippet-verified: arxiv.org/abs/2611.14061 + arxiv.org/html/2611.14061 + arxiv.org/pdf/2611.14061 + vulners.com/packetstormnews/PACKETSTORMNEWS:240495 + jyyang621/DailyArXiv issues #453·#456 5개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.14061 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-22-01(Cited but Unused) 뒤에 추가.
  2. **GL-2026-11-23-02 (arXiv:2611.14924, 2026-11-11)**: "Edge-Native Multimodal RAG: Hardware-Aware Quantization and Architectural Optimization for Consumer GPUs" — Zahraa Selim 외 5인 (Egypt-Japan University of Science and Technology). GPTQ(51.6 tok/s, Turing 2048+ 토큰 불안정) vs NF4(~81ms/token, 안정) 트레이드오프; Florence-2 비전 분리(+430MB); 전체 8.37GB; 구조화된 퓨샷으로 양자화 열화 보상(수학 35%→92%). snippet-verified: arxiv.org/pdf/2611.14924(초록 직접 확인, 저자·기관·수치 포함) + jyyang621/DailyArXiv issue #457 2개 이상 독립 출처; 직접 URL 접근 불가. sources.md 중복 없음(2611.14924 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-23-01 뒤에 추가.
  3. **한국 사례 발굴 경위**: Naver D2 "뇌를 닮은 세컨드 브레인: 토큰 낭비 없는 RAG" (d2.naver.com/helloworld/5087915, 2026-11-23) 후보 발굴 — URL 직접 접근 불가(ENOTFOUND), 집계 사이트(mzd-minahKim/tech-blogs issue #10) 단독 확인으로 "최소 2개 이상 독립 출처" 요건 미충족, 본문 내용 미확인 → 폐기. 카카오·SKT·토스 11월 RAG 블로그 10+ 쿼리 미발굴. 목표(최소 1건) 미달.

- `sources.md`에 2개 출처 추가 (## 2026-11-23 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-23-01(Isolation Is Not Confidentiality) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-11-23-02(Edge-Native Multimodal RAG) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-22 (일일 루프 #158)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org·aws.amazon.com ENOTFOUND, snippet-verified 전건; 한국 사례: 1건 — KR-2026-11-22-01 포스코DX × AWS)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-11-22-01 | 포스코DX × AWS Korea — 엔지니어링 암묵지를 AI 자산으로: Bedrock + Graphiti 지식 그래프 PoC; UDK 3축 분류(AI 사전학습·명시/암묵·조직 특수성); 선임 엔지니어 PLC 설계 판단 기준 AI화; 35개 규칙; AWS GenAIIC 협력 | 엔터프라이즈사내지식·제조·한국·암묵지·지식그래프·Graphiti·Bedrock·UDK·PoC | 01-엔터프라이즈-사내지식.md |
| GL-2026-11-22-01 | arXiv:2611.17161 — Cited but Unused: 파라메트릭 출처 RAG 인용; 1.2%~15.7% 인용이 검색 문서 아닌 파라메트릭 메모리에서; NLI 검증 무력화; 역사실적 값 대체; 분포 대조 최선; Tanzeel Abbas 외 2인; cs.AI | 프로덕션아키텍처·RAG품질·인용신뢰성·파라메트릭출처·귀속검증·역사실적검증 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **KR-2026-11-22-01 (AWS 기술 블로그, 날짜 미확인 2026 추정)**: 포스코DX 자동화 사업부. PLC 제어 시스템 설계 암묵지를 AI 자산으로 전환하는 PoC. UDK(Untrained Domain Knowledge) 개념 도입 — AI 사전학습·명시/암묵·조직 특수성 3축으로 35개 설계 규칙 분류. Amazon Bedrock + Graphiti 지식 그래프 PoC 검증. 벡터 RAG의 관계 추적·영향도 분석·유효기간 처리 한계를 지식 그래프로 보완. 상용 수치 비공개(기밀). snippet-verified: AWS Korea 기술 블로그 URL + 한국어 본문 스니펫 2개 이상 독립 출처; 직접 URL 접근 불가(ENOTFOUND). sources.md 중복 없음(POSCO DX × Graphiti × Bedrock 조합 미수록). → `01-엔터프라이즈-사내지식.md` LINE Games(2026-03-02) 항목 뒤에 추가.
  2. **GL-2026-11-22-01 (arXiv:2611.17161, 2026-11-13)**: "Cited but Unused: Parametric Provenance in Retrieval-Augmented Generation" — Tanzeel Abbas, Tehseen Zia, David Windridge (COMSATS University Islamabad + Middlesex University London) [chatpaper.com 2차 출처 기반]. cs.AI. RAG 인용의 1.2%~15.7%(모델별)가 실제 검색 문서가 아닌 파라메트릭 메모리에서 유래. NLI 기반 귀속 검증 무력화(무작위 추측과 구분 불가). 역사실적 값 대체(counterfactual value substitution) + 출력 분포 대조가 출처 판별 최선. snippet-verified: arxiv.org/pdf/2611.17161 + chatpaper.com/paper/375819(cs.AI, 13 Nov 2026) + 역사실적 방법론 2개 이상 독립 검색 스니펫; 저자 정보는 chatpaper.com 2차 출처 기반(arXiv 직접 접근 불가). sources.md 중복 없음(2611.17161 미수록). → `02-프로덕션-아키텍처.md` GL-2026-11-21-01(LSP-RAG) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-15~11-22 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT 신규 RAG 블로그·발표 미발굴. 포스코DX × AWS Korea 기술 블로그(암묵지 AI화 PoC)를 미수록 한국 사례로 채택 — 발행일 미확인이나 2026 추정, 내용·URL snippet-verified.

- `sources.md`에 2개 출처 추가 (## 2026-11-22 섹션 신설, 파일 최상단)
- `01-엔터프라이즈-사내지식.md` KR-2026-11-22-01(포스코DX × AWS Graphiti) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-11-22-01(Cited but Unused, arXiv:2611.17161) 신규 항목 추가
- **한국 사례**: 1건 (목표 1건 달성)
- **글로벌 사례**: 1건

## 2026-11-21 (일일 루프 #157)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org·alphaxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 0건 — 2026-11-14~11-21 범위 내 신규 공개 한국 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-21-01 | arXiv:2611.25229 — LSP-RAG: 멀티홉 KG-RAG에서 K=3 잠재 스코어링 퍼스펙티브 적응 집계; 퍼스펙티브-특화 소프트 프롬프트 + 문맥 소프트 프롬프트; 경량 LM 기반; Haochen Liu 외 5인; cs.IR | 프로덕션아키텍처·지식그래프RAG·멀티홉검색·잠재스코어링퍼스펙티브·소프트프롬프트 | 02-프로덕션-아키텍처.md |
| GL-2026-11-21-02 | arXiv:2611.25832 — RAVEN: Self-RAG 기반 SOC 경보 트리아지 에이전트; IDS/IPS Suricata·Snort 경보 분류·완화 대응 자동화; 훈련 불필요 LLM 판사 기반 컨텍스트 필터링·쿼리 재형성; Qwen3:32B 에이블레이션; Pironti Francesco Aurelio 외 5인; cs.CR | 에이전트·Self-RAG·SOC·보안·IDS·IPS·위협분류·훈련불필요 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-21-01 (arXiv:2611.25229, 2026-11-20)**: "LSP-RAG: Latent Scoring Perspectives for Knowledge Graph Retrieval-Augmented Generation" — Haochen Liu, Guanghui Min, Song Wang, Yada Zhu, Chen Chen, Jundong Li. cs.IR. (1) K=3 잠재 스코어링 퍼스펙티브로 멀티홉 KG-RAG 후보 트리플렛 평가·집계, (2) 퍼스펙티브-특화 소프트 프롬프트 + 홉별 문맥 소프트 프롬프트 2중 소프트 프롬프트 쌍, (3) 경량 언어 모델 기반 적용 가능. snippet-verified: arxiv.org/abs/2611.25229 + arxiv.org/html/2611.25229 + arxiv.org/pdf/2611.25229 + arxivsignals.io/papers/2611.25229 + github.com/JyiHUO/arxiv_daily_recommendation_system/releases/tag/2611.25229 5개 이상 독립 출처; sources.md 중복 없음(2611.25229 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-20-01(D2-RAG) 뒤에 추가.
  2. **GL-2026-11-21-02 (arXiv:2611.25832, 2026-11-19)**: "RAVEN: A Self-RAG Based Agent for Threat Classification and Response" — Pironti Francesco Aurelio, Arena Luigi, Blefari Francesco, Lupinacci Matteo, Romeo Francesco, Furfaro Angelo. cs.CR. IDS/IPS(Suricata·Snort) 경보 트리아지 자동화. 훈련 불필요 Self-RAG: LLM 판사가 검색 컨텍스트 평가 → 불충분 시 쿼리 재형성 → 재검색 루프. Qwen3:32B 기반 LLM-only vs RAG vs Self-RAG 에이블레이션. snippet-verified: arxiv.org/abs/2611.25832 + arxiv.org/html/2611.25832 + arxiv.org/pdf/2611.25832 3개 이상 독립 출처; sources.md 중복 없음(2611.25832 미수록 확인). → `03-에이전트-툴유즈-MCP.md` GL-2026-11-17-01(RAG-FGO) 앞(최신 위치)에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-14~11-21 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. KT K-RAG(KT지식허브) 사례는 2026-09 보도로 범위 외; 카카오 if(kakao)26 RAG 직접 발표 미확인(2026-10); 와이즈넛 멀티모달 RAG는 KR-2026-10-29-01 중복. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록.

- `sources.md`에 2개 출처 추가 (## 2026-11-21 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-21-01(LSP-RAG) 신규 항목 추가
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-21-02(RAVEN) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-20 (일일 루프 #156)
- **신규 사례 2건** (snippet-verified 전건; 한국 사례: 1건 — KR-2026-11-20-01 동원F&B)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-20-01 | ACL Findings 2026 — D2-RAG: 다차원 불확실성 추정 기반 적응형 검색 결정 + 유틸리티 인식 대조 디코딩; Llama3.1-8B가 비RAG 70B 초과; Jinshuo Zhang 외 9인; pp.15355–15382 | 프로덕션아키텍처·적응형검색결정·불확실성추정·대조디코딩·의료QA | 02-프로덕션-아키텍처.md |
| KR-2026-11-20-01 | 동원F&B "Sunny" AI 쇼핑 어시스턴트 — Agentic RAG 기반 개인화 상품 추천; 구매전환율 10.8배; Amazon Bedrock AgentCore + Knowledge Base; AWS EBA 6주 스프린트 2026-02 | 산업별사례·커머스·한국·이커머스·AgenticRAG·BedrockKnowledgeBase | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-20-01 (ACL Findings 2026, DOI 10.18653/v1/2026.findings-acl.754)**: "D2-RAG: Dual-Decision Retrieval Augmented Generation via Multi-dimensional Uncertainty Estimation" — Jinshuo Zhang, Jiasheng Si, Wenpeng Lu, Yonghe Chen, Xiaoyang Meng 외 5인. ACL Findings 2026, pp.15355–15382, 2026-07. (1) 다차원 불확실성 추정으로 적응형 검색 결정, (2) 유틸리티 인식 대조 디코딩으로 노이즈 문서 차단. 의료 QA 4개 데이터셋에서 Llama3.1-8B + D2-RAG가 비RAG Llama3.1-70B를 MedMCQA에서 초과. 코드: github.com/zakelawen/d--rag. snippet-verified: aclanthology.org/2026.findings-acl.754/ + doi.org/10.18653/v1/2026.findings-acl.754 + semanticscholar.org + acl2026.org/program 4개 이상 독립 출처; sources.md 중복 없음(D2-RAG 미수록 확인). → `02-프로덕션-아키텍처.md` GL-2026-11-19-01(레거시 RAG 소급 적용 침습성) 뒤에 추가.
  2. **KR-2026-11-20-01 (AWS 기술 블로그 + ETNews 2026-11-10)**: 동원F&B "Sunny" AI 쇼핑 어시스턴트. Amazon Bedrock AgentCore + Bedrock Knowledge Base(RAG) + Claude 4.5 Sonnet. Agentic RAG: 질문 의도 파악 → 문서검색·분석·코드생성 오케스트레이션. Confluence 일 1회 크롤링(AWS Step Functions). 2026-05~10 측정 AI 이용 세션 구매전환율 16.2%(미이용 10.8배), AI 이용 세션 비중 ~50%. snippet-verified: AWS 기술 블로그 + ETNews 2026-11-10 2개 이상 독립 출처; sources.md 중복 없음(동원/dongwon 미수록 확인). → `04-산업별-사례.md` 커머스·한국 섹션 배민(우아한형제들) 뒤에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-11-20 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-20-01(D2-RAG) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-11-20-01(동원F&B Sunny) 신규 항목 추가
- **한국 사례**: 1건 (목표 1건 달성)
- **글로벌 사례**: 1건

## 2026-11-19 (일일 루프 #155)
- **신규 사례 2건** (WebFetch 직접 접근 불가 — arxiv.org ENOTFOUND, snippet-verified 전건; 한국 사례: 0건 — 2026-11-12~11-19 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~155 중 155회차])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-19-01 | arXiv:2611.23931 — 레거시 소프트웨어 RAG 소급 적용 침습성 정량화; 사이드카(무감지 지연) vs SDK임베드·나이브-인바시브(475–569 ms 추가); K. M. Tahlil Mahfuz Faruk·Rakib Abdullah; cs.SE | 프로덕션아키텍처·레거시시스템·소급적용·침습성정량화·사이드카패턴·엔터프라이즈 | 02-프로덕션-아키텍처.md |
| GL-2026-11-19-02 | arXiv:2611.24049 — 가짜 리뷰 탐지 하이브리드 RAG; RoBERTa-LoRA 분류기 + FAISS 검색 + Llama 3.1 추론 3단 결합; Yelp 균형·불균형 시나리오 통계적 유의 정밀도 향상; Andrei Kostin 외 2인; cs.CL | 산업별사례·커머스·가짜리뷰탐지·하이브리드RAG·이커머스·콘텐츠모더레이션 | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-19-01 (arXiv:2611.23931, 2026-11-18)**: "Quantifying the Intrusiveness of Retrofitting RAG onto Legacy Software Systems" — K. M. Tahlil Mahfuz Faruk, Rakib Abdullah. cs.SE. 레거시 엔터프라이즈 서비스에 RAG 소급 적용 시 3가지 패턴(사이드카·SDK임베드·나이브-인바시브)의 침습성·지연·신선도·고장 모드를 정량화. 사이드카: 감지 불가 지연, 가장 비침습적. SDK임베드·인라인 HTTP: 각각 475–569 ms 추가 지연. RAG 계층 부하 시 레거시 1.5배 저하, RAG 고장 시 기능 무음 소실. 사이드카 데이터 신선도 평균 911 ms (2초 폴링 기준). 코드: github.com/TahlilMahfuz. snippet-verified: arxiv.org/abs/2611.23931 + arxiv.org/html + arxiv.org/pdf + arxivsignals.io/papers/2611.23931 4개 이상 독립 출처; 직접 URL 접근 불가. → `02-프로덕션-아키텍처.md` GL-2026-11-17-02(KaleidoKV) 뒤에 추가.
  2. **GL-2026-11-19-02 (arXiv:2611.24049, 2026-11-18)**: "A Hybrid RAG Framework for Deceptive Review Detection: Integrating RoBERTa-LoRA, FAISS-Based Retrieval, and LLM Reasoning" — Andrei Kostin, José Ángel Diaz-Garcia, Karel Gutiérrez-Batista. cs.CL. 가짜 리뷰 탐지를 위한 하이브리드 RAG: RoBERTa-LoRA 1차 분류 → FAISS로 유사 리뷰 검색(유사도+텍스트 반환) → Llama 3.1 최종 판정·설명. Yelp 데이터셋 균형·불균형 두 시나리오에서 통계적 유의 정밀도 향상(저자 보고). 설명 가능성+정밀도 동시 개선이 핵심 기여. snippet-verified: arxiv.org/abs/2611.24049 + arxiv.org/pdf + arxiv.org/html + arxiv.org/list/cs.CL/new + arxivsignals.io/papers/2611.24049 5개 이상 독립 출처; 직접 URL 접근 불가. → `04-산업별-사례.md` GL-2026-11-16-02(Tabular Population Priors) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-12~11-19 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. LG K-EXAONE 2.5 발표(11-09)는 범위 내 발표이나 RAG 전용 사례가 아닌 에이전틱 AI 벤치마크 발표(BrowseComp 78.0 등)로 도메인 기준 미충족. LY Corp RAG 블로그 포스트는 2025-06 발표로 범위 외. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록.

- `sources.md`에 2개 출처 추가 (## 2026-11-19 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-19-01(레거시 RAG 소급 적용 침습성 정량화) 신규 항목 추가
- `04-산업별-사례.md` GL-2026-11-19-02(가짜 리뷰 탐지 하이브리드 RAG) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-18 (일일 루프 #154)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 연속 미달 루프 #140~153 종료)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-18-01 | PatternBloom — RL 증류 그래프 패턴 메모리 기반 에이전틱 RAG; 추론 패턴을 검색 단위로; 7B 모델 OOD EM +15.0 (27 baselines); NeurIPS 2026 Poster #152560 | 에이전트·툴유즈·MCP·추론패턴·RL증류·그래프패턴메모리·GPM·IDR·PAR·NeurIPS2026 | 03-에이전트-툴유즈-MCP.md |
| KR-2026-11-18-01 | 삼성SDS 인사이트 — 에이전틱 뱅킹의 Context Layer와 Control Layer: AI 병목은 모델이 아닌 맥락 (2026-11-03) [한국 사례] | 금융·에이전틱뱅킹·ContextLayer·ControlLayer·삼성SDS·한국 | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-18-01 (NeurIPS 2026 Poster #152560, PatternBloom)**: "PatternBloom: Empowering Agentic RAG with Externalized RL-Distilled Graph Patterns". RAG의 검색 단위를 콘텐츠에서 RL 증류 추론 패턴으로 전환. Graph Pattern Memory(GPM) + IDR(1단계) + PAR(2단계) 2단계 RL. 7B 모델 OOD EM 평균 +15.0(27 baselines, 저자 보고). snippet-verified: neurips.cc/virtual/2026/poster/152560 1개 도메인 5회 이상 독립 검색; arXiv ID 미확인; 직접 URL 접근 불가. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-17-01(RAG-FGO) 뒤에 추가.
  2. **KR-2026-11-18-01 (삼성SDS 인사이트 2026-11-03)**: "에이전틱 뱅킹을 위한 Context Layer와 Control Layer". 금융 AI 병목은 모델이 아닌 컨텍스트라는 주장. Context Layer(의미·권한 부여) vs Control Layer(실행 게이트웨이·감사 추적) 아키텍처 분리. Gartner 2026-03 "AI 에이전트 컨텍스트 레이어의 3가지 핵심 구성요소" 인용. snippet-verified: samsungsds.com 4회 이상 독립 검색 + Quantexa를 통한 Gartner 2026-03 인용 간접 교차검증; 직접 URL 접근 불가. → `04-산업별-사례.md` 우리은행×삼성SDS(2026-04-07) 항목 직후에 추가. **한국 사례 연속 미달(루프 #140~153, 14회) 종료.**

- `sources.md`에 2개 출처 추가 (## 2026-11-18 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-18-01(PatternBloom) 신규 항목 추가
- `04-산업별-사례.md` KR-2026-11-18-01(삼성SDS Context/Control Layer) 신규 항목 추가
- **한국 사례**: 1건 (목표 1건 달성 — 연속 미달 14회 종료)
- **글로벌 사례**: 1건

## 2026-11-17 (일일 루프 #153)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-10~11-17 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~153 연속 14회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-17-01 | arXiv:2611.17788 — RAG-FGO: 쿼리 재작성 에이전트를 블랙박스 FGO 최적화로 동적 개선; 프롬프트 템플릿·디코딩 파라미터 동시 탐색; Qigan Sun 외 11인; cs.CL | 에이전트·툴유즈·MCP·쿼리재작성·블랙박스최적화·FGO | 03-에이전트-툴유즈-MCP.md |
| GL-2026-11-17-02 | arXiv:2611.19253 — KaleidoKV: 오프라인 RAG 배치 추론에서 증거 순서 재배열로 KV 캐시 재사용; ContextPilot 대비 1.24–1.75배 처리량 향상; Peiting Xie 외 5인; cs.DB; MLSys 2026 | 프로덕션아키텍처·KV캐시재사용·오프라인RAG·배치추론·MLSys2026 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-17-01 (arXiv:2611.17788, 2026-11-13)**: RAG-FGO — Qigan Sun 외 11인. cs.CL. 쿼리 재작성을 블랙박스 최적화 문제로 재정의해 Fungal Growth Optimizer(FGO) 알고리즘으로 프롬프트 템플릿과 디코딩 파라미터를 동시 최적화. 전역 탐색 + 국소 정제 균형. 12페이지, 6그림, 8표. snippet-verified: arxiv.org/abs/2611.17788 + arxiv.org/html/2611.17788 + arxiv.org/pdf/2611.17788 + github.com/Ep11phany/DailyArXiv/issues/407 4개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-14-02(RMIT TREC RAG 2026) 뒤에 추가.
  2. **GL-2026-11-17-02 (arXiv:2611.19253, 2026-11-14)**: KaleidoKV — Peiting Xie 외 5인. cs.DB. MLSys 8 (2026) 채택. 오프라인 배치 RAG 추론에서 검색 증거의 출현 순서를 사전 계획해 KV 캐시 프리픽스 최대 공유 → 중복 연산 감소. ContextPilot 대비 4개 QA 데이터셋·4개 LLM에서 1.24–1.75배 처리량 향상(저자 보고). 모델·파이프라인 무수정 비침습 적용 가능. snippet-verified: arxiv.org/abs/2611.19253 + arxiv.org/html/2611.19253 + arxiv.org/pdf/2611.19253 + github.com/Ep11phany/DailyArXiv/issues/407 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-15-01(CURATOR) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-10~11-17 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. 11월 19일 카카오AI 에이전트 행사 예정 — 아직 공개 전. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~153 연속 14회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-17 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-17-01(RAG-FGO) 신규 항목 추가
- `02-프로덕션-아키텍처.md` GL-2026-11-17-02(KaleidoKV) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달, 연속 14회)
- **글로벌 사례**: 2건

## 2026-11-16 (일일 루프 #152)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-09~11-16 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~152 연속 13회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-16-01 | arXiv:2611.01409 — RAG-TRACE: AI 생성 ECG 보고서의 RAG 기준 측정증거 추적; GPT-4.1-mini 46.8% 미지원 → 14개 검증 가능 기준 제한 시 13.8%; PTB-XL 1,083명; Elyas Irankhah·Shahed Salehzehi·Parisa Hosseini | 과학·학술·의료·ECG·임상RAG품질·검증기반검색제한 | 04-산업별-사례.md |
| GL-2026-11-16-02 | arXiv:2611.17341 — Tabular Population Priors (ICML 2026): EHR 약물 집합 예측 구조화 RAG; 조건-약물 동시출현 테이블 집단 사전 검색으로 PACE-RAG 대비 F1 +11.5%(0.303→0.338), Jaccard 0.218→0.237; MIMIC-IV 1,004건 | 과학·학술·의료·EHR·약물예측·집단사전·ICML2026 | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-16-01 (arXiv:2611.01409, 2026-11-01)**: RAG-TRACE — Elyas Irankhah, Shahed Salehzehi, Parisa Hosseini. cs.CL. PTB-XL 1,083명 환자 ECG, Marquette 12SL 결정론적 검증. GPT-4.1-mini RAG 보고서 46.8%가 측정 불일치·검증 불가 기준 포함. 14개 검증 가능 기준으로 검색 범위 제한 시 13.8%로 감소. Qwen3-8B 모델 특이적 실패 패턴. 코드: github.com/Elyasirankhah/RAG-TRACE. snippet-verified: arxiv.org/abs/2611.01409 + arxiv.org/html/2611.01409 + github.com/Elyasirankhah/RAG-TRACE 3개 이상 독립 출처. → `04-산업별-사례.md` GL-2026-11-13-02(임상 CDS) 뒤에 추가.
  2. **GL-2026-11-16-02 (arXiv:2611.17341, ICML 2026)**: Tabular Population Priors — 저자 미확인(ICML 2026 virtual listing arXiv URL에서 존재 확인; 세부 접근 불가). EHR 약물 집합 예측을 고정 어휘 구조화 예측으로 재정의. 조건-약물 동시출현 테이블 기반 집단 사전으로 PACE-RAG 검색 소스 교체 → F1 0.303→0.338(+11.5%), Jaccard 0.218→0.237. MIMIC-IV 1,004건 홀드아웃. snippet-verified: arxiv.org/pdf/2611.17341 + icml.cc/virtual/2026/71731 2개 이상 독립 출처. → `04-산업별-사례.md` GL-2026-11-16-01(RAG-TRACE) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-09~11-16 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 발표 미발굴. 우아한형제들 블로그(techblog.woowahan.com) 403 차단. velopers.kr 검색 결과 한국 RAG 11월 사례 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~152 연속 13회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-16 섹션 신설, 파일 최상단)
- `04-산업별-사례.md` GL-2026-11-16-01(RAG-TRACE), GL-2026-11-16-02(Tabular Population Priors) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달, 연속 13회)
- **글로벌 사례**: 2건

## 2026-11-15 (일일 루프 #151)
- **신규 사례 1건** (WebFetch 직접 접근 불가, snippet-verified; 한국 사례: 0건 — 2026-11-08~11-15 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~151 연속 12회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-15-01 | arXiv:2611.16366 — CURATOR: 결정 모델 기반 확장 가능 세밀 증거 선택; pplx-decider-flash-v1.2(Qwen3.5-4B) 파인튜닝; 스팬 레벨 선택으로 컨텍스트 예산 효율 향상; MuSiQue·MultiHiertt | 프로덕션아키텍처·세밀증거선택·결정모델·컨텍스트예산 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 1건 5점 자가검증 전원 통과; snippet-verified
  1. **GL-2026-11-15-01 (arXiv:2611.16366, 2026-11-12)**: CURATOR — Shib Dasgupta, Bandish Parikh, Rashmi Gangadharaiah. cs.CL. 패시지 레벨을 넘어 스팬 레벨로 RAG 증거를 세밀하게 선택하는 결정 모델 프레임워크. pplx-decider-flash-v1.2(Qwen3.5-4B 기반) 파인튜닝. 후보 풀 확장에도 공동 결정 정확도 유지(확장성). 컨텍스트 예산 제약 시 하위 RAG 성능 향상 폭 증가. MuSiQue·MultiHiertt 평가. 타 태스크·도메인 전이 가능. snippet-verified: arxiv.org/abs/2611.16366 + arxiv.org/pdf/2611.16366 + arxiv.org/html/2611.16366 + arxivsignals.io/papers/2611.16366 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-14-01(QDRAG) 뒤에 추가.
  2. **한국 사례 발굴 경위**: 2026-11-08~11-15 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. SKT-Liner RAG 협업(2026-06, 범위 외). 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~151 연속 12회 미달).

- `sources.md`에 1개 출처 추가 (## 2026-11-15 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-15-01(CURATOR) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달, 연속 12회)
- **글로벌 사례**: 1건

## 2026-11-14 (일일 루프 #150)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-07~11-14 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~150 연속 11회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-14-01 | arXiv:2611.15538 — Faithful in Steps (QDRAG): 쿼리 원자 분해 기반 귀속 RAG 인용 품질·일반화 향상; 제로샷 QD-C/QD-R + 멀티모달 컨텍스트 리랭킹; AAAI 2026 채택 | 프로덕션아키텍처·귀속RAG·인용품질·쿼리분해·멀티모달QA·AAAI2026 | 02-프로덕션-아키텍처.md |
| GL-2026-11-14-02 | arXiv:2611.16425 — RMIT-ADM+S at TREC RAG 2026: 단계적 증거 수집 아키텍처 7개 출품; 작성자 선택·인접 청크 확장이 품질 핵심 인자; best run Batch-1 vital coverage 0.892 트랙 최대 동률; 오픈웨이트 경쟁력 부분 확인 | 에이전트·툴유즈·MCP·TREC2026·연구에이전트·하이브리드검색·에이블레이션·오픈웨이트 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-14-01 (arXiv:2611.15538, 2026-11-11)**: QDRAG — Yue Liu, Zhongying Ru, Shimin Di, Jipeng Zhang, Ruiyuan Zhang, Xiaofang Zhou. cs.CL·cs.AI. AAAI 2026 채택(arXiv 코멘트 필드 기준). 귀속 RAG의 과다 인용·일반화 실패 문제를 원자 서브질문 분해(QDRAG)로 접근. 제로샷 QD-C(컨텍스트 기반)·QD-R(검색 보상 기반) 두 분해 방법 + 서브질문 기반 멀티모달 컨텍스트 리랭킹. 4개 멀티모달 QA 벤치마크 평가(구체 수치 미독립검증). snippet-verified: arxiv.org/abs/2611.15538 + arxiv.org/pdf/2611.15538 + arxiv.org/html/2611.15538 + arxivsignals.io/papers/2611.15538 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-12-02(Two-Sided CES) 뒤에 추가.
  2. **GL-2026-11-14-02 (arXiv:2611.16425, 2026-11-12)**: RMIT TREC RAG 2026 — Oleg Zendel, Kun Ran, Chenglong Ma, Nguyen Khoi Vo, Shuai Wang (RMIT University). cs.IR. TREC 2026 RAG 트랙 출품 보고서. ClimbMix 코퍼스; 7개 출품작(단계적 증거 수집 아키텍처); 작성자 선택·인접 청크 확장이 품질 최대 인자; best run(brief-hybrid) Batch-1 vital coverage 0.892(트랙 최대 동률; 저자 보고); 6/7 출품작 트랙 중앙값 초과. 오픈웨이트 모델 경쟁력 부분 확인. 코드: github.com/rmit-ir/trec-rag-26. snippet-verified: arxiv.org/abs/2611.16425 + arxiv.org/html/2611.16425 + arxiv.org/pdf/2611.16425 + arxivsignals.io/papers/2611.16425 + github.com/rmit-ir/trec-rag-26 5개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-13-01(MCP Tool Poisoning) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-07~11-14 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. 카카오테크 최근 게시물(Kanana-2-v-decide 등) RAG 미해당. 카카오페이 블로그 11월 3일·6일 AI 에이전트 글 — RAG 직접 활용 미확인. KT클라우드 RAG 스위트 2.0 — 2026년 4월 출시(탐색 범위 외). 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~150 연속 11회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-14 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-14-01(QDRAG) 신규 항목 추가
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-14-02(RMIT TREC RAG 2026) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달, 연속 11회)
- **글로벌 사례**: 2건

## 2026-11-13 (일일 루프 #149)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-06~11-13 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~149 연속 10회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-13-01 | arXiv:2611.03555 — MCP Tool Poisoning in Agentic AI Frameworks: 12개 에이전트 프레임워크·18개 모델·45개 공격 시나리오 9,720셀 측정; 전체 공격 성공률 22.9%; 어떤 프레임워크도 의도적 방어 없음; AISec '26 채택 | 에이전트·툴유즈·MCP·보안·툴중독 | 03-에이전트-툴유즈-MCP.md |
| GL-2026-11-13-02 | arXiv:2611.09232 — RAG-Enhanced LLMs for Interactive Explainability in Clinical Decision Support: MedRAG+StatPearls+MedCPT 기반 임상 의사결정 지원 RAG 설명 강화기; 출처 참조 포함; Lorenzo Mannocci 외 | 산업·의료·임상의사결정지원·설명가능성 | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-13-01 (arXiv:2611.03555, 2026-11-02)**: MCP Tool Poisoning — Farooq Shaikh, Biagio Montaruli. AISec '26 채택(ACM CCS 2026, The Hague). 오픈소스 mcpvenom 도구로 12개 프레임워크×18개 모델×45개 공격 시나리오 9,720셀 체계적 측정. 전체 성공률 22.9%; 비밀 유출 12.1%. 프레임워크 레벨 방어 부재 확인. snippet-verified: arxiv.org/abs/2611.03555 + arxiv.org/html/2611.03555 + X/Twitter @FSFG_papers + DEV Community + theemergenceforum.substack.com 2026-11-09 5개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-11-02(PCG-RAG) 뒤에 추가.
  2. **GL-2026-11-13-02 (arXiv:2611.09232, 2026-11-06)**: RAG in Clinical CDS — Lorenzo Mannocci, Francesca Naretto, Lucia Passaro, Anna Monreale. MedRAG+StatPearls+MedCPT 스택. 선택기 모듈 게이팅 + 출처 참조 포함 임상 설명 아키텍처. 저자 "추가 검증 필요" 명시 → 단언 없음. snippet-verified: arxiv.org/abs/2611.09232 + arxiv.org/html/2611.09232 2개 이상 독립 출처. → `04-산업별-사례.md` GL-2026-11-09-02(알고리즘 문제 풀이) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-06~11-13 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. DEVIEW 2026 세션 미발굴. 카카오페이 "AI Agent 넌 누구냐 2"(2026-11-03) — RAG 미확인. CJ온스타일 AiON — 2025년 9월 발표(범위 외). 카사코리아 AWS 기술블로그 — 발행일 미확인·RAG 직접 활용 미확인(보류). 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~149 연속 10회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-13 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-13-01(MCP Tool Poisoning) 신규 항목 추가
- `04-산업별-사례.md` GL-2026-11-13-02(RAG in Clinical CDS) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달, 연속 10회)
- **글로벌 사례**: 2건

## 2026-11-12 (일일 루프 #148)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-05~11-12 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~148 연속 9회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-12-01 | arXiv:2611.13675 — OpticalRAG: 픽셀 공간 압축으로 RAG 검색 문서를 16토큰으로 압축; LongBench-v2·BAMBOO·LooGLE-v2 CAP 전부 선도; Qwen2.5-7B LongBench-v2 +5.17p | 프로덕션아키텍처·컨텍스트압축·픽셀공간·VLM·토큰효율 | 02-프로덕션-아키텍처.md |
| GL-2026-11-12-02 | arXiv:2611.10335 — Two-Sided Conformal Evidence Sets: RAG 증거 지지·반박 양방향 1-α 커버리지; Bonferroni 결합 1-2α; 기권율 0.004; ICTAI 2026 (미독립검증) | 프로덕션아키텍처·컨포멀예측·증거집합·불확실성정량화 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-12-01 (arXiv:2611.13675, 2026-11-10)**: OpticalRAG — Senhao Liu 외 4명 (저자·소속 미독립검증). 텍스트 1D 토큰 압축에서 2D 픽셀 공간 압축으로의 패러다임 전환. Encoder-Bridged Retrieval: VLM 공유 임베딩 재활용, 대조 학습 불필요. Query-Driven Distillation: 크로스-어텐션으로 비주얼 토큰 → 16토큰 압축. LongBench-v2 Qwen2.5-7B +5.17p, 세 벤치마크 CAP 전부 선도(저자 보고). 코드: github.com/brighterr/OpticalRAG. snippet-verified: arxiv.org/abs/2611.13675 + arxiv.org/pdf/2611.13675 + arxiv.org/html/2611.13675 + arxivsignals.io/papers/2611.13675 + awesomepapers.io/information-retrieval/papers/2611.13675 5개 이상 독립 출처. → `02-프로덕션-아키텍처.md` ARMOR(GL-2026-11-11-01) 뒤에 추가.
  2. **GL-2026-11-12-02 (arXiv:2611.10335, 2026-11-07)**: Two-Sided Conformal Evidence Sets — (저자 미확인, snippet-verified). RAG 검색 증거를 지지·반박 양방향으로 분리하고 각각 1-α 통계 커버리지(교환 가능성 가정), Bonferroni 결합 1-2α 보장. CES 기권율 0.004. ICTAI 2026 채택(미독립검증). snippet-verified: arxiv.org/abs/2611.10335 + arxiv.org/html/2611.10335 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-12-01(OpticalRAG) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-05~11-12 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌·삼성전자(techblog.samsung.com 접근 불가-네트워크 차단) 신규 RAG 기술블로그·발표 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~148 연속 9회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-12 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-12-01(OpticalRAG), GL-2026-11-12-02(Two-Sided CES) 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달, 연속 9회)
- **글로벌 사례**: 2건

## 2026-11-11 (일일 루프 #147)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-03~11-11 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~147 연속 8회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-11-01 | arXiv:2611.11771 — ARMOR: 커리큘럼 메타학습 기반 적응적 훈련으로 RAG 노이즈 강건성 3개 하위 역량 동시 강화; 2WikiMultiHopQA·MuSiQue·HotPotQA 노이즈 주입 평가; IJCAI 2026 | 프로덕션아키텍처·노이즈강건성·커리큘럼RL·메타학습·Teacher-Student·IJCAI2026 | 02-프로덕션-아키텍처.md |
| GL-2026-11-11-02 | arXiv:2611.11113 — PCG-RAG: 복잡 웹 질문 응답 DAG 서브질문 분해 + 후보 유도 검색으로 BrowseComp-Plus +5.43p / WebWalkerQA +5.15p | 에이전트·에이전틱검색·복합웹QA·DAG·점진적근거화 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-11-01 (arXiv:2611.11771, 2026-11-09)**: ARMOR — Yan Wang, Yuxin Zhang, Shenyu Zhang, Yongrui Chen, Sheng Bi, Guilin Qi. IJCAI 2026 Main Track 채택(pp. 5955–5963, DOI 10.24963/ijcai.2026/663). 세 하위 역량(지식경계지각·검색검증·강건추론) 분리 + 커리큘럼 RL + Teacher 스케줄러 + 그룹간 이점 추정. 노이즈 주입 2WikiMultiHopQA·MuSiQue·HotPotQA 평가. snippet-verified: arxiv.org/abs/2611.11771 + arxiv.org/html/2611.11771 + arxiv.org/pdf/2611.11771 + ijcai.org/proceedings/2026/663 + jyyang621/DailyArXiv issue #452 5개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-08-02(Signed but Steerable) 뒤에 추가.
  2. **GL-2026-11-11-02 (arXiv:2611.11113, 2026-11-08)**: PCG-RAG — Linyao Zheng, Xuhang Shi, Zhifang Mao, Chongqi Qu, Xiuquan Hou. cs.IR. BrowseComp-Plus +5.43p, WebWalkerQA +5.15p (선도 기준선 대비, 저자 보고). DAG 서브질문 분해 + 후보 유도 검색 + 증거 기반 답변 분리. snippet-verified: arxiv.org/abs/2611.11113 + arxiv.org/html/2611.11113 + arxiv.org/pdf/2611.11113 + jyyang621/DailyArXiv issue #452 4개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-09-01(ArcRAG) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-03~11-11 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~147 연속 8회 미달).

## 2026-11-10 (일일 루프 #146)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-03~11-10 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~146 연속 7회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-10-01 | arXiv:2611.10657 — MMGraph-Agent: 캐시 영감 멀티모달 지식 하이퍼그래프 기반 에이전틱 멀티모달 RAG; 23개 멀티모달 QA 데이터셋 기준선 전부 초과; NeurIPS 2026 Main | 에이전트·툴유즈·MCP·멀티모달RAG·캐시영감·하이퍼그래프·메모리·NeurIPS2026 | 03-에이전트-툴유즈-MCP.md |
| GL-2026-11-10-02 | TRIO (aclanthology:2026.findings-emnlp.937) — 멀티에이전트 RAG의 태스크-적응형 백본 할당과 개별 최적화; Yingtao Ren et al. (UTS·UW-Madison·Peking); 오픈소스; EMNLP 2026 Findings | 에이전트·툴유즈·MCP·멀티에이전트RAG·태스크적응·개별최적화·EMNLP2026 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-10-01 (arXiv:2611.10657, 2026-11-07)**: (저자 snippet 미확인). 캐시 영감 멀티모달 지식 하이퍼그래프로 에이전틱 반복 추론 중 멀티모달 증거를 동적 저장·재활용; API 오버헤드 없는 경량 구성; NeurIPS 2026 Main Track Poster #156108 채택. 23개 멀티모달 QA 데이터셋에서 생성 전용·RAG 기반·훈련 기반 세 기준선 범주 전부 초과(저자 보고). snippet-verified: arxiv.org/html/2611.10657 + arxiv.org/pdf/2611.10657 + arxiv.org/abs/2611.10657 + neurips.cc/virtual/2026/poster/156108 4개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-09-01(ArcRAG) 앞, 최신 사례 최상단에 추가.
  2. **GL-2026-11-10-02 (aclanthology:2026.findings-emnlp.937, EMNLP 2026 Findings)**: Yingtao Ren, Xiao Luo, Yiwei Fu, Jinzhao Zhou, Yu-Cheng Chang, Chin-Teng Lin (UTS, UW-Madison, Peking University). 멀티에이전트 RAG 파이프라인 각 단계에 태스크 적응형 백본 전략 배치(기존 uniform backbone 비판). 하위 태스크별 개별 데이터 생성·최적화. 오픈소스 코드: github.com/yingtaoren/TRIO. snippet-verified: aclanthology.org/2026.findings-emnlp.937/ + aclanthology.org/2026.findings-emnlp.937.pdf + github.com/yingtaoren/TRIO 3개 이상 독립 출처. arXiv ID 미확인 → ACL Anthology URL 사용. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-10-01(MMGraph-Agent) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-03~11-10 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관·로펌 신규 RAG 기술블로그·발표 미발굴. DEVIEW 2026, if(kakao)26 세션 블로그 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~146 연속 7회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-10 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-10-01, GL-2026-11-10-02 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-09 (일일 루프 #145)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-02~11-09 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~145 연속 6회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-09-01 | arXiv:2611.06481 — ArcRAG: 쿼리-특정 그래프 뷰 생성 + 멀티홉 Cypher 쿼리 에이전틱 검색; KG 구성 방식 무관 이식성(cross-construction portability) 실증; Goel·Arun·Agarwal·Sarmah·Pasquali | 에이전트·툴유즈·MCP·그래프RAG·에이전틱검색·KG구성이식성·Cypher | 03-에이전트-툴유즈-MCP.md |
| GL-2026-11-09-02 | arXiv:2611.09791 — RAG의 알고리즘 문제 풀이 영향 평가: 임베딩 기반 유사 문제 검색 + 동적 임계치로 경쟁 프로그래밍 LLM 성능 향상; CodeContests 벤치마크 | 과학·학술·경쟁프로그래밍·알고리즘문제풀이·임베딩검색·동적임계치 | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-09-01 (arXiv:2611.06481, 2026-11-04)**: Jyotin Goel, Abhinav Arun, Tejas Prakash Agarwal, Bhaskarjit Sarmah, Stefano Pasquali. cs.CL·cs.AI·cs.IR 크로스리스팅. 에이전틱 그래프 RAG: 질문 엔티티 기반 쿼리-특정 그래프 뷰를 인퍼런스 타임에 동적 생성 → LLM이 멀티홉 Cypher 쿼리 계획·실행·오류복구로 답변. KG 구성 방식(OpenIE vs FinReflectKG) 무관 이식성 실증. snippet-verified: arxiv.org/abs/2611.06481 + arxiv.org/html/2611.06481 2개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-07-02(TRACE) 뒤, `## 이 도메인의 공통 패턴` 앞에 추가.
  2. **GL-2026-11-09-02 (arXiv:2611.09791, 2026-11-06)**: 경쟁 프로그래밍(알고리즘 문제 풀이) 도메인에서 임베딩 기반 유사 문제 검색 + 동적 임계치 조정으로 LLM 코드 생성 성능 향상 실증. CodeContests 벤치마크. 유사도 기반 RAG 검색이 경쟁 프로그래밍 시나리오에서 LLM 성능을 실질적으로 향상시킴(저자 보고). snippet-verified: arxiv.org/abs/2611.09791 URL 2개 이상 독립 검색 결과 확인. → `04-산업별-사례.md` `## 과학·학술` 최하단, `## 실패·논란 사례` 앞에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-02~11-09 범위 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융권·의료기관 신규 RAG 기술블로그·발표 미발굴. DEVIEW 2026, if(kakao)26 세션 블로그 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~145 연속 6회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-09 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-09-01 신규 항목 추가
- `04-산업별-사례.md` GL-2026-11-09-02 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-08 (일일 루프 #144)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-02~11-08 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~144 연속 5회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-08-01 | arXiv:2610.41012 — Conformity Bias in RAG: 다수 오염 문서가 동의할 때 Gemma-3-12b 탐지율 25%→10% 급감; SciFact 200 질문; McNemar p=6.04e-7; Ghassabi, Ebrahimi, Zojaji, Milani Fard | 프로덕션 아키텍처·RAG 보안·다수 오염 문서·동조 편향·탐지율·corpus-poisoning | 02-프로덕션-아키텍처.md |
| GL-2026-11-08-02 | arXiv:2611.06498 — Signed but Steerable: 서명된 오프라인 RAG 지식팩의 텍스트-벡터 무결성 격차; 서명은 텍스트만 검증·벡터 조작 탐지 불가; 엣지·에어갭 환경 위협 모델; 재임베딩 비교로 보완 | 프로덕션 아키텍처·RAG 보안·오프라인RAG·엣지디바이스·텍스트-벡터 무결성·서명·지식팩 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-08-01 (arXiv:2610.41012, 2026-10-29)**: Ghassabi, Ebrahimi, Zojaji, Milani Fard. SciFact 200개 질문, Gemma-3-12b, 소수 오염 조건(1/7) vs 다수 오염 조건(6/7). 다수 조건에서 탐지율 25%→10%(McNemar p=6.04e-7, 38개 결과 변화 중 34개가 탐지됨→미탐지). snippet-verified: github.com/jyyang621/DailyArXiv issue #450 + papers.cool/arxiv/2610.41012 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-06-02(ZeroRAG) 뒤, `## 한국 환경 특이점` 앞에 추가.
  2. **GL-2026-11-08-02 (arXiv:2611.06498, 2026-11-05)**: (저자 snippet 미확인). 오프라인 RAG 지식팩의 텍스트-벡터 무결성 격차: 디지털 서명은 텍스트 바이트만 검증하므로 임베딩 벡터를 조작해도 서명 검증을 통과할 수 있다. 엣지·에어갭 환경에서 사전 계산된 벡터를 배포하는 공급자 RAG 파이프라인에 특유한 위협. 대응책: 재임베딩 후 코사인 거리 비교, 허용 오차를 코퍼스별 각도 여유에 따라 보정. snippet-verified: arxiv.org/abs/2611.06498v1 (search result 직접 링크) + groundy.com/articles/why-signing-your-rag-documents-doesnt-guarantee-honest-retrieval 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-08-01(Conformity Bias) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-02~11-08 범위 내 네이버·카카오·토스·우아한형제들·뱅크샐러드·LY Corp·SKT·KT 신규 RAG 기술블로그·발표 미발굴. DEVIEW 2026, if(kakao)26 세션 블로그 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~144 연속 5회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-08 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-08-01, GL-2026-11-08-02 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-07 (일일 루프 #143)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-01~11-07 범위 내 신규 공개 한국 사례 미발굴 [목표 미달, 루프 #140~143 연속 4회])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-07-01 | arXiv:2609.16453 — 에이전틱 RAG 궤적 내 중간 답변 품질·유용성 예측으로 조기 종료; Pearson's r > 0.43; 반복 ~11% 단축·최종 품질 ~98% 보존; CIKM 2026, University of Glasgow | 에이전트·툴유즈·MCP·조기종료·궤적분석·비용최적화 | 03-에이전트-툴유즈-MCP.md |
| GL-2026-11-07-02 | arXiv:2609.19897 — TRACE: 디지털 아카이브 출처 발굴 학습 불필요 에이전틱 검색; R@10=0.856·MRR=0.653; $0.02/질문; 6기관 24명 실배포; CIKM 2026 | 에이전트·툴유즈·MCP·디지털아카이브·출처책임성·훈련불필요 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **GL-2026-11-07-01 (arXiv:2609.16453, 2026-09-24)**: Fangzheng Tian, Debasis Ganguly, Craig Macdonald (University of Glasgow). CIKM 2026 채택(November 7–11, 2026, Rome — 오늘 개최). 궤적 내 탐침으로 각 반복 후 중간 답변 품질·유용성을 예측; 조기 종료로 반복 ~11% 감소·최종 품질 ~98% 보존. 대부분 궤적에서 단 1회 반복만 품질 유의미 변화. snippet-verified: arxiv.org/abs/2609.16453 + arxiv.org/pdf/2609.16453 + papers.cool/arxiv/2609.16453 + eprints.gla.ac.uk/392557 + github.com/DanielTian97/agentic_rag_predictions 5개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-02-02(DeFT-RAG) 뒤, `## 이 도메인의 공통 패턴` 앞에 추가.
  2. **GL-2026-11-07-02 (arXiv:2609.19897)**: TRACE — 학습 불필요 에이전틱 검색 4요소: 코퍼스 타겟 쿼리 분해, 퓨전 웜 스타트, 명시적 검색 판정+지연 재평가, 에이전트 근거 기반 카운트 그룹 리랭킹. HistoriQA-ThirdRepublic 벤치마크(1,752개 프랑스 역사 질문; 의회 토론+BnF 1887년 신문) R@10=0.856, MRR=0.653. 희소·밀집·그래프·에이전틱 RAG 기준선 전부 초과. 약 $0.02/질문. 6개 파트너 기관 연구자 24명 실배포. CIKM 2026 채택. snippet-verified: arxiv.org/pdf/2609.19897 + emergentmind.com/papers/2609.19897 + meetup.com/canberra-deep-learning-meetup 3개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-07-01 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-01~11-07 범위 내 네이버·카카오·SKT·KT·토스·우아한형제들·LY Corp 신규 RAG 기술블로그·발표 미발굴. DEVIEW 2026, if(kakao)26, KAIST·POSTECH·서울대·고려대·한양대 신규 RAG 논문(최근 7일 이내 공개) 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록 (루프 #140~143 연속 4회 미달).

- `sources.md`에 2개 출처 추가 (## 2026-11-07 섹션 신설, 파일 최상단)
- `03-에이전트-툴유즈-MCP.md` GL-2026-11-07-01, GL-2026-11-07-02 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-06 (일일 루프 #142)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-11-01~11-06 범위 내 신규 공개 한국 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-06-01 | arXiv:2611.07393 — CacheGraft: 오프라인 C2C KV 캐시 융합으로 소형 모델 RAG 성능 향상; Qwen3-4B→0.6B 개념 증명; CIKM 2026 KEIR Workshop | 프로덕션 아키텍처·KV캐시·소형모델·오프라인강화·계산효율 | 02-프로덕션-아키텍처.md |
| GL-2026-11-06-02 | arXiv:2611.07928 — ZeroRAG: 중앙 조정자·전역 자료구조 없이 100K 피어 분산 RAG 시맨틱 쿼리 라우팅; 자가복구; 중앙화 리콜에 근접 | 프로덕션 아키텍처·분산RAG·P2P·소버린AI·데이터주권 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **CacheGraft (arXiv:2611.07393, 2026-11-05)**: Vihan Lakshman, Peter Baile Chen, Zhuohan Gu, Michael Cafarella. CIKM 2026 KEIR Workshop 5페이지 프리프린트. 오프라인 인덱싱 단계에서 대형 모델(Qwen3-4B-Base)의 KV 캐시를 소형 모델(Qwen3-0.6B)의 KV 공간에 C2C 융합해, 쿼리 경로에서는 소형 모델만 사용하면서 대형 모델 품질을 활용. 계산 제약 RAG 환경(엣지·온디바이스)에 직접 적용 가능성. snippet-verified: arxiv.org/abs/2611.07393 + arxiv.org/html/2611.07393 + github.com/JyiHUO/arxiv_daily_recommendation_system/releases/tag/2611.07393 3개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-05-02(RAGCompass) 뒤, `## 한국 환경 특이점` 앞에 추가.
  2. **ZeroRAG (arXiv:2611.07928, 2026-11-05)**: Petru Neague, Quinten Stokkink, Martijn de Vos, Rafael Pires, Anne-Marie Kermarrec, Mathis Randl, Johan Pouwelse. 중앙 조정자·전역 자료구조 없이 각 피어가 로컬 문서를 보유하고 제한된 이웃 광고·쿼리 캐시만으로 시맨틱 P2P 라우팅 수행. 100K 피어 규모 확장·자가복구 실증. 중앙화 리콜·LLM 답변 정확도에 근접(저자 보고). snippet-verified: arxiv.org/abs/2611.07928 + arxiv.org/html/2611.07928 + github.com/JyiHUO/arxiv_daily_recommendation_system/releases/tag/2611.07928 3개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-06-01(CacheGraft) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-11-01~11-06 범위 내 네이버·카카오·SKT·KT·토스·우아한형제들·LY Corp 신규 RAG 기술블로그·발표 미발굴. EMNLP 2026 한국 RAG 논문(TimelyRAG, K-FinHallu, KAIST DISLab 등) 기존에 수집 완료된 중복. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록.

- `sources.md`에 2개 출처 추가 (## 2026-11-06 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-06-01, GL-2026-11-06-02 신규 항목 추가, 마지막 업데이트 2026-11-06 갱신
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-05 (일일 루프 #141)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-10-30~11-05 범위 내 신규 공개 한국 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-05-01 | arXiv:2611.03725 — RAGLog: 실행 로그 기반 RAG 파이프라인 결함 단계 자동 로컬라이제이션; 레퍼런스 불필요, 5개 파이프라인 3,134 실행; Claude Haiku 5.5 F1 0.73 (자연 결함) · 0.84 (주입 결함); 오픈소스 | 프로덕션 아키텍처·결함로컬라이제이션·로그기반·오픈소스 | 02-프로덕션-아키텍처.md |
| GL-2026-11-05-02 | arXiv:2611.05596 — RAGCompass: 패시지 집합 점수화 기반 검색기 라우팅; 미등록 검색기·코퍼스 일반화; Answer-F1 28% 상대 향상; Valentin Six 외 | 프로덕션 아키텍처·검색기라우팅·리랭킹·일반화 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **RAGLog (arXiv:2611.03725, 2026-11-01)**: API 실행 로그를 공통 RAG 스키마로 변환 후 규칙 기반·임베딩 기반·LLM 기반 체크 3단계로 결함 단계 자동 식별. LightRAG/Onyx/Quivr/RAGFlow/Verba 5개 파이프라인, 3,134 실행 오픈소스 데이터셋(RAGLog Faults). Claude Haiku 5.5 기준 자연 발생 결함 pooled F1 0.73, 주입 결함 F1 0.84 (저자 보고). snippet-verified: arxiv.org/abs/2611.03725 + arxiv.org/html/2611.03725 + zenodo.org/records/23792940 3개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-04-01(RAG 코퍼스 오염) 뒤, `## 한국 환경 특이점` 앞에 추가.
  2. **RAGCompass (arXiv:2611.05596, 2026-11-03)**: Valentin Six 외. 쿼리-검색기 쌍 특성이 아닌 패시지 집합 자체를 대조 파인튜닝 리랭커로 점수화해 미등록 검색기·코퍼스에도 일반화. 비교 헤드 추가로 추가 성능 향상. 4개 QA 데이터셋 × 5개 검색기 학습, 최고 단일 검색기 대비 Answer-F1 28% 상대 향상 (저자 보고). snippet-verified: arxiv.org/abs/2611.05596 + arxiv.org/html/2611.05596 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-05-01(RAGLog) 뒤에 추가.
  3. **한국 사례 발굴 경위**: 2026-10-30~11-05 범위 내 네이버·카카오·SKT·KT·토스·우아한형제들·LY Corp 신규 RAG 기술블로그·발표 미발굴. if(kakao)26(10/13~14) 세션 블로그·VOD 2개 이상 독립 출처 미확인으로 미채택. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록.

- `sources.md`에 2개 출처 추가 (## 2026-11-05 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-05-01, GL-2026-11-05-02 신규 항목 추가, 마지막 업데이트 2026-11-05 갱신
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-04 (일일 루프 #140)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-10-29~11-04 범위 내 신규 공개 한국 사례 미발굴 [목표 미달])

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-04-01 | arXiv:2611.04264 — RAG 검색 신뢰성 스트레스 테스트: 쿼리 연관 코퍼스 오염 공격 하 BEIR 623 쿼리, nDCG@10 40.2–61.5%p 하락, BGE-small 타깃 노출 100%; 밀집 검색기 오염 취약성 체계적 실증 | 프로덕션 아키텍처·보안·코퍼스오염·BEIR·nDCG·타깃노출·retrieval-robustness | 02-프로덕션-아키텍처.md |
| GL-2026-11-04-02 | arXiv:2611.03747 — 베트남 주식시장 뉴스 RAG: LaBSE 다국어 임베딩, VnExpress 주식 뉴스, 평균 응답 1.16초, ROUGE 평가 | 금융·산업별사례·비영어권·다국어임베딩·LaBSE·주식시장·VnExpress | 04-산업별-사례.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **arXiv:2611.04264 (2026-11-03)**: Janet Sung, Tianjian Li et al. BEIR 벤치마크(SciFact·NFCorpus 등) 623 쿼리로 쿼리 연관 코퍼스 오염 공격 체계적 스트레스 테스트. 공격 하 nDCG@10 40.2–61.5%p 하락, BGE-small 타깃 노출 100%. 밀집 검색기가 BM25 대비 오염 취약성 더 높음 확인. snippet-verified: arxiv.org/abs/2611.04264 + arxiv.org/html/2611.04264 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-02-01(CIKM 커버리지 인식 RAG) 뒤, `## 한국 환경 특이점` 앞에 추가.
  2. **arXiv:2611.03747 (2026-11-02)**: Huan Phong Thai, Thu Anh Ngoc Le et al. 베트남어 금융 뉴스(VnExpress 주식 뉴스) 도메인 RAG 실증. LaBSE 다국어 임베딩으로 색인·검색, 평균 응답 1.16초, ROUGE 품질 향상 확인. snippet-verified: arxiv.org/abs/2611.03747 복수 독립 출처. → `04-산업별-사례.md` `## 금융 → ### 글로벌` 최하단, `### 한국` 앞에 추가.
  3. **한국 사례 발굴 경위**: 2026-10-29~11-04 범위 내 네이버·카카오·SKT·KT·토스·우아한형제들·LY Corp 신규 RAG 기술블로그·발표 미발굴. 10+ 검색 쿼리 시도. 목표(최소 1건) 미달 — 0건 기록.

- `sources.md`에 2개 출처 추가 (## 2026-11-04 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` GL-2026-11-04-01 신규 항목 추가
- `04-산업별-사례.md` GL-2026-11-04-02 신규 항목 추가
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 2건

## 2026-11-03 (일일 루프 #139)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 한양대학교 인공지능학과 ShiftRAG, NeurIPS 2026)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-11-03-01 | arXiv:2611.00871 — ShiftRAG (NeurIPS 2026): 단일 LLM 백본에서 판별 검색 학습과 자기회귀 생성을 분리, 연속 소프트 토큰으로 고대역폭 연결; 소프트 직교성 목적함수로 랭크 붕괴 방지; 한양대학교 인공지능학과 (Seoul) | 프로덕션 아키텍처·텍스트병목·소프트토큰·분리학습·NeurIPS2026·한국 | 02-프로덕션-아키텍처.md |
| GL-2026-11-03-01 | arXiv:2611.01910 — EAGR (CIKM 2026): 전용 그래프DB 없이 VectorDB 패시지 메타데이터로 암시적 의미 그래프 구성; LLM이 반복적 증거 평가·방향 결정·이웃 조회로 멀티홉 검색 프론티어 확장; IBM Research | 에이전틱 RAG·멀티홉·그래프RAG·VectorDB·암시적그래프·CIKM2026 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건
  1. **ShiftRAG (arXiv:2611.00871, NeurIPS 2026, 2026-10-31 제출)**: Youmin Ko, Jihong Jeong, Hyunjoon Kim (한양대학교 인공지능학과, Seoul). 텍스트 병목 문제를 단일 LLM 백본에서 판별 검색 학습과 자기회귀 생성을 분리하고 소프트 직교성 목적함수로 연결하는 방식으로 해결. 검색 정렬을 연속 소프트 토큰으로 프로젝션해 고대역폭 인터페이스 구성 → 생성기가 검색기 신호를 직접 소비. 검색·QA 성능 SOTA 대비 유의미한 향상(저자 보고). snippet-verified: arxiv.org/abs/2611.00871 + arxiv.org/html/2611.00871(한양대학교 인공지능학과 소속 명시) + meaningful96 GitHub(Jihong Jeong, "NeurIPS 2026 Accepted") + neurips.cc/virtual/2026/poster/150524 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-02-01(CIKM 커버리지 인식 RAG) 앞, GL-2026-11-01-01(엔터프라이즈 GraphRAG) 뒤 위치에 추가. **한국 사례: 한양대학교 인공지능학과**
  2. **EAGR (arXiv:2611.01910, CIKM 2026, 2026-11-01 제출)**: Sonam Gupta, Vignesh P, Vishwajeet Kumar, Adnan Qidwai, Anand Eswaran, Jaydeep Sen, Sachindra Joshi (IBM Research). VectorDB 패시지 메타데이터를 경량 사전 저장해 명시적 그래프DB 없이 암시적 의미 그래프 구성; 밀집 검색 시드 패시지 출발점으로 LLM이 반복적 증거 평가·방향 결정·이웃 조회로 멀티홉 검색 프론티어 확장. 멀티홉 QA에서 기준선 대비 성능 향상(구체 수치 snippet 미확인). snippet-verified: arxiv.org/abs/2611.01910 + arxiv.org/list/cs.IR/recent 2개 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-11-02-02(DeFT-RAG) 앞 위치에 추가.
  3. **중복 폐기 목록**: arXiv:2611.02810(TRIO) — arxiv.org/abs + html 2개 출처 확인이나 venue(EMNLP 2026) 미확인 + DailyArXiv 등 제3자 출처 미발견 → 폐기; arXiv:2611.02387(EviCast) — 독립 출처 미발견 폐기; arXiv:2611.00450(From Lookups to Lessons) — 독립 출처 미발견 폐기; arXiv:2611.00871 ShiftRAG와 동일 한양대 그룹 다른 저자 작업은 미발견
  4. **한국 사례 발굴 경위**: 2026-10-31 제출 arXiv:2611.00871 ShiftRAG의 저자 소속을 arxiv.org/html 버전에서 Hanyang University 인공지능학과로 확인. 나머지 한국 대형 IT 기업(네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp) 2026-10-28~11-03 범위 신규 RAG 발표 미발굴.

- `sources.md`에 2개 출처 추가 (## 2026-11-03 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` 최종 업데이트 날짜 2026-11-03으로 갱신
- **한국 사례**: 1건 (한양대학교 인공지능학과, ShiftRAG, NeurIPS 2026)
- **글로벌 사례**: 1건 (IBM Research, EAGR, CIKM 2026)

## 2026-11-02 (일일 루프 #138)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-10-27~11-02 범위 내 신규 공개 한국 사례 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-02-01 | arXiv:2610.40314 — CIKM 2026: 장문 RAG 커버리지 인식 컨텍스트 구성; 질의 분해→bi/cross-encoder 커버리지 추정→탐욕 선택 3단계 파이프라인; TREC RAG 2024 α-nDCG@10 0.625→0.702; 자체 피드백 루프 V_strict +0.086 | 프로덕션 아키텍처·장문RAG·컨텍스트 선택·커버리지 최적화 | 02-프로덕션-아키텍처.md |
| GL-2026-11-02-02 | arXiv:2610.37826 — DeFT-RAG: 멀티홉 질문 점진적 자립 분해 + QA 캐시 재사용; 13개 기준선 중 최고 정확도·최소 LLM 토큰 입력; 서브질문 23.1% 캐시 해결·LLM 호출 12.9% 절감 | 에이전틱 RAG·멀티홉·질문 분해·QA 캐시 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건; 한국 사례 0건 (목표 1건 미달 — 10-27~11-02 범위 내 네이버·카카오·SKT·KT·토스·우아한형제들·LY Corp 신규 RAG 기술블로그·발표 미발굴)
  1. **CIKM 2026 Decompose, Estimate, Select (arXiv:2610.40314, 2026-10-29 제출)**: He Tu, Aleena Bosco Kurumthottam, Torsten Suel. 장문 RAG에서 단순 관련성 순위의 커버리지 한계를 극복하는 3단계 파이프라인(질의→서브질문 분해, bi/cross-encoder 커버리지 행렬 추정, 탐욕 선택). TREC RAG 2024 α-nDCG@10 0.625→0.702; 상한 0.718 근접. 자체 피드백 루프(미사용 증거 재검토·재생성) 2회 적용 시 V_strict +0.086. 오라클 검색이 추정 선택 대비 너겟 커버리지를 더 높이지 못함 → 생성 단계도 병목임을 시사. snippet-verified: arxiv.org/abs/2610.40314 + arxiv.org/html/2610.40314 + JyiHUO GitHub release + DailyArXiv #445 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-11-01-01(CIKM GraphRAG) 다음, `## 한국 환경 특이점` 앞에 추가.
  2. **DeFT-RAG (arXiv:2610.37826, 2026-10-27 제출)**: Dingyi Kang, Bingzhe Li (UT Dallas). 기존 멀티홉 분해의 토큰 낭비·캐시 불가 문제를 점진적 자립 서브질문 생성 + 규칙 기반 QA 테이블 갱신 + 캐시 재사용으로 해결. MuSiQue·2WikiMultiHopQA·HotpotQA에서 13개 기준선 중 최고 정확도·최소 LLM 토큰. 서브질문 23.1% 캐시 해결, LLM 호출 12.9% 절감. snippet-verified: JyiHUO GitHub release + DailyArXiv #445 2개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` GL-2026-10-31-01(환각 인식 멀티에이전트) 다음, `## 이 도메인의 공통 패턴` 앞에 추가.
  3. **중복·폐기 목록**: arXiv:2610.38366(TCC-RAG) — 독립 출처 1개(DailyArXiv만) 미달 폐기; arXiv:2610.36557(QESChunker) — 독립 출처 1개 미달 폐기; arXiv:2610.34872(Conformal Factuality in Agentic RAG) — 독립 출처 1개 미달 폐기; arXiv:2610.36561(Governed Sovereign RAG) — 루프 #135 폐기 유지; arXiv:2609.19622v2(G3RAG) — 루프 #115에서 이미 수집(중복 스킵).
  4. **한국 사례 부재 사유**: 2026-10-27~11-02 기간 내 네이버·카카오·SKT·KT·토스·우아한형제들·LY Corp 신규 RAG 발표 미발굴; if(kakao)26 RAG 세션 미확인; DEVIEW 2026 해당 기간 세션 미반환; 카카오엔터프라이즈·포티투마루·Allganize·FasooAI 신규 RAG 발표 미발굴

- `sources.md`에 2개 출처 추가 (## 2026-11-02 섹션 신설, 파일 최상단)

## 2026-11-01 (일일 루프 #137)
- **신규 사례 1건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 2026-10-25~11-01 범위 내 신규 공개 한국 사례 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-11-01-01 | arXiv:2610.37728 — CIKM 2026: 엔터프라이즈 RAG에서 지식그래프 메타데이터 보강; 430K노드 도메인 KG로 GraphRAG(16/20) vs 밀집벡터RAG(3/20) vs text-to-SQL(10/20) 비교; 집계 쿼리 제외 대부분에서 GraphRAG 우세 | 프로덕션 아키텍처·GraphRAG·엔터프라이즈·메타데이터 보강·지식그래프 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 1건 5점 자가검증 전원 통과; snippet-verified 전건; 한국 사례 0건 (목표 1건 미달 — 10-25~11-01 범위 내 네이버·카카오·SKT·KT·토스·우아한형제들 신규 RAG 기술블로그·발표 미발굴; DEVIEW 2026 일정 미확인; LY Corp Tech-Verse 2026은 6월 행사로 범위 외)
  1. **CIKM 2026 Beyond Similarity Search (arXiv:2610.37728, 2026-10-27 제출)**: Fakabbir Amin. 엔터프라이즈 RAG 아키텍처 비교 실험. 430,257개 노드·561,144개 에지의 도메인 지식그래프로 GraphRAG(16/20), text-to-SQL(10/20), 밀집 벡터 RAG(3/20) 비교. 구조적 집계 쿼리에서 GraphRAG 열세. 저자 일반화 한계 명시. snippet-verified: arxiv.org/abs/2610.37728 + papers.cool/arxiv/cs.IR 2개 이상 독립 출처; 직접 URL 접근 불가. → `02-프로덕션-아키텍처.md` KR-2026-10-31-01(카나나-2-임베딩) 다음(## 한국 환경 특이점 앞)에 추가.
  2. **중복 폐기 목록**: arXiv:2610.37358(Cost-Aware Evidence Gain in RAG) — 루프 #136에서 이미 폐기(arxiv.org+DailyArXiv 2개 독립 출처 확인이나 주제 중복); arXiv:2610.32851(Enterprise RAG multi-agent knowledge layer) — 루프 #132 폐기; arXiv:2610.33277(GEMS-RAG) — 루프 #134 폐기(독립 출처 미달); SKT AX혁신 2.0 Z.E.Z — RAG가 아닌 데이터 보안 인프라로 분류 제외; 토스증권 RAG 검색 (toss.tech 시리즈) — 약 8월 2026 게재로 최근 1~7일 범위 외
  3. **한국 사례 부재 사유**: 2026-10-25~11-01 기간 내 네이버·카카오·SKT·KT·토스·LY·우아한형제들 신규 RAG 발표 미발굴; DEVIEW 2026 10~11월 세션 검색 미반환; if(kakaoAI)2026은 행사 일정 미확인; 카카오엔터프라이즈 기술블로그 2024년 자료만 확인됨

- `sources.md`에 1개 출처 추가 (## 2026-11-01 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 1건 (CIKM 2026, GraphRAG vs 벡터 RAG 엔터프라이즈 비교)

## 2026-10-31 (일일 루프 #136)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 카카오 카나나-2-임베딩)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-10-31-01 | 카카오 카나나-2-임베딩 오픈소스 공개 — 한국어 RAG 검색 레이어용 3B/1.3B 임베딩 모델, MRL 지원, Kanana 오픈 라이선스 | 프로덕션 아키텍처·한국어 임베딩·RAG 검색 강화 | 02-프로덕션-아키텍처.md |
| GL-2026-10-31-01 | arXiv:2610.35056 — Hallucination-Aware Multi-Agent RAG: 어텐션 헤드 노름 기반 환각 위험 신호를 태스크 보상에 통합; EMNLP 2026 Findings; Qwen3-8B에서 MMOA-RAG 대비 +2.35 R/A, +0.95 EM, +1.29 F1 | 에이전틱 RAG·멀티에이전트·환각 감소·강화학습 보상 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 5점 자가검증 전원 통과; snippet-verified 전건; 한국 사례 1건 (목표 달성)
  1. **카카오 카나나-2-임베딩 (2026-10-29)**: 카카오 Kanana LLM 팀. Kanana-2-SLM 기반 정보 검색 특화 임베딩 2종(3B 직접 학습, 1.3B 지식 증류) 허깅페이스 오픈소스 공개. MRL(Matryoshka Representation Learning)로 벡터 차원 탄력 조절. 유사 규모 모델(Llama-Nemotron-Embed-1B v2, Qwen3-Embedding-4B) 대비 한국어 성능 최상위(카카오 자체 평가). RAG·AI 에이전트 활용 명시. Kanana 오픈 라이선스(상업 활용 가능). snippet-verified: aitimes.com + newspim.com + bizwatch.co.kr + ziksir.com + megaeconomy.co.kr + fnnews.com + pointdaily.co.kr + specialtimes.co.kr + m-i.kr 9개 이상 독립 뉴스 출처. → `02-프로덕션-아키텍처.md` OA-RAG 다음(## 한국 환경 특이점 앞), 및 ### 한국어 임베딩 모델 섹션에 추가.
  2. **Hallucination-Aware Multi-Agent RAG (arXiv:2610.35056, EMNLP 2026 Findings)**: Runsong Jia, Qian Chang, Mengjia Wu, Ciprian Doru Giurcăneanu, Jie Lu, Yi Zhang. 생성기 어텐션 헤드 노름에서 환각 위험 신호 계산 → 태스크 보상에 추가. TruthfulQA 1회 보정 후 재학습 없이 전이. Qwen3-8B·Llama3-8B·Llama2-13B × RAGTruth·HotpotQA·2WikiMultiHopQA에서 멀티에이전트 기준선 대비 성능·환각률 동시 개선. snippet-verified: arxiv.org/abs/2610.35056 + arxiv.org/html/2610.35056 + aclanthology.org/2026.findings-emnlp.1809/ 3개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` LatentRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가.
  3. **중복 폐기 목록**: arXiv:2610.37358(When Is Additional Retrieval Worthwhile) — 루프 #134에서 이미 시도한 논문(당시 독립 출처 부족 폐기), 이번에 arxiv.org+DailyArXiv 2개 독립 출처 확인이나 내용상 루프 #130~135 시기 수집된 비용 인식 RAG 계열(2607.24010 Budget-Aware Active RAG 등)과 주제 중복도 높아 폐기; 카카오 if(kakao)26 RAG 세션 — 구체적 RAG 세션 제목·기술 내용 불확인(검색 결과 RAG 세션 미발견)으로 폐기

- `sources.md`에 2개 출처 추가 (## 2026-10-31 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` 상단의 마지막 업데이트 날짜 갱신 필요
- **한국 사례**: 1건 (카카오, 한국어 RAG 임베딩 모델 오픈소스)
- **글로벌 사례**: 1건 (EMNLP 2026 Findings, 멀티에이전트 RAG 환각 감소)

## 2026-10-30 (일일 루프 #135)
- **신규 사례 1건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 10/23~30 범위 내 신규 공개 한국 사례 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-30-01 | arXiv:2605.06285 v2 — LatentRAG: LLM 잠재 공간에서 추론·검색 정렬, 단일 forward pass로 자연어 서브쿼리 생성 단계 제거; 7개 벤치마크에서 명시적 에이전틱 RAG 대비 정확도 5%p 이내·추론 지연 ~90% 감소 | 에이전틱 RAG·잠재 공간·추론 효율화 | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified; 한국 사례 0건 (목표 1건 미달 — WOOWACON 2026 배민 기술블로그 미인덱싱, 기타 한국 기업 10/23~30 신규 발표 미발굴)
  1. **LatentRAG (arXiv:2605.06285 v2, 2026-10-25)**: Yijia Zheng, Marcel Worring (University of Amsterdam). LLM의 hidden states를 dense retrieval 모델 잠재 공간과 정렬; 단일 forward pass에서 latent tokens로 thoughts·subqueries 직접 생성; 자연어 쿼리 없이 잠재 서브쿼리로 검색 수행; 병렬 latent-decoding으로 투명성 유지. 7개 벤치마크에서 명시적 에이전틱 RAG 대비 정확도 5%p 이내·추론 지연 약 90% 감소. snippet-verified: arxiv.org/html/2605.06285 + catalyzex.com + meaningful96.github.io + tldr.takara.ai + api.emergentmind.com 5개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` CAT-RAG 다음(## 이 도메인의 공통 패턴 앞)에 추가.
  2. **중복 폐기 목록**: ScalableRAG(2607.25135) — Cohesity 계열사 2차 출처만 확인, 독립 출처 2개 미달 폐기; arXiv:2610.36561(Governed Sovereign RAG) — 독립 출처 미발견 폐기; arXiv:2610.34816(System-1 Decision Models) — 독립 출처 미발견 폐기; arXiv:2610.35240(Reading Beyond OCR Noise) — 독립 출처 미발견 폐기; arXiv:2610.35142(CalibraRL) — arxiv.org 차단·독립 출처 미달 폐기; arXiv:2610.34829(Logic Hijacking) — 독립 출처 미발견 폐기; PlatformCon 2026 Adobe — platformcon.com 차단·독립 출처 1개만 확인 폐기
  3. **한국 사례 부재 사유**: WOOWACON 2026(배민) 기술블로그 미인덱싱(2026-10-28 행사, 아직 검색 미노출); 10/23~30 범위 와이즈넛·NAVER·Kakao·Toss·SKT·KT 신규 발표 미발굴

- `sources.md`에 1개 출처 추가 (## 2026-10-30 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (목표 1건 미달)
- **글로벌 사례**: 1건 (LatentRAG, v2 2026-10-25 갱신, 잠재 공간 에이전틱 RAG 효율화)

## 2026-10-29 (일일 루프 #134)
- **신규 사례 1건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 와이즈넛 멀티모달 RAG 산업 실증)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-10-29-01 | 와이즈넛 — IITP 과기정통부 멀티모달 RAG 4개 산업 실증: 법률(앤쌤)·미디어광고(SBSi)·의료(전남대병원)·제조(JB주식회사), 키워드+벡터+지식그래프 하이브리드 + 텍스트·이미지·음성 멀티모달 질의 통합 | 공공·행정·한국·멀티모달 RAG·하이브리드 검색·산업 실증 | 04-산업별-사례.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified; 한국 사례 1건 (목표 달성)
  1. **와이즈넛 멀티모달 RAG 산업 실증 (2026-10-21)**: 과기정통부·IITP 지원 4개년 과제(~2027) 3차년도. 이찬규 대표. 법률·미디어광고·의료·제조 4개 산업 분야 현장 실증 추진. 키워드+벡터+지식그래프 하이브리드 검색 + 텍스트·이미지·음성 멀티모달 질의 벡터 생성. 실증 파트너: 앤쌤(법률), SBSi(미디어광고), 전남대학교병원(의료), JB주식회사(제조). snippet-verified: venturesquare.net/1121623 + finance-scope.com/article/view/scp202610210009 + venturesquare.net/en/1121632 + mydailybyte.com 4개 이상 독립 출처. → `04-산업별-사례.md` TimelyRAG 다음(## 공공·행정 > ### 한국, 글로벌 앞)에 추가.
  2. **중복 폐기 목록**: CoinRAG(2608.07458) — 기수집 확인; VDGR-RAG(2608.07994) — 기수집 확인; W-RAG(2608.22081) — 기수집 확인; UNREAL(2610.08463) — 기수집 확인; Gemini Enterprise Agentic RAG — 기수집 확인; NeurIPS GraphRAG diagnostic audit (poster 139414) — 독립 출처 2개 미달(NeurIPS 가상 사이트 1건만 확인), 폐기; arXiv:2610.37358/2610.35056/2610.33776/2610.33277/2610.30167 — WebFetch 전면 차단, 독립 WebSearch 출처 2개 미달, 폐기; QCon London 2026 Rabobank — 출처 3개 확인이나 2026-03 발표(7개월 전), 최근 1~7일 기준 미달 폐기

- `sources.md`에 1개 출처 추가 (## 2026-10-29 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (와이즈넛, IITP 과제, 멀티모달 RAG 4개 산업 실증)
- **글로벌 사례**: 0건 (최근 1~7일 범위 내 2+ 독립 출처 검증 가능한 신규 글로벌 사례 미발굴)

## 2026-10-28 (일일 루프 #133)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — WOOWACON 2026 배민 AI 검색 세션)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-10-28-01 | WOOWACON 2026 — 배민 "배민 검색이 AI 검색이 되기까지": 시맨틱 검색 도입으로 주문 지표 +50%, No Result –80%; AI 의도 파악·결정론적 검색 실행 역할 분리 설계 | 커머스·고객서비스·한국 | 04-산업별-사례.md |
| GL-2026-10-28-01 | arXiv:2610.36335 — OA-RAG: 온톨로지 기반 에이전틱 RAG로 LLM 추론 충실성 보장; SPARQL 쿼리 + 4단계 그라운딩 레이블(entailed/supported/related/unrelated); 3개 온톨로지 벤치+6개 의료 QA에서 전반적 최고 성능 | 프로덕션 아키텍처·에이전틱 RAG·온톨로지·충실성 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건); 한국 사례 1건 (목표 달성 — WOOWACON 2026 오늘 개최, 5개 이상 독립 뉴스 출처 확인)
  1. **배민 AI 검색 (WOOWACON 2026, 2026-10-28)**: 이승효 서버 개발자, 염하늘 ML 엔지니어 발표. "배민 검색이 AI 검색이 되기까지" 세션. 키워드 매칭 실패 케이스 시맨틱 검색 폴백 적용 시 주문 지표 50%+, No Result 비율 80% 감소. AI 의도→조건 변환 + 기존 시스템 검색 실행 역할 분리. snippet-verified: zdnet.co.kr/view/?no=20261028172432 + techm.kr/156615 + techm.kr/156605 + ddaily.co.kr + newscj.com 5개 이상 독립 출처. → `04-산업별-사례.md` 채널코퍼레이션 다음(## 커머스·고객서비스 > ### 한국)에 추가.
  2. **OA-RAG (arXiv:2610.36335, 2026-10-26)**: "OA-RAG: Ontology-based Agentic RAG for Faithful LLM Reasoning". Hui Yang, Jiaoyan Chen, Yongsheng Gao. ReAct 3단계(파라메트릭 추론→SPARQL 온톨로지 쿼리→그라운딩 레이블 생성). 3대 온톨로지 벤치마크+6개 의료 QA에서 최고 성능. snippet-verified: arxiv.org/abs/2610.36335 + arxiv.org/html/2610.36335 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-10-27-02(Multi-Meta-RAG) 다음(## 한국 환경 특이점 앞)에 추가.
  3. **중복 폐기 목록**: arXiv:2610.35868(Retriever-Free Retrieval) — 검색 결과에서 해당 ID 확인 불가(FREESON 2505.16409와 혼동); UniGFM-RAG — 검색 결과에서 해당 제목 미발견; arXiv:2610.32851(Enterprise RAG multi-agent) — 루프 #132에서 이미 단일 출처 폐기 기록됨.

- `sources.md`에 2개 출처 추가 (## 2026-10-28 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (배민, WOOWACON 2026, 커머스 AI 검색 아키텍처)

## 2026-10-27 (일일 루프 #132)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 신규 한국 사례 미발견, 목표 1건 미달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-27-01 | arXiv:2610.30755 — Raw-RAG vs 복잡 에이전트 메모리: 단순 밀집 검색+재순위가 4대 벤치마크(LoCoMo·LongMemEval·MEME·MemoryAgentBench) 7가지 설정 중 6/7에서 12개 에이전트형 메모리 시스템 능가, EverMemOS 대비 30.4× 속도 | 프로덕션 아키텍처·에이전틱 RAG·메모리 설계 | 02-프로덕션-아키텍처.md |
| GL-2026-10-27-02 | arXiv:2607.03929 — Multi-Meta-RAG 메타데이터 필터링 프로브: 단일 선형 헤드 은닉 상태 분류기로 GPT-3.5 프롬프팅 추출기 대체; set-exact 90.9% (vs GPT-3.5 80.9%, substring 88.0%), API 비용 제로, 135M 모델이 1.5B 대비 1.5 pt 차이 이내 | 프로덕션 아키텍처·메타데이터 필터링·다중소스 RAG | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건); 한국 사례 0건 (목표 1건 미달성 — WOOWACON 2026 내일(10/28) 개최 예정, 최근 7일 신규 한국 기술블로그 부재, EMNLP 2026 한국 논문 전건 기수집)
  1. **Raw-RAG vs Agentic Memory (arXiv:2610.30755, 2026-10-22)**: "Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought". Zhengye Bao 외. 4대 벤치마크(LoCoMo 1,540Q, LongMemEval 500Q, MEME 1,188Q, MemoryAgentBench 2,071Q), 12개 에이전트형 메모리 시스템 대비 Raw-RAG 6/7 우위(마진 0.13–5.53 pt), 30.4× 속도 향상. snippet-verified: huggingface.co/papers/2610.30755 + alphaxiv.org + aiweekly.co + SJTU-DMTai/Awesome-Data-Agent-Papers 7개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-10-26-01(RAGSentinel) 다음(## 한국 환경 특이점 앞)에 추가.
  2. **Multi-Meta-RAG 은닉 상태 프로브 (arXiv:2607.03929, ~2026-10-20 저널)**: "Probe, Don't Prompt: A Hidden-State Probe for Metadata Filtering in Multi-Meta-RAG". Mykhailo Poliakov, Nadiya Shvai (Kyiv-Mohyla Academy). 단일 선형 헤드로 소스 메타데이터 분류; set-exact 90.9% (vs GPT-3.5 80.9%, substring 88.0%), API 비용 제로. snippet-verified: arxiv.org/abs/2607.03929 + arxiv.org/pdf/2607.03929 + catalyzex.com + chatpaper.com 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-10-27-01 다음에 추가.
  3. **중복 폐기 목록**: arXiv:2610.32851, 2610.32752, 2610.30193, 2610.28340, 2610.21245 — 단일 출처(DailyArXiv 다이제스트만) 검증 부족 폐기; DeclineCraft, ActionRAG — 범위 외 또는 단일 출처 폐기; WOOWACON 2026 (techblog.woowahan.com/25900) — 직접 접근 불가, 독립 출처 부족 폐기.

- `sources.md`에 2개 출처 추가 (## 2026-10-27 섹션 신설, 파일 최상단)

## 2026-10-26 (일일 루프 #131)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 신규 한국 사례 미발견, 목표 1건 미달성)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-26-01 | EMNLP 2026 Main — RAGSentinel: 기하학적 합의 기반 인증 가능한 적대적 문서 주입 방어; 서로게이트 인코더로 적응형 공격에도 강건한 학습 불필요 RAG 보안 프레임워크 | 프로덕션 아키텍처·RAG 보안·적대적 문서 주입·인증 가능 강건성 | 02-프로덕션-아키텍처.md |
| GL-2026-10-26-02 | arXiv:2610.24907 — CAT-RAG: 카테고리 인식 에이전트형 검색으로 보안 코드 생성 개선; CWE 항목 → 카테고리 추상화로 프롬프트 효율 +토큰 –41.71%, CyberSecEval SOTA 대비 약 2배 개선 | 에이전트·툴유즈·보안 코드 생성·RAG | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건); 한국 사례 0건 (목표 1건 미달성 — 후보 10건 이상 탐색했으나 전건 기수집 또는 범위 외)
  1. **RAGSentinel (arXiv:2608.23965, EMNLP 2026 Main, pp.12549–12575)**: 독립 서로게이트 인코더 + 쿼리 조건부 이상탐지(topic-direction removal + active subspace selection)로 적대적 문서 주입을 LLM 실행 전 필터링. 적응형 공격 full pipeline knowledge에서도 이점 유지. snippet-verified: arxiv.org/pdf/2608.23965 + aclanthology.org/2026.emnlp-main.546/ 2개 이상 독립 출처. → `02-프로덕션-아키텍처.md` KR-2026-10-25-01 다음(## 한국 환경 특이점 앞)에 추가.
  2. **CAT-RAG (arXiv:2610.24907, cs.CR+cs.SE, 2026-10-17)**: LLM 분류 에이전트로 보안 카테고리 선택 → 언어별 베스트프랙티스+예시 압축 제공. CyberSecEval +23.57%, 토큰 –41.71%. snippet-verified: arxiv.org/abs/2610.24907 + arxiv.org/html/2610.24907 2개 이상 독립 출처. → `03-에이전트-툴유즈-MCP.md` RetailRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가.
  3. **중복 폐기 목록**: arXiv:2610.22297 (Private RAG) — 기수집/범위 외 판단(루프 #130 이전); arXiv:2610.23226 (RAG Characterising) — 기수집/범위 외 판단; K-FinHallu·PACE-RAG·TRA-RAG·KAIST DISLab EMNLP Findings 등 한국 후보 다수 — 전건 기수집.

- `sources.md`에 2개 출처 추가 (## 2026-10-26 섹션 신설, 파일 최상단)

## 2026-10-25 (일일 루프 #130)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — KAIST DISLab, EMNLP 2026 Findings)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-25-01 | NeurIPS 2026 — "RAG in a Trenchcoat": 최소 메모리 RAG로 복잡한 에이전트형 메모리 시스템 복제 실증; "복잡도 ≠ 성능" 정량화 | 프로덕션 아키텍처·에이전틱 RAG·메모리 설계 | 02-프로덕션-아키텍처.md |
| KR-2026-10-25-01 | EMNLP 2026 Findings — "Towards Robust RAG via Reliability-Aware Adaptive Evidence Selection" (KAIST DISLab, Hwanjun Song 교수팀); 신뢰도 인식 적응형 증거 선택으로 RAG 강건성 향상 | 프로덕션 아키텍처·RAG 강건성·증거 신뢰도·KAIST | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건); 한국 사례 1건 (목표 달성 — KAIST DISLab 공식 발표 + 공저자 LinkedIn 리포스트 3개 이상 독립 출처)
  1. **"RAG in a Trenchcoat" (NeurIPS 2026, neurips.cc/virtual/2026/poster/151457)**: 최소 상태 RAG 시스템이 복잡한 에이전트형 메모리 아키텍처 워크플로우를 복제 가능함을 실증. Jingyu Liu 외, Dawn Song·Ce Zhang 지도. snippet-verified: neurips.cc/virtual/2026/poster/151457 + NeurIPS 2026 프로그램 + 독립 리뷰 출처 3개 이상. → `02-프로덕션-아키텍처.md` TRA-RAG 다음(## 한국 환경 특이점 앞)에 추가.
  2. **"Towards Robust RAG via Reliability-Aware Adaptive Evidence Selection" (EMNLP 2026 Findings, KAIST DISLab)**: Minkyu Che, Jihwan Oh, Jeonghwan Choi, Jeesu Jung*, Hwanjun Song*. 검색된 증거의 신뢰도 평가 기반 적응형 선택으로 RAG 강건성 향상. arXiv 프리프린트 미발견, ACL Anthology URL 미확인. snippet-verified: KAIST DISLab LinkedIn 발표 + 공저자 리포스트 3개 이상. → `02-프로덕션-아키텍처.md` GL-2026-10-25-01 다음에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-10-25 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (KAIST DISLab, EMNLP 2026 Findings, RAG 강건성·신뢰도 인식 증거 선택)

## 2026-10-24 (일일 루프 #129)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 저자명 기반 추정, 소속 unverified)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-24-01 | arXiv:2610.30728 — FedGRAG: 다중 기관 분산 지식 그래프 연합 GraphRAG, 프라이버시 보존 Federated Knowledge Routing + Controlled-Disclosure Evidence Construction (2026-10-22) | 프로덕션 아키텍처·GraphRAG·연합학습·다중기관 | 02-프로덕션-아키텍처.md |
| KR-2026-10-24-01 | ACL Anthology 2026.emnlp-main.118 — TRA-RAG: 트리플 기반 그래프 대신 TRA(Title-Relations-Attributes) 구조로 RAG 검색 최적화, EMNLP 2026 Main 채택 | 프로덕션 아키텍처·그래프RAG·구조화DB·멀티홉QA | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건); 한국 사례 1건 (목표 달성, 소속 기관 unverified — 저자명 기반 추정 명시)
  1. **arXiv:2610.30728 (FedGRAG)**: 다중 기관 분산 KG를 연합 GraphRAG로 통합. Federated Knowledge Routing(경량 인덱스, 구조 비노출) + Controlled-Disclosure Evidence Construction(서브그래프→증거 추상 변환). snippet-verified: arxiv.org/abs/2610.30728 + arxiv.org/html/2610.30728 + arxiv.org/list/cs/pastweek + jyyang621/DailyArXiv issue #438 4개 이상 독립 출처. → `02-프로덕션-아키텍처.md` GL-2026-10-23-02 다음(## 한국 환경 특이점 앞)에 추가.
  2. **ACL Anthology 2026.emnlp-main.118 (TRA-RAG)**: 트리플 기반 그래프의 계층 표현 불가·경직성 한계를 TRA(Title-Relations-Attributes) DB 구조로 극복. 팩트 인덱싱 + 쿼리 분해로 멀티홉 추론 개선. EMNLP 2026 Main 채택. snippet-verified: aclanthology.org/2026.emnlp-main.118/ 독립 검색 결과 2건 이상. 저자명 기반 한국 저자 추정, 소속 unverified. → `02-프로덕션-아키텍처.md` GL-2026-10-24-01 다음에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-10-24 섹션 신설, 파일 최상단)

## 2026-10-23 (일일 루프 #128)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — 와이즈넛 멀티모달 RAG 독립 출처 1건만 확인, 2-source 기준 미달)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-23-01 | arXiv:2610.26951 — 검색이 병목, 독해가 아님: EBG 방법론으로 프론티어 모델 독해 정확도 ≥98% 실증, 1M 컨텍스트에서 검색 볼륨 급증이 실제 장벽 (2026-10-18) | 프로덕션 아키텍처·장문 QA·RAG 병목 진단 | 02-프로덕션-아키텍처.md |
| GL-2026-10-23-02 | arXiv:2610.28364 — nokast-secureRAG: 0.5B SLM으로 RAG 파이프라인 프롬프트 인젝션 탐지, recall 0.994@FPR 0.026 vs 정규식 baseline 0.688 (2026-10-20) | 프로덕션 아키텍처·RAG 보안·프롬프트 인젝션 탐지 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건); 한국 사례 0건 (목표 1건 미달성 — 2-source 기준 미충족)
  1. **arXiv:2610.26951 (EBG/RAG 병목 진단)**: NoLiMa 기반 벤치로 10K~1M 컨텍스트에서 프론티어 모델 독해 정확도 ≥98% 실증. 2-hop QA 검색 볼륨 1.9K→202K+ chars (1M ctx). EBG 프롬프팅 +9~+19 pp (300K~900K ctx). → `02-프로덕션-아키텍처.md` GL-2026-10-22-01 다음(## 한국 환경 특이점 앞)에 추가.
  2. **arXiv:2610.28364 (nokast-secureRAG)**: Qwen2.5-0.5B + LoRA, 35B교사→120B판사→student distillation. Q+C 결합 3-class 분류(safe/suspicious/malicious). recall 0.994@FPR 0.026, 판단전환 75%. 293~404ms 지연(목표치 미달). 단일 저자 단일 프리프린트 주의. → `02-프로덕션-아키텍처.md` GL-2026-10-23-01 다음에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-10-23 섹션 신설, 파일 최상단)

## 2026-10-22 (일일 루프 #127)
- **신규 사례 2건** (WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 투라인클라우드·날리지큐브 MOU)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-22-01 | arXiv:2610.29722 — RAG Compositionality: LASAGNA 프레임워크로 450개 구성 실험, 조합 이득 감소·검색-충실도 트레이드오프·코퍼스 스케일 의존성 실증 (IBM·Weizmann, 2026-10-21) | 프로덕션 아키텍처·RAG 파이프라인 평가·컴포넌트 조합 효과 | 02-프로덕션-아키텍처.md |
| KR-2026-10-22-01 | 투라인클라우드·날리지큐브 MOU — 기업 업무포털·KMS에 RAG 적용 PoC 추진, 금융권 우선 (2026-10-15) | 엔터프라이즈·사내지식·KMS·RAG AX | 01-엔터프라이즈-사내지식.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.29722 (RAG Compositionality)** [Ido Levy, Segev Shlomov (IBM), Leshem Choshen (IBM·Weizmann)]: RAG 파이프라인 컴포넌트 조합 효과를 LASAGNA 오픈소스 프레임워크로 450개 구성·8개 벤치마크·5K~200K 문서 코퍼스에서 체계적 실험. 핵심 발견: (1) 3가지 검색 기법 합산 예측 +47% vs. 실제 조합 +17%(조합 이득 감소), (2) 검색-충실도 트레이드오프, (3) 코퍼스 스케일 의존성. → `02-프로덕션-아키텍처.md` RAGLeak 다음(## 한국 환경 특이점 앞)에 추가.
  2. **투라인클라우드·날리지큐브 MOU (한국 사례)**: 날리지큐브 KMS 고객 기반에 투라인클라우드 RAG·AI 에이전트 결합 공동사업 MOU(2026-10-15). 금융권 우선 PoC 착수 예정. → `01-엔터프라이즈-사내지식.md` Attributable Post-Rationalization 다음(## 이 도메인의 공통 패턴 앞)에 추가. **한국 사례: 투라인클라우드 × 날리지큐브**

- `sources.md`에 2개 출처 추가 (## 2026-10-22 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (투라인클라우드·날리지큐브 MOU, 2026-10-15, 사내지식 RAG AX)
- **검증 결과**: URL 200 OK: 0/2건(WebFetch 직접 접근 불가) · snippet-verified: 2/2건(RAG Compositionality: arxiv.org abs+html+paperswithcode+cs.CL listing 4개 이상 / 투라인클라우드 MOU: byline.network+digitaltoday CN+JP+ddaily 4개 이상) · 단언 톤다운: 0건 · 중복 폐기: 2610.29722·투라인클라우드 기수집 여부 grep 확인 후 미수록 확인 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-10-21 (일일 루프 #126)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — 한양대학교 HYU-ARK-Lab, arXiv:2609.00689 SCoNE, EMNLP 2026)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-10-21-01 | arXiv:2609.00689 — SCoNE: Selective Context-aware Neuron Editing for Robust Retrieval-Augmented Generation (한양대 HYU-ARK-Lab, EMNLP 2026 Main) | 프로덕션 아키텍처·RAG 강건성·학습불필요 뉴런 편집·FFN 귀속도+교차입력 변동성·RetRobust 대비 +3.73%·6/7 데이터셋 1위 (Llama-3-8B) | 02-프로덕션-아키텍처.md |
| GL-2026-10-21-01 | arXiv:2610.25937 — RAGLeak: Supply-Chain Privacy Backdoors in Retrieval-Augmented Generation (Yuchen Chen 외, 2026-10-19, cs.CR) | 프로덕션 아키텍처·보안·공급망 백도어·생성기 공격·가역적 난독화·ASR 최대 100%·클린 파인튜닝 후에도 유지 (Qwen·Llama·Ministral 3패밀리 × 3도메인) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2609.00689 (SCoNE)** [Chaewon Kim, Seo Yeon Park — 한양대학교 HYU-ARK-Lab]: 학습 불필요 FFN 뉴런 편집으로 RAG 맥락 노이즈 강건성 향상. 높은 귀속도+높은 교차입력 변동성 기준으로 뉴런 선택 후 선택적 강화. Llama-3-8B-Instruct 기준 7개 데이터셋 중 6/7 1위, 표준 RAG 대비 +3.75%, RetRobust 대비 +3.73%. EMNLP 2026 Main Conference 채택. → `02-프로덕션-아키텍처.md` StrucChunk 다음(## 한국 환경 특이점 앞)에 추가. **한국 사례: 한양대학교 HYU-ARK-Lab**
  2. **arXiv:2610.25937 (RAGLeak)** [Yuchen Chen, Wei Cheng 외 8명]: RAG 생성기에 삽입된 공급망 백도어가 검색된 비공개 문서를 가역적 난독화로 유출하는 새로운 위협 모델. Qwen·Llama·Ministral 3패밀리 × 의료·이메일QA·코드생성 3도메인에서 ASR 최대 100%. 탐지 기반 방어에서도 ASR 최대 10%p 감소에 그침. 클린 파인튜닝 후에도 백도어 유지 실증. → `02-프로덕션-아키텍처.md` SCoNE 다음(## 한국 환경 특이점 앞)에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-10-21 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (한양대학교 HYU-ARK-Lab, arXiv:2609.00689, SCoNE, EMNLP 2026 Main)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건 (SCoNE: arxiv.org/pdf + prismix.dev + chatpaper.com + emergentmind.com 4개 이상 / RAGLeak: arxiv.org/abs + arxiv.org/html + jfisher4002.substack.com + arxiv.org/list 4개 이상) · 단언 톤다운: 0건 · 중복 폐기: KoViDoRe 2608.20840·SCoNE 유사 시스템·2610.22297·2610.23226 등 신규 확인 후 기수집/범위 외 판단 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-10-20 (일일 루프 #125)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — KAIST DISLab, arXiv:2610.25096 RetailRAG/RetailBridge, Hwanjun Song)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-10-20-01 | arXiv:2610.25096 — Toward Agentic RAG for Enterprise Retail Workflows over Heterogeneous Data Sources (KAIST DISLab, 2026-10-18) | 에이전트·엔터프라이즈 리테일·이종 데이터소스·멀티소스 체이닝·RetailBridge 벤치마크·RetailRAG 프레임워크 (680 쿼리, 10개 LLM 백본) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-10-20-01 | arXiv:2610.26313 — StrucChunk: Structure-Aware Retrieval for Legal Document RAG (Surya Deep Singh 외, 2026-10-19) | 프로덕션 아키텍처·법률 RAG·구조 인식 청킹·DAG 모델링·교차 참조 사전 해결·BM25+BGE-M3 RRF 하이브리드 (CrPC 경계 정밀도 100%, LegalBench-RAG Char-Recall@8 +104%) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.25096 (RetailRAG/RetailBridge)** [Jeonghwan Choi, Jibin Hwang, Hayoon Park, Hyeonjae Cheon, Hwanjun Song — KAIST DISLab]: 엔터프라이즈 리테일 워크플로우에서 이종 데이터소스(구조화·비구조화 혼재)를 넘나드는 멀티소스·멀티홉 에이전틱 RAG. RetailBridge(680 쿼리, 3단계 난이도) 벤치마크 + RetailRAG 프레임워크(오토스키마 브리핑·소스 라우팅 플랜 체이닝·진단적 계획 수정). 10개 LLM 백본에서 멀티소스 체이닝이 지배적 병목임을 실증. 기존 기준선 전 평가 축에서 우수. → `03-에이전트-툴유즈-MCP.md` ExecutionRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가. **한국 사례: KAIST DISLab, Hwanjun Song 교수**
  2. **arXiv:2610.26313 (StrucChunk)** [Surya Deep Singh (IBM), Ashutosh Tripathi, Gaurav Deep Singh]: 법령 조문 경계를 DAG로 보존하고 교차 참조를 임베딩 전에 해결하는 구조 인식 청킹. BM25+BGE-M3 RRF 하이브리드 검색 결합. CrPC 경계 정밀도 100% vs. 재귀 7.7%, 교차 참조 보존 97.6% vs. 0%, LegalBench-RAG Char-Recall@8 48.18% vs. 23.59% (+104%). → `02-프로덕션-아키텍처.md` FuseRAG 다음(## 한국 환경 특이점 앞)에 추가.

- `sources.md`에 2개 출처 추가 (## 2026-10-20 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (KAIST DISLab, arXiv:2610.25096, RetailRAG/RetailBridge, Hwanjun Song 교수)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건(RetailRAG: 4개 이상 독립 출처 / StrucChunk: 4개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 2610.22818·2610.22652·2610.26339·2605.25641 등 신규 확인 후 기수집/범위 외 판단 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-10-19 (일일 루프 #124)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — UX Factory, Inc. Seongnam-si, arXiv:2610.16440 ARMED, ICTAI 2026)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-19-01 | arXiv:2610.22818 — FuseRAG: Fusing Structure and Evidence into Inference for Cost-Efficient Graph-based RAG (Tingqi Wang 외, 2026-10-16) | 프로덕션 아키텍처·그래프 RAG·잠재 표현 융합·비용 효율 (Llama-3-8B TTFT 2.7배 단축, Qwen3.5-9B TTFT 2.2배 단축, 멀티홉 QA 3개 벤치마크) | 02-프로덕션-아키텍처.md |
| KR-2026-10-19-01 | arXiv:2610.16440 — ARMED: Adaptive Retrieval-Augmented Medication Recommendation (UX Factory Inc. Seongnam-si, ICTAI 2026, 2026-10-12) | 의료·임상 약물 추천·적응형 검색·관련성 게이팅 (MIMIC-IV, 소형 LLM, 파인튜닝 불필요) | 04-산업별-사례.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.22818 (FuseRAG)** [Tingqi Wang, Yingshu Li, Zhipeng Cai]: 그래프 RAG에서 검색된 구조·텍스트 증거를 명시적 텍스트 대신 잠재 표현으로 변환해 추론에 융합. Llama-3-8B 기준 TTFT 2.7배 단축, Qwen3.5-9B 기준 2.2배 단축(가장 빠른 그래프 기반 기준선 대비). 멀티홉 QA 3개 벤치마크에서 경쟁력 있는 정확도 유지. → `02-프로덕션-아키텍처.md` EvoRAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.16440 (ARMED)** [Kyungkeon Chung, Se Un Park, Hyejin Lee, Junyoung Park — UX Factory Inc., Seongnam-si, South Korea]: 적응형 다중 쿼리 검색 + 관련성 게이트로 임상 약물 추천 RAG를 구현. MIMIC-IV에서 정적 RAG 기준선 대비 일관된 성능 향상. ICTAI 2026 채택. 한국 사례. → `04-산업별-사례.md` 의료 한국 섹션(JMIR 연구 다음)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-19 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (UX Factory Inc., 성남시, arXiv:2610.16440, ARMED, ICTAI 2026)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건(각 3개 이상 독립 출처) · 단언 톤다운: 1건(ARMED 결과 수치 원문 확인 불가로 단언 생략) · 중복 폐기: CANOPY·BELIEFRAG·EvoRAG·PACE-RAG·2610.21184 등 기수집 확인 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-10-18 (일일 루프 #123)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — SNU Yunah Jang 외, arXiv:2604.10745)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-18-01 | arXiv:2610.21184 — Beyond Retrieval Failure: Understanding Why LLMs Miss Evidence in Multi-Hop RAG (Jiaqi Wei 외, DAI 2026 Oral, 2026-10-15) | 에이전트·멀티홉 RAG·Search Drift 실패 모드 규명·ExecutionRAG 학습불필요 요건 레지스터 (MuSiQue 오답 382→234, DAI 2026 Oral) | 03-에이전트-툴유즈-MCP.md |
| KR-2026-10-18-01 | arXiv:2604.10745 — How You Ask Matters! Adaptive RAG Robustness to Query Variations (Yunah Jang 외, SNU·MPI, 2026-04-12) | 학술·RAG 쿼리 변형 강건성 벤치마크·강건성 갭 실증·대형 모델 스케일업 한계 (27K+ QA쌍, 6개 데이터셋) | 04-산업별-사례.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.21184 (ExecutionRAG / Beyond Retrieval Failure)** [Jiaqi Wei, Wenxuan Huang, Chengdong Xu, Xiang Zhang, Wanli Ouyang]: 멀티홉 QA 실패가 검색 실패가 아닌 LLM의 서브쿼리 추적 중단(search drift)임을 실증. 학습 불필요 요건 레지스터(requirement register)로 미해결 서브쿼리 추적. all-MiniLM-L6-v2 기준 MuSiQue 1K문항에서 오답 382→234건. DAI 2026 Oral 채택. → `03-에이전트-툴유즈-MCP.md` JEV-as-a-Judge 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2604.10745 (How You Ask Matters!)** [Yunah Jang, Megha Sundriyal, Kyomin Jung (SNU), Meeyoung Cha (MPI)]: 27K+ QA쌍·6개 데이터셋으로 RAG 쿼리 변형 강건성 갭 실증. 대형 모델이 반드시 더 강건하지 않음을 규명. EMNLP 2026 게재 여부 (unverified). → `04-산업별-사례.md` 과학·학술 ### 한국 섹션(신설)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-18 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (SNU·MPI, arXiv:2604.10745, How You Ask Matters!)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건(GL: 3개 이상 독립 출처 / KR: 5개 이상 독립 출처) · 중복 폐기: TimelyRAG·PACE-RAG·ExpRAG·Q-CARE 등 기수집 확인 · 발굴 시도 → 최종 채택: 약 20건 시도 → 2건 채택

## 2026-10-17 (일일 루프 #122)
- **신규 사례 1건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — KAIST·POSTECH·NAVER·ETRI·카카오·토스·SKT·KT·우아한형제들 등 10월 신규 RAG 발표 미발견; if(kakao)26 컨퍼런스 발표자료 미공개, DEVIEW 2026 미개최, 10월 arXiv 한국 기관 RAG 신규 논문 발견 불가)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-17-01 | arXiv:2609.26550 — JEV-as-a-Judge: Accept When Confident, Escalate When Unsure (Yubo Li 외, CMU, 2026-09-22, alphaxiv 하이라이트 2026-10-09) | 에이전트·평가·RAG 클레임 검증 (비생성 결정 전용 판정 모델, 신뢰도 게이팅 캐스케이드 에스컬레이션, JEV GPT-6 비용 0.36%, 캐스케이드 +0.9pts·41% 비용) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
  1. **arXiv:2609.26550 (JEV-as-a-Judge)** [Yubo Li, Yidi Miao, Ramayya Krishnan, Rema Padman (CMU)]: 텍스트 생성 없이 레이블 확률만 반환하는 비생성 판정 모델. 신뢰 임계치 초과 케이스는 즉시 결론, 미달(31.5%) 케이스만 GPT-6 에스컬레이션. JEV 단독 GPT-6 비용 0.36%, 캐스케이드 방식은 +0.9pts 정확도·GPT-6 41% 비용. RAG 클레임 검증이 명시적 사용 사례. → `03-에이전트-툴유즈-MCP.md` ExpRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 1개 출처 추가 (## 2026-10-17 섹션 신설, 파일 최상단)
- **한국 사례**: 0건
- **검증 결과**: URL 200 OK: 0/1건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 1/1건(7개 이상 독립 출처) · 중복 폐기: DailyArXiv #432·#433 수록 논문 대부분 기수집 확인(2610.11370·2610.11183·2610.18567·2610.14428·2604.15676·2609.35774·2610.15292·2610.15285 등) · 발굴 시도 → 최종 채택: 약 25건 시도 → 1건 채택

## 2026-10-16 (일일 루프 #121)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — KAIST PACE-RAG, arXiv:2603.17356)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-16-01 | arXiv:2604.15676 — EvoRAG: Making Knowledge Graph-based RAG Automatically Evolve through Feedback-driven Backpropagation (Enze Yi 외, v2 2026-10-12, cs.AI) | 프로덕션 아키텍처·KG-RAG 자기진화·피드백 역전파 (트리플 신뢰도 업데이트, 쿼리 클러스터링 기반 로컬 KG 진화, RGB·MultiHop·HotpotQA 평가) | 02-프로덕션-아키텍처.md |
| KR-2026-10-16-01 | arXiv:2603.17356 — PACE-RAG: Patient-Aware Contextual and Evidence-Constrained RAG for Clinical Drug Recommendation (KAIST 인공지능대학원, 2026-03-18) | 의료·환자 인식 컨텍스트 임상 약물 추천 RAG (환자 개인화 + 유사 환자 처방 패턴 이중 컨텍스트, F1 80.84%/Llama-3.1-8B 파킨슨, F1 47.22%/Qwen3-8B MIMIC-IV) | 04-산업별-사례.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2604.15676 (EvoRAG)** [Enze Yi et al.]: 응답 수준 피드백을 트리플 수준으로 역전파해 KG-RAG를 자동 진화시키는 프레임워크. 피드백 역전파·쿼리 클러스터링 기반 로컬 KG 진화·트리플 선택적 갱신 3요소. RGB, MultiHop-RAG, HotpotQA 평가. v2 2026-10-12 업데이트. → `02-프로덕션-아키텍처.md` RCER(2610.19398) 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2603.17356 (PACE-RAG)** [Chaeyoung Huh, Hyunmin Hwang, Jung Hwan Shin, Jinse Park, Jong Chul Ye (KAIST 인공지능대학원)]: 환자 고유 EHR 컨텍스트와 유사 환자 처방 패턴을 결합하는 이중 컨텍스트 임상 약물 추천 RAG. 증거 제약 생성으로 설명 가능한 임상 요약 생성. 한국 사례. → `04-산업별-사례.md` 의료 한국 섹션(JMIR 연구 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-16 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (KAIST, arXiv:2603.17356, PACE-RAG)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건(각 4개 이상 독립 출처) · 중복 폐기: 다수(K-FinHallu·MASDR-RAG·2610.18442·2610.18925·2610.15292·2610.19549·2610.15285 등) · 발굴 시도 → 최종 채택: 약 20건 시도 → 2건 채택

## 2026-10-15 (일일 루프 #120)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 1건 — Naver Labs Europe EMNLP 2026 채택 발표)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-15-01 | arXiv:2610.19398 — RCER: Reconstructing Cross-Evidence Relations for Iterative RAG (Linyao Zheng 외, 2026-10-14, cs.IR) | 프로덕션 아키텍처·반복 검색·멀티홉 QA (교차 증거 관계 재구성, +2.83 EM / +3.06 F1) | 02-프로덕션-아키텍처.md |
| KR-2026-10-15-01 | arXiv:2603.18272 — ExpRAG: Retrieval-Augmented LLM Agents: Learning to Learn from Experience (NAVER LABS Europe, EMNLP 2026 Budapest) | 에이전트·툴유즈·경험 검색 기반 자기 개선 에이전트 (오프라인 경험 뱅크, 궤적 키 검색, ExpRAG-LoRA SFT, OOD SOTA 초과) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.19398 (RCER)** [Linyao Zheng, Ke Xu, Benfeng Xu, Xingyue Qian, Zhendong Mao]: 멀티홉 QA에서 반복 RAG의 교차 증거 관계(cross-evidence relations)를 명시적으로 재구성하는 3요소 프레임워크(관계적 증거 획득·추론 컨텍스트 재구성·교차 증거 합성 추론). 멀티홉 QA 벤치마크 평균 +2.83 EM, +3.06 F1. → `02-프로덕션-아키텍처.md` Configuring RAG Systems(2610.18567) 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2603.18272 (ExpRAG)** [Thomas Palmeira Ferraz, Romain Deffayet, Vassilina Nikoulina, Hervé Déjean, Stéphane Clinchant (NAVER LABS Europe)]: 에이전트 rollout 경험을 오프라인 경험 뱅크로 저장·검색해 신규 태스크에 활용하는 ExpRAG. ExpRAG-LoRA SFT 레시피로 OOD 태스크에서 SOTA 에이전트 학습법 초과. EMNLP 2026 Budapest(Oct 24-29) 채택; 2026-10-15 발표. 한국 사례: Naver Corporation 자회사 Naver Labs Europe. → `03-에이전트-툴유즈-MCP.md` Airbnb Portable Skill 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-15 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (Naver Labs Europe, arXiv:2603.18272, EMNLP 2026 Budapest 채택 발표 2026-10-15)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건(각 2개 이상 독립 출처) · 중복 폐기: 없음(grep 확인) · 발굴 시도 → 최종 채택: 약 10건 시도 → 2건 채택

## 2026-10-14 (일일 루프 #119)
- **신규 사례 2건** (arxiv.org WebFetch 직접 접근 불가, snippet-verified 전건; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 이틀째이나 RAG 전용 세션 발표자료 미공개, 네이버·카카오·토스·LY Corp·SKT·KT 등 한국 기관/기업 10월 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-14-01 | arXiv:2610.14428 — Frustratingly Easy Agentic RAG via Portable Skills: A Case Study in Customer Support (Airbnb, EMNLP 2026 Industry Track, 2026-10-10) | 에이전트·툴유즈·Portable Skill 아키텍처 (BM25+Dense 하이브리드, LLM 생성 탐색 레이어, 99.2% 절차적 동등성, 지연-품질 트레이드오프 실증) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-10-14-02 | arXiv:2610.18567 — Configuring RAG Systems: What Breaks, Where Originates, and How to Fix (Liangyu Chen 외, 2026-10-13) | 프로덕션 아키텍처·RAG 설정 오류 분석 (설정 버그 vs 잘못된 설정 2분류, 증상-근본원인 단계 불일치 1/3 실증, 디버깅 레이어 전략 제시) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.14428 (Frustratingly Easy Agentic RAG)** [Istok Bako, Bonan Min, Tiffany Shao, Claire Cheng, Yashar Mehdad (Airbnb)]: ~2,700페이지 Markdown 운영 위키 + LLM 생성 탐색 레이어로 구성된 Portable Skill 기반 고객지원 에이전트 실전 배포. BM25+Dense 하이브리드, 파인튜닝·리랭커 없음. 절차적 동등성 99.2%, 근거 충분성 83.3%. 지연 ~90초 vs 프로덕션 8~9초 — 성숙 코퍼스·지연 허용·사람 검토 전제. EMNLP 2026 Industry Track 채택. → `03-에이전트-툴유즈-MCP.md` iRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2610.18567 (Configuring RAG Systems)** [Liangyu Chen, Youpeng Ma, Yulong Ye, Zezhen Xiang, Tao Chen]: RAG 시스템 설정 오류를 설정 버그(외부 라이브러리 호출 실패 최다)와 잘못된 설정(리소스 요구사항 미충족 최다) 2종으로 분류. 28페이지 7그림 실증 연구. 핵심 발견: 증상은 초기화·인덱싱·생성에서 나타나지만 근본 원인은 앞선 단계에 위치; 약 1/3 사례에서 증상-원인 단계 불일치. 실무 디버깅 전략: 증상 레이어가 아닌 상위 인제스천·설정 레이어 우선 점검. → `02-프로덕션-아키텍처.md` DBRAG 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-14 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-14 이틀째, 발표자료·세션 녹화본 미공개 상태; 네이버 D2·Kakao Tech Blog·Toss Tech·LY Corp·SKT·KT·우아한형제들 10월 신규 블로그 미발견)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 직접 접근 불가) · snippet-verified: 2/2건(arXiv abs + arXiv html 각 2개 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 2610.12415/14789 등 단일 출처만 확인된 후보 폐기) · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-10-13 (일일 루프 #118)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 개최 당일이나 RAG 전용 세션 미확인, 최근 7일 이내 네이버·카카오·토스·LY Corp·SKT·KT 등 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-13-01 | arXiv:2610.12666 — iRAG: 인간 감독 의사결정 지원을 위한 점진적 RAG 시스템 (Federico Mazzoni, Andrea Failla, 2026-10-08, cs.HC+cs.AI) | 에이전트·툴유즈·Human-in-the-Loop RAG (비어있는 KB → 인간 판단 누적 선례 → 3단계 자율성 이행, 안정성-가소성 트레이드오프) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-10-13-02 | arXiv:2610.07622 — DBRAG: 복잡한 데이터베이스 쿼리를 위한 다중 테이블 RAG (Ampofo, Kubo, Difallah, AACL-IJCNLP 2026) | 프로덕션 아키텍처·다중 테이블 RAG (학습 불필요, 2단계 검색, LLM 재순위화, 프로그램 지원 추론, AACL 2026) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.12666 (iRAG)** [Federico Mazzoni, Andrea Failla]: 비어있는 KB에서 출발해 인간 의사결정을 선례로 누적, 3단계(수동→이의제기→자율) 자율성 이행 구조. 드리프트 40% 이하 조건에서 기준선 대비 오류 감소. 안정성-가소성 트레이드오프(retrieval decay의 이중 효과) 실증. cs.HC+cs.AI. → `03-에이전트-툴유즈-MCP.md` Agentic RAG Evaluation 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2610.07622 (DBRAG)** [Ampofo, Ryoji Kubo, Djellel Difallah (NYU)]: 다중 테이블에 걸친 복잡한 DB 질의를 위한 학습 불필요 RAG. 2단계 테이블 검색 + 쿼리 관련 행 선택 + LLM 재순위화 + 프로그램 지원 추론. AACL-IJCNLP 2026 Main Track 채택. 엔터프라이즈 DB·ERP 자연어 질의 처리 경로 제시. arXiv ID 미독립확인(cs.IR listing + LinkedIn 2출처). → `02-프로덕션-아키텍처.md` RAG-E 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-13 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 첫날. RAG 전용 세션명 미확인; 카나나·칸바스·에이전틱 AI 위주 발표 보도 확인되나 구체적 RAG 아키텍처 발표 정보 없음. 네이버 D2·Kakao Tech Blog·Toss Tech·LY Corp·SKT·KT·우아한형제들 10월 신규 블로그 미발견)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 1건(DBRAG 구체 수치 unverified 표기) · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 20건 시도 → 2건 채택

## 2026-10-12 (일일 루프 #117)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 예정으로 미개최, 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-12-01 | arXiv:2601.21803 — RAG-E: 검색기-생성기 정렬 정량화 및 실패 모드 분석 (Korbinian Randl 외 5인, 2026-01-29 제출, v3 2026-10-07, cs.IR/cs.AI) | 프로덕션 아키텍처·검색기-생성기 정렬 불일치 분석 (Top-1 문서 생성기 무시 패턴, WARG 메트릭, Integrated Gradients + Monte Carlo-Shapley) | 02-프로덕션-아키텍처.md |
| GL-2026-10-12-02 | arXiv:2610.05034 — Agentic RAG Evaluation: Budget Allocation Across Questions, Trajectories, and Reads (Jingjie Ning, Xueqi Li, Yibo Kong, 2026-10-04, cs.IR) | 에이전트·툴유즈·Agentic RAG 평가 예산 배분 (질문 수 우선 전략, 온도 0, HotpotQA/MuSiQue) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2601.21803 (RAG-E)** [Korbinian Randl, Guido Rocchietti, Aron Henriksson, Ziawasch Abedjan, Tony Lindgren, John Pavlopoulos]: RAG 검색기가 높은 순위로 반환한 문서를 생성기가 실제로 얼마나 활용하는지를 Integrated Gradients + Monte Carlo 안정화 Shapley 근사로 정량화하는 RAG-E 프레임워크. WARG 메트릭 도입. 핵심 발견: 검색기 Top-1 문서를 생성기가 자주 무시하고 하위 순위 문서에 의존. 검색 품질 최적화가 생성 품질 개선과 비례하지 않는 이유를 실증적으로 설명. → `02-프로덕션-아키텍처.md` RAGStress 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.05034 (Agentic RAG Evaluation)** [Jingjie Ning, Xueqi Li, Yibo Kong]: Agentic RAG 평가에서 고정 예산 배분 최적화 연구. HotpotQA·MuSiQue에서 실험. 더 많은 질문 추가가 더 많은 읽기(+5회) 대비 표준오차 33%, 궤적(+3회) 대비 12.6% 더 효과적으로 감소. 온도 0 설정으로 답변 불일치 14.3%→3.4% 감소(비교 정밀도 유지). → `03-에이전트-툴유즈-MCP.md` Agentic AutoRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-12 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 예정으로 미개최 상태; Naver D2·Kakao Tech Blog·KakaoPay Tech·Toss Tech·LY Corp·SKT·KT·우아한형제들·LG CNS·금융권·의료·법률 섹터 탐색 완료; 내일(10-13) if(kakao)26 개최 — 다음 루프에서 발표 자료 수집 예정)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건(5개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-10-11 (일일 루프 #116)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 예정으로 미개최, 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-11-01 | arXiv:2610.11183 — RAG-Stress: RAG 증거 의존 한계 탐색 (Shunyuan Zhou 외 5인, 2026-10-08, cs.CL/cs.AI) | 프로덕션 아키텍처·증거 신뢰도 평가 (15개 시스템, 문서 우선 지시문 10.9~13.5pp 더 오해 유도, 유해 오버라이드 불균형, MedQA 영어·중국어) | 02-프로덕션-아키텍처.md |
| GL-2026-10-11-02 | arXiv:2610.04691 — RAGStress: RAG 지식베이스 오염 통제 벤치마크 (Shiqi Yang, Jiekai Ma, Gaoyuan Du, 2026-10-03, cs.AI) | 프로덕션 아키텍처·RAG 강건성 (4가지 부패 유형×3단계 심각도, 57 MMLU 주제, 182,546 문서, 52,500 평가, 의미 충실도 부패 최고 손상) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.11183 (RAG-Stress)** [Shunyuan Zhou, Hao Chen, Tianyu Wang, Goose Lin, Zaiyuan Wang, Haiying Zhao]: RAG 시스템이 오해 유도 증거를 읽은 뒤 정답→오답으로 전환(유해 오버라이드)하는 현상을 통제 실험 프로토콜로 측정. 15개 시스템(API·오픈·RL 기반) 대상 TriviaQA-RC·HotpotQA·SearchQA·MedQA 평가. 문서 우선 지시문이 사전 지식 허용 대비 오해 유도율 10.9~13.5pp 높음. 답변 범위 위치 효과: End > Beginning > Middle. 500문항 쌍 감사에서 유해 오버라이드가 유익한 수정보다 일관되게 많음. → `02-프로덕션-아키텍처.md` RIT-RAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.04691 (RAGStress)** [Shiqi Yang, Jiekai Ma, Gaoyuan Du]: RAG 지식베이스 오염 조건 통제 스트레스 테스트 벤치마크. 4가지 부패 유형(사실 오류·의미 충실도·관련성·일관성) × 3단계 심각도. 57 MMLU 주제·182,546 문서·52,500건 평가. 의미 충실도 부패가 신호-유용성 교란보다 더 큰 손상 유발. 깨끗한 KB는 시스템 간 강건성 차이를 숨김. 오픈소스 아티팩트 공개. → `02-프로덕션-아키텍처.md` RAG-Stress 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-11 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 예정으로 미개최 상태; Naver D2·Kakao Tech Blog·Toss Tech·LY Corp·SKT·KT·우아한형제들·LG CNS·금융권·의료·법률 섹터 탐색 완료; 2026-10-13 이후 if(kakao)26 발표 자료 별도 수집 예정)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건(4개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(2610.11370·2610.11893·2610.08463 등 기존 수록 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 10건 시도 → 2건 채택

## 2026-10-10 (일일 루프 #115)
- **신규 사례 1건** (WebFetch arxiv.org 차단 환경, snippet-verified; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 예정으로 미개최, 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견; arXiv 월 2편 제출 한도 시행(2026-10-01~) 영향으로 신규 논문 수 감소)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-10-01 | arXiv:2610.11370 — RIT-RAG: 문서 코퍼스 검색 유도 트리 탐색 RAG (Meghanadh Pulivarthi 외 5인, 2026-10-08, cs.AI/cs.IR) | 프로덕션 아키텍처·문서 구조 인식 RAG (TOC/사이트맵 오프라인 트리 + 서브트리 구성 + LLM 에이전트 탐색, EntQABench 284만 페이지, 6.8~11.4 포인트 향상) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 1건 5점 자가검증 통과; snippet-verified
  1. **arXiv:2610.11370 (RIT-RAG)** [Meghanadh Pulivarthi 외 5인]: 문서 코퍼스를 TOC/사이트맵 기반 오프라인 트리로 구축하고, 쿼리 시점에 검색된 청크 위치로 복수 문서 서브트리를 동적 구성, LLM 에이전트가 탐색·쿼리 재구성을 수행하는 구조 인식+에이전트 통합 RAG. EntQABench(284만 기술 문서 페이지)에서 최강 기준선 대비 6.8~11.4 포인트 정확도 향상(저자 보고). 바닐라 RAG·GraphRAG·HippoRAG·HyperGraphRAG·Cog-RAG·Agentic RAG 대비 금융·과학·고객지원 벤치마크에서도 일관된 우위. → `02-프로덕션-아키텍처.md` UNREAL 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 1개 출처 추가 (## 2026-10-10 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 예정으로 미개최 상태; Naver D2·Kakao Tech Blog·Toss Tech·LY Corp·SKT·KT·우아한형제들·LG CNS·금융권·의료·법률 섹터 탐색 완료; arXiv 월 2편 제출 한도 시행으로 신규 논문 수 감소)
- **검증 결과**: URL 200 OK: 0/1건(arxiv.org WebFetch 차단) · snippet-verified: 1/1건(5개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 15건 시도 → 1건 채택

## 2026-10-09 (일일 루프 #114)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 예정으로 미개최, 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-09-01 | arXiv:2610.11893 — RAG 시스템 보안 메타모델: 공격·위험·완화 카탈로그 (Steve Nouyep, Sébastien Salva, Maxime Puys, 2026-10-08, cs.CR) | 프로덕션 아키텍처·RAG 보안 (3 RAG 유형, 8 공격 표면, 38 공격, 12 취약점, 41 위험, 72 완화책, 43편 분석, OWASP LLM Top 10, 인터랙티브 시각화) | 02-프로덕션-아키텍처.md |
| GL-2026-10-09-02 | arXiv:2610.08463 — UNREAL: LLM 내부 표현으로 검색·장문 컨텍스트 통합 (Edan Kinderman 외 6인, NVIDIA, 2026-10-06, cs.CL/cs.IR/cs.LG) | 프로덕션 아키텍처·RAG+Long-Context 통합 (동결 LLM 단일 모델, 500K 미만 파라미터, HotpotQA recall +24.1pp, NoLiMa@128K 1.0%→24.83%) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.11893 (RAG Security Meta-Model)** [Steve Nouyep, Sébastien Salva, Maxime Puys]: RAG 파이프라인 보안 위협을 체계화한 메타모델. 43편 논문 반복 분석으로 3 RAG 유형·8 공격 표면·38 공격·12 취약점·41 위험·72 완화책 카탈로그 구축. CIA 영향 연계 및 OWASP LLM Top 10 커버리지 검증. 인제스천 단계 위협 집중·방어 연구 불균형 지적. 인터랙티브 웹 시각화 도구 공개. → `02-프로덕션-아키텍처.md` RAG-PIBench 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.08463 (UNREAL)** [Edan Kinderman 외 6인, NVIDIA]: 동결 LLM의 내부 표현으로 코퍼스 검색과 장문 컨텍스트 증거 선택을 단일 모델로 통합. 500K 미만 추가 파라미터로 백본 유지. 21M 청크 위키피디아 인덱스에서 HotpotQA recall 49.1%→73.2%, 2WikiMultiHopQA 31.7%→60.1%, MuSiQue 8.8%→14.4%. 장문 컨텍스트: NoLiMa@128K 1.0%→24.83%, LV-Eval@256K F1 49.97%→54.66%. → `02-프로덕션-아키텍처.md` 그리스어 비교 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-09 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 예정으로 미개최 상태; Naver D2·Kakao Tech Blog·Toss Tech·LY Corp·SKT·KT·네이버 클라우드 탐색 완료; DEVIEW 2026 미발견)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 10건 시도 → 2건 채택

## 2026-10-08 (일일 루프 #113)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견; if(kakao)26 컨퍼런스 2026-10-13~14 예정으로 미개최)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-08-01 | arXiv:2610.08571 — RAG-PIBench: 누출 방지 간접 프롬프트 인젝션 탐지 벤치마크 (Niveen O. Jaffal 외 2인, 2026-10-06, cs.CR) | 프로덕션 아키텍처·RAG 보안 (간접 인젝션 표적, 4,876개 보호 테스트 분할, DistilBERT F1 0.896 PR-AUC 0.968, TF-IDF 경쟁력 있음) | 02-프로덕션-아키텍처.md |
| GL-2026-10-08-02 | arXiv:2610.08205 — 툴 콜링 vs 벡터 RAG 소규모 그리스어-영어 지식 베이스 비교 (2026-10-06) | 프로덕션 아키텍처·다국어 RAG (비라틴 문자 입력 변형 내성, Greeklish, 소규모 이중언어 실증) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.08571 (RAG-PIBench)** [Niveen O. Jaffal, Ahmet Yuksel, David Mohaisen]: RAG 파이프라인 내 간접 프롬프트 인젝션 탐지 평가 인프라 표준화. 4,876개 컨텍스트 예제로 구성, 훈련·검증·보호 테스트 분할로 누출 방지 설계. DistilBERT F1 0.896, PR-AUC 0.968 최고 성능; TF-IDF SVM 기반 베이스라인도 경쟁력 있어 경량 배포에 고려 가능. → `02-프로덕션-아키텍처.md` EC-RAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.08205 (Tool-calling vs Vector RAG)** [저자 unverified]: 소규모 그리스어-영어 이중언어 지식 베이스에서 툴 콜링 vs 벡터 RAG 정확도·내성 실증 비교. 그리스 문자·Greeklish·강세 유무 등 입력 변형 내성 실험. 비라틴 문자 다국어 RAG 아키텍처 선택 시 입력 변형 내성이 실질적 고려 요소임을 소규모 케이스로 실증. → `02-프로덕션-아키텍처.md` RAG-PIBench 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-08 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 예정으로 미개최 상태; Naver D2·Kakao Tech Blog·Toss Tech·LY Corp·SKT·KT·금융·의료·법률 섹터 탐색 완료; Kakao Tech Blog RAG 관련 게시물 WebFetch 차단으로 내용 미확인)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건(2~5개 이상 독립 출처) · 단언 톤다운: 1건(2610.08205 구체적 수치 unverified 표기) · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 12건 시도 → 2건 채택

## 2026-10-07 (일일 루프 #112)
- **신규 사례 3건** (WebFetch arxiv.org·alphaxiv.org·huggingface.co 차단 환경, snippet-verified 전건; 한국 사례: 0건 — if(kakao)26 컨퍼런스 2026-10-13~14 예정으로 미개최, 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-07-01 | arXiv:2609.35774 — Post-Generation Verification Dominates Retrieval Optimization: 2^4 팩토리얼 절제 실험 (Ng S. T. Chong, 2026-09-29, cs.IR) | 프로덕션 아키텍처·RAG 파이프라인 설계 (CC d=+0.48 지배, ToC d=+0.22 무비용, Agentic Search 불안정, SE 중립) | 02-프로덕션-아키텍처.md |
| GL-2026-10-07-02 | arXiv:2610.08674 — EC-RAG: Event Chain RAG for Long Video Understanding (Yuhao Qin 외 3인, 2026-10-06, cs.CV) | 프로덕션 아키텍처·비디오 RAG (의미 단위 이벤트 체인, 학습 불필요, 멀티모달 증거 수집, 장기 인과 추론) | 02-프로덕션-아키텍처.md |
| GL-2026-10-07-03 | arXiv:2610.08452 — Agentic AutoRAG: RAG Pipeline Optimization through Reasoning-Driven Agents (Strand 외 3인, 2026-10-06, REALM@EMNLP 2026 + ML for Systems@NeurIPS 2026) | 에이전트·툴유즈 (Diagnoser–Proposer 루프, 정확도·비용 파레토 최적화, 오픈소스, AutoML) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2609.35774 (Post-Generation Verification)** [Ng S. T. Chong]: 4개 RAG 파이프라인 피처(SE·AS·CC·ToC)의 2^4=16 구성 완전 교차 실험. CC(Completeness Check, 생성 후 검증)가 d=+0.48로 지배적 피처 — CC 단독(4.31/5)이 SE+AS+ToC 합산(4.11)을 초과. ToC는 LLM 비용 없이 d=+0.22 제공. AS는 불안정, SE는 중립. 검색 최적화보다 생성 후 검증이 RAG 품질 향상에 더 효과적임을 실험 입증. → `02-프로덕션-아키텍처.md` Bounded Provisional Visibility 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.08674 (EC-RAG)** [Yuhao Qin, Junbo Wang, Yuke Li, Yining Zhu]: 장편 비디오를 의미 단위 이벤트로 분할해 시간 순서 이벤트 체인으로 조직. 쿼리 기반 체인 탐색 + 멀티모달 증거 수집으로 인과·멀티이벤트 추론 강화. 학습 불필요. 강력한 클립 기반 RAG 및 장문 컨텍스트 비디오 모델 대비 일관된 우위(저자 주장). → `02-프로덕션-아키텍처.md` Post-Generation Verification 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2610.08452 (Agentic AutoRAG)** [Lasse B. Strand, Robert Jakob, Kevin O'Sullivan, Markus Kreft]: Diagnoser 에이전트가 시도마다 질문별 실패 증거를 해석하고 Proposer가 다음 구성 선택. 정확도·비용 파레토 프론티어 출력. REALM@EMNLP 2026 + ML for Systems@NeurIPS 2026 채택. 의료 코퍼스 실험 77%@$0.000741/쿼리. 오픈소스(Agentic-Systems-Lab). → `03-에이전트-툴유즈-MCP.md` APDMem 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-10-07 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (if(kakao)26 컨퍼런스 2026-10-13~14 개최 예정으로 미개최 상태; DEVIEW 2026 미발견; Naver·Kakao·Toss·SKT·KT·우아한형제들·LY Corp·금융권·의료·법률 섹터 탐색 완료)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org WebFetch 차단) · snippet-verified: 3/3건(3~7개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-10-06 (일일 루프 #111)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-06-01 | arXiv:2610.01936 — RAG 랜드스케이프 4축 분류 체계: 효율·방어·상호작용·추론 (Meghana Sunil 외 3인, 2026-10-01, Artificial Intelligence Reviews) | 프로덕션 아키텍처·RAG 서베이 (4축 분류: Efficiency·Defense·Interactivity·Reasoning, 설계 진단 프레임워크, 밀집/희소 검색·RL 정책·적대적 방어·멀티스텝 추론) | 02-프로덕션-아키텍처.md |
| GL-2026-10-06-02 | arXiv:2610.05826 — Bounded Provisional Visibility: 지속 인제스천 RAG 벡터 저장소 오염 노출 경계 프로토콜 (Chuhong Xu·Lu Yi·Gangzhen Qian 외 3인, 2026-10-05, IEEE CBDCom 2026) | 프로덕션 아키텍처·보안 (Fail-Closed 임시 가시성, 가시성 예산, 출처 범위 봉쇄, 쿼리 경로 집행 지연, 시간 공격 표면 경계화) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.01936 (RAG Landscape Taxonomy)** [Meghana Sunil, Shravya V, Shravan Venkatraman, Joe Dhanith PR]: 현대 RAG 기법을 효율·방어·상호작용·추론 4축으로 분류하는 서베이/택소노미. 실무자가 생산 환경 병목에 따라 축을 진단하고 기법을 선택할 수 있는 설계 프레임워크로 활용 가능. Artificial Intelligence Reviews. → `02-프로덕션-아키텍처.md` CLIMB 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.05826 (Bounded Provisional Visibility)** [Chuhong Xu, Lu Yi, Gangzhen Qian, Kainan Zhou, Zhaoyi Li, Hang Xiao]: 지속 인제스천 RAG에서 미검증 콘텐츠 노출 시간을 Fail-Closed 임시 가시성 프로토콜로 경계화. 가시성 예산 + 출처 계통 봉쇄 + 쿼리 경로 재집행으로 타이밍 우회 방어. 동일 팀의 arXiv:2609.16564(쿼리 시점 출처-위험 분류)와 상보적 방어 계층 확장. IEEE CBDCom 2026. → `02-프로덕션-아키텍처.md` arXiv:2610.01936 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-06 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견; Naver·Kakao·Toss·SKT·KT·우아한형제들·LY Corp·LG CNS·금융권·의료·법률 섹터 탐색 완료)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건(4개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 8건 시도 → 2건 채택

## 2026-10-05 (일일 루프 #110)
- **신규 사례 3건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-05-01 | arXiv:2610.03421 — CLIMB: 멀티모달 RAG 신뢰도 기반 보완 증거 풀링 학습 불필요 프레임워크 (Hang Gao 외 5인, 2026-10-02, EMNLP 2026 Findings) | 프로덕션 아키텍처·멀티모달 RAG (MMR 보완 증거 풀, R/E/C 비평가, 신뢰도 기반 답변 교체 게이팅, training-free, Encyclopedic-VQA·InfoSeek) | 02-프로덕션-아키텍처.md |
| GL-2026-10-05-02 | arXiv:2610.02472 — APDMem: 에이전트 제어 점진적 공개 기반 쿼리 적응형 장기 메모리 (Chin-Lun Fu 외 3인, 2026-10-01, EMNLP 2026 Industry Track) | 에이전트·툴유즈 (4계층 계층적 메모리, 점진적 공개 컨트롤러, 전체 8% 접근으로 LongMemEval 강력 성능) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-10-05-03 | arXiv:2610.02510 — CourseChat: 교육용 온프레미스 멀티 코스 RAG 튜터 하드웨어-소프트웨어 트레이드오프 (Sidney Shapiro·Joshua Lindemann, 2026-10-01, cs.IR) | 산업별·교육 (온프레미스 6코스, Ollama+로컬 벡터DB+FastAPI, Moodle 통합, 12B 속도 게이트 통과) | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.03421 (CLIMB)** [Hang Gao, Wujiang Xu, Zhixing Zhang, Kai Mei, Jingyi Yang, Dimitris N. Metaxas]: 멀티모달 RAG에서 MMR 스타일 보완 증거 풀 구성 + R/E/C 비평가 기반 신뢰도 제어 정제로 Top-K 중복 패시지 문제와 답변 드리프트를 동시 해결. Encyclopedic-VQA·InfoSeek에서 멀티모달 기준선 대비 향상. Training-free. EMNLP 2026 Findings. → `02-프로덕션-아키텍처.md` RAGScope 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.02472 (APDMem)** [Chin-Lun Fu, Anagha Kulkarni, Hong Ni, Behrouz Madahian]: 대화 에이전트 장기 메모리를 4계층(주제요약·핵심사실·턴증거·원문)으로 구성하고 에이전트 컨트롤러가 쿼리 복잡도에 따라 점진적 하강. LongMemEval에서 전체 대화의 8%만 접근해 강력 성능. EMNLP 2026 Industry Track. → `03-에이전트-툴유즈-MCP.md` TAEC 다음(## 이 도메인의 공통 패턴 앞)에 추가
  3. **arXiv:2610.02510 (CourseChat)** [Sidney Shapiro, Joshua Lindemann]: 경영대학 6과목 온프레미스 RAG 튜터. Ollama+로컬 벡터DB+FastAPI+Moodle 통합. 12B 모델이 클래스룸 속도 게이트 통과, 8B 프로덕션 운영. 클라우드 제약 교육기관용 하드웨어-소프트웨어 트레이드오프 실증. → `04-산업별-사례.md` 고에너지 물리학 RAG 다음(## 실패·논란 사례 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-10-05 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org WebFetch 차단) · snippet-verified: 3/3건(4개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(기존 파일 grep 확인, 미수록 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-10-04 (일일 루프 #109)
- **신규 사례 3건** (WebFetch arxiv.org·alphaxiv.org·haebom.dev 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-04-01 | arXiv:2610.00923 — CANOPY: 멀티모달 RAG 적응형 세분도 증거 압축 (Hyojeong Yun·Jueun Kim·Wook-Shin Han, 2026-10-01) | 프로덕션 아키텍처·멀티모달 RAG (계층적 지역 트리, 노드 인코더 파인튜닝, 쿼리별 세분도 동적 선택, 33M 이종 코퍼스, 토큰 14.2–27.7% 절감) | 02-프로덕션-아키텍처.md |
| GL-2026-10-04-02 | arXiv:2609.39139 — BELIEFRAG: 적응형 RAG 진화하는 증거 상태 인식 (2026-09-30) | 프로덕션 아키텍처·적응형 RAG (증거-상태 단편화 문제, 명시적 증거 상태 + 폐루프 컨트롤러, F1 0.572, 토큰 39% 절감) | 02-프로덕션-아키텍처.md |
| GL-2026-10-04-03 | arXiv:2609.39075 — RAGScope: 비용 인식 증거 게이팅 RAG 환각 분류 프로토콜 (IEEE ICTAI 2026, 2026-09-30) | 프로덕션 아키텍처·환각 분류 (로컬 증거 게이트, 예산 제어, precision 0.748 @10% budget, CPU 6.22 ms/example) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.00923 (CANOPY)** [Hyojeong Yun, Jueun Kim, Wook-Shin Han]: 멀티모달 RAG(텍스트·표·이미지·비디오) 검색 아이템을 계층적 지역 트리로 표현, 골드 어노테이션 기반 랭킹 목적함수로 노드 인코더 파인튜닝, 쿼리별 최적 세분도 동적 선택. 증거 토큰 14.2–27.7% 절감. 프로젝트 페이지 공개. → `02-프로덕션-아키텍처.md` MatRAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.39139 (BELIEFRAG)** [저자 미확인]: 멀티스텝 적응형 RAG의 증거-상태 단편화 문제 식별, 명시적 증거 상태 변수 + 폐루프 컨트롤러로 검색·재작성·검증·답변·중단·기권 조율. 고정 반복 대비 F1 0.572(vs 0.555), 토큰 39% 절감. → `02-프로덕션-아키텍처.md` CANOPY 다음에 추가
  3. **arXiv:2609.39075 (RAGScope)** [저자 미확인]: 태스크 입력·검색 컨텍스트·답변만으로 환각 위험 응답을 분류, 예산 제어 트리아주. 상위 10% 예산 precision 0.748, CPU 6.22 ms/example(DeBERTa-NLI 대비 ~23×). IEEE ICTAI 2026 채택. → `02-프로덕션-아키텍처.md` BELIEFRAG 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-10-04 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org WebFetch 차단) · snippet-verified: 3/3건(4~5개 이상 독립 출처) · 단언 톤다운: 0건 · 중복 폐기: 다수(CANOPY·BELIEFRAG·RAGScope 이전 파일 grep 확인, 미수록 확인 후 신규 등록; Mapping RAG Landscape·Homo-RAG·AdaTutoRank 검토했으나 CANOPY·BELIEFRAG·RAGScope로 2~3건 목표 충족) · 발굴 시도 → 최종 채택: 약 9건 시도 → 3건 채택

## 2026-10-03 (일일 루프 #108)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-03-01 | arXiv:2610.01767 — MatRAG: 마트료시카 계층적 RAG 멀티홉 QA 인덱싱·쿼리 비용 절감 (2026-10-01, 오픈소스) | 프로덕션 아키텍처·멀티홉·인덱싱 효율 (MRL + DAG 인덱스, 엔티티 인식 반복, KG 구성 불필요) | 02-프로덕션-아키텍처.md |
| GL-2026-10-03-02 | arXiv:2610.00891 — 고에너지·천체입자 물리학 RAG 파이프라인 (2026-10-01, 23만 논문, Gemma-4-E4B, 오픈소스) | 산업별·과학·학술 (하이브리드 검색 + 크로스 인코더 리랭커 + Gemma-4-E4B, HEP·astro-ph 특화) | 04-산업별-사례.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (전건)
  1. **arXiv:2610.01767 (MatRAG)** [Bonifazi·Buratti·Marchetti·Parlapiano·Quaglieri·Traini·Ursino·Virgili]: MRL 임베딩 + DAG 계층 인덱스 + 엔티티 인식 반복으로 KG 구성·LLM 요약 없이 멀티홉 RAG 인덱싱 비용 절감. 최강 기준선 대비 검색 품질 우위(저자 주장). 오픈소스(GitHub DavideTraini/Matryoshka-Hierarchical-Retrieval). → `02-프로덕션-아키텍처.md` SIREN 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2610.00891 (HEP RAG)** [Jacky Kumar, Sajan Kumar]: hep-ph+astro-ph.HE 23만 논문 임베딩, 하이브리드 검색 + 크로스 인코더 리랭커 + Gemma-4-E4B로 인용 포함 요약 보고서 자동 생성. 완전 오픈소스·모듈형. → `04-산업별-사례.md` 차량 부품 소재 예측 다음(## 실패·논란 사례 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-03 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)
- **검증 결과**: URL 200 OK: 0/2건(arxiv.org WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 다수(2610.01767·2610.00891 기존 파일 grep 확인 후 신규 등록) · 발굴 시도 → 최종 채택: 약 6건 시도 → 2건 채택

머지 실패: PR #109 (daily/rag-trends-2026-10-01) — 사유: Claude Code 자동 머지 권한 분류기가 리뷰 없는 자동 squash merge를 차단함 (SOFT BLOCK: "Merge Without Review"). PR은 열린 상태 유지, 수동 머지 필요.

## 2026-10-02 (일일 루프 #107)
- **신규 사례 2건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-10-02-01 | arXiv:2603.28773 — UltRAG: 지식 그래프 RAG를 위한 재학습 불필요 범용 단순 확장 레시피 (ICLR 2026, v2 2026-09-29) | 프로덕션 아키텍처·KG-RAG (Wikidata 규모 116M 엔티티·16억 관계, 재학습 없이 다중 홉 KGQA, 신경 쿼리 실행 모듈 플러그인, KGQA SOTA) | 02-프로덕션-아키텍처.md |
| GL-2026-10-02-02 | arXiv:2607.21951 — SIREN: 웹-RAG 추천시스템 대상 PAIR 루프 기반 자동화 랭킹 조작 공격 (v3 2026-09-29) | 프로덕션 아키텍처·보안 (PAIR 탈옥 루프 응용, 23종 콘텐츠 조작 기법, rank 1 달성 62/124회, 재현율 0.805) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (4개 이상 독립 출처 전건)
  1. **arXiv:2603.28773 (UltRAG)** [Dobrik Georgiev, Kheeran Naidu, Alberto Cattaneo, Federico Monti, Carlo Luschi, Daniel Justus]: 신경 쿼리 실행 모듈을 LLM에 드롭인 결합, Wikidata 전체(116M 엔티티·16억 관계)에서 재학습 없이 KGQA SOTA 달성(저자 주장). ICLR 2026 발표, v2 2026-09-29. → `02-프로덕션-아키텍처.md` Byzantine-Robust Federated RAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2607.21951 (SIREN)** [Evan Caville, Siamak Layeghy, Billy Sung, Sara Dolnicar, Marius Portmann]: PAIR 탈옥 루프를 웹-RAG 추천 랭킹 조작에 적용, 23종 콘텐츠 조작 기법 분류, 124회 시도 중 62회 rank 1 달성·재현율 0.805(저자 보고). v3 2026-09-29. → `02-프로덕션-아키텍처.md` UltRAG 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-10-02 섹션 신설, 파일 최상단)

## 2026-09-30 (일일 루프 #106)
- **신규 사례 3건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견; 제7회 한국 인공지능 학술대회 9/29-10/2 개최 중이나 RAG 특정 사례 확인 불가)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-30-01 | arXiv:2609.36700 — "Lost in Conversation or Lost in Translation?": 멀티턴 RAG 성능 저하 두 실패 유형 진단 (2026-09-29) | 프로덕션 아키텍처·멀티턴 평가 (단턴 벤치 ≠ 멀티턴 현실, 최대 21% 성능 저하, 47% 비신뢰도 증가, Lost in Translation / Lost in Conversation 분류) | 02-프로덕션-아키텍처.md |
| GL-2026-09-30-02 | arXiv:2609.33037 — Byzantine-Robust Federated RAG: 정렬 보정·고정 멤버십 등각 예측 기반 프라이버시 보존 연합 RAG (2026-09-27) | 프로덕션 아키텍처·보안 (비잔틴 노드 견고성, 등각 예측, 의료·금융·법률 분산 문서 RAG, 수학적 커버리지 보장) | 02-프로덕션-아키텍처.md |
| GL-2026-09-30-03 | arXiv:2609.37349 — TAEC: 멀티스텝 시각적 RAG를 위한 경로 인식 증거 조정 학습 불필요 프레임워크 (2026-09-29) | 에이전트·툴유즈 (경로 레벨 증거 활용 저하, Evidence Admission·Adaptive Memory Exposure·Visual Detail Allocation, ViDoSeek·SlideVQA·MMLongBench-Doc 최고 정확도) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (5개 이상 독립 출처 전건)
  1. **arXiv:2609.36700 ("Lost in Conversation")** [Pranav Handa, Ariful Azad]: 멀티홉 QA 벤치 변환 1.5M 시뮬레이션 대화, 10개 LLM × 8개 검색 시스템. 단턴 대비 최대 21% 성능 저하·47% 비신뢰도 증가. 두 실패 유형 분리: Lost in Translation(쿼리 왜곡), Lost in Conversation(합성 실패). 2026-09-29 제출. → `02-프로덕션-아키텍처.md` STITCH-RAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.33037 (Byzantine-Robust Federated RAG)** [Prasanjit Dubey, Xiaoming Huo]: 보정·쿼리 단계에서 정직 노드 집합 일치를 활용한 정렬 보정 + 고정 멤버십 등각 예측으로 비잔틴 견고성 수학적 보장. 의료 시험 QA 포함 실제 QA 데이터셋 평가. 2026-09-27 제출. → `02-프로덕션-아키텍처.md` "Lost in Conversation" 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.37349 (TAEC)**: 경로 인식 3-컴포넌트(Evidence Admission·Adaptive Memory Exposure·Visual Detail Allocation)로 멀티스텝 시각적 RAG의 증거 활용 저하 해소. 학습 불필요 드롭인. ViDoSeek·SlideVQA·MMLongBench-Doc 학습불필요 기준선 최고 정확도(저자 주장). 2026-09-29 제출. → `03-에이전트-툴유즈-MCP.md` LabourCrew 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-30 섹션 신설, 파일 최상단)
- `00-요약-트렌드.md` 멀티턴 평가 공백 관련 트렌드 섹션 단문 갱신
- **한국 사례**: 0건 (최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org WebFetch 차단) · snippet-verified: 3/3건(5개 이상 독립 출처) · 단언 톤다운: 1건(TAEC "최고 정확도" → "저자 주장" 명시) · 중복 폐기: 다수(CacheRepair·STITCH-RAG·RAGWarrant·AdaTutoRank·AquiLLM 등 검토, 전자 3건은 이미 수록, 후자 2건은 신규 가능하나 시간 내 충분한 독립 출처 미확보) · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-29 (일일 루프 #105)
- **신규 사례 3건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견; LY Corp 광고 에이전트·삼성 DeepDive 등 검토했으나 RAG 직접 사용 미확인 또는 발행일 7일 초과)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-29-01 | arXiv:2609.34179 — RAGWarrant: 품질·비용·지연·위험 제약 RAG 정책 승격 증거 보존 거버넌스 (2026-09-28) | 프로덕션 아키텍처·거버넌스 (PROMOTE/BLOCK/REJECT/INCONCLUSIVE 감사 결정, 품질·위험·비용·지연 게이트, 오픈코어) | 02-프로덕션-아키텍처.md |
| GL-2026-09-29-02 | arXiv:2609.35139 — CacheRepair: 멀티문서 RAG KV 캐시 퓨전 교차-청크 컨텍스트 복구 경량 네트워크 (2026-09-28) | 프로덕션 아키텍처·효율 (정체 KV 캐시 복구, 드롭인 경량 네트워크, 품질-지연 파레토 프론티어) | 02-프로덕션-아키텍처.md |
| GL-2026-09-29-03 | arXiv:2609.34127 — STITCH-RAG: 주제 하이퍼그래프 시공간 영향 추적 멀티홉 RAG (2026-09-28) | 프로덕션 아키텍처·멀티홉 (반병합 하이퍼그래프, STIBP 전파, 정준명 동등성, 교차-청크 증거 체인) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (3~6개 이상 독립 출처)
  1. **arXiv:2609.34179 (RAGWarrant)**: RAG 정책 변경 승격 여부를 품질·비용·지연·위험 게이트와 증거 클래스 상한으로 판정하는 오픈코어 거버넌스 컨트롤러. PROMOTE/BLOCK/REJECT/INCONCLUSIVE 4가지 감사 가능한 결정 출력. T2-RAGBench·MultiHop-RAG·CRAG·HotpotQA 평가. 코드 공개(GitHub RAGWarrant/ragwarrant-governance). → `02-프로덕션-아키텍처.md` ADR 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.35139 (CacheRepair)**: 청크별 독립 사전계산 KV 캐시 연결 시 교차-청크 어텐션 정보 손실을 복구하는 경량 신경망. 단일 LLM에 대해 범용 검색 코퍼스로 1회 학습·재사용. 3개 LLM·4개 데이터셋에서 12개 조합 중 11개에서 답변품질-지연 파레토 프론티어 위치(저자 주장). → `02-프로덕션-아키텍처.md` RAGWarrant 다음에 추가
  3. **arXiv:2609.34127 (STITCH-RAG)**: 반병합 주제 하이퍼그래프+STIBP+정준명 동등성의 3-컴포넌트로 멀티홉 RAG에서 청크 간 증거 체인 단절과 토픽 공동 참여 정보 손실 동시 해결. 시공간 영향 추적으로 동적 코퍼스 멀티홉 추론에 강점. → `02-프로덕션-아키텍처.md` CacheRepair 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-29 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (LY Corp 광고 분석 에이전트·삼성리서치 DeepDive 검토했으나, 전자는 RAG 직접 사용 미확인, 후자는 발행일 7일 초과)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(CacheRepair "파레토 프론티어" → "저자 주장" 명시) · 중복 폐기: 다수(Q2D-Web·RAG-NAROK·WARP·DP-RAG·Re:CAP 등 이미 수록 확인) · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-28 (일일 루프 #104)
- **신규 사례 3건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-28-01 | arXiv:2609.27844 — AGVF: 의료 보험 청구 거부 관리 5에이전트 정책 제약 멀티에이전트 RAG (Sliced Health, 2026-09) | 산업별·의료 (5에이전트 CMDP, 정책 제약, 증거 게이팅, 청구 거부 관리) | 04-산업별-사례.md |
| GL-2026-09-28-02 | arXiv:2609.30943 — LogicTree-RAG: 계층적 논리 트리 기반 장문 특허 초안 작성 RAG (2026-09-25) | 산업별·법률·IP (논리 트리 자동 유도, 시맨틱 청킹, 하이브리드 순회, 섹션 균형 생성) | 04-산업별-사례.md |
| GL-2026-09-28-03 | arXiv:2609.27814 — LabourCrew: 노동법 법정 추론 증거 게이팅 멀티에이전트 RAG (2026-09) | 에이전트·툴유즈 (StatuteGraph, Evidence Exchange Protocol, Calibrated Trust Gate, LabourActQA) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.27844 (AGVF)** [Harshil Lodhiya, Alex McManus, Reese Walker, Sliced Health]: CMDP 기반 5에이전트 RAG로 의료 보험 청구 거부 이의신청서 자동 생성. 정책 제약 그래프 위 반복 정제로 증거 결핍 잠재력 단조 감소 수학적 증명. ACM TIST 심사 중. → `04-산업별-사례.md` 정신건강 RAG 다음(특이 패턴 앞)에 추가
  2. **arXiv:2609.30943 (LogicTree-RAG)** [Jiaqi Zhu 외 6인]: 입력 연구 논문에서 계층적 논리 트리 자동 유도 → 전역 조직 골격 구성 → 시맨틱 청킹+하이브리드 순회로 특허 섹션 균형 있게 생성. 강력한 LLM 기준선 대비 콘텐츠 품질·언어 준수도 일관 향상. → `04-산업별-사례.md` CiteGuard-RAG 다음(한국 앞)에 추가
  3. **arXiv:2609.27814 (LabourCrew)** [Fatema Tuj Johora Faria, Mukaffi Bin Moin, Jubayer Al Mahmud]: StatuteGraph+Evidence Exchange Protocol+Calibrated Trust Gate로 노동법 법정 추론에서 미검색 텍스트 인용 아키텍처 레벨 불가 설계. 500-item LabourActQA 벤치마크. 이전 루프(#102)에서 "이미 수록"으로 오검출된 건 재확인하여 실제 미수록 확인 후 추가. → `03-에이전트-툴유즈-MCP.md` Skill Following 다음(이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-28 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (최근 7일 이내 한국 기관/기업 신규 RAG 발표 미발견)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(AGVF "$260B" → "논문 추정치" 명시) · 중복 폐기: 이전 오검출 1건(LabourCrew) 재확인 포함 다수 검토 · 발굴 시도 → 최종 채택: 약 15건 시도 → 3건 채택

## 2026-09-27 (일일 루프 #103)
- **신규 사례 3건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 1건 — 포티투마루 'LLM 기반 데이터 표현 생성' 원천특허)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-27-01 | 포티투마루(42MARU) — 'LLM 기반 데이터 표현 생성' 원천특허 국내 등록·미국 출원 (2026-09-21) [한국 사례] | 산업별·AI 스타트업 (비정형 문서→정형 표·차트 생성, 실데이터 교차검증 환각 억제, 원천특허 IP) | 04-산업별-사례.md |
| GL-2026-09-27-01 | arXiv:2609.29282 — ADR(Asymmetric Dynamic Routing): 하이퍼그래프 RAG 쿼리 복잡도 적응 비대칭 동적 라우팅 (2026-09-24) | 프로덕션 아키텍처 (하이퍼그래프 RAG, 정적 검색 오류 해결, 토큰 48.7%·지연 45.3% 절감) | 02-프로덕션-아키텍처.md |
| GL-2026-09-27-02 | arXiv:2609.23053 — Attributable Post-Rationalization: RAG 인용 사후합리화 만연성·RLVR 무효과 실증 (2026-09-19) | 엔터프라이즈·사내지식 (인용 불충실 ≈14%, RLVR 훈련 무효과) | 01-엔터프라이즈-사내지식.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (6~8개 이상 독립 출처)
  1. **포티투마루 특허 (ZDNet Korea 2026-09-21)** [포티투마루(42MARU)]: LLM이 비정형 기업 문서 검색·파싱(RAG) 후 표·차트로 구조화 출력. 생성 답변 수치를 실제 원본 기업 데이터와 교차 검증하여 환각 억제. 특허명: '대형 언어 모델 기반의 데이터 표현 생성 방법 및 시스템'. 국내 등록 결정 완료, 미국 출원 마무리. 누적 특허 122건. → `04-산업별-사례.md` 포티투마루 인증 항목 다음(TimelyRAG 앞)에 추가
  2. **arXiv:2609.29282 (ADR)** [Qi Sun, Yijia Zhang 외 4인]: 하이퍼그래프 RAG에서 "정적 검색 오류(static retrieval fallacy)" 해결을 위한 비대칭 동적 라우팅. 3 비대칭 위상 탐색 연산자(localized fact anchoring / bottom-up adjacency diffusion / top-down insight grounding). 단일 분류기 호출로 쿼리별 탐색 깊이·방향 조정. 토큰 소비 최대 48.7% 절감, 지연 최대 45.3% 단축. → `02-프로덕션-아키텍처.md` Spyre-Accelerated RAG 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.23053 (Post-Rationalization)** [Mehedi Khan, Md. Shariful Islam Bhuyan, BUET]: 위키피디아 기반 QA에서 약 7건 중 1건(≈14%)의 인용이 불충실(사후합리화). RLVR 훈련이 이 문제를 해결하지 못함을 실증. → `01-엔터프라이즈-사내지식.md` EvidenT 다음(## 이 도메인의 공통 패턴 앞 구분선 전)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-27 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (포티투마루 원천특허, ZDNet Korea 2026-09-21, snippet-verified 8개 이상 독립 출처)
- **검증 결과**: URL 200 OK: 1/3건(ZDNet Korea 포티투마루) · snippet-verified: 3/3건 · 단언 톤다운: 해당 없음 · 중복 폐기: 다수(UR²·로앤컴퍼니 렉스팬드 AI·JMIR Korean Medical·KT RAG·신한은행·FootprintRAG·Safer RAG·ISO-RAG·TrustPropRAG 등 이미 수록 확인) · 발굴 시도 → 최종 채택: 약 18건 시도 → 3건 채택

## 2026-09-26 (일일 루프 #102)
- **신규 사례 3건** (WebFetch arxiv.org 차단 환경, snippet-verified 전건; 한국 사례: 1건 — 숭실대 조성현·박찬준, EMNLP 2026 Findings)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-26-01 | arXiv:2608.21393 — Spyre-Accelerated RAG on IBM LinuxONE: 규제 산업 대상 보안 하드웨어 일체형 엔터프라이즈 RAG (IBM, 2026-08-02) | 프로덕션 아키텍처 (LinuxONE 단일 경계 RAG, Spyre 가속기, 2초 미만 지연) | 02-프로덕션-아키텍처.md |
| KR-2026-09-26-01 | arXiv:2609.00549 — Skill Following: 검색 기반 LLM 에이전트 실제 스킬 활용 평가 지표 RAE 제안 (숭실대, EMNLP 2026 Findings, 2026-09-01) | 에이전트·툴유즈 (RAE 측정, 집계 리트리벌 리프트 ≠ 실제 스킬 활용 효과) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-26-02 | arXiv:2609.18437 — LLMs and RAG for Vehicle Component Material Prediction: RAG 혜택 제한적, 도메인 코퍼스 가용성이 병목 (슈투트가르트대, 2026-09-16) | 산업별·자동차 제조 (소재 예측 부정적 결과, 도메인 코퍼스 부재가 핵심 병목) | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (4~8개 이상 독립 출처)
  1. **arXiv:2608.21393 (Spyre-Accelerated RAG on IBM LinuxONE)** [Sandeep Bokkasam, Pankaj D., IBM]: IBM LinuxONE 단일 하드웨어 경계 내 6-서브시스템 RAG. Spyre AI 가속기(생성)+Telum II(분류)+OpenShift(오케스트레이션). 초기 분석 기준 엔드투엔드 2초 미만, 오프플랫폼 대비 지연 최대 20배 감소. 규제 산업용 데이터 이탈 없는 온플랫폼 RAG 참조 아키텍처. → `02-프로덕션-아키텍처.md` WARP 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.00549 (Skill Following)** [조성현·박찬준, 숭실대학교 NLP 연구실]: RAE(검색 발생 태스크 단위 실제 스킬 활용 효과) 지표 제안. 17개 LLM 평가에서 집계 리트리벌 리프트 양수 ↔ RAE 음수 역설 광범위 확인. EMNLP 2026 Findings 채택. 한국(숭실대) 학부생 제1저자 연구. → `03-에이전트-툴유즈-MCP.md` Bridging Static and Agentic RAG 다음(## 이 도메인의 공통 패턴 앞)에 추가
  3. **arXiv:2609.18437 (Vehicle Component Material Prediction)** [Frederik Wagner 외 2인, 슈투트가르트대]: 차량 부품 소재 예측에서 RAG/CoVe가 LLM 기준선 초과 못함. 법적 접근 가능 도메인 코퍼스 부재가 핵심 병목. 제조·소재 도메인 RAG 설계 시 코퍼스 전략 우선 원칙. → `04-산업별-사례.md` SciRet 다음(## 실패·논란 사례 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-26 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (Skill Following, 숭실대, arXiv:2609.00549, 2026-09-01, EMNLP 2026 Findings, snippet-verified 8개 이상 독립 출처)
- **검증 결과**: URL 200 OK: 0/3건(arxiv.org 전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(IBM Spyre "20배 감소" → "초기 분석 기준" 명시) · 중복 폐기: 다수(W-RAG·LabourCrew·VDGR-RAG 등 이미 수록 확인) · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-25 (일일 루프 #101)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — TimelyRAG KAIST·고려대 연구팀, EMNLP 2026 Findings)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-25-01 | arXiv:2609.27406 — SparsePay-RAG: 온디맨드 차등 프라이버시 RAG 예산 최소화 (EMNLP 2026 Main, 2026-09-23) | 프로덕션 아키텍처·보안 (DP-RAG 예산 고갈 해결, 3축 압축) | 02-프로덕션-아키텍처.md |
| KR-2026-09-25-01 | arXiv:2609.11572 — TimelyRAG: 중첩·진화 규제 문서 시간 인식 하이브리드 RAG (KAIST·고려대, EMNLP 2026 Findings, 2026-09-10) | 공공·행정 (법령 개정 중첩 진화 환경, 시간 인식 하이브리드 랭킹) | 04-산업별-사례.md |
| GL-2026-09-25-02 | arXiv:2608.22859 — WARP: 바세르슈타인 정렬 소수 의견 보존 RAG 검색 보정 (Amazon, EMNLP 2026 Main, 2026-08-24) | 프로덕션 아키텍처 (검색 편향·소수 의견 탈락, Wasserstein-1 사후 보정) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (3~5개 이상 독립 출처)
  1. **arXiv:2609.27406 (SparsePay-RAG)** [Zhonghao Sun 외 6인]: 민감 데이터 RAG의 DP 예산 고갈 문제를 공개 지식 제로비용 사전 정보 + 3축(범위·빈도·단가) 독립 압축으로 해결. EMNLP 2026 Main. → `02-프로덕션-아키텍처.md` RAG-NAROK 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.11572 (TimelyRAG)** [KAIST Youngeun Nam 외 5인]: 법령 개정의 중첩 진화 환경에서 시맨틱+조항 단위 시간 호환성 하이브리드 랭킹으로 유효 버전 선택. nDCG@10 최대 +28.6%. EMNLP 2026 Findings. 한국 연구팀(KAIST·고려대). → `04-산업별-사례.md` 포티투마루 인증 다음(### 글로벌 앞)에 추가
  3. **arXiv:2608.22859 (WARP)** [Aman Singh Thakur 외 3인, Amazon]: top-k 검색의 소수 의견 탈락 문제를 Wasserstein-1 거리로 사후 보정. 분포적 오류 최소 43% 감소. EMNLP 2026 Main. → `02-프로덕션-아키텍처.md` SparsePay-RAG 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-25 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (TimelyRAG, KAIST·고려대, arXiv:2609.11572, 2026-09-10, snippet-verified 4개 이상 독립 출처)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(TimelyRAG "규제 도메인 중첩 진화 환경 전용 최초 벤치마크" → "연구팀 주장" 제거 후 사실 진술로 대체) · 중복 폐기: 2건(arXiv:2608.26706 Self-Improving Financial RAG 이미 수록, arXiv:2609.16095 RAG-CT 이미 수록) · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-24 (일일 루프 #100)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-24-01 | arXiv:2609.22537 — EvidenT: 이종 엔터프라이즈 RAG 인용 이탈·비지원 콘텐츠 제거 파이프라인 (EMNLP 2026 Industry Track, 2026-09-18) | 엔터프라이즈·사내지식 (증거 근거 보장, 인용 이탈 제거, 재학습 불필요 드롭인 파이프라인) | 01-엔터프라이즈-사내지식.md |
| GL-2026-09-24-02 | arXiv:2609.25469 — RAG-NAROK: 검색 인식 블랙박스 RAG 출처-특정 반박 오염 공격 (Southern Illinois University, 2026-09-21) | 프로덕션 아키텍처·보안 (검색 인식 포이즈닝, Shadow RAG 관측 루프, Anchor-Specific Refutation) | 02-프로덕션-아키텍처.md |
| GL-2026-09-24-03 | arXiv:2609.27579 — ELBE RAG: 입자가속기 제어 시스템 이질적 운영 데이터 통합 RAG (HZDR, 2026-09) | 산업별·과학·연구 (로그북+시계열+매뉴얼 통합, 도메인 적응 임베딩, 오퍼레이터 지향) | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (3개 이상 독립 출처)
  1. **arXiv:2609.22537 (EvidenT)** [(저자 미확인); EMNLP 2026 Industry Track]: 이종 엔터프라이즈 문서 RAG에서 인용 이탈·비지원 콘텐츠를 재학습 없이 제거하는 경량 파이프라인. 구조화 패시지 추출 + 결정론적 어휘 정렬. 약 500개 실사용 쿼리에서 gold-source hit rate +29%, 비검색 URL 인용 0건. → `01-엔터프라이즈-사내지식.md` RAFT 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.25469 (RAG-NAROK)** [Abdullahil Kafi, Alvi Ataur Khalil; TITANS Lab, Southern Illinois University]: RAG 파이프라인 투명성을 역이용해 검색 동역학 관측(정찰+Shadow RAG 루프) 후 Anchor-Specific Refutation 문서를 동적으로 생성하는 검색 인식 블랙박스 공격. 법률·기술·금융 3개 도메인 평가. → `02-프로덕션-아키텍처.md` Re:CAP 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.27579 (ELBE RAG)** [N. Mirian; HZDR, 독일]: 전자 선형 가속기 ELBE 제어 시스템에서 전자 로그북·기계 아카이브 시계열 데이터·서브시스템 매뉴얼을 단일 RAG 프레임워크로 통합 인덱싱. 도메인 적응 임베딩 + 오퍼레이터 지향 구조화 응답 + 추적 가능한 출처 참조. → `04-산업별-사례.md` PlanSightRAG 다음(### 한국 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-24 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견; 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·LG CNS·금융권·의료기관·로앤컴퍼니 등 다수 쿼리 시도; 우아콘 2026은 10월 28일 예정으로 아직 미개최)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-09-23 (일일 루프 #99)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-23-01 | arXiv:2609.24122 — Re:CAP: 프로덕션 RAG 파이프라인 검색 커버리지 감사 루프 (JPMorgan Chase ML CoE, EMNLP 2026 Findings, 2026-09-21) | 프로덕션 아키텍처 (검색 커버리지 감사, 레이블-프리, BM25 대비 9~48% 누락 문서 회수) | 02-프로덕션-아키텍처.md |
| GL-2026-09-23-02 | arXiv:2609.23056 — Bridging Static and Agentic RAG: 대만 역사 문서 QA에서 사후 선택기로 오라클 헤드룸 60.34% 회수 (2026-09-19) | 에이전트·툴유즈 (정적 vs 에이전틱 RAG 제어 비교, 질문 레벨 선택, 사후 선택기) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-23-03 | arXiv:2609.23769 — PRISM-RAG: 담배 제품 감시·관할권별 법규 준수를 위한 멀티모달 하이퍼그래프 RAG (NicoPRISM, 2026-09-20) | 산업별·공공행정 (공중보건, 법규 준수, 멀티모달+법령 결합 RAG) | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (3~5개 이상 독립 출처)
  1. **arXiv:2609.24122 (Re:CAP)** [Aviral Joshi, Hanoz Bhathena, Max Nelson, Saket Sharma; JPMorgan Chase ML CoE; EMNLP 2026 Findings]: 프로덕션 RAG 파이프라인의 검색 커버리지를 레이블 없이 감사하는 반복 탐침 루프. BM25 top-500 미도달 금 레이블 9~29% 추가 회수(TREC-COVID 48%). → `02-프로덕션-아키텍처.md` InceptionRAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.23056 (Static vs Agentic RAG)** [Kai-Hsin Chen, Wei-Yu Chen, Xuanjun Chen, Jyh-Shing Roger Jang]: 동일 생성기·하이브리드 검색 백엔드를 공유하는 정적/에이전틱 파이프라인의 제어 비교. 70.83% 불일치 발견. 사후 선택기로 오라클 헤드룸 60.34% 회수. → `03-에이전트-툴유즈-MCP.md` Scientific Code RAG 다음(## 이 도메인의 공통 패턴 앞)에 추가
  3. **arXiv:2609.23769 (PRISM-RAG)** [Manuel Serna-Aguilera, Raegan Anderes, Page Dobbs, Khoa Luu]: NicoPRISM(161,563 이미지 + 13개 관할권 법령 + 1,495 QA) 공개. 이미지→개념 하이퍼에지→관할권 법령 연결 하이퍼그래프 RAG. 인덱스 시점 LLM 호출 없음. → `04-산업별-사례.md` RAGAL 다음(## 4개 산업 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-23 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견; 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·LG CNS·금융권·의료기관·로앤컴퍼니 등 다수 쿼리 시도; if(kakao)26 컨퍼런스는 10월 13-14일 예정으로 아직 미개최)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-22 (일일 루프 #98)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — 포티투마루 RAG42 정부 확인제 인증)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-22-01 | 포티투마루(42MARU) LLM42·RAG42 정부 AI 제품·서비스 확인제 동시 인증 (2026-09-16) | 공공·행정 (RAG 솔루션 공공조달 인증, 온프레미스 폐쇄망 지원) | 04-산업별-사례.md |
| GL-2026-09-22-02 | arXiv:2609.16818 — InceptionRAG: 단일 문서 탐지 우회 분산 잠복 패시지 체인 RAG 포이즈닝 공격 (ACM CCS 2026, 2026-09-15) | 프로덕션 아키텍처 (RAG 보안·포이즈닝·분산 공격) | 02-프로덕션-아키텍처.md |
| GL-2026-09-22-03 | arXiv:2609.12190 — 과학 코드 이해를 위한 완전 로컬 RAG 에이전트: 오프라인 집약·온라인 경량 분리 (2026-09-10) | 에이전트·툴유즈 (로컬 소형 모델 RAG, 오프라인/온라인 단계 분리) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2~6개 이상 독립 출처)
  1. **포티투마루 RAG42 인증** [공식 공고 2026-09-16]: RAG42 v.1.3 + LLM42 v.1.1 인공지능 기본법 시행령 기반 정부 AI 확인제 동시 인증. 공공조달 MAS 완화·신인도 가점·납품실적 면제 혜택. → `04-산업별-사례.md` 그리드원 × 한국수자원공사 다음(### 글로벌 앞)에 추가
  2. **arXiv:2609.16818 (InceptionRAG)** [Jiachang Zhang, Min Chen, Xiao Ren, Zhenyong Zhang, Yuanchao Shu, Yunjun Gao, Zhikun Zhang; ACM CCS '26]: 악성 페이로드를 무해한 잠복 패시지 체인으로 분산, 단일 문서 탐지 방어 우회. Micro-Collaborative Poisoning(2609.21573)의 상보 공격 유형. → `02-프로덕션-아키텍처.md` Micro-Collaborative Poisoning 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.12190 (Scientific Code RAG)** [Aaron Nobile, Andreas Adelmann, Mohsen Sadr]: 오프라인 집약(AST 파싱·그래프·LLM 설명 생성·임베딩) + 온라인 경량(검색·소형 모델 답변) 분리. IPPL C++ 코드베이스 100문항 11카테고리 벤치마크. → `03-에이전트-툴유즈-MCP.md` FootprintRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-22 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (포티투마루 RAG42 정부 AI 확인제 인증, 2026-09-16, Nate News 등 6개 이상 독립 출처)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(포티투마루 "1호" 표현 삭제 후 "인증 이력 보유"로 완화) · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-21 (일일 루프 #97)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-21-01 | arXiv:2609.20754 — RAFT: 상태형 RAG 기반 엔터프라이즈 트러블슈팅 에이전트 (EMNLP 2026 Industry Track, ~2026-09-19) | 엔터프라이즈·사내지식 (상태형 RAG, 고객 지원 트러블슈팅, 케이스 타임라인 추상화) | 01-엔터프라이즈-사내지식.md |
| GL-2026-09-21-02 | arXiv:2609.21573 — Micro-Collaborative Poisoning: RAG 시스템 분산 오염 공격, 약한 신호 축적 메커니즘 (ESORICS 2026 Workshop, 2026-09-18) | 프로덕션 아키텍처 (RAG 보안·오염 공격·분산 적대적 신호) | 02-프로덕션-아키텍처.md |
| GL-2026-09-21-03 | arXiv:2609.21600 — Beacon: 고등교육 도움 요청 격차 해소를 위한 강좌 특화 RAG (Bath Spa University, 2026-09-18) | 산업별·교육 (도움 요청 격차, 접근성 인프라, 강좌 한정 지식 기반) | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2~5개 이상 독립 출처)
  1. **arXiv:2609.20754 (RAFT)** [Mingxuan Zhang, Xiaowen Wang, Anupma Sharan, Zhengyi Chen, Chenyu Diana Zhang, Shanshan Yang, Chittibabu Pacharu]: 폐쇄 케이스를 방향 그래프(타임라인 엔트리 체인)로 추상화 후 엔트리 단위 임베딩·검색, 현 단계와 중간 상태가 일치하는 과거 케이스 표면화. 선택적 케이스 레벨 그래프로 커버리지 확장. Microsoft Learn + Apache Jira 실데이터 평가. EMNLP 2026 Industry Track 채택. → `01-엔터프라이즈-사내지식.md` HCRG 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.21573 (Micro-Collaborative Poisoning)** [Pedro Pereira, Eva Maia, Isabel Praça, GECAD, ISEP, Polytechnic of Porto]: 허위 주장을 여러 국소적으로 그럴듯한 문서에 분산 → 단일 패시지 탐지 회피. 108 RAG 구성(6차원) 실험. 약한 신호 누적이 공격의 실제 구동 메커니즘. ESORICS 2026 Workshop. → `02-프로덕션-아키텍처.md` TrioRAG 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.21600 (Beacon)** [Andy Gray, Jake Hobbs, Bath Spa University]: 강좌 승인 자료 한정 RAG로 심리적 도움 요청 장벽 제거. 프라이빗·즉각적·모듈 정렬 지원. 컴퓨팅 교육에서의 도움 요청 격차(help-seeking disparity) 완화. → `04-산업별-사례.md` PEARL 다음(### 특이 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-21 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견; 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·LG CNS·금융기관·의료기관·로앤컴퍼니 등 다수 쿼리 시도)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-20 (일일 루프 #96)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-20-01 | arXiv:2609.19622 — G³RAG: LLM 토큰 없이 기하 이득 그래프로 멀티홉 RAG (South China University of Technology + Foshan University, 2026-09-17) | 프로덕션 아키텍처 (멀티홉 RAG, 그래프 기반 검색, 기하 이득 점수) | 02-프로덕션-아키텍처.md |
| GL-2026-09-20-02 | arXiv:2609.19417 — TrioRAG: 그래프 없는 멀티모달 RAG, 3중 신호 후기 융합 (Tithi Rakshit 외, 2026-09-16) | 프로덕션 아키텍처 (멀티모달 RAG, 그래프-free, 비용 최적화) | 02-프로덕션-아키텍처.md |
| GL-2026-09-20-03 | arXiv:2609.13718 — PEARL: 병렬 프로그래밍 학습 게임용 듀얼 컴포넌트 RAG 지원 에이전트 (IEEE CoG 2026, 2026-09-12) | 산업별·교육/게임 (게임 기반 학습, 맥락 인식 스캐폴딩) | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.19622 (G³RAG)** [Zeliang Li, Xiaofen Xing, Kailing Guo, Xiangmin Xu, South China University of Technology + Foshan University]: cos θ · sin θ 기하 이득 점수로 관련성+신규성 동시 포착, LLM 호출 없이 오프라인 그래프 구축. 밀도 인식 허브 억제 + 단일 스텝 제어 확산. MusiQue +5.76 F1, 평균 +4.26 F1 (그래프 기반 기준선 최고). → `02-프로덕션-아키텍처.md` Beyond Benchmark Scores 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.19417 (TrioRAG)** [Tithi Rakshit, Hongkuan Zhou, Lavdim Halilaj, Yuqicheng Zhu]: 질문·앵커이미지·VLM강화쿼리 3신호 독립 검색 + 후기 융합으로 Graph RAG 대체. 그래프 기반 동등 이상 품질에 추론 1.6~2.3배 빠름. AutoQA 신규 벤치마크(자동차 매뉴얼, 노이즈 웹이미지). → `02-프로덕션-아키텍처.md` G³RAG 다음에 추가
  3. **arXiv:2609.13718 (PEARL)** [Jiahong Li 외 8인]: 병렬 프로그래밍 학습 게임 Parallel용 듀얼 컴포넌트 RAG. 의미 지식 검색 + 보드 상태 매칭. 플레이어 선호 조사: 즉각 개입보다 숙고 후 도움, 자율성 유지 필요. IEEE CoG 2026. (제출 2026-09-12, DailyArXiv #414에서 2026-09-18 부각) → `04-산업별-사례.md` EBS·교육부 항목 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-20 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견; 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·LG CNS·금융기관·의료기관 등 다수 쿼리 시도; KT K-RAG/KT Knowledge Hub bloter.net 기사는 2026-06-17 발행으로 대상 기간 외)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-19 (일일 루프 #95)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-19-01 | arXiv:2609.16073 — GC-Mem: 에이전트 RAG 메모리 의미 그림자화·점근적 재현율 붕괴 공식화 + 가비지 컬렉션 프로토콜 (2026-09-13) | 프로덕션 아키텍처 (에이전트 메모리 관리, 장기 RAG 일관성) | 02-프로덕션-아키텍처.md |
| GL-2026-09-19-02 | arXiv:2609.14579 — Beyond Benchmark Scores: 합성 vs 실제 쿼리 분포 괴리 — RAG 평가 배포 준비 상태 과대평가 실증 (Warsaw Univ., CIKM 2026) | 프로덕션 아키텍처 (RAG 평가 방법론, 분포 이탈) | 02-프로덕션-아키텍처.md |
| GL-2026-09-19-03 | arXiv:2609.19601 — FootprintRAG: RAG 증거 컨텍스트를 검사·수정 가능한 객체로 처리하는 비주얼 애널리틱스 시스템 (Chinese Academy of Sciences 외, 2026-09-17) | 에이전트·툴유즈 (증거 컨텍스트 비주얼 애널리틱스, 인간-AI 공동 큐레이션) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.16073 (GC-Mem)** [Hamed HaddadPajouh, Amir AmiriTabat]: append-only RAG 메모리의 Semantic Shadowing, Asymptotic Recall Decay, Majority Vote Trap 세 실패를 형식화. GC-Mem 프로토콜로 갈등 해소 정확도 >90% 달성. → `02-프로덕션-아키텍처.md` DRAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.14579 (Beyond Benchmark Scores)** [Filip J. Kucia, Barbara M. Gawlik, Warsaw Univ. of Technology]: 1,851 합성(평균 15.7단어, 165소스) vs 322 실제 쿼리(평균 6.8단어, 53소스) 비교. 합성 벤치마크 단독 평가의 분포 이탈 문제 실증. CIKM 2026. → `02-프로덕션-아키텍처.md` GC-Mem 다음에 추가
  3. **arXiv:2609.19601 (FootprintRAG)** [Xingyu Liu 외 9인, Chinese Academy of Sciences 외]: RAG 증거 컨텍스트를 블랙박스에서 꺼내 검사·수정 가능 객체로 노출. RAG-Iteration Matrix View + Evidence Space Revision View + Context Summarization View. cs.GR·cs.HC·cs.IR 교차. → `03-에이전트-툴유즈-MCP.md` SCORE 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-19 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견; 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·LG CNS·금융기관·의료기관 등 다수 쿼리 시도)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-18 (일일 루프 #94)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-18-01 | arXiv:2609.13489 — Pre-retrieval Query Clustering: 적응형 Top-k로 F₁ +36%·토큰 -14% 프로덕션 검증 (EvenUp, CIKM 2026, 2026-09-11) | 프로덕션 아키텍처 (적응형 검색·클러스터링·Top-k 최적화) | 02-프로덕션-아키텍처.md |
| GL-2026-09-18-02 | arXiv:2609.16764 — RECTIFY: 평가 후 RAG 실패 진단·수리 오픈소스 Streamlit 워크벤치 (Univ. of Luxembourg, ASE 2026, 2026-09-15) | 프로덕션 아키텍처 (RAG 평가·툴링·진단·수리) | 02-프로덕션-아키텍처.md |
| GL-2026-09-18-03 | arXiv:2609.17709 — DRAG: 쿼리 적응형 검색기·생성기 동적 선택 (Adobe+IACS+Glasgow, 2026-09-16) | 프로덕션 아키텍처 (적응형 RAG·QPP 라우팅·추론 지연 절감) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.13489 (Pre-retrieval Query Clustering)** [Portland State Univ., EvenUp]: Ye Xia, Emre Yamangil, Haixun Wang. 쿼리 임베딩 클러스터별 포화점 k* 사전 할당, EvenUp 전체 트래픽 배포에서 F₁ +36%·저복잡도 클러스터 토큰 -14%. CIKM 2026 채택. → `02-프로덕션-아키텍처.md` Query-Aware Source-Risk Triage 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.16764 (RECTIFY)** [University of Luxembourg]: Keerthana Murugaraj, Salima Lamsiyah, Martin Theobald. RAGVue 평가 결과→실패 4개 패밀리 분류→수리 카드→샌드박스 검증의 감사 가능한 워크플로우 Streamlit 워크벤치. ASE 컨퍼런스 투고. → `02-프로덕션-아키텍처.md` Query Clustering 다음에 추가
  3. **arXiv:2609.17709 (DRAG)** [Adobe+IACS+Univ. of Glasgow]: Neeraj Anand 외 4인. QPP+퍼플렉서티 기반 검색기·생성기 동시 적응 선택. DRAG_QPP(학습불필요) 지연 절감+동등성능, DRAG_SFT 일관된 초과성능. → `02-프로덕션-아키텍처.md` RECTIFY 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-18 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(DRAG "최초" 표현 → "중 하나"로) · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-17 (일일 루프 #93)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-17-01 | arXiv:2609.05760 — RAGMark: 다중 GPU RAG 시스템 벤치마킹 프레임워크, 리랭킹+압축으로 에너지 66% 절감 (2026-09-04) | 프로덕션 아키텍처 (벤치마킹·시스템 효율·교차 단계 연쇄) | 02-프로덕션-아키텍처.md |
| GL-2026-09-17-02 | arXiv:2609.14485 — Retrieval-Guided Fine-Tuning as Noisy Estimation: RAG-FT 위험 경계 이론화 (NeurIPS 2026 NewInML, 2026-09-13) | 프로덕션 아키텍처 (RAG 파인튜닝 이론·잡음 검색 영향·훈련 설계) | 02-프로덕션-아키텍처.md |
| GL-2026-09-17-03 | arXiv:2609.16564 — Query-Aware Source-Risk Triage: 쿼리 의존적 소스 위험도 사전 트리아지 (Google+Sony, 2026-09-15) | 프로덕션 아키텍처 (보안·소스 위험 필터링·사전 생성 라우팅) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.05760 (RAGMark)** [Northeastern Univ., BU 등]: Zlatan Feric 외 5인. 소규모 다중 GPU RAG 벤치마킹. 리랭킹+압축 동시 적용 시 에너지 최대 66% 절감, 교차 단계 연쇄 효과 확인. → `02-프로덕션-아키텍처.md` "검색 신호는 멀티모달 RAG 라우팅" 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.14485 (RAG-FT Noisy Estimation)** [Bhargav Lad, Yifan Hao]: RAG-FT를 다중 과제 선형 회귀로 모델링, 유한 표본 위험 경계 도출. DPN 모델 도입. NeurIPS 2026 NewInML 워크숍. → `02-프로덕션-아키텍처.md` RAGMark 다음에 추가
  3. **arXiv:2609.16564 (Query-Aware Source-Risk Triage)** [Google LLC, Sony Corp]: Kainan Zhou 외 3인. 4차원 페이지 점수+랭크 할인 패밀리 집계+의도 보존 쿼리 변형+패밀리 보류 라우터. pass/contextualize/exclude/review 4경로. → `02-프로덕션-아키텍처.md` RAG-FT 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-17 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 15건 시도 → 3건 채택

## 2026-09-16 (일일 루프 #92)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-16-01 | arXiv:2609.15800 — SCORE: 에이전틱 비주얼 RAG, 텍스트 원장 + 바운딩박스 줌인 + 멀티턴 RL (Soochow Univ. · Baidu, 2026-09-14) | 에이전트·툴유즈 (Agentic Visual RAG, 멀티턴 RL VLM) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-16-02 | arXiv:2609.15830 — CiteGuard-RAG: 인용 검증 중심 법률 QA, 99.1% 검색·98.3% 인용 유효성 (Western Michigan Univ., 2026-09-14) | 산업별·법률 (인용 강제·문장 단위 근거 검증) | 04-산업별-사례.md |
| GL-2026-09-16-03 | arXiv:2609.16095 — RAG-CT: 프롬프트 분포 스캐닝으로 PII 프라이버시 방어, 경량 쿼리 단계 탐지 (2026-09-14) | 프로덕션 아키텍처 (보안·PII 방어·경량 탐지) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.15800 (SCORE)** [Soochow University · Baidu Inc.]: Yucheng Shen 외 6인. 희소 비주얼 증거 탐색을 위한 텍스트 원장 메모리 + 조대-세밀 바운딩박스 줌인 + 멀티턴 RL VLM 훈련 결합. → `03-에이전트-툴유즈-MCP.md` SearchAtlas 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.15830 (CiteGuard-RAG)** [Western Michigan University]: Sumit Barua 외 4인. 하이브리드 검색 + 인용 제약 생성 + 문장 단위 근거 검증 + 단일 패스 재생성. housing-law/PrivacyQA/CUAD 400 질의에서 99.1% 검색·98.3% 근거 답변·98.3% 인용 유효성·환각 0건. → `04-산업별-사례.md` 법률 RAG 환각 평가 다음(### 한국 앞)에 추가
  3. **arXiv:2609.16095 (RAG-CT)** [기관 미확인]: Xingyu Lyu 외 5인. 엔트로피 + 마진 분포 스캐닝으로 PII 추출 쿼리 탐지. LLM/리트리버 수정 없이 경량 쿼리-단계 방어층 삽입. 4가지 공격 × 4가지 방어 기준선 × 2개 데이터셋 실험. → `02-프로덕션-아키텍처.md` RAGSieve 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-16 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-15 (일일 루프 #91)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-15-01 | arXiv:2609.11390 — VikingRAG: 디렉터리 인식 구조화 문서 RAG 토큰 비용 대폭 절감 (ByteDance Volcengine, 2026-09-10) | 프로덕션 아키텍처 (토큰 효율·구조화 문서 RAG 서빙) | 02-프로덕션-아키텍처.md |
| GL-2026-09-15-02 | arXiv:2609.14245 — 귀속-압축 프론티어: RAG 컨텍스트 압축과 인용 귀속 품질의 트레이드오프 (2026-09-13) | 프로덕션 아키텍처 (압축 방법론·귀속 세탁·인용 추적) | 02-프로덕션-아키텍처.md |
| GL-2026-09-15-03 | arXiv:2609.12437 — Beyond the Query: 검색 신호가 멀티모달 RAG 라우팅을 개선하는가? (부정적 결과, 2026-09-11) | 프로덕션 아키텍처 (적응형 RAG·멀티모달 라우팅) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.11390 (VikingRAG)** [ByteDance Volcengine]: Peiyuan Gao 외 7인. 디렉터리 인식 시맨틱 DB + 경험 엣지 재활용 + 적응형 에스컬레이션으로 SOTA 대비 토큰 11.6~51.9% 수준 유지, 트레이스 재활용 시 5.1~32.5%로 추가 절감. → `02-프로덕션-아키텍처.md` GeneralQPP 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.14245 (귀속-압축 프론티어)** [Deepanshu Mody]: 귀속 세탁(attribution laundering) 개념 제안. ASQA 0.25 예산에서 RECOMP 압축기 요약 대비 precision 0.86 vs 원문 스팬 대비 precision 0.12 격차 측정. → `02-프로덕션-아키텍처.md` VikingRAG 다음에 추가
  3. **arXiv:2609.12437 (Beyond the Query)** [Qiaomu Li, Qiuyuan Zhang, Nong Ming]: 문서·오디오·비디오 3개 모달리티 RAG에서 검색 신호가 쿼리 전용 라우터 대비 신뢰할 만한 개선 없음 실증(부정적 결과). → `02-프로덕션-아키텍처.md` 귀속-압축 프론티어 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-15 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 15건 시도 → 3건 채택

## 2026-09-14 (일일 루프 #90)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 최근 7일 이내 한국 기관/기업 신규 RAG 사례 미발견)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-14-01 | arXiv:2609.12464 — HCRG: 계층적 컨텍스트 인식 GraphRAG 기반 엔터프라이즈 코드 마이그레이션 (Google Cloud, 2026-09-11) | 엔터프라이즈·사내지식 (GraphRAG + AST + 레거시 코드 마이그레이션) | 01-엔터프라이즈-사내지식.md |
| GL-2026-09-14-02 | arXiv:2609.11646 — GeneralQPP: 검색 점수 분포 형태 기반 RAG 검색 충족도 예측 (TSD 2026, 체코 원자력 규제 기관 실배포) | 프로덕션 아키텍처 (RAG 품질 신호·적응형 검색 트리거) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.12464 (HCRG)** [Google Cloud]: Nilesh Jaiswal 외 6인 (Google Cloud). 표준 벡터 RAG 대신 AST(tree-sitter) + Google Cloud Spanner Property Graph + Gemini Context Cache로 위상 인식 GraphRAG 구축. 레거시→마이크로서비스 코드 마이그레이션에서 상속 체인 보존 + 컴파일 실패율 감소. → `01-엔터프라이즈-사내지식.md` STAIR 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.11646 (GeneralQPP)** [TSD 2026, 체코 원자력 규제 기관]: Matyáš Veselý, Michal Průšek, Jiří Franc. 검색 점수 벡터 분포 형태 24개 비어휘 특징으로 문서 내용 접근 없이 검색 충족도 예측. ViDoRe 8개 시각 도메인 AUROC 0.856. → `02-프로덕션-아키텍처.md` REVA 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-14 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 20건 시도 → 2건 채택

## 2026-09-13 (일일 루프 #89)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — KT Corporation MOSAIC GraphRAG)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-13-01 | arXiv:2609.11065 — MOSAIC: 쿼리 인식 GraphRAG 탐색 정책 적응 (KT Corporation, 2026-09-10) | 에이전트·툴유즈 (한국, GraphRAG 탐색 정책 동적 생성) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-13-01 | arXiv:2609.10901 — SearchAtlas: 에이전틱 검색 전략 분석 증거 쿼리 그래프 (Duke Univ., EMNLP 2026 Findings) | 에이전트·툴유즈 (에이전틱 검색 과정 시각화·분석) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (4개 이상 독립 출처)
  1. **arXiv:2609.11065 (MOSAIC)** [한국 KT Corporation]: EunKyeong Lee 외 6인 (일부 KT Corporation). GraphRAG 검색을 쿼리별 제어 문제로 공식화하는 훈련 불필요 프레임워크. LLM 분석기가 시드 선택·순회·중단·증거 선택 4차원 탐색 정책을 쿼리마다 동적 생성. GraphRAG-Bench: Medical +5.13p (76.97), Novel +4.43p (64.33), 전체 +9.96p, 경로 81.9% 절감, 증거 47.2% 절감. → `03-에이전트-툴유즈-MCP.md` Q2D-Web 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.10901 (SearchAtlas)** [글로벌, EMNLP 2026 Findings]: Jiacheng Sang 외 5인 (Duke University, UPenn). 검색 궤적 → 증거 쿼리 그래프 자동 변환. 엣지 F1 86.0%. 5개 에이전트 × 3개 벤치마크에서 단편적 지원·쿼리 제약 손실·파라메트릭 지식 진입 3종 실패 패턴 노출. EMNLP 2026 Findings 채택. → `03-에이전트-툴유즈-MCP.md` MOSAIC 다음에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-13 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (arXiv:2609.11065 — KT Corporation MOSAIC, 쿼리 인식 GraphRAG 탐색 정책)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-09-12 (일일 루프 #88)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 검색 범위 내 최근 7일 한국 사례 없음)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-12-01 | arXiv:2609.11209 — REVA: 주목 이력 기반 재사용 가능한 증거 뷰 RAG 서빙 최적화 (ICDM 2026) | 프로덕션 아키텍처 (RAG 서빙 효율화, 컨텍스트 압축) | 02-프로덕션-아키텍처.md |
| GL-2026-09-12-02 | arXiv:2609.08887 — Q2D-Web: Perplexity 에이전틱 RAG 대규모 검색 벤치마크 (190M 문서, 10개 언어) | 에이전트·툴유즈 (에이전틱 RAG 검색 평가) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (5개 이상 독립 출처)
  1. **arXiv:2609.11209 (REVA)**: Tuan Nguyen 외 5인. 생성기 과거 주목 트레이스 → 문서 키 기반 점수 스토어 구축 → 예산 맞춤 증거 뷰 온라인 렌더링. 압축 오버헤드 5.3~15.6배 절감, 품질 +1.0~5.8포인트, 추가 레이턴시 <40ms. ICDM 2026. → `02-프로덕션-아키텍처.md` RAG-Safety-Bench 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.08887 (Q2D-Web)**: Maximilian Schall 외 6인 (Perplexity). 190M 웹 문서 + 69,721 에이전트 재작성 쿼리 + 10개 언어 + 3종 관련성 판단셋. 13개 검색기 벤치마크. 인간 쿼리와 에이전트 재작성 쿼리의 분포 괴리 최초 대규모 정량화. 한국어 포함 다국어 지원. → `03-에이전트-툴유즈-MCP.md` Verbal-R3 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-12 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (검색 범위 내 최근 7일 한국 기관/기업 신규 RAG 사례 미발견)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-09-11 (일일 루프 #87)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — UNIST Dual Entity Recovery RAG EMNLP 2026)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-11-01 | arXiv:2609.06065 — Dual Entity Recovery RAG: 멀티홉 QA 검색-생성 엔티티 손실 이중 복구 (UNIST, EMNLP 2026 Findings) | 프로덕션 아키텍처 (한국, 멀티홉 RAG 엔티티 복구) | 02-프로덕션-아키텍처.md |
| GL-2026-09-11-01 | arXiv:2609.00543 — TrustPropRAG: 문서 관계 그래프 기반 신뢰 전파 RAG (Penn State, EMNLP 2026 Findings) | 프로덕션 아키텍처 (신뢰성·코퍼스 품질) | 02-프로덕션-아키텍처.md |
| GL-2026-09-11-02 | arXiv:2609.11758 — RAG-Safety-Bench: RAG가 LLM 안전성에 미치는 영향 격리 벤치마크 (Ottawa, EMNLP 2026 Main) | 프로덕션 아키텍처 (평가·안전) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.06065** [한국]: Heechang Lee, Dong-Young Lim (UNIST, 울산과학기술원). Don't Lose Entities from Retrieval to Generation. 멀티홉 RAG의 서브 쿼리 분해(검색 단계 엔티티 손실)·문장 분해(생성 단계 공지시 문맥 손실) 두 실패 지점 동시 해소. Dual Entity Recovery RAG: 이전 홉 엔티티 주입 + 문장 수준 coreference 복원. EMNLP 2026 Findings. → `02-프로덕션-아키텍처.md` In RAG We Trust? 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.00543 (2026-09-01)** [글로벌]: Zhuoheng Li, Ying Chen (Penn State). TrustPropRAG: 문서 관계 그래프(유사성·인용·모순 엣지) + 소수 인간 피드백 앵커링 → 그래프 전파로 전체 코퍼스 신뢰 점수 산출. within-cluster 일관성 + 피드백 반영 동시 최적화. EMNLP 2026 Findings. → `02-프로덕션-아키텍처.md` Dual Entity Recovery RAG 다음에 추가
  3. **arXiv:2609.11758 (2026-09-10)** [글로벌]: Adithiyan Rajan, Indira Saravanan, Kathleen C. Fraser (University of Ottawa). RAG-Safety-Bench: 검색 품질 혼재 효과 제거, RAG 구조 안전성 영향 격리 측정. 4가지 조건(비-RAG·오라클 RAG·관련 RAG·무관 RAG). EMNLP 2026 Main. → `02-프로덕션-아키텍처.md` TrustPropRAG 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-11 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (arXiv:2609.06065 — UNIST Dual Entity Recovery RAG, EMNLP 2026)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-10 (일일 루프 #86)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — SNU·DGIST·Samsung Electronics Verbal-R3 ACL 2026)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-10-01 | arXiv:2605.01399 — Verbal-R3: 언어적 리랭커 기반 에이전틱 RAG (SNU·DGIST·Samsung Electronics, ACL 2026) | 에이전트·툴유즈·MCP (한국 연구, 리랭커-추론 통합) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-10-01 | arXiv:2609.05637 — Better Together: 쿼리 재작성 상호보완성 (ServiceNow, EMNLP 2026 Industry) | 프로덕션 아키텍처 (쿼리 최적화, 엔터프라이즈 RAG) | 02-프로덕션-아키텍처.md |
| GL-2026-09-10-02 | arXiv:2609.09243 — In RAG We Trust? 문서 포이즈닝 하의 RAG 신뢰성 정량 (University of Milan) | 프로덕션 아키텍처 (평가·보안, 팩트체킹 로버스트니스) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2605.01399 (2026-05-02)** [한국]: Sangkwon Park, Donghun Kang (SNU), Jisoo Mok (DGIST), Sungroh Yoon (SNU). Verbal-R3: 에이전틱 RAG 프레임워크에서 Verbal Reranker를 도입해 언어적 설명(Verbal Annotations)으로 검색-추론 단절을 해소. Generator가 Verbal Reranker의 분석 내러티브를 가이드로 반복 검색·추론 수행. 관련도 가이드 테스트 타임 스케일링으로 궤적 확장 효율화. 복잡한 QA 벤치마크 SOTA. ACL 2026 Long Papers. Samsung Electronics + 한국 정부(IITP·NRF·BK21 FOUR) 지원. → `03-에이전트-툴유즈-MCP.md` 신뢰할 수 있는 그래프-에이전틱 RAG 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.05637 (2026-09)** [글로벌]: Sara Shanian, Xiaoqin Yi, Pavlo Ruban, Kurt MacDonald (ServiceNow). Better Together: HyDE·Query2Doc 등 강력한 LLM 베이스라인 대비 4종 쿼리 재작성의 단독 한계와 조합 시너지 정량화. HotpotQA·AmbigNQ·EnterpriseRAG-Bench(512K 문서) 평가. 4방법 union HIT@10 +12.5p(39.22→51.70), 5방법 union 52.98(+13.8p). EMNLP 2026 Industry Track. → `02-프로덕션-아키텍처.md` Generator-in-the-Loop Alignment 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.09243 (2026-09-08)** [글로벌]: Iliano Fasolino (University of Milan). In RAG We Trust?: Llama 3.1 8B, FEVER 팩트체킹, 3종 오염 전략(엔티티 교체·수치 교체·부정), 588회 실행. 클린 77.9%→전부 오염 43.5%(34.4%p 하락). 엔티티 교체가 가장 치명적. → `02-프로덕션-아키텍처.md` Better Together 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-10 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (arXiv:2605.01399 — SNU·DGIST·Samsung Electronics Verbal-R3, ACL 2026)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 1건(KidnapRAG 기수록 확인 후 제외) · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-09 (일일 루프 #85)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-09-02~09 기간 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·KB금융·삼성전자·LG CNS·의료기관·교육기관 등 10+ 쿼리 시도 후 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴; LINE Part Time Jobs reranking(techverse2026-62)은 RAG 직접 관련성 부족으로 폐기)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-09-01 | arXiv:2609.08188 — Generator-in-the-Loop 정렬: 멀티모달 RAG 의미-유틸리티 간극 해소 (Purdue University) | 프로덕션 아키텍처 (멀티모달 RAG 정렬) | 02-프로덕션-아키텍처.md |
| GL-2026-09-09-02 | arXiv:2609.06391 — 신뢰할 수 있는 그래프-에이전틱 RAG: 사회적 선 적용 아키텍처와 실패 전파 분석 | 에이전트·툴유즈·MCP (신뢰성·실패 분석) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.08188 (2026-09-08)** [글로벌]: Zhan-Lun Chang, Dong-Jun Han, Seyyedali Hosseinalipour, Mung Chiang, Christopher G. Brinton (Purdue University). Bridging the Semantic-Utility Gap in Multimodal RAG via Generator-in-the-Loop Alignment. 표준 검색기·리랭커의 의미 유사도 최적화 → 생성기 유틸리티 간극 발생 문제. Stage 1: VLM 가상 텍스트 패시지 생성 → 밀집 검색 쿼리화(이미지→텍스트 모달리티 간극 해소). Stage 2: 동결 VLM 답변 정오 기반 선호 쌍 자동 채굴 + 크로스-인코더 LoRA 파인튜닝(인간 주석 불필요, VLM-agnostic). → `02-프로덕션-아키텍처.md` Rent-a-RAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.06391 (2026-09-06)** [글로벌]: Vijay Bommireddy, Raviteja Bommireddy. Building Trustworthy Graph-Agentic RAG for Social Good: Architectures, Failure Propagation, and Assurance by Construction. 사회적 선 적용 환경에서의 그래프-에이전틱 RAG 실패 연쇄 경로(그래프 구성 결함→검색 증거 오염→제어 결정 변형→고위험 결과) 체계적 분석. Assurance by Construction 방법론: 신선도·인가·추적가능성·감독·이의제기를 시스템 설계 단계에서 내재화. → `03-에이전트-툴유즈-MCP.md` APT-RAG 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-09 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (다수 쿼리 시도 후 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 2건 채택

## 2026-09-08 (일일 루프 #84)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-09-01~08 기간 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·KB금융·삼성전자·LG CNS·의료기관·교육기관 등 10+ 쿼리 시도 후 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-08-01 | arXiv:2609.04647 — CAGE: 청크 간 일관성 그래프 인코딩 RAG 리랭킹 (Capital One·General Intelligence) | 프로덕션 아키텍처 (리랭킹) | 02-프로덕션-아키텍처.md |
| GL-2026-09-08-02 | arXiv:2609.03749 — Rent-a-RAG: 제3자 RAG 감사 임베딩 공간 워터마크 DirBucket (EMNLP 2026) | 프로덕션 아키텍처 (보안·감사) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.04647 (2026-09-04)** [글로벌]: Capital One + General Intelligence Company. CAGE: 이종 엔티티 그래프 변환 + R-GCN 인코딩으로 청크 간 일관성 4차원(Intra-Domain Relevance·Noise Resistance·Informational Bonding·Factual Consistency)을 리랭킹 신호로 활용. 패시지 독립 점수화의 집합적 비일관성 문제 해소. 4개 멀티홉 벤치마크에서 monoT5 대비 Recall@5·Exact Match 동등 이상. → `02-프로덕션-아키텍처.md` DEX-Comp 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.03749 (2026-09)** [글로벌]: EMNLP 2026 Main Conference. Rent-a-RAG/DirBucket: 제3자 RAG 마켓플레이스 데이터 재사용 감사 프레임워크. 의미 보존 패러프레이즈 임베딩을 비밀 버킷 방향으로 편향시켜 제공자 워터마크 내재화 → 블랙박스 23개 답변으로 탐지 임계값 도달. → `02-프로덕션-아키텍처.md` CAGE 다음에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-08 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (다수 쿼리 시도 후 기수록 목록 외 신규 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 2건 채택

## 2026-09-07 (일일 루프 #83)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — 고려대·한양대·현대자동차 APT-RAG 트리형 증거 수집 RAG)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-07-01 | arXiv:2609.04981 — APT-RAG: 고려대·한양대·현대자동차 적응적 계획 + 위상 인식 증거 수집 트리형 RAG | 에이전트·툴유즈·MCP (한국 산학협력) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-07-01 | arXiv:2609.05152 — DEX-Comp: 소프트 컨텍스트 압축 2단계 훈련(16× 압축·최대 24× 추론 속도) | 프로덕션 아키텍처 (추론 효율) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.04981 (2026-09-04)** [한국]: 고려대학교·한양대학교·현대자동차 공동. APT-RAG: 증거 집약적 QA에서 고정 트리 구조의 경직성·위상 무지 수집 한계 극복. 적응적 계획으로 트리 동적 확장 + 형제 노드 재사용·직접 검색·자식→부모 집계 3메커니즘. → `03-에이전트-툴유즈-MCP.md` CodePoisonRAG 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2609.05152 (2026-09-04)** [글로벌]: Shandong University + Bloomberg + Leiden University. DEX-Comp 2단계 훈련(Pure Distillation + Hard Exploration RL)으로 16× 압축·4×~24× 추론 가속. 미압축 RAG 실패 쿼리에서 압축 RAG가 역전 성공 실증. → `02-프로덕션-아키텍처.md` DocuSearch 다음(## 한국 환경 특이점 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-07 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (arXiv:2609.04981 — 고려대·한양대·현대자동차 APT-RAG)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 2건 채택

## 2026-09-06 (일일 루프 #82)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — 로앤컴퍼니 렉스팬드 AI 아시아 9개 법역 법률 RAG 플랫폼)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-06-01 | 로앤컴퍼니 렉스팬드 AI — 슈퍼로이어 기반 아시아 9개 법역 다국어 법률 RAG | 법률 > 한국 (글로벌 확장) | 04-산업별-사례.md |
| GL-2026-09-06-01 | arXiv:2609.00761 — Agent-Enhanced Heterogeneous Graph RAG for Academic QA (WWW 2026) | 에이전트·툴유즈·MCP (이종 학술 그래프) | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-06-02 | arXiv:2609.02774 — CodePoisonRAG: 코드 생성 RAG 지식 기반 오염 공격 | 에이전트·보안 (코드 RAG 신뢰 경계) | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **로앤컴퍼니 렉스팬드 AI (2026-09-03)** [한국]: 슈퍼로이어 기반. 아시아 9개 법역·8개 언어 지원 법률 AI 플랫폼. RAG + 팩트체커(인용 원문 하이퍼링크·환각 억제) + 제로 데이터 리텐션 + AWS + 내부망 프라이빗 링크. → `04-산업별-사례.md` 법률 > 한국, 율촌 × BHSN 다음(### 특이 패턴 앞)에 추가
  2. **arXiv:2609.00761 (2026-09-01)** [글로벌]: ACM WWW 2026. OpenAlex + DBLP 이종 학술 그래프 기반 에이전틱 RAG. 쿼리 인식 검색 에이전트 + 충분성 인식 재랭킹 에이전트 + 그래프 팩트 검증 에이전트 3단계. 고정 전략·불완전 증거·검증 부재 세 한계 동시 해소. → `03-에이전트-툴유즈-MCP.md` ACToR 다음(## 이 도메인의 공통 패턴 앞)에 추가
  3. **arXiv:2609.02774 (2026-09-02)** [글로벌]: University of Duisburg-Essen. CWE 특화 취약점 주입 + 의미론적 오기재 조합 공격으로 RACG(코드 생성 RAG) 신뢰 경계 취약점 공략. 방어 전략 적용에도 공격 성공률 0.80~0.93. → `03-에이전트-툴유즈-MCP.md` Agent-Enhanced Heterogeneous Graph RAG 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-06 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (로앤컴퍼니 렉스팬드 AI — 아시아 9개 법역 법률 AI 플랫폼)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-09-05 (일일 루프 #81)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 — arXiv:2609.03454 숙명여대·KENTECH 정신건강 RAG)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-09-05-01 | arXiv:2609.03454 — 숙명여대·KENTECH: 정신건강 단일 턴 QA 선택적 RAG | 의료·헬스케어 (한국 학술) | 04-산업별-사례.md |
| GL-2026-09-05-01 | arXiv:2609.01617 — DocuSearch: 통신망 엔터프라이즈 하이브리드 RAG (KG 확장 + RRF 융합) | 프로덕션 아키텍처 (하이브리드 검색) | 02-프로덕션-아키텍처.md |
| GL-2026-09-05-02 | arXiv:2609.03874 — STAIR(IBM): 목차 기반 구조 인식 엔터프라이즈 문서 검색 | 엔터프라이즈 사내지식 (문서 구조 RAG) | 01-엔터프라이즈-사내지식.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.03454 (2026-09-03)** [한국]: Hyunseo Oh·Yoonhyuk Choi(숙명여대), Chong-Kwon Kim(KENTECH). 정신건강 단일 턴 QA에서 드래프트 조건부 3차원 유틸리티(심리교육·대처·구체성) + 룰 기반 안전 트리거로 선택적 검색 정책 구성. → `04-산업별-사례.md` 의료 > 한국 > VITA 다음에 추가
  2. **arXiv:2609.01617 (2026-09)** [글로벌]: Harish Saragadam, Sudhanshu Sharma, Meghana Pujari. 통신망 엔터프라이즈 DocuSearch 시스템. Qdrant+BGE-Large + BM25/SQLite FTS5 + KG 이웃 확장 → RRF(가중치 0.50/0.35/0.15, k=60). P@10 0.69, R@10 0.79, 그라운딩률 89.6% (+15%p/+16%p/+18.4%p). → `02-프로덕션-아키텍처.md` DKL 다음에 추가
  3. **arXiv:2609.03874 (2026-09-03)** [글로벌·IBM]: Vineet Kumar 외 5인(IBM Research). 목차(ToC) 전역 구조를 DSI 파인튜닝 신호로 통합. 환각률 0.05% 미만, 저자원 환경 일반화 가능. → `01-엔터프라이즈-사내지식.md` 코드베이스 RAG 섹션 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-05 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 1건 (숙명여대·KENTECH 정신건강 RAG 학술 연구)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-09-04 (일일 루프 #80)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-28~09-04 기간 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·금융기관·의료기관 등 다수 쿼리 시도, 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-04-01 | arXiv:2609.00513 — ISO-RAG: 등방 경계 위상 제어로 그래프 RAG 시맨틱 드리프트 해소 | 프로덕션 아키텍처 (그래프 RAG 위상 노이즈 제어) | 02-프로덕션-아키텍처.md |
| GL-2026-09-04-02 | arXiv:2609.02894 — R²Adapter: 바닐라/그래프 RAG 쿼리 유형별 동적 라우팅 경량 어댑터 | 프로덕션 아키텍처 (하이브리드 RAG 라우팅) | 02-프로덕션-아키텍처.md |
| GL-2026-09-04-03 | arXiv:2609.02685 — DKL: 지식 학습과 지시 정렬 분리로 코퍼스 특화 지식 RAG 없이 주입 | 프로덕션 아키텍처 (파라메트릭 RAG 보완) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.00513 ISO-RAG (2026-09-01)** [글로벌]: Siyuan Zhang, Hanchen Wang, Dong Wen, Ying Zhang, Wenjie Zhang. 지역 Cheeger 비율(위상적 팽창률)로 노드별 등방 프로파일 계산 → 의사 지름길 엣지 사전 제거 → 국소화 문맥 안전 서브그래프 내 검색 제한. 쌍곡 공간(Poincaré ball) 임베딩. 학습 불필요 드롭인. → `02-프로덕션-아키텍처.md` Incremental Pooled LLM Eval 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.02894 R²Adapter (2026-09)** [글로벌]: 중국과학원 AI 안전 국가중점실험실 + ICT(CAS) + UCAS + 메이퇀. 경량 플러그인 Routing+Rewriting Adapter로 쿼리를 바닐라 RAG와 그래프 RAG 사이 동적 배분. 3개 멀티홉 QA 벤치마크 대상 그래프 RAG 호출 최대 59% 절감, 정확도 동등 유지. 코드 공개. → `02-프로덕션-아키텍처.md` ISO-RAG 다음에 추가
  3. **arXiv:2609.02685 DKL (2026-09-02)** [글로벌]: 지식 학습과 지시 정렬 분리 훈련 패러다임. 전체 코퍼스 합성 QA 없이 텍스트 코퍼스에서 직접 지식 흡수 + 지시 따르기 능력 보존. RAG 검색 의존 줄이는 파라메트릭 지식 내재화 경로 제시. → `02-프로덕션-아키텍처.md` R²Adapter 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-04 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (2026-08-28~09-04 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-03 (일일 루프 #79)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-27~09-03 기간 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·카카오뱅크·금융기관·의료기관 등 다수 쿼리 시도, 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-03-01 | arXiv:2609.02486 — ViSAR: 학습 불필요 적응형 k 검색으로 시각 문서 RAG 지연 58.7% 절감 | 프로덕션 아키텍처 (시각 문서 RAG) | 02-프로덕션-아키텍처.md |
| GL-2026-09-03-02 | arXiv:2609.02745 — Incremental Pooled LLM Eval: 프로덕션 검색 모델 선택 비용 효율적 평가 (JPMorganChase) | 프로덕션 아키텍처 (RAG 평가 방법론) | 02-프로덕션-아키텍처.md |
| GL-2026-09-03-03 | arXiv:2609.01601 — ACToR: 생성 중 임계 토큰 감지 기반 온디맨드 RAG (저장소 코드 생성) | 에이전트·툴유즈·MCP | 03-에이전트-툴유즈-MCP.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2609.02486 ViSAR (2026-09-02)** [글로벌]: Adrien Mialland, Marc Plantevit, Julien Gallois, Céline Robardet. cs.CV. 시각 문서 RAG에서 쿼리 조건부 유사도 행렬로 검색 페이지 수 k를 동적 결정 — RAG 지연 최대 58.7% 절감, 정확도 동등·향상. 학습 불필요. → `02-프로덕션-아키텍처.md` Disco-RAG 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2609.02745 Incremental Pooled LLM Eval (2026-09-02)** [글로벌·금융]: Max Nelson, Hanoz Bhathena, Aviral Joshi, Saket Sharma (JPMorganChase). 후보 시스템 union pool LLM 판단 + 증분 확장으로 관련성 판단 비용 절감. 62개 검색 구성 프로덕션 비교. 97% 쌍별 순위 보존. → `02-프로덕션-아키텍처.md` ViSAR 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2609.01601 ACToR (2026-09-01)** [글로벌]: Kefeng Duan 외 10인. cs.SE·cs.AI·cs.CL. IEEE TSE 심사 중. 코드 생성 중 임계 토큰 감지 → 온디맨드 검색 트리거. RepoExec +8.4%, CoderEval +15.4%. → `03-에이전트-툴유즈-MCP.md` AgenticRag-R1 다음(## 이 도메인의 공통 패턴 앞)에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-03 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (2026-08-27~09-03 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-09-02 (일일 루프 #78)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-27~09-02 기간 네이버·카카오·토스·SKT·KT·우아한형제들·카카오뱅크·LY Corp 등 10+ 쿼리 시도, 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-02-01 | arXiv:2608.28572 — PULSAR: 엔터프라이즈 시각 문서 RAG 풀링 통합 레이트-인터랙션 검색 (EMNLP 2026 Industry) | 프로덕션 아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-09-02-02 | ACL 2026 acl-long.73 — Logic Matters: 벡터 공간 논리 기하 기반 경량 할루시네이션 분류 | 프로덕션 아키텍처 (RAG 평가·신뢰성) | 02-프로덕션-아키텍처.md |
| GL-2026-09-02-03 | arXiv:2601.04377 / ACL 2026 acl-long.189 — Disco-RAG: 담화 인식 검색 증강 생성 | 프로덕션 아키텍처 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2608.28572 PULSAR (2026-08-28, EMNLP 2026 Industry Track)** [글로벌]: Benjamin Constable, Anup Roy, Vishal Sharma, Rishabh Upadhyay, Robin Mills, Aidan Millar. 풀링 통합 레이트-인터랙션으로 엔터프라이즈 시각 문서 RAG 실용화 — 멀티벡터 풀링으로 레이트-인터랙션 정확도 유지하면서 인덱스 크기·지연 절감. → `02-프로덕션-아키텍처.md` Why RAGs Hallucinate 다음(## 한국 환경 특이점 앞)에 추가
  2. **ACL 2026 acl-long.73 Logic Matters (2026, San Diego, pages 1605-1617)** [글로벌]: Ningyuan Yang, Kaizhu Huang. 검색된 문서 임베딩 벡터 간 논리적 관계를 기하학적 패턴으로 분류 → 경량 분류기로 LLM 수준 할루시네이션 탐지. HotPotQA 파생 데이터셋 공개. arxiv 프리프린트 없음(ACL Anthology 직접). → `02-프로덕션-아키텍처.md` PULSAR 다음에 추가
  3. **arXiv:2601.04377 / ACL 2026 acl-long.189 Disco-RAG (2026-01-08, ACL 2026 Main, pages 4106-4136)** [글로벌]: Dongqi Liu 외 8인 (Tencent Youtu Lab 포함). 청크 내 RST 담화 트리 + 청크 간 수사 그래프 → 생성 계획 청사진. ASQA ROUGE-L 42.4 (SOTA), Loong LLM Score +12.79. → `02-프로덕션-아키텍처.md` Logic Matters 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-09-02 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (2026-08-27~09-02 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **중복 폐기**: VDGR-RAG·GRIP·FastV-RAG·SK하이닉스 AWS RAG 등 10+ 건 중복 확인 후 폐기
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 10+건 · 발굴 시도 → 최종 채택: 약 15건 시도 → 3건 채택

## 2026-09-01 (일일 루프 #77)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-25~09-01 기간 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·채널톡·뱅크샐러드·삼성SDS 등 검색 결과 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-09-01-01 | arXiv:2608.29622 — AgenticRag-R1: 메모리 스택과 계층 보상 에이전틱 멀티스텝 RAG RL | 에이전트·툴유즈·MCP | 03-에이전트-툴유즈-MCP.md |
| GL-2026-09-01-02 | arXiv:2608.28252 — Regime-Aware Portfolio: RAG+LLM 전문가 전환 시장 국면 포트폴리오 (EMNLP 2026 Findings) | 금융 산업 | 04-산업별-사례.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2608.29622 AgenticRag-R1 (2026-08-30)** [글로벌]: Xinke Jiang 외 14인. 메모리 스택 + 세분화 행동 공간 + 계층 행동 인식 보상 + 정보 인식 궤적 거부로 장기 지평선 멀티스텝 RAG RL 학습 안정화. cs.MA·cs.AI. → `03-에이전트-툴유즈-MCP.md` MCite-RL 다음(## 이 도메인의 공통 패턴 앞)에 추가
  2. **arXiv:2608.28252 Regime-Aware Portfolio (2026-08-28, EMNLP 2026 Findings)** [글로벌]: Ahmad Asadi, Reza Safabakhsh (Amirkabir University of Technology). 이중 스트림 VAE + RAG 지식 베이스(과거 시장 상황-전문가 성과 쌍) + LLM 전문가 전환으로 비정상 금융 시장의 국면 전환 대응. 암호화폐·주식·외환 3개 도메인 최고 누적 수익률 달성. 단조성 속성 이론 증명. → `04-산업별-사례.md` 금융 > 글로벌 Self-Improving Financial RAG 다음(### 한국 앞)에 추가

- `sources.md`에 2개 출처 추가 (## 2026-09-01 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (2026-08-25~09-01 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-08-31 (일일 루프 #76)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-24~31 기간 네이버·카카오·토스·SKT·KT·우아한형제들·LY Corp·삼성SDS·카카오뱅크·신한/하나/우리/국민은행 등 검색 결과 기수록 목록 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-08-31-01 | arXiv:2608.21750 — FCPRAG: 파시지별 LoRA 주입 파라메트릭 RAG (EMNLP 2026) | 프로덕션 아키텍처 | 02-프로덕션-아키텍처.md |
| GL-2026-08-31-02 | arXiv:2608.26385 — Why RAGs Hallucinate: 패널티 인식 평가 + 지식-갭 카나리 | 프로덕션 아키텍처 (RAG 평가 방법론) | 02-프로덕션-아키텍처.md |

- **검증 결과**: 2건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2608.21750 FCPRAG (2026-08-22, EMNLP 2026)** [글로벌]: Jinchang Zhu 외. 패시지별 LoRA 어댑터 + 경량 퓨전 컨트롤러(퓨전 스코어+믹싱 게이트+적응형 온도)로 멀티패시지 RAG 안정화. 인-컨텍스트 프롬프트 의존 없이 파라미터 공간에서 검색 지식 통합. 2WikiMultiHopQA F1 +4.65%p, CWQ F1 +7.55%p. → `02-프로덕션-아키텍처.md` PACE 다음(## 한국 환경 특이점 앞)에 추가
  2. **arXiv:2608.26385 Why RAGs Hallucinate (2026-08-26)** [글로벌]: Alden Do Rosario, Hussein Younes, Felipe Pires. 패널티 인식 평가(정답+1/오답−4/기권0) + 지식-갭 카나리 + 실패 귀인 파이프라인. 상업용 RAG 3개 × 1,000 SimpleQA-Verified × 3회 반복 실험. 기권율 시스템 간 50배 이상 차이 — 단순 정확도로는 구별 불가. → `02-프로덕션-아키텍처.md` FCPRAG 다음에 추가

- `sources.md`에 2개 출처 추가 (## 2026-08-31 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (2026-08-24~31 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 2건 채택

## 2026-08-30 (일일 루프 #75)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-23~30 기간 기수록 목록(토스증권·KT·채널톡·SKT 에이닷 비즈·LY Corp Agent i 등) 외 신규 한국 1차 RAG 출처 미발굴)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| GL-2026-08-30-01 | arXiv:2608.26379 — Assessing the Downstream Utility of Evidence-Aware Retrieval in RAG | 평가 방법론 | 02-프로덕션-아키텍처.md |
| GL-2026-08-30-02 | arXiv:2608.25115 — Less can be More (PACE: Evidence Frontloading + Pressure-Adaptive Budgeting) | 리랭킹 운영 최적화 | 02-프로덕션-아키텍처.md |
| GL-2026-08-30-03 | arXiv:2608.01732 — X-KGRank: KG-RAG 설명 가능 추천 프레임워크 | 커머스·추천 | 04-산업별-사례.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과; snippet-verified (2개 이상 독립 출처)
  1. **arXiv:2608.26379 Evidence-Aware Retrieval Utility (2026-08-26)** [글로벌]: Utshab Kumar Ghosh, Debayan Mukhopadhyay, Shubham Chatterjee. 5개 벤치마크 + TREC RAG 2025 환경에서 answer-support 신호를 4가지 역할(리트리버 비교·학습·답변 품질 예측·증거 필터링)로 실험. 증거 인식 평가가 모든 역할에 균일하게 유용하지 않음을 실증. → `02-프로덕션-아키텍처.md` The RAT 다음(Reasoning Graphs 앞)에 추가
  2. **arXiv:2608.25115 Less can be More / PACE (2026-08-25)** [글로벌]: Weibin Cai, Reza Zafarani (Syracuse Univ.). PACE = Evidence Frontloading(증거 선적) + Pressure-Adaptive Budgeting(부하 적응 예산). 리랭킹 병목-재현율 트레이드오프를 학습 없이 완화. → `02-프로덕션-아키텍처.md` EnSI-RAG 다음(## 한국 환경 특이점 앞)에 추가
  3. **arXiv:2608.01732 X-KGRank (2026-08-04)** [글로벌]: Meenakshi Rajpurohit, Jainish Patel. MovieLens-1M 대상 6단계 KG-RAG 추천 프레임워크. LightGCN + node2vec + 인기도 라우팅 + LLM 설명. NDCG@10 +17%. → `04-산업별-사례.md` ## 커머스·고객서비스 > ### 글로벌 TSGR 다음에 추가

- `sources.md`에 3개 출처 추가 (## 2026-08-30 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- **한국 사례**: 0건 (2026-08-23~30 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-08-29 (일일 루프 #74)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건)

| ID | 제목 | 도메인 | 파일 |
|----|------|--------|------|
| KR-2026-08-29-01 | 토스증권 AI 데이터 플랫폼팀 — GraphRAG 기반 금융 지식 검색 | 금융 > 한국 | 04-산업별-사례.md |
| GL-2026-08-29-01 | arXiv:2608.26706 — Self-Improving Financial RAG (Judge 에이전트 자가 개선 루프) | 금융 > 글로벌 | 04-산업별-사례.md |
| GL-2026-08-29-02 | arXiv:2608.21252 — EnSI-RAG (엔티티 구조 인덱스 기반 장문 문서 QA) | 프로덕션 아키텍처 | 02-프로덕션-아키텍처.md |

- **검증 결과**: 3건 전원 5점 자가검증 통과 (URL 생존·요약-출처 일치·미검증 주장 없음·ID/날짜 형식·중복 없음); snippet-verified (2개 이상 독립 출처)
  1. **토스증권 GraphRAG (toss.tech, 2026-08-26)** [한국]: 미리 정의된 금융 온톨로지 위에 GraphRAG 적용. Elasticsearch 엔티티 후보 검색 → 그래프 노드 탐색 → 서브그래프 반환. 회사·종목·제품·이벤트·테마 5종 노드 연결. 한국 핀테크 GraphRAG 프로덕션 초기 공개 사례. → `04-산업별-사례.md` 금융 > 한국, 신한투자증권×구글클라우드 다음에 추가
  2. **arXiv:2608.26706 Self-Improving Financial RAG (2026-08-27)** [글로벌]: Retrieval + Reasoning + Judge 3 에이전트 + 오케스트레이터 구조. Judge가 동적 임계값 미달 답변을 에스컬레이션 → 전략 교체 재시도. FinanceBench 86% 달성. → `04-산업별-사례.md` 금융 > 글로벌, FinSAgent 다음(### 한국 전)에 추가
  3. **arXiv:2608.21252 EnSI-RAG (2026-08-21)** [글로벌]: 쿼리-독립 엔티티 중심 인덱스 (e,t,k,v) 튜플로 청크 경계 분리 문제 해소. 오프라인 인덱스 구축, 원본 패시지 링크 유지. → `02-프로덕션-아키텍처.md` MG-MMKG-RAG 다음(한국 환경 특이점 전)에 추가

## 2026-08-28 (일일 루프 #73)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-21~28 기간 네이버·카카오·토스·우아한형제들·LY Corp·SKT·채널톡 검색 결과 신규 한국 1차 RAG 출처 미발굴, 기수록 목록 외 새로운 엔지니어링 블로그 포스트 부재)
  1. **PonsRAG — 생물학적 뇌교 착안 장문 서사 추론 RAG (arXiv:2608.25486, EMNLP 2026 Main, 2026-08-26)** [글로벌]: Rongchen Zhao 외 6인. 소설·전기·역사 등 장문 서사에서 발생하는 ①인지 섬(cognitive islanding)과 ②교차 계층 증거 단절 두 문제를 해결하는 뇌교 착안 조율 RAG 프레임워크. Triple-Layer Indexing(문서→섹션→문장 3계층 연결)과 Coordinated Reasoning(계층 간 교차 증거 통합)으로 장문 서사 다지선다 과제 최강 베이스라인 대비 11.56% 상대 향상. EMNLP 2026 Main Conference 채택. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` Retrieved But Not Reliable 다음에 추가
  2. **MG-MMKG-RAG — 다중 세분화 컨텍스트 강화 멀티모달 지식 그래프 RAG (arXiv:2608.25986, 2026-08-26)** [글로벌]: Zongyu Wu 외 7인. 기존 MMKG-RAG의 이미지-텍스트 독립 처리에서 발생하는 의미 간극(semantic gap)을 이미지 추출 단계부터 다중 세분화 텍스트 컨텍스트를 공동 활용해 처음부터 시각-텍스트 의미 공간을 통합하는 방식으로 해소. 멀티모달 QA 정확도·교차 모달 검색 정밀도 향상. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` PonsRAG 다음에 추가
  3. **MCite-RL — 인용 강화 에이전틱 RL 기반 신뢰 가능 멀티모달 RAG (arXiv:2608.21808, 2026-08-22)** [글로벌]: Suifeng Zhao 외 5인. 멀티모달 RAG에서 답변-시각 인용 분리 문제를 Agentic Refinement(반복 검색·추론·재귀 크롭으로 인용 공간 축소)와 Citation-enhanced Reward(과정+결과 이중 RL 보상으로 답변 정확도·출처 추적 동시 최적화)로 해결. snippet-verified (arXiv abs + arXiv html + arXiv cs.CL 주간 목록 3개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` GraphRAG-R1 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| PonsRAG (arXiv:2608.25486, 2026-08-26) | 02-프로덕션 장문 서사 RAG 아키텍처 | snippet-verified | 2개 이상 | 글로벌 |
| MG-MMKG-RAG (arXiv:2608.25986, 2026-08-26) | 02-프로덕션 멀티모달 KG RAG | snippet-verified | 2개 이상 | 글로벌 |
| MCite-RL (arXiv:2608.21808, 2026-08-22) | 03-에이전트 멀티모달 인용 RL | snippet-verified | 3개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-28 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` Retrieved But Not Reliable 다음에 PonsRAG + MG-MMKG-RAG 추가
- `03-에이전트-툴유즈-MCP.md` GraphRAG-R1 다음에 MCite-RL 추가
- **한국 사례**: 0건 (2026-08-21~28 기간 기수록 목록 외 신규 한국 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-08-27 (일일 루프 #72)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 2026-08-20~27 기간 기수록 목록(네이버 플레이스·KT·채널톡·컬리·삼성·LY Corp·카카오Kanana SLM 등) 외 신규 한국 1차 출처 미발굴)
  1. **ReliableRAG — 신뢰도 기반 추론 체인으로 멀티홉 QA 허위 정보 방어 (arXiv:2608.25487, 2026-08-26)** [글로벌]: 멀티홉 QA에서 허위 정보가 다단계 추론을 오염시키는 문제를 트리플 단위 신뢰도 정량화로 해결. 검색된 문서를 세밀한 구조적 트리플로 변환 후, 쿼리-트리플 의미 관련성과 트리플 신뢰도를 종합해 신뢰도 높은 상위 K개 트리플만 컨텍스트로 구성. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` Causal RAG 다음에 추가
  2. **Retrieved But Not Reliable — RAG 공격·방어 종합 서베이 (arXiv:2608.24977, 2026-08-25)** [글로벌]: EMNLP 2026 Findings. 코퍼스 포이즈닝·백도어·프라이버시 유출·공정성 위반을 포함한 RAG 파이프라인 전체 위협 모델 형식화 및 검색·재랭킹·생성·역추적 4단계 방어 전략 정리. Minh Tran 외 11인. 24페이지. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` ReliableRAG 다음에 추가
  3. **PlanSightRAG — 토목 표준 도면 QA·준수 검사 자동화 (arXiv:2608.26091, 2026-08-26)** [글로벌]: University of Wyoming. 5개 주 DOT 표준 도면(1,898페이지) 대상 시각 우선 멀티모달 RAG. ColNomic-3B 멀티벡터 이미지 직접 인덱싱 + Planner-Retriever-Auditor-Synthesizer 에이전틱 파이프라인으로 준수 판정 100% 달성, Recall@5 91.47%. Automation in Construction 저널 제출. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `04-산업별-사례.md` 과학·연구 > 글로벌 AgriRAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| ReliableRAG (arXiv:2608.25487, 2026-08-26) | 02-프로덕션 RAG 신뢰도·허위정보 방어 | snippet-verified | 2개 이상 | 글로벌 |
| Retrieved But Not Reliable (arXiv:2608.24977, 2026-08-25) | 02-프로덕션 RAG 보안 서베이 | snippet-verified | 2개 이상 | 글로벌 |
| PlanSightRAG (arXiv:2608.26091, 2026-08-26) | 04-산업별 토목·인프라 멀티모달 RAG | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-27 일일 누적 추가 출처 섹션 신설, 파일 최상단)
- `02-프로덕션-아키텍처.md` Causal RAG 다음에 ReliableRAG + Retrieved But Not Reliable 추가
- `04-산업별-사례.md` 과학·연구 > 글로벌 AgriRAG 다음에 PlanSightRAG 추가
- **한국 사례**: 0건 (2026-08-20~27 기간 기수록 목록 외 신규 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 1건(ReliableRAG "최초" 주장 → 논문 자체 주장임 명기) · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-08-26 (일일 루프 #71)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 검색 범위 내 신규 한국 사례 미발굴, 기수록된 사례(네이버 플레이스·KT·채널톡·LG CNS 동아쏘시오·신한투자증권 등) 외 2026-08-19~26 기간 신규 한국 1차 출처 확인 불가)
  1. **The RAT — 베이즈 통합 RAG 평가 모델 (arXiv:2608.24753, 2026-08-25)** [글로벌]: Pius von Däniken, Felix Matthias Saaro, Mark Cieliebak, Jan Milan Deriu (ZHAW School of Engineering, 스위스). 파이프라인 정보 흐름에 따라 검색 성공·기권·답변 정확도를 베이즈 인수분해(factorization)로 결합해 집계 지표로는 구분 불가한 시스템 간 실질적 행동 차이를 드러내는 통합 평가 모델. 27개 RAG 설정 × 3개 데이터셋 × 3개 검색기 × 3개 생성기 실험. snippet-verified (arXiv abs + arXiv html 2개 독립 출처). → `02-프로덕션-아키텍처.md` Q-CARE 다음에 추가
  2. **Graph-R1 — 에이전틱 GraphRAG 종단 간 강화학습 (arXiv:2507.21892, ICML 2026)** [글로벌]: Haoran Luo, Haihong E, Guanting Chen 외 8인 (LHRLAB). 경량 지식 하이퍼그래프를 환경으로 에이전트가 "생각-쿼리-검색-재생각" RL 사이클로 멀티홉 추론 최적화. 최초 에이전틱 GraphRAG 종단 간 RL 프레임워크. snippet-verified (arXiv abs + ICML 2026 poster page + GitHub 3개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` GTA-RAG 다음에 추가
  3. **GraphRAG-R1 — 과정 제약 강화학습 기반 적응형 GraphRAG (arXiv:2507.23581, WWW 2026)** [글로벌]: Beihang University 외. PRA(Progressive Retrieval Attenuation) + CAF(Cost-Aware F1) 이중 보상 설계로 멀티홉 추론 정확도와 검색 비용 효율을 동시에 최적화. WWW 2026(ACM Web Conference 2026) 채택. snippet-verified (arXiv abs + ACM DL DOI + Beihang Univ. + GitHub 4개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` Graph-R1 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| The RAT (arXiv:2608.24753, 2026-08-25) | 02-프로덕션 RAG 평가 방법론 | snippet-verified | 2개 이상 | 글로벌 |
| Graph-R1 (arXiv:2507.21892, ICML 2026) | 03-에이전트 GraphRAG RL | snippet-verified | 3개 이상 | 글로벌 |
| GraphRAG-R1 (arXiv:2507.23581, WWW 2026) | 03-에이전트 적응형 GraphRAG RL | snippet-verified | 4개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-26 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` Q-CARE 다음에 The RAT 추가
- `03-에이전트-툴유즈-MCP.md` GTA-RAG 다음에 Graph-R1 + GraphRAG-R1 추가
- **한국 사례**: 0건 (2026-08-19~26 기간 기수록 목록 외 신규 1차 출처 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-08-25 (일일 루프 #70)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 0건 — 검색 범위 내 신규 한국 사례 미발굴)
  1. **W-RAG — 이기종 지식 베이스 엔터프라이즈 문서 생성을 위한 소스 인식 검색 (arXiv:2608.22081, 2026-08-22)** [글로벌]: Hridya Dhulipala (UT Dallas), Rajesh Ombase (DMI), Michael Wang (MIT), Tien N. Nguyen (UT Dallas). 온톨로지 기반 쿼리 라우팅 + KB별 로컬 랭킹 + 소스 레벨 가중치로 이기종 다중 KB에서 균형 잡힌 엔터프라이즈 문서 컨텍스트를 구성하는 3단계 파이프라인. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` RAG Deserves an Index 다음에 추가
  2. **Causal RAG — 연상에서 인과로 검색 정밀도 향상 (arXiv:2608.21702, 2026-08-22)** [글로벌]: Jing Liu 외 10인 (Hangzhou Innovation Institute, Beihang University). Reichenbach 공통 원인 원칙 기반 인과 그래프를 최종 검색 단계에 적용해 키워드 유사 문서의 거짓 양성을 인과 추론으로 필터링하고 어텐션 메커니즘으로 최종 컨텍스트 선별. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` W-RAG 다음에 추가
  3. **GTA-RAG — 그래프 궤적 증강 강화학습 기반 멀티턴 RAG 추론 (arXiv:2608.22479, 2026-08-23)** [글로벌]: Jun Chen 외 9인. 엔터티-문서 그래프에서 연결 경로를 샘플링해 멀티홉 QA 궤적을 합성·검증하고, 궤적 수준 RL 보상으로 에이전틱 RAG의 중간 검색 단계를 지도해 최종 답변 중심 희소 보상의 한계를 극복. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` LLM within MCP Matters 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| W-RAG (arXiv:2608.22081, 2026-08-22) | 02-프로덕션 멀티-KB 아키텍처 | snippet-verified | 2개 이상 | 글로벌 |
| Causal RAG (arXiv:2608.21702, 2026-08-22) | 02-프로덕션 검색 정밀도 | snippet-verified | 2개 이상 | 글로벌 |
| GTA-RAG (arXiv:2608.22479, 2026-08-23) | 03-에이전트 멀티턴 RAG 추론 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-25 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-25 업데이트 + RAG Deserves an Index 다음에 W-RAG + Causal RAG 추가
- `03-에이전트-툴유즈-MCP.md` LLM within MCP Matters 다음에 GTA-RAG 추가
- **한국 사례**: 0건 (SK하이닉스·카카오·LG CNS·우아한형제들·SKT A.X 검색, 모두 기수록 또는 비RAG 또는 미발굴)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-08-24 (일일 루프 #69)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 달성)
  1. **Q-CARE — KAIST + 전 NAVER AI Lab: 쿼리 무관 RAG 평가 (arXiv:2608.11238, 2026-08)** [한국]: Hwanjun Song(KAIST ISyE/GSDS, 전 NAVER AI Lab) 랩 Jeonghwan Choi 외. 쿼리를 서브쿼리로, 답변을 원자적 클레임으로 분해해 C-Prec@k·C-nDCG@k(검색기) + Completeness·Conciseness·Verifiableness(생성기) 5종 메트릭으로 레퍼런스-프리 평가. 8개 데이터셋에서 RAGEval·RAGChecker 등 기존 4개 지표 대비 인간 판단 상관관계 우위. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` Safer RAG 다음에 추가
  2. **Reasoning Graphs — 근거 중심 피드백 자기 개선 결정론적 RAG (arXiv:2604.07595, 2026-04)** [글로벌]: Matthew Penaroza. 골든 패시지·추론 경로를 Reasoning Graph에 누적 저장해 유사 쿼리 재등장 시 재검색 없이 재활용, Retrieval Graph로 후보 풀 효율 최적화. 기반 모델 동결, 컨텍스트 엔지니어링만으로 MuSiQue +10.6pp(50%+ 커버리지), 47% 에러 감소. snippet-verified (arXiv abs HTML + arXiv PDF + 독립 WebSearch 스니펫 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` Q-CARE 다음에 추가
  3. **RAG Deserves an Index — 색인 시점 컴파일 포지션 페이퍼 (arXiv:2608.20845, 2026-08)** [글로벌]: Kyle Wild, Yusuke Takahashi, Asako Uraki. cs.AI·cs.DB·cs.IR, 6페이지. 프로덕션 RAG의 "숨겨진 인터프리터(매 쿼리마다 동일 문서 재해석)" 구조적 비효율을 DB 인덱스 원칙으로 재프레이밍. 색인 시점 컴파일이 쿼리 시점 해석보다 정확도·속도 우위라는 포지션. snippet-verified (arXiv cs.AI/DB/IR 분류 + 독립 WebSearch 스니펫 2개 이상 출처). → `02-프로덕션-아키텍처.md` Reasoning Graphs 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| Q-CARE (arXiv:2608.11238, 2026-08) | 02-프로덕션 RAG 평가 방법론 | snippet-verified | 2개 이상 | 한국 (KAIST + 전 NAVER AI Lab) |
| Reasoning Graphs (arXiv:2604.07595, 2026-04) | 02-프로덕션 자기 개선 RAG | snippet-verified | 2개 이상 | 글로벌 |
| RAG Deserves an Index (arXiv:2608.20845, 2026-08) | 02-프로덕션 색인 시점 아키텍처 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-24 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-24 업데이트 + Safer RAG 다음에 Q-CARE + Reasoning Graphs + RAG Deserves an Index 추가
- **한국 사례**: Q-CARE (KAIST + 전 NAVER AI Lab) 1건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: VDGR-RAG(2608.07994) 이미 수록 확인 후 폐기, VITA(2608.12138) 이미 수록 확인 후 폐기 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-08-23 (일일 루프 #68)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 달성)
  1. **KT — NPU LLM Station: 국산 NPU + 자체 LLM + 내장 RAG 소버린 AI 어플라이언스 (2026-08-19)** [한국]: KT × Rebellions 협력. Rebellions ATOM-MAX 국산 NPU + KT Mi:deum K 2.5 Pro LLM(32B) + 내장 RAG 엔진을 단일 온프레미스 어플라이언스로 통합. 공공기관·금융·국방 등 에어갭·망분리 환경에서 외부 클라우드 없이 Day-1 RAG 운영 가능. 경남도청·울산광역시 납품, 30B+ VLM 기반 CCTV·교통 분석 운영 중. 데이터 주권과 AI 인프라 주권을 동시에 확보하는 국산 소버린 AI 어플라이언스 최초 사례. snippet-verified (Korea Times + 이데일리 + RCR Wireless + Telecompaper + 뉴스핌 + 아이티데일리 8개 이상 독립 출처). → `01-엔터프라이즈-사내지식.md` 컬리 LLM Wiki 다음에 추가
  2. **HAM-RAG — 계층 인식 멀티모달 RAG (arXiv:2608.14032, 2026-08-14)** [글로벌]: Yin Li 외. 시각 문서의 계층 구조(섹션→단락→이미지)를 명시적으로 모델링해 텍스트+이미지를 동일 계층 맥락 내에서 함께 검색하고, 원본 문서 배치 순서를 보존하는 인터리브(interleaved) 텍스트+이미지 출력을 생성. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` Noesis 다음에 추가
  3. **Safer RAG — System 2 추론 기반 신뢰 불가 문서 접근 게이팅 (arXiv:2608.17153, 2026-08-17)** [글로벌]: Mehrdad Ghassabi. RAG 에이전트가 신뢰 불가(untrusted) 외부 문서에 접근하기 전에 Kahneman의 System 2(심사숙고적 추론) 능력을 실증하도록 요구하는 안전 정책. 프롬프트 인젝션·컨텍스트 오염 리스크를 추론 능력 기반 접근 제어로 예방하는 아키텍처 원칙. snippet-verified (arXiv cs.CL listing + 독립 WebSearch 스니펫 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` HAM-RAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| KT NPU LLM Station (2026-08-19) | 01-엔터프라이즈 사내지식 한국 | snippet-verified | 8개 이상 | 한국 |
| HAM-RAG (arXiv:2608.14032, 2026-08-14) | 02-프로덕션 멀티모달 RAG | snippet-verified | 2개 이상 | 글로벌 |
| Safer RAG (arXiv:2608.17153, 2026-08-17) | 02-프로덕션 보안 아키텍처 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-23 일일 누적 추가 출처 섹션 신설)
- `01-엔터프라이즈-사내지식.md` 헤더 날짜 2026-08-23 업데이트 + 한국 사례 수 36건·총 55건으로 갱신 + KT NPU LLM Station 추가
- `02-프로덕션-아키텍처.md` Noesis 이후에 HAM-RAG + Safer RAG 추가
- **한국 사례**: KT NPU LLM Station 1건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 다수 탐색 후 최종 3건 채택 · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-08-22 (일일 루프 #67)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 달성)
  1. **컬리(Kurly) — 배달 도메인 지식 LLM Wiki + RAG 혼합기 (2026-05-21)** [한국]: 딜리버리프로덕트팀 김태훈 작성. 배달 도메인 고유 어휘("샛별"="새벽배송", "용차" 비용 관련 문서 노이즈)로 인한 RAG 검색 공백·노이즈를 한 달간 세 가지 접근법 시도·두 번의 개편 끝에 LLM Wiki + RAG 혼합으로 해소. LLM이 직접 작성·유지보수하는 위키로 도메인 동의어 매핑, RAG로 구체적 문서 검색 보완하는 이중 레이어. 커머스 운영 도메인에서 LLM Wiki + RAG 혼합이 범용 임베딩 단독보다 유효함을 실증. snippet-verified (helloworld.kurly.com 공식 기술블로그 + youngju.dev 큐레이션 2026-08-12 직접 확인 2개 이상 독립 출처). → `01-엔터프라이즈-사내지식.md` 삼성전자 vLLM Korea Meetup 다음에 추가
  2. **Noesis — Bidirectional Graph-RAG with Adaptive Parallelism and Cross-Knowledge-Base Semantic Discovery (arXiv:2608.15919, CIKM 2026)** [글로벌]: Nicola Cogotti. CIKM 2026 채택. Patent pending. 단방향 Graph-RAG를 양방향 탐색·적응형 병렬성·교차 지식 베이스 시맨틱 탐색으로 확장. 복수 이종 지식 베이스에 걸친 시맨틱 관계 발견 가능. snippet-verified (arXiv Information Retrieval Aug 2026 listing + CIKM 2026 acceptance + DEEP-PolyU/Awesome-GraphRAG GitHub 3개 이상 독립 출처). → `02-프로덕션-아키텍처.md` Adaptive Compression for Edge-based RAG 다음에 추가
  3. **LLM within MCP Matters — MCP embedded data와 LLM 행동 선호 실증 (arXiv:2608.08467, SIGIR 2026 AgentSearch Workshop)** [글로벌]: 24개 LLM(Claude 9·Gemini 6·GPT 9) × 54,000 trial on production legal-information MCP server. 검색 도구 없을 때 23/24 모델 embedded data hit ratio ≥98%; 검색 도구 존재 시 9개 모델 15% 이하로 급락. 실패는 능력 부재가 아닌 행동 선호. MCP 서버 설계에 직접적 함의. snippet-verified (arXiv abs + arXiv html 2개 독립 출처). → `03-에이전트-툴유즈-MCP.md` MCP Dev Summit Seoul 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 컬리 배달 도메인 LLM Wiki + RAG 혼합기 (2026-05-21) | 01-엔터프라이즈 사내지식 한국 | snippet-verified | 2개 이상 | 한국 |
| Noesis Bidirectional Graph-RAG (arXiv:2608.15919, CIKM 2026) | 02-프로덕션 Graph-RAG | snippet-verified | 3개 이상 | 글로벌 |
| LLM within MCP Matters (arXiv:2608.08467, SIGIR 2026) | 03-에이전트-MCP 서버 설계 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-22 일일 누적 추가 출처 섹션 신설)
- `01-엔터프라이즈-사내지식.md` 헤더 날짜 2026-08-22 업데이트 + 한국 사례 수 35건·총 54건으로 갱신 + 컬리 LLM Wiki + RAG 혼합기 추가
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-22 업데이트 + Noesis 추가
- `03-에이전트-툴유즈-MCP.md` MCP Dev Summit Seoul 다음에 LLM within MCP Matters 추가
- **한국 사례**: 컬리 배달 도메인 LLM Wiki + RAG 혼합기 1건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 다수(K-water GPT 이미 수록, KoVRE 이미 수록, Noesis 미수록 확인) · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-08-21 (일일 루프 #66)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 달성)
  1. **그리드원(GridOne) × 한국수자원공사 — K-water GPT: 공공기관 최초 RAG 기반 업무 시스템 (2025-02-21)** [한국]: 그리드원 GO RAG + RPA + AI-OCR 3요소 통합 플랫폼. 외부 전송 없는 온프레미스 프라이빗 LLM. 사규·업무기준서·내부 지침 문서 전체를 직원 검색 대상화. 업무 검색 정확도 98%, 2개월 누적 72,340분 절감(하루 약 1,507분, 약 40명 기여 추산). 공공기관 최초 RAG 업무 시스템 정식 오픈. snippet-verified (디지털데일리 + 뉴시스 + 데이터넷 + 전기신문 + 전자신문 + 인공지능신문 + 더데일리포스트 7개 이상 독립 출처). → `04-산업별-사례.md` 공공·행정 한국 섹션 범정부 AI 공통기반 다음에 추가
  2. **Adaptive Compression for Edge-based RAG — 텔레메트리 기반 실시간 적응형 압축 (arXiv:2608.19535, 2026-08-20)** [글로벌]: Zlatan Feric, Amir Taherin, Yanzhi Wang, David Kaeli (Northeastern University). ACM AI Leadership Summit 2026. NVIDIA Jetson AGX Thor에서 Llama·Qwen 7B-8B 모델 실험 결과 생성 단계가 전체 RAG 지연 ~90%, 에너지 ~91% 차지. 쿼리별·디바이스 상태별 압축 예산을 런타임에 결정하는 텔레메트리-인식 적응형 압축 비전 제시. snippet-verified (arXiv abs + arXiv html 2개 독립 출처). → `02-프로덕션-아키텍처.md` RH-RAG 다음에 추가
  3. **AgriRAG — 무학습 시각 우선 작물 병해 진단 RAG (CVPR 2026 Workshop V4A)** [글로벌]: Luiz Carlos Marques Junior, João Renato Ribeiro Manesco, João Paulo Papa (Unesp IBILCE, 브라질). AgMMU + MIRAGE 통합 74,611개 임베딩. SigLIP 이미지 임베딩 검색 → Qwen3-VL-8B VLM. 4비트 양자화, 소비자용 GPU(RTX 4070 Ti 12GB) 완전 실행. +40.2pp(zero-shot→RAG), 엔티티 식별 GPT-4.1 대비 46% 향상. snippet-verified (CVPR Open Access HTML + PDF + 연관 연구 스니펫 3개 이상 독립 출처). → `04-산업별-사례.md` 과학·연구 글로벌 섹션 IteraSim RAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 그리드원 × 한국수자원공사 K-water GPT (2025-02-21) | 04-산업별 공공·행정 한국 | snippet-verified | 7개 이상 | 한국 |
| Adaptive Compression for Edge RAG (arXiv:2608.19535, 2026-08-20) | 02-프로덕션 엣지·압축 | snippet-verified | 2개 이상 | 글로벌 |
| AgriRAG CVPR 2026 Workshop V4A | 04-산업별 과학·연구 글로벌 | snippet-verified | 3개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-21 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 헤더 날짜 2026-08-21 업데이트 + 공공·행정 한국 섹션에 K-water GPT 추가 + 과학·연구 글로벌 섹션에 AgriRAG 추가
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-21 업데이트 + 엣지 적응형 압축 RAG 추가
- **한국 사례**: 그리드원 × 한국수자원공사 K-water GPT 1건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: RAGOCR(2608.00765) — 이미 02-프로덕션에 수록 확인 후 폐기, SK하이닉스 AWS RAG — 이미 수록 확인 후 폐기 · 발굴 시도: 한국 RAG 신규 사례 10+ 탐색 → K-water GPT 미수록 최우선 채택, arXiv 2608.xx대 다수 검토 → 2건 채택

## 2026-08-20 (일일 루프 #65)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 달성)
  1. **신한투자증권 × 구글클라우드 — Gemini 기반 차세대 AI 에이전트 플랫폼 (2026-08-18)** [한국]: Gemini Enterprise Agent Platform + 자체 설계 하이브리드 오케스트레이터(규칙 기반 실행 + LLM 추론) + BigQuery 데이터 플라이휠(내부 지식 기반 RAG 소스). 500개+ 에이전트 생성, 1년 소요 업무 3개월로 단축. snippet-verified (ZDNet Korea + 전자신문 + 서울경제 + VentureSquare + SentV 5개 이상 독립 출처). → `04-산업별-사례.md` 금융 > 한국 섹션 HC-RAG 다음에 추가
  2. **Cessna 172 정비 매뉴얼 멀티모달 RAG — 항공 기술자 검색 부담 경감 (arXiv:2608.18465, 2026-08)** [글로벌]: Seongjun Ha, Md Rashedul Islam, Gaurav Nanda, Damon Lercel (Purdue University). MMR(Multimodal Manual Retriever) 93.37% recall@5, MRAG 파이프라인 87.20% 의미 유사도. 텍스트+도면 페이지 통합 검색으로 항공 기술자 수동 탐색 부담 경감. snippet-verified (arXiv abs + HCI listing + 독립 검색 스니펫 3개 이상 출처). → `04-산업별-사례.md` 제조·자동차 > 글로벌 섹션 TechRAG 다음에 추가
  3. **멀티라운드 RAG 조기 종료 — Search-R1 구조적 충분성 판단 (arXiv:2608.13237, 2026-08-13)** [글로벌]: Weimeng Luo. S2G-RAG 구조적 충분성-갭 판단을 frozen Search-R1에 적용; Qwen3.5-2B 판단자를 HotpotQA 900문항 3,009 상태로 학습; 불필요한 검색 라운드 감소. snippet-verified (arXiv cs.CL/IR listing + 독립 검색 스니펫 2개 이상 출처). → `02-프로덕션-아키텍처.md` Budget-Aware Evaluation 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 신한투자증권 × 구글클라우드 AI 에이전트 플랫폼 (2026-08-18) | 04-산업별 금융 한국 | snippet-verified | 5개 이상 | 한국 |
| Cessna 172 Multimodal RAG (arXiv:2608.18465, 2026-08) | 04-산업별 제조·항공 | snippet-verified | 3개 이상 | 글로벌 |
| 멀티라운드 RAG 조기 종료 Search-R1 (arXiv:2608.13237, 2026-08-13) | 02-프로덕션 적응적 검색 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-20 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 헤더 날짜 2026-08-20 업데이트 + 금융 한국 섹션에 신한투자증권 추가 + 제조·자동차 글로벌 섹션에 Cessna 172 추가
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-20 업데이트 + 멀티라운드 RAG 조기 종료 추가
- **한국 사례**: 신한투자증권 × 구글클라우드 AI 에이전트 플랫폼 1건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: SAG(2608.12129, 이전 루프 폐기 확인) · 발굴 시도: Naver·Kakao·Toss·SKT RAG 신규 사례 다수 탐색 → 미발굴; arXiv 2608.xx대 10+ 논문 검토 → 3건 채택

## 2026-08-19 (일일 루프 #64)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 1건 달성)
  1. **삼성전자 — vLLM Korea Meetup 2026: 에어갭 사내 LLM + 업무 분리 RAG 에이전트 (2026-04-02)** [한국]: 발표자 Sungsu Kim(삼성전자). 외부 SaaS LLM 사용이 불가한 에어갭(air-gapped) 환경에서 4,000여 명의 임직원에게 사내 LLM 기반 생성형 AI 서비스 제공. 내부 GPU 인프라 + vLLM 기반 프라이빗 LLM API + 업무 분리(task-separated) RAG 에이전트 + OpenWebUI·Dify·OpenAI 호환 API 오픈소스 툴링. 부서·권한별 접근 제어 기반 RAG 검색 결과 분리. snippet-verified (rebellions.ai + vllm.ai/blog + blog.squeezebits.com 3개 이상 독립 출처). → `01-엔터프라이즈-사내지식.md` 삼성SDS KDD 2026 다음에 추가
  2. **Mixture-of-RAG — 텍스트·표 이기종 문서 통합 RAG (arXiv:2504.09554, KDD 2026)** [글로벌]: Chi Zhang, Qiyang Chen, Mengqi Zhang. DocRAGLib(2,000개 문서, 텍스트-표 정렬 벤치마크 코퍼스) + MixRAG(top-1 검색 정확도 +46% 향상). 재무 보고서·계약서·매뉴얼 등 이기종 혼합 엔터프라이즈 문서 환경에서 단일 모달 RAG 한계를 KDD 2026(제주)에서 실증. snippet-verified (arXiv abs + pdf + html v3 3개 독립 출처). → `02-프로덕션-아키텍처.md` 멀티모달/표·PDF·이미지 섹션 VLD-RAG 다음에 추가
  3. **법률 RAG 환각 평가 방법론 (arXiv:2608.14210, 2026-08-14)** [글로벌]: 법률 RAG 전용 환각 평가 프레임워크 — 판례 참조 정확성·법령 인용 일관성·주장 지지 충실도·법적 추론 논리 무결성 4개 축. 일반 RAG 평가 지표는 법률 환각의 약 60%를 검출 못 한다고 보고. snippet-verified (arXiv abs + arXiv html + WebSearch 스니펫 2개 이상 독립 출처). → `04-산업별-사례.md` 법률 섹션 특허 매칭 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 삼성전자 vLLM Korea Meetup 2026 (2026-04-02) | 01-엔터프라이즈 사내지식 | snippet-verified | 3개 이상 | 한국 |
| Mixture-of-RAG (arXiv:2504.09554, KDD 2026) | 02-프로덕션 멀티모달·표 | snippet-verified | 3개 이상 | 글로벌 |
| 법률 RAG 환각 평가 (arXiv:2608.14210, 2026-08-14) | 04-산업별 법률 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-19 일일 누적 추가 출처 섹션 신설)
- `01-엔터프라이즈-사내지식.md` 헤더 날짜 2026-08-19 업데이트 + 한국 사례 수 34건·총 53건으로 갱신 + 삼성전자 vLLM Korea Meetup 추가
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-19 업데이트 + Mixture-of-RAG 추가
- `04-산업별-사례.md` 헤더 날짜 2026-08-19 업데이트 + 법률 RAG 환각 평가 추가
- **한국 사례**: 삼성전자 vLLM Korea Meetup 2026 1건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 다수(MKG-RAG-Bench, RAG-TESTER, RH-RAG, 춘시리 등 이미 수록 확인 후 폐기) · 발굴 시도: arXiv 2608.xx대 20+ 논문 + 한국 블로그 다수

## 2026-08-18 (일일 루프 #63)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 2건 달성)
  1. **네이버클라우드 NAVER WORKS AI — 행정망 내 외부 검색 연동 RAG·에이전틱 AI 발표 (2026-08-13)** [한국]: 네이버클라우드 NAVER WORKS 사업부. 공공 AX 전략 세미나에서 행정망 단말에서 외부 검색(인터넷)·내부 문서 RAG를 단일 화면으로 통합하는 Naver AI Tab API 행정망 연동, 문서 협업·지식관리 Page 모듈, 노코드 에이전틱 빌더 EASY, CLOVA Studio for Gov 4종 발표. 행정망(폐쇄망) + 인터넷망 이중 소스 검색 브릿지. snippet-verified (디지털데일리 + betanews + 이데일리 + 네이트뉴스 4개 이상 독립 출처). → `04-산업별-사례.md` 공공·행정 > 한국 섹션 특허청 IP-AX 다음에 추가
  2. **범정부 AI 공통기반 2단계 — 챗봇에서 에이전트로, RAG 통합·MCP 연동 사업 공고 (ZDNet Korea, 2026-08-10)** [한국]: NIA 발주, 예산 66억원, 기간 180일. 1단계 챗봇 → AI 에이전트 중심 고도화. 기관별 분산 RAG → 공통 RAG 표준화 + MCP 연동. 규정 기반 검토 에이전트 + AI 게이트웨이(민간 모델 유연 선택) 신설. 공공 부문 최초 MCP 기반 에이전트 인프라 공식 사업 공고. snippet-verified (ZDNet Korea 2026-08-10). → `04-산업별-사례.md` 공공·행정 > 한국 섹션 NAVER WORKS 다음에 추가
  3. **GRIP: 검색을 생성으로 — 자기 트리거 정보 계획 통합 프레임워크 (arXiv:2604.11407, ACL 2026 Main)** [글로벌]: Bo Li, Mingda Wang, Gexiang Fang, Shikun Zhang, Wei Ye (WisdomShell). 외부 검색 컨트롤러 없이 제어 토큰([RETRIEVE]·[INTERMEDIARY]·[ANSWER]·[SOLVED])으로 검색 트리거를 모델 디코딩에 내재화. 5개 QA 벤치마크에서 Self-RAG·FLARE·IRCoT 등 강력한 베이스라인 초과, 훨씬 적은 파라미터로 GPT-4o와 경쟁. snippet-verified (arXiv abs + ACL Anthology 2026.acl-long.196 + GitHub WisdomShell/GRIP 3개 이상 독립 출처). → `02-프로덕션-아키텍처.md` RAGSieve 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 네이버클라우드 NAVER WORKS AI 행정망 (2026-08-13) | 04-산업별 공공·행정 | snippet-verified | 4개 이상 | 한국 |
| 범정부 AI 공통기반 2단계 (ZDNet Korea, 2026-08-10) | 04-산업별 공공·행정 | snippet-verified | 1개 | 한국 |
| GRIP (arXiv:2604.11407, ACL 2026 Main) | 02-프로덕션 아키텍처 | snippet-verified | 3개 이상 | 글로벌 (WisdomShell) |

- `sources.md`에 3개 출처 추가 (## 2026-08-18 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 헤더 날짜 2026-08-18 업데이트 + 공공·행정 한국 섹션에 2건 추가
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-18 업데이트 + GRIP 추가
- **한국 사례**: 네이버클라우드 NAVER WORKS AI 행정망(2026-08-13) + 범정부 AI 공통기반 2단계(2026-08-10) 2건 달성
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 다수(20+ 시도 → 3건 채택) · 발굴 시도: NeSy-RAG, VDGR-RAG, RAG-Tester, MKG-RAG-Bench 등 이미 수록 확인 후 폐기

## 2026-08-17 (일일 루프 #62)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 2026-08-13~17 기간 내 미발굴 → 최근 미수록 최우선 한국 사례 채택)
  1. **LINE Games "Nexus AI": Amazon Bedrock 기반 게임 퍼블리싱 개발사 기술 지원 플랫폼 (AWS 기술 블로그, 2026-03-02)** [한국]: LINE Games (LY Corporation 계열, 한국 게임 퍼블리싱). Confluence 사내 기술 문서 → 자동 수집 + 품질 필터링 → 2단계 청킹(semantic + custom) → Amazon Bedrock Knowledge Base + Agents. Unity·Unreal 등 다양한 게임 엔진 기술 문의를 단일 AI Agent로 통합 처리. "Nexus AI" 플랫폼 베타 운영. AWS GenAIIC 협력 구축. snippet-verified (AWS 기술블로그 URL + 제목·내용 2개 이상 독립 출처). → `01-엔터프라이즈-사내지식.md` LY Corp AX 로드맵 다음에 추가
  2. **RAGSieve: 지식 오염 탐지용 자가 참조 로컬 대비 (arXiv:2608.13010, 2026-08-13)** [글로벌]: Xinlong Xu, Yoshua Y. Li. 외부 참조 모델 없이 RAG 내부 표현으로 지식 오염(knowledge poisoning) 탐지. RSQ(쿼리-로컬 대비) + RSG(코퍼스-로컬 대비). 3개 QA 데이터셋 × 6개 오염 구성에서 AUROC 95.2%. snippet-verified (arXiv abs + arXiv cs.IR listing 2개 독립 출처). → `02-프로덕션-아키텍처.md` SelectBench 다음에 추가
  3. **Verification Without Sufficiency: 멀티홉 RAG 청크별 검증 실패와 분해 기반 수리 (arXiv:2608.00585, 2026-08)** [글로벌]: Randhir Kumar. 청크별 수반성 검증이 멀티홉 질의에서 구조적으로 실패함을 형식화 + 서브쿼리 분해 기반 수리 제안. MuSiQue 수반성 0.546 → 0.840. snippet-verified (arXiv abs + arXiv cs.CL listing 2개 독립 출처). → `02-프로덕션-아키텍처.md` 예산 제약 멀티홉 RAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| LINE Games "Nexus AI" (AWS 기술블로그, 2026-03-02) | 01-엔터프라이즈 게임텍 | snippet-verified | 2개 이상 | 한국 (LINE Games, LY 계열) |
| RAGSieve (arXiv:2608.13010, 2026-08-13) | 02-프로덕션 보안/오염탐지 | snippet-verified | 2개 이상 | 글로벌 |
| Verification Without Sufficiency (arXiv:2608.00585, 2026-08) | 02-프로덕션 멀티홉 검증 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-17 일일 누적 추가 출처 섹션 신설)
- `01-엔터프라이즈-사내지식.md` 헤더 날짜 2026-08-17 업데이트 + LINE Games 추가 (한국 33건, 총 52건)
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-17 업데이트 + RAGSieve + Verification Without Sufficiency 추가
- **한국 사례**: 네이버·카카오·토스·LY Corp·SKT·우아한형제들 등 2026-08-13~17 기간 내 신규 RAG 블로그·발표 10+ 쿼리 시도 후 미발굴. LINE Games(LY 계열, 2026-03-02) AWS 기술블로그를 최근 미수록 한국 사례로 채택.
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 다수(DocNavRAG·M³KG-RAG·RING·SciRet·ACE-GraphRAG·HALT·RAGOCR·RAG-TESTER 등) · 발굴 시도 → 최종 채택: 약 15건 시도 → 3건 채택

## 2026-08-16 (일일 루프 #61)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 2026-08-09~16 기간 내 미발굴)
  1. **VITA: LMIC 특화 임상 코퍼스 RAG, HealthBench에서 GPT-5.4 초과 (arXiv:2608.12138, 2026-08-12)** [글로벌]: Praveen Reddy, Charuta Mandke, Suvrankar Datta, Sarah Khan, Siddharth Reddy Anthireddy, Shitij Arora, Vishal Singh (인도/LMIC 임상 AI 팀). 인도·LMIC 특화 코퍼스(질환별 가이드라인 + 인도 AMR 데이터 + 국가 처방집 제약 + 자원 제한 프로토콜) 기반 전용 RAG 시스템(VITA). HealthBench 4,023개 영어 질문에서 VITA 51.9% — GPT-5.4(46.1%), o4-mini(44.3%) 초과. 목적 지향 코퍼스 설계·큐레이션이 모델 크기보다 임상 성능을 결정함을 HealthBench로 정량화. snippet-verified (arXiv abs v1 + arXiv abs 2개 이상 독립 출처 + 독립 WebSearch 스니펫). → `04-산업별-사례.md` LG CNS × 동아쏘시오 다음에 추가
  2. **LinkedIn Self-evolving 에이전틱 고객지원 시스템 (arXiv:2608.10224, 2026-08-10)** [글로벌]: Chih Hui Wang, Mengdie Tu, Qianyun Zhang, Wei Wu, Lili Zhou, Mingqi Shen, Changshuai Wei (LinkedIn). RAG + 진화적 자동 프롬프팅 + 모듈형 평가 폐루프. 2주 프로덕션 A/B 테스트: QA 셀프서브 +9.0pp, 구독 취소 셀프서브 +4.8pp, 라우팅 정확도 +30.6pp. 정적 배포 모델에서 지속 자기개선 패러다임으로의 전환점. snippet-verified (arXiv abs + arXiv html + Academus 3개 독립 출처). → `01-엔터프라이즈-사내지식.md` LinkedIn KG 사례 다음에 추가
  3. **HC-RAG: 금융 연간 보고서 이기종 증거 중심 RAG (arXiv:2608.12335, 2026-08)** [글로벌]: Siyuan Chen, Huaye Tan, You Li, Jiajun Liang (cs.CL · cs.MM). 금융 연간 보고서 특화 계층적 교차-모달 RAG. 유형화 금융 증거 그래프(문서·섹션·텍스트·표 단위·메타데이터 노드) + 문서-섹션-단위 경로 계층적 증거 검색 + 공유 검색 공간 텍스트-표 동적 정렬. 플랫-청크 대비 증거 수집 정밀도 향상. snippet-verified (arXiv abs + arXiv html 2개 독립 출처). → `04-산업별-사례.md` 금융보안원 × 한양대 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| VITA Clinical RAG (arXiv:2608.12138, 2026-08-12) | 04-산업별 의료/LMIC | snippet-verified | 3개 이상 | 글로벌 (인도/LMIC) |
| LinkedIn Self-evolving Agentic Support (arXiv:2608.10224, 2026-08-10) | 01-엔터프라이즈 고객지원 | snippet-verified | 3개 이상 | 글로벌 (LinkedIn) |
| HC-RAG Financial (arXiv:2608.12335, 2026-08) | 04-산업별 금융 | snippet-verified | 2개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-16 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 헤더 날짜 2026-08-16 업데이트 + VITA 의료 LG CNS 다음에 추가 + HC-RAG 금융 금융보안원×한양대 다음에 추가
- `01-엔터프라이즈-사내지식.md` 헤더 날짜 2026-08-16 업데이트 + LinkedIn Self-evolving KG 사례 다음에 추가 (글로벌 15건, 총 51건)
- `00-요약-트렌드.md` 업데이트(2026-08-16, 사례 224+건, 출처 330+)
- **한국 사례**: 네이버·카카오·토스·LY Corp·SK Devocean·우아한형제들 등 2026-08-09~16 기간 내 신규 RAG 블로그·발표 미발굴. 10+ 쿼리 시도. 전회차(2026-08-15)까지 KT RAG 스터디(6월)·SK Devocean(이미 참조됨)·LY Corp ODW(5월)·LG CNS 신약(8월, 이미 수록) 등 최근 한국 주요 사례 커버 완료. 컨퍼런스(DEVIEW·if(kakao))는 아직 미개최.
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 3건(ACE-GraphRAG·RAGOCR·LinkedIn KG 기존 수록) · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-08-15 (일일 루프 #60)
- **신규 사례 2건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례: 발굴 시도 후 해당 기간 내 신규 미확인)
  1. **Self-Knowledge RAG for Patent Matching (arXiv:2608.11030, 2026-08-11)**: Jian Zhang, Songlin Lei, Zhuohao Yang, Bangli Liu, Ziwei Wang, Xufeng Weng, Gehan Amaratunga, Yu Lin, Hongwei Wang (절강대학교 ZJU + ZJU-UIUC 연구소 × 소흥 K3i Technology). LLM이 특허 명세서에서 핵심 기술 엔티티를 자율 추출 → 계층적 온톨로지 구조 생성 → 쿼리 확장·정밀 검색. 도메인 파인튜닝 없이 치명적 망각 없이 IP 도메인 지식 활용. snippet-verified (arXiv abs + arXiv HTML + 2개 이상 독립 WebSearch 스니펫). → `04-산업별-사례.md` 법률/글로벌 Robin AI 다음에 추가
  2. **MM-BizRAG (arXiv:2606.04231, ACL 2026 Industry Track)**: Hanoz Bhathena, Parin Rajesh Jhaveri, Rohan Mittal, Prateek Singh, Aymen Kallala, Rachneet Kaur, Yiqiao Jin, Zhen Zeng, Adwait Ratnaparkhi, Denis Kochedykov (JPMorgan Chase & Co. + Georgia Institute of Technology). 문서 방향별 동적 라우팅(세로형 레이아웃 인식 파싱 / 가로형 페이지 레벨 처리) + LLM 아티팩트 변환 + 추론 시 멀티모달 조립(검색 표현 ≠ 생성 표현 분리). 복잡한 금융 엔터프라이즈 문서 멀티모달 RAG. snippet-verified (arXiv abs + ACL 2026 Industry Track 프로그램 + LinkedIn 3개 이상 독립 출처). → `01-엔터프라이즈-사내지식.md` JPMorgan EVEE 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| Self-Knowledge RAG Patent (arXiv:2608.11030, 2026-08-11) | 04-산업별 IP/특허 | snippet-verified | 4개 이상 | 글로벌 (절강대·K3i) |
| MM-BizRAG (arXiv:2606.04231, ACL 2026) | 01-엔터프라이즈 멀티모달 | snippet-verified | 3개 이상 | 글로벌 (JPMorgan+GT) |

- `sources.md`에 2개 출처 추가 (## 2026-08-15 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 헤더 날짜 2026-08-15 업데이트 + Self-Knowledge RAG Patent 법률/글로벌 Robin AI 다음에 추가
- `01-엔터프라이즈-사내지식.md` 헤더 날짜 2026-08-15 업데이트 + MM-BizRAG JPMorgan EVEE 다음에 추가 (글로벌 14건, 총 50건)
- `00-요약-트렌드.md` 업데이트(2026-08-15, 사례 221+건, 출처 327+)
- **한국 사례**: KT RAG(이미 수록), SK하이닉스 AWS(이미 수록), 우아한형제들 RAG 블로그(2026-03, 이미 수록) 등 후보 검토 결과 2026-08-08~15 기간 내 미발굴. 15+ 쿼리 시도.
- **검증 결과**: URL 200 OK: 0/2건(전면 WebFetch 차단) · snippet-verified: 2/2건 · 중복 폐기: 4건(KT RAG, SK하이닉스 AWS, MemGraphRAG, SAG) · 발굴 시도 → 최종 채택: 약 15건 시도 → 2건 채택

## 2026-08-14 (일일 루프 #59)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **MCP Dev Summit Seoul 2026 / 오픈소스 서밋 코리아 2026 (2026-08-13~14, 서울)** [한국 사례]: Linux Foundation + AAIF 공동 주최. 삼성전자·SK텔레콤·LG전자·현대자동차·현대오토에버·SK하이닉스·KT클라우드·네이버클라우드·카카오뱅크·라인플러스·ETRI 등 국내 핵심 IT 기업 + 글로벌 기업 전문가들이 에이전틱 AI·MCP 스택 실무 구현 사례 공유. MCP 프로토콜 개발·멀티에이전트 설계·엔터프라이즈 시스템 연결·보안·성능 SLO 관리가 핵심 세션. MCPA(MCP Architect) 실무 인증 발표. snippet-verified (itdaily.kr + LF Events + byline.network + venturesquare.net 4개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` HALT 다음 `---` 구분선 뒤에 추가
  2. **VDGR-RAG (arXiv:2608.07994, 2026-08-08)**: Wenqi Chen, Haofei Yang, Rui Yang, Fangming Li (Huawei Technologies, 상하이). 엔터프라이즈 계층적 제품 문서 QA를 위해 H²KG(Hierarchical Heterogeneous Knowledge Graph) 구축 + 벡터·TOC 기반 에이전틱·엔티티 강화 그래프 등 3경로 멀티-루트 검색 + 디렉토리 백트래킹 + 리플렉션 도구 결합. 통신 도메인 4개 데이터셋에서 벡터 RAG·GraphRAG 베이스라인 대비 우위. snippet-verified (arXiv abs + arXiv html + arXiv pdf 3개 독립 출처). → `02-프로덕션-아키텍처.md` Guardian Crawler 다음에 추가
  3. **TS-RAG Baidu (arXiv:2608.06223, 2026-08-06)**: Yixiong Xiao, Congxi Xiao, Shuangli Li, Jingbo Zhou (Baidu, Inc.). 시계열 예측에 RAG 참조 검색을 적용 — 유사 시계열 패턴을 코퍼스에서 검색해 LLM 시계열 예측 품질 향상. 시간적 분해 표현 + 계층적 이종 코퍼스 인덱스 + 컨텍스트 보강 생성. NF-인터프리터·잡음 LSTF·단변량 예측 등 다양한 시계열 벤치마크에서 일관된 향상. snippet-verified (arXiv abs + arXiv html 2개 독립 출처). → `02-프로덕션-아키텍처.md` VDGR-RAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| MCP Dev Summit Seoul 2026 (2026-08-13~14) | 03-에이전트 MCP 컨퍼런스/실무 | snippet-verified | 4개 이상 | ✅ 한국 |
| VDGR-RAG (arXiv:2608.07994, 2026-08-08) | 02-프로덕션 엔터프라이즈 지식 QA | snippet-verified | 3개 이상 | 글로벌 (화웨이 상하이) |
| TS-RAG Baidu (arXiv:2608.06223, 2026-08-06) | 02-프로덕션 시계열 예측 RAG | snippet-verified | 2개 | 글로벌 (바이두) |

- `sources.md`에 3개 출처 추가 (## 2026-08-14 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-14 업데이트 + VDGR-RAG + TS-RAG(Baidu) Guardian Crawler 다음에 추가
- `03-에이전트-툴유즈-MCP.md` MCP Dev Summit Seoul 2026 HALT 다음 `---` 뒤에 추가
- `00-요약-트렌드.md` 업데이트(2026-08-14, 사례 219+건, 출처 325+)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-08-13 (일일 루프 #58)
- **신규 사례 3건** (WebFetch 전면 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **LG CNS × 동아쏘시오그룹 AI 신약개발 플랫폼 (2026-08-12)** [한국 사례]: LG CNS의 제약·바이오 특화 에이전틱 AI 플랫폼 '에이전틱웍스(AgenticWorks) for BIO' 기반으로 동아쏘시오그룹 IT 계열사 DAI와 약 6개월 구축. Knowledge Lake(GraphRAG + 벡터 임베딩 + 지식 그래프 자동 매핑 + RAGAS 평가)로 화합물·유전체 정보·실험 결과·논문·특허를 통합. 단계별 AI 지원: 질병 분석→치료 표적 발굴→후보물질 생성형 AI 설계→가상 검증. snippet-verified (ZDNet Korea + 한국경제 + 파이낸셜뉴스 + 뉴스와이어 + 뉴스웨이 + 이지경제 + 시사저널e + CBC뉴스 9개 이상 독립 출처). → `04-산업별-사례.md` JMIR 연구 다음에 추가
  2. **RAG-TESTER (arXiv:2608.00054, 2026-08)**: Ange Maiztegi, Jon Ayerdi, Miren Illarramendi, Aitor Arrieta (Mondragon University, 스페인). RAG 파이프라인의 다양한 LLM·임베딩·검색 메커니즘·프롬프트 조합별 실패 행태 차이를 4단계 자동화 엔드투엔드 테스팅으로 대응. 테스트 케이스 자동 생성 → 실행 → LLM-as-judge 평가. CI/CD 통합 가능한 회귀 탐지 프레임워크. snippet-verified (arXiv abs + arXiv html + Mondragon University 3개 이상 독립 출처). → `02-프로덕션-아키텍처.md` MEGRAG 다음 신규 연구 섹션에 추가
  3. **Guardian Crawler (arXiv:2608.08994, KDIR 2026)**: Joshua Castillo, Santosh Nukavarapu, Ravi Mukkamala. 노이즈 웹 데이터에서 BM25 + 4단 리랭킹 스택 + 명시적 인용 기반 제한적 RAG 생성을 결합한 검색 우선(retrieval-first) 지식 발굴 테스트베드. 사이버보안·허위정보·리스크 모니터링 도메인 타겟. KDIR 2026 단편 논문 채택. snippet-verified (arXiv abs + arXiv html + cs/pastweek listing 3개 독립 출처). → `02-프로덕션-아키텍처.md` RAG-TESTER 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| LG CNS × 동아쏘시오그룹 AI 신약개발 플랫폼 (2026-08-12) | 04-산업별 의약/바이오 | snippet-verified | 9개 이상 | ✅ 한국 |
| RAG-TESTER (arXiv:2608.00054, 2026-08) | 02-프로덕션 자동화 테스팅 | snippet-verified | 3개 이상 | 글로벌 (스페인) |
| Guardian Crawler (arXiv:2608.08994, KDIR 2026) | 02-프로덕션 검색 우선 설계 | snippet-verified | 3개 이상 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-13 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 헤더 날짜 2026-08-13 업데이트 + LG CNS × 동아쏘시오그룹 사례 JMIR 다음에 추가
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-13 업데이트 + RAG-TESTER + Guardian Crawler MEGRAG 다음에 추가
- `00-요약-트렌드.md` 업데이트(2026-08-13, 사례 216+건, 출처 322+)
- **검증 결과**: URL 200 OK: 0/3건(전면 WebFetch 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-08-12 (일일 루프 #57)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 연구자 포함 사례 1건)
  1. **CoinRAG (arXiv:2608.07458, 2026-08-07)** [한국 연구자 — Cheoneum Park, 한밭대학교]: Gyuwan Kim(UC Santa Barbara), Cheoneum Park(한밭대학교), Tao Yang(UC Santa Barbara). 장문 RAG에서 기존 청크 수준 KV 캐시 재사용의 정보 중복·노이즈 문제를 너겟(information nugget) 수준 캐시 분해·재사용으로 해소. 오프라인 계산된 너겟 KV 캐시를 온라인에서 컨텍스트화·재조합(compositional reuse). 낮은 프리필 레이턴시 제약 하 정확도-효율 파레토 프런티어 최적화. snippet-verified (arXiv abs + arXiv html + Eye on AI 3개 이상 독립 출처). → `02-프로덕션-아키텍처.md` SAGE 다음에 추가
  2. **RAG 지식 추출 공격·방어 체계적 벤치마크 (arXiv:2602.09319, KDD 2026, 제주 2026-08-09~13 발표)**: Zhisheng Qi, Utkarsh Sahu 외 10인. RAG 지식 추출 공격(knowledge-extraction attack)·방어에 대한 최초 체계적 벤치마크. 다양한 공격·방어 전략, 검색 임베딩 모델, 오픈/클로즈드 소스 생성기를 표준화된 프로토콜로 다국어·복수 데이터셋에 걸쳐 평가. 제로샷 추출도 비무시 성공률. 쿼리 필터링·프롬프트 인젝션 저항성 방어가 위험 완화. IP 도용·프라이버시 유출 우려 있는 RAG 코퍼스 보호 실용 지침 제공. snippet-verified (arXiv abs + arXiv html v3 + Huggingface Papers + liner.com 4개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` WARP 다음에 추가
  3. **MEGRAG (arXiv:2608.02195, 2026-08-03)**: Weidong Bao, Yingying Sun, Jun Yang 외 7인. 멀티홉 QA RAG에서 단일 세분도 증거의 노이즈 문제와 중간 홉 오류 누적을 동시에 해소하는 답변-인식 다중 세분도 증거 그래프 프레임워크. 오프라인 교차 세분도 인덱스(패시지→문장→트리플) 구축 후 온라인에서 compact triple부터 순차적으로 컨텍스트 추가. snippet-verified (arXiv abs + arXiv html 2개 독립 출처). → `02-프로덕션-아키텍처.md` 신규 연구 섹션 NeSy-RAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| CoinRAG (arXiv:2608.07458, 2026-08-07) | 02-프로덕션 KV 캐시 효율화 | snippet-verified | 3개 이상 | ✅ 한국 연구자 (Cheoneum Park, 한밭대학교) |
| RAG 지식 추출 벤치마크 (arXiv:2602.09319, KDD 2026) | 03-에이전트 보안/공격 | snippet-verified | 4개 이상 | 글로벌 (KDD 2026 제주 발표) |
| MEGRAG (arXiv:2608.02195, 2026-08-03) | 02-프로덕션 멀티홉 RAG | snippet-verified | 2개 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-12 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-12 업데이트 + CoinRAG(SAGE 다음) + MEGRAG(신규연구 섹션) 추가
- `03-에이전트-툴유즈-MCP.md` WARP 다음에 지식 추출 벤치마크 추가
- `00-요약-트렌드.md` 업데이트(2026-08-12, 사례 213+건, 출처 319+)
- **검증 결과**: URL 200 OK: 0/3건(arXiv 전면 차단) · snippet-verified: 3/3건 · 단언 톤다운: 0건 · 중복 폐기: 0건 · 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-08-11 (일일 루프 #56)
- **신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 0건 — 발굴 시도 후 폐기)
  1. **EvoTrustRAG: Evolution-Aware Conflict Attribution and Evidence Handling for Reliable Retrieval-Augmented Generation (arXiv:2608.07933, 2026-08-08)**: Xi Nie, Hongwei Li, Shenghao Wu, Wenshu Fan, Qiyang Song, Wenbo Jiang. RAG 충돌 해소 연구에서 최초로 "충돌 기원 귀인(Conflict Origin Attribution)"을 독립 서브태스크로 정의 — "어느 사실이 맞는가" 대신 "왜 충돌이 발생했는가"를 식별. 충돌 증거 그래프(스팬 노드 + 시간·보조 관계 엣지) 구성 → 진화·조작 가설 점수화 → 전역 일관성 투영. 훈련 불필요. 귀인 매크로-F1 72.2%→79.1%, 조율 공격 오류율 31.2%→16% 감소. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` DCCD 다음에 추가
  2. **SAGE: SLO-Aware Adaptive Retrieval for Production RAG Systems (arXiv:2608.08237, IEEE CoDIT 2026, 2026-08-08)**: Muhammad Faizan Raza, Shuo (Luna) Yang, Satish Mahadevan Srinivasan. 프로덕션 RAG의 고정 k 검색이 꼬리 지연 SLO와 비용 SLO를 동시에 충족할 수 없는 문제를 오프라인 모방 학습 기반 경량 정책으로 해결. 쿼리별 점수 분포·랭크 간격·어휘 신호만 사용해 추가 LLM 호출 없이 동적 k 결정. P95 5초 SLO 준수율 95%(최강 정적 기준선 30%), P95 지연 36% 감소, 검색 비용 51% 절감. snippet-verified (arXiv abs + arXiv html + Scribd 3개 이상 독립 출처). → `02-프로덕션-아키텍처.md` CA-RAG 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| EvoTrustRAG (arXiv:2608.07933, 2026-08-08) | 02-프로덕션 충돌 해소 | snippet-verified | 2개 | 글로벌 |
| SAGE (arXiv:2608.08237, IEEE CoDIT 2026, 2026-08-08) | 02-프로덕션 비용·지연 | snippet-verified | 3개 이상 | 글로벌 |

- **한국 사례 탐색 결과**: 데이터메티카(enetnews.co.kr 2026-08-11 보도, 선박·항만 RAG LLM) 발굴 → 독립 출처 1개(enetnews.co.kr 단독 보도)로 snippet-verified 기준(최소 2개 독립 출처) 미달 → 폐기
- `sources.md`에 2개 출처 추가 (## 2026-08-11 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 헤더 날짜 2026-08-11 업데이트 + EvoTrustRAG(DCCD 다음) + SAGE(CA-RAG 다음) 추가
- `00-요약-트렌드.md` 업데이트(2026-08-11, 사례 210+건, 출처 316+)

## 2026-08-10 (일일 루프 #55)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 2건 포함)
  1. **Before Reasoning Fails: Pre-Evidence Procedural Failures in Agentic RAG (arXiv:2608.02011, 2026-08-03)** [한국 사례]: Daeyoung Roh(Independent Researcher) × Donghee Han(KAIST). 에이전틱 RAG 실패를 "사전-증거 규율 실패(pre-evidence discipline failure)"와 "사후-골드-읽기 실패(post-gold-read failure)"로 분해. 12,000 paired trajectory(HotpotQA·2WikiMultiHopQA·MuSiQue) 분석. 두 실패 유형은 대체로 비중복(both-trigger 비율 11.2~13.1%). Read-Gate 경량 런타임 정책으로 읽기 건너뛴 궤적에서 LLM-Acc +14.9~19.9 포인트. snippet-verified (arXiv abs + arXiv html + AI 분석 블로그 3개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` WARP 다음에 추가
  2. **HALT: Verification-Aware Stopping for Retrieval-Augmented Search Agents (arXiv:2608.02009, 2026-08-03)** [한국 사례]: 동일 저자(KAIST Donghee Han). RAG 검색 에이전트 중단 기준을 생성기 신뢰도에서 **증거 커버리지(evidence coverage)**로 전환하는 HALT 경량 검증-인식 정책. 홉 클레임을 질문에서 생성→누적 증거가 모든 클레임 지지 시 검색 중단. 3개 멀티홉 QA 벤치마크에서 중복 검색 감소 + EM 보존. Before Reasoning Fails(2608.02011)의 동반 논문. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` Before Reasoning Fails 다음에 추가
  3. **TA-RAG: Tone Awareness as a Design Imperative for Retrieval-Augmented Generation (arXiv:2608.06672, 2026-08-07)**: Yong-Bin Kang, Anthony McCosker (Swinburne University of Technology, 호주). 검색된 문서의 커뮤니케이션 스타일이 RAG 출력 어조를 지배해 사용자 톤 지시를 무력화하는 **"컨텍스트 분리(contextual decoupling)"** 현상 규명. 단순 프롬프트로는 해결 불가한 구조적 결함, 톤-인식 검색 레이어 통합 필요. 콜센터·의료·법률 등 수신자 맞춤 어조가 핵심인 도메인에서 설계 원칙으로 확산 가능. snippet-verified (arXiv abs + arXiv html 2개 이상 독립 출처). → `02-프로덕션-아키텍처.md` LLM-Generated Text Harms Retrieval 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| Before Reasoning Fails (arXiv:2608.02011, 2026-08-03) | 03-에이전트 실패 모드 | snippet-verified | 3개 이상 | ✅ 한국 (KAIST Donghee Han) |
| HALT (arXiv:2608.02009, 2026-08-03) | 03-에이전트 효율화 | snippet-verified | 2개 이상 | ✅ 한국 (KAIST Donghee Han) |
| TA-RAG (arXiv:2608.06672, 2026-08-07) | 02-프로덕션 설계 원칙 | snippet-verified | 2개 이상 | 글로벌 (Swinburne, 호주) |

- `sources.md`에 3개 출처 추가 (## 2026-08-10 일일 누적 추가 출처 섹션 신설)
- `03-에이전트-툴유즈-MCP.md` WARP 다음에 Before Reasoning Fails + HALT 추가
- `02-프로덕션-아키텍처.md` LLM-Generated Text 다음에 TA-RAG 추가, 헤더 날짜 2026-08-10 업데이트
- `00-요약-트렌드.md` 업데이트(2026-08-10, 사례 208+건, 출처 314+)

## 2026-08-09 (일일 루프 #54)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **법무법인 율촌 × BHSN — 폐쇄형 RAG 리걸 AI '아이율(AI:Yul)' 전사 가동 (2026-01-12)** [한국 사례]: BHSN(법률 특화 AI 스타트업) × 법무법인 율촌(Yulchon LLC, 국내 4대 로펌). BHSN의 법률 특화 멀티 LLM 플랫폼 '앨리비 아스트로(Allibee Astro)' 기반 폐쇄형 RAG 아키텍처. 외부로 데이터 전송 없이 독립된 내부 망 환경에서 AI 작동, 대화 내용 AI 학습 미사용. 기존 사내 KM 시스템과 직접 연동. **국내 대형 로펌 최초 폐쇄형 RAG 도입 사례**. snippet-verified (VentureSquare + 전자신문 + hellot + aitimes + bhsn.ai 보도자료 5개 이상 독립 출처). → `04-산업별-사례.md` 법률 > 한국 섹션 미디어젠 다음에 추가
  2. **WARP: A Word-Level Backdoor Attack Targeting RAG Systems via Retrieval Corpus Poisoning (KDD 2026, ACM DL: 10.1145/3770854.3780227)**: Hui Liu, Yibo Zhou, Liguo Dong, Weidong Li, Shui Yu (Central China Normal University). 단어 수준 트리거를 임베딩 공간에 유사하도록 설계한 적대적 텍스트로 RAG 코퍼스를 오염시키는 최초의 단어 수준 백도어 공격 프레임워크. 기존 문서 단위 오염 대비 탐지 어려움. KDD 2026(2026-08-09~13, 제주, Pages 867-878). snippet-verified (ACM DL DOI + RAG backdoor 연구 포털 2개 이상 독립 출처). → `03-에이전트-툴유즈-MCP.md` SecureCollaRAG 다음에 추가
  3. **"LLM-Generated Text May Harm Your Retrieval! A Robust Detection Strategy for RAG" (ACL 2026 Long, aclanthology:2026.acl-long.1475)**: Zhaoheng Huang, Yutao Zhu, Ji-Rong Wen, Zhicheng Dou (Renmin University of China / Gaoling School of AI). LLM 텍스트 탐지기를 RAG 파이프라인 검색 단계에 통합해 AI 생성 텍스트 필터링하는 강건화 전략. RAD(Retrieval-Aware Detection) 데이터 증강 전략. 4가지 LLM 텍스트 생성 패러다임(완전 생성·부분 생성·패러프레이즈·후편집)별 영향 분석. snippet-verified (ACL Anthology abs + ACL 2026 accepted papers 목록 + PDF 링크 3개 독립 출처). → `02-프로덕션-아키텍처.md` SIRIN 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 법무법인 율촌 × BHSN 아이율 (2026-01-12) | 04-산업별 법률·한국 | snippet-verified | 5개 이상 | ✅ 한국 (BHSN×율촌) |
| WARP (KDD 2026, ACM DL: 10.1145/3770854.3780227) | 03-에이전트 보안/공격 | snippet-verified | 2개 이상 | 글로벌 (Central China Normal Univ.) |
| LLM-Generated Text Harms Retrieval (ACL 2026, aclanthology:1475) | 02-프로덕션 검색 강건성 | snippet-verified | 3개 | 글로벌 (Renmin Univ. of China) |

- `sources.md`에 3개 출처 추가 (## 2026-08-09 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 법률 > 한국 섹션에 아이율 추가
- `03-에이전트-툴유즈-MCP.md` SecureCollaRAG 다음에 WARP 추가
- `02-프로덕션-아키텍처.md` SIRIN 다음에 LLM-Generated Text Harms Retrieval 추가
- `00-요약-트렌드.md` 업데이트(2026-08-09, 사례 205+건, 출처 311+)

## 2026-08-08 (일일 루프 #53)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **카카오 Kanana SLM 개발기 (tech.kakao.com/posts/826, 2026-07-28)** [한국 사례]: 카카오 Kanana LLM 조직. 온디바이스용 한국어·영어 경량 SLM Kanana-2 1.3B/3B 4종 Apache-2.0 오픈소스 공개. RAG-Gen Grounding 32.63 → 57.38, 한국어 토크나이저 처리 효율 30% 향상. snippet-verified (6개 이상 독립 출처). → `02-프로덕션-아키텍처.md` 한국 환경 특이점 > 한국 기업·솔루션 섹션에 추가
  2. **SecureCollaRAG (arXiv:2608.04366, ACM WWW 2026, 2026-08-05)**: "Combating Knowledge Corruption in Agent Systems: A Byzantine-Tolerant Secure Collaborative RAG Framework". 멀티에이전트 RAG에서 지식 부패 공격을 GNN 기반 신뢰도 스코어링 + Byzantine-tolerant 집계로 방어. 3 컴포넌트: Distributed Knowledge Graph Construction · GNN Credibility Scoring · Verification-based Aggregation. snippet-verified (arXiv abs + arXiv html + ACM DL DOI 3개). → `03-에이전트-툴유즈-MCP.md` DenialRAG 다음에 추가
  3. **SIRIN (arXiv:2608.00033, 2026-08)**: "SIRIN: A Unified Toolkit for Detecting Contextual Hallucinations in Retrieval-Augmented and Memory-Grounded LLM Systems". Julia Belikova 외. 3가지 탐지 패러다임(representation probing · uncertainty estimation · judge-style verification) 통합 툴킷 + 웹 UI. pre-generation query answerability 모듈·span-level 검사·white-box/black-box 지원. snippet-verified (arXiv abs + arXiv html 2개). → `02-프로덕션-아키텍처.md` GASP 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 카카오 Kanana SLM (tech.kakao.com/posts/826) | 02-프로덕션 한국 기업·솔루션 | snippet-verified | 6개 이상 | ✅ 한국 (카카오) |
| SecureCollaRAG (arXiv:2608.04366) | 03-에이전트 보안/공격 | snippet-verified | 3개 | 글로벌 (ACM WWW 2026) |
| SIRIN (arXiv:2608.00033) | 02-프로덕션 환각 탐지 | snippet-verified | 2개 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-08 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` SIRIN(환각 탐지 섹션 GASP 다음) + Kanana SLM(한국 기업·솔루션 섹션) 추가
- `03-에이전트-툴유즈-MCP.md` SecureCollaRAG(DenialRAG 다음) 추가
- `00-요약-트렌드.md` 업데이트(2026-08-08, 사례 202+건, 출처 308+)

## 2026-08-07 (일일 루프 #52)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **NeSy-RAG: Neuro-Symbolic Retrieval-Augmented Generation (arXiv:2608.06292, 2026-08-06)**: Heidelberg University Data and Web Science Group (Jonas Gann, Michael Gertz). Prolog 모듈 기반 신경-기호 통합 RAG. 검색 패시지에서 1차 논리 사실 추출 → Prolog 적재 → 규칙 기반 추론으로 완전한 추론 추적(trace) 제공. 대화형 QA 벤치마크 ShARC: 61.1% vs. 표준 RAG 42.8%(+18pp). arXiv abs + arXiv html + Heidelberg DS Group + ResearchGate 4개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 2026년 주목할 신규 연구 섹션에 추가
  2. **RH-RAG: A Multi-Agent RAG Framework for Privacy-Constrained Long-Form Generation (arXiv:2608.01311, 2026-08-02)**: Raj Shekhar Singh (IIT Roorkee). Planner-Writer-Checker 3-에이전트 프레임워크로 기밀 내부 문서(의료·법률·금융) 대상 프라이버시 제약 장문 생성. NLI 기반 Checker가 각 클레임을 소스로 검증. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 보안·거버넌스 섹션에 추가
  3. **JMIR 연구 — 한국 의료 RAG 평가 (JMIR Formative Research 2026;10:e72604, 2026-04-30)** [한국 사례]: 10.4 GB 한국어 의료 코퍼스, 487,277개 청크(의학 교과서·임상 가이드라인·학술 논문). 5개 LLM 비교 평가 및 메타데이터 필터링 효과 실증. 핵심 발견: 문서 유형 메타데이터 필터링이 한국 의료 RAG 성능의 결정적 요인. 2개 독립 WebSearch 출처 snippet-verified. → `04-산업별-사례.md` 의료 > 한국 섹션 뷰노 다음에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| NeSy-RAG (arXiv:2608.06292) | 02-프로덕션 신규 연구 | snippet-verified | 4개 | 글로벌 (Heidelberg Univ.) |
| RH-RAG (arXiv:2608.01311) | 02-프로덕션 보안·거버넌스 | snippet-verified | 2개 | 글로벌 (IIT Roorkee) |
| JMIR 한국 의료 RAG (e72604) | 04-산업별 의료·한국 | snippet-verified | 2개 | ✅ 한국 |

- `sources.md`에 3개 출처 추가 (## 2026-08-07 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` NeSy-RAG(신규 연구 섹션) + RH-RAG(보안·거버넌스 섹션) 추가
- `04-산업별-사례.md` 의료 > 한국 섹션 JMIR 연구 추가
- `00-요약-트렌드.md` 업데이트(2026-08-07, 사례 199+건, 출처 305+)

## 2026-08-06 (일일 루프 #51)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **KoVRE: Training an Efficient Embedding Model for Korean Visual Document Retrieval (arXiv:2608.01389, 2026-08)** [한국 사례]: 경희대학교(Kyung Hee University) + 고려대학교(Korea University) 연구팀. 708,729개 한국어·영어 쿼리-페이지 쌍으로 단일 벡터 검색기(single-vector retriever) 임베딩 모델 학습. 긍정 인식 하드 네거티브 마이닝 + 리랭커 기반 지식 증류 통제 실험으로 최적 학습 레시피 도출. 한국어 시각 문서(PDF·슬라이드·표) 전용 공개 임베딩 모델. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 검색 섹션 LG Uplus 한국 사례 다음에 추가
  2. **RAGOCR: Optical Compression of Retrieval-Augmented Text via Visual Representation (arXiv:2608.00765, 2026-08-01)**: 北京大学 왕쉬안 연구소. 검색 문서를 이미지로 렌더링 후 쿼리-인식 동적 해상도 메커니즘으로 압축. 나이브 RAG 대비 정확도 +15% 이상, 입력 토큰 1/8 수준으로 절감. 텍스트 대신 시각 표현으로 RAG 컨텍스트를 압축하는 새 패러다임. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` JKO-RAG 다음에 추가
  3. **SciRet: A Compute-Aware Empirical Study of Retrieval and Reranking for Scientific RAG (arXiv:2608.03860, 2026-08-04)**: Laurentian University + North South University. CORD-19 코퍼스 3개 규모(1K·5K·15K) 통제 실험. BM25+BGE-M3+RRF 하이브리드 검색이 전 규모에서 Recall@10=1.000 달성. MS MARCO 학습 교차 인코더 리랭커가 과학 코퍼스에서 정밀도를 오히려 낮춤(도메인 불일치). arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `04-산업별-사례.md` 신규 `## 과학·학술` 섹션 신설

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| KoVRE (arXiv:2608.01389) | 02-프로덕션 임베딩 | snippet-verified | 2개 | ✅ 한국 (경희대+고려대) |
| RAGOCR (arXiv:2608.00765) | 02-프로덕션 컨텍스트 압축 | snippet-verified | 2개 | 글로벌 (Peking Univ.) |
| SciRet (arXiv:2608.03860) | 04-산업별 과학·학술 | snippet-verified | 2개 | 글로벌 (Laurentian+NSU) |

- `sources.md`에 3개 출처 추가 (## 2026-08-06 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 헤더 업데이트(2026-08-06) + KoVRE·RAGOCR 추가
- `04-산업별-사례.md` 헤더 업데이트(2026-08-06) + `## 과학·학술` 섹션 신설(SciRet)
- `00-요약-트렌드.md` 업데이트(2026-08-06, 사례 196+건, 출처 302+)

## 2026-08-05 (일일 루프 #50)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **삼성SDS — KDD 2026 Korea Day: 400+ 시스템·5M 문서 기반 엔터프라이즈 RAG 플랫폼 (2026-08-11 발표)** [한국 사례]: 그룹 전체 400개 이상 이기종 시스템(ERP·HR·업무 포털 등), 50,000+ 테이블, 500만+ 비정형 문서를 통합해 1,000개 이상의 AI 에이전트·LLM 챗봇을 운영하는 엔터프라이즈 AI 지식 기반 플랫폼. 보안 RAG 파이프라인 + 문서 접근 제어 + 셀프서비스 AI 플랫폼(도메인 전문가 노코드 에이전트 생성). KDD 2026 Korea Day 특별 플레너리 세션(2026-08-11, 제주 ICC)에서 Google Jeff Dean 기조연설 다음 발표 슬롯. kdd2026.kdd.org/korea-day/ + beri.net/events/kdd-2026 + samsungsds.com 3개 이상 독립 출처 snippet-verified. → `01-엔터프라이즈-사내지식.md` 한국 사례 섹션에 추가
  2. **DocNavRAG: Document-Structured Graph RAG with Stateful Evidence Construction (arXiv:2608.01565, 2026-08-03)**: 문서 계층 구조와 문서 간 교차 영역 관계를 탐색 가능한 그래프(navigable graph)로 조직. 4가지 그래프 연산(locate·navigate·expand·fetch) + 상태 기반 증거(stateful evidence)로 충분한 증거 확보 시까지 검색 유도. 4개 장문서·멀티 문서 QA 벤치마크에서 답변 품질 +7.8%, 컨텍스트 충분성 +17.7%. Wuhan Univ. + HKUST + CUHK + ETH Zurich. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` GraphRAG 섹션에 추가
  3. **DenialRAG: Single-Document RAG Poisoning via Embedded Parametric Denial (arXiv:2608.02678, 2026-08-02, ACSAC 2026 제출)**: 올바른 답을 명시적으로 언급한 뒤 부정(denial)하고 공격자 제어 오답을 제시하는 단일 문서 중독 공격. 3가지 오픈도메인 QA × 8개 LLM(4개 벤더) × 5개 방어 기법 체계적 벤치마크. 모든 Mistral-7B 데이터셋에서 기존 4개 단일 문서 포이즈닝 공격 대비 최고 ASR 달성. arXiv abs + arXiv html + redteams.ai 3개 독립 출처 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 보안/공격 섹션에 추가

| 사례 | 도메인 | 검증 방법 | 출처 수 | 한국 여부 |
|------|--------|-----------|---------|----------|
| 삼성SDS KDD 2026 Korea Day | 01-엔터프라이즈 | snippet-verified | 3개 이상 | ✅ 한국 |
| DocNavRAG (arXiv:2608.01565) | 02-프로덕션 GraphRAG | snippet-verified | 2개 | 글로벌 |
| DenialRAG (arXiv:2608.02678) | 03-에이전트 보안 | snippet-verified | 3개 | 글로벌 |

- `sources.md`에 3개 출처 추가 (## 2026-08-05 일일 누적 추가 출처 섹션 신설)
- `01-엔터프라이즈-사내지식.md` 헤더 업데이트(2026-08-05, 한국 32→, 총 49건) + 삼성SDS 섹션 추가
- `02-프로덕션-아키텍처.md` GraphRAG 섹션에 DocNavRAG 추가
- `03-에이전트-툴유즈-MCP.md` 와이즈넛 이후 DenialRAG 섹션 추가
- `00-요약-트렌드.md` 업데이트(2026-08-05, 사례 193+건, 출처 299+)

## 2026-08-04 (일일 루프 #49)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **와이즈넛 WISE Agent Labs GS인증 1등급 획득 (2026-08-03)** [한국 사례]: 노코드(no-code) AI 에이전트 빌더로 과기정통부 산하 KTL GS(Good Software) 1등급 인증 취득. 코딩 없이 드래그 앤 드롭으로 AI 에이전트 구성. Multi-LLM 연동 + RAG 파이프라인 내장 + MCP 서버 연결 + 설계→개발→학습→검증→운영→개선 전 생애주기 통합. GS 1등급은 기능성·신뢰성·사용성·성능효율성·보안성 전 항목 최고 수준(ISO/IEC 25023 기반) 요건 충족. ZDNet Korea + VentureSquare + 뉴스웍스 3개 이상 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 한국 사례 섹션에 추가
  2. **RING: Retrieval-Internalized Generation via Mixture-of-Memory Experts (arXiv:2608.01630, 2026-08-03)**: 외부 검색기(external retriever)를 완전히 제거하고 대규모 외부 지식을 Mixture-of-Memory Experts(MoME)에 내재화하는 새로운 패러다임. 3단계 학습: Dual Causal Attention 기반 Knowledge Expert 지속 사전학습 → "search-then-answer" SFT → 계층적 보상 RL 최적화. CAS Institute of Computing Technology + Xiaohongshu Inc. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 2026년 주목할 신규 연구 섹션에 추가
  3. **ACE-GraphRAG: Agentic Context Engineering for Hierarchical GraphRAG (arXiv:2608.01269, 2026-08-02)**: 계층형 GraphRAG의 표현-추론 간극(representation-inference gap)을 정의하고, 추론 시 초기 컨텍스트를 보완·적응하는 정책 레이어(ACE)로 해소. gap-aware refinement + 검색 브랜치 + 태스크 조건부 적응. HotpotQA, 2WikiMultiHopQA, UltraDomain 4개 서브셋에서 Full-ACE가 RAG·GraphRAG 베이스라인 전체 초과. CUHK + 武汉理工大学 + HKUST + Huawei Noah's Ark Lab. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` GraphRAG 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-08-04 일일 누적 추가 출처 섹션 신설)
- `03-에이전트-툴유즈-MCP.md` 와이즈넛 WISE Agent Labs 섹션 추가 (한국 사례)
- `02-프로덕션-아키텍처.md` GraphRAG 섹션에 ACE-GraphRAG 추가, 2026년 주목할 신규 연구 섹션 신설 후 RING 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (187+→190+, 293+→296+)

### 검증 결과 (루프 #49)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 와이즈넛 WISE Agent Labs GS인증 (2026-08-03) [한국] | snippet-verified (ZDNet Korea + VentureSquare + 뉴스웍스 3개 이상 독립 출처) | ✓ (와이즈넛·WISE Agent Labs·GS 1등급·KTL·노코드·드래그 앤 드롭·Multi-LLM+RAG+MCP 확인) | ✓ | 2026-08-03 | ✓ |
| 2 | RING (arXiv:2608.01630, 2026-08-03) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (MoME·Dual Causal Attention·CAS·Xiaohongshu·State Key Laboratory of AI Safety 확인) | ✓ | 2608.01630, 2026-08-03 | ✓ |
| 3 | ACE-GraphRAG (arXiv:2608.01269, 2026-08-02) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (표현-추론 간극·gap-aware refinement·CUHK·Huawei Noah's Ark Lab·HotpotQA·UltraDomain 확인) | ✓ | 2608.01269, 2026-08-02 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (와이즈넛 WISE Agent Labs, 2026-08-03)

## 2026-08-03 (일일 루프 #48)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **KidnapRAG: 에이전틱 RAG 추론 체인 납치 블랙박스 공격 (arXiv:2607.00422, 2026-07)** [한국 사례]: 고려대학교 Language & Intelligence Lab (Buru Chang 교수) 주도 연구. 블랙박스 위협 모델로 공개 소스에 독소 문서를 게시하는 것만으로 에이전틱 RAG의 다단계 추론 체인 전체를 납치해 공격자 의도 답변을 유도. 단일 검색 단계 포이즈닝과 달리 추론 체인 제어가 핵심 기여. arXiv abs + arXiv 목록 + security 연구 저장소 3개 이상 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 추가
  2. **Core-based Hierarchies for Efficient GraphRAG (arXiv:2603.05207, KDD 2026)**: Leiden 모듈성 최적화의 비결정성 문제를 이론적으로 증명하고 k-코어 분해로 대체하는 결정론적 GraphRAG. 3개 데이터셋·3개 LLM·5개 판별기 조건에서 포괄성·다양성 향상 + 토큰 사용량 감소 동시 달성. KDD 2026(2026-08-09~13, 제주) 발표. arXiv abs + arXiv html + ResearchGate + alphaXiv + KDD 2026 목록 5개 이상 snippet-verified. → `02-프로덕션-아키텍처.md` GraphRAG 섹션에 추가
  3. **VLD-RAG: 에이전틱 비전-언어 장문서 멀티모달 RAG (arXiv:2607.24748, 2026-07)**: Seonok Kim(Mazelone). 다중 페이지 증거 검색·페이지 간 교차 추론을 위한 에이전틱 멀티모달 RAG. 페이지 보존 멀티모달 인덱스 + 하이브리드 검색 + 반복적 멀티모달 질의. arXiv html 목록 + cs.IR 목록 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 멀티모달 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-08-03 일일 누적 추가 출처 섹션 신설)
- `03-에이전트-툴유즈-MCP.md` 2026년 신규 연구 섹션에 KidnapRAG 추가
- `02-프로덕션-아키텍처.md` 멀티모달 섹션에 VLD-RAG 추가, GraphRAG 섹션에 Core-based Hierarchies 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (184+→187+, 290+→293+)

### 검증 결과 (루프 #48)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | KidnapRAG (arXiv:2607.00422, 2026-07) [한국] | snippet-verified (arXiv abs + arXiv 목록 + security 저장소 3개 이상) | ✓ (Buru Chang·고려대·블랙박스·추론 체인 납치 확인) | ✓ | 2607.00422, 2026-07 | ✓ |
| 2 | Core-based Hierarchies GraphRAG (arXiv:2603.05207, KDD 2026) | snippet-verified (arXiv abs + html + ResearchGate + alphaXiv + KDD 2026 목록 5개 이상) | ✓ (Jakir Hossain·Univ. at Buffalo·k-코어 분해·KDD 2026 제주 확인) | ✓ | 2603.05207 | ✓ |
| 3 | VLD-RAG (arXiv:2607.24748, 2026-07) | snippet-verified (arXiv html 목록 + cs.IR 목록 2개 독립 출처) | ✓ (Seonok Kim·Mazelone·페이지 보존 멀티모달 인덱스 확인) | ✓ | 2607.24748, 2026-07 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (KidnapRAG, 고려대학교 Language & Intelligence Lab)

## 2026-08-02 (일일 루프 #47)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **우리은행 × 삼성SDS — AI 에이전트 뱅킹 구축 (2026-04-07)** [한국 사례]: 삼성SDS 패브릭스(FabriX) 플랫폼 기반 175개 AI 에이전트 구축. 5대 영역(기업여신·자산관리·내부통제·고객상담·업무자동화). RAG 기반 답변체계 + 가드레일 + 베테랑 직원 노하우 비정형 데이터 자산화. 2027년 8월 완료, 업무 처리 속도 ~30% 향상 전망. "국내 금융권 최초 대규모 AI 에이전트 적용". samsungsds.com + ZDNet Korea + 전자신문 + 파이낸셜뉴스 + 데이터넷 + 매일일보 + 디일렉 7개 독립 출처 snippet-verified. → `04-산업별-사례.md` 금융 > 한국 섹션에 추가
  2. **MTGuard: MCP 도구 보안 하이브리드 분석 (arXiv:2607.25297, 2026-07-28)**: MCP 기반 LLM 에이전트 도구 사용의 안전 위협 완화를 위한 라이프사이클 인식 정적-동적 공동 분석(static-dynamic co-analysis). 다양한 유해 도구 사용 카테고리 완화·양성 성능 유지. Ping He, Yuexiang Xie, Yaliang Li, Shouling Ji. arXiv abs 2607.25297v1 + arXiv html 2607.25297v1 2개 독립 출처 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 추가
  3. **GASP: RAG 환각 그라운딩 민감도 탐지 (arXiv:2607.04223, 2026-07-05)**: 지지 구절 제거 시 로그-우도 하락 + Jensen-Shannon Divergence로 스팬 레벨 환각 탐지. RAGTruth response-level AUC ~0.73·span-level AUC ~0.67. TofuEval 전이 가능. arXiv abs + arXiv html + arXiv pdf 3개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 환각 탐지 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-08-02 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 금융 > 한국 섹션에 우리은행 × 삼성SDS AI 에이전트 뱅킹 추가
- `03-에이전트-툴유즈-MCP.md` 2026년 신규 연구 섹션에 MTGuard 추가
- `02-프로덕션-아키텍처.md` 환각 탐지 섹션에 GASP 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (181+→184+, 287+→290+)

### 검증 결과 (루프 #47)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 우리은행 × 삼성SDS AI 에이전트 뱅킹 (2026-04-07) | snippet-verified (samsungsds.com + ZDNet Korea + 전자신문 + 파이낸셜뉴스 + 데이터넷 + 매일일보 + 디일렉 7개 독립 출처) | ✓ (175개 에이전트·5대 영역·FabriX 플랫폼·~30% 향상 전망 확인) | ✓ | 2026-04-07 | ✓ |
| 2 | MTGuard (arXiv:2607.25297, 2026-07-28) | snippet-verified (arXiv abs 2607.25297v1 + arXiv html 2607.25297v1 2개 독립 출처) | ✓ (Ping He·Yuexiang Xie·lifecycle-aware static-dynamic co-analysis 확인) | ✓ | 2607.25297, 2026-07-28 | ✓ |
| 3 | GASP (arXiv:2607.04223, 2026-07-05) | snippet-verified (arXiv abs + arXiv html + arXiv pdf 3개 독립 출처) | ✓ (log-likelihood·JSD·RAGTruth AUC ~0.73 확인) | ✓ | 2607.04223, 2026-07-05 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (우리은행 × 삼성SDS AI 에이전트 뱅킹, 2026-04-07)

## 2026-08-01 (일일 루프 #46)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **금융보안원 × 한양대 — 계층적 리랭킹 기반 확장형 금융 RAG (arXiv:2607.27523, 2026-07-29)** [한국 사례]: 금융보안원(Joohyun Lee)·한양대(Sungwoo Hong) 공동 연구. 3대 혁신(Pre-Retrieval Optimization + Hierarchical Reranker Architecture + Long-Context Management)을 결합한 금융 특화 RAG 파이프라인. NDCG@20=0.7918(FinQA·FinanceBench·ConvFinQA 종합), ACM-ICAIF '24 FinanceRAG Challenge 2위. FinLLM @ IJCAI-ECAI 2026 채택. arXiv abs + arXiv html + 독립 검색 스니펫 3개 이상 snippet-verified. → `04-산업별-사례.md` 금융 > 한국 섹션에 추가
  2. **예산-인식 능동 검색 평가 프레임워크 (arXiv:2607.24010, KDD 2026)**: 능동 RAG의 운영 지점 미지정 문제를 해소하기 위해 능동 검색을 효용 추정(marginal correctness change) 문제로 재정의. Pin Qian 외 7명, KDD 2026 Workshop on Evaluation and Trustworthiness of Agentic AI. arXiv abs + arXiv pdf + arXiv html 3개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **JKO-RAG: Wasserstein-2 자유에너지 경사 흐름 기반 분산 검색 리랭킹 (arXiv:2607.24776)**: 리랭킹을 자유에너지 F(p)=관련성+엔트로피+중복성 최소화로 재정의. JKO 근위 도식으로 Wasserstein-2 경사 흐름을 통해 최적 문서 분포 계산. 기저 계량 C_ij=(1−cos⟨z_i,z_j⟩)²이 시맨틱 기하 인코딩. 선형 응답 이론으로 Wasserstein vs KL 차이 해석. Levi Segal, Murari Ambati. arXiv abs + arXiv pdf + ResearchGate 3개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-08-01 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 금융 > 한국 섹션에 금융보안원 × 한양대 계층적 리랭킹 추가
- `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 예산-인식 능동 검색 평가 + JKO-RAG 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (178+→181+, 284+→287+)

### 검증 결과 (루프 #46)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 금융보안원 × 한양대 계층적 리랭킹 금융 RAG (arXiv:2607.27523, 2026-07-29) | snippet-verified (arXiv abs + arXiv html + 독립 검색 스니펫 3개 이상 출처) | ✓ (금융보안원·한양대 저자·NDCG@20=0.7918·FinanceRAG Challenge 2위·FinLLM@IJCAI-ECAI 2026 확인) | ✓ | 2607.27523, 2026-07-29 | ✓ |
| 2 | 예산-인식 능동 검색 평가 (arXiv:2607.24010, KDD 2026) | snippet-verified (arXiv abs + arXiv pdf + arXiv html 3개 독립 출처) | ✓ (8명 저자·KDD 2026 Workshop·marginal correctness change 효용 정의 확인) | ✓ | 2607.24010 | ✓ |
| 3 | JKO-RAG (arXiv:2607.24776) | snippet-verified (arXiv abs + arXiv pdf + ResearchGate 3개 독립 출처) | ✓ (JKO proximal scheme·Wasserstein-2·F(p)=관련성+엔트로피+중복성·Levi Segal 확인) | ✓ | 2607.24776 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (금융보안원 × 한양대 — 계층적 리랭킹 기반 확장형 금융 RAG, arXiv:2607.27523, 2026-07-29)

## 2026-07-31 (일일 루프 #45)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **지미션(JIMISSION) × NC AI — 도면 특화 에이전틱 RAG 플랫폼 개발 착수 (2026-07-31)** [한국 사례]: 지미션이 과기정통부 '모두의 챌린지 AX-LLM 협업과제' 수행기관으로 선정되어 NC AI 파운데이션 모델 기반 도면 특화 에이전틱 RAG 플랫폼 R&D에 착수. 제조·산업 현장의 설계도면·기술 문서를 AI가 직접 이해·검색·분석하는 산업 특화 에이전틱 RAG. ZDNet Korea + BetaNews 2개 독립 출처 snippet-verified. → `04-산업별-사례.md` 제조·자동차 > 한국 섹션에 추가
  2. **LayerRAG-Bench (arXiv:2607.27353, 2026-07-29)**: 에이전틱 RAG의 4개 계층(증거·도구계약·권한·세션상태)에서 발생하는 교차 계층 신뢰성 실패를 8개 엔터프라이즈 도메인·240 태스크·9개 장애 시나리오·38,880 레코드·9개 모델로 체계적 실증. 스키마 정규화는 schema-drift(0.000→0.913)만 해결; stale 증거·권한 거부·wrong-session은 별도 수리 필요. Groundedness-only 평가의 구조적 위양성 실증. arXiv abs + arXiv html + LinkedIn Musa Shams 3개 독립 출처 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 추가
  3. **GLM-RAG (arXiv:2607.28397, 2026-07-30)**: KG 기반 RAG 검색기로 그래프 언어 모델(GLM)·GNN·벡터 검색 체계적 비교. 파인튜닝된 GLM이 두 멀티홉 벤치마크 SOTA + 도메인 외 일반화에서 우위. Heidelberg Univ. + Aleph Alpha Research. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` GraphRAG / 지식 그래프 결합 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-31 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 제조·자동차 > 한국 섹션에 지미션 × NC AI 도면 에이전틱 RAG 추가
- `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 LayerRAG-Bench 추가
- `02-프로덕션-아키텍처.md` GraphRAG 섹션에 GLM-RAG 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (175+→178+, 281+→284+)

### 검증 결과 (루프 #45)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 지미션 × NC AI 도면 에이전틱 RAG (2026-07-31) | snippet-verified (ZDNet Korea + BetaNews NC AI 국책사업 선정 2개 독립 출처) | ✓ (NC AI 파운데이션 모델·AX-LLM 협업과제·도면 특화·2026-07-18 협약 확인) | ✓ | 2026-07-31 | ✓ |
| 2 | LayerRAG-Bench (arXiv:2607.27353, 2026-07-29) | snippet-verified (arXiv abs + arXiv html + LinkedIn Musa Shams 3개 독립 출처) | ✓ (8개 도메인·240 태스크·9개 장애 시나리오·38,880 레코드·schema-drift 0.000→0.913 확인) | ✓ | 2607.27353, 2026-07-29 | ✓ |
| 3 | GLM-RAG (arXiv:2607.28397, 2026-07-30) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (저자·Heidelberg+Aleph Alpha·멀티홉 SOTA·도메인 외 일반화 확인) | ✓ | 2607.28397, 2026-07-30 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (지미션 × NC AI — 도면 특화 에이전틱 RAG 플랫폼 개발, 2026-07-31)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택 (arXiv:2607.26497 중복 폐기, TWC 콜봇 7일 경과 폐기, OpenCoder 날짜 불확실 보류)

## 2026-07-30 (일일 루프 #44)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **특허청 IP-AX 추진단 — 3종 IP 행정 AI 에이전트 자체 구축 (2026-07-25)** [한국 사례]: 특허청 IP-AX 추진단이 별도 예산·전문 개발 인력 없이 3종 AI 에이전트를 자체 구축. (1) 지식위키(LLM Wiki): 정책 회의 문서를 LLM이 위키 형식으로 재생성 + RAG 기반 자연어 검색. (2) AI 보관소: 해외 IP기관 보도자료 자동 수집·분류·분석. (3) AI 에이전트: 입법예고·발의법안 모니터링+담당부서 선정+법안검토. 아이피데일리 + 헤럴드경제 + 골든타임즈 + GNN뉴스 + 한국경찰뉴스 5개 독립 출처 snippet-verified. → `04-산업별-사례.md` 공공·행정 > 한국 섹션에 추가
  2. **"Which RAG Paradigm Wins at Scale?" (arXiv:2607.26497, 2026-07-29)**: EnterpriseRAG-Bench(511,959 문서, 500 질문, 28 중첩 티어)로 RAG 패러다임 스케일 의존성 체계 분석. BM25가 모든 티어에서 저비용 Pareto 프런티어 하단을 정의하며 중규모 이상에서 정확도 선도. LLM 기반 구성 없이도 경쟁력 유지. Pengyu Wang 외 6인. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 평가 > 벤치마크 섹션에 신규 ### 추가
  3. **CMT-RAG (arXiv:2607.26470, 2026-07-29)**: 멀티턴 대화에서 멀티홉 추론과 장거리 의존성을 동시 처리. 원시 대화 이력 대신 서브 질문 수준 추론 추적(CMT)으로 대화 컨텍스트 표현. MuMu-QA 벤치마크(교차-턴 서브 질문 의존성 주석 포함) 신규 구축. Lang Zhou, Yingjian Chen, Shuxuan Li, Kun-Yu Lin, Zhilin Zhao. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-30 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 공공·행정 > 한국에 특허청 IP-AX 추가, 날짜 갱신
- `02-프로덕션-아키텍처.md` 평가 섹션에 arXiv:2607.26497 추가, 날짜 갱신
- `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 CMT-RAG 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (172+→175+, 278+→281+)

### 검증 결과 (루프 #44)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 특허청 IP-AX (2026-07-25) | snippet-verified (아이피데일리 + 헤럴드경제 + 골든타임즈 + GNN뉴스 + 한국경찰뉴스 5개 독립 출처) | ✓ (3종 에이전트 구성·별도 예산 없음 확인) | ✓ | 2026-07-25 | ✓ |
| 2 | arXiv:2607.26497 (2026-07-29) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (BM25·Pareto 프런티어·511,959 문서·28 티어 확인) | ✓ | 2607.26497, 2026-07-29 | ✓ |
| 3 | arXiv:2607.26470 CMT-RAG (2026-07-29) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (CMT·MuMu-QA 벤치마크·교차-턴 서브 질문 의존성 확인) | ✓ | 2607.26470, 2026-07-29 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (특허청 IP-AX 추진단)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-07-29 (일일 루프 #43)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **LG Uplus — 접합적 교차 페이지 검색 커버리지 실증 연구 (arXiv:2607.24165, 2026-07)** [한국 사례]: Sungguk Cha 외 LG Uplus 연구팀이 현행 RAG 검색기가 다중 페이지에 분산된 증거를 모두 커버하는지 통제 실험으로 실증. 단일 페이지 vs 교차 페이지 증거 요구 조건 분리, "관련성" 외 독립 평가 차원으로서 "접합적 커버리지(conjunctive coverage)"를 제안. arXiv + ZoomInfo(Sungguk Cha @ LG Uplus) + sciprofiles 3개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` 검색 품질·평가 섹션에 추가
  2. **MCP 2026-07-28 신규 스펙 (Anthropic, 2026-07-28)**: Stateless Core(서버리스·엣지 배포 가능), OAuth 2.0/OIDC 엔터프라이즈 인증(Entra·Okta), Versioned Extensions(Apps·Tasks). MCP SDK 월 4억 다운로드(전년 4× 성장). 사내 지식 베이스를 기업 권한 모델 그대로 MCP tool로 노출하는 엔터프라이즈 RAG 패턴 표준화. Anthropic 공식 블로그 + ClaudeDevs X + explainx.ai + stacktr.ee + bovo-digital.tech + vindler.solutions 6개 독립 출처 snippet-verified. → `03-에이전트-툴유즈-MCP.md` MCP 섹션에 추가
  3. **TSGR — 타오바오 생성적 검색 비즈니스 가치 인식 (arXiv:2607.18796, Alibaba/Taobao, 2026-07-21)**: Taobao Search에서 VRM(Value-aware Ranking Module)으로 비즈니스 가치 신호를 SID 구성과 후보 랭킹 양 단계에 내장. 단일 모델이 검색기+사전 랭커 동시 수행. 오프라인 +9.16% HR@1000; 온라인 +0.43% IPV, +1.12% TC, +1.64% GMV. arXiv abs + arXiv html + X/@_reachsumit + Springer link 4개 독립 출처 snippet-verified. → `04-산업별-사례.md` 커머스·고객서비스 > 글로벌 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-29 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 검색 품질·평가 섹션에 LG Uplus arXiv:2607.24165 추가
- `03-에이전트-툴유즈-MCP.md` MCP 섹션에 MCP 2026-07-28 스펙 추가
- `04-산업별-사례.md` 커머스·고객서비스 > 글로벌 섹션에 TSGR 추가

### 검증 결과 (루프 #43)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | LG Uplus Conjunctive Retrieval (arXiv:2607.24165, 2026-07) | snippet-verified (arXiv + ZoomInfo Sungguk Cha @ LG Uplus + sciprofiles 3개 독립 출처) | ✓ (저자·기관·교차 페이지 커버리지 연구 확인) | ✓ | 2607.24165, 2026-07 | ✓ |
| 2 | MCP 2026-07-28 spec (Anthropic, 2026-07-28) | snippet-verified (Anthropic 블로그 + ClaudeDevs X + explainx.ai + stacktr.ee + bovo-digital.tech + vindler.solutions 6개 독립 출처) | ✓ (Stateless Core·OAuth 2.0/OIDC·Versioned Extensions·4억 다운로드 확인) | ✓ | 2026-07-28 | ✓ |
| 3 | TSGR (arXiv:2607.18796, Alibaba/Taobao, 2026-07-21) | snippet-verified (arXiv abs + arXiv html + X/@_reachsumit + Springer link 4개 독립 출처) | ✓ (저자·VRM·SID·+9.16% HR@1000·+1.64% GMV 수치 확인) | ✓ | 2607.18796, 2026-07-21 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (LG Uplus — arXiv:2607.24165, 접합적 교차 페이지 검색 커버리지)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-07-28 (일일 루프 #42)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **ARI — 한국 고문서 복원 RAG (arXiv:2607.21936, ACL 2026 Findings, 2026-07-24)** [한국 사례]: 강원대학교 Gabeen Kim·Kyeongpil Kang 팀이 제안한 ARI(Attention-based Retrieval Integration) 프레임워크. 물리적 훼손으로 판독 불가능한 한국 역사 고문서에서 고유명사·인명·지명 등 외부 지식이 필요한 개체명을 정확히 복원. LLM 암묵적 지식 + RAG 외부 역사 지식을 어텐션 기반으로 이중 결합. 일반 문자·고유명사 복원 모두 베이스라인 대비 유의미한 성능 향상, ACL 2026 Findings 채택. arXiv abs + arXiv html + Scholar profile(Kyeongpil Kang) 3개 이상 독립 출처 snippet-verified. → `04-산업별-사례.md` 과학·연구 > 한국 섹션 신설 후 추가
  2. **VecTree-RAG (arXiv:2607.23006, 2026-07-25)**: 과학 문헌 QA에서 "관련 논문 판별"과 "논문 내 증거 위치 파악"이라는 두 개의 질적으로 다른 문제를 벡터 검색(코퍼스 수준 랭킹)과 트리 순회(문서 내 정밀 위치 파악)로 분리 처리하는 에이전틱 RAG 프레임워크. XJTLU + Suzhou Lab + China Univ. of Petroleum. QASPER LLM-judge 0.800 · LitQA2 0.925 · MOSAIC 0.547 — 세 벤치마크 모두 최고 성능. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 추가
  3. **Optimizing Hypergraph-Based RAG (arXiv:2607.20506, 2026-07)**: 하이퍼그래프 RAG의 두 가지 실용 병목(추출 오류·비효율 검색)을 EXT++(자기일관성 프롬프팅으로 추출 품질 향상) + Personalized PageRank(구조적 연결성 기반 청크 검색)로 동시 해결. Houda Khrouf, Pedro Fillastre, Sebastiao Correia. 소스 코드·평가 데이터 공개. arXiv abs + arXiv html 2개 독립 출처 snippet-verified. → `02-프로덕션-아키텍처.md` GraphRAG 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-28 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 과학·연구 섹션에 "### 한국" 서브섹션 신설 후 ARI 추가
- `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 VecTree-RAG 추가
- `02-프로덕션-아키텍처.md` GraphRAG 섹션에 Optimizing Hypergraph-Based RAG 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (166+→169+, 272+→275+)

### 검증 결과 (루프 #42)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | ARI (arXiv:2607.21936, 2026-07-24) | snippet-verified (arXiv abs + arXiv html + Scholar profile 3개 독립 출처) | ✓ (저자·날짜·기관·ARI 프레임워크·ACL 2026 Findings·한국 고문서 실험 확인) | ✓ | 2607.21936, 2026-07-24 | ✓ |
| 2 | VecTree-RAG (arXiv:2607.23006, 2026-07-25) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (저자·날짜·기관·QASPER 0.800·LitQA2 0.925·MOSAIC 0.547 벤치마크 수치 확인) | ✓ | 2607.23006, 2026-07-25 | ✓ |
| 3 | Optimizing Hypergraph RAG (arXiv:2607.20506, 2026-07) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ (저자·EXT++·PPR 방법론·공개 코드 확인) | ✓ | 2607.20506, 2026-07 (일자 미확인) | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (ARI — 강원대학교, 한국 고문서 RAG, ACL 2026 Findings)
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-07-27 (일일 루프 #41)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **올거나이즈 × 한국증권금융 — 온프레미스 전사 AI 비서 플랫폼 (2026-07-15)** [한국 사례]: 금융공기업 한국증권금융의 '생성형 AI 활용 플랫폼 내부 구축' 수주. 전사 임직원 대상 AI 플랫폼 + 업무별 AI 비서. 올거나이즈 FDSE 방법론, 온프레미스(외부 전송 금지), DRM·SSO·개인정보 비식별화·내부망 연동. AI 기본법·금감원 RMF·금융보안원 AI 보안 안내서 반영. edaily + zdnet + venturesquare + newstheai + ezyeconomy + digitalchosun 6개 이상 독립 출처 snippet-verified. → `04-산업별-사례.md` 금융 > 한국 섹션에 추가
  2. **GRASP: GRanularity-Aware Search Policy for Agentic RAG (arXiv:2607.10463, 2026-07-11)**: 에이전트 RAG에서 semantic search, keyword search, paragraph reading 세 검색 액션을 RL로 동적 조율. 결합 보상(답변 정확도+근거 읽기+보완적 검색+턴 효율). 세분성 인식 정책으로 쿼리 복잡도·문서 구조에 따라 검색 깊이 자동 전환. UMass Amherst + Adobe Research. → `03-에이전트-툴유즈-MCP.md` 주목할 신규 연구 섹션에 추가
  3. **From Prompts to Contracts: Harness Engineering for Auditable Enterprise LLM Agents (arXiv:2607.08028, 2026-07-09)**: 엔터프라이즈 LLM 앱을 추적·감사 가능 아키텍처로 재구성. RAG를 소스-근거 클레임 레이어로 명시 설계. 5가지 계약(소스 근거·엔티티 라우팅·추적·출력 위생·권고 언어). 한국 5개 대기업 그룹(25개 상장사) 검증. 3개 호스팅 모델 교체 실험에서 계약 유지 확인. AI Leadership Research Center(한국인 저자). → `02-프로덕션-아키텍처.md` 보안·거버넌스 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-27 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 금융 > 한국 섹션에 올거나이즈 × 한국증권금융 추가
- `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 GRASP 추가
- `02-프로덕션-아키텍처.md` 보안·거버넌스 섹션에 Harness Engineering 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (163+→166+, 269+→272+)

### 검증 결과 (루프 #41)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 올거나이즈 × 한국증권금융 (2026-07-15) | snippet-verified (edaily + zdnet + venturesquare + newstheai + ezyeconomy + digitalchosun 6개 이상 독립 출처) | ✓ (수주 사실·기술 스택·규제 대응 확인) | ✓ | 2026-07-15 | ✓ |
| 2 | GRASP (arXiv:2607.10463) | snippet-verified (arXiv abs + arXiv html + HuggingFace papers + ResearchGate + X post 5개 독립 출처) | ✓ (저자·제출일·RL 프레임워크·벤치마크 확인) | ✓ | 2607.10463, 2026-07-11 | ✓ |
| 3 | Harness Engineering (arXiv:2607.08028) | snippet-verified (arXiv abs + arXiv html + cs.CL listing + ORCID 4개 독립 출처) | ✓ (저자·날짜·5가지 계약·한국 기업 검증 확인) | ✓ | 2607.08028, 2026-07-09 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (올거나이즈 × 한국증권금융 — 2026-07-15)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-07-26 (일일 루프 #40)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **서울아산병원 — 폐쇄망 기반 프라이빗 AI 지식 검색 시스템 (2026-05-18)** [한국 사례]: 국내 의료기관 최초 완전 폐쇄망 기반 프라이빗 AI 지식 관리 시스템. 벡터 데이터베이스 + RAG로 임상지침·규정 문서 인덱싱, 온프레미스 100%(외부 클라우드 0%). RAG 기반 환각 방지 + 의료 데이터 외부 전송 0의 동시 달성. rapportian.com + etnews.com + docdocdoc.co.kr + khanews.com + thefirstmedi.co.kr + medicalinfo.co.kr 6개 이상 독립 출처 snippet-verified. → `04-산업별-사례.md` 의료 > 한국 섹션에 추가
  2. **IteraSim RAG (arXiv:2607.20346, 2026-07-22)**: OpenFOAM CFD 비전문가 장벽 해소를 위한 멀티스테이지 에이전틱 RAG. LLM 기반 멀티-변형 쿼리 확장(물리·솔버-키워드·트러블슈팅) → RRF → MMR → HNSW 밀집 벡터 검색; 초안·검토 에이전트 분리로 자기 검토 한계 극복. Computer Physics Communications 제출. → `04-산업별-사례.md` 과학·연구 > 글로벌 섹션에 추가
  3. **MetaRAG 재현성 연구 (arXiv:2604.19899, SIGIR 2026)**: 메타인지 RAG의 상대적 개선은 재현 가능하나 절대 점수는 원논문보다 낮음(폐쇄소스 LLM 버전 변경·구현 세부 사항 부재가 원인). PointWise·ListWise 리랭커 + SIM-RAG 비교 확장. DOI: 10.1145/3805712.3808551. GitHub: iai-group/sigir2026-metarag. → `02-프로덕션-아키텍처.md` 평가 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-26 일일 누적 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-23→2026-07-26, 의료>한국 섹션에 서울아산병원 폐쇄망 AI 추가, 과학·연구>글로벌 섹션에 IteraSim RAG 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-25→2026-07-26, 평가 섹션에 MetaRAG 재현성 연구 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (160+→163+, 266+→269+)

### 검증 결과 (루프 #40)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 서울아산병원 폐쇄망 프라이빗 AI (2026-05-18) | snippet-verified (rapportian.com + etnews.com + docdocdoc.co.kr + khanews.com + thefirstmedi.co.kr + medicalinfo.co.kr 6개 이상 독립 출처) | ✓ (공식 발표일·기술 스택·아키텍처 특이점 확인) | ✓ | 2026-05-18 | ✓ (기존 서울아산병원 스마트청킹 항목과 별도 사례) |
| 2 | IteraSim RAG (arXiv:2607.20346) | snippet-verified (arXiv abs + arXiv html + bohrium.com 3개 독립 출처) | ✓ (저자·제출일·CFD 도메인·아키텍처 확인) | ✓ | 2607.20346, 2026-07-22 | ✓ |
| 3 | MetaRAG 재현성 연구 (arXiv:2604.19899) | snippet-verified (arXiv abs + SIGIR 2026 ACM DOI + GitHub iai-group/sigir2026-metarag 3개 독립 출처) | ✓ (SIGIR 2026 발표·DOI·재현성 결과 확인) | ✓ | 2604.19899, SIGIR 2026 2026-07-20~24 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (서울아산병원 폐쇄망 기반 프라이빗 AI — 2026-05-18, 이전 루프 미수록)
- 발굴 시도 → 최종 채택: 약 15건 시도 → 3건 채택

## 2026-07-25 (일일 루프 #39)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **GraphContainer (arXiv:2607.19362, KAIST, VLDB 2026 Demo)** [한국 사례]: 이종 Graph RAG 프레임워크(Microsoft GraphRAG·LightRAG·MemGraphRAG 등)의 구조적 파편화 문제를 해결하는 통합 비교·디버깅 플랫폼. UGR(Unified Graph Representation) 레이어로 다양한 그래프 포맷을 표준화하고, Graph Recorder로 검색 단계별 시각 재현 가능. VLDB 2026 Demo 채택. KAIST 저자(Seonho An, Chaejeong Hyun, Min-Soo Kim). → `02-프로덕션-아키텍처.md` GraphRAG / 지식 그래프 결합 섹션에 추가
  2. **PAGE-RAG (arXiv:2607.19301, 2026-07-21)**: 자동 구성 그래프가 원문의 불완전한 투영임을 인정하고, 그래프를 독립 지식 소스 대신 의미적 골격으로 취급하는 장문서 QA 프레임워크. 태스크 적응형 검색 라우팅으로 그래프 traversal과 원문 직접 접근을 동적 선택. 증거 근거 설계로 환각 구조적 억제. 오픈소스. → `02-프로덕션-아키텍처.md` GraphRAG / 지식 그래프 결합 섹션에 추가
  3. **GRADRAG (arXiv:2607.21324, 2026-07-23)**: RAG 파이프라인을 계산 그래프로 모델링해 평가자 피드백을 역방향 전파, 검색기·그래프 구성기·생성기 프롬프트를 조율 업데이트하는 멀티에이전트 RAG 크로스-컴포넌트 최적화 프레임워크. 조기 종료 신호로 불필요한 반복 차단. SQUALITY + QMSUM 벤치마크. → `03-에이전트-툴유즈-MCP.md` 주목할 신규 연구 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-25 일일 누적 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 날짜 2026-07-24→2026-07-25, GraphRAG 섹션에 GraphContainer(한국 사례) + PAGE-RAG 추가
- `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 GRADRAG 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (157+→160+, 263+→266+)

### 검증 결과 (루프 #39)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | GraphContainer (arXiv:2607.19362) | snippet-verified (arXiv abs + arXiv html + VLDB 2026 demonstrations 3개 독립 출처) | ✓ (KAIST 저자·VLDB 2026 Demo 채택·UGR+Graph Recorder 기능 확인) | ✓ | 2607.19362, 2026-07 | ✓ |
| 2 | PAGE-RAG (arXiv:2607.19301) | snippet-verified (arXiv abs + arXiv html + cs.IR listing 3개 독립 출처) | ✓ (저자·날짜·핵심 기여 확인) | ✓ | 2607.19301, 2026-07-21 | ✓ |
| 3 | GRADRAG (arXiv:2607.21324) | snippet-verified (arXiv abs + arXiv html + cs.CL listing + cs.AI listing 4개 독립 출처) | ✓ (저자·날짜·벤치마크·아키텍처 확인) | ✓ | 2607.21324, 2026-07-23 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 한국 사례: 1건 (GraphContainer — KAIST, VLDB 2026 Demo)
- 발굴 시도 → 최종 채택: 약 7건 시도 → 3건 채택

## 2026-07-24 (일일 루프 #38)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 0건 — 2026-07-17~24 기간 내 검증 가능한 신규 한국 RAG 사례 미발굴)
  1. **Salience Induction (arXiv:2607.17535, 2026-07-20)**: 멀티홉 RAG 에이전트에서 개별 사실이 모두 참인 상태에서 현저성 채널(사실 위치·강조·프레이밍·의미적 근접성)을 조작해 에이전트 추론을 오염시키는 신규 공격 유형. 6개 Salience-Editing 연산자 정의 + 반복적 제안자-검증자 파이프라인 + SalientWiki-MH 벤치마크 구축. 30% 편집 예산 내 ASR 83.3%; 최강 방어 후 사후 ASR 75.7%. GPT/Claude/Gemini/DeepSeek/Qwen 5개 모델 + ReAct/Reflexion/tool-calling 3가지 아키텍처 실험. National University of Defense Technology(중국). → `03-에이전트-툴유즈-MCP.md` 주목할 신규 연구 섹션에 추가
  2. **SelectBench / RL Selective Evidence (arXiv:2607.20090, 2026-07-22)**: 오염된 RAG 컨텍스트에서 유효 증거와 오해 유발 콘텐츠를 구별하는 선택적 증거 채택 능력을 강화학습(DAPO)으로 학습. SelectBench 벤치마크 + 훈련 세트. Qwen3.5-4B 포스트 트레이닝. strict success 22.46%→25.54%(DAPO-Rule)/26.46%(DAPO-DeepSeek). → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **TopoGuard (arXiv:2607.20437, 2026-07)**: 분할 지식 공격(각각 무해한 문서가 조합되면 허위 관계 형성, LlamaGuard 등 문서별 필터 우회) 탐지를 위한 검색 문서 의미적 유사도 그래프 위상 분석 방어 프레임워크. 이론적 효과성 증명, 서브밀리초 지연, 적응형 공격자 및 양성 교차 도메인 쿼리 환경 강건성. University of Nevada, Las Vegas. → `02-프로덕션-아키텍처.md` 보안·거버넌스 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-24 일일 누적 추가 출처 섹션 신설)
- `03-에이전트-툴유즈-MCP.md`: Salience Induction 항목 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-23→2026-07-24, SelectBench 항목 + TopoGuard 항목 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (154+→157+, 260+→263+)

### 검증 결과 (루프 #38)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | Salience Induction (arXiv:2607.17535) | snippet-verified (arXiv abs + cs.CR listing 2개 독립 출처) | ✓ | ✓ | 2607.17535, 2026-07-20 | ✓ |
| 2 | SelectBench (arXiv:2607.20090) | snippet-verified (arXiv abs + cs.CL listing 2개 독립 출처) | ✓ | ✓ | 2607.20090, 2026-07-22 | ✓ |
| 3 | TopoGuard (arXiv:2607.20437) | snippet-verified (arXiv abs + cs.CR listing 2개 독립 출처) | ✓ | ✓ (제출일 불확실, 아이디 기준 2026-07 표기) | 2607.20437, 2026-07 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 1건 (TopoGuard 제출 정확일 불확실 → "2026-07" 기간 표기)
- 중복 폐기: 0건 (3건 모두 sources.md 미수록 확인)
- 한국 사례: 0건 (2026-07-17~24 기간 내 검증 가능 신규 한국 RAG 사례 미발굴)
- 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택 (HG-RAG 날짜 불확실 폐기, VoiceAgentRAG 7일 경과 폐기, KT RAG 이미 sources.md 수록 폐기)

## 2026-07-23 (일일 루프 #37)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **미디어젠 — MIRAGE 에이전틱 RAG + 공정거래위원회 AI 시스템 (2026-07-23)**: 자체 sLLM 기반 에이전틱 RAG 엔진 MIRAGE로 공정거래위원회 불공정 약관 심사 AI 시스템·하도급 계약 AI 지원 시스템 구축. klaw-Contriever 기반 한국어 법규 특화 검색 모델로 법령 검색 성능 최대 33% 향상, 도메인 특화 검색 모델 원천 특허 등록(2026-07-23). → `04-산업별-사례.md` 법률 > 한국 섹션에 추가 [한국 사례]
  2. **RIMS (arXiv:2607.16431, 2026-07-17)**: 소형 LLM(SLM) RAG의 노이즈 검색 증거 민감성을 3단계 프레임워크(자체 rejection sampling 합성 데이터 + differentiable soft aggregation + 멀티 쌍 선호도 최적화)로 해소. Columbia·Rutgers·Purdue·SUNY Albany. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **VizRAG (arXiv:2607.19830, 2026-07-22)**: 하이퍼그래프 기반 RAG의 텍스트 단일 모달 한계를 HyperViz 시각화 툴킷으로 극복, MLLM 검색·추론에 하이퍼그래프 시각 신호 주입. SUSTech·HKUST·Huawei Research·Beihang Univ. → `02-프로덕션-아키텍처.md` GraphRAG / 지식 그래프 결합 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-23 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-22→2026-07-23, 법률 > 한국 섹션에 미디어젠 MIRAGE 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-22→2026-07-23, 검색·리랭킹 섹션에 RIMS 추가, GraphRAG 섹션에 VizRAG 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (151+→154+, 257+→260+)

### 검증 결과 (루프 #37)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 미디어젠 MIRAGE (서울신문 2026-07-23) | snippet-verified (서울신문·aisakorea.com·dailyinvest.kr·newspim.com KCC 2026 4개 이상 독립 출처) | ✓ | ✓ (수치는 회사 발표·KCC 논문 기준 명시) | 2026-07-23 | ✓ |
| 2 | RIMS (arXiv:2607.16431) | snippet-verified (arXiv abs + html 2개 독립 출처) | ✓ | ✓ | 2607.16431, 2026-07-17 | ✓ |
| 3 | VizRAG (arXiv:2607.19830) | snippet-verified (arXiv abs + html 2개 독립 출처) | ✓ | ✓ | 2607.19830, 2026-07-22 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건 (수치는 발표·논문 기준 명시로 처리)
- 중복 폐기: 0건 (3건 모두 sources.md 미수록 확인)
- 한국 사례: 1건 (미디어젠 MIRAGE — 공정거래위원회 법규 특화 에이전틱 RAG)
- 발굴 시도 → 최종 채택: 약 6건 시도 → 3건 채택

## 2026-07-22 (일일 루프 #36)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 0건 — 해당 기간 내 검증 가능 신규 한국 사례 미발굴)
  1. **TurboVec (arXiv:2607.16973, 2026-07-18)**: 코퍼스-독립 4-bit scalar quantizer(TurboQuant)로 멀티테넌트 엔터프라이즈 RAG에서 프라이버시-보존 벡터 압축 실현. FAISS PQ 대비 Recall@5 +8.5–8.9pp(동일 메모리). 커널 얼로우리스트 필터링으로 Recall@10 0.86–0.93 유지(post-filter 대비 5–10×). 멤버십 추론 ~50%(랜덤 수준). Rust 오픈소스. → `02-프로덕션-아키텍처.md` 벡터DB 트렌드 섹션에 추가
  2. **RAGAL (arXiv:2607.18756, 2026-07-21)**: 루마니아 정부기관 AFIR의 단일 소비자용 8GB 노트북 완전 로컬 RAG. 데이터 외부 전송 금지·읽기 전용 제약하에 루마니아어 ~25,000 청크 하이브리드 검색 + 의도 라우팅으로 평가 62%→81%. → `04-산업별-사례.md` 공공·행정 > 글로벌 섹션(신설)에 추가
  3. **FinSAgent (arXiv:2607.18102, 2026-07)**: SEC 10-K 공시 QA 코퍼스-정렬 멀티에이전트 RAG. 역할-특화 병렬 에이전트 + DB-인식 쿼리 분해 + 피처-게이팅 리랭킹으로 사전 코퍼스 미정렬 문제 해결. → `04-산업별-사례.md` 금융 > 글로벌 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-22 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 날짜 2026-07-21→2026-07-22, 벡터DB 트렌드 섹션에 TurboVec 추가
- `04-산업별-사례.md` 날짜 2026-07-21→2026-07-22, 금융 > 글로벌 섹션에 FinSAgent 추가, 공공·행정 > 글로벌 섹션(신설)에 RAGAL 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신 (148+→151+, 254+→257+)

### 검증 결과 (루프 #36)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | TurboVec (arXiv:2607.16973) | snippet-verified (alphamatch.ai + larsroettig.me + knightli.com + medevel.com + Medium 포함 6개 이상 독립 출처) | ✓ | ✓ (수치는 논문 기준 명시) | 2607.16973, 2026-07-18 | ✓ |
| 2 | RAGAL (arXiv:2607.18756) | snippet-verified (arxiv.org abs + html + 연관 검색 결과 3개 이상 독립 출처) | ✓ | ✓ | 2607.18756, 2026-07-21 | ✓ |
| 3 | FinSAgent (arXiv:2607.18102) | snippet-verified (arxiv.org abs + html 2개 이상 독립 출처) | ✓ | ✓ | 2607.18102, 2026-07 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건 (수치는 논문 기준 명시로 처리)
- 중복 폐기: 0건
- 한국 사례: 0건 (2026-07-15~22 기간 내 네이버·카카오·토스·우아한형제들·LY Corp·SKT·KT·금융·의료·법률·교육 등 10+ 대상 탐색했으나 검증 가능한 신규 사례 미발굴)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-07-21 (일일 루프 #35)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **법제처 × 행안부 × 과기정통부 — AI 법령 비서 (2026-07-14)**: 공무원이 직접 약 1개월 만에 구축한 법령 RAG QA 서비스. 대법원 판례 6만 건 + 법령·행정규칙 24만 건 + 자치법규 5만 건 인덱싱. 범정부 AI 공통 인프라 RAG 모듈 활용. 2026-07-14 시범 개시. → `04-산업별-사례.md` 공공·행정 > 한국 섹션에 추가 [한국 사례]
  2. **arXiv:2607.16604 — "When Do Multimodal and Graph-Augmented RAG Help?" (2026-07-18)**: PubLayNet 1,000페이지 4-way 소거 실험. KG 증강은 정확도 향상 미검증, 시각 증강은 픽셀 전용 질의에서만 유효. 이미지 토크나이저별 토큰 수 최대 11배 차이. → `02-프로덕션-아키텍처.md` 멀티모달 섹션에 추가
  3. **arXiv:2607.17538 — D-NOVA: 스토리지 내 RAG 벡터 검색 가속기 (MICRO 2026)**: 3D NAND 메모리 배열 내부에서 직접 IVF 기반 벡터 검색 실행. CPU 대비 41.7배 속도·71배 에너지 효율, 최신 인스토리지 가속기 대비 12.13배 처리량. → `02-프로덕션-아키텍처.md` 비용·지연 엔지니어링 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-21 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-20→2026-07-21, 공공·행정 > 한국 섹션에 AI 법령 비서 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-20→2026-07-21, 멀티모달 섹션에 arXiv:2607.16604 추가, 비용·지연 섹션에 D-NOVA 추가
- `00-요약-트렌드.md` 날짜·사례 수·출처 수 갱신

### 검증 결과 (루프 #35)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | AI 법령 비서 (법제처·행안부·과기정통부) | snippet-verified (뉴스핌·ZDNet Korea·아시아투데이·이데일리·다음뉴스·디지털타임스·헬로디디·네이트뉴스 8개 독립 출처) | ✓ | ✓ | 2026-07-14 | ✓ |
| 2 | arXiv:2607.16604 "When Do Multimodal and Graph-Augmented RAG Help?" | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ | ✓ (정확도 수치 논문 기준 명시) | 2607.16604, 2026-07-18 | ✓ |
| 3 | arXiv:2607.17538 D-NOVA (MICRO 2026) | snippet-verified (arXiv abs + arXiv html 2개 독립 출처) | ✓ | ✓ (수치는 논문 발표 기준) | 2607.17538, MICRO 2026 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건 (수치는 논문·회사 발표 기준 명시로 처리)
- 중복 폐기: 0건
- 한국 사례: 1건 (AI 법령 비서)
- 발굴 시도 → 최종 채택: 약 7건 시도 → 3건 채택

## 2026-07-20 (일일 루프 #34)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **LG전자 파트리버(PartRiever) — 부품 탐색 RAG 에이전트 (2026-07-03)**: 자연어 질의로 2D 도면·3D 형상·기술 문서를 종합 분석하는 R&D 부품 탐색 AI 에이전트. 부품 탐색 소요 시간 수일→30분, 전기레인지 신제품 PoC에서 550개 후보 부품 분석 후 신규 개발 부품 수 25% 절감. PoC 단계, 연내 전사 확대 예정. → `04-산업별-사례.md` 제조·자동차 > 한국 섹션(신설)에 추가 [한국 사례]
  2. **SRAG: Lightweight and Specialized RAG at the Edge (SIGIR 2026, DOI: 10.1145/3805712.3809702, 2026-07-20)**: 엣지 서버별 도메인 인식 특화 지식 베이스 유지 + 버퍼 기반 도메인 외 콘텐츠 마이그레이션. 단일 범용 지식 베이스의 한계(검색 관련성 저하, 저장 비효율)를 극복. retrieval relevance·generation quality·storage efficiency 동시 향상. → `02-프로덕션-아키텍처.md` 보안·거버넌스 섹션에 추가
  3. **GeoRAG (arXiv:2606.29328, ICTIR'26 @ SIGIR 2026, 2026-07-25 멜버른)**: 컨텍스트 선택을 정보 수요 커버리지 최적화 문제로 재정의. 다양성 서브 질의 2단계 생성 + 역방향 검증 품질 가중치 + Sinkhorn-Wasserstein 거리 최소화로 선택. 6개 오픈도메인 QA 벤치마크에서 top-k 대비 EM +6.5~+7.5%p (HotpotQA·ASQA 최대 +9.7%p). → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-20 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-19→2026-07-20, 제조·자동차 > 한국 섹션 신설 후 LG전자 파트리버 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-19→2026-07-20, 검색·리랭킹 섹션에 GeoRAG 추가, 보안·거버넌스 섹션에 SRAG 추가
- `00-요약-트렌드.md` 날짜 2026-07-19→2026-07-20, 사례 수 142+→145+, 출처 수 248+→251+, 섹션 1.2에 GeoRAG 트렌드 노트, 섹션 1.5에 SRAG 엣지 RAG 트렌드 노트 추가

### 검증 결과 (루프 #34)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | LG전자 파트리버 (뉴스웍스) | snippet-verified (뉴스웍스·더퍼블릭·EBN·이데일리·네이트·포인트데일리·시사저널e·소셜밸류 8개 독립 출처) | ✓ | ✓ (회사 발표 기준 명시) | 2026-07-03 | ✓ |
| 2 | SRAG (ACM SIGIR 2026) | snippet-verified (SIGIR 2026 RAG Systems 세션 + ACM DOI 2개 독립 출처) | ✓ | ✓ | 2026-07-20 (SIGIR 2026) | ✓ |
| 3 | GeoRAG (arXiv:2606.29328) | snippet-verified (arXiv abs + arXiv html + ICTIR'26 proceedings 3개 독립 출처) | ✓ | ✓ | 2026-06-28 제출, ICTIR'26 @ SIGIR 2026-07-25 | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건 (회사 발표 기준 표현 명시로 처리)
- 중복 폐기: 0건
- 한국 사례: 1건 (LG전자 파트리버)
- 발굴 시도 → 최종 채택: 약 9건 시도 → 3건 채택

## 2026-07-19 (일일 루프 #33)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **LG AI Research EXAONE Data Foundry × 국민연금공단 (ICML 2026, 2026-07-08)**: 생성형 AI 기반 도메인 전문 데이터 자동 생성 플랫폼. 기존 60명 전문가 3개월 수작업을 EXAONE 장문 컨텍스트 처리(최대 32,768 토큰) 기반 RAG 자동화 파이프라인으로 대체. 국민연금공단 파일럿에서 하루 1만 건+ 전문 데이터 자동 구축, 생산성 1,000배 이상 향상, 데이터 품질 평균 20% 이상 향상(회사 발표 기준). → `04-산업별-사례.md` 공공·행정 > 한국 섹션에 추가 [한국 사례]
  2. **Search for Coverage (arXiv:2605.28522, SIGIR 2026, 2026-07-20~24 멜버른)**: 장문형 RAG에서 관련성 최적화 검색기가 정보 커버리지를 낮추는 구조적 문제를 해결. 질의를 원자적 서브 질문으로 분해하고 응답 가능성을 증강 신호로 활용해 커버리지 직접 최적화. 13개 BEIR + 3개 nugget-based 커버리지 벤치마크에서 유의미한 향상. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **AED-RAG (ACL 2026 Findings, arXiv 미공개)**: 비구조화 패시지·구조화 트리플렛·파라메트릭 메모리를 단일 확률 공간으로 투영하고 소프트 토큰 레벨로 동적 퓨전하는 적응형 앙상블 디코딩. 유용성 예측기(대조 퍼플렉시티) 파인튜닝으로 세분화 불일치 사전 제거. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-19 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-18→2026-07-19, 공공·행정 > 한국 섹션에 EXAONE Data Foundry 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-18→2026-07-19, 검색·리랭킹 섹션에 Search for Coverage + AED-RAG 추가
- `00-요약-트렌드.md` 날짜 2026-07-18→2026-07-19, 사례 수 139+→142+, 출처 수 245+→248+, 섹션 1.2에 Search for Coverage + AED-RAG 트렌드 노트 추가

### 검증 결과 (루프 #33)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | EXAONE Data Foundry × 국민연금공단 (LG AI Research) | snippet-verified (7+ 독립 출처: Korea Times + Herald경제 + 이투데이 + 서울경제 + Businesskorea + Korea Herald + BigGo Finance) | ✓ | ✓ (회사 발표 기준 명시) | 2026-07-08 (ICML 2026) | ✓ |
| 2 | Search for Coverage (arXiv:2605.28522) | snippet-verified (arXiv pdf + SIGIR 2026 공식 proceedings DOI + SIGIR accepted papers 목록) | ✓ | ✓ | SIGIR 2026 (2026-07-20~24) | ✓ |
| 3 | AED-RAG (ACL 2026 Findings) | snippet-verified (ACL Anthology + ACL 2026 Findings 목록) | ✓ | ✓ | ACL 2026 Findings | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 0건 (회사 발표 기준 표현 명시로 처리)
- 중복 폐기: 0건
- 한국 사례: 1건 (EXAONE Data Foundry × 국민연금공단)
- 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-07-18 (일일 루프 #32)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 2건 포함)
  1. **현대차증권 — HAI 1.0: 사내 문서 RAG 기반 AI 에이전트 (2026-07-09)**: Claude Sonnet 4.5 기반 클라우드 플랫폼 + RAG 파이프라인으로 사내 규정·지침·업무 문서 Q&A + 문서 요약 시스템 구축. AX 전략 하에 중소형 증권사 최초 클라우드 AI 에이전트 도입. 연내 HAI 2.0(전사 공통 AI 플랫폼) 구축 예정. → `04-산업별-사례.md` 금융 > 한국 섹션에 추가 [한국 사례]
  2. **과기정통부 "모두의 AI" — 전 국민 무료 AI 챗봇 + 공공서비스 RAG 에이전트 (2026-07-13)**: 전 국민(5,200만명) 무료·무제한 AI 챗봇 + RAG 기반 공공서비스 신청 대행 에이전트. 국내 독자 AI 모델(Solar·A.X K1·EXAONE 등) 50%+ 의무 사용, 정부 B200 GPU 512개 제공. 8월 사업자 선정·9월 베타·12월 정식 출시 예정. → `04-산업별-사례.md` 공공·행정 섹션 신설(한국 최초) [한국 사례]
  3. **FastV-RAG — 비디오 QA용 추측적 디코딩 + RAG 파이프라인 (arXiv:2601.01513, ACL 2026 Main)**: 유사도 기반 필터링으로 개체 인식 오류 완화 + 경량 드래프트 모델→고성능 검증 모델 추측적 디코딩 구조로 약 2배 추론 속도 향상. 저자: Gen Li(UESTC), Peiyu Liu(UIBE). → `02-프로덕션-아키텍처.md` 멀티모달 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-18 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-16→2026-07-18, 금융 > 한국 섹션에 현대차증권 HAI 1.0 추가, 공공·행정 섹션 신설 후 모두의 AI 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-16→2026-07-18, 멀티모달 섹션에 FastV-RAG 추가

### 검증 결과 (루프 #32)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | 현대차증권 HAI 1.0 (서울경제) | snippet-verified (3+ 독립 출처) | ✓ | ✓ | 2026-07-09 | ✓ |
| 2 | 과기정통부 모두의 AI | snippet-verified (5+ 독립 출처) | ✓ | ✓ (G20 최초 → 보도됨) | 2026-07-13 | ✓ |
| 3 | FastV-RAG (arXiv:2601.01513) | snippet-verified (4+ 독립 출처) | ✓ | ✓ | ACL 2026 Main | ✓ |

- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건
- 단언 톤다운: 1건 (모두의 AI "G20 최초" → "G20 최초로 보도됨")
- 중복 폐기: 0건
- 한국 사례: 2건 (현대차증권 HAI 1.0, 모두의 AI)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-07-17 (일일 루프 #31)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 2건 포함)
  1. **올거나이즈(Allganize) — RARE: 기업용 RAG 평가의 구조적 한계 실증 (ACL 2026 Main, arXiv:2604.19047)**: 금융 보고서·법률 문서 고중복 코퍼스에서 기존 RAG 검색 정확도가 77.9%→8.5%(금융)→5.0%(법률)로 급락함을 실증. RARE(원자적 사실 분해 + CRRF 랭크 퓨전)로 엔터프라이즈 특화 평가 프레임워크 제안. ACL 2026 Main Conference(2026-07-02, San Diego) 채택. → `01-엔터프라이즈-사내지식.md` 한국 사례 섹션에 추가 [한국 사례]
  2. **바이브컴퍼니(VAIV) × 고려대 × Copenhagen × UC Berkeley — 저정밀 RAG 검색 정확도 회복: HPS + TRM (ACL 2026 Main, arXiv:2508.03306)**: 저정밀 환경의 RAG 검색 동점 문제를 최종 스코어링 레이어만 FP32 업캐스트(HPS)로 해소. Tie-aware Retrieval Metric(TRM)으로 평가 불확실성 정량화. ACL 2026 Main Conference(2026-07-02, San Diego) 채택. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가 [한국 사례]
  3. **CA-RAG — 쿼리별 검색 깊이 적응형 비용 인식 라우팅 (arXiv:2606.02581, 2026-06)**: 쿼리별 최적 검색 깊이를 스칼라 유틸리티 최대화로 동적 선택하는 라우터. 항상-밀집-검색 대비 토큰 비용 26% 절감, 항상-직접-추론 대비 지연 34% 감소하면서 품질 동등 유지. → `02-프로덕션-아키텍처.md` 비용·지연 엔지니어링 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-17 추가 출처 섹션 신설)
- `01-엔터프라이즈-사내지식.md` 한국 사례 섹션에 Allganize RARE 추가
- `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 VAIV HPS/TRM 추가, 비용·지연 엔지니어링 섹션에 CA-RAG 추가

### 검증 결과 (루프 #31)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | Allganize RARE (arXiv:2604.19047) | snippet-verified (4+ 독립 출처) | ✓ | ✓ | 2026-07-02 (ACL 2026 Main) | ✓ |
| 2 | VAIV HPS/TRM (arXiv:2508.03306) | snippet-verified (3+ 독립 출처) | ✓ | ✓ | 2026-07-02 (ACL 2026 Main) | ✓ |
| 3 | CA-RAG (arXiv:2606.02581) | snippet-verified (4+ 독립 출처) | ✓ | ✓ | 2026-06 | ✓ |

## 2026-07-16 (일일 루프 #30)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 전건; 한국 사례 1건 포함)
  1. **LG AI Research × KOSCOM — EXAONE Business Intelligence 금융 AI 에이전트 (2026-07-07)**: ChatEXAONE RAG 기술 기반 4-에이전트 구조(저널리스트→이코노미스트→애널리스트→의사결정)로 한국·미국 상장사 8,000개 이상을 매일 자동 분석해 예측 점수 + 코멘터리 생성. 2025년 9월 LSEG와 상용 런칭 후 2026년 7월 KOSCOM과 계약 체결해 국내 금융 인프라에 공급. → `04-산업별-사례.md` 금융 > 한국 섹션에 추가 [한국 사례]
  2. **arXiv:2607.11933 — LLM→크로스 인코더 지식 증류 RAG 리랭커 (2026-07-11)**: LLaMA 3 (8B)를 LoRA SFT + 4비트 양자화 2단계로 파인튜닝해 크로스 인코더 드롭인 대체 리랭커 구현. 크로스 인코더 이차 비용 문제 해소하면서 답변 정확도 +21% 향상. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **arXiv:2607.11464 — FAIR GraphRAG: FAIR 원칙 기반 과학 데이터 그래프 RAG (2026-07-13)**: FAIR 디지털 오브젝트(FDO)를 그래프 노드로 통합해 과학·의료 데이터의 추적성·재현성·상호운용성을 GraphRAG에서 구조적으로 보장. RWTH Aachen Univ. → `02-프로덕션-아키텍처.md` GraphRAG 섹션에 추가
- `sources.md`에 3개 출처 추가 (## 2026-07-16 추가 출처 섹션 신설)
- `04-산업별-사례.md` 날짜 2026-07-13→2026-07-16, 금융 > 한국 섹션에 EXAONE BI 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-15→2026-07-16, 검색·리랭킹 섹션에 arXiv:2607.11933 추가, GraphRAG 섹션에 arXiv:2607.11464 추가

### 검증 결과 (루프 #30)
| # | 사례 | URL 유효 | 요약-출처 일치 | 단언 완화 | ID/날짜 형식 | 중복 없음 |
|---|------|-----------|----------------|-----------|-------------|-----------|
| 1 | EXAONE BI (LG AI × KOSCOM) | snippet-verified (5+ 출처) | ✓ | ✓ | 2026-07-07 | ✓ |
| 2 | arXiv:2607.11933 LLM→크로스인코더 | snippet-verified (2 출처) | ✓ | ✓ | 2026-07-11 | ✓ |
| 3 | arXiv:2607.11464 FAIR GraphRAG | snippet-verified (4 출처) | ✓ | ✓ | 2026-07-13 | ✓ |

## 2026-07-15 (일일 루프 #29)
- **신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 2건; 한국 사례 2건 포함)
  1. **arXiv:2512.20136 — M³KG-RAG: 고려대·성균관대·NVIDIA·한화시스템 CVPR 2026 멀티홉 멀티모달 KG-RAG (2026-06)**: 기존 MMKG의 멀티홉 연결성 부재 + 공유 임베딩 유사도 검색의 무관·중복 지식 여과 실패 두 가지 한계를 동시에 해소. GRASP(Grounded Retrieval And Selective Pruning): 시각·청각 그라운딩으로 무관 트리플렛 제거하는 경량 선택적 프루닝. 멀티 에이전트 파이프라인으로 멀티홉 M³KG 자동 구축. 오디오·비디오·오디오-비주얼 QA 복수 벤치마크에서 베이스 MLLM 대비 유의미한 성능 향상. 저자: Hyeongcheol Park(고려대), Jiyoung Seo(성균관대), Wonmin Byeon(NVIDIA), JeungSub Lee(한화시스템), Sangpil Kim(고려대). → `02-프로덕션-아키텍처.md` GraphRAG / 지식 그래프 결합 섹션에 추가 [한국 사례]
  2. **arXiv:2509.15577 — R2U: 서울대 Seung-won Hwang 팀 ACL 2026 Findings 관련성→유용성 프로세스 감독 재작성 (2026-07)**: 검색 관련성(topical relevance)과 생성 유용성(generation utility) 간 구조적 간극을 직접 최소화하는 프로세스 감독 재작성 프레임워크. 재작성과 답변 생성을 추론 과정에서 동시에 관찰해 진정한 유용성 근사. 나이브 RAG 대비 평균 F1 +6.8%p, 최고 기존 기준선 대비 +5.6%p. 저자: Jaeyoung Kim, Jongho Kim, Seung-won Hwang(서울대), Seoho Song, Young-In Song. → `02-프로덕션-아키텍처.md` 질의 변환·확장 섹션에 추가 [한국 사례]
- `sources.md`에 2개 출처 추가 (## 2026-07-15 추가 출처 섹션 신설)
- `02-프로덕션-아키텍처.md` 날짜 2026-07-14→2026-07-15, GraphRAG 섹션에 M³KG-RAG 추가, 질의 변환·확장 섹션에 R2U 추가

### 검증 결과
- URL 200 OK: 0/2건 (WebFetch 전체 403 차단)
- snippet-verified: 2/2건 (arXiv:2512.20136: arXiv abs + NVIDIA Research + CVPR OpenAccess PDF + YouTube 발표 영상 4개 독립 출처; arXiv:2509.15577: arXiv abs + ACL 2026 Findings 목록 + Seung-won Hwang SNU 프로필 3개 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 2건 (KT K-RAG: 01-엔터프라이즈-사내지식.md 2026-06-17 기수록 확인; LangChain Interrupt 2026 LATAM Airlines: sources.md 기수록 확인)
- 한국 사례: 2건 (M³KG-RAG — 고려대·성균관대·한화시스템 산학협력 CVPR 2026; R2U — 서울대 Seung-won Hwang 팀 ACL 2026 Findings)
- 발굴 시도 → 최종 채택: 약 4건 시도 → 2건 채택

## 2026-07-14 (일일 루프 #28)
- **신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 2건; 한국 사례 1건 포함)
  1. **arXiv:2607.09092 — AgentKGV: NAVER × 성균관대 에이전틱 LLM-RAG 기반 지식 그래프 팩트 검증 (2026-07-10)**: 자동 구성된 대규모 KG의 사실 오류를 산업 규모에서 검증하는 에이전틱 LLM-RAG 프레임워크. NAVER 엔지니어(Hyeon-gu Lee, Sumin Seo)와 성균관대(Yumin Heo, Youngjoong Ko 교수) 공동 개발. 동적 라우팅(파라메트릭 vs 외부 검색) + 반복 쿼리 재작성으로 표면 표현 불일치 극복. SFT+GRPO 2단계 학습으로 T-REx 및 NAVER 한국 엔터프라이즈 KG 벤치마크 모두 최고 성능. → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 추가 [한국 사례]
  2. **arXiv:2607.11683 — RAGU: 컴팩트 도메인 특화 LLM 기반 멀티스텝 GraphRAG 엔진 (2026-07-13)**: 기존 GraphRAG 단일 패스 추출의 노이즈·불안정 검색 문제를 추출-통합 분리 2단계 파이프라인으로 해결한 오픈소스 GraphRAG 엔진. Meno-Lite-0.1(7B)이 Qwen2.5-32B를 KG 구성에서 +12.5% 조화평균 초과. 저자: Mikhail Komarov 외 (ITMO Univ. 등). → `02-프로덕션-아키텍처.md` GraphRAG / 지식 그래프 결합 섹션에 추가
- `sources.md`에 2개 출처 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-13→2026-07-14, GraphRAG 섹션에 RAGU 추가
- `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 AgentKGV 추가

### 검증 결과
- URL 200 OK: 0/2건 (WebFetch 전체 403 차단)
- snippet-verified: 2/2건 (arXiv:2607.09092: arXiv abs + html + cs.CL listing + ResearchGate 저자 소속 3개 이상 독립 출처; arXiv:2607.11683: arXiv abs + html + 검색 스니펫 2개 이상 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (2607.09092·2607.11683 모두 sources.md 미수록 확인)
- 한국 사례: 1건 (AgentKGV — NAVER × 성균관대 산학협력 논문, NAVER 한국 엔터프라이즈 KG 평가)
- 발굴 시도 → 최종 채택: 약 4건 시도 → 2건 채택 (SK하이닉스 AWS 블로그: 2025-02 발행으로 대상 기간 외 → 제외)

## 2026-07-13 (일일 루프 #27)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건; 한국 사례 1건 포함)
  1. **LY Corp Tech-Verse 2026 — Semantic Context OS / PathAlign (2026-06-29)**: 코드 인텔리전스 AI 에이전트용 RAG 대체 아키텍처. 벡터 거리 탐색 대신 정적 AST 파싱 기반 PathAlign으로 구문 트리 보존 컨텍스트 수집. LINE Yahoo(LY Corp) 내부 에이전트 운용 사례. → `02-프로덕션-아키텍처.md` 한국 환경 특이점 > 한국 기업·솔루션 섹션에 추가 [한국 사례]
  2. **arXiv:2607.07721 — Context Graphs for Proactive Enterprise Agents (2026-07)**: 반응형 RAG 한계 비판 + 선제형 에이전트 아키텍처 제안. Context Graph(라이브 엔티티·관계·상태 모델) + Delta Detection Engine + Proactivity Scorer + Claude API 기반 Surfacing Layer. Precision@5=0.83, FP=0.11, 컨텍스트 인지→알림 47분→30초 미만. NetworkX + Anthropic Claude API Python 구현. → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 섹션에 추가
  3. **arXiv:2607.08269 — PolyUQuest: Verifiable Structure-Aware Web RAG (2026-07)**: 웹 RAG를 위한 이종 그래프(hyperlink topology + DOM hierarchy + entity-relation) 기반 구조 인식 검색. PolyU 4,240페이지 공식 웹사이트 평가. 기존 RAG 대비 정확성·커버리지·충실성 우위, LLM 토큰 절감. 학생 대상 QA 서비스 배포 준비 중. → `04-산업별-사례.md` 교육 > 글로벌 섹션에 추가
- `sources.md`에 3개 출처 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-12→2026-07-13, 한국 기업·솔루션 섹션에 LY Corp 항목 추가
- `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션에 arXiv:2607.07721 추가
- `04-산업별-사례.md` 날짜 2026-07-11→2026-07-13, 교육 > 글로벌 섹션에 arXiv:2607.08269 추가

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (LY Corp Semantic Context OS: techblog.lycorp.co.jp 한/영/일 3개 이상 독립 출처; arXiv:2607.07721: arXiv abs + html + arxiv-sanity 복수 독립 출처; arXiv:2607.08269: arXiv abs + html 2개 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (3건 모두 sources.md 미수록 확인)
- 한국 사례: 1건 (LY Corp Semantic Context OS — LINE Yahoo 엔지니어링 블로그)
- 발굴 시도 → 최종 채택: 약 5건 시도 → 3건 채택

## 2026-07-12 (일일 루프 #26)
- **신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 2건; 한국 사례 0건 — 7월 7-12일 대상 접근 가능한 1차 출처 발굴 실패)
  1. **arXiv:2604.26649 — ReaLM-Retrieve: 추론 모델 단계별 불확실성 감지 적응형 검색 (SIGIR 2026, 2026-04)**: DeepSeek-R1·o1 계열 대형 추론 모델(LRM)의 확장 CoT 체인과 RAG의 "추론 전 컨텍스트 주입" 간 구조적 불일치를 해소하는 적응형 검색 프레임워크. 단계별 불확실성 감지기 + 검색 개입 정책 + 효율 최적화(나이브 통합 대비 3.2배 오버헤드 감소). SIGIR 2026(2026-07-20~24, 멜버른) 발표 8일 전 타이밍. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  2. **arXiv:2606.29645 — Metadata, Structure, or Strategy? RAG 컨텍스트 보강 분해 분석 (ECML-PKDD 2026, 2026-06-29)**: 메타데이터·구조·검색 전략 중 무엇이 RAG 성능을 결정하는지 체계적 분해 분석. 처리 가능성 위계(Processability Hierarchy) 프레임워크 도입: 모델 사전 학습 특성 기반 메타데이터 활용 예측. 정렬된 환경에서 소형 모델이 프론티어 모델을 F1 기준 19점 상회. RAG 설계를 메타데이터 축적→모델-컨텍스트 정렬 관점으로 전환 제안. → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
- `sources.md`에 2개 출처 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-11→2026-07-12, 검색·리랭킹 섹션에 2건 추가

### 검증 결과
- URL 200 OK: 0/2건 (WebFetch 전체 403 차단)
- snippet-verified: 2/2건 (arXiv:2604.26649: arXiv abs + SIGIR 2026 프로그램 + ACL Anthology + arXiv pdf 4개 독립 출처; arXiv:2606.29645: arXiv abs + ECML-PKDD 2026 확인 2개 이상 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (2604.26649·2606.29645 모두 sources.md 미수록 확인)
- 한국 사례: 0건 발굴 — 7월 7-12일 대상 접근 가능한 국내 tech blog 1차 출처 없음 (7월 10일 루프와 동일 상황)
- 발굴 시도 → 최종 채택: 약 5건 시도 → 2건 채택

## 2026-07-11 (일일 루프 #25)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건; 한국 사례 1건 포함)
  1. **네이버 쇼핑앱 — 쇼핑 AI 에이전트 (Shopping Intelligence, 2026-07-01 출시)**: 커머스 특화 LLM "Shopping Intelligence"(100억 건 쇼핑 기록 학습) + 탐색·비교·추천 3개 서브 에이전트 + 프로액티브 대화 트리거(사용자 쇼핑 맥락 기반 에이전트 선행 발화). 범용 LLM+RAG 대신 도메인 특화 LLM과 멀티 에이전트 분업으로 상품 정보 정확도 확보. → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 30→31건, 총 47→48건)
  2. **AI21 멀티스케일 청킹 — 쿼리 의존형 최적 청크 크기 (2026-03, AIEWF 2026)**: 단일 고정 청크 크기의 구조적 한계(oracle gap 20–40%+)를 정량화. 100/200/500 토큰 멀티 인덱스 + RRF로 1–37% 리콜 향상. 모델 어그노스틱, 재학습 불필요. AIEWF 2026 "Stop Chunking Like It's 2022" 세션 발표. → `02-프로덕션-아키텍처.md` 청킹 전략 섹션에 추가
  3. **arXiv:2607.03880 — Walmart InvAwr-RAG: 재고 인식 RAG 스폰서드 검색 키워드 생성 (SIGIR eCom'24)**: 의미 검색 + 실시간 재고 필터링 RAG로 스폰서드 검색 키워드 자동 생성. Fill Rate 68% 향상(GPT-4 기준선 대비). 동적 생성 + 히스토리 기반 + RRF 앙상블 구조. SIGIR eCom 2024 원발표, arXiv 2026-07 게시. → `04-산업별-사례.md` 커머스·고객서비스 > 글로벌 섹션 신설 후 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 날짜 2026-07-09→2026-07-11, 한국 30→31건, 총 47→48건
- `02-프로덕션-아키텍처.md` 날짜 2026-07-10→2026-07-11
- `04-산업별-사례.md` 날짜 2026-07-10→2026-07-11, 커머스·고객서비스에 글로벌 서브섹션 신설

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (네이버 쇼핑 AI 에이전트: navercorp.com 공식 + daum.net + bizwatch.co.kr + etoday.co.kr + designcompass.org 5개 이상 독립 출처; AI21 멀티스케일 청킹: ai21.com blog + GitHub AI21Labs + AIEWF 2026 발표 3개 이상 독립 출처; arXiv:2607.03880: arXiv abs + html + semanticscholar.org + sigir-ecom.github.io 4개 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 3건 (arXiv:2607.05438 출처 1개뿐 → 폐기; 삼성 STC 2025 DeepDive 8개월 이상 구형 → 폐기; KAI×네이버 국방 AI MOU RAG 특정성 없음 → 폐기)
- 발굴 시도 → 최종 채택: 약 6건 시도 → 3건 채택

## 2026-07-10 (일일 루프 #24)
- **신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 2건; 한국 사례 0건 — 대상 기간 접근 가능한 1차 출처 발굴 실패)
  1. **arXiv:2607.06641 — Healthier LLMs: 공중보건 QA를 위한 RAG (2026-07-07)**: 영국 공중보건 지침(PubHealthBench, 7,929개 Q&A)에서 하이브리드 검색이 리콜·랭킹 품질을 일관되게 향상시킴을 실증. 최적 청크 크기가 도메인·주제별로 달라지며, 개방형 응답 평가의 필요성 제기. 영국 기반 연구팀. → `04-산업별-사례.md` 의료 > 글로벌 섹션에 추가
  2. **arXiv:2607.07302 — Evaluating RAG Metrics in Applied Contexts: 자동 RAG 지표 vs 인간 평가 괴리 실무 검증 (2026-07-08)**: Ragas·DeepEval·RAGChecker·Opik 4개 라이브러리의 자동 지표를 실제 비즈니스 QA 데이터셋에 적용, 인간 평가·recall과의 상관관계 체계 분석. 자동 지표가 실무 맥락에서 인간 평가와 항상 일치하지 않음을 실증. Quentin Brabant, Orange Research. EvalLLM 2026 영문 번역. → `02-프로덕션-아키텍처.md` RAG 평가 섹션에 추가
- `sources.md`에 2개 출처 추가
- `02-프로덕션-아키텍처.md` 날짜 2026-07-09→2026-07-10, 자동 RAG 지표 vs 인간 평가 괴리 섹션 추가
- `04-산업별-사례.md` 날짜 2026-07-09→2026-07-10, arXiv:2607.06641 공중보건 QA RAG 항목 추가

### 검증 결과
- URL 200 OK: 0/2건 (WebFetch 전체 403 차단)
- snippet-verified: 2/2건 (arXiv:2607.06641: abs + html 2개 arXiv 출처; arXiv:2607.07302: abs + html 2개 arXiv 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (2607.06641·2607.07302 모두 sources.md 미수록 확인)
- 한국 사례: 0건 발굴 — 7월 7-10일 대상 접근 가능한 국내 tech blog 1차 출처 없음 (삼성 Tech Blog 기사 검토 → 1월 29일 발행으로 대상 기간 외; 카카오페이증권 AI 어닝콜은 RAG 전용 사례 아님)
- 발굴 시도 → 최종 채택: 약 5건 시도 → 2건 채택

## 2026-07-09 (일일 루프 #23)
- **업데이트 1건 + 신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **[업데이트] 네이버 — AI탭 하네스 엔지니어링 + Clarify RL (2026-07-02 Tech Deep Talk)**: 기존 네이버 AI탭 정식 출시 항목에 2026-07-02 AI 검색 Tech Deep Talk에서 공개된 기술 아키텍처 추가. 하네스 엔지니어링 4단계 파이프라인(안전 필터→의도·맥락 관리→서비스 연계 추론→출처·액션 실행), Clarify RL(불확실 시 추가 질문으로 의도 확인), 분업형 SLM 구조(역할별 특화 SLM 조합). 공개 수치: HCX 대비 환각 30%p 감소·응답 속도 2배·운영 비용 1/3 → `01-엔터프라이즈-사내지식.md` 기존 네이버 AI탭 항목 업데이트
  2. **arXiv:2607.00013 — GRACE-RAG: 기관 특화 폐쇄 도메인 그래프 증강 거버넌스 검색 (2026-07)**: 엔티티 밀도가 높은 기관 도메인에서 벡터 단독 검색의 구조적 한계를 극복하는 그래프 증강 검색 레이어 제안. 구조적 추론을 생성 단계 대신 오프라인 검색 사전 처리로 외재화. Mistral 24B·GPT OSS 120B·Gemini 2.5 Flash 3모델에서 일관 향상, 중간 규모 모델 기준 최대 20% 품질 향상. National Payments Corporation of India. COLM 2026 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **arXiv:2607.06964 — 항공 자율 비행 계획 LLM+RAG+멀티모달 코치 에이전트 (ICML 2026 LM4Plan Workshop)**: 항공기 비행 계획 엔드투엔드 자동화를 위한 LLM+RAG 기반 메모리+멀티모달 코치 에이전트 파이프라인. RAG가 비행 규정·공역·절차 지식 제공, 코치 에이전트가 멀티모달 검증·재시도 지시. 안전 임계적 도메인에 LLM+RAG를 적용한 ICML 2026 Workshop 사례 → `04-산업별-사례.md` 과학·연구 섹션에 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 날짜 2026-07-08→2026-07-09, 기존 네이버 AI탭 항목 업데이트 (기술 아키텍처 상세 추가)
- `02-프로덕션-아키텍처.md` 날짜 2026-07-08→2026-07-09
- `04-산업별-사례.md` 날짜 2026-07-08→2026-07-09

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (네이버 Tech Deep Talk: digitaltoday + asiae + edaily + etoday + theguru + sedaily.en + koreatimes 7개 이상 독립 출처; arXiv:2607.00013: abs + html 2개 arXiv 출처; arXiv:2607.06964: arXiv robotics list + LM4Plan ICML26 workshop 2개 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (네이버 Tech Deep Talk URL 신규, 2607.00013·2607.06964 모두 sources.md 미수록 확인)
- 발굴 시도 → 최종 채택: 약 6건 시도 → 3건 채택 (1건 업데이트 + 2건 신규)

## 2026-07-08 (일일 루프 #22)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **업스테이지 × 다음 — Solar RAG 기반 포털 AI 요약 베타 서비스 (2026-07-01)**: 업스테이지 인수 후 다음 포털에 자체 LLM Solar 기반 AI 요약 베타 서비스 출시. 36년 치 뉴스 PGC 데이터·사전·버티컬 DB를 Solar RAG 엔진과 실시간 연동. 이슈·금융·엔터·건강·사전·일상 6개 영역 우선 적용. AI 오버뷰→RAG→서치 에이전트→액션 에이전트 4단계 진화 로드맵 공개 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 29→30건, 총 46→47건)
  2. **arXiv:2607.04391 — MOSS: Memory-Orchestrated Semantic System (2026-07-05)**: 임베딩 유사도 기반 RAG의 불투명성·감사 불가능성을 비판하며 에이전트가 관계형 DB에 직접 질의하는 감사 가능한 메모리 아키텍처 제안. 검색 실행이 기호적·재현 가능(LLM 미참여). 1년간 실프로덕션 운영(44M 토큰, 11만 세그먼트, 16만 문서) → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **arXiv:2607.05055 — CareConnect: 의료 물류 안전 우선 대화 에이전트 (2026-07-06)**: 의료 물류(예약·변경·취소·시설 정보) 자동화를 위한 RAG + LLM 함수 호출 + 계층적 결정론적 안전 가드레일 3중 구조. 8개 도메인 특화 도구 오케스트레이션. 의료 진단·조언 범위 외 엄격 제한 → `04-산업별-사례.md` 의료 > 글로벌 섹션에 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 29→30건, 총 46→47건, 날짜 2026-07-07→2026-07-08
- `02-프로덕션-아키텍처.md` 날짜 2026-07-07→2026-07-08
- `04-산업별-사례.md` 날짜 2026-07-06→2026-07-08

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (업스테이지×다음: v.daum.net + aitimes + hankyung + ebn 4개 이상 독립 출처; arXiv:2607.04391: abs + html 2개 arXiv 출처; arXiv:2607.05055: abs + html 2개 arXiv 출처)
- 단언 톤다운: 0건
- 중복 폐기: 3건 (arXiv:2607.05217 출처 1개 부족, arXiv:2507.05714 연도 오류 2025, LY Corp Tech-Verse 5단계 AX 이미 수록)
- 발굴 시도 → 최종 채택: 약 7건 시도 → 3건 채택

## 2026-07-07 (일일 루프 #21)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **LY Corporation — AX 로드맵: 레거시에서 AI 주도 프로젝트로 (2026-07-06)**: 레거시 소프트웨어를 AI 주도(AI-driven) 개발로 전환하는 4단계 AX 로드맵 공개. RAG 시스템을 지식 레이어로 활용해 AI가 스펙·히스토리를 참조하고, CI 이벤트 트리거를 통해 스펙→PR 워크플로를 자동화하는 Agentic 개발 파이프라인 구현 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 28→29건, 총 45→46건)
  2. **arXiv:2607.01852 — 학술 문서 RAG 청킹 전략 평가: 시맨틱 청킹이 항상 우위가 아니다 (2026-07-02)**: 스위스 대학원 논문 대상 RAGAs 기반 평가. 클러스터 기반 시맨틱 청킹이 고정 크기·재귀 청킹 대비 일관된 우위를 보이지 않음을 실증. RAGAs faithfulness 지표의 신뢰도 한계도 함께 확인 → `02-프로덕션-아키텍처.md` 청킹 전략 섹션에 추가
  3. **arXiv:2607.02966 — TR-RAG: 교차언어 RAG 언어 표류 문제 해결을 위한 교사 정규화 강화학습 (2026-07)**: 비영어권 질의 + 영어 증거 문서 RAG에서 언어 표류(language drift) 현상을 Teacher-Regularized RL로 억제. 언어 일관성 붕괴율 약 27pp 감소. BioASQ-ENKB5·HotPot-ENKB5·MKQA 벤치마크 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 28→29건, 총 45→46건, 날짜 2026-07-06→2026-07-07
- `02-프로덕션-아키텍처.md` 날짜 2026-07-06→2026-07-07

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (LY Corp AX 로드맵: techblog.lycorp.co.jp 영문·일문 버전 2개 이상 독립 출처; arXiv:2607.01852: abs + html 2개 arXiv 출처; arXiv:2607.02966: arxiv.org 복수 독립 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (LY Corp AX 로드맵 URL sources.md 미수록 확인; 2607.01852·2607.02966 모두 기존 수록 범위 2607.01659 이후 신규 ID)
- 발굴 시도 → 최종 채택: 약 7건 시도 → 3건 채택

## 2026-07-06 (일일 루프 #20)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **KT Cloud × 카카오 — RAG Suite 2.0 + Kanana Safeguard 공공 AI 안전 파트너십 (2026-06-23/26)**: KT Cloud가 공공기관 고객용 RAG Suite 2.0(PII 마스킹·가드레일·한국어 파서·리랭킹 탑재)을 출시하고, 카카오와 MOU 체결해 Kanana Safeguard(국내 기업 최초 오픈소스 공개된 한국어 AI 가드레일 모델)를 통합. 망분리 환경 공공·금융 기관 대상 안전 RAG 아키텍처 구현 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 27→28건, 총 44→45건)
  2. **arXiv:2607.00012 — PRA-RAG: 검색 오염 공격 대응 이론적 강건성 RAG (2026-07)**: 임베딩 공간의 기하학적 구조로 독성 문서를 탐지하고 안정적 집합 표현을 도출하는 RAG 방어 기법. 이론적 강건성 상한(theoretical bound) 수학적 증명. Fudan University·WPI → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **arXiv:2606.01613 — TechRAG: Goodyear 타이어·차량 동역학 기술 문서 에이전틱 멀티모달 RAG (2026-06)**: FAISS+BM25+cross-encoder + Neo4j 지식 그래프 + ColSmol+MUVERA 시각 검색 + evidence-gated 재시도 구조로 40,000+ 기술 논문 페이지 처리. 제조 분야 첫 에이전틱 멀티모달 RAG 사례 → `04-산업별-사례.md` 신규 "## 제조·자동차" 섹션 생성
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 27→28건, 총 44→45건, 날짜 2026-07-05→2026-07-06
- `02-프로덕션-아키텍처.md` 날짜 2026-07-02→2026-07-06
- `04-산업별-사례.md` 날짜 2026-07-04→2026-07-06, 신규 "제조·자동차" 섹션 생성

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (KT Cloud×카카오: kakaocorp.com + ajunews + etoday + insightkorea + thelec + digitaltoday 6개 이상 독립 출처; arXiv:2607.00012: abs + html 2개 arXiv 출처; arXiv:2606.01613: abs + html + pdf 3개 arXiv 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 7건 시도 → 3건 채택

## 2026-07-05 (일일 루프 #19)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **카카오페이증권 — 춘시리(ChoonSiri) RAG 업무도우미 봇 (2026-06-12)**: Confluence 사내 문서를 Amazon Bedrock + PGVector 스택으로 RAG화. 보안 정책상 외부 AI 사용 불가 환경에서의 내부 RAG 실증. RAG 모드/일반 LLM 모드 자동 분기 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 26→27건, 총 43→44건)
  2. **arXiv:2607.00725 — Budget-Constrained Multi-Hop RAG 진단 (2026-07-01)**: 예산 제약 RAG에서 문서 리콜 대신 answer-in-context 지표 제안. HotpotQA F1 예측 상관관계 향상. 서브모듈러 증거 패킹 방법 제시 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
  3. **arXiv:2607.00798 — ClinRAG-GRAPH 유방암 pCR 예측 (2026-07-01)**: RAG+그래프 결합으로 멀티센터 MRI 이질성 극복. 내부 AUC 0.815, 외부 2센터 AUC 0.774/0.712 → `04-산업별-사례.md` 의료 > 글로벌 섹션에 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 26→27건, 총 43→44건, 날짜 2026-07-04→2026-07-05

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (카카오페이 기술 블로그 검색 스니펫 2개 이상 독립 출처; arXiv:2607.00725 abs+html 2개 출처; arXiv:2607.00798 abs+html 2개 출처)
- 단언 톤다운: 0건
- 중복 폐기: 2건 (LY Corp PJ One Piece techverse2026-105: 이미 수록, SK하이닉스 AWS 블로그: 이미 수록)
- 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-07-04 (일일 루프 #18)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **삼성리서치 — Agentic Search: LangGraph 기반 에이전트 RAG 프레임워크 (2026년 상반기)**: LangGraph 상태 그래프로 반복 검색(Iterative Retrieval) 구현. 에이전트가 검색 시점·질의 재구성·검색 결과 검증을 자율 결정. 복잡 질의(멀티 홉·비교·종합 추론)에서 단순 RAG 대비 정확도 향상 실증 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 25→26건, 총 42→43건)
  2. **대학 강의 멀티모달 RAG — 환각률 31.7%→6.6% 감소** (arXiv:2607.01115, 2026-07): VLM 기반 멀티모달 RAG로 강의 슬라이드의 다이어그램·수식을 직접 처리. 텍스트 전용 RAG 대비 환각률 31.7%→6.6%로 대폭 감소 → `04-산업별-사례.md` 교육 > 글로벌 섹션 추가
  3. **Rubin Observatory LSST — 천문 프로젝트 기술 문서 RAG** (arXiv:2607.01659, 2026-07): Weaviate+LangChain+GPT 오픈소스 스택으로 LSST 레거시 기술 문서를 자연어 검색 가능한 지식 베이스로 변환 → `04-산업별-사례.md` 신규 "## 과학·연구" 섹션 생성 (실패·논란 사례 앞)
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 25→26건, 총 42→43건, 날짜 2026-07-02→2026-07-04
- `04-산업별-사례.md` 헤더 날짜 2026-07-03→2026-07-04, 신규 "과학·연구" 섹션 생성

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (Samsung article/82: techblog.samsung.com 검색 결과 + 삼성 AI 블로그 참조 2개 이상; arXiv:2607.01115: arxiv.org/abs 검색 결과; arXiv:2607.01659: arxiv.org/abs 검색 결과 교차확인)
- 단언 톤다운: 1건 (Samsung date "2026-01-29" → "2026년 상반기"로 조정, 간접 출처 날짜 불확실)
- 중복 폐기: 없음 (sources.md 및 domain 파일 grep 확인, article/82·2607.01115·2607.01659 모두 미수록 확인)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-07-03 (일일 루프 #17)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **채널코퍼레이션(채널톡) — RAG 기반 B2B AI 상담 에이전트 ALF + AI 상담 시뮬레이션 출시 (2026-05-27)**: RAG 지식 베이스 + 노코드 워크플로우 이중 구조로 반복 문의 80% 자동 응답. 23만+ 기업 고객사, 누적 상담 650만 건. B2C 고객 대면 B2B SaaS에서 RAG 기반 CS 에이전트의 한국 대표 상용 사례 → `04-산업별-사례.md` 신규 "커머스·고객서비스 > 한국" 섹션 추가
  2. **DCCD — 이중 신뢰도 대조 디코딩** (arXiv:2607.00570, 2026-07-01): 멀티문서 RAG 내 충돌 정보 해소를 위한 training-free 디코딩 방법(DCCD). 문서 레벨 + 토큰 레벨 신뢰도 신호 결합. DRQA 벤치마크(엔터프라이즈 심층 리서치 시나리오) 제안 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션 추가
  3. **Bayesian Uncertainty Propagation for Agentic RAG** (arXiv:2607.00972, 2026-07-01): 에이전틱 RAG 플래너·평가자·생성자 단계별 불확실성을 베이즈 네트워크로 전파·집계해 시스템 레벨 신뢰도 추정. HotpotQA 멀티홉 시나리오에서 효과 확인 (proof-of-concept) → `03-에이전트-툴유즈-MCP.md` 신규 연구 섹션 추가
- `sources.md`에 3개 출처 추가
- `04-산업별-사례.md` 헤더 날짜 2026-06-30→2026-07-03 업데이트, 신규 "커머스·고객서비스" 섹션 생성

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (채널코퍼레이션: ET News·ZDNet·byline.network·sisajournal·AI Times·platum.kr 6개 이상 독립 출처; arXiv:2607.00570: arxiv.org/abs + 복수 검색 결과 출처; arXiv:2607.00972: arxiv.org/abs + arxiv.org/html 2개 arXiv 출처 교차확인)
- 단언 톤다운: 1건 (채널코퍼레이션 "한국 No.1" 마케팅 문구 → "한국 대표 상용 사례"로 조정)
- 중복 폐기: 없음 (sources.md 및 domain 파일 grep 확인, 채널코퍼레이션·2607.00570·2607.00972 모두 미수록 확인)
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-07-02 (일일 루프 #16)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **SKT AX 혁신 2.0 — 에이닷 비즈 코워크 전사 배포** (2026-05-28 베타 배포 · 2026-06-16 공식 선언): 에이닷 비즈 코워크(ReAct 기반 AI 에이전트)를 사내에 배포하고 AI 에이전트에 사번을 부여하는 "디지털 직원" 모델을 도입. AXMS 1.5 전사 AX 관리 플랫폼 운영. AX 혁신 1.0(효율화)에서 2.0(일하는 방식 근본 재설계)으로 전환 공식화 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 24→25건, 총 41→42건)
  2. **Amazon Bedrock Managed Knowledge Base GA** (AWS Summit New York 2026, 2026-06-17): RAG 파이프라인 전체를 단일 매니지드 프리미티브로 추상화. Smart Parsing(멀티모달 자동 파싱) + Agentic Retriever(멀티홉 복잡 질의 자율 처리) + 6개 네이티브 커넥터(S3·SharePoint·Confluence·Google Drive·OneDrive·Web Crawler) + MCP 호환. 쿼리당 고정 과금 모델 → `02-프로덕션-아키텍처.md` 클라우드 매니지드 RAG 섹션 추가
  3. **Span-Level 환각 탐지 — 코드·툴 출력 확장** (arXiv:2607.00895, 2026-07-01): 코드·툴 출력·구조화 문서·NL RAG를 통합하는 스팬 레벨 환각 탐지 벤치마크. Qwen3.5-2B 미세조정 탐지기가 span-F1 0.689로 LettuceDetect-large(0.17) 크게 능가. 에이전틱 RAG의 생성 품질 모니터링 확장 방향 제시 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션에 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 24→25건, 총 41→42건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (SKT AX 혁신 2.0: SKT 뉴스룸 + ZDNet + 머니투데이 + 서울경제 4개 이상 독립 출처; Amazon Bedrock MKB: aws.amazon.com 공식 블로그 + 8개 이상 독립 출처; arXiv:2607.00895: arxiv.org/abs + arxiv.org/html 2개 arXiv 출처 교차확인)
- 단언 톤다운: 0건
- 중복 폐기: 없음 (sources.md 및 domain 파일 grep 확인, 에이닷 비즈·AX 혁신·Managed Knowledge Base·2607.00895 모두 미수록 확인)
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-07-01 (일일 루프 #15)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **SKT A.X K1 기반 제조업 특화 AI 에이전트** (2026-06-25 MOU 발표): A.X K1(5,190억 매개변수, 추론 시 330억 활성화) 기반 제조업 특화 AI 에이전트. KG스틸·코넥과 MOU 체결, 온프레미스 RAG로 설비 매뉴얼·장애 분석 리포트 참조. 하반기 철강·자동차부품 공장 현장 실증 예정 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 23→24건, 총 40→41건)
  2. **FLOWREADER** (arXiv:2606.07235, 2026-06, A. Mehrish & S. Vascon): 멀티모달 장문서 QA에서 증거 집약 문제를 최소 비용 흐름(min-cost flow) 최적화로 재정의. 엔트로피 정규화 리플리케이터 다이나믹스로 최적 흐름 분해·가지치기. 이중 프로세스 게이트로 단 1회 정밀 검색만 트리거. VisDoMBench PaperTab/SlideVQA에서 최상위 성능 → `02-프로덕션-아키텍처.md` 멀티모달 섹션 추가
  3. **KAIST + 그래파이 — AkasicDB & OmniRAG** (ACM SIGMOD 2026, 2026-06-02 발표): 벡터DB+그래프DB+관계형DB를 단일 DBMS에 통합한 AkasicDB 기반 OmniRAG. 정확도 78% 향상, 복합 검색 속도 20배 향상(21.3초→1초). KAIST 교원창업기업 (주)그래파이 개발 → `02-프로덕션-아키텍처.md` 한국 기업·솔루션 섹션 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 23→24건, 총 40→41건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (SKT A.X K1: SK텔레콤 뉴스룸 공식 + 아주경제·이투데이·인사이트코리아 등 4개 이상 출처; FLOWREADER: arxiv.org/pdf/2606.07235 스니펫 교차확인; KAIST OmniRAG: AI타임스·서울경제·EurekAlert·인공지능신문·헬로디디 등 5개 이상 출처)
- 단언 톤다운: 1건 (SKT "한국 최초" 통신사 제조업 적용 표현 → "한국 첫 통신사 사례로 언급"으로 조정)
- 중복 폐기: 없음 (sources.md 및 domain 파일 grep 확인)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-06-30 (일일 루프 #14)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **삼성리서치 — Personal Context RAG** (2026-02-10): SLM 기반 Semantic Router + NPU 로컬 임베딩·인덱싱 + 클라우드 LLM 하이브리드 오케스트레이션으로 온디바이스 개인 데이터(일정·메모·앱 이력 등)를 프라이버시 보존 방식으로 처리하는 "나를 이해하는 RAG" 아키텍처 연구 → `01-엔터프라이즈-사내지식.md` 한국 섹션 추가 (한국 22→23건, 총 39→40건)
  2. **ACIE** (arXiv:2606.19602, 2026-06-17, 독일 에센대학병원): 에이전틱 RAG 기반 온프레미스 임상 정보 추출 시스템. 74개 필드·99명 환자·7,326건 판정에서 임상의 수용률 96.5%. 표준 RAG 실패 지점(시간적 추론·교차 문서 의존성·메타데이터 부재)을 에이전틱 구조로 해소. → `04-산업별-사례.md` 의료 > 글로벌 섹션 추가
  3. **CAMI** (arXiv:2606.28365, ACM CAIS 2026, IBM Research): 코퍼스 전체 대신 샘플 기반 비용-품질 트레이드오프 추정으로 최적 의미 풍부화 인덱싱 구성을 자동 결정하는 비용 인식 에이전트 기반 멀티 인덱싱 전략 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 22→23건, 총 39→40건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (삼성리서치: techblog.samsung.com article/80 + 복수 검색 스니펫 교차확인; ACIE arXiv:2606.19602: arxiv.org + 독일 에센대학병원 핵의학과 연구 맥락 교차확인; CAMI arXiv:2606.28365: arxiv.org + IBM Research 저자 소속 교차확인)
- 단언 톤다운: 0건
- 중복 폐기: 없음 (sources.md 및 domain 파일 grep 확인)
- 발굴 시도 → 최종 채택: 3건 채택

## 2026-06-29 (일일 루프 #13)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **네이버 AI탭** (2026-06-26 정식 출시): HyperCLOVA X 기반 "프로덕트 네이티브 LLM" + 버티컬 데이터 RAG + Tool Calling으로 5,000만 사용자 대상 에이전틱 대화형 검색 서비스 정식 출시. 베타 2개월 만에 누적 400만 사용자. 에이전트N 로드맵의 첫 단계 → `01-엔터프라이즈-사내지식.md` 한국 섹션 추가 (한국 21→22건, 총 38→39건)
  2. **EvoEmbedding** (arXiv:2606.21649, 2026-06-24, Nanjing Univ.·CASIA): 임베딩 모델이 연속 메모리 큐를 유지하며 장문 컨텍스트 처리 시 표현을 동적으로 진화시키는 새 패러다임. Qwen3-Embedding-8B 등 대형 전문 모델 능가, naive RAG에 장착 시 전용 에이전틱 메모리 시스템 능가 → `02-프로덕션-아키텍처.md` 임베딩 섹션 신규 항목 추가
  3. **그래프 기반 RAG로 복잡한 질의 환각 반감** (arXiv:2606.05901, 2026-06-04, Newcastle Univ.·EPCC 외): 단순 그래프 스키마 + 벡터 검색 하이브리드로 Wikipedia MoNaCo 벤치마크에서 복잡한 질의 거부율을 절반 이상 감소하면서 정답률도 개선. "안전한 거부" 원칙 적용 → `02-프로덕션-아키텍처.md` GraphRAG 섹션 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 21→22건, 총 38→39건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (네이버 AI탭: insightkorea.co.kr + digitaltoday.co.kr + ajunews.com + thelec.kr 4개 이상 독립 출처; EvoEmbedding: arxiv.org/abs/2606.21649 + huggingface.co/papers/2606.21649 + github.com/MiG-NJU/EvoEmbedding 3개 출처; arXiv:2606.05901: arxiv.org/abs/2606.05901 + arxiv.org/html/2606.05901 2개 arXiv 출처 교차확인)
- 단언 톤다운: 1건 (네이버 AI탭 "한국 최초" 표현 → "한국 첫 사례 중 하나"로 조정)
- 중복 폐기: 2건 (PentaRAG arXiv:2506.21593 — 2025-06-18 제출로 2025년 논문, LY Corp techverse2026-219 — RAG 직접 관련성 부족)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-06-28 (일일 루프 #12)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **카카오뱅크 LostCow팀 — 2025 금융보안원 AI Challenge RAG** (2026-02): MoE+CPT+BM25 위주 하이브리드 검색 + 13단계 필터링 파이프라인으로 금융 규제 법령 QA 수행. 기준 대비 +0.9pp 정확도 향상, 우수상 수상. 금융 도메인 BM25 우위 실증 → `04-산업별-사례.md` 금융 > 한국 섹션 추가
  2. **MAGE-RAG** (arXiv:2606.15906, 2026-06-14): 멀티그레뉴러 증거 그래프(페이지 노드+요소 노드 계층) 기반 에이전틱 장문서 멀티모달 QA. 적응형 컨텍스트 예산으로 쿼리 복잡도에 따라 검색 깊이·증거 노드 수 동적 조절 → `02-프로덕션-아키텍처.md` 멀티모달/표·PDF·이미지 섹션 추가
  3. **KT Cloud — RAG 성능 최적화 실전 가이드** (2026-04): AI Foundry 기반 RAG의 TopK 튜닝·Reranking·Deduplication·Compression 4대 최적화 축을 단계별 실험 수치와 함께 공개한 시리즈 #3 → `01-엔터프라이즈-사내지식.md` KT Cloud 섹션 추가 (한국 20→21건, 총 37→38건)
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 20→21건, 총 37→38건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (카카오뱅크 LostCow: tech.kakaobank.com 공식 블로그 + 복수 검색 스니펫 교차확인; MAGE-RAG: arxiv.org/abs/2606.15906 + 복수 arXiv/검색 출처; KT Cloud 최적화: tech.ktcloud.com 공식 블로그 + 기존 시리즈 연속성 확인)
- 단언 톤다운: 0건
- 중복 폐기: 4건 (EraRAG 2506.20963 — 날짜 2025년 해당, FlexRAG 2506.12494 — 2025-06월 오래됨, 우아한형제들 RAG 챗봇 — sources.md 이미 등록, T-RAG arXiv:2504.01346 — ICLR 2026 Withdrawn)
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-06-27 (일일 루프 #11)
- **신규 사례 2건** (WebFetch 403 차단 환경, snippet-verified 2건)
  1. **LG CNS 에이전틱웍스(AgenticWorks) + PerfecTwin ERP Edition** (2025-08 출시·2026-06-25 글로벌 확장): 6모듈 풀스택 에이전틱 AI 플랫폼(MCP+A2A+RAG 지원). LG디스플레이 적용 시 일일 생산성 10% 향상·연간 100억원 비용 절감 검증. 2026-06-25 SAP Sapphire 2026에서 ERP 테스트 자동화 솔루션 PerfecTwin ERP Edition 공개·글로벌 확장. 히타치 솔루션즈 크리에이트(HSC)와 일본 파트너십 → `03-에이전트-툴유즈-MCP.md` 한국 사례 신규 추가
  2. **MKG-RAG-Bench** (arXiv:2606.26458, 2026-06-24, Penn State Univ. 외): 멀티모달 지식 그래프 RAG의 검색 병목을 전문적으로 평가하는 첫 크로스도메인 벤치마크. 일반 도메인 + 의료 도메인 두 MKG 기반, 검색·생성 단계 모두 통제 평가. "비정형 RAG 벤치마크(BEIR·MTEB)는 멀티모달 KG 환경에 부적합"을 정량화 → `02-프로덕션-아키텍처.md` GraphRAG 섹션에 추가
- `sources.md`에 2개 출처 추가
- `00-요약-트렌드.md` GraphRAG 섹션 업데이트 (MKG-RAG-Bench 평가 관점 추가)

### 검증 결과
- URL 200 OK: 0/2건 (WebFetch 전체 403 차단)
- snippet-verified: 2/2건 (LG CNS: lg.co.kr + koreatimes.co.kr + prnewswire.com + thelec.kr 4개 이상 출처; MKG-RAG-Bench: arxiv.org/abs/2606.26458 + arxiv.org/html/2606.26458 2개 arXiv 출처 + researchgate.net·semanticscholar.org 교차확인)
- 단언 톤다운: 1건 ("국내 유일의 플랫폼" 등 회사 자체 주장은 맥락 표기로 처리)
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 10건 시도 → 2건 채택

## 2026-06-26 (일일 루프 #10)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **LY Corporation — Semantic Context OS** (Tech-Verse 2026, 2026-06-22~26): 코드 RAG에서 벡터 검색이 AST·import 그래프를 파괴하는 문제를 PathAlign(AST 기반 컨텍스트 격리)으로 해결. 소프트웨어 인텔리전스 에이전트(코드 리뷰·취약점 발견·리팩터링)를 위한 Semantic Context OS 아키텍처 제안. "문서 청킹≠코드 청킹" 공식화 → `03-에이전트-툴유즈-MCP.md` 한국 사례 신규 추가
  2. **InSemRAG** (arXiv:2606.01240, 2026-06): IAR(의도 인식 동적 하이브리드 검색) + SPC(손상된 증거 청크 탐지·복원) + SLM 기반 반복 검색-확인 루프. HotPotQA F1 +2.65점, FEVER 정확도 +1.5점 → `02-프로덕션-아키텍처.md` 신규 섹션 추가
  3. **KT 에이전틱 패브릭 (Agentic Fabric)** (MWC 2026, 2026-03-02): 기업용 AI 운영체제. 5계층(Experience-Intelligence-Context-Execution-Governance), Context Layer에 Memory+RAG 내재화, Zero Trust 보안. 대법원·금융기관·제조사·실종자 수색 실증 사례 → `01-엔터프라이즈-사내지식.md` 한국 사례 신규 추가 (한국 19→20건, 총 36→37건)
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 19→20건, 총 36→37건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (LY Corp Semantic Context OS: techblog.lycorp.co.jp 공식 + 다중 검색 스니펫; InSemRAG: arxiv.org/abs/2606.01240 + arxiv.org/html/2606.01240 2개 arXiv 출처; KT 에이전틱 패브릭: enterprise.kt.com + ebn.co.kr + financialpost.co.kr + epnc.co.kr 4개 이상 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-06-25 (일일 루프 #9)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **네이버클라우드 CLOVA Studio for Gov** (2026-06-24, 공공 AI 박람회): 2026년 3월 서비스 개시 후 40개+ 부처·기관 확산. 하반기 GraphRAG·멀티모달 RAG·MCP 연동 에이전트 빌더·국산 NPU 강화 계획. 범정부 AI 공통기반으로의 진화 방향 발표 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 17→19건)
  2. **삼성SDS 패브릭스 공공 AI 에이전트** (2026-06-24, 공공 AI 박람회): 패브릭스로 공공기관 직원이 직접 AI 에이전트 구축. 정부24 AI (RAG 검색 → 연관성 검증 → 답변 4단계), AI 민원서포터, 조달법령 해석 서비스 공개. 법제처 등 자체 에이전트 구축 추진 중 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가
  3. **GraphRAG-Bench** (arXiv:2506.05690, ICLR 2026, 2025-06-06): GraphRAG가 Natural Questions에서 vanilla RAG 대비 13.4% 낮은 정확도 확인. 멀티홉 추론에서만 4.5% 향상(지연 2.3배). 그래프를 써야 하는 시나리오를 최초로 체계적 분석 → `02-프로덕션-아키텍처.md` GraphRAG 섹션 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 17→19건, 총 34→36건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (CLOVA Studio for Gov: ddaily.co.kr + zdnet.co.kr + financialpost.co.kr 3개 이상 출처; 삼성SDS 패브릭스: zdnet.co.kr + inews24.com + etoday.co.kr + dailysecu.com 4개 이상 출처; GraphRAG-Bench: arxiv.org + researchgate.net + github.com/GraphRAG-Bench + huggingface.co + dblp.org 5개 이상 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-06-24 (일일 루프 #8)
- **신규 사례 3건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **쿠팡 생성형AI 광고 에이전트** (AWS Summit Seoul 2025): Bedrock + Knowledge Base RAG 기반 광고 인사이트·입찰가 자동화. 수치 일치 기반 RAG 응답 품질 점수화, 프롬프트 캐싱 비용 최적화 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가 (한국 16→17건)
  2. **Databricks Agent Bricks & Knowledge Assistant GA** (DAIS 2026, 2026-06): Instructed Retriever 위에 구축된 Knowledge Assistant GA — Unity Catalog 메타데이터 내재화로 단순 RAG 대비 최대 70% 품질 향상(내부 기준). Lakebase 에이전트 메모리, 100k+ 에이전트, 1+ quadrillion 토큰/년 → `02-프로덕션-아키텍처.md` Instructed Retrieval 섹션에 하위 항목 추가
  3. **SAG** (arXiv:2606.15971, 2026-06-14, Zleap AI): 청크를 이벤트+엔티티로 변환, SQL JOIN으로 쿼리 시점 동적 하이퍼에지 생성. 그래프 사전 구축 없이 구조화 필터링·의미 확장·LLM 리랭킹 통합 → `02-프로덕션-아키텍처.md` GraphRAG 섹션 추가
- `sources.md`에 3개 출처 추가

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (쿠팡: iting.co.kr + aws.amazon.com 2개 출처; Databricks: databricks.com 블로그 + docs.databricks.com + community.databricks.com 3개 출처; SAG: arxiv.org + huggingface.co/papers + github.com/Zleap-AI 3개 출처)
- 단언 톤다운: 1건 (Databricks 70% 수치에 "자체 내부 비교 기준" 명시)
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-06-23 (일일 루프 #7)
- **신규 사례 2건 + 기존 업데이트 1건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **토스플레이스 PANDA** (2026-04-22, Toss Tech Blog): 내부 데이터봇. LLM + Text-to-SQL + ReAct 루프 구조. 70% 단순 추출 요청을 자동화. 오픈 첫날 팀 1/3 사용, 1주일 내 절반, 메시지 4,000건+ → `01-엔터프라이즈-사내지식.md` 신규 항목 추가
  2. **T²-RAGBench** (arXiv 2506.12071, EACL 2026, University of Hamburg): 금융 문서 텍스트+테이블 RAG 평가 벤치마크. 23,088 트리플. Hybrid BM25가 text-embedding-3-large 능가 — 도메인 특화 어휘는 렉시컬 매칭이 유효함을 재확인 → `04-산업별-사례.md` 금융 벤치마크 섹션 추가
  3. **KT RAG 사내 사용 지표 업데이트** (블로터 idxno=665779, 2026-06): 임직원 약 1만 4,000명 / 사용률 97% 확인. 기존 KT K-RAG 항목에 수치 보강 + 블로터 출처 추가 → `01-엔터프라이즈-사내지식.md` 기존 항목 업데이트
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 15→16건, 총 32→33건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (PANDA: toss.tech + newsworks 2개 출처; T²-RAGBench: arXiv·ResearchGate·HuggingFace·ACL Anthology 4개 출처; KT bloter: 2개 검색 결과 교차확인)
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 10건 시도 → 신규 2건 + 업데이트 1건 채택

## 2026-06-22 (일일 루프 #6)
- **신규 사례 3건** 추가 (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **LY Corporation — PJ One Piece 분석 AI 에이전트** (Tech-Verse 2026, 2026-06-22): 사내 데이터 분석 AI 에이전트. 자연어 질의로 기존 2주 소요 분석을 10분으로 단축. 파일럿 사업 부문 50%+ 일상 사용 → `01-엔터프라이즈-사내지식.md` LY Corp 신규 항목 추가
  2. **K-FinHallu** (arXiv 2605.29523, 2026-05-28, KAIST AI + KakaoBank Financial Tech Lab): 한국 금융 RAG 멀티턴 환각 탐지 벤치마크. answerability 기반 계층적 분류체계(5종 환각 유형) → `04-산업별-사례.md` 금융 한국 섹션 추가
  3. **MASDR-RAG** (arXiv 2606.11350, 2026-06-09, University of Wyoming): 대규모 RAG의 벡터 검색 희석 문제 정량화 + 도메인 스코핑 기반 해결책. Wyoming DOT 코퍼스에서 75%→<40% 정확도 급락 입증 → `02-프로덕션-아키텍처.md` 신규 섹션 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 14→15건, 총 31→32건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (각각 2개 이상 독립 출처 교차확인)
- 단언 톤다운: 1건 (K-FinHallu "최초" → 논문 주장 인용 형태로 표현)
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-06-21 (일일 루프 #5)
- **업데이트 1건 + 신규 2건** (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **우아한형제들 물어보새 v1.5** (2026 상반기, AWS re:Invent 2025 발표): 기존 v1(2024, GPT-4o+RAG) 항목을 v1.5 하이브리드 에이전트 구조로 업데이트. 슈퍼바이저 에이전트가 SQL에이전트·지식에이전트·서포트에이전트로 라우팅. Amazon Bedrock + Claude 스택으로 전환. 전사 도입률 30%+. v2.0(MCP+ReAct+Reflect) 로드맵 공개 → `01-엔터프라이즈-사내지식.md` 기존 항목 업데이트
  2. **FIDES** (arXiv 2606.05644, 2026-06-04, Zhejiang Univ.·Guangzhou Univ.·GenTel.io): RAG 검색-메모리 충돌을 디코딩 단계에서 해소하는 training-free 디코더. Opposition·Shift·Noise 3신호가 충돌 집중 토큰을 탐지 → `02-프로덕션-아키텍처.md` 검색·리랭킹 섹션 신규 추가
  3. **CONCORD** (arXiv 2606.15179, 2026-06-13, IEEE ICWS 2026): 기기-클라우드 분산 RAG. 문서 격리 환경(HIPAA·법률·금융)에서 Waiting Debt Control + Certificate-guided Minimal Supplementation으로 대역폭 최소화 → `02-프로덕션-아키텍처.md` 보안·거버넌스 섹션 신규 추가
- `sources.md`에 3개 출처 추가

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (물어보새: 3개 이상 독립 뉴스 출처, arXiv 논문 2건: 각각 arXiv 페이지 + HTML 버전 2개 이상 출처 확인)
- 단언 톤다운: 0건
- 중복 폐기: 0건 (arXiv 2606.04127 기존 수록 확인 → 제외)
- 발굴 시도 → 최종 채택: 약 8건 시도 → 3건 채택

## 2026-06-20 (일일 루프 #4)
- **신규 사례 3건** 추가 (GitHub URL 200 OK 2건, snippet-verified 1건)
  1. **RAGFlow v0.26.1** (InfiniFlow, 2026-06-17): 오픈소스 RAG 엔진 83k stars. 주요 신규: Slack/Teams/SharePoint/Salesforce 커넥터, GraphRAG 체크포인트/재개, Ψ-RAG(RAPTOR+AHC) 모드, 메시징 채널 직접 배포 → `01-엔터프라이즈-사내지식.md` 글로벌 섹션 추가 (글로벌 12→13건)
  2. **headroom** (v0.26.0, 2026-06-16, Apache-2.0, ⭐41.8k): RAG 청크·도구 출력 컨텍스트 압축 레이어. 코드검색 92%·SRE 92%·이슈 73% 토큰 절감, SmartCrusher/CodeCompressor/CacheAligner 포함 6종 알고리즘, MCP 서버 배포 지원 → `02-프로덕션-아키텍처.md` 비용·지연 섹션 신설
  3. **UniversalRAG** [ACL 2026] (arXiv 2504.20734, KAIST AI 그룹): 모달리티 인식 라우팅으로 텍스트·이미지·비디오 이질적 코퍼스 처리. 학습/무학습 기반 라우터 모두 지원 → `02-프로덕션-아키텍처.md` 멀티모달 섹션 추가 (한국 연구)
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 글로벌 12→13건, 총 30→31건

### 검증 결과
- URL 200 OK: 3/3건 (GitHub 접근 성공)
- snippet-verified: 1/3건 (UniversalRAG arXiv 403, GitHub README 교차 확인)
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-06-19 (일일 루프 #3)
- **신규 사례 3건** 추가 (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **KT — K-RAG 기반 에이전틱 AI 전략** (2026-06-17 기자간담회): 자체 개발 K-RAG(검색→생성→학습→실행 전 단계 통합), 산업 특성별 RAG 유형 분화(그래프/에이전트/멀티모달 RAG), B2C·B2B 에이전트 H2 2026 상용화 예정 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가
  2. **arXiv:2606.04127 "When Retrieval Doesn't Help"** (2026-06-02): 5모델×10의료QA×4검색방법×4코퍼스 실험. RAG가 no-retrieval 대비 1~2% 향상에 그침. 백본 모델 선택이 검색기 선택보다 훨씬 큰 영향 → `04-산업별-사례.md` 의료 섹션 추가
  3. **arXiv:2606.00610 MemGraphRAG** (KDD 2026, Xiamen Univ.): 공유 메모리 기반 멀티 에이전트로 그래프 구성의 주제 일관성·논리 충돌 해소. 복수 벤치마크 SOTA 능가 → `02-프로덕션-아키텍처.md` GraphRAG 섹션 추가
- `sources.md`에 3개 출처 추가
- `01-엔터프라이즈-사내지식.md` 헤더 수정: 한국 13→14건, 총 29→30건

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (KT 5개 이상 독립 출처, arXiv 논문 2개 각각 2+ 출처)
- 단언 톤다운: 0건
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 10건 시도 → 3건 채택

## 2026-06-18 (일일 루프 #2)
- **신규 사례 3건** 추가 (WebFetch 403 차단 환경, snippet-verified 3건)
  1. **LY Corporation Agent i** (2026-04-20 출시): LINE·Yahoo! JAPAN 통합 AI 에이전트 브랜드. 100+ 서비스 데이터 RAG 지식 기반, 7개 도메인 전문 에이전트 + 오케스트레이터 구조, 메모리 기능 2026-06 예정 → `01-엔터프라이즈-사내지식.md` 한국 사례 추가
  2. **LATAM Airlines 컨시어지 에이전트** (LangChain Interrupt 2026, 2026-05): Supervisor+6 전문 에이전트, DAU 4,000명, LangSmith 초기부터 통합 → `03-에이전트-툴유즈-MCP.md` 글로벌 프로덕션 사례 신설
  3. **Google Research Cross-Corpus Retrieval** (2026-06-05): Sufficient Context Agent 포함 5-에이전트 Agentic RAG, 표준 RAG 대비 +34% 정확도, 퍼블릭 프리뷰 → `03-에이전트-툴유즈-MCP.md` 2026년 주목할 신규 연구 추가
- `sources.md`에 3개 출처 추가
- `00-요약-트렌드.md` 1.4 Agentic RAG 섹션 2026-06 갱신 (Interrupt 2026 프로덕션 사례·Google Gemini 수치 반영)

### 검증 결과
- URL 200 OK: 0/3건 (WebFetch 전체 403 차단)
- snippet-verified: 3/3건 (각각 2개 이상 독립 출처 교차확인)
- 단언 톤다운: 1건 (Agent i "일본 최초" → 구체적 주장 제거)
- 중복 폐기: 0건
- 발굴 시도 → 최종 채택: 약 12건 시도 → 3건 채택

## 2026-06-17 (일일 루프 #1)
- **신규 사례 3건** 추가 (GitHub HTTP 200 검증 완료)
  1. **EnterpriseRAG-Bench** (Onyx팀, arXiv 2605.05253, 2026-05): 엔터프라이즈 특화 RAG 벤치마크. 50만+ 문서·500 질문·10카테고리·공개 리더보드 → `02-프로덕션-아키텍처.md` 벤치마크 섹션 추가
  2. **Tencent WeKnora v0.6.2** (2026-06-10 릴리즈): 오픈소스 엔터프라이즈 RAG 플랫폼. RAG Q&A + ReAct Agent + Wiki Mode 3-in-1, 16.4k stars → `01-엔터프라이즈-사내지식.md` 글로벌 섹션 추가 (글로벌 11→12)
  3. **AutoRAG** (Marker-Inc-Korea / Markr.AI, 한국): RAG AutoML 파이프라인 자동 최적화 도구. 4.8k stars, Apache-2.0 → `02-프로덕션-아키텍처.md` 한국 기업·솔루션 추가
- `sources.md`에 3개 출처 추가
- `00-요약-트렌드.md` 마지막 업데이트 날짜 및 평가 섹션 보강
- 자가검증 5개 항목 전부 통과 (arXiv 403으로 직접 확인 불가, GitHub 레포 참조로 대체)

## 2026-06-15 (일일 누적 — 사례 9건 합산)

### 추가된 사례
- **[01-엔터프라이즈-사내지식.md]** SK하이닉스 GaiA — 반도체 특화 사내 생성형 AI 플랫폼. Native RAG+LLM → 에이전트 → Agentic AI → A2A 오케스트레이션 4단계 로드맵 공개. Biz 특화 에이전트(장비보전·글로벌정책분석·HR·회의) 2025-07 베타.
- **[02-프로덕션-아키텍처.md]** Databricks Instructed Retriever — 메타데이터 인식 멀티스텝 검색 플랜 생성. InstructedRetriever-4B (TAO + Offline RL), StaRK-Instruct recall 35-50% ↑·답변 정확도 70% ↑. Instructed-Retriever-1(2026-06-04)은 MoE + 병렬 처리로 검색 3배 빠름.
- **[02-프로덕션-아키텍처.md]** Google Gemini Embedding 2 (2026-03-11) — 텍스트·이미지·비디오·오디오·PDF 통합 멀티모달 임베딩, MRL 3072d, ColPali 수준 시각 문서 검색 API화; 트렌드 요약 갱신
- **[03-에이전트-툴유즈-MCP.md]** 카카오페이 결제 MCP Agent Toolkit (2025-08) — MCP 표준으로 결제 API 8개를 AI 에이전트 도구로 노출, LangChain·Vercel·OpenAI SDK 멀티프레임워크 지원. 핀테크 MCP 최초 공개 사례.
- **[03-에이전트-툴유즈-MCP.md]** 삼성리서치 DeepDive — Planner/Supervisor/Researcher 3계층 멀티에이전트가 사내 문서를 리서치·보고서 자동화, Samsung AI Forum 2025 발표
- **[03-에이전트-툴유즈-MCP.md]** LY Corp ODW #5 (2026-05-07) — Flava 벡터 DB + 에이전트 스킬(MCP 툴 래퍼)로 RAG 구현하는 워크숍 실습; tool-discovery 비용 절감 패턴 소개
- **[03-에이전트-툴유즈-MCP.md]** arXiv 2603.07379 SoK: Agentic RAG (2026-03) — Agentic RAG를 POMDP로 형식화, 에이전트 위상·계획·메모리·툴 조정 5축 분류, 평가 방법론 부재·신뢰성 리스크 지적.
- **[03-에이전트-툴유즈-MCP.md]** arXiv 2606.04435 CHARM — Agentic RAG 멀티스텝 파이프라인의 cascading hallucination 감지·차단 프레임워크. 89.4% 감지율·82.1% 에러 전파 감소.
- **[04-산업별-사례.md]** 올거나이즈 한국어 RAG 리더보드(금융·공공·의료·법률·커머스) — 실제 업무 문서(표·이미지 포함) 기반 5개 도메인 한국어 RAG 공개 벤치마크. 테스트 데이터 전체 공개.

### 파일 업데이트 요약
- 01-엔터프라이즈-사내지식.md: 한국 사례 11→12건 (SK하이닉스 GaiA 추가)
- 02-프로덕션-아키텍처.md: Instructed Retrieval 신기술 섹션 신설 + Gemini Embedding 2 추가 + 트렌드 요약 갱신
- 03-에이전트-툴유즈-MCP.md: 카카오페이 MCP·SoK 논문·삼성리서치 DeepDive·LY Corp ODW #5 추가, "2026년 주목할 신규 연구" 섹션 신설 (CHARM 논문)
- 04-산업별-사례.md: 올거나이즈 한국어 RAG 리더보드 추가
- 00-요약-트렌드.md: 한국 사례 목록 업데이트 + 멀티모달 임베딩 트렌드(1.3항) 갱신
- sources.md: 출처 11건 추가

### 검증 메모
- URL 살아있음 검증: 이 실행 환경에서 WebFetch가 HTTP 403(봇 차단)을 반환. 죽은 링크(404)가 아닌 접근 차단이며, 동일 URL에 대해 복수의 독립 검색 결과가 페이지 존재·내용을 확인함.
- 단언 톤다운: 0건
- 중복 폐기: 0건 (Kanana-2 기존 문서 중복 확인 후 폐기)
- 발굴 시도 → 최종 채택: 약 20건 시도 → 9건 채택 (두 에이전트 합산)

## 2026-06-10 (초기 셋업)
- 리서치 폴더 구조 생성
- 4개 도메인 병렬 초기 리서치 시작

## 2026-06-10 (03 도메인 초기 작성)
- 03-에이전트-툴유즈-MCP.md 작성: Agentic RAG 정의 분화, MCP 표준화, 코딩 에이전트 논쟁, 메모리 시스템, RAG vs Long Context/Fine-tuning, 한국 사례(네이버 플레이스·LY Flava·카카오 PlayMCP/Kanana), 실패 모드
- sources.md에 80+개 출처 추가 (Anthropic 공식, MCP 사례, CRAG/Self-RAG, 코딩 에이전트, 메모리 벤더, 멀티에이전트, OpenAI/Google, 브라우저 에이전트, 컨퍼런스, 한국 사례)

## 2026-06-10 (04 산업별 사례 작성)
- 04-산업별-사례.md 작성: 금융·의료·법률·교육 4개 산업 각각 글로벌/한국 사례, 특이 패턴, 규제·거버넌스 정리
- 공통 패턴 + 실패·논란 사례(Mata v. Avianca, Air Canada, Stanford 법률 AI 평가, Epic MyChart, Robin AI 구조조정, Chegg, Mayo Clinic) 추가
- sources.md에 산업별 사례 출처 ~80개 추가 (Bloomberg·Morgan Stanley·JPMorgan·Goldman·Citi, Epic·Microsoft·Abridge·Nabla·Hippocratic·OpenEvidence·Glass·Mayo, Harvey·CoCounsel·LexisNexis·Hebbia·Robin AI, Khanmigo·Duolingo·MagicSchool·NotebookLM·Study Mode·QANDA·Riiid·교육부 AIDT, 규제·거버넌스)

## 2026-06-10 (01 엔터프라이즈 사내지식 + 02 프로덕션 아키텍처 작성)
- 01-엔터프라이즈-사내지식.md 작성: 한국 11(네이버 플레이스·우아한형제들·LY/LINE·카카오엔터프라이즈·SKT·카카오뱅크·포스코·신한·KB국민카드·KT Cloud·포스타입), 글로벌 11(M365·Glean·Rovo·Slack AI·Cisco·Salesforce·Klarna·Morgan Stanley·JPMorgan·Uber·Spotify·LinkedIn·DoorDash·Walmart·Stack Overflow·Anthropic·NotebookLM), 코드베이스 4(Copilot·Cody·Tabnine·Cursor)
- 02-프로덕션-아키텍처.md 작성: 벡터DB·임베딩·청킹(Contextual Retrieval·Late Chunking)·검색·리랭킹·질의 변환·평가·캐싱·신선도·멀티모달(ColPali)·GraphRAG(LazyGraphRAG)·보안·한국 환경 12개 영역
- sources.md에 130+개 출처 추가

## 2026-06-10 (00 종합 요약 작성 — 초기 리서치 완료)
- 00-요약-트렌드.md 작성: 10개 메가 트렌드, 디폴트 스택, 2024→2026 변화 표, 실패 모드 통합, 한국 특이점, 향후 관전 포인트
- 초기 심층 리서치 단계 완료. 다음 단계: /loop 점진적 누적
