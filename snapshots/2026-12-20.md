# Cobalt Strike Snapshot — 2026-12-20 UTC

## 수집 상태
- 페치 성공: www.microsoft.com/en-us/security/blog (검색), cloud.google.com/blog/topics/threat-intelligence
- 페치 차단: www.esecurityplanet.com (신규 확인), www.itpro.com (신규 확인), www.huntress.com (신규 확인), www.helpnetsecurity.com (신규 확인)
- 검증: 8 / 미검증: 6 / 검토 필요: 53

## 최근 캠페인 (최근 60일)
- 이번 실행에서 확인된 새로운 "Cobalt Strike를 구성요소로 하는" 신규 캠페인 없음. 아래는 캠페인이 아닌 벤더 공급망 사건이지만 중요도가 높아 기록함.

### Fortra Cobalt Strike 라이선스 키 전체 폐기 사건 ⚠️ (미검증, 캠페인 아님 — IOC 없음)
- 성격: Cobalt Strike 정식 판매사 Fortra 자체에 대한 "AI 주도(AI-driven/AI-assisted)" 사이버 공격. 악성 캠페인이 아니라 공급망/라이선스 발급 인프라 보안 사고.
- 경과: 2026-11-30 Cobalt Strike 다운로드 서버 오프라인화 → ~2026-12-08 현재 모든 Cobalt Strike 라이선스 키 전체 폐기 발표, v4.13.1 리빌드 배포 (4.13 이전 키 거부). Fortra는 고객 정보 및 다운로드 패키지 자체는 영향받지 않은 것으로 보고 있다고 밝힘.
- Cobalt Strike 역할: 해당 없음 (공격 대상이 Cobalt Strike 자체 공급망이지 C2 체인에 Cobalt Strike가 사용된 것이 아님)
- 관측 시점: 2026-11 말 ~ 2026-12 초 (출처 다수, 1차 출처 미확인)
- 출처: bleepingcomputer.com, darkreading.com, securityweek.com, thehackernews.com, helpnetsecurity.com, esecurityplanet.com, itpro.com (전부 차단됨/신규 차단 확인, 본문 미확인) — 검색 스니펫만 확인, C2 IOC 없음, 워터마크 관련 배경 메모로만 `iocs/watermarks-and-profiles.md`에 기록

## 공격자 C2 팀서버 (차단 대상) (6)
- 변경 없음. 전체 목록은 `iocs/ips.txt` 참조 (도메인 0건, IP 6건 — UNC2628/DarkSide, Mandiant/Google Cloud Blog 귀속, 2021년 인프라로 ~5년 경과하여 재할당 가능성 높음에도 기존 규칙상 유지)

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 변경 없음. 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님)
- 변경 없음 (3개). 전체 목록은 `iocs/jarm.txt` 참조

## 워터마크 · 맬리어블 프로파일
- 신규: Fortra Cobalt Strike 라이선스 키 전체 폐기 사건 (위 참조) — IOC는 아니지만 향후 워터마크 기반 귀속에 영향을 줄 수 있는 배경 정보로 기록. 상세는 `iocs/watermarks-and-profiles.md` 참조
- 기존 워터마크 0 — 크랙판 공통값, 차단 신호 아님 (변경 없음)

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
- 신규 차단 확인 도메인(검색 전용, 차단됨): www.esecurityplanet.com, www.itpro.com, www.huntress.com, www.helpnetsecurity.com
- 신규 배경 메모(IOC 아님): Fortra Cobalt Strike 라이선스 키 전체 폐기 사건 (2026-11-30 다운로드 서버 오프라인 → ~2026-12-08 전체 키 폐기)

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
- [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026-12-20 — fetched (no new CS content within 60-day window)
- [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026-12-20 — fetched (no CS content)
- [Fortra Revokes All Cobalt Strike License Keys After Cyberattack](https://www.esecurityplanet.com/threats/news-fortra-cobalt-strike-license-keys-cyberattack/) — ~2026-12-08 — blocked
- [Cobalt Strike licenses revoked by Fortra after security incident](https://www.helpnetsecurity.com/2026/12/08/cobalt-strike-license-revoked-security-incident/) — 2026-12-08 — blocked
- [Cobalt Strike takedown: Fortra/Microsoft](https://www.itpro.com/uk/security/cyber-crime/cobalt-strike-takedown-fortra-microsoft) — 날짜 불명 — blocked
- [Cobalt Strike threat library entry](https://www.huntress.com/threat-library/malware/cobalt-strike?setlocale=en) — 날짜 불명 — blocked
