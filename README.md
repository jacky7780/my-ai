# MY AI — 초기 프로토타입

## 현재 구현된 기능
- 모바일 우선 화면과 탭
- 할 일 추가/완료/삭제
- 사용자가 직접 기록하는 기억
- 대화 기록 저장 UI
- 브라우저 로컬 데이터 백업(JSON)
- PWA 기본 파일(manifest, service worker)

## 아직 구현되지 않은 기능
- 실제 OpenAI API 대화
- 서버 기반 장기 기억 및 기기 간 동기화
- 예약 알림/푸시 알림
- 계정/로그인

현재 채팅 응답은 데모 안내문이며 AI 답변이 아닙니다. API 키를 HTML/앱 안에 넣지 마세요.

## 스마트폰만으로 무료 테스트하는 다음 단계
1. GitHub 계정 만들기 또는 로그인
2. 새 공개 저장소 `my-ai` 만들기
3. 이 ZIP을 풀어 안의 파일 3개(index.html, manifest.webmanifest, sw.js)를 저장소 최상위에 업로드
4. 저장소 Settings → Pages → Deploy from a branch → `main` / `root` 선택 후 저장
5. Pages 주소가 만들어지면 갤럭시 Chrome에서 열기
6. Chrome 메뉴에서 '홈 화면에 추가' 또는 '앱 설치' 선택

공개 GitHub Pages에 올리면 페이지 소스는 누구나 볼 수 있습니다. 민감한 개인정보를 넣지 마세요.
장기 기억을 여러 기기에서 동기화하려면 다음 단계에서 Supabase와 서버 측 AI API 연결이 필요합니다.
