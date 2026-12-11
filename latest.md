# Cobalt Strike Snapshot — 2026-12-11 UTC

## 수집 상태
- 페치 성공: microsoft.com/en-us/security/blog/?s=cobalt+strike (신규 콘텐츠 없음, 2024-09/2025-08 Storm-0501 업데이트가 최신), cloud.google.com/blog/topics/threat-intelligence (목록 페이지 — Cobalt Strike 관련 신규 게시물 없음)
- 페치 차단: www.vectra.ai (신규 확인 — DNS 불능), netlas.io (신규 확인 — DNS 불능), gcp-lopo.github.io (신규 확인 — DNS 불능), unit42.paloaltonetworks.com (기존 차단 재확인), censys.com (기존 차단 재확인)
- 검증: 8 / 미검증: 6 / 검토 필요: 53
- **연속 54일째 차단 대상(attacker-C2) 신규 없음** (스트릭: 2026-10-13 ~ 2026-12-11)

## 최근 캠페인 (최근 60일)

오늘 실행에서 새로 공격자-귀속된 C2는 없음. 모든 검색 스니펫이 기존에 이미 기록된 캠페인(Operation FrostBeacon/Seqrite, StrikeShark/SharkLoader, The Gentlemen RaaS/CountLoader + C2 91.107.247.163, Censys 2025-12월 인프라 급증 노트, 상충되는 기본 JARM 값)만 재확인했다. Unit42의 "Espionage Campaign Targets South Asian Entities" 기사 제목이 신규로 포착되었으나 unit42.paloaltonetworks.com 도메인 전체가 차단되어 본문을 읽지 못함 — IOC 없이 참고용으로만 기록.

### 참고: Hunt.io 집계 통계 (귀속 없음, IOC 아님)
- Hunt.io가 2026년 1월 기준 Cobalt Strike 인프라를 호스팅하는 유니크 IP 1,921개를 관측했다고 보고(검색 스니펫만, 소스 미페치) — 개별 호스트 값 없이 집계 통계만 제공되어 `needs-review`에도 등재할 수 없음. 국가 지원/고급 랜섬웨어 그룹 쪽으로 사용 추세가 이동 중이라는 서술만 포함.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 / 109.206.243.59 / 146.70.78.43 / 45.150.108.213 / 87.120.254.39 / 92.204.160.240 — 기존 등재분, 변경 없음

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음 — 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님) (3)
변경 없음 — 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
변경 없음 (신규 IOC 없음) — 전체 내용은 `iocs/watermarks-and-profiles.md` 참조. 오늘은 신규 차단 도메인 확인(vectra.ai, netlas.io, gcp-lopo.github.io)과 Hunt.io 집계 통계 노트만 추가.

## 파일 해시 (8)
변경 없음 — 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
변경 없음

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: www.vectra.ai, netlas.io, gcp-lopo.github.io 3개 도메인에 대한 최초 페치 시도 — 모두 DNS 불능으로 차단 확인 (향후 실행에서 재시도 가치 낮음)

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
- [Vectra AI — Cobalt Strike topic page](https://www.vectra.ai/topics/cobalt-strike) — blocked (신규 확인, DNS 불능)
- [Netlas.io — C2 hunting by RST Cloud](https://netlas.io/blog/%D1%812_hunting_by_rst_cloud/) — blocked (신규 확인, DNS 불능)
- [Unit 42 — Espionage Campaign Targets South Asian Entities](https://unit42.paloaltonetworks.com/espionage-campaign-targets-south-asian-entities/) — blocked (도메인 전체 차단 재확인)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/?p=778) — blocked (기존 차단 재확인)
- [gcp-lopo.github.io hacker-news-ai-pages archive](https://gcp-lopo.github.io/hacker-news-ai-pages/archives/2026-02-27/) — blocked (신규 확인, DNS 불능)
