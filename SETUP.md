# 채용 인터뷰 관리 앱 — 설정 가이드

## 파일 구조

```
실습4_코딩 데모/
├── index.html      # 채용담당자 대시보드
├── schedule.html   # 인터뷰어 가용일 입력 (링크 공유용)
├── config.js       # 설정값 입력 파일 ← 이 파일만 수정하면 됩니다
└── SETUP.md        # 이 문서
```

---

## 1단계 — Firebase 프로젝트 생성

### 1-1. 프로젝트 만들기
1. [Firebase Console](https://console.firebase.google.com) 접속 → **프로젝트 추가**
2. 프로젝트 이름 입력 (예: `interview-scheduler`)
3. Google Analytics는 선택 사항 → **프로젝트 만들기**

### 1-2. 웹 앱 등록
1. 프로젝트 홈 → **`</>`** (웹) 아이콘 클릭
2. 앱 닉네임 입력 (예: `web`) → **앱 등록**
3. 아래와 같은 코드 블록이 나타납니다:

```javascript
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "my-project.firebaseapp.com",
  projectId: "my-project",
  storageBucket: "my-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

4. **이 값들을 `config.js`의 `FIREBASE_CONFIG`에 복사**합니다.

### 1-3. Firestore 데이터베이스 생성
1. 왼쪽 메뉴 → **Firestore Database** → **데이터베이스 만들기**
2. **테스트 모드**로 시작 (나중에 보안 규칙 적용)
3. 리전: `asia-northeast3 (Seoul)` 선택 → **완료**

### 1-4. Firestore 보안 규칙 설정
**Firestore → 규칙 탭**에서 아래 규칙으로 교체:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // 일정 조율 요청: 누구나 읽기 가능, 쓰기는 인증 필요 (향후 추가)
    match /scheduling_requests/{requestId} {
      allow read: if true;
      allow write: if true; // 운영 시 인증 추가 권장

      // 인터뷰어 응답: 누구나 읽기/쓰기 (링크 기반 접근)
      match /responses/{email} {
        allow read, write: if true;
      }
    }

    match /availability_responses/{requestId} {
      allow read: if true;
      match /responses/{email} {
        allow read, write: if true;
      }
    }
  }
}
```

---

## 2단계 — Google Calendar API 설정

### 2-1. Google Cloud Console 접속
1. [Google Cloud Console](https://console.cloud.google.com) → Firebase와 동일한 Google 계정으로 로그인
2. 상단 프로젝트 선택 → Firebase 프로젝트와 **동일한 프로젝트** 선택

### 2-2. Google Calendar API 활성화
1. 왼쪽 메뉴 → **API 및 서비스** → **라이브러리**
2. `Google Calendar API` 검색 → **사용 설정**

### 2-3. OAuth 동의 화면 설정
1. **API 및 서비스** → **OAuth 동의 화면**
2. User Type: **외부** → 만들기
3. 앱 이름, 사용자 지원 이메일 입력
4. **범위 추가**: `https://www.googleapis.com/auth/calendar.events`
5. **테스트 사용자**에 본인 이메일 추가 → 저장

### 2-4. OAuth 클라이언트 ID 생성
1. **API 및 서비스** → **사용자 인증 정보** → **사용자 인증 정보 만들기** → **OAuth 클라이언트 ID**
2. 애플리케이션 유형: **웹 애플리케이션**
3. 이름 입력 (예: `Interview Scheduler`)
4. **승인된 JavaScript 출처** 추가:
   - 로컬 테스트: `http://localhost:8080`
   - GitHub Pages: `https://[username].github.io`
5. **만들기** → 클라이언트 ID 복사 (예: `123456-abc.apps.googleusercontent.com`)
6. **이 값을 `config.js`의 `GOOGLE_CLIENT_ID`에 붙여넣기**

---

## 3단계 — Slack Bot 설정

> 슬랙 DM은 선택 사항입니다. 설정하지 않아도 앱은 동작하지만, 인터뷰어에게 DM 발송이 되지 않습니다.

### 3-1. Slack App 생성
1. [Slack API](https://api.slack.com/apps) → **Create New App** → **From scratch**
2. 앱 이름 입력 (예: `Interview Scheduler`), 워크스페이스 선택 → **Create App**

### 3-2. Bot Token 권한 설정
1. 왼쪽 메뉴 → **OAuth & Permissions**
2. **Bot Token Scopes**에 추가:
   - `chat:write` — 메시지 발송
   - `im:write` — DM 발송
   - `users:read` — User ID 조회 (선택)
3. 상단 **Install to Workspace** → 허용

### 3-3. Bot Token 복사
1. **OAuth & Permissions** → **Bot User OAuth Token** 복사
2. 형식: `xoxb-12345-67890-abcdefghij...`
3. **앱에서 설정 방법**: `index.html` 헤더의 **⚙️ Slack 설정** 버튼 클릭 → 토큰 입력 → 저장
   - 토큰은 브라우저 localStorage에만 저장되며 GitHub에 업로드되지 않습니다.

### 3-4. 인터뷰어 Slack User ID 확인 방법
- Slack 앱에서 해당 멤버의 프로필 → **`···`** → **멤버 ID 복사**
- 형식: `U0123456789`
- 인터뷰어 추가 시 **Slack User ID** 필드에 입력

---

## 4단계 — config.js 최종 설정

`config.js` 파일을 열어 아래와 같이 채워넣습니다:

```javascript
const FIREBASE_CONFIG = {
  apiKey: "AIzaSy...",                          // Firebase 웹 앱 설정에서 복사
  authDomain: "my-project.firebaseapp.com",
  projectId: "my-project",
  storageBucket: "my-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};

const GOOGLE_CLIENT_ID = "123456-abc.apps.googleusercontent.com"; // Google Cloud에서 복사

const APP_BASE_URL = "https://[username].github.io/[repo-name]"; // GitHub Pages URL
// 로컬 테스트 시 "" 로 두면 자동 감지
```

---

## 5단계 — GitHub Pages 배포

### 5-1. GitHub 저장소 생성
1. [GitHub](https://github.com) → **New repository**
2. 저장소 이름 입력 (예: `interview-scheduler`)
3. **Public** 선택 → **Create repository**

### 5-2. 파일 업로드
```bash
git init
git add index.html schedule.html config.js SETUP.md
git commit -m "Initial commit"
git remote add origin https://github.com/[username]/[repo-name].git
git push -u origin main
```

### 5-3. Pages 활성화
1. 저장소 → **Settings** → **Pages**
2. Source: **Deploy from a branch**, Branch: `main`, 폴더: `/ (root)`
3. **Save** → 몇 분 후 URL 생성: `https://[username].github.io/[repo-name]/`

### 5-4. config.js 업데이트
- `APP_BASE_URL`을 생성된 GitHub Pages URL로 업데이트
- `config.js` 다시 커밋 & 푸시

---

## 6단계 — 동작 테스트

| 순서 | 테스트 항목 | 확인 방법 |
|------|------------|---------|
| 1 | Firebase 연결 | `index.html` 접속 → 오류 없이 로드 |
| 2 | 요청 생성 | `+ 새 일정 조율 요청` → Firestore Console에서 문서 확인 |
| 3 | schedule.html 데모 | `schedule.html` 직접 열기 → 샘플 데이터로 미리보기 표시 |
| 4 | 인터뷰어 응답 | schedule.html 링크로 접속 → 슬롯 선택 → 제출 → Firestore 확인 |
| 5 | 공통 일정 집계 | 2명 이상 응답 후 `공통 일정 보기` 클릭 |
| 6 | 캘린더 초대 | Google Calendar 연결 후 일정 확정 → Gmail에서 초대장 수신 확인 |
| 7 | Slack DM | Slack 토큰 설정 후 요청 생성 → 인터뷰어 DM 수신 확인 |

---

## 주의사항

- `config.js`의 Firebase 설정과 Google Client ID는 공개 저장소에 커밋해도 무방합니다.
  - Firebase는 Firestore 보안 규칙으로 보호됩니다.
  - Google OAuth Client ID는 승인된 도메인에서만 동작합니다.
- **Slack Bot Token (`xoxb-...`)은 절대 GitHub에 커밋하지 마세요.**
  - 앱 UI의 ⚙️ Slack 설정을 통해 브라우저에만 저장합니다.
