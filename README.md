# 클래식 7포커 (Classic 7 Poker) — 배포 저장소

- **최신 버전:** v1.0.2 (versionCode 3)
- **다운로드:** [Classic7Poker-v1.0.2-release.apk](https://github.com/NovaRex79/Classic7Poker-releases/releases/download/v1.0.2/Classic7Poker-v1.0.2-release.apk)
- **파일 크기:** 474,224 bytes
- **SHA-256:** `7a6ddf27af4371028f97343a57be894eb6754a516961acde28c611e2c12a259b`
- **패키지:** `com.classic7poker.app` · 서명자 `CN=JungHaegil` (인증서 SHA-256 `dcdda598…cddfe1`)

앱의 **설정 → 업데이트** 탭은 이 저장소 `main` 브랜치의 [`version.json`](https://raw.githubusercontent.com/NovaRex79/Classic7Poker-releases/main/version.json) 을 읽어 새 버전을 안내합니다.

## 변경 내역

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
