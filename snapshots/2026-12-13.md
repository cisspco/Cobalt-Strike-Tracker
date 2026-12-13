# Cobalt Strike Snapshot — 2026-12-13 UTC

## 수집 상태
- 페치 성공: microsoft.com/en-us/security/blog/?s=cobalt+strike (신규 콘텐츠 없음 — Storm-0501 2024-09/2025-08 업데이트가 여전히 최신), cloud.google.com/blog/topics/threat-intelligence (목록 페이지 — CS 관련 신규 게시물 없음; GTIG AI Threat Tracker/PLUME CASTLE/ARMORY CASTLE×2/COLD RELIC/LLMjacking/XCPE 봇넷/ARTEX/공급망 변조/Citrix NetScaler 등 신규 게시물 중 CS 언급 없음), cloud.google.com/.../artex-and-friends-enter-agentic-offensive-frameworks (CS 1회 언급 — 역사적 배경 설명뿐, 캠페인/액터 귀속 없음, IOC 없음, 2026-10-30 발행), cloud.google.com/.../investigating-ephemeral-supply-chain-tampering (CS 언급 없음 — AdaptixC2/ADAPTAGENT, UNC7017, SHINYROAD 다룸, 2026-10-15 발행/2026-11-30 갱신)
- 페치 차단: malpedia.caad.fkie.fraunhofer.de (신규 확인 — DNS 불능), blogs.jpcert.or.jp (신규 확인 — DNS 불능)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 56일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-13)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. WebSearch 스니펫은 모두 기존에 이미 기록된 캠페인만 재확인했다:
- **The Gentlemen/CountLoader** (Silent Push) — 신규 검색 결과 제목("What Recent Reporting Gets Right About The Gentlemen RaaS...")이 노출되었으나 silentpush.com은 기존에 반복적으로 DNS 불능 확인된 도메인. 스니펫은 Check Point가 2026-04-20 DFIR 보고서에서 동일 C2 IP를 Cobalt Strike 서버로 식별했다는 내용으로, 기존 `91.107.247.163` (미검증) 기록과 일치 — 신규 IOC 없음.
- **SNOWLIGHT/China-nexus "GoCobaltStrike"** (SOCRadar) — 기존 기록(크랙판 중국어 재구현체, 진짜 라이선스 Cobalt Strike 아님)과 일치, 활동 기간 2026-04~06·UTC+8 타임존 로그 등 세부사항만 재확인, 신규 IOC 없음.
- **StrikeShark/SharkLoader**, **Talos 도메인 프런팅(워터마크 305419896)**, **hunt.io 워터마크 1** — 모두 검색 스니펫에 재등장했으나 기존 등재 내용 범위 내.

### 참고: JARM 기본값 불일치 재확인 (귀속 없음, IOC 아님)
Netlas/RST Cloud(2026-03)가 재차 검색에 노출됨 — JARM은 TLS 스택 핑거프린트로 인증서 교체와 무관하게 유지되지만 비악성 인프라와도 우연히 일치할 수 있다고 경고. 기존 `iocs/jarm.txt`의 세 후보값과 일치, 신규 값 없음. Hunt.io는 2026년 1월 기준 1,921개의 Cobalt Strike 호스팅 고유 IP를 관측했다고 재확인(스캐너 집계, 귀속 없음, IOC 아님).

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 / 109.206.243.59 / 146.70.78.43 / 45.150.108.213 / 87.120.254.39 / 92.204.160.240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 (신규 IOC 없음) — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조.

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: malpedia.caad.fkie.fraunhofer.de, blogs.jpcert.or.jp 2개 도메인에 대한 최초 페치 시도 — 모두 DNS 불능으로 차단 확인. Google Cloud/Mandiant 블로그의 신규 게시물 2건(ARTEX/공급망 변조)을 직접 열람했으나 Cobalt Strike 관련 신규 내용 없음 확인.

## 차단 운영 포맷 (복붙용)

### Domain/IP blocklist (un-defanged, one per line — attributed attacker C2 only)
```
108.61.242.65
109.206.243.59
146.70.78.43
45.150.108.213
87.120.254.39
92.204.160.240
```

## 출처
- [Microsoft Security Blog — search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — fetched (신규 콘텐츠 없음)
- [Google Cloud Blog — Threat Intelligence topic](https://cloud.google.com/blog/topics/threat-intelligence) — fetched (목록만, CS 관련 신규 게시물 없음)
- [Google Cloud — ARTEX and Friends: Enter Agentic Offensive Frameworks](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) — fetched (2026-10-30, CS는 역사적 배경으로만 1회 언급, IOC 없음)
- [Google Cloud/Mandiant — Investigating Ephemeral Supply Chain Tampering](https://cloud.google.com/blog/topics/threat-intelligence/investigating-ephemeral-supply-chain-tampering) — fetched (2026-10-15/2026-11-30 갱신, CS 언급 없음)
- [Malpedia — Cobalt Strike entry](https://malpedia.caad.fkie.fraunhofer.de/library/408f2c2d-591a-4da3-995c-2928a75c112e/) — blocked (신규 확인, DNS 불능)
- [JPCERT/CC — CrossC2 Expanding Cobalt Strike Beacon to Cross-Platform Attacks](https://blogs.jpcert.or.jp/en/2025/08/crossc2.html) — blocked (신규 확인, DNS 불능)
- [Silent Push — The Gentlemen RaaS follow-up](https://www.silentpush.com/blog/the-gentlemen-raas/) — blocked (기존 차단 도메인, 스니펫만)
- [SOCRadar — Tracing SNOWLIGHT](https://socradar.io/blog/snowlight-government-chinese-campaign/) — blocked (기존 차단 도메인, 스니펫만)
