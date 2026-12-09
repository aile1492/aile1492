# 김민관 (Minkwan Kim)

**게임 AI Tooling · QA/개발 자동화 엔지니어 | 상용 게임 클라이언트 8년+ · 성능 최적화**

8년 7개월간 상용 모바일·TV 게임 클라이언트(Cocos Creator/JS)와 서버(C++)를 개발·운영하며 50종 이상의 콘텐츠를 출시했습니다. 반복되는 실기기 회귀 QA, 엔진 포팅, 콘텐츠 제작 병목을 **결정론적 검증 코드와 AI 에이전트의 하이브리드 구조**로 해결하고 있습니다.

- [Notion 포트폴리오](https://aile1492.notion.site/AI-Game-Development-Portfolio-33413eca6587815c98e5da909b315272) · [전체 포트폴리오 저장소](https://github.com/aile1492/ai-game-dev-portfolio) · `mingwan1492@naver.com`

---

## 핵심 성과 요약

- **무인 실기기 회귀 QA 자동화 (Tool + AI 하이브리드)**: 앱 무수정 ADB raw 캡처(중앙값 997.8ms, PNG 대비 약 4배 단축) + 0-토큰 결정론 코어 + 예산형 AI 게이트로 AI 단독 자동화 대비 작업 시간 **30% 단축** → [사례 문서](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/unattended-device-qa-automation.md)
- **저사양 Android/Fire TV 성능·ANR 최적화 (스토어 배포 완료)**: OpenSL 오디오 스레드 분리, PCM 16MiB LRU, JS 누수 정리, ETC1 자동 토글, 초기 스크립트 분할로 메모리 **400MB → 240MB(40%↓)**, 초기 부팅(`Displayed`) **10.5~11.6초 → 6.3~7.0초(약 40%↓)** → [사례 문서](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/low-ram-mobile-tv-optimization.md)
- **재현 가능한 QA·포팅 에이전트**: [`Game QA Agent`](https://github.com/aile1492/game-qa-agent) (10,000 보드 감사, 1,000 Run/Replay 100%, 조작 8→1회, CI 통과) 및 [Cocos Creator Porting Agent & MCP](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/cocos-porting-agent-mcp.md)
- **단독 게임 출시**: [`Word Bloom`](https://github.com/aile1492/word-bloom) 기획~Android 빌드~[Google Play 출시](https://play.google.com/store/apps/details?id=com.wordbloom.game)

---

## 대표 저장소 & 사례

| 프로젝트 | 핵심 내용 | 기술 | 링크 |
|---|---|---|---|
| **Game QA Agent** | 결정적 시뮬레이션·Playwright·AI Function Calling 기반 게임 QA 자동화 (CI 통과) | TypeScript, Playwright, OpenAI API, Actions | [Repo](https://github.com/aile1492/game-qa-agent) |
| **무인 실기기 QA 자동화** | 앱 무수정 ADB raw 캡처 + 0-토큰 결정론 코어 + 예산형 AI 게이트 (작업 시간 30%↓) | Python, ADB, CV/OCR, LLM Gate | [사례](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/unattended-device-qa-automation.md) |
| **Cocos Porting Agent & MCP** | 독립 TypeScript Agent + Cocos Creator MCP 기반 엔진 버전업·Chrome 검증 프로토타입 | TypeScript, Node.js, MCP, Chrome | [사례](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/cocos-porting-agent-mcp.md) |
| **저사양 메모리·로딩 최적화** | C++ OpenSL/PCM LRU + JS 누수 + ETC1 + 초기 번들 분할 (400→240MB, 10.5→6.5초, 스토어 배포) | C++, JS, Android NDK, ETC1 | [사례](https://github.com/aile1492/ai-game-dev-portfolio/blob/master/docs/projects/low-ram-mobile-tv-optimization.md) |
| **Code Search Agent** | Tree-sitter 구조 청킹 + ChromaDB + LangGraph 기반 코드 시맨틱 검색 | Python, FastAPI, LangGraph, Next.js | [Repo](https://github.com/aile1492/code-search-agent) |
| **Word Bloom** | Godot 4 기반 모바일 단어 퍼즐 (기획~Google Play 출시 단독 완료) | Godot 4, GDScript, ComfyUI | [Repo](https://github.com/aile1492/word-bloom) · [Store](https://play.google.com/store/apps/details?id=com.wordbloom.game) |

---

## 기술 스택

- **AI Tooling & QA 자동화**: Python, TypeScript, Playwright, ADB, MCP, LangGraph, FastAPI, Tree-sitter, ChromaDB, GitHub Actions, Claude / Codex / Gemini 워크플로
- **게임 클라이언트 · 서버 (8년+)**: C++, JavaScript, TypeScript, Cocos Creator, Visual Studio, Android Studio, Xcode
- **성능 · 릴리즈**: OpenSL/PCM 오디오 최적화, Android ETC1, JS/V8 메모리 누수 분석, 번들 분할, CDN 핫업데이트
- **게임 제작 · 보조**: Godot 4 (GDScript), Phaser 3, ComfyUI, Unreal Engine 5 공식 샘플 로그 분석(보조 프로젝트)
