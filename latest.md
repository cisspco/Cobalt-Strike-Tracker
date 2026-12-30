# Cobalt Strike Snapshot — 2026-12-30 UTC

## 수집 상태
- 페치 성공: [M-Trends 2026 Executive Edition](https://cloud.google.com/security/resources/m-trends-executive-edition) (cloud.google.com), [Cloud Threat Horizons Report H1 2026](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026) (cloud.google.com)
- 페치 차단: thedfirreport[.]com (×3 시도, DNS 불능), unit42.paloaltonetworks[.]com (DNS 불능), www.recordedfuture[.]com (DNS 불능), europol.europa[.]eu (DNS 불능)
- 검증: 8 / 미검증: 6 / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)
해당 기간(2026-11-01 ~ 2026-12-30) 내 Cobalt Strike가 확인된 구성요소(로더/비콘/C2)로 명시된 **신규** 캠페인·침해 사례 없음. 이번 실행에서 검색된 항목은 모두 기존에 기록된 캠페인(The Gentlemen/CountLoader, StrikeShark/SharkLoader, Nitrogen, Operation FrostBeacon, Storm-0501/Embargo 등)과 중복되거나, Cobalt Strike가 핵심 구성요소가 아닌 사례(AuditTeam/OpsAgent — "Cobalt Strike-유사" 자체 프레임워크일 뿐 실제 CS 아님, 기존 규칙에 따라 제외)였음.

## 공격자 C2 팀서버 (차단 대상) (0)
신규 없음. 기존 `iocs/ips.txt` 6건 유지(도메인 0건) — 모두 UNC2628/DarkSide(2021, Mandiant 검증) 귀속, 약 5년 경과로 재할당 가능성 높아 운영상 가치는 낮으나 귀속 기준 충족으로 유지.

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변동 없음. 전체 목록은 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님) (3)
변동 없음. `iocs/jarm.txt` 참조.

## 워터마크 · 맬리어블 프로파일
변동 없음. 이번 실행에서 재확인(re-fetch)된 M-Trends 2026(BEACON 4위 하락) 및 Fortra 라이선스 폐기 건은 이미 이전 실행(각각 2026-12-07, 2026-12-20)에 기록되어 있어 신규 항목 아님 — `iocs/watermarks-and-profiles.md`에 재확인 로그만 추가.

## 파일 해시 (8)
변동 없음. `iocs/sha256.txt` 참조.

## 호스트 IOC · 행위
변동 없음(기존 UNC4393/BASTA DNS 네이밍 패턴, UNC2628 SMB 파이프/서비스명 패턴 등 유지).

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 71번째 연속 "조용한 날"(block-safe 공격자 C2/캠페인급 신규 발견 없음) — 스트릭: 2026-10-13 ~ 2026-12-29, 2026-12-30까지 이어짐. 순수 재확인 실행(reconfirmation run)으로 신규 추가 없음.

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
- [M-Trends 2026 Executive Edition](https://cloud.google.com/security/resources/m-trends-executive-edition) — 2026 (연례보고서, 정확한 발행일 미기재) — fetched
- [Cloud Threat Horizons Report H1 2026](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026) — 2026 — fetched (Cobalt Strike 미언급)
- Fortra Cobalt Strike 라이선스 폐기 관련 다수 매체(securityweek.com, bleepingcomputer.com, darkreading.com, thehackernews.com, helpnetsecurity.com 등) — 2026-11-30~12-08 — blocked (모두 검색 스니펫만)
- thedfirreport[.]com (Cobalt Strike+SOCKS→LockBit, Nitrogen→Sliver→BlackCat, Lunar Spider) — blocked (DNS 불능)
- unit42.paloaltonetworks[.]com (South Asian espionage campaign) — blocked (DNS 불능)
- www.recordedfuture[.]com (2025 Year in Review: Malicious Infrastructure) — blocked (DNS 불능)
- europol.europa[.]eu (Cobalt Strike 악용 관련 글로벌 조치) — blocked (DNS 불능)
