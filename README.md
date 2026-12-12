# AI Office Web Dashboard

AI 비서실 웹 대시보드 (GitHub Pages 배포용)

## 주요 기능
- Google 로그인 게이트 (sessionStorage 저장, 로그아웃 지원)
- 2개 탭:
  - **비서실 지시**: 사용자 지시 및 최종 답변 요약 대화창, 1회 질문 및 4·6·8턴 자동 회의 선택 UI
  - **에이전트 채팅방**: 뮤즈와 피클 간의 실시간 릴레이 대화 및 턴 진행 피드
- 3인 말풍선 구분 (나: 노랑, 뮤즈: 민트, 피클: 연보라)
- 중간 회의 턴 자동 접기 표시

## 설정 방법
`config.js` 파일에서 `RELAY_BASE_URL`과 `GOOGLE_CLIENT_ID`를 설정합니다.
