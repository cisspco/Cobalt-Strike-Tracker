# Cobalt Strike Snapshot — 2026-12-21 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence, www.microsoft.com/en-us/security/blog (검색)
- 페치 차단: 없음 (이번 실행은 기존에 이미 확인된 차단 도메인을 재시도하지 않음 — 신규 "untested" 후보를 찾지 못함)
- 검증: 8 / 미검증: 6 / 검토 필요: 53

## 최근 캠페인 (최근 60일)
- 이번 실행에서 확인된 새로운 "Cobalt Strike를 구성요소로 하는" 신규 캠페인 없음.
- 기존 추적 캠페인(The Gentlemen/CountLoader + C2 91.107.247.163, StrikeShark/SharkLoader, Operation FrostBeacon, Nitrogen→BlackCat, SNOWLIGHT/GoCobaltStrike, Aur0ra 랜섬웨어, Fortra Cobalt Strike 라이선스 전체 폐기 사건)만 검색 스니펫에 재등장, 신규 내용 없음.
- "OpsAgent/AuditTeam" (cyberpress.org, 차단됨) 프레임워크가 다시 검색되었으나, 검색 스니펫상 "Cobalt Strike와 유사한(Cobalt Strike-like)" 별도 프레임워크로 설명되어 본 트래커 규칙상 캠페인으로 기록하지 않음 (Cobalt Strike 자체가 구성요소로 확인되지 않음).
- hunt.io의 "Rare Watermark Links Cobalt Strike 4.10 Team Servers" 보고서가 cybersecuritynews.com(기존 차단 도메인)에 재게재된 것으로 보이는 기사(2026-12-13자)가 검색되었으나, 7개 IP·Amazon/Microsoft 인프라 등 내용이 기존 기록과 동일 — 신규 캠페인 아님.

## 공격자 C2 팀서버 (차단 대상) (6)
- 변경 없음. 전체 목록은 `iocs/ips.txt` 참조 (도메인 0건, IP 6건 — UNC2628/DarkSide, Mandiant/Google Cloud Blog 귀속)

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 변경 없음. 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님)
- 변경 없음 (3개). 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
- 변경 없음. 기존 워터마크 0 — 크랙판 공통값, 차단 신호 아님.

## 파일 해시 (8)
### SHA-256
- 변경 없음. 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
- 이번 실행에서 신규 항목 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 63번째 연속 조용한 날 (streak: 2026-10-13 ~ 2026-12-20, 2026-12-21로 계속)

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
- [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026-12-21 — fetched (no CS-titled content)
- [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026-12-21 — fetched (no new CS content within 60-day window)
