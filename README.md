# 🤖 Make & Notion 기반 멀티채널 소셜 콘텐츠 자동화 파이프라인

노션(Notion) 데이터베이스에 콘텐츠 주제를 등록하고 상태를 `작성요청`으로 변경하면, **인스타그램 · 블로그 · 스레드(Threads) 맞춤형 텍스트와 대표 이미지 URL을 자동으로 생성하여 노션에 저장**하는 노코드 AI 자동화 워크플로우입니다.

---

## 🔗 결과물 바로가기
* **Notion 콘텐츠 요청 데이터베이스 (웹 게시 링크)**: [노션 결과물 확인하기](https://standing-maize-55d.notion.site/42fa0970982d8017af73cf9f05b9d15b?v=42fa0970982d80c3931b000c0e031ff7&source=copy_link)
* **상세 프롬프트 및 트러블슈팅 문서**: [`프롬프트템플릿.md`](./프롬프트템플릿.md)

---

## 🏗️ 워크플로우 구조 (Make Scenario)

![Make 워크플로우 전체 구조](./images/make_workflow.png)

### 실행 흐름 요약
1. **트리거 (`Notion - Watch Data Source Items`)**: 노션 `콘텐츠 요청` 데이터베이스에서 `상태`가 `작성요청`인 항목을 감지합니다.
2. **병렬 라우팅 (`Router`)**: 감지된 하나의 주제를 4개의 경로로 분기하여 동시에 처리합니다.
   * **Route 1 (`HTTP 5` → `Tools 11`)**: 인스타그램 게시물 생성 후 `insta_text` 변수에 저장
   * **Route 2 (`HTTP 9` → `Tools 12`)**: 블로그 포스팅 생성 후 `blog_text` 변수에 저장
   * **Route 3 (`HTTP 10` → `Tools 13`)**: 스레드(Threads) 게시물 생성 후 `thread_text` 변수에 저장
   * **Route 4 (`Tools 14` → `Google Gemini AI 19` → `Notion 23`)**: 앞서 저장된 채널별 변수를 취합(`Get variables`)한 뒤, 대표 이미지 생성용 영문 프롬프트를 추출하고 최종 결과를 노션에 반영
3. **최종 업데이트 (`Notion - Update a Data Source Item`)**: 생성된 3개 채널 본문과 Pollinations AI 기반 이미지 URL을 노션의 해당 행에 저장하고 `상태`를 `완료`로 변경합니다.

---

## 🛠️ 사용 기술 및 모델 구성

| 구분 | 사용 도구 / 모델 | 역할 |
| :--- | :--- | :--- |
| **자동화 플랫폼** | Make (구 Integromat) | 시나리오 오케스트레이션, 라우팅, 변수 병합 및 URL 인코딩 |
| **데이터베이스** | Notion | 콘텐츠 주제 입력, 상태 트리거 관리 및 생성 결과물 저장 |
| **텍스트 생성 AI** | Claude (`claude-sonnet-4`) | 채널별(인스타그램, 블로그, 스레드) 톤앤매너 맞춤형 원고 작성 |
| **프롬프트 추출 AI** | Google Gemini (`gemini-2.5-flash-lite`) | 주제에 어울리는 영문 이미지 생성 프롬프트 정제 |
| **이미지 생성 AI** | Pollinations AI (`flux` 모델) | API 키 없이 URL 파라미터(`encodeURL`) 기반 대표 이미지 생성 |

---

## 📊 실행 결과 화면 (Notion)

| 주제 1: 바쁜 직장인을 위한 독서습관 만들기 | 주제 2: 겨울철 감기예방 |
| :---: | :---: |
| ![실행결과 1](./images/notion_result_1.png) | ![실행결과 2](./images/notion_result_2.png) |

* **자동 생성 항목**: `인스타그램`(감성 요약 + 해시태그), `블로그`(소제목 기반 정보성 장문), `스레드`(대화체 멀티 포스트), `대표이미지`(1024x1024 규격 이미지 URL)

---

## 💡 주요 트러블슈팅 요약
1. **단일 프롬프트 3종 동시 생성 시 JSON 파싱 및 출력 잘림 문제**
   * *해결*: `Router`를 활용해 3개 채널을 개별 HTTP 모듈로 분리하고, 각각 `max_tokens`를 넉넉히 할당한 뒤 `Set variable` / `Get variables`로 병합하여 안정성을 확보했습니다.
2. **이미지 바이너리(`b64_json`) 및 상대 경로 매핑 오류**
   * *해결*: 노션 `URL` 속성에 바이너리 데이터를 넣을 때 발생하는 유효성 검증 오류를 해결하기 위해, `Pollinations AI`의 URL 기반 생성 방식(`https://image.pollinations.ai/prompt/{{encodeURL(...)}}?width=1024&height=1024&model=flux&seed=42`)으로 전환하여 외부에서 즉시 접근 가능한 이미지 URL을 저장하도록 개선했습니다.
