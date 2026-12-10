# Cobalt Strike Snapshot — 2026-12-10 UTC

## 수집 상태
- 페치 성공: microsoft.com/en-us/security/blog/threat-intelligence/ (404 — 페이지 없음, 콘텐츠 없음), cloud.google.com/blog/topics/threat-intelligence (목록 페이지 — Cobalt Strike 관련 신규 게시물 없음, 날짜 미표시)
- 페치 차단: censys.com (신규 확인 — DNS 불능), gbhackers.com (신규 확인 — DNS 불능), www.recordedfuture.com (신규 확인 — DNS 불능), www.group-ib.com (신규 확인 — DNS 불능). 이 네 도메인은 오늘 처음 시도했으며 모두 차단 확인됨.
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 53일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-10)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. 기존 추적 캠페인에 대한 업데이트만 포착됨:

### Censys "Suspicious Surge in Cobalt Strike" — 스캐너/인프라 탐지만 (귀속 없음) ⚠️ (미검증)
- censys.com 보고(censys.com/blog/recap-of-a-suspicious-surge-in-cobalt-strike, 오늘 페치 시도 — DNS 불능, 검색 스니펫만)에 따르면 2025년 말~2026-12월 중순 사이 두 호스팅망(YANCY, AS138415 / SonderCloud, AS133199)에서 Cobalt Strike 팀서버로 보이는 신규 리스너가 급증. YANCY 활동은 12월 4일 시작, 12월 6일에 119개 신규 서버가 한꺼번에 등장. 수백 개의 IP 별칭이 실제로는 3~4대의 물리 서버로 추정됨.
- **분류 근거**: 특정 범죄/국가 연계 캠페인·그룹 귀속이 전혀 없음 — 순수 스캐너/인프라 탐지. 본 트래커 규칙상 `needs-review` 대상이나, 구체적 IP/도메인이 스니펫에 제공되지 않아 `iocs/needs-review.txt`에 등재할 개별 호스트가 없음 (ASN 수준 정보만 존재). 참고용 서술로만 기록.
- 출처: Censys (차단, 미페치)

### The Gentlemen RaaS (CountLoader → Cobalt Strike) — 타겟 확장 업데이트 ⚠️ (미검증)
- GBHackers(gbhackers.com/?p=171620, 2026-12-07 게시, 오늘 페치 시도 — DNS 불능)가 Seqrite의 "Operation FrostBeacon"을 재보도하며 타겟을 금융·법률 기업으로 추가 언급 (기존에는 러시아 B2B 전반으로 기록됨). 신규 C2/해시/워터마크 없음 — 기존 2026-11 Seqrite 보고의 재탕/확장 서술로 판단됨.
- 출처: GBHackers (차단, 미페치)

기타 기존 추적 캠페인(참고용, 모두 이전 실행에서 기록됨, 오늘 변경 없음): The Gentlemen RaaS 핵심 IOC(91.107.247.163, 워터마크 1473793097/1357776117), Operation FrostBeacon 원 보고(Seqrite, 러시아 B2B).

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 / 109.206.243.59 / 146.70.78.43 / 45.150.108.213 / 87.120.254.39 / 92.204.160.240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조. (Censys 서프지는 ASN 수준 정보만 있어 개별 호스트 등재 불가 — 위 캠페인 섹션 참고)

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 (신규 IOC 없음) — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조. 오늘은 Censys 인프라 급증 보고와 GBHackers의 FrostBeacon 타겟 확장 서술만 추가.

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: censys.com, gbhackers.com, www.recordedfuture.com, www.group-ib.com 4개 도메인에 대한 최초 페치 시도 — 모두 DNS 불능으로 차단 확인 (향후 실행에서 재시도 가치 낮음)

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
- [Microsoft Security Blog — Threat Intelligence index](https://www.microsoft.com/en-us/security/blog/threat-intelligence/) — fetched (404, 콘텐츠 없음)
- [Google Cloud Blog — Threat Intelligence topic](https://cloud.google.com/blog/topics/threat-intelligence) — fetched (목록만, CS 관련 신규 게시물 없음)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/blog/recap-of-a-suspicious-surge-in-cobalt-strike) — blocked (신규 확인, DNS 불능)
- [GBHackers — Operation FrostBeacon (2026-12-07)](https://gbhackers.com/?p=171620) — blocked (신규 확인, DNS 불능)
- [Recorded Future — A Multi-Method Approach to Identifying Rogue Cobalt Strike Servers](https://www.recordedfuture.com/research/cobalt-strike-servers) — blocked (신규 확인, DNS 불능)
- [Group-IB Blog](https://www.group-ib.com/blog/) — blocked (신규 확인, DNS 불능)
