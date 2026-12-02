# DOLPHIN AI

모바일 우선 Dolphin 채팅 UI. 정적 HTML/CSS/JS로 구성되어 별도 빌드 과정이 없습니다.

## GitHub Pages 배포

1. 저장소 **Settings → Pages**로 이동합니다.
2. **Build and deployment → Deploy from a branch**를 선택합니다.
3. Branch를 `main`, folder를 `/(root)`로 설정하고 Save를 누릅니다.
4. 배포가 완료되면 `https://ybynby0-code.github.io/Dolphin-Ai/`에서 접속합니다.

## 기본 모델 연결

기본 연결값은 공개된 Dphn2Api Dolphin 프록시를 사용합니다.

- API 엔드포인트: `https://dphn2api.deno.dev/v1/chat/completions`
- 모델 ID: `Dolphin 24B`
- 데모 API 키: `sk-dphn-key` (프로젝트 문서에 공개된 공용 키)

이 프록시는 `chat.dphn.ai`를 상위 서버로 사용하며 OpenAI 호환 스트리밍 응답을 제공한다고 프로젝트 문서에 설명되어 있습니다. 단, 이 서비스가 사용자가 처음 요청한 `dphn/Dolphin3.0-R1-Mistral-24B` 모델을 제공한다는 증거는 없습니다. 현재 UI의 기본 모델은 프록시 문서의 모델 ID에 맞춘 `Dolphin 24B`이며, R1 24B와 동일하다고 간주하면 안 됩니다.

프록시는 제3자 운영 서비스입니다. 가용성, CORS, 사용량 제한, 모델 버전은 운영자 정책에 따라 바뀔 수 있습니다. 현재 이 환경에서는 외부 네트워크 연결 검증이 불가능해 실제 응답 성공 여부는 확인하지 못했습니다.

## 모델 연결 설정 변경

**모델 및 연결 설정**에서 엔드포인트, 모델 ID, API 토큰을 변경할 수 있습니다. 다른 Dolphin 호스팅 서버를 사용할 경우 해당 서버가 제공하는 정확한 모델 ID와 OpenAI 호환 엔드포인트를 입력하세요.

## 보안 및 데이터

- 기본 데모 키는 공개 키이므로 비밀키로 취급하지 마세요.
- 사용자 지정 API 토큰은 이 탭의 `sessionStorage`에만 저장되고 GitHub에 커밋되지 않습니다.
- 대화 내용은 브라우저의 `localStorage`에 저장됩니다. 다른 기기와 동기화되지 않습니다.
- 기본 프록시 사용 시 메시지는 제3자 프록시와 상위 Dolphin 서비스로 전송됩니다. 비밀번호, 개인정보, 비공개 소스코드를 입력하지 마세요.
- 공개 서비스로 운영할 때는 개인 비밀키를 브라우저에 넣지 말고, 서버 측 프록시에서 인증 및 사용량 제한을 적용하세요.

## 현재 범위

포함: 반응형 채팅 UI, SSE 스트리밍, 대화 기록, 새 대화, 시스템 프롬프트, Temperature/최대 토큰 설정 UI.

미포함: 자체 모델 호스팅, 사용자 계정, 클라우드 동기화. 프록시에서 지원하지 않는 생성 파라미터는 무시될 수 있습니다.
