# [승급 계획서] Project Grade B → A Upgrade Plan
**- "오늘의 하루" 프로젝트를 엔터프라이즈급(Grade A)으로 격상시키기 위한 로드맵 -**

---

## 1. 목표 (Goal)
현재 **Grade B (잠재력 있음)** 평가를 받은 프로젝트를 기술적 완성도, 보안성, 확장성을 보강하여 **Grade A (상용 서비스 수준)**로 끌어올린다.

---

## 2. 단계별 실행 전략 (Step-by-Step Strategy)

### Phase 1: 구조적 리팩토링 (Refactoring) - *기초 다지기*
**"한 지붕 세 가족(HTML/CSS/JS) 분가시키기"**
- **현재**: `index.html` 파일 하나에 2,000줄이 섞여 있음.
- **Grade A 요건**: 관심사의 분리 (Separation of Concerns)
  1.  **HTML**: 구조만 담당 (`index.html`)
  2.  **CSS**: 스타일만 담당 (`styles/main.css`, `styles/modal.css`)
  3.  **JS**: 로직 담당 (`js/app.js`, `js/calendar.js`, `js/auth.js`)
- **기대 효과**: 코드 가독성 향상, 유지보수 용이성 확보.

### Phase 2: 데이터 및 보안 강화 (Security & Data) - *가장 시급*
**"장난감 칼(localStorage) 버리고 진짜 검(DB) 쥐기"**
- **현재**: 브라우저 `localStorage`에 비밀번호와 일기를 저장 (보안 취약, 데이터 증발 위험).
- **Grade A 요건**: BaaS (Backend as a Service) 도입
  1.  **Firebase** 또는 **Supabase** 연동:
      - 인증(Authentication) 기능을 사용하여 안전한 로그인 구현.
      - Firestore/PostgreSQL을 사용하여 클라우드 데이터베이스에 일기 저장.
  2.  **보안 조치**:
      - `innerHTML` 사용을 중단하고 `textContent` 사용 (XSS 방지).
      - 사용자별 데이터 접근 권한 규칙(Security Rules) 설정.

### Phase 3: 아키텍처 패턴 도입 (Architecture) - *전문가 레벨*
**"스파게티 코드 정리하기"**
- **현재**: UI 코드와 데이터 처리 코드가 뒤엉켜 있음.
- **Grade A 요건**: MVC 패턴 또는 컴포넌트 기반 설계
  - **Model**: 데이터 처리 (예: `DiaryManager` 클래스)
  - **View**: 화면 렌더링 (예: `CalendarRenderer` 클래스)
  - **Controller**: 이벤트 처리 및 중재
- **기대 효과**: 기능 추가 시 다른 코드를 망가뜨리지 않음.

### Phase 4: 배포 및 운영 (DevOps)
**"내 컴퓨터에서만 되는 거 말고, 세상에 내놓기"**
- **현재**: 로컬 파일 실행.
- **Grade A 요건**:
  - **Git**: 버전 관리 시스템 사용.
  - **Hosting**: Vercel, Netlify 등을 통한 정식 웹 호스팅.
  - **CI/CD**: 코드를 올리면 자동 배포되도록 설정.

---

## 3. 시니어 엔지니어의 조언 (Advice)

> "Grade A로 가는 가장 빠른 길은 **'데이터의 독립'**입니다."

지금 당장 모든 것을 고칠 필요는 없습니다. 가장 먼저 **`localStorage`를 걷어내고 Firebase 같은 진짜 DB를 붙이는 것**부터 시작하세요. 이것 하나만 해결되어도 보안(Security)과 데이터 무결성(Integrity) 점수가 급상승하여 **B+ ~ A-** 등급으로 즉시 올라갈 수 있습니다.
