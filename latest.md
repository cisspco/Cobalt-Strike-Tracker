# Cobalt Strike Snapshot — 2026-12-15 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components (2021 Mandiant 설명 글 — 워터마크/맬리어블 프로파일/팀서버 메커니즘 재확인, 신규 IOC 없음), www.microsoft.com/en-us/security/blog/?s=cobalt+strike (2021 Solorigate/SUNBURST→Cobalt Strike 글만 노출, 2026-11~12 신규 게시물 없음)
- 페치 차단: research.checkpoint.com, www.silentpush.com, thedfirreport.com, www.recordedfuture.com, unit42.paloaltonetworks.com, www.group-ib.com, www.microsoft.com/en-us/security/security-insider/threat-actors (404 — 전부 DNS 불능 또는 미존재, 기존 차단 목록과 일치)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 58일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-15)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. WebSearch 스니펫은 기존에 이미 기록된 캠페인만 재확인했다:
- **The Gentlemen/CountLoader** (Silent Push + Check Point DFIR) — C2 `91.107.247[.]163`가 두 출처(silentpush.com, research.checkpoint.com)에서 교차 귀속되었다는 스니펫이 재등장했으나, 두 출처 모두 이번 실행에서도 DNS 불능으로 페치 실패. 기존 미검증 기록과 일치 — 승격 불가, 신규 IOC 없음.
- **Operation FrostBeacon** (Seqrite/GBHackers) — 러시아 기업 대상 Cobalt Strike 비콘 캠페인(jQuery 위장 트래픽, 커스텀 맬리어블 프로파일) 스니펫 재등장. 원문 게시일은 2025-12-08이며 GBHackers 페이지는 2026-12-07로 재스탬프된 것으로 보임 — 사실상 신규 캠페인 아님, 출처(seqrite.com, gbhackers.com) 둘 다 차단되어 미검증 유지.
- **StrikeShark/SharkLoader** (Kaspersky GReAT/Securelist/Gurucul) — 스니펫 재등장, 기존 등재 범위 내, 귀속 근거 불충분 그대로.
- **Censys 2025-12 인프라 급증** — 특정 캠페인/액터 귀속 없는 순수 스캐너 관측 재확인, IOC 아님.
- **Nitrogen→BlackCat, Manatee Tempest(Cobalt Strike 로더 공급), LockBit "Cobalt Strike and a Pair of SOCKs"** (thedfirreport.com, microsoft.com 스니펫) — 기존에 알려진 일반적 TTP 패턴 재확인, 개별 신규 호스트 IOC 없음, thedfirreport.com 페치 차단으로 미검증.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242[.]65 / 109.206.243[.]59 / 146.70.78[.]43 / 45.150.108[.]213 / 87.120.254[.]39 / 92.204.160[.]240 — 기존 등재분, 변경 없음 (UNC2628/DarkSide, Storm-0501/Embargo 등 기존 귀속 유지)

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조 (ThreatFox/SocRadar/ANY.RUN 등 스캐너·피드 탐지 다수, 개별 캠페인 귀속 없음)

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 (신규 IOC 없음) — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조. 오늘 cloud.google.com 글에서 워터마크/맬리어블 프로파일 메커니즘 설명을 재확인했으나(트라이얼 빌드는 EICAR 문자열 내장, 크랙판은 고정 워터마크 가능), 신규 귀속 사례는 없음.

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: 총 9건 URL 직접 페치 시도 — cloud.google.com, microsoft.com(검색 페이지) 2건만 응답(둘 다 신규 콘텐츠 없음), 나머지 7건(research.checkpoint.com, www.silentpush.com, thedfirreport.com, www.recordedfuture.com, unit42.paloaltonetworks.com, www.group-ib.com, microsoft.com 특정 서브페이지)은 DNS 불능 또는 404로 실패. 신규 차단 도메인 확인 없음 — 기존 차단 목록과 일치.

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
- [Microsoft Security Blog — search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — fetched (신규 콘텐츠 없음, 가장 최근 관련 글 2021-01-20 Solorigate)
- [Check Point Research — DFIR report: The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — blocked (DNS 불능, 스니펫만)
- [Silent Push — The Gentlemen ransomware](https://www.silentpush.com/blog/gentlemen-ransomware/) — blocked (DNS 불능, 스니펫만)
- [The DFIR Report — Cobalt Strike and a Pair of SOCKs Lead to LockBit Ransomware](https://thedfirreport.com/2025/01/27/cobalt-strike-and-a-pair-of-socks-lead-to-lockbit-ransomware/) — blocked (DNS 불능, 스니펫만)
- [Recorded Future — 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — blocked (DNS 불능, 스니펫만)
- [Unit 42 — Cobalt Strike Malleable C2](https://unit42.paloaltonetworks.com/cobalt-strike-malleable-c2/) — blocked (DNS 불능, 스니펫만)
- [Group-IB — Blog](https://www.group-ib.com/blog/) — blocked (DNS 불능)
- [Seqrite — Operation FrostBeacon](https://www.seqrite.com/blog/9560-2/) — blocked (기존 차단 도메인 아니지만 이번 실행 페치 시도 안함, 스니펫만 — 원 게시일 2025-12-08로 추정)
