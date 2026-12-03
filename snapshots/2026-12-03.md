# Cobalt Strike Snapshot — 2026-12-03 UTC

## 수집 상태
- 페치 성공: [cloud.google.com/blog/topics/threat-intelligence](https://cloud.google.com/blog/topics/threat-intelligence), [www.microsoft.com/en-us/security/blog (검색)](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike)
- 페치 차단: hunt.io, www.silentpush.com (the-gentlemen-raas, gentlemen-ransomware), gbhackers.com, securelist.com, recordedfuture.com — 모두 이전 실행에서 이미 차단 확인된 도메인(신규 차단 확인 없음)
- 검증: 8 / 미검증: 46 / 검토 필요: 53

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내의 신규 네임드 캠페인은 발견되지 않았습니다. (46일 연속 "조용한 날" — 2026-10-13부터 지속)

기존에 기록된 캠페인(아래 "출처" 참고)은 모두 이전 실행에서 이미 확인된 것입니다: StrikeShark/SharkLoader, The Gentlemen/CountLoader(Check Point DFIR 보고서로 교차검증, C2 91.107.247.163), SNOWLIGHT/GoCobaltStrike(크랙판 재구현), Nitrogen/BlackCat, Operation FrostBeacon(Seqrite), Aur0ra, Tropic Trooper(watermark 520), Storm-0501/Embargo(verified), UNC2628/DarkSide(2021, stale).

## 공격자 C2 팀서버 (차단 대상) (0)
- 없음 — 이번 추적기 기준(특정 범죄/국가 연계 캠페인에 명시적으로 귀속된 호스트만 해당)을 충족하는 신규 항목 없음. 기존 Storm-0501/Embargo 귀속 IP 6건은 `iocs/ips.txt`에 누적(변경 없음).

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 전체 목록은 `iocs/needs-review.txt` 참고 (변경 없음, 53건 누적). 대부분 ThreatFox/ANY.RUN/SocRadar 등 자동 피드의 "Cobalt Strike" 태그 단독 탐지이거나, 2021년 UNC2628/DarkSide·Vermilion Strike 등 ~5년 경과로 재할당 가능성이 높은 인프라.

## JARM 헌팅 신호 (차단 용도 아님) (3)
- `07d14d16d21d21d00042d41d00041de5fb3038104f457d92ba02e9311512c2` — Cobalt Strike 기본 팀서버(OpenJDK 11) — 일반 헌팅 신호
- `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1` — 동일 기본값의 대체 보고 값(Java 11 SSL 스택) — 출처 간 불일치, 일반 헌팅 신호
- `2ad2ad16d2ad2ad00042d42d00042ddb04deffa1705e2edc44cae1ed24a4da` — socat/iptables 리다이렉트 팀서버(Kali 기반 예시) 세 번째 후보값 — 일반 헌팅 신호 ⚠️ (미검증)

## 워터마크 · 맬리어블 프로파일
- **0** — 로우 시그널. 크랙판/유출판 공통 기본값, 차단 신호 아님.
- **666** — Storm-0501 고유 빌드 값 (verified, Microsoft).
- **520** — Tropic Trooper(APT23/KeyBoy) 추정 고유 값 ⚠️ (미검증).
- **987654321** — 스캐너/피드 클러스터 공유값, 캠페인 귀속 없음 (로우 시그널).
- **305419896** — Cisco Talos "domain fronting" 2021 캠페인(유출판 Cobalt Strike)에서 관측된 값 ⚠️ (미검증, 2021년 보고로 최근 60일 창 밖).
- 변경 없음(이번 실행 신규 항목 없음). 전체 누적 노트는 `iocs/watermarks-and-profiles.md` 참고.

## 파일 해시 (8)
### SHA-256
- 변경 없음. Storm-0501/Embargo 관련 6건, BlackByte 1건, KnowledgeDeliver 1건. 전체 목록은 `iocs/sha256.txt`.

## 호스트 IOC · 행위
- UNC4393/BASTA DNS Beacon 서브도메인 패턴: `h.dns.<C2>`, `ridoj4.<8자>.dns.<C2>`, `jzz.<8자>.dns.<C2>`, `wnh.<8자>.dns.<C2>` — 탐지용, 차단 대상 아님.
- Cobalt Strike 팀서버 기본 포트 TCP 50050; 기본 spawn_to `rundll32.exe`; 트라이얼판은 페이로드에 EICAR 문자열 포함.

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 기타: 없음 — 순수 재확인(reconfirmation) 실행. 시도한 6개 비-Google/Microsoft 대상(hunt.io, silentpush.com x2, gbhackers.com, securelist.com, recordedfuture.com) 모두 이전에 이미 차단 확인된 도메인으로, 신규 차단 확인 없음. Google Cloud/Microsoft 재확인 결과 60일 이내 CS 관련 신규 포스트 없음.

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
- [Defining Cobalt Strike Components (Mandiant/Google Cloud Blog)](https://cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components) — 2021-12-10 — fetched (재확인, 신규 내용 없음)
- [Microsoft Security Blog search: "cobalt strike"](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — N/A — fetched (재확인, 신규 내용 없음)
- [Hunt.io: Rare Watermark Links Cobalt Strike 4.10 Team Servers](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — unknown — blocked
- [Silent Push: The Gentlemen RaaS](https://www.silentpush.com/blog/the-gentlemen-raas/) — unknown — blocked
- [Silent Push: No Place to Hide (Gentlemen ransomware)](https://www.silentpush.com/blog/gentlemen-ransomware/) — unknown — blocked
- [GBHackers: Hackers Deploy Cobalt Strike Beacon](https://gbhackers.com/hackers-deploy-cobalt-strike-beacon/) — 2026-09 — blocked
- [Securelist: StrikeShark Campaign (Kaspersky GReAT)](https://securelist.com/strikeshark-campaign/120326/) — 2026-06 — blocked
- [Recorded Future: 2025 Year in Review — Malicious Infrastructure](https://recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — 2025 — blocked
