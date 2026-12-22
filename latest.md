# Cobalt Strike Snapshot — 2026-12-22 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence, www.microsoft.com/en-us/security/blog (검색)
- 페치 차단: www.cloudsek.com (재확인), blogs.jpcert.or.jp (재확인), www.rapid7.com (신규 차단 확인), www.elastic.co (신규 차단 확인)
- 검증: 8 / 미검증: 6 / 검토 필요: 53

## 최근 캠페인 (최근 60일)
- 이번 실행에서 확인된 새로운 "Cobalt Strike를 구성요소로 하는" 신규 캠페인 없음.
- 기존 추적 캠페인(The Gentlemen/CountLoader + C2 91.107.247.163, StrikeShark/SharkLoader, Operation FrostBeacon, Nitrogen→BlackCat, SNOWLIGHT/GoCobaltStrike, Aur0ra 랜섬웨어, Fortra Cobalt Strike 라이선스 키 전체 폐기 사건)만 검색 스니펫에 재등장, 신규 내용 없음.
- CloudSEK의 FIN7→Ryuk 어드바이저와 JPCERT/CC의 CrossC2(크로스플랫폼 Beacon 로더) 글을 재시도했으나 둘 다 DNS 차단 상태 유지 — 신규 확인 아님.
- Rapid7(멀버타이징→랜섬웨어, 2024)과 Elastic(Cuba 랜섬웨어 분석)을 신규로 시도했으나 둘 다 DNS 차단으로 확인됨.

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
- 신규 차단 확인 도메인: rapid7.com, elastic.co (향후 실행에서 재시도 생략)
- 64번째 연속 조용한 날 (streak: 2026-10-13 ~ 2026-12-21, 2026-12-22로 계속)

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
- [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026-12-22 — fetched (no CS-titled content)
- [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026-12-22 — fetched (no new CS content within 60-day window)
- [CloudSEK CobaltStrike Threat Group advisory](https://www.cloudsek.com/jp/threatintelligence/cobaltstrike-threat-group-threat-intelligence-advisory) — 2026-12-22 — blocked (재확인)
- [JPCERT/CC CrossC2](https://blogs.jpcert.or.jp/en/2025/08/crossc2.html) — 2026-12-22 — blocked (재확인)
- [Rapid7 malvertising campaign](https://www.rapid7.com/blog/post/2024/05/13/ongoing-malvertising-campaign-leads-to-ransomware) — 2026-12-22 — blocked (신규 확인)
- [Elastic Cuba ransomware campaign analysis](https://www.elastic.co/de/security-labs/cuba-ransomware-campaign-analysis) — 2026-12-22 — blocked (신규 확인)
