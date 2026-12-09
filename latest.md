# Cobalt Strike Snapshot — 2026-12-09 UTC

## 수집 상태
- 페치 성공: cloud.google.com/security/resources/m-trends-executive-edition (제목만, JS 렌더링으로 본문 없음), microsoft.com/en-us/security/security-insider/manatee-tempest (기존 내용 재확인, 신규 없음), microsoft.com/en-us/security/blog/2026/05/28/the-gentlemen-ransomware-dissecting-a-self-propagating-go-encryptor (신규 — Cobalt Strike 언급 없음, SHA-256 3건은 비-CS 컴포넌트)
- 페치 차단: www.silentpush.com, www.seqrite.com, securelist.com, unit42.paloaltonetworks.com (x2 경로), hunt.io, www.recordedfuture.com, thedfirreport.com — 모두 기존 차단 목록과 일치, 이번 실행에서 신규 차단 확인 없음
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 52일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-08, 2026-12-09로 계속)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 포착된 캠페인/IOC 값은 없음. 기존에 추적 중인 주요 캠페인(참고용, 모두 이전 실행에서 기록됨):

### The Gentlemen RaaS (CountLoader → Cobalt Strike) ⚠️ (미검증)
- 대상: 광범위 (교육, 운송, 헬스케어, 금융 — Gentlemen 랜섬웨어 자체 기준)
- Cobalt Strike 역할: CountLoader가 전달하는 C2, LockBit/Black Basta/Qilin과 동일 제휴자로 추정
- C2: 91.107.247[.]163 (Silent Push + Check Point DFIR 상호 교차 확인, 둘 다 미페치)
- 워터마크: 1473793097 / 1357776117
- 관측 시점: 2026-02 (C2 최초 플래그), Check Point 보고 2026-04-20
- 출처: Silent Push, Check Point DFIR (둘 다 차단됨, 스니펫만)
- 참고: 오늘 Microsoft의 Gentlemen 랜섬웨어 분석 블로그(2026-05-28)를 처음으로 성공적으로 페치했으나 Cobalt Strike는 전혀 언급되지 않음 — 이 소스로는 IOC 추가 불가

### Operation FrostBeacon — Seqrite, 러시아 B2B 타겟 ⚠️ (미검증, 60일 윈도우 밖 — 2025-11부터 활동)
- Cobalt Strike 역할: jQuery 위장 malleable 프로파일로 HTTPS C2
- C2(미검증, 미러 소스만): update.ecols[.]ru, incident.zilab[.]ru, ezstat[.]ru 등 20+ 러시아 도메인
- 해시: MD5만 제공됨(SHA-256 아님) — `iocs/sha256.txt` 미등재
- 출처: Seqrite (차단됨), 미러 사이트 (미페치)

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 / 109.206.243.59 / 146.70.78.43 / 45.150.108.213 / 87.120.254.39 / 92.204.160.240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 (신규 항목 없음) — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조. 오늘은 Gentlemen 랜섬웨어 Microsoft 블로그 신규 페치 결과(Cobalt Strike 미언급)만 기록.

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: Microsoft "The Gentlemen" 랜섬웨어 분석 블로그(2026-05-28) 최초 성공 페치 — Cobalt Strike 미언급으로 확인, 신규 IOC 없음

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
- [M-Trends 2026 Executive Edition](https://cloud.google.com/security/resources/m-trends-executive-edition) — fetched (제목만, 본문 JS 렌더링)
- [Manatee Tempest](https://www.microsoft.com/en-us/security/security-insider/manatee-tempest) — fetched (기존 내용 재확인)
- [The Gentlemen Ransomware: Dissecting a Self-Propagating Go Encryptor](https://microsoft.com/en-us/security/blog/2026/05/28/the-gentlemen-ransomware-dissecting-a-self-propagating-go-encryptor) — 2026-05-28 — fetched (CS 미언급)
- Silent Push "No Place to Hide" (The Gentlemen) — blocked
- Check Point DFIR Report (The Gentlemen) — blocked
- Seqrite (Operation FrostBeacon) — blocked
- Securelist (StrikeShark) — blocked
- Unit42 (malleable C2 / public profiles) — blocked
- Hunt.io (rare watermark) — blocked
- Recorded Future (2025 malicious infrastructure year in review) — blocked
- The DFIR Report (Cobalt Strike + SOCKS → LockBit) — blocked
