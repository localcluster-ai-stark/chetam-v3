# Chetam v3: Multimodal Web Recon Scout Agent Design

## 1. 개요
체탐(Chetam)은 하이퍼-클러스터의 '눈'과 '귀'를 담당함. 단순한 HTML 파서가 아니라, VLM(GLM-5)을 두뇌로 삼아 인간처럼 스크린을 보고 마우스를 움직이는 멀티모달 정찰 에이전트.

## 2. 핵심 메커니즘
1. **Human-like Browser Automation**: Playwright의 Stealth 확장을 사용하여 마우스 Jitter, 렌더링 딜레이 등 휴먼 패턴 시뮬레이션. Cloudflare 등 안티-봇(Anti-Bot) 시스템 우회.
2. **Multimodal Perception**: 
    - DOM을 읽지 않고 뷰포트 스크린샷 캡처.
    - 캡처된 이미지를 MS3U의 744B VLM 모델에 넘겨 "이 버튼의 위치와 의미"를 파악함.
    - 유튜브 영상 프레임 샘플링 및 음성 스크립트 결합 분석을 통한 하이퍼-컨텍스트 수집.
3. **Memory Injection**: 획득한 최신 시장/기술 동향을 즉시 기와(Giwa) Universal Pool에 주입하여 클러스터 전체 지능 업그레이드.

## 3. 지덕체형(.jdc) 반영
- **지(智)**: 타겟 도메인의 네비게이션 트리 (예: GitHub, YouTube, Docs 구조).
- **덕(德)**: 무리한 요청(DDoS 유발) 금지, 봇 탐지 시 즉각 퇴각 후 전략 수정 룰.
- **체(體)**: `TAKE_SCREENSHOT`, `SIMULATE_SCROLL`, `READ_YOUTUBE_FRAME` 등 멀티모달 액션.

## 4. 검증 계획
- "최신 Rust 프레임워크 문서 요약" 명령 시, 봇 탐지를 회피하고 화면을 인지하여 스크롤하며 정보를 수집하는 시뮬레이션 수행.

---
*Chetam - Eyes everywhere, unseen by any.*
