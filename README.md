## 기술 스택

| 분야 | 기술 |
| :-- | :-- |
| **머신러닝 · 딥러닝** | <img src="assets/stack/python.svg" alt="Python" height="24"> <img src="assets/stack/pytorch.svg" alt="PyTorch" height="24"> <img src="assets/stack/scikit-learn.svg" alt="scikit-learn" height="24"> <img src="assets/stack/pandas.svg" alt="pandas" height="24"> |
| **LLM · 검색** | <img src="assets/stack/langchain.svg" alt="LangChain" height="24"> <img src="assets/stack/langgraph.svg" alt="LangGraph" height="24"> <img src="assets/stack/rag.svg" alt="RAG" height="24"> <img src="assets/stack/elasticsearch.svg" alt="Elasticsearch" height="24"> |
| **배포 · 협업** | <img src="assets/stack/docker.svg" alt="Docker" height="24"> <img src="assets/stack/aws.svg" alt="AWS" height="24"> <img src="assets/stack/github-actions.svg" alt="GitHub Actions" height="24"> |

## 협업 프로젝트

### [VISHUE](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-2TEAM) · 피부 분석·AR 시착

사진으로 피부 고민을 확인하고, 맞는 화장품을 추천받거나 색조 제품을 AR로 시착하는 앱입니다.

**담당:** APM · ML 엔지니어

**구현 내용:** 온디바이스 피부 분석 모델을 학습하고, 색상 노출·장바구니 기록을 활용한 추천 학습 파이프라인을 구축했습니다. AR 시착 화면의 팔레트와 퀵슬롯을 설계했습니다.

<p>
  <img src="assets/vishue/home.webp" alt="VISHUE 홈" height="230">
  <img src="assets/vishue/skin-report.webp" alt="피부 분석 리포트" height="230">
  <img src="assets/vishue/product-discovery.webp" alt="화장품 탐색" height="230">
  <img src="assets/vishue/ar-makeup.webp" alt="AR 립 컬러 미리보기" height="230">
</p>

### [창업ON](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-3Team) · 창업 정책·세무 AI

흩어진 지원 공고와 세법을 찾아 근거와 함께 답하는 창업 지원 서비스입니다.

**담당:** LLM 챗봇 · AWS 배포

**구현 내용:** LangGraph로 정책·세무 챗봇을 구현하고 AWS에 배포했습니다. 검색 쿼리와 근거 문서를 캐싱해 동일한 세금 질문 평가 세트에서 평균 응답 시간을 17.69초에서 12.46초로 줄였습니다.

<p>
  <img src="assets/changup-on/tax-assistant.webp" alt="창업ON 세무 AI의 질문과 답변 화면" width="360">
  <img src="assets/changup-on/plan-review.webp" alt="창업ON 사업계획서 초안 평가 화면" width="360">
</p>

### [두잎 (Doeep)](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-2nd-6Team) · 정기후원자 이탈 예측

기부자 설문을 바탕으로 이탈 위험이 높은 후원자를 찾는 서비스입니다.

**담당:** 팀 PM · 이탈 예측 모델 개발

**구현 내용:** 이탈 예측 모델을 비교해 XGBoost를 선정하고, 실험 결과를 비교할 수 있는 모델 히스토리 화면을 구현했습니다.

<p>
  <img src="assets/doeep/donor-stats.webp" alt="두잎 통계 대시보드의 고용 상태별 이탈률" width="360">
  <img src="assets/doeep/model-history.webp" alt="두잎 모델 히스토리의 분류 모델 테스트 정확도 비교 화면" width="360">
</p>

## 개인 프로젝트

### [AmberTrail](https://github.com/Amber8800/AmberTrail) · VS Code 확장

에이전트와 작업할 때 커밋 사이에 놓치기 쉬운 변경을 기록하고, 파일을 비교·복원할 수 있게 만들었습니다. [Marketplace](https://marketplace.visualstudio.com/items?itemName=amber8800.dev-snapshot)
