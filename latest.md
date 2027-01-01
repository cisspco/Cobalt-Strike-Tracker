# Cobalt Strike Snapshot — 2027-01-01 UTC

## 수집 상태
- 페치 성공: [Google Cloud Threat Intelligence 블로그 색인](https://cloud.google.com/blog/topics/threat-intelligence), [Microsoft Security Blog 검색("cobalt strike")](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단: security[.]com, sophos[.]com, recordedfuture[.]com, redcanary[.]com (기존 확인), blogs.jpcert.or[.]jp, cyberpress[.]org (신규 확인, 전부 DNS 불능)
- 검증: 8 / 미검증: 6 / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)
해당 기간(2026-11-02 ~ 2027-01-01) 내 Cobalt Strike가 확인된 구성요소(로더/비콘/C2)로 명시된 **신규** 캠페인·침해 사례 없음. 이번 실행 검색 스니펫에서 재등장한 항목(The Gentlemen/CountLoader + C2 91.107.247[.]163, StrikeShark/SharkLoader, Operation FrostBeacon, SNOWLIGHT/GoCobaltStrike, Nitrogen→BlackCat/LockBit 전구체 패턴, Aur0ra, Hunt.io 러시아 호스팅 집계 1,250+대, Devmine/AdaptixC2 "thread_indirect.exe" 비콘)는 모두 기존 기록과 중복. "OpsAgent"/AuditTeam 프레임워크는 "Cobalt Strike 유사" 기능만 제공할 뿐 실제 Cobalt Strike 구성요소가 확인되지 않아 이번에도 제외.

## 공격자 C2 팀서버 (차단 대상) (0)
신규 없음. 기존 `iocs/ips.txt` 6건 유지(도메인 0건) — 모두 UNC2628/DarkSide(2021, Mandiant 검증) 귀속, 약 5년 경과로 재할당 가능성 높아 운영상 가치는 낮으나 귀속 기준 충족으로 유지.

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변동 없음. 전체 목록은 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님) (3)
변동 없음. `iocs/jarm.txt` 참조.

## 워터마크 · 맬리어블 프로파일
변동 없음. `iocs/watermarks-and-profiles.md`에 재확인 로그만 추가 (신규 차단 도메인 2건: blogs.jpcert.or.jp, cyberpress.org).

## 파일 해시 (8)
변동 없음. `iocs/sha256.txt` 참조.

## 호스트 IOC · 행위
변동 없음(기존 UNC4393/BASTA DNS 네이밍 패턴, UNC2628 SMB 파이프/서비스명 패턴 등 유지).

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 73번째 연속 "조용한 날"(block-safe 공격자 C2/캠페인급 신규 발견 없음) — 스트릭: 2026-10-13 ~ 2026-12-31, 2027-01-01까지 이어짐. 순수 재확인 실행(reconfirmation run)으로 신규 추가 없음(신규 확인된 차단 도메인 2건 제외).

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
- [Google Cloud Threat Intelligence 블로그 색인](https://cloud.google.com/blog/topics/threat-intelligence) — 2026 — fetched (CS 관련 신규 게시물 없음)
- [Microsoft Security Blog 검색("cobalt strike")](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026 — fetched (최신 결과 2025-08 Storm-0501, CS 신규 콘텐츠 없음)
- security[.]com (Node.js ransomware / Devmine) — blocked (DNS 불능, 기존 차단 재확인)
- sophos[.]com (Aur0ra ransomware AI 테스트) — blocked (DNS 불능, 기존 차단 재확인)
- recordedfuture[.]com (economics-botnets) — blocked (DNS 불능, 기존 차단 재확인)
- redcanary[.]com (threat-detection-report) — blocked (DNS 불능, 기존 차단 재확인)
- blogs.jpcert.or[.]jp (CrossC2) — blocked (DNS 불능, 신규 확인)
- cyberpress[.]org (OpsAgent) — blocked (DNS 불능, 신규 확인)
