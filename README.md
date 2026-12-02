# DOLPHIN AI

모바일 우선 Dolphin 채팅 UI. 정적 HTML/CSS/JS로 구성되어 별도 빌드 과정이 없습니다.

## GitHub Pages 배포

1. 저장소 **Settings → Pages**로 이동합니다.
2. **Build and deployment → Deploy from a branch**를 선택합니다.
3. Branch를 `main`, folder를 `/(root)`로 설정하고 Save를 누릅니다.
4. 배포가 완료되면 `https://ybynby0-code.github.io/Dolphin-Ai/`에서 접속합니다.

## 모델 연결

우측 상단/좌측 메뉴의 **모델 및 연결 설정**에서 OpenAI 호환 Chat Completions API의 엔드포인트, 모델 ID, API 토큰을 입력합니다.

기본 모델 ID는 `dphn/Dolphin3.0-R1-Mistral-24B`입니다. 단, 이 값이 입력되어 있다고 해서 Hugging Face가 해당 모델을 호스팅한다는 뜻은 아닙니다. 해당 모델에 실제 추론 Provider 또는 별도 호스팅 서버가 연결되어 있어야 요청이 성공합니다. 공급자가 제공하는 정확한 모델 ID와 엔드포인트를 사용하세요.

## 보안 및 데이터

- API 토큰은 이 탭의 `sessionStorage`에만 저장되고 GitHub에 커밋되지 않습니다. 탭/세션이 종료되면 삭제됩니다.
- 브라우저에서 직접 API를 호출하므로 API 제공자가 CORS를 허용해야 합니다.
- 공개 서비스로 운영할 때는 브라우저에 사용자 비밀키를 저장하지 말고, Cloudflare Worker 등 서버 측 프록시에서 비밀키를 관리하고 인증·사용량 제한을 추가하세요.
- 대화 기록은 현재 브라우저의 `localStorage`에 저장됩니다. 다른 기기와 동기화되지 않습니다.

## 현재 범위

포함: 반응형 채팅 UI, 스트리밍 응답(SSE), 대화 기록, 새 대화, 시스템 프롬프트, Temperature, 최대 출력 토큰, 코드/텍스트 표시.

미포함: 자체 모델 호스팅, 사용자 계정, 클라우드 동기화, 서버 프록시. 모델 제공자가 실제 API를 제공해야 답변이 생성됩니다.
