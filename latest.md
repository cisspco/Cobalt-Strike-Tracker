# Cobalt Strike Snapshot — 2026-12-17 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components (2021 Mandiant 설명 글, 신규 IOC 없음), cloud.google.com/security/resources/m-trends-executive-edition (M-Trends 2026, 2025년 Mandiant 조사 통계), cloud.google.com/blog/products/identity-security/making-cobalt-strike-harder-for-threat-actors-to-abuse (2022 크랙판 탐지 YARA 공개 글, 신규 IOC 없음), www.microsoft.com/en-us/security/security-insider/manatee-tempest (Manatee Tempest/DEV-0243/EvilCorp 프로필, 2024-01 기준, 신규 IOC 없음)
- 페치 차단: thedfirreport.com (2건 시도), hunt.io, www.silentpush.com, research.checkpoint.com, www.seqrite.com, unit42.paloaltonetworks.com, www.recordedfuture.com, www.cloudsek.com, securelist.com, censys.com (전부 DNS 불능 — 기존 차단/미응답 목록과 일치, 신규 차단 도메인 없음)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 60일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-17)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. 주요 1차 출처(The DFIR Report, Hunt.io, Silent Push, Check Point Research, Seqrite, Unit 42, Recorded Future, CloudSEK, Securelist, Censys)가 모두 이 샌드박스에서 DNS 조회 불능으로 페치 실패하여, 아래는 전부 WebSearch 스니펫 기반 ⚠️ (미검증) 상태로만 재확인되었다:

- **The Gentlemen RaaS / CountLoader** ⚠️ (미검증) — Silent Push 및 Check Point DFIR 보고서가 CountLoader로 전달된 Cobalt Strike C2 구성(고유 워터마크)을 LockBit/BlackBasta/Qilin 계열 랜섬웨어 제휴자와 연관짓는다고 스니펫에 보고됨. 관측 시점: 2026-02(Silent Push), 2026-04(Check Point). 두 출처 모두 이번 실행에서도 페치 실패 — 신규 호스트 값 확인 불가, 기존 미검증 기록 유지.
- **Hunt.io — Cobalt Strike 4.10 팀서버 희귀 워터마크 클러스터** ⚠️ (미검증) — "지속 중인 의심 활동"과 연결된 희귀 워터마크로 4.10 팀서버를 클러스터링했다는 제목만 확인, 본문 페치 실패로 구체적 워터마크 값/호스트 미확인.
- **Operation FrostBeacon** ⚠️ (미검증) — 러시아 기업(금융권 포함) 대상, 커스텀 맬리어블 C2 프로파일을 쓰는 Cobalt Strike 비콘 캠페인. Seqrite 원 출처 및 보도 재인용 모두 페치 실패, 날짜가 2025-12/2026-11로 출처 간 불일치 — 신규 호스트 확인 불가.
- **StrikeShark / SharkLoader** ⚠️ (미검증) — SharkLoader를 통해 Cobalt Strike를 전달하는 캠페인(Kaspersky GReAT, 2026-06). Securelist 페치 실패, 기존 등재 범위 내.
- **CloudSEK — FIN7 인프라 → Ryuk 랜섬웨어 자문 (2026-12-11)** ⚠️ (미검증) — FIN7 인프라를 Ryuk 랜섬웨어 배포와 연결한다는 자문으로, Ryuk은 2018~2021년 활동이 집중된 구형 패밀리라 날짜/귀속 정합성이 의심스러움. 페치 실패로 검증 불가, Cobalt Strike가 체인상 구성요소인지도 미확인 — needs-review 수준에도 못 미치는 참고용 스니펫으로만 기록.

**추세 참고 (verified, M-Trends 2026 — Mandiant):** Cobalt Strike BEACON이 2025년 Mandiant 조사에서 5년 연속 1위 자리를 내주고 4위로 하락. 1위는 GOLDVEIN.JAVA 다운로더, 2위는 REDBIKE(Akira) 랜섬웨어. 특정 캠페인/호스트 귀속은 없는 집계 통계.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242[.]65 / 109.206.243[.]59 / 146.70.78[.]43 / 45.150.108[.]213 / 87.120.254[.]39 / 92.204.160[.]240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조 (워터마크 0은 크랙판 공통값으로 차단 신호 아님으로 이미 기록됨)

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: 신규 파일 변경 없음. 총 14건 URL 직접 페치 시도 — cloud.google.com 3건, microsoft.com 1건만 응답(전부 신규 IOC 없는 배경/참고 자료), 나머지 10건(thedfirreport.com ×2, hunt.io, silentpush.com, research.checkpoint.com, seqrite.com, unit42.paloaltonetworks.com, recordedfuture.com, cloudsek.com, securelist.com, censys.com)은 전부 DNS 불능으로 실패.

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
- [Google Cloud/Mandiant — M-Trends 2026 Executive Edition](https://cloud.google.com/security/resources/m-trends-executive-edition) — fetched (2025년 조사 통계, BEACON 4위로 하락, 신규 호스트 없음)
- [Google Cloud — Making Cobalt Strike Harder for Threat Actors to Abuse](https://cloud.google.com/blog/products/identity-security/making-cobalt-strike-harder-for-threat-actors-to-abuse) — fetched (2022-11-18, 신규 IOC 없음)
- [Microsoft Security Insider — Manatee Tempest](https://www.microsoft.com/en-us/security/security-insider/manatee-tempest) — fetched (2024-01-25 기준, 신규 IOC 없음)
- [Silent Push — The Gentlemen ransomware](https://www.silentpush.com/blog/gentlemen-ransomware/) — blocked (DNS 불능, 스니펫만)
- [Check Point Research — DFIR report: The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — blocked (DNS 불능, 스니펫만)
- [Hunt.io — Rare Watermark Links Cobalt Strike Team Servers](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — blocked (DNS 불능, 스니펫만)
- [Seqrite — Operation FrostBeacon](https://www.seqrite.com/blog/9560-2/) — blocked (DNS 불능, 스니펫만)
- [The DFIR Report — Cobalt Strike and a Pair of SOCKS Lead to LockBit Ransomware](https://thedfirreport.com/?p=41604) — blocked (DNS 불능)
- [The DFIR Report — From a Single Click: Lunar Spider](https://thedfirreport.com/?p=48447) — blocked (DNS 불능)
- [Unit 42 — Cobalt Strike Malleable C2](https://unit42.paloaltonetworks.com/cobalt-strike-malleable-c2/) — blocked (DNS 불능)
- [Recorded Future — 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — blocked (DNS 불능, 스니펫만)
- [CloudSEK — Cobalt Strike Threat Group Advisory](https://www.cloudsek.com/jp/threatintelligence/cobaltstrike-threat-group-threat-intelligence-advisory) — blocked (DNS 불능, 스니펫만)
- [Securelist/GReAT — StrikeShark Campaign](https://securelist.com/strikeshark-campaign/120326/) — blocked (DNS 불능, 스니펫만)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/blog/recap-of-a-suspicious-surge-in-cobalt-strike) — blocked (DNS 불능, 스니펫만)
