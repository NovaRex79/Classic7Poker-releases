# 클래식 7포커 (Classic 7 Poker) — 배포 저장소

- **최신 버전:** v1.0.3 (versionCode 4)
- **다운로드:** [Classic7Poker-v1.0.3-release.apk](https://github.com/NovaRex79/Classic7Poker-releases/releases/download/v1.0.3/Classic7Poker-v1.0.3-release.apk)
- **파일 크기:** 486,512 bytes
- **SHA-256:** `b6da3a0c928d617a59a9e381c33e314369562f2b54784285d9be5e2046c155f3`
- **패키지:** `com.classic7poker.app` · 서명자 `CN=JungHaegil` (인증서 SHA-256 `dcdda598…cddfe1`)

앱의 **설정 → 업데이트** 탭은 이 저장소 `main` 브랜치의 [`version.json`](https://raw.githubusercontent.com/NovaRex79/Classic7Poker-releases/main/version.json) 을 읽어 새 버전을 안내합니다.

## 변경 내역

### v1.0.3 (versionCode 4)
- ⚡ 게임 상단바에 고속 진행 ON/OFF 버튼 추가 (설정의 고속 토글과 연동).
- 🏛️ 로비 3단 라운지 개편 — 내 정보·방 만들기 / 만들어진 방 목록 / 접속자 명단, 타짜 계단 1줄 통합.
- 🃏 AI 방 3개 + 대기 AI 4명의 실시간 시뮬레이션, 등급·성향 숨김(간파 시 공개), 진행 중·만석 방 자유 입장.
- ⏱️ 방 생성 시 AI가 랜덤 시차로 입장하며 [지금 바로 시작] 버튼 제공, 사람이 있는 방은 골드 테두리·👤 유저 배지로 구분.

### v1.0.2 (versionCode 3)
- `INTERNET` 권한 추가 — 앱 안에서 업데이트 확인이 실제로 `version.json`을 읽어 새 버전을 안내합니다.
- 인터넷이 없거나 확인에 실패하면 기존처럼 `미연결`로 표시되며, 게임은 오프라인으로 그대로 동작합니다.
- 화면과 게임 기능은 v1.0.1과 동일합니다.

### v1.0.1 (versionCode 2)
- 설정·업데이트 탭, 로비·방 참여, AI 5종 목소리, 하프·콜/올인 칩 드롭 효과음 등 피드백 1~15번 반영.

## 새 버전 배포 순서

1. GitHub Releases에 `vX.Y.Z` 태그로 `Classic7Poker-vX.Y.Z-release.apk` 업로드
2. `version.json`의 `version` · `versionCode` · `apkUrl` · `sizeBytes` · `sha256` · `notes` 갱신 후 `main`에 커밋
3. 이 README의 최신 버전·다운로드 링크·크기·SHA-256 갱신
