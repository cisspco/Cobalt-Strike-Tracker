# Cobalt Strike Snapshot — 2026-12-06 UTC

## 수집 상태
- 페치 성공: 없음 (cloud.google.com, microsoft.com은 재확인 시도했으나 신규 Cobalt Strike 관련 본문 없음 — 아래 출처 참고)
- 페치 차단: www.recordedfuture.com, unit42.paloaltonetworks.com, www.group-ib.com, www.threatdown.com (신규 차단 확인), www.scworld.com, services.google.com, assets.recordedfuture.com, thedfirreport.com
- 검증: 8 / 미검증: 48 / 검토 필요: 53

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내의 신규 네임드 캠페인은 발견되지 않았습니다. (49일 연속 "조용한 날" — 2026-10-13부터 지속)

WebSearch 스니펫에서 재확인된 기존 캠페인(신규 정보 없음): The Gentlemen/CountLoader(C2 91.107.247.163), Aur0ra 랜섬웨어(Sophos), SNOWLIGHT/GoCobaltStrike(China-nexus), Nitrogen→BlackCat, StrikeShark/SharkLoader, Operation FrostBeacon, M-Trends 2026(BEACON 4위로 하락), Storm-0501/Embargo(verified).

**신규 미확인 리드 (IOC 없음)**: ⚠️ (미검증) ThreatDown/Malwarebytes 제목 "Cobalt Strikes again: UAC-0056 continues to target Ukraine in its latest campaign" — UAC-0056(러시아 연계, 우크라이나 정부/군 표적)의 기존 활동 지속 보도로 보이나 원문 미페치(차단), 날짜·IOC 미확인. ⚠️ (미검증) scworld.com 브리핑 제목 "Cobalt Strike deployment sought by covert China targeted campaign" — 제목만 확인, 본문 미확인(차단)이라 공격자·피해자 방향조차 불명확. 둘 다 IOC 없음, 캠페인 목록에 추가하지 않음.

## 공격자 C2 팀서버 (차단 대상) (0)
- 없음 — 이번 추적기 기준을 충족하는 신규 항목 없음. 기존 Storm-0501/Embargo 귀속 IP 6건은 `iocs/ips.txt`에 누적(변경 없음).

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 전체 목록은 `iocs/needs-review.txt` 참고 (변경 없음, 53건 누적).

## JARM 헌팅 신호 (차단 용도 아님) (3)
- `07d14d16d21d21d00042d41d00041de5fb3038104f457d92ba02e9311512c2` — Cobalt Strike 기본 팀서버(OpenJDK 11) — 일반 헌팅 신호
- `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1` — 동일 기본값의 대체 보고 값(Java 11 SSL 스택) — 출처 간 불일치
- `2ad2ad16d2ad2ad00042d42d00042ddb04deffa1705e2edc44cae1ed24a4da` — socat/iptables 리다이렉트 팀서버 세 번째 후보값 ⚠️ (미검증)
- 변경 없음(이번 실행 신규 값 없음).

## 워터마크 · 맬리어블 프로파일
- **0** — 로우 시그널. 크랙판/유출판 공통 기본값, 차단 신호 아님.
- **666** — Storm-0501 고유 빌드 값 (verified, Microsoft).
- **520** — Tropic Trooper(APT23/KeyBoy) 추정 고유 값 ⚠️ (미검증).
- **987654321** — 스캐너/피드 클러스터 공유값, 캠페인 귀속 없음 (로우 시그널).
- **305419896** — Cisco Talos "domain fronting" 2021 캠페인(유출판) 관측값 ⚠️ (미검증, 60일 창 밖).
- 변경 없음(이번 실행 신규 항목 없음). 전체 누적 노트는 `iocs/watermarks-and-profiles.md` 참고 (UAC-0056, scworld 리드 추가 — IOC 없음).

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
- 기타: www.threatdown.com 신규 차단 확인. UAC-0056(Ukraine) 및 scworld.com "covert China-targeted campaign" 제목만 확인된 미확인 리드 2건 기록(IOC 없음). 순수 재확인(reconfirmation) 실행 — 49일 연속 조용한 날.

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
- [Microsoft Security Insider — Threat Briefs](https://www.microsoft.com/en-us/security/security-insider/threat-briefs/) — N/A — 404 (경로 변경 추정)
- [A Multi-Method Approach to Identifying Rogue Cobalt Strike Servers (Recorded Future)](https://www.recordedfuture.com/research/cobalt-strike-servers) — unknown — blocked
- [Unit 42: Cobalt Strike Team Server](https://unit42.paloaltonetworks.com/cobalt-strike-team-server/) — unknown — blocked
- [Group-IB Blog](https://www.group-ib.com/blog/) — N/A — blocked
- [ThreatDown: Cobalt Strikes again — UAC-0056](https://www.threatdown.com/blog/cobalt-strikes-again-uac-0056-continues-to-target-ukraine-in-its-latest-campaign/) — unknown — blocked (신규 차단 확인)
- [SC World: Cobalt Strike deployment sought by covert China targeted campaign](https://www.scworld.com/brief/cobalt-strike-deployment-sought-by-covert-china-targeted-campaign) — unknown — blocked
- [M-Trends 2026 Executive Edition PDF](https://services.google.com/fh/files/misc/m-trends-2026-executive-edition-en.pdf) — 2026 — blocked
- [Recorded Future Insikt CTA-2026-0319 PDF](https://assets.recordedfuture.com/insikt-report-pdfs/2026/cta-2026-0319.pdf) — 2026-03-19 — blocked
- [The DFIR Report: From a Single Click (Lunar Spider)](https://thedfirreport.com/?p=48447) — 2026 — blocked
