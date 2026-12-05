# 🧊 FrigoGo Frontend (프리고고 프론트엔드)
> **냉장고 속 남은 식재료로 시작하는 AI 맞춤 레시피 & 게이미피케이션 집밥 커뮤니티 (Client)**

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Zustand](https://img.shields.io/badge/Zustand-F0DB4F?style=for-the-badge&logo=zustand&logoColor=black)](https://zustand-demo.pmnd.rs/)
[![React Query](https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)](https://tanstack.com/query)
[![Styled Components](https://img.shields.io/badge/Styled_Components-DB7093?style=for-the-badge&logo=styledcomponents&logoColor=white)](https://styled-components.com/)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

---

## 📖 프론트엔드 프로젝트 소개
**FrigoGo**는 냉장고 속 식재료를 관리하고 남은 재료로 가능한 맞춤형 요리를 추천받아 완성하며, 요리 인증 및 집밥 커뮤니티 활동을 통해 경험치(XP)와 레벨이 상승하고 뱃지를 해금하는 게이미피케이션 기반 요리 커뮤니티 플랫폼입니다.

백엔드 API와 유기적으로 연동되어 **다중 소셜 로그인(OAuth 2.0) 인증 흐름, Zustand 전역 스토어 기반의 실시간 레벨·XP 상태 동기화** 등 사용자 몰입도를 높이는 UI/UX를 구현했습니다.

* **🔗 라이브 서비스 링크**: [https://frigogo.duckdns.org/](https://frigogo.duckdns.org/) (AWS EC2 · Ubuntu)
* **📦 배포 전용 레포지토리**: `/deploy-frigogo`
* **📑 상세 기술 명세 및 트러블슈팅**: 👉 **[FrigoGo GitHub Wiki 바로가기](../../wiki)**

---

## ✨ 주요 구현 기능 (담당 파트 중심)

### 1. 통합 회원 인증 및 다중 소셜 로그인 UI (`Auth`)
* **로컬 및 OAuth 2.0 소셜 인증 화면 구축**: 이메일 회원가입 모달 및 로그인 폼과 함께 **카카오, 구글, 네이버 OAuth 2.0** 소셜 로그인 연동 UI를 구현했습니다.
* **유효성 검증 및 예외 처리**: 이메일 형식, 비밀번호 규칙, 중복 체크 등 실시간 폼 유효성 피드백을 제공하고, 비로그인 사용자의 권한 제한 페이지 접근 시 안내 및 로그인 유도 플로우를 처리했습니다.

### 2. 미션·레벨·뱃지 UI & Zustand 상태 동기화 (`Mission · Level · Badge`)
- **뱃지 컬렉션 및 해금 상태 UI**:
  - 20종 뱃지의 해금 여부와 달성 조건·보상 정보를 한눈에 확인할 수 있는 뱃지 컬렉션 화면을 구현하고, 조건 달성 시 잠금 상태가 해제되도록 연동했습니다.
- **미션·레벨·XP 시각화 및 Zustand 전역 상태 동기화**:
  - 현재 레벨(`memberLevel`), 누적 경험치(`memberXp`), 다음 레벨까지의 진행도 게이지 바 및 미션 현황 UI를 구현했습니다.
  - **Zustand 전역 스토어**와 프로필·헤더 컴포넌트를 바인딩하여, 요리 인증이나 활동 완료 직후 별도 새로고침 없이 레벨과 XP 수치가 실시간으로 반영되도록 동기화했습니다.

### 3. 프로 사이드바 및 프로필 패널 UI (`Pro Sidebar & Drawer`)
* **직관적인 네비게이션 사이드바**: 나의 활동(저장된 레시피, 뱃지, 커뮤니티 게시글), 프로필 설정 등 핵심 서비스 메뉴를 빠르게 탐색할 수 있는 프로 사이드바 레이아웃을 설계하고 구현했습니다.
* **실시간 유저 프로필 패널**: 사이드바 및 우측 슬라이드 패널에 현재 로그인한 유저의 프로필 이미지, 닉네임, 레벨·XP 요약, 보유 뱃지 현황을 실시간으로 바인딩했습니다.

---

## 🛠 기술 스택 (Tech Stack)

- **Core**: React, JavaScript (ES6+), React Router DOM
- **State & Server State**: Zustand, TanStack React Query (`useMutation`)
- **Network & Forms**: Fetch API, Axios, React Hook Form
- **Styling**: Styled-components, CSS3
- **Build & Deployment**: CRACO (`yarn build`), AWS EC2 · Nginx

---

## 📂 프로젝트 구조 (Directory Structure)

```text
front/
 ┣ public/
 ┃  ┗ assets/          # 뱃지 아이콘, 일러스트 및 정적 이미지 리소스
 ┗ src/
    ┣ api/             # API 요청 모듈
    ┣ components/      # 공통 UI 컴포넌트
    ┣ config/          # 환경 및 서비스 설정
    ┣ context/         # React Context 모듈
    ┣ hooks/           # 반응형 Query 로직
    ┣ keyframes/       # CSS 애니메이션 키프레임 정의
    ┣ pages/           # 주요 페이지 뷰 (Main, Login, Fridge, Community, Badge&Mission 등)
    ┣ routes/          # 라우터 설정
    ┣ store/           # Zustand 전역 상태 스토어
    ┣ styles/          # 전역 스타일 및 테마 설정
    ┗ utils/           # 유틸리티 함수
```
