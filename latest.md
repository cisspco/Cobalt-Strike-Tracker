# Cobalt Strike Snapshot — 2026-12-12 UTC

## 수집 상태
- 페치 성공: microsoft.com/en-us/security/blog/?s=cobalt+strike (신규 콘텐츠 없음, Storm-0501 2024-09/2025-08 업데이트가 여전히 최신), cloud.google.com/blog/topics/threat-intelligence (목록 페이지 — Cobalt Strike 관련 신규 게시물 없음; 최근 게시물은 AI 위협/PLUME CASTLE/ARMORY CASTLE/XCPE 봇넷 등 CS와 무관)
- 페치 차단: recordedfuture.com (신규 확인 — DNS 불능), thedfirreport.com (신규 확인 — DNS 불능), group-ib.com (신규 확인 — DNS 불능), unit42.paloaltonetworks.com (기존 차단 재확인), huntress.com (신규 확인 — DNS 불능), any.run (신규 확인 — DNS 불능)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 55일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-12)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. WebSearch 스니펫은 모두 기존에 이미 기록된 캠페인만 재확인했다:
- **Operation FrostBeacon** (Seqrite, 대상: 러시아 기업) — gbhackers.com(2026-12-07)과 cybersecuritynews.com(2026-11-06)에 재게재되었으나 원문은 Seqrite의 2025-12-08 보고서와 동일 내용으로 추정되며, 두 도메인 모두 기존 차단 목록에 포함되어 본문 확인 불가. jQuery 위장 맬리어블 프로파일 사용 — 기존 기록(watermarks-and-profiles.md)과 일치, 신규 IOC 없음.
- **StrikeShark/SharkLoader**, **The Gentlemen/CountLoader**, **UNC2628/DarkSide** 등 — 검색 스니펫에 재등장했으나 모두 기존 등재 내용 범위 내.
- Hunt.io의 "Rare Watermark Links Cobalt Strike 4.10 Team Servers" 보고서가 다시 검색에 노출되었으나 fetch 미시도(hunt.io, 기존에 반복적으로 차단 확인된 소스) — 기존 688983459 워터마크 항목과 동일 클러스터로 추정, 신규 내용 없음.

### 참고: JARM 기본값 불일치 재확인 (귀속 없음, IOC 아님)
이번 검색에서도 Cobalt Strike 기본 team server JARM 값에 대해 서로 다른 세 값(`07d14d16d21d21d00042d41d...`, `07d14d16d21d21d07c42d41d...`, `2ad2ad16d2ad2ad...`)이 혼재한다는 점이 재확인됨 — 기존 `iocs/jarm.txt` 기록과 일치, 신규 값 없음. RST Cloud(Netlas, 2026-03)는 JARM이 비악성 인프라와도 우연히 일치할 수 있다고 재차 경고.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 / 109.206.243.59 / 146.70.78.43 / 45.150.108.213 / 87.120.254.39 / 92.204.160.240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 (신규 IOC 없음) — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조. 오늘은 신규 차단 도메인 확인(recordedfuture.com, thedfirreport.com, group-ib.com, huntress.com, any.run)만 추가.

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: recordedfuture.com, thedfirreport.com, group-ib.com, huntress.com, any.run 5개 도메인에 대한 최초 페치 시도 — 모두 DNS 불능으로 차단 확인 (향후 실행에서 재시도 가치 낮음). unit42.paloaltonetworks.com 차단 재확인.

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
- [Recorded Future — 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — blocked (신규 확인, DNS 불능)
- [The DFIR Report — Cobalt Strike and a Pair of SOCKS Lead to LockBit Ransomware](https://thedfirreport.com/2025/01/27/cobalt-strike-and-a-pair-of-socks-lead-to-lockbit-ransomware/) — blocked (신규 확인, DNS 불능)
- [Group-IB Blog](https://www.group-ib.com/blog/) — blocked (신규 확인, DNS 불능)
- [Unit 42 — Espionage Campaign Targets South Asian Entities](https://unit42.paloaltonetworks.com/espionage-campaign-targets-south-asian-entities/) — blocked (기존 차단 재확인)
- [Huntress Threat Library — Cobalt Strike](https://www.huntress.com/threat-library/malware/cobalt-strike) — blocked (신규 확인, DNS 불능)
- [ANY.RUN Malware Trends — Cobalt Strike](https://any.run/malware-trends/cobaltstrike) — blocked (신규 확인, DNS 불능)
- [gbhackers.com — Operation FrostBeacon re-post, 2026-12-07](https://gbhackers.com/?p=171620) — blocked (기존 차단 도메인, 스니펫만)
