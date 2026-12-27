# Cobalt Strike Snapshot — 2026-12-27 UTC

## 수집 상태
- 페치 성공: [Google Cloud Threat Intelligence 블로그 색인](https://cloud.google.com/blog/topics/threat-intelligence), [Microsoft Security Blog 검색("cobalt strike")](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단(기존 확인 목록, 재시도 안 함): unit42.paloaltonetworks.com, thedfirreport.com, recordedfuture.com, group-ib.com, hunt.io, silentpush.com, research.checkpoint.com, securelist.com, community.gurucul.com, censys.com, cybersecuritynews.com, gbhackers.com, any.run, sophos.com, darktrace.com 등 (모두 과거 실행에서 DNS 차단 확인됨)
- 검증: 6 / 미검증: 6 / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내 신규 캠페인 확인 없음. WebSearch 6개 질의에서 나온 모든 캠페인/IOC는 이미 본 트래커에 기록된 항목의 재보도였음:

- The Gentlemen RaaS (CountLoader → Cobalt Strike, 워터마크 1473793097/1357776117, C2 91.107.247[.]163 — Silent Push + Check Point 교차귀속, 둘 다 미페치 상태 유지)
- StrikeShark/SharkLoader 캠페인 (Kaspersky GReAT, Securelist — 차단됨)
- Operation FrostBeacon (Seqrite, 러시아 B2B 대상)
- SNOWLIGHT/GoCobaltStrike (중국계, 크랙판 재구현 도구 — 정식 Cobalt Strike 아님)
- Nitrogen → BlackCat/LockBit 전조 패턴
- Censys Dec-2025 YANCY/SonderCloud 인프라 급증 메모 (개별 호스트 귀속 없음)
- 상충하는 기본 JARM 참조값 3종

업계 배경(IOC 아님): eSecurityPlanet 등 2차 보도에 따르면 Fortra가 2026-11-30 사이버공격 이후 모든 현행 Cobalt Strike 라이선스 키를 폐기(2026-12-08 발표)하고 4.13.1 재빌드를 배포했다는 기존 기록된 사안 — 이번 실행 검색에서도 재확인됨 (출처 미페치, 기존 차단 목록). 신규 세부사항 없음.

구글 클라우드 Threat Intelligence 블로그 색인(이번 실행 페치)에는 Cobalt Strike 관련 신규 게시물 없음(GTIG AI Threat Tracker, PLUME CASTLE/FLASHHILL, ARMORY CASTLE×2, COLD RELIC, LLMjacking, XCPE 봇넷, ARTEX, 공급망 변조, Citrix NetScaler — 전부 CS 무관). Microsoft 블로그 검색 결과도 2021-01-20 Solorigate/TEARDROP 글이 유일한 명시적 Cobalt Strike 언급으로, 변동 없음.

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
- 이번 실행 신규 추가 없음. 전체 내용은 `iocs/watermarks-and-profiles.md` 참조.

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
- 68번째 연속 조용한 날 (차단 대상 IOC 기준; streak: 2026-10-13 ~ 2026-12-27, 2026-12-23은 스케줄 미실행)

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
- eSecurityPlanet 등: Fortra Cobalt Strike 라이선스 키 폐기 — 2026-12 — not fetched (검색 스니펫만, 차단 목록 도메인)
