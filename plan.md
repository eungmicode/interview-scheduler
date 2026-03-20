# 채용 인터뷰 일정 조율 & 현황 관리 웹앱

## Context
채용 담당자가 포지션별 인터뷰 일정을 효율적으로 조율하고 관리하기 위한 앱.
인터뷰어들에게 슬랙으로 링크 공유 → 각자 가능 일정 선택 → 공통 일정 집계 → Google Calendar 초대 발송 → 인터뷰 현황판 관리까지 전체 워크플로우를 지원.

## 파일 구조

```
실습4_코딩 데모/
├── index.html      # 채용담당자 대시보드
├── schedule.html   # 인터뷰어 가용일 입력 (링크 공유용)
├── config.js       # Firebase 설정 + Google Client ID (GitHub 커밋 가능)
└── SETUP.md        # Firebase/Google Cloud/Slack 설정 단계별 가이드

* Slack Bot Token은 config.js에 넣지 않고 앱 설정 UI에서 입력 → localStorage 저장
* GitHub Pages URL: https://[username].github.io/[repo-name]/
* schedule.html 공유 링크도 위 도메인 기준으로 생성됨
```

## 기술 스택

- **프론트엔드**: 순수 HTML/CSS/JavaScript + Tailwind CSS (CDN)
- **데이터**: Firebase Firestore (실시간 다중 기기 접근)
- **Google Calendar**: Google API JS Client (gapi) + OAuth2
- **슬랙 연동**: Slack Bot Token으로 `chat.postMessage` 직접 호출 (DM 발송)
- **배포**: GitHub Pages (정적 파일 호스팅)

## Firestore 데이터 모델

```
scheduling_requests/{requestId}
  - positionName: string
  - candidateName: string
  - round: number (1/2/3)
  - proposedDates: string[]         // ["2026-03-25", "2026-03-26"]
  - interviewers: [{name, email, slackUserId}]
  - slackGroupDmChannelId: string   // 단체 DM 채널 ID (더블체크용)
  - status: "collecting" | "collected" | "confirmed" | "completed"
  - confirmedSlot: { date: string, time: string } | null  // 확정된 날짜+시간
  - result: "pass" | "fail" | "pending" | null
  - createdAt: timestamp

availability_responses/{requestId}/responses/{interviewerEmail}
  - interviewerName: string
  - selectedSlots: { "YYYY-MM-DD": ["HH:MM", ...] }  // 날짜별 가능 시간대
  - respondedAt: timestamp
```

## 전체 워크플로우

```
1. 채용담당자: 일정 조율 요청 생성
   → 인터뷰어 각각에게 슬랙 DM으로 개인 링크 발송

2. 인터뷰어들: 각자 링크 접속 → 가능 날짜 선택 → 제출

3. 공통 가능 일정 자동 집계

4. [NEW] 슬랙 단체 DM방에 공통 일정 메시지 발송
   → "다음 날짜들이 모두 가능합니다. 최종 확인해주세요: 3/25, 3/27"
   → 인터뷰어들이 슬랙에서 확인

5. 채용담당자: 후보자와 최종 일정 조율 (앱 외부에서 진행)

6. 채용담당자: 앱에서 최종 날짜 선택 (확정)

7. Google Calendar 초대장 발송 → 모든 인터뷰어 수신
```

## 화면 설계

### index.html (채용담당자 대시보드)

**탭 1 - 일정 조율 요청**
- [+ 새 일정 조율 요청] 버튼 → 모달 팝업
  - 포지션명, 후보자명, 인터뷰 차수(1/2/3차)
  - **날짜 피커**: `<input type="date">` + [추가] 버튼 → 날짜 태그 목록으로 표시, 개별 삭제 가능
  - 인터뷰어 추가 (이름 + 이메일 + 슬랙 User ID, 행 추가/삭제 가능)
  - 슬랙 단체 DM 채널 ID 입력 (공통 일정 더블체크용)
  - [요청 생성 + 슬랙 DM 발송] 버튼
- 요청 카드 목록 (onSnapshot 실시간 업데이트)
  - 응답 현황 (n/n명 응답)
  - 상태별 액션 버튼:
    - 수집 중(collecting): [공통 가능 일정 보기]
    - 수집 완료(collected): [공통 일정 슬랙 발송] → 더블체크 메시지를 단체 DM방에 전송
    - 수집 완료 후: [최종 일정 확정] → 날짜+시간 선택 → Google Calendar 초대 발송

**탭 2 - 인터뷰 현황판**
- 칸반 보드 (열: 일정조율중 / 1차완료 / 2차완료 / 3차완료)
- 후보자 카드: 이름, 포지션, 확정 일시, 결과 뱃지
- 카드 클릭 → 결과 입력 (합격/불합격/보류 선택)

### schedule.html (인터뷰어용)

URL: `schedule.html?req=REQUEST_ID&ei=BASE64_EMAIL`

1. URL 파라미터 파싱 → Firestore에서 요청 정보 로드
2. 인터뷰어 이메일 검증 (interviewers 배열에 포함 여부)
3. proposedDates를 체크박스 목록으로 렌더링
4. 제출 → `availability_responses/{requestId}/responses/{email}` 저장
5. 이미 응답한 경우 선택 날짜 표시 + 수정 가능

## 핵심 로직

### 공통 가능 슬롯 집계
```javascript
// 모든 인터뷰어가 공통으로 가능한 날짜+시간대 반환
// 반환: [{ date: "2026-03-25", time: "14:00" }, ...]
function getCommonSlots(request, responses) {
  const allEmails = request.interviewers.map(i => i.email);
  const result = [];
  for (const date of request.proposedDates) {
    const timeSets = allEmails.map(email =>
      new Set(responses[email]?.selectedSlots?.[date] || [])
    );
    const commonTimes = TIME_SLOTS.filter(t => timeSets.every(s => s.has(t)));
    commonTimes.forEach(time => result.push({ date, time }));
  }
  return result;
}
```

### Google Calendar 초대 발송
```javascript
gapi.client.calendar.events.insert({
  calendarId: 'primary',
  resource: {
    summary: `[${round}차 인터뷰] ${candidateName} - ${positionName}`,
    start: { dateTime: confirmedDate, timeZone: 'Asia/Seoul' },
    end:   { dateTime: confirmedDatePlusOneHour, timeZone: 'Asia/Seoul' },
    attendees: interviewers.map(i => ({ email: i.email })),
    description: `후보자: ${candidateName}\n포지션: ${positionName}\n차수: ${round}차`
  },
  sendUpdates: 'all'
})
```

### 슬랙 DM 발송 (2단계)
Slack Bot Token으로 `chat.postMessage` 직접 호출 (CORS 허용됨)

**1단계 - 개인 DM**: 인터뷰어 각각에게 가용일 입력 링크 발송
```
[포지션] 인터뷰 일정 조율 요청입니다.
아래 링크에서 가능하신 날짜를 선택해주세요.
https://[도메인]/schedule.html?req=ABC123&ei=xxx
```

**2단계 - 단체 DM 더블체크**: 공통 일정 집계 후 단체 DM방에 발송
```
✅ [포지션] - [후보자] 인터뷰 공통 가능 일정입니다.
• 2026-03-25 (수)
• 2026-03-27 (금)
확인 후 이상 없으면 👍 리액션 부탁드립니다.
```

## 구현 현황 (모두 완료)

✅ `config.js` — Firebase/Google 설정 골격 (값만 채우면 됨)
✅ `schedule.html` — 인터뷰어 타임슬롯 선택 + 데모 모드 + Firestore 저장
✅ `index.html` — 채용담당자 대시보드 전체
✅ `SETUP.md` — Firebase / Google Cloud / Slack 단계별 설정 가이드

### schedule.html 구현 내용
- URL 파라미터 없으면 자동으로 데모 모드 (`showDemo()`)
- 황색 "👀 미리보기 모드" 배너 표시
- 날짜별 타임슬롯 그리드 (09:00~18:00, 1시간 단위, 전체 선택/해제)
- 선택 상태 `{ "YYYY-MM-DD": Set<"HH:MM"> }` 로 메모리 관리
- Firestore 저장: `selectedSlots: { date: [time, ...] }`
- 기존 응답 불러와 선택 복원 가능

### index.html 구현 내용
- 헤더: Google Calendar 연결(OAuth), Slack 토큰 설정
- 탭 1 - 일정 조율:
  - 요청 생성 모달: 포지션/후보자/차수 + **날짜 피커(태그 형태)** + 인터뷰어 행 추가/삭제
  - Firestore onSnapshot 실시간 카드 목록
  - 공통 슬롯 모달: 날짜별 그룹, 슬롯 선택 → 확정 + Google Calendar 초대
- 탭 2 - 현황판: 4열 칸반(일정조율중/1~3차완료), 결과 입력 모달

## 보안 고려사항 (GitHub Pages 배포 기준)

- **Firebase API 키**: GitHub에 커밋해도 무방 (Firestore Rules로 보호)
- **Google OAuth Client ID**: GitHub에 커밋해도 무방 (공개 정보)
- **Slack Bot Token**: 민감 정보 → `config.js`에 넣지 않고, 앱 설정 화면에서 직접 입력 → localStorage에 저장 (GitHub에 노출 안 됨)
- `config.js`에는 Firebase 설정 + Google Client ID만 포함 (커밋 가능)
- Firestore Rules: schedule.html 쓰기는 해당 requestId의 interviewers에 포함된 이메일만 허용

## 검증 방법

1. Firestore에 테스트 요청 문서 직접 생성 → schedule.html 링크 접속 → 날짜 선택 → 저장 확인
2. 2명 인터뷰어 응답 후 공통 일정 집계 결과 확인
3. Google OAuth 팝업 → 캘린더 이벤트 생성 → Gmail 초대 메일 수신 확인
4. 슬랙 DM 수신 확인
5. 현황판에서 결과 입력 → Firestore 업데이트 확인
