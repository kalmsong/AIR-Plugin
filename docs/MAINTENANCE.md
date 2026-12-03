# 배포 관리

- `downloads/AIR-Plugin.zip`: 항상 같은 다운로드 주소의 최신 설치 후보.
- `downloads/latest.json`: 패키지 버전, 소스 리비전, 배포 상태.
- `package/`: ZIP에 들어가는 공개용 파일 미러. ZIP 내부는 plugin.json, mcp.json, assets/logo.svg, skills/air-director/SKILL.md 네 파일만 허용.
- Git 이력으로 이전 버전을 추적. 별도 릴리즈를 만들 필요 없음.
- AIR4.0이 원본이며 이 저장소의 생성 파일은 직접 수정하지 않음. AIR4.0의 공개 허용 템플릿과 빌더를 통해 동기화.
- 최초 패키지는 설치 후보이며 다른 계정 OAuth/아이콘/Skill/도구 실제 검증 전 자동 설치 성공을 보장하지 않음.
- 개인 계정 ID, .app.json, .env, 토큰, 리뷰어 정보, 사내 자료 및 서버 소스는 절대로 포함하지 않음.
- 배포 이후 실제 MCP 서버 가용성과 운영 계정 승인은 별도. 소스 동기화가 운영 서버 배포를 뜻하지 않음.
