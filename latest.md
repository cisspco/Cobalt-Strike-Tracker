# Cobalt Strike Snapshot — 2026-12-25 UTC

## 수집 상태
- 페치 성공: [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence), [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단: recordedfuture.com, unit42.paloaltonetworks.com, thedfirreport.com, group-ib.com, hunt.io, securelist.com, cyberpress.org (모두 ENOTFOUND로 재확인, 기존 known-blocked 목록과 일치)
- 검증: 65 / 미검증: 65+ / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내 신규 캠페인 없음. 검색 결과는 모두 기존에 기록된 캠페인(The Gentlemen/CountLoader, StrikeShark/SharkLoader, Operation FrostBeacon, SNOWLIGHT/GoCobaltStrike, Nitrogen→BlackCat, Aur0ra 랜섬웨어)의 재보도이거나, Cobalt Strike 자체가 핵심 구성요소가 아닌 유사 프레임워크(예: "OpsAgent" — Cobalt Strike 유사 기능이라고만 묘사되고 실제 CS 사용은 확인되지 않음, 본 트래커 기준 제외)였음. Hunt.io발 "러시아 호스팅 전반 C2 ~1,250개(그중 Cobalt Strike 변종 55개)" 집계 통계(cybersecuritynews.com 재게재, 2026-12-13)도 기존 `iocs/watermarks-and-profiles.md`에 이미 동일 수치로 기록된 내용의 재확인이었음(신규 아님).

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 — 기존 기록 (verified)
- 109.206.243.59 — 기존 기록 (verified)
- 146.70.78.43 — 기존 기록 (verified)
- 45.150.108.213 — 기존 기록 (verified)
- 87.120.254.39 — 기존 기록 (verified)
- 92.204.160.240 — 기존 기록 (verified)

변경 없음. 전체 목록 및 귀속 근거는 `iocs/ips.txt`, `iocs/needs-review.txt`, `iocs/watermarks-and-profiles.md` 참조.

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음. 전체 목록은 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님)
변경 없음 (3개). 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음. 기존 워터마크 0 — 크랙판 공통값, 차단 신호 아님.

## 파일 해시 (8)
### SHA-256
변경 없음. 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
이번 실행에서 신규 항목 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 66번째 연속 조용한 날 (streak: 2026-10-13 ~ 2026-12-25; 2026-12-23은 스케줄 미실행)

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
- [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026-12-25 — fetched (no CS-titled content within 60-day window)
- [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026-12-25 — fetched (no new CS content within 60-day window; top result remains 2021 SUNBURST/TEARDROP)
- [Recorded Future: RedNovember report](https://www.recordedfuture.com/research/rednovember-targets-government-defense-and-technology-organizations) — 2026-12-25 — blocked (재확인)
- [Unit42: Espionage Campaign Targets South Asian Entities](https://unit42.paloaltonetworks.com/espionage-campaign-targets-south-asian-entities/) — 2026-12-25 — blocked (재확인)
- [The DFIR Report: Lunar Spider](https://thedfirreport.com/?p=48447) — 2026-12-25 — blocked (재확인)
- [Group-IB blog](https://www.group-ib.com/blog/) — 2026-12-25 — blocked (재확인)
- [Hunt.io blog](https://hunt.io/blog) — 2026-12-25 — blocked (재확인)
- [Securelist: StrikeShark campaign](https://securelist.com/strikeshark-campaign/120326/) — 2026-12-25 — blocked (재확인)
- [Cyberpress: OpsAgent](https://cyberpress.org/opsagent-expands-ransomware-capabilities/) — 2026-12-25 — blocked (시도, 참고로 본 캠페인은 실제 Cobalt Strike 사용이 아니므로 어차피 제외 대상)
