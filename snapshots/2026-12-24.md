# Cobalt Strike Snapshot — 2026-12-24 UTC

## 수집 상태
- 페치 성공: [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence), [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단: recordedfuture.com, group-ib.com, unit42.paloaltonetworks.com (모두 재확인, 기존 known-blocked 목록과 일치)
- 검증: 65 / 미검증: 65+ (경로별 세부는 아래 표 참조) / 검토 필요: 53

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내 신규 캠페인 없음. 검색 결과는 모두 기존에 기록된 캠페인(The Gentlemen/CountLoader, StrikeShark/SharkLoader, Operation FrostBeacon, SNOWLIGHT/GoCobaltStrike, Nitrogen→BlackCat, Aur0ra 랜섬웨어)의 재보도 또는 집계 통계(ThreatFox ~129,000건, SOCRadar ~11,600건)였음.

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
- 65번째 연속 조용한 날 (streak: 2026-10-13 ~ 2026-12-22, 2026-12-24로 계속; 2026-12-23은 스케줄 미실행)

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
- [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026-12-24 — fetched (no CS-titled content)
- [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026-12-24 — fetched (no new CS content within 60-day window)
- [Recorded Future 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — 2026-12-24 — blocked (재확인)
- [Group-IB blog](https://www.group-ib.com/blog/) — 2026-12-24 — blocked (재확인)
- [Unit42: Espionage Campaign Targets South Asian Entities](https://unit42.paloaltonetworks.com/espionage-campaign-targets-south-asian-entities/) — 2026-12-24 — blocked (재확인)
