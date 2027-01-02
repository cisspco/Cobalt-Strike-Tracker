# Cobalt Strike Snapshot — 2027-01-02 UTC

## 수집 상태
- 페치 성공: [Google Cloud Threat Intelligence 블로그 색인](https://cloud.google.com/blog/topics/threat-intelligence), [Microsoft Security Blog 검색("cobalt strike")](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단: securonix[.]com, cloudsek[.]com, isc.sans[.]edu, projectdiscovery[.]io, engineering.salesforce[.]com, nccgroup[.]com (전부 신규 확인, DNS 해석 실패)
- 검증: 8 / 미검증: 6 / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)
해당 기간(2026-11-03 ~ 2027-01-02) 내 Cobalt Strike가 확인된 구성요소(로더/비콘/C2)로 명시된 **신규** 캠페인·침해 사례 없음. 이번 실행 검색 스니펫에서 재등장한 항목(The Gentlemen/CountLoader + C2 91.107.247[.]163, StrikeShark/SharkLoader, watermark 688983459 클러스터의 피싱 유사도메인 변형, WithSecure 가짜 KeePass→ESXi 랜섬웨어/Black Basta IAB 워터마크, Nitrogen→BlackCat 전구체 패턴, Aur0ra)는 모두 기존 기록과 중복. Securonix의 "DB#JAMMER"(MSSQL 표적 FreeWorld 랜섬웨어)와 CloudSek의 Cobalt Strike 위협 그룹 권고문은 원문 페치가 차단되어 Cobalt Strike 구성요소 확인 여부를 검증하지 못해 채택하지 않음. The DFIR Report의 "Lunar Spider" 침해(해당 도메인 기존 차단 목록)도 스니펫에 Cobalt Strike 명시적 언급이 없어 제외.

## 공격자 C2 팀서버 (차단 대상) (0)
신규 없음. 기존 `iocs/ips.txt` 6건 유지(도메인 0건) — 모두 UNC2628/DarkSide(2021, Mandiant 검증) 귀속, 약 5년 경과로 재할당 가능성 높아 운영상 가치는 낮으나 귀속 기준 충족으로 유지.

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변동 없음. 전체 목록은 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님) (3)
변동 없음. `iocs/jarm.txt` 참조.

## 워터마크 · 맬리어블 프로파일
변동 없음. `iocs/watermarks-and-profiles.md`에 재확인 로그만 추가 (신규 차단 도메인 6건: securonix.com, cloudsek.com, isc.sans.edu, projectdiscovery.io, engineering.salesforce.com, nccgroup.com).

## 파일 해시 (8)
변동 없음. `iocs/sha256.txt` 참조.

## 호스트 IOC · 행위
변동 없음(기존 UNC4393/BASTA DNS 네이밍 패턴, UNC2628 SMB 파이프/서비스명 패턴 등 유지).

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 74번째 연속 "조용한 날"(block-safe 공격자 C2/캠페인급 신규 발견 없음) — 스트릭: 2026-10-13 ~ 2027-01-01, 2027-01-02까지 이어짐. 순수 재확인 실행(reconfirmation run)으로 신규 추가 없음(신규 확인된 차단 도메인 6건 제외).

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
- [Microsoft Security Blog 검색("cobalt strike")](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026 — fetched (최신 결과 2024-09/2025-08 Storm-0501, CS 신규 콘텐츠 없음)
- securonix[.]com (DB#JAMMER/FreeWorld 랜섬웨어) — blocked (DNS 불능, 신규 확인)
- cloudsek[.]com (Cobalt Strike 위협 그룹 권고문) — blocked (DNS 불능, 신규 확인)
- isc.sans[.]edu (JARM 위협 헌팅) — blocked (DNS 불능, 신규 확인)
- projectdiscovery[.]io (C2 서버 헌팅) — blocked (DNS 불능, 신규 확인)
- engineering.salesforce[.]com (JARM 기원 게시물) — blocked (DNS 불능, 신규 확인)
- nccgroup[.]com (워터마크 귀속 신뢰성 연구) — blocked (DNS 불능, 신규 확인)
