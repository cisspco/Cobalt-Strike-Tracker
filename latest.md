# Cobalt Strike Snapshot — 2026-11-30 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components (2021년 Mandiant "Defining Cobalt Strike Components" 글, 신규 CS 콘텐츠 없음)
- 페치 차단: securelist.com, hunt.io, thedfirreport.com, www.silentpush.com, research.checkpoint.com, unit42.paloaltonetworks.com, community.gurucul.com, www.recordedfuture.com, www.security.com, censys.com (10개 모두 ENOTFOUND; securelist.com·hunt.io는 이번 실행에서 처음 직접 DNS 테스트, 나머지는 기존 차단 목록 재확인)
- 검증: 누적 변경 없음 / 미검증: 신규 기술 보강 1건 (C2Looper Rust 백도어, Devmine 침해 항목에 추가) / 검토 필요: 53건 (변경 없음)

## 최근 캠페인 (최근 60일)

캠페인 수준의 전적으로 새로운 보고는 이번 실행에서도 없음 (43일 연속 조용한 날, 스트릭: 2026-10-13 ~ 2026-11-29). 6개 필수 검색 쿼리는 모두 기존에 기록된 캠페인/IOC만 재노출함 (StrikeShark/SharkLoader, The Gentlemen/CountLoader, SNOWLIGHT/GoCobaltStrike, Nitrogen/BlackCat, Devmine 침해/AdaptixC2+Cobalt Strike Beacon, Storm-0501/Embargo).

이번 실행에서 처음 직접 DNS 접근을 시도한 securelist.com(Kaspersky GReAT, StrikeShark 원문)과 hunt.io(워터마크 클러스터 원문)가 모두 차단 확인됨 — 두 건 모두 기존에 검색 스니펫만으로 기록되어 있던 내용과 동일. Devmine 침해 항목(2026-11-27 최초 기록)에 대해, 동일 공격자/그룹이 Zscaler가 "C2Looper"로 명명한 Rust 기반 백도어를 함께 사용했다는 2026-08 보도가 이번 실행에서 추가로 확인됨 — 구체적 C2 IP/도메인/해시는 없음, 기술 보강 노트로만 기록.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242[.]65 — KnowledgeDeliver/CVE-2026-5426 또는 BlackByte 관련 검증된 캠페인 C2 — verified
- 109.206.243[.]59 — 상동 — verified
- 146.70.78[.]43 — 상동 — verified
- 45.150.108[.]213 — 상동 — verified
- 87.120.254[.]39 — 상동 — verified
- 92.204.160[.]240 — 상동 — verified

(도메인 없음)

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 변경 없음. 상세는 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님) (3)
- 변경 없음. `07d14d16d21d21d00042d41d00041de5fb3038104f457d92ba02e9311512c2`, `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1`, `2ad2ad16d2ad2ad00042d42d00042ddb04deffa1705e2edc44cae1ed24a4da` — 모두 일반 헌팅 신호, 캠페인 특정 아님.

## 워터마크 · 맬리어블 프로파일
- **0 / 1** — 크랙판 공통값, 차단 신호 아님 (LOW SIGNAL)
- **100000000 / 666666666 / 987654321 / 678358251 / 688983459** — 크랙판/공유 클러스터 값, 개별 캠페인 귀속 없음 또는 약한 귀속, 차단 신호로 사용 금지.
- **1473793097 / 1357776117** — "The Gentlemen"/CountLoader 체인 특정 값 (미검증, Silent Push)
- **BeudtKgqnlm0Ruvf+VYxuw==** — APT24 특정 워터마크 해시 (검증됨, Mandiant)
- **666** — Storm-0501 고유 변조 워터마크 (검증됨, Microsoft, 2024-09-26)
- **520** — Tropic Trooper(APT23/KeyBoy) 고유 워터마크로 보도됨 (미검증, Zscaler ThreatLabz, 2026-04-22)
- Manatee Tempest/EvilCorp — Cobalt Strike 로더 공급자 역할 (검증됨, Microsoft, IOC 값 없음)
- Devmine 스푸핑 침해 — AdaptixC2 + Cobalt Strike Beacon(`thread_indirect.exe`), 동반 Rust 백도어 "C2Looper"(신규 보강, 미검증, security.com/Zscaler)
- 전체 목록은 `iocs/watermarks-and-profiles.md` 참조 (누적)

## 파일 해시 (8)
### SHA-256
- 53e2dec3e16a0ff000a8c8c279eeeca8b4437edb8ec8462bfbd9f64ded8072d9 — beacon — Storm-0501/Embargo ransomware — verified
- 5f37b85687780c089607670040dbb3da2749b91b8adc0aa411fd6280b5fa7103 — beacon — BlackByte ransomware intrusion (ProxyShell Exchange exploitation) — verified
- 7c1f99dca8e5a7897892f9d224a6495023a2cfd2671697d229d355978c415ed2 — loader — KnowledgeDeliver/CVE-2026-5426 — verified
- 827f7178802b2e92988d7cff349648f334bc86317b0b628f4bb9264285fccf5f — beacon — Storm-0501/Embargo ransomware — verified
- caa21a8f13a0b77ff5808ad7725ff3af9b74ce5b67426c84538b8fa43820a031 — beacon — Storm-0501/Embargo ransomware — verified
- d37dc37fdcebbe0d265b8afad24198998ae8c3b2c6603a9258200ea8a1bd7b4a — beacon — Storm-0501/Embargo ransomware — verified
- de09ec092b11a1396613846f6b082e1e1ee16ea270c895ec6e4f553a13716304 — beacon — Storm-0501/Embargo ransomware — verified
- ee80f3e3ad43a283cbc83992e235e4c1b03ff3437c880be02ab1d15d92a8348a — beacon — Storm-0501/Embargo ransomware — verified

## 호스트 IOC · 행위
- SMB BEACON named pipe `\\.\pipe\UIA_PIPE_*` (UNC2628/DarkSide)
- DNS BEACON 서브도메인 패턴 `h.dns.<C2 domain>`, `ridoj4.<8자>.dns.<C2 domain>` 등 (UNC4393/BASTA)
- Beacon이 `rundll32.exe`(.dll)/`regsvr32.exe`(.ocx)로 실행됨 (Storm-0501)
- Cobalt Strike Beacon이 `thread_indirect.exe`로 위장 (Devmine 스푸핑 침해, 미검증); 동일 그룹이 Rust 백도어 "C2Looper" 병행 사용 (신규 보강, 미검증)
- GitHub Issues/Contents API를 악용한 커스텀 비콘 리스너와 동일 스테이징 서버의 Cobalt Strike Beacon (Tropic Trooper, 미검증)
- 팀서버 기본 TCP 50050 포트, 기본 spawn_to `rundll32.exe`, 기본 차단 User-Agent curl/wget (Mandiant 팀서버 아키텍처 참조 문서)
- 자세한 내용은 `iocs/watermarks-and-profiles.md` 참조

## 이번 실행 변경사항
- 신규 C2 (검증, 차단 대상): 없음
- 신규 C2 (미검증, 차단 대상 아님): 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 검토 필요 신규 추가: 없음
- 신규 JARM 후보: 없음
- 신규 워터마크: 없음 (기존 Devmine 항목에 C2Looper 백도어 보강 노트만 추가)
- 네트워크 범위 확인: 이번 실행에서 10개 도메인 신규/재확인 차단 (securelist.com, hunt.io — 처음 직접 테스트; thedfirreport.com, www.silentpush.com, research.checkpoint.com, unit42.paloaltonetworks.com, community.gurucul.com, www.recordedfuture.com, www.security.com, censys.com — 재확인). 1차 출처 접근 가능 도메인은 여전히 microsoft.com, cloud.google.com 뿐으로 재확인됨. 43번째 연속 조용한 날 (검증된 공격자 C2/캠페인 수준 신규 발견 없음, 스트릭: 2026-10-13 ~ 2026-11-29).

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
- [Google Cloud — Defining Cobalt Strike Components](https://cloud.google.com/blog/topics/threat-intelligence/defining-cobalt-strike-components) — 2021-12-10 — fetched (신규 CS 콘텐츠 없음)
- [Securelist (Kaspersky GReAT) — StrikeShark campaign](https://securelist.com/strikeshark-campaign/120326/) — ~2026-06 — blocked (ENOTFOUND, 이번 실행 첫 직접 테스트)
- [Hunt.io — Rare Watermark Links Cobalt Strike 4.10 Team Servers to Ongoing Suspicious Activity](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — N/A — blocked (ENOTFOUND, 이번 실행 첫 직접 테스트)
- [The DFIR Report — Cobalt Strike and a Pair of SOCKS Lead to LockBit Ransomware](https://thedfirreport.com/?p=41604) — N/A — blocked (ENOTFOUND, 기존 차단 재확인)
- [Silent Push — No Place to Hide: Following a Serial Ransomware Affiliate ... to The Gentlemen](https://www.silentpush.com/blog/gentlemen-ransomware/) — ~2026-02 — blocked (ENOTFOUND, 기존 차단 재확인)
- [Check Point Research — DFIR Report: The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — 2026-04-20 — blocked (ENOTFOUND, 기존 차단 재확인)
- [Unit 42 — Espionage Campaign Targets South Asian Entities](https://unit42.paloaltonetworks.com/espionage-campaign-targets-south-asian-entities/) — N/A — blocked (ENOTFOUND, 기존 차단 재확인)
- [Gurucul Community — StrikeShark: Investigating a New Campaign Delivering Cobalt Strike Through SharkLoader](https://community.gurucul.com/articles/ThreatResearch/StrikeShark-Investigating-a-New-25-6-2026) — 2026-06-25 — blocked (ENOTFOUND, 기존 차단 재확인)
- [Recorded Future — 2025 Year in Review: Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — 2025 — blocked (ENOTFOUND, 기존 차단 재확인)
- [Security.com (Symantec) — Node.js: Old Technique Makes a Comeback](https://www.security.com/blog-post/node-js-returns-ransomware) — 2026 — blocked (ENOTFOUND, 기존 차단 재확인; C2Looper 보강 정보는 검색 스니펫 기반)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/?p=778) — N/A — blocked (ENOTFOUND, 기존 차단 재확인)
