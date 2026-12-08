# Cobalt Strike Snapshot — 2026-12-08 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components (2021-12-10 발행, 일반 개요, 신규 IOC 없음)
- 페치 차단: unit42.paloaltonetworks.com, www.silentpush.com, community.gurucul.com, securelist.com, www.seqrite.com (전부 DNS 차단, ENOTFOUND — 기존 차단 목록과 일치, 신규로 열린 호스트 없음)
- 검증: 8 / 미검증: 48 / 검토 필요: 53

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내의 신규 네임드 캠페인은 발견되지 않았습니다. (51일 연속 "조용한 날" — 2026-10-13부터 지속)

WebSearch 스니펫에서 재확인된 기존 캠페인(신규 정보 없음): The Gentlemen/CountLoader(C2 91.107.247.163), StrikeShark/SharkLoader(Securelist/Gurucul, 페치 차단), Operation FrostBeacon(Seqrite, Russia B2B 타겟팅, 페치 차단), Nitrogen→BlackCat, Storm-0501/Embargo(verified), UNC2628/DarkSide(verified, stale). Censys의 2025년 12월 스캐너 버스트 관측(귀속 없음, 신규 정보 아님)도 스니펫에서 재확인됨.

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
- **1473793097 / 1357776117** — The Gentlemen/CountLoader 체인 귀속 값 ⚠️ (미검증, 페치 차단 지속).
- 변경 없음 (차단 가능한 신규 워터마크 없음). 상세 내역은 `iocs/watermarks-and-profiles.md` 참고.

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
- 기타: cloud.google.com의 새로운 URL(Cobalt Strike 구성요소 설명 글, 2021-12-10)을 신규 페치했으나 IOC 없음 — 일반 배경 정보로만 기록. unit42.paloaltonetworks.com / www.silentpush.com / community.gurucul.com / securelist.com / www.seqrite.com 모두 이번 실행에서 DNS 차단 재확인 — 전부 기존 차단 목록과 일치, 신규로 열린 소스 없음. 순수 재확인(reconfirmation) 실행 — 51일 연속 조용한 날.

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
- [Google Cloud: Defining Cobalt Strike Components](https://cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components) — 2021-12-10 — fetched
- [Unit 42: Cobalt Strike Malleable C2](https://unit42.paloaltonetworks.com/cobalt-strike-malleable-c2/) — unknown — blocked
- [Unit 42: Attackers Exploit Public Cobalt Strike Profiles](https://unit42.paloaltonetworks.com/attackers-exploit-public-cobalt-strike-profiles/) — unknown — blocked
- [Silent Push: No Place to Hide — The Gentlemen](https://www.silentpush.com/blog/gentlemen-ransomware/) — 2026-02 — blocked
- [Gurucul: StrikeShark — Investigating a New Campaign Delivering Cobalt Strike Through SharkLoader](https://community.gurucul.com/articles/ThreatResearch/StrikeShark-Investigating-a-New-25-6-2026) — 2026-06-25 — blocked
- [Securelist (Kaspersky GReAT): StrikeShark Campaign](https://securelist.com/strikeshark-campaign/120326/) — unknown — blocked
- [Seqrite: Operation FrostBeacon](https://www.seqrite.com/blog/9560-2/) — unknown — blocked
