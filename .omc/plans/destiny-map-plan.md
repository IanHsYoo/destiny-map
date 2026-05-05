# Destiny Map - Korean Saju Fortune App for Foreigners

## Requirements Summary

외국인에게 한국의 사주(四柱) 문화를 소개하는 멀티플랫폼 앱. 생년월일시를 입력하면 만세력을 통해 사주팔자를 계산하고, LLM이 다국어로 운세를 해석하여 제공한다.

### Core Features
1. **사주팔자 계산**: 생년월일 + 태어난 시 → 만세력 기반 천간지지 4주 계산
2. **LLM 운세 해석**: 사주 JSON → LLM 프롬프트 → 다국어 운세 결과
3. **포괄적 해석**: 기본 사주 + 오늘의 운세 + 궁합(상성) + 운세 달력
4. **다국어 지원**: LLM 동적 번역 (UI + 운세 결과 모두)
5. **멀티플랫폼**: iOS, Android, Web 동시 지원

---

## Architecture

```
┌─────────────────────────────────────────────┐
│          Kotlin Multiplatform (KMP)          │
│  ┌──────────┬──────────┬──────────────────┐  │
│  │ Android  │   iOS    │   Web (Wasm)     │  │
│  │ Compose  │ Compose  │ Compose Web      │  │
│  └──────────┴──────────┴──────────────────┘  │
│         Shared UI (Compose Multiplatform)     │
│         Shared Business Logic (Kotlin)        │
└──────────────────┬──────────────────────────┘
                   │ REST API (JSON)
┌──────────────────▼──────────────────────────┐
│           Python Backend (FastAPI)            │
│  ┌────────────┐  ┌────────────────────────┐  │
│  │ 만세력 엔진 │  │  LLM Gateway           │  │
│  │ (saju calc)│  │  Claude / OpenAI /      │  │
│  │            │  │  Ollama / Bedrock       │  │
│  └────────────┘  └────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │  Prompt Engine (사주→운세 프롬프트)      │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Backend | Python 3.11+ / FastAPI | 만세력 계산 라이브러리 활용, 빠른 API 개발 |
| 만세력 엔진 | `ssaju` npm → Python 포팅 또는 자체 구현 | LLM-ready JSON 출력, 0.04ms 성능 |
| LLM Gateway | LiteLLM 또는 자체 추상화 | Claude/OpenAI/Ollama/Bedrock 통합 인터페이스 |
| Frontend | Kotlin Multiplatform + Compose Multiplatform | iOS/Android/Web 단일 코드베이스 |
| DB | SQLite (로컬) + PostgreSQL (서버) | 사용자 사주 이력, 캐시 |
| Infra | Docker + AWS/Railway | 배포 자동화 |

---

## Implementation Steps

### Phase 1: Backend Core (Python)

#### Step 1.1: 프로젝트 구조 생성
- `backend/` 디렉토리: FastAPI 프로젝트 초기화
- `pyproject.toml` with Poetry/uv
- 기본 폴더 구조:
  ```
  backend/
  ├── app/
  │   ├── main.py              # FastAPI app
  │   ├── api/
  │   │   ├── routes/
  │   │   │   ├── saju.py      # 사주 계산 API
  │   │   │   ├── fortune.py   # 운세 해석 API
  │   │   │   └── compatibility.py  # 궁합 API
  │   │   └── deps.py
  │   ├── core/
  │   │   ├── config.py        # Settings
  │   │   └── security.py
  │   ├── saju/
  │   │   ├── calculator.py    # 만세력 계산 엔진
  │   │   ├── models.py        # 천간, 지지, 오행 데이터 모델
  │   │   ├── tables.py        # 60갑자, 절입일 테이블
  │   │   └── types.py         # Pydantic 타입 정의
  │   ├── llm/
  │   │   ├── gateway.py       # 멀티 LLM 게이트웨이
  │   │   ├── prompts.py       # 사주 해석 프롬프트 템플릿
  │   │   └── providers/
  │   │       ├── claude.py
  │   │       ├── openai.py
  │   │       ├── ollama.py
  │   │       └── bedrock.py
  │   └── schemas/
  │       ├── saju.py          # Request/Response 스키마
  │       └── fortune.py
  ├── tests/
  └── pyproject.toml
  ```

**Acceptance Criteria:**
- FastAPI 서버가 `uvicorn`으로 기동되어 `/docs` (Swagger) 접근 가능
- 프로젝트 구조가 위 트리와 일치

#### Step 1.2: 만세력 계산 엔진 구현
- `ssaju` npm 패키지의 로직을 Python으로 포팅하거나, 직접 구현
- 핵심 기능:
  - 양력 → 음력 변환
  - 연주(年柱): 입춘 기준 천간지지 계산
  - 월주(月柱): 절입일(24절기) 기준 계산
  - 일주(日柱): 기준일로부터 60갑자 순환
  - 시주(時柱): 12시진 기반 계산
  - 오행(五行) 분석: 각 주의 오행 분포
  - 십성(十星) 계산: 일간 기준 십신 배치
  - 대운(大運) 계산: 성별 + 연주 기반

**Acceptance Criteria:**
- `calculate_saju("1990-05-15", 14, "male")` 호출 시 정확한 4주 + 오행 JSON 반환
- 1920~2050년 범위의 날짜에 대해 정확한 결과
- 절입일 경계 케이스 (예: 입춘 당일) 정확히 처리
- 계산 시간 < 10ms

#### Step 1.3: LLM Gateway 구현
- 추상 LLM 인터페이스 정의
- Provider 구현: Claude, OpenAI, Ollama, AWS Bedrock
- LiteLLM 활용 검토 (이미 멀티 프로바이더 지원)
- 폴백 체인: Claude → OpenAI → Ollama

**Acceptance Criteria:**
- `LLMGateway.generate(prompt, provider="claude", language="en")` 동작
- Provider 장애 시 자동 폴백
- 응답에 target language가 반영됨

#### Step 1.4: 사주 해석 프롬프트 엔진
- 사주 JSON → 운세 해석 프롬프트 변환
- 해석 유형별 프롬프트 템플릿:
  - `basic_reading`: 기본 사주 해석 (성격, 적성, 재능)
  - `daily_fortune`: 오늘의 운세 (일진 기반)
  - `monthly_fortune`: 이번 달 운세
  - `yearly_fortune`: 올해 운세
  - `compatibility`: 두 사람 궁합
  - `fortune_calendar`: 월별 운세 달력
- 다국어 지시: 프롬프트에 target language 포함

**Acceptance Criteria:**
- 6종 해석 유형 프롬프트가 사주 JSON을 올바르게 포함
- 프롬프트에 언어 지시가 포함되어 LLM이 해당 언어로 응답
- 한국 사주 문화의 고유 용어를 설명과 함께 포함 (예: "오행(Five Elements)")

#### Step 1.5: REST API 엔드포인트
- `POST /api/v1/saju/calculate` — 사주팔자 계산
- `POST /api/v1/fortune/basic` — 기본 사주 해석
- `POST /api/v1/fortune/daily` — 오늘의 운세
- `POST /api/v1/fortune/monthly` — 이번 달 운세
- `POST /api/v1/fortune/yearly` — 올해 운세
- `POST /api/v1/fortune/compatibility` — 궁합
- `POST /api/v1/fortune/calendar` — 운세 달력
- `GET /api/v1/languages` — 지원 언어 목록

**Acceptance Criteria:**
- 모든 엔드포인트가 Swagger에 문서화됨
- 입력 검증: 잘못된 날짜, 미래 날짜 등에 적절한 에러 응답
- 응답 시간: 사주 계산 < 100ms, LLM 해석 < 30s (스트리밍 지원)

---

### Phase 2: Frontend (Kotlin Multiplatform)

#### Step 2.1: KMP 프로젝트 구조 생성
```
frontend/
├── composeApp/
│   ├── src/
│   │   ├── commonMain/        # 공통 UI + 비즈니스 로직
│   │   ├── androidMain/       # Android 전용
│   │   ├── iosMain/           # iOS 전용
│   │   └── wasmJsMain/        # Web 전용
│   └── build.gradle.kts
├── shared/
│   ├── src/
│   │   └── commonMain/        # API 클라이언트, 모델
│   └── build.gradle.kts
├── gradle/
└── build.gradle.kts
```

**Acceptance Criteria:**
- `./gradlew :composeApp:assembleDebug` (Android) 빌드 성공
- iOS 시뮬레이터에서 앱 기동
- Web (Wasm) 브라우저에서 로드

#### Step 2.2: UI 화면 설계 및 구현
- **입력 화면**: 생년월일 DatePicker + 태어난 시 (12시진 선택) + 성별 + 언어 선택
- **사주 결과 화면**: 4주 차트 (천간/지지/오행 시각화) + 오행 분포 그래프
- **운세 해석 화면**: LLM 해석 결과 (스트리밍 표시) + 공유 기능
- **궁합 화면**: 두 사람 입력 → 궁합 점수 + 해석
- **운세 달력**: 월별 운세 캘린더 뷰
- **설정**: LLM 프로바이더 선택, 언어 설정

**Acceptance Criteria:**
- 6개 주요 화면이 모두 구현됨
- 사주 차트가 천간/지지를 한자 + 영문 병기로 표시
- 오행 분포가 색상별 바 차트로 시각화 (목=초록, 화=빨강, 토=노랑, 금=흰색, 수=파랑)
- 12시진 선택이 한자 + 시간대 병기 (예: "子 (23:00-01:00)")

#### Step 2.3: API 클라이언트 + 상태 관리
- Ktor HttpClient로 백엔드 API 연동
- Kotlin Flow 기반 상태 관리
- 오프라인 캐시: 최근 조회한 사주 결과 로컬 저장

**Acceptance Criteria:**
- API 호출 → UI 반영 플로우 동작
- 네트워크 에러 시 적절한 에러 UI 표시
- 최근 3건 사주 결과가 로컬에 캐시됨

#### Step 2.4: 다국어 UI
- LLM이 운세 결과를 요청 언어로 생성
- UI 레이블은 기본 영어, 사주 용어는 한자 + 현지어 병기
- 사용자 브라우저/시스템 언어 자동 감지

**Acceptance Criteria:**
- 영어/일본어/중국어/한국어로 전체 UI 흐름 동작
- 사주 용어가 한자 원문과 함께 표시

---

### Phase 3: Integration & Polish

#### Step 3.1: E2E 통합 테스트
- Backend: pytest로 만세력 계산 정확도 테스트 (알려진 사주 케이스 10건+)
- Frontend: 입력 → API 호출 → 결과 표시 플로우 E2E 테스트

#### Step 3.2: 프롬프트 품질 개선
- 다양한 사주 조합에 대한 해석 품질 검증
- Few-shot 예시 추가로 해석 일관성 향상
- 문화적 뉘앙스 검증 (한국 사주 전문가 관점)

#### Step 3.3: 배포
- Backend: Docker → AWS ECS 또는 Railway
- Frontend: Android → Play Store, iOS → App Store, Web → Vercel/Cloudflare

---

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| 만세력 계산 정확도 | 높음 | `ssaju` 로직 참조 + 알려진 사주 데이터로 검증. 절입일(24절기) 경계 케이스 집중 테스트 |
| LLM 해석 품질 편차 | 중간 | Few-shot 프롬프트 + 구조화된 출력 포맷 강제. 프로바이더별 프롬프트 튜닝 |
| LLM 비용 | 중간 | 결과 캐싱 + Ollama 로컬 폴백으로 비용 절감 |
| KMP Web (Wasm) 성숙도 | 중간 | Compose Multiplatform Web은 아직 alpha → Web은 별도 React 프론트로 대체 가능한 플랜 B 준비 |
| 다국어 사주 용어 정확성 | 중간 | 프롬프트에 용어 사전(glossary) 포함, 한자 원문 병기 |

---

## Verification Steps

1. **만세력 정확도**: 10개 이상의 알려진 생년월일시에 대해 전문 만세력 사이트와 결과 대조
2. **API 응답**: 각 엔드포인트 정상 응답 + 에러 케이스 확인
3. **LLM 멀티 프로바이더**: Claude, OpenAI, Ollama 각각으로 해석 생성 확인
4. **다국어**: 영/일/중/한 4개 언어로 전체 플로우 검증
5. **멀티플랫폼**: Android 에뮬레이터 + iOS 시뮬레이터 + 웹 브라우저 각각에서 동작 확인

---

## Priority Order

1. **Step 1.2** (만세력 엔진) — 핵심 도메인 로직, 모든 것의 기반
2. **Step 1.4** (프롬프트 엔진) — LLM 연동의 핵심
3. **Step 1.3** (LLM Gateway) — 멀티 프로바이더 지원
4. **Step 1.5** (REST API) — 프론트엔드 연동 인터페이스
5. **Step 2.1-2.2** (KMP + UI) — 사용자 경험
6. **Step 2.3-2.4** (API 연동 + i18n) — 통합
7. **Phase 3** (테스트 + 배포) — 품질 보증
