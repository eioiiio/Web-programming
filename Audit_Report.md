# [감사보고서] Security & Compliance Audit Report
**- Project: 오늘의 하루 (Calendar Diary) -**
**- Version: 1.1 (Post-Patch Audit) -**

---

## 1. 감사 개요 (Audit Overview)
- **감사 대상**: 소스코드 (`index.html`) 및 데이터 처리 로직
- **감사 기준**: OWASP Top 10, 개인정보보호 원칙
- **감사자**: Senior Security Engineer (AI)
- **위험도 등급**: **HIGH (높음)** (기존 CRITICAL에서 하향 조정됨)

---

## 2. 주요 보안 취약점 (Key Vulnerabilities)

### 2.1 클라이언트 사이드 인증 (Authentication) - [부분 해결]
- **현황**: `SHA-256` 해싱을 적용하여 비밀번호가 더 이상 평문으로 저장되지 않음.
- **잔존 위험**:
  - **Rainbow Table 공격**: Salt(솔트) 없이 단순 해싱만 적용되어 있어, 쉬운 비밀번호는 복호화될 가능성이 있음.
  - **Client-Side Logic**: 해싱 로직이 클라이언트에 노출되어 있어, 공격자가 로직을 우회하거나 조작할 수 있음.
- **평가**: 평문 저장보다는 훨씬 안전하지만, 서버 사이드 인증보다는 여전히 취약함.

### 2.2 XSS (Cross-Site Scripting) 위험 - [여전히 존재]
- **발견 사항**: 검색 결과 하이라이팅 로직 등에서 `innerHTML`을 사용하고 있음.
  ```javascript
  // 취약점 예시 코드
  textElem.innerHTML = entry.text.replace(regex, '<span ...>$1</span>');
  ```
- **위험**: 사용자가 일기 내용에 `<img src=x onerror=alert(1)>`과 같은 스크립트를 포함시킬 경우, 검색 시 해당 스크립트가 실행되어 `localStorage`의 토큰이나 데이터를 탈취당할 수 있음.
- **권고**: `textContent`를 사용하거나, DOMPurify 같은 라이브러리를 통해 입력값을 살균(Sanitize) 처리해야 함.

### 2.3 데이터 무결성 및 가용성 (Integrity & Availability) - [여전히 존재]
- **진단**: 로컬 스토리지 의존도가 100%임.
- **시나리오**: 사용자가 브라우저 "방문 기록 삭제"를 실행하거나, 기기를 변경하면 모든 일기 데이터가 사라짐. 백업/복구 메커니즘 전무.
- **권고**: 클라우드 동기화 기능 도입이 필수적임.

---

## 3. 결론 및 조치 권고 (Conclusion)

### **종합 판정: 조건부 승인 (Conditional Approval)**

비밀번호 평문 저장이라는 최악의 보안 홀은 막았으므로, **제한적인 범위(개인 학습용, 소규모 내부 테스트용)** 내에서는 사용 가능합니다.

하지만 **상용 배포(Public Release)**를 위해서는 다음 두 가지가 반드시 해결되어야 합니다:
1.  **XSS 방지**: `innerHTML` 제거.
2.  **데이터 백업**: DB 연동 또는 파일 내보내기 기능 구현.

### **우선 조치 사항 (Action Items)**
1.  **즉시**: `innerHTML`을 사용하는 코드를 찾아 `textContent`로 교체하거나 안전한 방식으로 변경하십시오.
2.  **중기**: Firebase 등을 도입하여 인증과 데이터 저장을 서버로 이관하십시오.
