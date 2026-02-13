# 동문서답 (동대문구 교육정보 챗봇)

2025 대학-지역사회 연계 K-HTML 해커톤 최우수상 (동대문구청장상)

동대문구 주민을 위한 교육정보 통합 검색 챗봇.
학교, 학원, 복지 정책, 교육 프로그램 등 흩어진 교육정보를 한 곳에서 자연어로 검색할 수 있다.

## 시스템 구조

프론트엔드(React) → API Gateway → Lambda 파이프라인 → 사용자 응답

백엔드는 AWS Lambda 4개로 구성된 서버리스 파이프라인이다.

### 데이터 수집/처리

`ddm-data-fetcher`
- 서울시 Open API에서 학교/학원 데이터를 수집하고, 중복 제거 후 S3에 저장
- 학교 데이터는 교육청 API 기반, 학원 데이터는 구 단위 필터링

`manual-data-processor`
- 수작업 라벨링한 복지/지원 데이터를 Amazon Titan Embed v2로 벡터화
- 벡터와 메타데이터를 함께 S3에 저장

### 검색/응답

`query-school-info-lambda`
- 쿼리 라우터. Claude Haiku로 사용자 질문의 의도를 분류하고, 아래 4가지 경로로 분기:
  - off-topic: 교육과 무관한 질문 → 안내 메시지 반환
  - manual: 복지/지원 관련 질문 → 벡터 검색 (코사인 유사도 기반)
  - dynamic: "회기동 수학학원" 같은 특정 조건 질문 → 키워드 매칭
  - api: 학교 기본정보 질문 → API 데이터 필터링
- 벡터 검색 시 서비스 타입별 가중치를 적용해 결과 정확도 조정

`rag-answer-generator-lambda`
- 검색 결과를 받아 프롬프트를 구성하고, Bedrock(Claude)으로 최종 답변 생성
- 멀티리전 모델 폴백: us-east-1 Sonnet → us-west-2 Haiku → ap-southeast-2 Haiku 순으로 시도 (FAST/BEST 전략 스위칭)
- 리전 장애나 쓰로틀링 시에도 응답 안정성 확보

## 기술 스택

| 구분 | 기술 |
|------|------|
| Frontend | React |
| Backend | AWS Lambda (Python), API Gateway |
| LLM | Amazon Bedrock (Claude 3.5 Sonnet, Claude 3 Haiku) |
| Embedding | Amazon Titan Embed v2 |
| Storage | Amazon S3 |
| Data Source | 서울시 Open API, 수작업 라벨링 데이터 |

## 설치 및 실행 (Frontend)

```
npm install
npm start
```

`.env.example`을 `.env`로 복사한 뒤 API Gateway URL을 입력하면 된다.

## 관련 저장소

- 데이터 크롤러: https://github.com/LJW0907/ddm-site-crawler
