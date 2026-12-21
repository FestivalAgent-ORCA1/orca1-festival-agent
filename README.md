# 주말의 입장권

국내 축제를 유저가 고른 조건과 쌓인 데이터에 따라 추천하고, 고른 축제로 하루 일정까지 짜 주는 AI 서비스예요.

"이번 주말 서울에서 갈 만한 축제 있어?"라고 물으면 축제를 골라 줘요. "토요일에 갈 건데 일정 짜 줘"라고 하면 근처 식당·관광지·카페를 넣고, 차로 이동하는 시간까지 계산해서 시간표를 만들어 줘요.

ORCA AI Agent Project에서 ORCA1 팀 5명이 2026년 10월부터 11월까지 제작했어요.

> 서비스는 2026년 12월 21일에 운영을 마쳤어요. DB로 쓰던 Aiven 무료 플랜이 끝나는 날에 맞춰 닫아서, 지금은 사이트에 들어가도 제대로 동작하지 않아요. 실제로 쓰는 모습은 아래 자료를 통해 확인해 주세요.



## 이렇게 써요

### 1. 취향을 고르고 축제 둘러보기

가입하면 연령대, 좋아하는 지역(최대 3곳), 관심사를 골라요. 관심사는 음악·공연, 음식·먹거리, 빛·야경 같은 12가지 중에서 1~5개를 고를 수 있어요. 홈 화면에서는 고른 취향과 찜한 축제를 바탕으로 축제를 추천하고, 왜 추천했는지도 한 줄로 알려 줘요.

<p>
  <img align="top" src="docs/images/home.jpg" width="250" alt="홈 화면">
  <img align="top" src="docs/images/home-recommend.jpg" width="250" alt="홈 화면의 취향 맞춤 추천">
</p>

축제 목록에서는 지역, 이름, 분위기로 축제를 찾을 수 있어요. 상세 화면에서는 기간, 장소, 운영 시간, 요금을 보여 주고, "이 축제로 일정 짜기" 버튼으로 바로 일정을 만들 수 있어요.

<p>
  <img align="top" src="docs/images/festival-detail.jpg" width="250" alt="축제 상세 화면">
</p>

### 2. AI에게 말로 물어보기

AI 일정 탭에서 평소 말하듯이 물어보면 돼요. "이번 주말"처럼 날짜를 대충 말해도 알아서 날짜를 계산해서 찾아요. 답 아래에는 축제 카드가 붙고, 이어서 물어볼 만한 문장이 버튼으로 나와요.

<p>
  <img align="top" src="docs/images/chat-recommend.png" width="250" alt="AI 채팅으로 축제 추천받기">
</p>

### 3. 하루 일정 받기

갈 축제를 정하고 "일정 짜 줘"라고 하면 축제를 중심으로 점심, 저녁, 관광지, 카페를 넣어 시간표를 만들어 줘요. 방문 날짜를 말하지 않으면 축제 기간 안에서 날짜를 골라 달라고 되묻고, 시간을 말하지 않으면 10시부터 21시까지로 잡아요.

시간표에는 장소마다 머무는 시간과 다음 장소까지 차로 걸리는 시간이 나오고, 지도에 방문 순서가 표시돼요. "카페도 넣어 줘", "6시까지만" 같이 말하면 그 부분만 바꿔서 다시 짜 줘요.

<p>
  <img align="top" src="docs/images/chat-itinerary.png" width="250" alt="AI 채팅으로 일정 만들기">
  <img align="top" src="docs/images/itinerary-map.png" width="250" alt="지도와 시간표">
</p>

마음에 드는 일정은 저장해 두면 내 일정에서 다시 볼 수 있어요. 저장한 일정은 다시 계산하거나 지울 수 있어요.

<p>
  <img align="top" src="docs/images/schedule-saved.jpg" width="250" alt="저장한 일정">
</p>

### 4. 찜하고 알림 받기

마음에 드는 축제는 하트를 눌러 찜해 두면 "나의 티켓"에 모여요. 찜한 축제는 시작 7일 전, 하루 전, 당일에 알림함으로 알려 주고, 축제가 끝나면 비슷한 축제를 대신 알려 줘요.

내 정보 화면에서는 나의 티켓, 내 일정, 알림함으로 바로 갈 수 있고, 가입할 때 고른 취향도 언제든 바꿀 수 있어요.

<p>
  <img align="top" src="docs/images/likes.jpg" width="250" alt="찜한 축제 모음(나의 티켓)">
  <img align="top" src="docs/images/notifications.jpg" width="250" alt="알림함">
  <img align="top" src="docs/images/my-page.jpg" width="250" alt="내 정보 화면">
</p>

### 5. 커뮤니티에서 이야기 나누기

다녀온 축제의 팁이나 후기, 가고 싶은 축제 이야기를 게시판에 올리고 댓글로 나눌 수 있어요.

<p>
  <img align="top" src="docs/images/community-list.jpg" width="250" alt="커뮤니티 글 목록">
  <img align="top" src="docs/images/community-list-2.jpg" width="250" alt="커뮤니티 글 목록 이어서">
  <img align="top" src="docs/images/community-post.jpg" width="250" alt="커뮤니티 글과 댓글">
</p>

## 어떻게 만들었나

가장 신경 쓴 점은 AI가 없는 축제나 틀린 날짜를 지어내지 않게 하는 것이었어요.

- 축제 카드는 AI가 쓰지 않아요. AI는 검색 결과 중에서 어떤 축제를 보여 줄지만 고르고, 카드 내용은 서버가 실제 검색 결과로 채워요.
- 일정 계산은 AI에게 맡기지 않았어요. AI는 사용자 말에서 축제, 날짜, 시간만 뽑아내요. 주변 장소 찾기, 이동 시간 계산, 시간표 검사는 코드가 항상 같은 순서로 처리해요.
- 축제 목록은 한국관광공사 TourAPI에서 매주 받아 DB에 저장해 둬요. TourAPI에는 축제 성격을 알 수 있는 정보가 없어서, AI가 소개글을 읽고 관심사 태그를 붙이게 했어요. 추천은 이 태그를 써서 점수를 매겨요.
- 외부 API가 실패해도 대화가 끊기지 않고, 가져온 정보까지만 보여 주면서 안내해요.

| 구분        | 사용한 것                                                        |
| ----------- | ---------------------------------------------------------------- |
| 화면        | React, Vite, 카카오맵 JavaScript SDK (Vercel에 배포)             |
| 서버        | Python 3.11, FastAPI, SQLAlchemy, Alembic (Render에 배포)        |
| DB          | MySQL 8.4 (Aiven)                                                |
| AI          | Groq API, `openai/gpt-oss-120b` 모델                           |
| 외부 데이터 | TourAPI 4.0 (축제, 주변 장소), 카카오모빌리티 길찾기 (이동 시간) |
| 예약 실행   | GitHub Actions (매주 축제 목록 갱신, 매일 찜 알림)               |

배포와 외부 API는 모두 무료 플랜으로 운영했어요.

## 아쉬운 점

- 무료 플랜 한도 때문에 AI 채팅은 1분에 2번 정도까지만 처리할 수 있었어요.
- 이동 시간은 자동차 기준으로만 계산해요. (도보 길찾기는 유료 제휴가 필요하고, 대중교통 길찾기는 카카오모빌리티에서 제공하지 않아 자동차만 고려했어요)
- 관광지 정보가 적은 지역에서는 축제와 식당 위주로 일정이 짜인다는 지역 자체의 이슈는 일반 개인 기준으로는 해결이 어려웠어요.
- 대화 기록을 저장하지 않아서 새로고침하면 사라져요.
- 추천이나 일정이 얼마나 좋은지 수치로 평가해 보지는 못했어요.

## 코드 둘러보기

| 위치                                    | 내용                                                                          |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| [frontend/](frontend/)                   | 웹 화면                                                                       |
| [backend/app/agent/](backend/app/agent/) | AI 채팅 처리                                                                  |
| [backend/app/tools/](backend/app/tools/) | AI가 쓰는 기능: 축제 검색, 주변 장소, 이동 시간, 시간표 배치·검사, 추천 점수 |
| [backend/app/api/](backend/app/api/)     | 서버 API                                                                      |
| [backend/app/batch/](backend/app/batch/) | 예약 실행 작업: 축제 갱신, 태그 붙이기, 찜 알림                               |
| [docs/](docs/)                           | 설계 문서                                                                     |

설계를 더 자세히 보고 싶다면 아래 문서부터 읽어 보셔도 좋아요.

- [AI 처리 흐름](docs/workflow.md): 채팅 메시지 하나가 어떤 순서로 처리되는지
- [Tool 명세](docs/tool-spec.md): AI가 쓰는 기능들의 입력과 출력
- [채팅 응답 형식](docs/agent-response-format.md): 답변이 글, 축제 카드, 시간표, 버튼으로 나뉘는 구조
- [API 명세](docs/api-spec.md), [DB 구조](docs/db-schema.md), [태그와 코드](docs/tags.md)
- [구축 기획서](docs/구축_기획서.md): 처음 세운 계획

## 직접 실행해 보기

운영 서버와 DB는 현재 만기됐지만 코드는 그대로 실행할 수 있어요.

### 화면만 보기

서버나 키 없이 예시 데이터로 화면을 볼 수 있어요. Node.js 22.12 이상과 pnpm이 필요해요.

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

예시 데이터에는 축제 3곳만 있고, 로그인과 AI 채팅은 동작하지 않아요. 자세한 내용은 [frontend/README.md](frontend/README.md)에 있어요.

### 전부 실행하기

Python 3.11, MySQL 8과 TourAPI(공공데이터포털), 카카오 REST API, Groq API 키가 필요해요. `backend/` 폴더에서 실행해요. 아래는 PowerShell 기준이에요.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
copy .env.example .env               # DB 주소, SECRET_KEY, API 키 채우기
alembic upgrade head                 # 테이블 만들기
python -m app.batch.sync_festivals   # 앞으로 90일 동안의 축제 받아오기
python -m app.batch.extract_tags     # 축제마다 관심사 태그 붙이기
uvicorn app.main:app --reload
```

서버가 뜨면 [http://localhost:8000/docs](http://localhost:8000/docs)에서 API를 직접 눌러 볼 수 있어요. 테스트(`python -m pytest`)는 DB나 키 없이 돌아가요.

화면을 서버와 연결하려면 `frontend/.env`에 아래 두 줄을 넣어요. 지도를 보려면 카카오 JavaScript 키(`VITE_KAKAO_MAP_KEY`)도 넣어요. 키가 없으면 지도 대신 방문 순서 그림이 나와요.

```ini
VITE_DATA_MODE=api
VITE_API_BASE_URL=http://localhost:8000
```

## 기획 및 제작 참여자

| 역할       | 이름   | 맡은 일                                                          |
| ---------- | ------ | ---------------------------------------------------------------- |
| 백엔드     | 이소현 | 서비스 기획, 백엔드 총괄, 축제 데이터, AI 채팅, 추천, 일정 계산 |
| 백엔드     | 김민경 | 서비스 기획, 회원, 찜, 일정 저장, 커뮤니티, 알림                 |
| 프론트엔드 | 김건우 | 디자인, 공통 부품, 홈, 축제 목록·상세, 찜                       |
| 프론트엔드 | 황규원 | AI 채팅 화면, 시간표, 카카오맵                                   |
| 프론트엔드 | 이혜정 | 서비스 기획, 프론트 기본 틀, 로그인, 커뮤니티, 알림함, 배포      |
