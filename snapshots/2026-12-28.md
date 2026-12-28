# Cobalt Strike Snapshot — 2026-12-28 UTC

## 수집 상태
- 페치 성공: [Google Cloud Threat Intelligence 블로그 색인](https://cloud.google.com/blog/topics/threat-intelligence), [Microsoft Security Blog 검색("cobalt strike")](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단(기존 확인 목록, 재시도): unit42.paloaltonetworks.com, thedfirreport.com, recordedfuture.com, group-ib.com, cybersecuritynews.com (신규 article 경로 2건 포함, 호스트 자체는 기존 확인됨) — 전부 DNS 차단(ENOTFOUND), 신규 차단 도메인 없음
- 검증: 6 / 미검증: 6 / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내 신규 캠페인 확인 없음. WebSearch 6개 질의에서 나온 모든 캠페인/IOC는 이미 본 트래커에 기록된 항목의 재보도였음:

- The Gentlemen RaaS (CountLoader → Cobalt Strike, 워터마크 1473793097/1357776117, C2 91.107.247[.]163 — Silent Push + Check Point 교차귀속, 둘 다 미페치 상태 유지; Devmine 사칭 C2 "datalyerservice" / 비콘 `thread_indirect.exe` 스니펫도 기존 2026-11-27 기록 항목과 동일 건)
- StrikeShark/SharkLoader 캠페인 (Kaspersky GReAT, Securelist — 차단됨)
- Aur0ra 랜섬웨어 (Cobalt Strike 호스팅 인프라, Sophos)
- SNOWLIGHT/GoCobaltStrike (중국계, 크랙판 재구현 도구 — 정식 Cobalt Strike 아님)
- Nitrogen → BlackCat/LockBit 전조 패턴
- 상충하는 기본 JARM 참조값 3종

제외 항목(Cobalt Strike 자체가 확인된 구성요소가 아님, 트래커 규칙에 따라 캠페인으로 기록하지 않음): "OpsAgent"/AuditTeam — "Cobalt Strike 유사" 기능만 제공하는 별도 프레임워크.

신규(IOC 아님, 배경 정보): Hunt.io의 러시아 호스팅 인프라 집계(2026-01-01~04-01, 165개 호스팅 제공업체에 걸쳐 1,250개 이상 활성 C2 서버, Tactical RMM 87개·Cobalt Strike 변종 55개(통합)·Sliver·Ligolo-ng 관측) — cybersecuritynews.com의 Hunt.io 재보도, 출처 미페치(기존 차단 도메인), 개별 호스트 귀속 없는 집계 통계로 차단 불가 — 기존에 기록된 중동 지역 집계(1,350개 이상, 2~5월) 및 Hunt.io 연간/1월 집계와는 별개의 수치.

구글 클라우드 Threat Intelligence 블로그 색인(이번 실행 페치)에는 Cobalt Strike 관련 신규 게시물 없음. Microsoft 블로그 검색 결과도 2021-01-20 Solorigate/TEARDROP 글이 유일한 명시적 Cobalt Strike 언급으로, 변동 없음.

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
변경 없음 (3개). 전체 목록은 `iocs/jarm.txt` 참조.

## 워터마크 · 맬리어블 프로파일
- 워터마크 0 — 크랙판 공통값, 차단 신호 아님 (기존 기록, 변경 없음).
- 워터마크 1 — 역시 크랙판 공통값으로 보고됨 (기존 기록, 변경 없음).
- 이번 실행 신규 추가: Hunt.io 러시아 호스팅 집계 트렌드 노트(위 참조). 전체 내용은 `iocs/watermarks-and-profiles.md` 참조.

## 파일 해시 (8)
### SHA-256
변경 없음. 전체 목록은 `iocs/sha256.txt` 참조.

## 호스트 IOC · 행위
이번 실행에서 신규 항목 없음.

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 69번째 연속 조용한 날 (차단 대상 IOC 기준; streak: 2026-10-13 ~ 2026-12-27, 2026-12-28 계속)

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
- [Google Cloud Threat Intelligence 블로그](https://cloud.google.com/blog/topics/threat-intelligence) — 상시 갱신 — fetched (신규 CS 콘텐츠 없음)
- [Microsoft Security Blog 검색: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 상시 갱신 — fetched (2021-01-20 Solorigate/TEARDROP 글이 유일한 명시적 언급, 변동 없음)
- Silent Push: "No Place to Hide — The Gentlemen" — 2026-02 — blocked (기존 차단 확인)
- Check Point Research: "DFIR Report — The Gentlemen" — 2026 — blocked (기존 차단 확인)
- Kaspersky GReAT (Securelist): "StrikeShark Campaign" — 2026-06 — blocked (기존 차단 확인)
- cybersecuritynews.com (Hunt.io 재보도): "1,250 C2 servers mapped across Russian hosting" / "Malicious Cobalt Strike servers uncovered" — 2026-12-13 — blocked (신규 article 경로 테스트, 호스트 기존 차단 확인)
