# 클래식 7포커 (Classic 7 Poker) — 배포 저장소

- **최신 버전:** v1.0.4 (versionCode 5)
- **다운로드:** [Classic7Poker-v1.0.4-release.apk](https://github.com/NovaRex79/Classic7Poker-releases/releases/download/v1.0.4/Classic7Poker-v1.0.4-release.apk)
- **파일 크기:** 511,144 bytes
- **SHA-256:** `18e984e78a3df475cf5f4a785ba615fd8d76aacc746e3e24fc88a243f26b00e9`
- **패키지:** `com.classic7poker.app` · 서명자 `CN=JungHaegil` (인증서 SHA-256 `dcdda598…cddfe1`)

앱의 **설정 → 업데이트** 탭은 이 저장소 `main` 브랜치의 [`version.json`](https://raw.githubusercontent.com/NovaRex79/Classic7Poker-releases/main/version.json) 을 읽어 새 버전을 안내합니다.

## 변경 내역

### v1.0.4 (versionCode 5)
- 🚀 앱 안에서 바로 업데이트 — 새 버전이 있으면 ⚙️ 버튼 N 배지, [🚀 지금 업데이트]로 APK 다운로드(진행률·용량) 후 설치 창 자동 열림. 업데이트 탭은 버전·상태·버튼만 남겨 정리.
- 🎨 배경을 미드나잇 네이비 계열로 교체 (펠트·패널·모달), 골드 프레임·카드·강조색 유지.
- ⚙️ 모달 상단 머리줄을 불투명 배경 + 경계선으로 — 스크롤 내용이 비쳐 보이던 문제 수정.
- 🔍 두 손가락 핀치 확대·축소 차단 (viewport + touch-action + WebView 배율 안전장치).
- 🍽️ 무료 휴식: 최대 체력 30% · 2분(120초), 앱을 껐다 켜도 이어서 회복. 유료 음식 회복량·속도 대폭 상향(황제 전골 즉시 회복·최대HP +50%).
- 🚪 게임 중 [← 로비]는 '판 끝나면 로비로' 예약(다시 누르면 취소). 결과 화면 [다음 판] 버튼 삭제 → 약 2초 뒤 자동으로 다음 판 시작(칩 부족 시 무료 충전 버튼 유지).
- 🔧 전체 점검(29번): 모달 클릭 리스너 누적·식당 매초 재렌더·팟 칩 스택·방 재입장 흐름·AI 인사 말풍선 등 버그 수정, 문구·죽은 코드 정리.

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
