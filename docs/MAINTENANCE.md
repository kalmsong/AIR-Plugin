# 배포 관리

- `downloads/AIR-Plugin.zip`: 항상 같은 다운로드 주소의 최신 설치 후보.
- `downloads/latest.json`: 패키지 버전, 소스 리비전, 배포 상태.
- `package/`: ZIP에 들어가는 공개용 파일 미러. ZIP 내부는 plugin.json, mcp.json, assets/logo.svg, skills/air-director/SKILL.md 네 파일만 허용.
- Git 이력으로 이전 버전을 추적. 별도 릴리즈를 만들 필요 없음.
- AIR4.0이 원본이며 이 저장소의 생성 파일은 직접 수정하지 않음. AIR4.0의 공개 허용 템플릿과 빌더를 통해 동기화.
- 최초 패키지는 설치 후보이며 다른 계정 OAuth/아이콘/Skill/도구 실제 검증 전 자동 설치 성공을 보장하지 않음.
- 개인 계정 ID, .app.json, .env, 토큰, 리뷰어 정보, 사내 자료 및 서버 소스는 절대로 포함하지 않음.
- 배포 이후 실제 MCP 서버 가용성과 운영 계정 승인은 별도. 소스 동기화가 운영 서버 배포를 뜻하지 않음.

## 자동 동기화 (AIR4.0)
구현 PR: #419 (AIR4.0). 병합 및 최초 실제 동기화 성공 확인 전에는 자동 갱신이 활성화되었다고 간주하지 않습니다.

운영자 최초 1회 설정:
1. GitHub에서 fine-grained PAT를 발급합니다. 대상 저장소는 `kalmsong/AIR-Plugin` 하나만, Repository permissions → Contents: Read and write. 적절한 만료일을 설정합니다.
2. AIR4.0 Settings → Secrets and variables → Actions → New repository secret에서 이름 `AIR_PLUGIN_SYNC_TOKEN`으로 저장합니다. 토큰을 채팅, 소스, 이슈에 붙여넣지 않습니다.
3. PR #419의 패키지 검증이 성공하면 병합합니다. AIR4.0 Actions → AIR Plugin Distribution → Run workflow (main)으로 최초 동기화를 검증합니다.
4. 공개 저장소 downloads/latest.json의 sourceCommit/sha256과 최신 ZIP을 확인합니다. 자동 동기화 실패 시 기존 ZIP을 보존하며 로그를 확인합니다.

자동화는 main의 서버·공유 코드 및 공개 패키지 경로 변경, 또는 수동 실행을 대상으로 합니다. PR에서는 빌드와 검증만 수행하고 공개 저장소에는 쓰지 않습니다. ZIP 버전은 템플릿 major.minor와 워크플로 실행 번호를 사용하며, 이전 실행이 새 버전을 덮어쓰지 않도록 검사합니다. 운영 환경의 MCP 기능 추가가 새 Skill 작성으로 자동 이어지는 것은 아니므로, 기능 설명/Skill 변경은 AIR4.0의 공개용 원본에 반영해야 합니다.
