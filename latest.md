# Cobalt Strike Snapshot — 2026-12-18 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence (최신 글 목록, Cobalt Strike 관련 제목 없음), www.microsoft.com/en-us/security/blog/?s=cobalt+strike (검색 결과, 2024-09-26 Storm-0501 글이 최신, 11/12월 신규 글 없음)
- 페치 차단: unit42.paloaltonetworks.com (espionage-campaign-targets-south-asian-entities 신규 경로 시도, DNS 불능 — 기존 차단 목록과 일치)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 60일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-18)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. 6개 필수 검색 쿼리 모두 실행했으며, 스니펫에 나타난 모든 캠페인/IOC는 이미 본 트래커에 기록된 것과 일치함:

- **The Gentlemen RaaS / CountLoader** ⚠️ (미검증) — Silent Push·Check Point DFIR 보고서가 C2 91.107.247[.]163을 CountLoader→Cobalt Strike 체인 및 LockBit/Black Basta/Qilin 제휴와 연관짓는다고 재확인. 양쪽 출처 모두 이번 실행에서도 페치 불가(도메인 차단 유지) — 신규 호스트 값 없음.
- **StrikeShark / SharkLoader** ⚠️ (미검증) — Kaspersky GReAT/Gurucul 보고서, 기존 등재 범위 내에서 재확인. Securelist/Gurucul 모두 페치 차단.
- **Operation FrostBeacon** ⚠️ (미검증) — Seqrite 보고의 러시아 B2B 대상 캠페인, 기존 기록과 동일. Seqrite 페치 차단.
- **SNOWLIGHT / GoCobaltStrike** ⚠️ (미검증) — 중국계 "spray-and-check" 캠페인, 크랙판 재구현 도구, 기존 기록과 동일.
- **Nitrogen → BlackCat/LockBit 전조 패턴** ⚠️ (미검증) — 기존 기록과 동일, 신규 세부사항 없음.
- **Censys "Suspicious Surge in Cobalt Strike" (YANCY/SonderCloud, 2025-12)** ⚠️ (미검증) — 개별 호스트 귀속 없는 스캐너/인프라 집계 통계로만 재확인됨, censys.com 페치 차단.

**추세 참고 (verified):** M-Trends 2026/GTIG 랜섬웨어 TTP 보고서(기존 검증 출처)에 따르면 Cobalt Strike BEACON의 랜섬웨어 침해 내 비중이 2021년 ~60%에서 2025년 2%로 하락 — 신규 호스트/캠페인 귀속 없는 집계 통계.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242[.]65 / 109.206.243[.]59 / 146.70.78[.]43 / 45.150.108[.]213 / 87.120.254[.]39 / 92.204.160[.]240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조 (워터마크 0/1은 크랙판 공통값으로 차단 신호 아님으로 이미 기록됨)

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: 3건 URL 직접 페치 시도 — cloud.google.com, microsoft.com 응답(둘 다 신규 Cobalt Strike 관련 글 없음), unit42.paloaltonetworks.com(신규 경로 espionage-campaign-targets-south-asian-entities 포함)은 여전히 DNS 불능. 6개 필수 검색 쿼리 전부 실행 — 모든 캠페인/워터마크/JARM 값이 기존 기록과 일치, 신규 scanner-only 호스트도 검색 스니펫에서 발견되지 않음(ANY.RUN 태그 195.123.241.147/104.194.10.206 재노출되었으나 이미 needs-review.txt에 등재됨).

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
- [Google Cloud — Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — fetched (2026-12-18, Cobalt Strike 관련 신규 글 없음)
- [Microsoft Security Blog — "cobalt strike" search](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — fetched (2026-12-18, 2024-09-26 Storm-0501 글이 최신, 신규 글 없음)
- [Unit 42 — Espionage Campaign Targets South Asian Entities](https://unit42.paloaltonetworks.com/espionage-campaign-targets-south-asian-entities/) — blocked (DNS 불능)
- [Silent Push — The Gentlemen ransomware](https://www.silentpush.com/blog/gentlemen-ransomware/) — blocked (DNS 불능, 스니펫만)
- [Check Point Research — DFIR report: The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — blocked (DNS 불능, 스니펫만)
- [Securelist/GReAT — StrikeShark Campaign](https://securelist.com/strikeshark-campaign/120326/) — blocked (DNS 불능, 스니펫만)
- [Seqrite — Operation FrostBeacon](https://www.seqrite.com/blog/9560-2/) — blocked (DNS 불능, 스니펫만)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/blog/recap-of-a-suspicious-surge-in-cobalt-strike) — blocked (DNS 불능, 스니펫만)
