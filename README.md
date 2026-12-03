# AIR Plugin
건축가를 위한 AIRTECT 통합 MCP 연결 패키지. 공개 저장소에는 설치에 필요한 파일만 배포합니다.

## 다운로드

**[AIR-Plugin.zip 최신본 다운로드](https://github.com/kalmsong/AIR-Plugin/raw/refs/heads/main/downloads/AIR-Plugin.zip)** · [현재 버전 / 소스 리비전](downloads/latest.json)

기존 AIR 계정과 사용 승인이 필요합니다. 별도 서버 설치는 필요하지 않습니다. 패키지는 실제 AIR 운영 MCP 주소와 OAuth, 기존 AIR 아이콘, 이미지 Director Skill을 포함합니다. OpenAI 공식 디렉터리에 공개 심사를 받은 플러그인은 아닙니다.

## ChatGPT에 연결하기

1. ZIP을 다운로드하고 자신의 ChatGPT에 첨부합니다.
2. Plugin Creator를 사용할 수 있다면 다음 문구를 붙여 넣습니다.

```text
첨부한 AIR-Plugin.zip의 내용을 확인하고 내 개인용 AIR Plugin을 만들어 줘.
실제 MCP 서버 https://render.airtect.kr/mcp 를 OAuth로 연결하고,
아이콘과 air-director Skill을 포함해 줘.
기존 AIR Plugin이 있으면 중복 생성하지 말고 업데이트해 줘.
MCP 연결이 먼저 필요하면 공식 등록 절차를 안내해 줘.
```

ZIP 첨부만으로 MCP가 자동 등록되는지는 다른 개인 계정에서 아직 검증되지 않았습니다. 실패하거나 연결 ID가 필요하면 아래 공식 경로를 이용하세요.

**확실한 기본 연결 경로:** ChatGPT → Plugins → + → Add custom MCP server → 이름 AIR Plugin, URL `https://render.airtect.kr/mcp`, 인증 OAuth → Create as a plugin → 자신의 AIR 계정으로 로그인. Plugin Creator가 요구하는 경우 자신의 연결 ID를 전달해 패키지의 Skill과 아이콘을 추가하세요. 타인의 연결 ID, 비밀번호, API 키를 공유하지 마세요. 메뉴와 실행 가능 범위는 계정 및 클라이언트에 따라 다릅니다.

설치 후 새 대화에서 AIR Plugin을 선택하고 “내 AIR 갤러리를 보여줘. 생성하지 마.”라고 요청하세요. 연결 및 읽기 확인 후에만 생성 요청을 진행하고 견적과 크레딧 사용을 승인하세요.

## 지원 범위
- 이미지 생성·편집·갤러리·프로젝트·견적·검수: 계정 권한과 실시간 MCP 도구에 따라 사용.
- 영상 및 Research: 노출된 도구와 승인 범위에 한함. Research 조회/진단이 전체 실행을 보장하지 않음.
- Development/V.AIR: 별도 통합 검증 전 제공을 보장하지 않음.
- Claude 등 다른 클라이언트: MCP 지원 시 서버 연결 가능 여부를 확인하세요. ChatGPT 전용 패키지를 그대로 설치할 수 있다고 보장하지 않습니다.

## 업데이트
동일한 이름의 개인용 플러그인을 업데이트하세요. 서버 기능 변경은 일반적으로 기존 연결을 사용하지만 도구 재조회가 필요할 수 있습니다. Skill/아이콘/설정 변경 시 최신 ZIP으로 업데이트하세요. [관리 안내](docs/MAINTENANCE.md)

[OpenAI MCP 연결 공식 안내](https://developers.openai.com/plugins/quickstart) · [패키지 안내](https://developers.openai.com/plugins/build/plugins)
