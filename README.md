# 김민관 (Minkwan Kim)

**AI 에이전트 · 개발 자동화 & 클라이언트 소프트웨어 엔지니어 | 상용 라이브 8년 이상 · 성능 최적화**

> 8년 7개월간 상용 클라이언트 소프트웨어와 멀티플랫폼 릴리즈를 운영하며 겪은 반복 제작, 회귀 검증, 성능 병목을 결정론적 코드와 AI 에이전트·MCP로 해결합니다.

[Notion 포트폴리오](https://aile1492.notion.site/33413eca6587815c98e5da909b315272) · [포트폴리오 저장소](https://github.com/aile1492/ai-game-dev-portfolio) · `mingwan1492@naver.com`

---

## 핵심 성과 한눈에 보기

| 지표 | 요약 |
|---|---|
| **실기기 검증 시간 30% 단축** | 앱 무수정 결정론 코어(74% 0-토큰) + 예산형 AI 게이트 (AI 단독 대비 · 주도 · AI 협업 구현/검증) |
| **메모리 40% 감소** | 저사양 기기 약 400MB → 240MB (실제 스토어 배포 완료 · 주도 · 실기기 검증/배포) |
| **초기 부팅 약 40% 단축** | 1GB 저사양 기기 약 11초 → 6.5초 (약 4.5초 단축 · 실제 스토어 배포 완료) |
| **상용 8년 7개월 + 1인 출시** | 라이브 콘텐츠 50종+ 개발·멀티플랫폼 운영 · `Word Bloom` Google Play 단독 출시 |

---

## 대표 프로젝트

| 프로젝트 | 한 줄 요약 | 주요 기술 | 링크 |
|---|---|---|---|
| **Code Search Agent** | Tree-sitter 7언어 AST 청킹 + ChromaDB 벡터 검색 + AI Rerank · Next.js SSE 답변 | Python, FastAPI, ChromaDB, Next.js | [Repo](https://github.com/aile1492/code-search-agent) |
| **AI Research Agent** | LangGraph 5단계 자율 조사 워크플로 · 반복 상한·폴백 · SSE 실시간 진행 (Vercel 배포) | Python, LangGraph, FastAPI, Next.js | [Repo](https://github.com/aile1492/ai-research-agent) · [Demo](https://ai-research-agent-nine-ashy.vercel.app) |
| **Game QA Agent** | 100단계 규칙 검사·시드 시뮬레이션·Playwright 브라우저 검증 통합 (CI 100% 재현) | TypeScript, Playwright, OpenAI API | [Repo](https://github.com/aile1492/game-qa-agent) |
| **Porting Agent & MCP** | 독립 TS Agent(승인 후 변경 감지 중단·Worklog) + 전용 MCP(빌드·Chrome 오류 수집) | TypeScript, Node.js, MCP | [사례 문서](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/cocos-porting-agent-mcp.md) |
| **무인 실기기 회귀 자동화** | 앱 무수정 ADB raw(4배↑) + 74% 결정론 코어 + 예산형 AI · Fail-Closed (30%↓ · 주도 · AI 협업) | Python, ADB, CV/OCR | [사례 문서](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/unattended-device-qa-automation.md) |
| **저사양 메모리·부팅 최적화** | C++ 오디오 워커 분리·JS 누수 정리·ETC1·초기 분할로 400→240MB, 스토어 배포 (주도 · 실기기 검증) | C++, JS, OpenSL, ETC1 | [사례 문서](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/low-ram-mobile-tv-optimization.md) |
| **Word Bloom** | 기획·개발·결제·광고·Android 빌드까지 1인 완주한 Google Play 출시 모바일 앱 | Godot 4, GDScript, ComfyUI | [Repo](https://github.com/aile1492/word-bloom) · [Store](https://play.google.com/store/apps/details?id=com.wordbloom.game) |

---

## 사용 기술

- **AI 에이전트 · 자동화 (2년)**: Python, TypeScript, Claude Code, Codex, MCP, LangGraph, FastAPI, Tree-sitter, ChromaDB, Playwright, ADB, GitHub Actions
- **상용 클라이언트 · 릴리즈 (8년+)**: JavaScript, Cocos Creator, Android Studio, Xcode, 멀티플랫폼 빌드·배포, C++(기존 프레임워크 기반 콘텐츠 서버 · 오디오/빌드 수정)
- **성능 최적화**: OpenSL 오디오, PCM LRU, Android ETC1, JS 메모리 프로파일링, 초기 스크립트 분할
- **개인 프로젝트 · 프로토타입**: Godot 4, Phaser 3, Three.js, Blender(Python), Next.js, ComfyUI
