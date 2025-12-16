# [감사보고서] Security & Compliance Audit Report
**- Project: 오늘의 하루 (Calendar Diary) -**
**- Date: 2024-12-16 -**
**- Auditor: Senior Security Engineer -**

---

## 1. 감사 개요 (Audit Overview)
- **감사 대상**: 소스코드 (`index.html`) 전체 및 데이터 처리 로직
- **감사 기준**: OWASP Top 10 (2021), 개인정보보호 원칙
- **위험도 등급**: **HIGH (높음)**

---

## 2. 주요 보안 취약점 (Key Vulnerabilities)

### 2.1 🚨 CRITICAL: 저장형 XSS (Stored Cross-Site Scripting)
- **위치**: `renderSearchResults` 함수 내 (Line 1945 근처)
- **코드**:
  ```javascript
  textElem.innerHTML = entry.text.replace(regex, '<span ...>$1</span>');
  ```
- **진단**:
  - 검색어 하이라이팅을 위해 `innerHTML`을 사용하고 있습니다.
  - 사용자가 일기 내용에 `<img src=x onerror=alert(localStorage.getItem('users'))>`와 같은 악성 스크립트를 포함하여 저장한 뒤, 해당 내용을 검색하면 스크립트가 실행됩니다.
  - 이는 **세션 탈취**나 **데이터 유출**로 이어질 수 있는 치명적인 취약점입니다.
- **권고**:
  - `innerHTML` 사용을 즉시 중단하십시오.
  - 텍스트 노드를 분리하여 하이라이팅을 구현하거나, `DOMPurify` 같은 라이브러리로 입력값을 살균(Sanitize)해야 합니다.

### 2.2 ⚠️ HIGH: 클라이언트 사이드 인증 및 권한 관리
- **위치**: `login`, `signup` 함수 및 전반적인 데이터 접근 로직
- **진단**:
  - 모든 인증 로직이 브라우저(Client)에서 실행됩니다.
  - 공격자가 브라우저 개발자 도구(Console)를 통해 `currentUser` 변수를 조작하거나 `localStorage` 데이터를 직접 수정하면, **타인의 계정으로 로그인하거나 데이터를 훔쳐볼 수 있습니다.**
  - 비밀번호 해싱(`SHA-256`)이 적용되었으나, 이는 데이터베이스 유출 시 방어책일 뿐, 클라이언트 조작을 막을 수는 없습니다.
- **권고**:
  - 인증 및 권한 검사는 반드시 **서버(Server)**에서 수행되어야 합니다.

### 2.3 ⚠️ MEDIUM: 데이터 무결성 및 가용성 위협
- **위치**: `localStorage` 사용
- **진단**:
  - 브라우저의 저장소는 영구적이지 않습니다. 사용자의 실수나 브라우저 정책에 의해 데이터가 예고 없이 삭제될 수 있습니다.
  - 백업/복구 기능이 전무하여 랜섬웨어 감염이나 기기 분실 시 데이터 복구가 불가능합니다.

---

## 3. 컴플라이언스 및 개인정보보호 (Compliance)

### 3.1 비밀번호 저장 방식
- **현황**: `SHA-256` 해싱 적용.
- **평가**: **준수 (Compliant)**. 평문 저장을 탈피하여 최소한의 보호 조치를 취했습니다. 단, Salt(솔트)가 적용되지 않아 Rainbow Table 공격에는 취약할 수 있습니다.

### 3.2 개인정보 노출
- **현황**: 일기 내용, 사진 등이 암호화되지 않은 상태로 `localStorage`에 저장됨.
- **평가**: 공용 PC 사용 시 정보 유출 위험이 매우 높습니다.

---

## 4. 결론 및 조치 권고 (Conclusion)

### **종합 판정: 조건부 승인 (Conditional Approval)**

> **"XSS 취약점은 즉시 수정해야 하며, 상용 배포는 절대 불가합니다."**

현재 상태는 개인 학습용이나 폐쇄적인 내부 테스트용으로는 용인될 수 있으나, 일반 대중에게 공개하기에는 보안 위험이 너무 큽니다.

### **우선 조치 사항 (Action Items)**

1.  **[즉시] XSS 패치**: `renderSearchResults` 함수의 `innerHTML`을 제거하고 안전한 텍스트 처리 방식으로 변경하십시오.
2.  **[단기] 데이터 백업**: '일기 내보내기(Export to JSON)' 기능을 추가하여 데이터 유실에 대비하십시오.
3.  **[중기] 아키텍처 변경**: Firebase Authentication 및 Firestore를 도입하여 인증과 데이터 저장을 서버로 이관하십시오.
