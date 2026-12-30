# 북커버 AI · Frontend

> 창작자가 도서를 등록·관리하고, 책 내용에 어울리는 표지를 AI로 만드는 웹 서비스

KT AIVLE School 미니프로젝트 4~5차 · 6인 팀<br>
백엔드: [book-cover-ai-backend](https://github.com/yoooonnn/book-cover-ai-backend)

## 프로젝트 소개

4차에서 React 화면과 json-server로 시작했고, 5차에서 Spring Boot 백엔드로 교체하며
회원가입, JWT 로그인, 마이페이지, 키워드 탐색 화면을 추가했습니다.

## 화면

| 도서 목록 | 도서 등록 | 도서 상세 |
| --- | --- | --- |
| <img width="1920" height="1290" alt="book-list" src="https://github.com/user-attachments/assets/c3f6107a-b2bc-4090-b333-3fb8353ef5eb" /> | <img width="1920" height="1290" alt="book-new" src="https://github.com/user-attachments/assets/8b95fbeb-947d-4d0a-b55c-c71ec72d4129" /> | <img width="1920" height="1290" alt="book-detail" src="https://github.com/user-attachments/assets/b8f2744e-535d-4bc5-9fa4-9ed332b337a5" /> |

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 회원 | 회원가입(관심 장르 3개), 로그인, 비밀번호 재설정, 마이페이지 |
| 도서 목록 | 검색어·장르·등록일·상태 필터, 최신순 정렬, 선택 삭제 |
| 도서 등록·수정 | 필수값·글자 수 검사, 임시저장, 작성 중 이탈 확인 |
| 표지 | AI 생성·수정, 이미지 업로드(5MB 이하), 다운로드 |
| 키워드 탐색 | 베스트셀러와 월별 키워드로 표지 프롬프트 작성 |
| 오프라인 | 저장해 둔 도서 목록·상세 조회 |

## 표지 생성 흐름

```mermaid
flowchart LR
    A[베스트셀러·월별 키워드] --> B[키워드 최대 5개 선택]
    B --> C[책 정보 + 키워드로 프롬프트 작성]
    C --> D[OpenAI 이미지 API]
    D --> E[현재 표지와 비교]
    E --> F[적용 후 도서 저장]
```

도서 등록·수정 화면에서는 키워드 탐색 없이 바로 표지를 만들 수 있습니다.

![AI 표지 생성](src/assets/ai-cover.png)

## 내 담당 (정서윤)

- 도서 등록·수정 화면: 공용 폼, 필수값 검증, 글자 수 제한, 오류 문구 처리
- 작성 중 이탈 확인, 변경 사항이 없으면 저장 버튼 비활성화
- 로그인·작성자 여부에 따른 화면 접근과 버튼 제어
- 등록 화면에 AI 표지 생성 연결
- 초기 `db.json` 데이터 구조 정리
- 알림·확인 팝업을 공통 모달로 통일

## 트러블슈팅

| 문제 | 원인 | 해결 |
| --- | --- | --- |
| 검색어와 상관없는 책이 나옴 | json-server의 `q`가 표지 base64 문자열까지 검색 | 받아온 목록을 제목·저자로만 거르도록 변경 |

## 구현 포인트

- 공통 요청 훅 `useFetch`: 토큰 첨부, 401 처리, 오류 처리를 한곳에서 관리
- 오프라인 대응: 표지(base64)는 용량이 커서 localStorage 대신 IndexedDB에 저장, 로그아웃 시 삭제
- 권한: 화면에서는 버튼만 제어하고, 실제 권한은 서버에서 검사

## 기술 스택

React 19, React Router 7, Vite 8, Swiper, IndexedDB, OpenAI Images API

## 실행 방법

Node.js 20.19 이상(또는 22.12 이상)이 필요합니다.
먼저 [백엔드](https://github.com/yoooonnn/book-cover-ai-backend)를 실행합니다.

프로젝트 루트에 `.env` 파일을 만듭니다.

```
VITE_API_URL=http://localhost:8080
```

```bash
npm ci
npm run dev
```

`http://localhost:5173`에서 회원가입 후 사용합니다.
AI 표지 생성에는 본인의 OpenAI API Key가 필요합니다.

## 프로젝트 구조

```text
src/
├─ api/          요청 훅, 오프라인 캐시
├─ components/   공통 UI, 폼, 표지 생성, 키워드 탐색
├─ hooks/        키워드 탐색 상태, 외부 데이터 요청
├─ pages/        화면
├─ styles/       스타일
└─ utils/        권한 판단, 키워드 처리
```
