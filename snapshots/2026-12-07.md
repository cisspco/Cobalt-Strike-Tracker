# Cobalt Strike Snapshot — 2026-12-07 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/ransomware-ttps-shifting-threat-landscape (GTIG, 2026-03-16 발행), microsoft.com/en-us/security/security-insider/manatee-tempest (재확인, 신규 내용 없음)
- 페치 차단: www.group-ib.com, recordedfuture.com, assets.recordedfuture.com, thedfirreport.com, unit42.paloaltonetworks.com, hunt.io, www.silentpush.com (전부 DNS 차단, ENOTFOUND — 기존 차단 목록과 일치, 신규로 열린 호스트 없음)
- 검증: 8 / 미검증: 48 / 검토 필요: 53

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내의 신규 네임드 캠페인은 발견되지 않았습니다. (50일 연속 "조용한 날" — 2026-10-13부터 지속)

WebSearch 스니펫에서 재확인된 기존 캠페인(신규 정보 없음): The Gentlemen/CountLoader(C2 91.107.247.163), SNOWLIGHT/GoCobaltStrike(China-nexus), Nitrogen→BlackCat, StrikeShark/SharkLoader, Storm-0501/Embargo(verified), UNC2628/DarkSide(verified, stale).

**신규 검증 정보(IOC 없음, 트렌드 데이터)**: GTIG "Ransomware TTPs: A Shifting Threat Landscape" (cloud.google.com, fetched, 2026-03-16) — Cobalt Strike BEACON이 2025년 랜섬웨어 사건의 2%에서만 사용됨 (2021년 ~60% → 2022년 38% → 2023년 20% → 2024년 11% → 2025년 2%), AdaptixC2 등 신규 프레임워크로의 전환이 원인 중 하나로 지목됨. 이 보고서가 언급한 명명된 클러스터(UNC2165, UNC6021, UNC2465, UNC6276)는 Cobalt Strike가 아닌 MYTHIC/SQUIDGATE/FIREHAWK/SYSTEMBC와 연계되어 Cobalt Strike 전용 IOC는 없음 — 기존 미검증 "M-Trends 2026 BEACON 4위 하락" 스니펫을 정량적으로 보강하는 배경 정보로 `iocs/watermarks-and-profiles.md`에 기록.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 — Storm-0501/Embargo 랜섬웨어 체인, Microsoft 확인 — verified
- 109.206.243.59 — Storm-0501/Embargo 랜섬웨어 체인, Microsoft 확인 — verified
- 146.70.78.43 — Storm-0501/Embargo 랜섬웨어 체인, Microsoft 확인 — verified
- 45.150.108.213 — Storm-0501/Embargo 랜섬웨어 체인, Microsoft 확인 — verified
- 87.120.254.39 — Storm-0501/Embargo 랜섬웨어 체인, Microsoft 확인 — verified
- 92.204.160.240 — Storm-0501/Embargo 랜섬웨어 체인, Microsoft 확인 — verified
- 변경 없음 (이번 실행 신규 항목 없음).

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 전체 목록은 `iocs/needs-review.txt` 참고 (변경 없음, 53건 누적).

## JARM 헌팅 신호 (차단 용도 아님) (3)
- `07d14d16d21d21d00042d41d00041de5fb3038104f457d92ba02e9311512c2` — Cobalt Strike 기본 팀서버(OpenJDK 11) — 일반 헌팅 신호
- `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1` — 동일 기본값의 대체 보고 값(Java 11 SSL 스택) — 출처 간 불일치
- `2ad2ad16d2ad2ad00042d42d00042ddb04deffa1705e2edc44cae1ed24a4da` — socat/iptables 리다이렉트 팀서버 세 번째 후보값 ⚠️ (미검증)
- 변경 없음 (이번 실행 신규 값 없음).

## 워터마크 · 맬리어블 프로파일
- **0** — 로우 시그널. 크랙판/유출판 공통 기본값, 차단 신호 아님.
- **666** — Storm-0501 고유 빌드 값 (verified, Microsoft).
- **520** — Tropic Trooper(APT23/KeyBoy) 추정 고유 값 ⚠️ (미검증).
- **987654321** — 스캐너/피드 클러스터 공유값, 캠페인 귀속 없음 (로우 시그널).
- **305419896** — Cisco Talos "domain fronting" 2021 캠페인(유출판) 관측값 ⚠️ (미검증, 60일 창 밖).
- 변경 없음(차단 가능한 신규 워터마크 없음). GTIG BEACON 사용률 하락 트렌드 노트 신규 추가 — `iocs/watermarks-and-profiles.md` 참고.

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
- 기타: GTIG 랜섬웨어 TTP 보고서(cloud.google.com, 2026-03-16) 신규 페치 성공 — Cobalt Strike BEACON 사용률이 2025년 2%까지 하락했다는 정량 데이터 확보, IOC는 없음. Manatee Tempest(Microsoft) 재확인, 변경 없음. group-ib.com/recordedfuture.com/thedfirreport.com/unit42.paloaltonetworks.com/hunt.io/silentpush.com 전부 이번 실행에서도 DNS 차단 재확인 — 신규로 열린 소스 없음. 순수 재확인(reconfirmation) 실행 — 50일 연속 조용한 날.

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
- [GTIG: Ransomware TTPs: A Shifting Threat Landscape](https://cloud.google.com/blog/topics/threat-intelligence/ransomware-ttps-shifting-threat-landscape) — 2026-03-16 — fetched
- [Microsoft Security Insider — Manatee Tempest](https://www.microsoft.com/en-us/security/security-insider/manatee-tempest) — 2024-01-25 — fetched (재확인, 신규 내용 없음)
- [Group-IB: New ShadowSyndicate Infrastructure](https://www.group-ib.com/blog/new-shadowsyndicate-infrastructure/) — unknown — blocked
- [Recorded Future: A Multi-Method Approach to Identifying Rogue Cobalt Strike Servers](https://recordedfuture.com/cobalt-strike-servers) — unknown — blocked
- [Recorded Future Insikt CTA-2026-0319 PDF](https://assets.recordedfuture.com/insikt-report-pdfs/2026/cta-2026-0319.pdf) — 2026-03-19 — blocked
- [The DFIR Report: From a Single Click (Lunar Spider)](https://thedfirreport.com/2025/09/29/from-a-single-click-how-lunar-spider-enabled-a-near-two-month-intrusion/) — 2025-09-29 — blocked
- [Unit 42: Cobalt Strike Malleable C2](https://unit42.paloaltonetworks.com/cobalt-strike-malleable-c2/) — unknown — blocked
- [Hunt.io: Rare Watermark Links Cobalt Strike 4.10 Team Servers](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — unknown — blocked
- [Silent Push: No Place to Hide — The Gentlemen](https://www.silentpush.com/blog/gentlemen-ransomware/) — 2026-02 — blocked
