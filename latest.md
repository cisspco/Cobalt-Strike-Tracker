# Cobalt Strike Snapshot — 2026-12-19 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence, www.microsoft.com/en-us/security/blog (search)
- 페치 차단: www.cloudsek.com (신규 확인), www.security.com (신규 확인), any.run (신규 확인), blogs.jpcert.or.jp (신규 확인), cyberpress.org (신규 확인), arxiv.org (신규 확인)
- 검증: 8 / 미검증: 6 / 검토 필요: 53

## 최근 캠페인 (최근 60일)

### CobaltStrike Threat Group 권고문 (FIN7 → Ryuk) ⚠️ (미검증)
- 대상: 불명 (권고문 자체는 일반 위협 그룹 분석)
- 초기 침투: 불명
- Cobalt Strike 역할: FIN7 인프라 체인 상에서 Ryuk 랜섬웨어 배포로 이어지는 것으로 기술됨 (검색 스니펫 요약, 본문 미확인)
- 관측 시점: 2026-12 (CloudSEK 페이지 날짜 2026-12-11로 표기, 과거 유사 사례처럼 날짜 표기 신뢰도 의문 — 본 트래커는 fetch 실패로 본문 미확인)
- 출처: cloudsek.com (fetch 차단, DNS 미해결, 신규 확인된 차단 도메인) — 검색 스니펫만 확인, IOC 값 없음

## 공격자 C2 팀서버 (차단 대상) (0)
- 없음 (이번 실행에서 신규 귀속 C2 없음, 기존 공격자 C2는 iocs/ips.txt 참조)

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 변경 없음, 전체 목록은 `iocs/needs-review.txt` 참조

## JARM 헌팅 신호 (차단 용도 아님)
- 변경 없음 (3개), 전체 목록은 `iocs/jarm.txt` 참조 — 이번 실행에서 JARM 검색 결과 기존 3개 값과 동일한 값들만 재확인됨 (서로 다른 "기본값" 주장이 출처마다 다름을 재확인)

## 워터마크 · 맬리어블 프로파일
- 변경 없음 (기존 항목 참조), 신규 컨텍스트만 추가 — `iocs/watermarks-and-profiles.md` 참조

## 파일 해시 (8)
### SHA-256
- 변경 없음, 전체 목록은 `iocs/sha256.txt` 참조

## 호스트 IOC · 행위
- CrossC2 — Cobalt Strike Beacon을 Linux/macOS 등 크로스플랫폼으로 확장하는 도구 (JPCERT/CC, 2025-08, fetch 차단 — 신규 확인된 차단 도메인 blogs.jpcert.or.jp); 특정 캠페인/행위자 귀속 없음, 기법 컨텍스트만, 60일 윈도우 밖

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 신규 차단 확인 도메인(검색 전용, 차단됨): www.cloudsek.com, www.security.com, any.run, blogs.jpcert.or.jp, cyberpress.org, arxiv.org
- 제외된 리드: OpsAgent/AuditTeam 프레임워크 — "Cobalt Strike-like" 기능이라고만 보도되어 실제 Cobalt Strike 사용이 확인되지 않음 (본 트래커 규칙상 Cobalt Strike 자체가 확인된 구성요소여야 하므로 제외)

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
- [CobaltStrike Threat Group Threat Intelligence Advisory](https://www.cloudsek.com/jp/threatintelligence/cobaltstrike-threat-group-threat-intelligence-advisory) — 2026-12-11 — blocked
- [Google Cloud Threat Intelligence blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026-12-19 — fetched (no CS content)
- [Microsoft Security Blog search: cobalt strike](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — 2026-12-19 — fetched (no new CS content)
- [CrossC2 Expanding Cobalt Strike Beacon to Cross-Platform Attacks](https://blogs.jpcert.or.jp/en/2025/08/crossc2.html) — 2025-08 — blocked
