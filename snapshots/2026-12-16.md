# Cobalt Strike Snapshot — 2026-12-16 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components (2021 Mandiant 설명 글 — 팀서버 메커니즘 재확인, 신규 IOC 없음), www.microsoft.com/en-us/security/blog/?s=cobalt+strike (검색 페이지, 2026-11/12 신규 게시물 없음)
- 페치 차단: research.checkpoint.com, www.silentpush.com, hunt.io, thedfirreport.com, unit42.paloaltonetworks.com, www.recordedfuture.com (전부 DNS 불능 — 기존 차단 목록과 일치, 신규 차단 도메인 없음)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 59일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-16)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. WebSearch 스니펫은 기존에 이미 기록된 캠페인만 재확인했다:
- **The Gentlemen/CountLoader** (Silent Push + Check Point DFIR) — C2 `91.107.247[.]163`, 워터마크 1473793097/1357776117 재등장. 두 1차 출처 모두 이번 실행에서도 DNS 불능으로 페치 실패 — 승격 불가, 기존 미검증 기록 유지.
- **StrikeShark/SharkLoader** (Kaspersky GReAT/Securelist/Gurucul) — 스니펫 재등장, 기존 등재 범위 내, 귀속 근거 불충분 그대로.
- **Operation FrostBeacon** (Seqrite) — 러시아 기업 대상 캠페인 스니펫 재등장, 신규 내용 없음.
- **Nitrogen → BlackCat/LockBit 전구체 패턴** (The DFIR Report 스니펫) — 기존에 알려진 일반 TTP 패턴 재확인, 개별 신규 호스트 없음.
- **Censys 2025-12 YANCY/SonderCloud 인프라 급증** — 특정 캠페인/액터 귀속 없는 순수 스캐너 관측, IOC 아님.
- **SNOWLIGHT/GoCobaltStrike** (China-nexus, 크랙판 재구현체) — 스니펫 재등장, 기존 `needs-review` 등재 상태 유지.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242[.]65 / 109.206.243[.]59 / 146.70.78[.]43 / 45.150.108[.]213 / 87.120.254[.]39 / 92.204.160[.]240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
- 워터마크 1 — 🆕 추가 근거(⚠️ 미검증, hunt.io 스니펫, 페치 차단): 2020년 Amnesty International이 FinSpy(FinFisher) macOS/Linux 변종에서도 동일 워터마크를 보고했다는 내용. 이미 Maze/Trickbot과 공유된다고 알려진 LOW SIGNAL 결론을 재확인할 뿐, 신규 차단 대상 없음.
- 그 외 전체 내용은 `iocs/watermarks-and-profiles.md` 참조, 변경 없음

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: 워터마크 1에 대한 FinSpy 관련 미검증 근거 1건 추가(`iocs/watermarks-and-profiles.md`) — 차단 대상/캠페인 변화 없음. 총 8건 URL 직접 페치 시도 — cloud.google.com, microsoft.com(검색 페이지) 2건만 응답(둘 다 신규 콘텐츠 없음), 나머지 6건은 DNS 불능으로 실패, 전부 기존 차단 목록과 일치.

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
- [Google Cloud/Mandiant — Defining Cobalt Strike Components](https://cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components) — fetched (2021-12-10, 신규 IOC 없음)
- [Microsoft Security Blog — search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — fetched (신규 콘텐츠 없음)
- [Check Point Research — DFIR report: The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — blocked (DNS 불능, 스니펫만)
- [Silent Push — The Gentlemen ransomware](https://www.silentpush.com/blog/gentlemen-ransomware/) — blocked (DNS 불능, 스니펫만)
- [Hunt.io — Rare Watermark Links Cobalt Strike Team Servers](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — blocked (DNS 불능, 스니펫만 — FinSpy/워터마크 1 언급)
- [The DFIR Report — 2026 posts](https://thedfirreport.com/2026/) — blocked (DNS 불능)
- [Unit 42 — Cobalt Strike Team Server](https://unit42.paloaltonetworks.com/cobalt-strike-team-server/) — blocked (DNS 불능)
- [Recorded Future — 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — blocked (DNS 불능, 스니펫만)
