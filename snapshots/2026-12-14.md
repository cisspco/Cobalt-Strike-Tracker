# Cobalt Strike Snapshot — 2026-12-14 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components (2021 Mandiant 설명 글 — 신규 IOC 없음), cloud.google.com/blog/topics/threat-intelligence/ransomware-ttps-shifting-threat-landscape/ (2026-03-16 GTIG 보고서, 기존 2026-12-07 기록과 동일 — BEACON 랜섬웨어 침해 점유율 2025년 2%로 하락, 신규 IOC 없음), www.microsoft.com/en-us/security/blog/?s=cobalt+strike (신규 콘텐츠 없음 — Storm-0501 2024-09/2025-08 업데이트가 여전히 최신)
- 페치 차단: www.silentpush.com, research.checkpoint.com, hunt.io, censys.com, thedfirreport.com, unit42.paloaltonetworks.com, www.recordedfuture.com, securelist.com, gbhackers.com, www.group-ib.com (전부 기존에 확인된 차단 도메인, 신규 확인 없음)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 57일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-14)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. WebSearch 스니펫은 모두 기존에 이미 기록된 캠페인만 재확인했다:
- **The Gentlemen/CountLoader** (Silent Push + Check Point DFIR) — C2 `91.107.247.163`가 두 출처에서 교차 확인되었다는 스니펫이 재등장했으나, 두 출처(silentpush.com, research.checkpoint.com) 모두 이번 실행에서도 DNS 불능 확인. 기존 미검증 기록과 일치 — 신규 IOC 없음.
- **StrikeShark/SharkLoader** (Kaspersky GReAT/Securelist) — 스니펫 재등장, 기존 등재 범위 내.
- **Nitrogen 랜섬웨어** (워터마크 678358251, Black Basta 연관) — 스니펫 재등장, 기존 미검증 기록과 일치.
- **hunt.io "Rare Watermark" Cobalt Strike 4.10 팀서버 클러스터** — 스니펫 재등장, 기존 등재 범위 내.

### 참고: Censys 인프라 급증 재확인 (귀속 없음, IOC 아님)
Censys의 "Suspicious Surge in Cobalt Strike" 보고서(2025-12-04~06, YANCY/SonderCloud ASN)가 재차 노출됨 — 특정 캠페인/액터 귀속 없는 순수 스캐너 탐지, 개별 호스트 공개 없음. 기존 기록과 일치, 신규 값 없음.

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
- 기타: 11개 URL에 대한 직접 WebFetch 시도 — cloud.google.com(2건)과 microsoft.com만 응답, 나머지 전부 기존에 확인된 차단 도메인(DNS 불능)으로 재확인됨. 신규 차단 도메인 없음.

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
- [Google Cloud/GTIG — Ransomware TTPs in a Shifting Threat Landscape](https://cloud.google.com/blog/topics/threat-intelligence/ransomware-ttps-shifting-threat-landscape/) — fetched (2026-03-16, 기존 기록과 동일)
- [Microsoft Security Blog — search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — fetched (신규 콘텐츠 없음)
- [Silent Push — The Gentlemen ransomware](https://www.silentpush.com/blog/gentlemen-ransomware/) — blocked (기존 차단 도메인, 스니펫만)
- [Check Point Research — DFIR report: The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — blocked (기존 차단 도메인, 스니펫만)
- [Hunt.io — Rare Watermark Links Cobalt Strike 4.10 Team Servers](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — blocked (기존 차단 도메인, 스니펫만)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/blog/recap-of-a-suspicious-surge-in-cobalt-strike) — blocked (기존 차단 도메인, 스니펫만)
- [The DFIR Report — search: cobalt strike](https://thedfirreport.com/2026/?s=cobalt+strike) — blocked (기존 차단 도메인)
- [Unit 42 — Cobalt Strike Team Server](https://unit42.paloaltonetworks.com/cobalt-strike-team-server/) — blocked (기존 차단 도메인)
- [Recorded Future — 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — blocked (기존 차단 도메인, 스니펫만)
- [Securelist — StrikeShark Campaign](https://securelist.com/strikeshark-campaign/120326/) — blocked (기존 차단 도메인, 스니펫만)
- [GBHackers](https://gbhackers.com/?p=171620) — blocked (기존 차단 도메인)
- [Group-IB — Blog](https://www.group-ib.com/blog/) — blocked (기존 차단 도메인)
