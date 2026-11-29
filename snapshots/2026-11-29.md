# Cobalt Strike Snapshot — 2026-11-29 UTC

## 수집 상태
- 페치 성공: cloud.google.com/blog/topics/threat-intelligence (신규 CS 콘텐츠 없음); www.microsoft.com/en-us/security/blog/?s=cobalt+strike (신규 CS 콘텐츠 없음, 2021년 Solorigate/TEARDROP가 여전히 최상단)
- 페치 차단: community.gurucul.com, www.technadu.com, cybersecuritynews.com, gurucul.com, gbhackers.com, censys.com (6개 모두 ENOTFOUND, 5개는 이번 실행 신규 확인 — cybersecuritynews.com은 기존 알려진 차단 목록에 이미 포함)
- 검증: 누적 변경 없음 / 미검증: 신규 워터마크 1건 (Tropic Trooper "520") / 검토 필요: 53건 (2건 추가)

## 최근 캠페인 (최근 60일)

캠페인 수준의 전적으로 새로운 보고는 이번 실행에서도 없음 (42일 연속 조용한 날, 스트릭: 2026-10-13 ~ 2026-11-28). 6개 필수 검색 쿼리는 모두 기존에 기록된 캠페인/IOC만 재노출함 (The Gentlemen/CountLoader, SNOWLIGHT/GoCobaltStrike, StrikeShark/SharkLoader, Nitrogen, Aur0ra, Storm-0501/Embargo).

이번 실행에서 처음 접근을 시도한 Tropic Trooper(일명 APT23/KeyBoy) 관련 2차 출처들(community.gurucul.com, gurucul.com, technadu.com, gbhackers.com)이 모두 신규로 차단 확인됨 — 원문(Zscaler ThreatLabz, 2026-04-22, zscaler.com은 2026-11-27에 이미 차단 확인됨) 역시 접근 불가. 검색 스니펫에 따르면 Tropic Trooper가 AdaptixC2 Beacon + GitHub 기반 커스텀 리스너로 전환했으며, 동일 스테이징 서버에서 워터마크 **520**을 가진 Cobalt Strike Beacon과 EntryShell 백도어가 함께 발견됨 — 구체적 C2 IP/도메인/해시는 스니펫에 공개되지 않았고, 보고서 날짜(2026-04-22)가 60일 기준을 초과하여 이 섹션에는 등재하지 않음 (워터마크 섹션에 신규 기록).

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242[.]65 — KnowledgeDeliver/CVE-2026-5426 또는 BlackByte 관련 검증된 캠페인 C2 — verified
- 109.206.243[.]59 — 상동 — verified
- 146.70.78[.]43 — 상동 — verified
- 45.150.108[.]213 — 상동 — verified
- 87.120.254[.]39 — 상동 — verified
- 92.204.160[.]240 — 상동 — verified

(도메인 없음)

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
- 신규 2건 추가: 104.194.10[.]206, 195.123.241[.]147 — ANY.RUN malware-trends 피드가 "Cobalt Strike"로 태깅, 마지막 관측 2026-03-20, 캠페인/공격자 귀속 없음 — 스캐너/피드 분류만, 차단 금지. 나머지 51건은 변경 없음. 상세는 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님) (3)
- 변경 없음. `07d14d16d21d21d00042d41d00041de5fb3038104f457d92ba02e9311512c2`, `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1`, `2ad2ad16d2ad2ad00042d42d00042ddb04deffa1705e2edc44cae1ed24a4da` — 모두 일반 헌팅 신호, 캠페인 특정 아님.

## 워터마크 · 맬리어블 프로파일
- **0 / 1** — 크랙판 공통값, 차단 신호 아님 (LOW SIGNAL)
- **100000000 / 666666666 / 987654321 / 678358251 / 688983459** — 크랙판/공유 클러스터 값, 개별 캠페인 귀속 없음 또는 약한 귀속, 차단 신호로 사용 금지.
- **1473793097 / 1357776117** — "The Gentlemen"/CountLoader 체인 특정 값 (미검증, Silent Push)
- **BeudtKgqnlm0Ruvf+VYxuw==** — APT24 특정 워터마크 해시 (검증됨, Mandiant)
- **666** — Storm-0501 고유 변조 워터마크 (검증됨, Microsoft, 2024-09-26)
- **520 (신규, 미검증)** — Tropic Trooper(APT23/KeyBoy) 고유 워터마크로 보도됨 (Zscaler ThreatLabz, 2026-04-22, 원문·2차 출처 모두 접근 차단, 검색 스니펫만). AdaptixC2 + Cobalt Strike Beacon 체인에서 발견, 공유/크랙판 값이 아닌 행위자 특정 값으로 보도 — 추가 확인 전까지는 참고 피벗.
- Manatee Tempest/EvilCorp — Cobalt Strike 로더 공급자 역할 (검증됨, Microsoft, IOC 값 없음)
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
- Cobalt Strike Beacon이 `thread_indirect.exe`로 위장 (Devmine 스푸핑 침해, 미검증)
- GitHub Issues/Contents API를 악용한 커스텀 비콘 리스너와 동일 스테이징 서버의 Cobalt Strike Beacon (Tropic Trooper, 미검증)
- 팀서버 기본 TCP 50050 포트, 기본 spawn_to `rundll32.exe`, 기본 차단 User-Agent curl/wget (Mandiant 팀서버 아키텍처 참조 문서)
- 자세한 내용은 `iocs/watermarks-and-profiles.md` 참조

## 이번 실행 변경사항
- 신규 C2 (검증, 차단 대상): 없음
- 신규 C2 (미검증, 차단 대상 아님): 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 검토 필요 신규 추가: 2건 (104.194.10.206, 195.123.241.147 — ANY.RUN malware-trends 피드, 스캐너 분류만)
- 신규 JARM 후보: 없음
- 신규 워터마크: 1건 추가 (520 — Tropic Trooper/APT23/KeyBoy, 미검증, IOC 값 없음)
- 네트워크 범위 확인: 이번 실행에서 신규 차단 확인된 도메인 5개 (community.gurucul.com, technadu.com, gurucul.com, gbhackers.com, censys.com). 1차 출처 접근 가능 도메인은 여전히 microsoft.com, cloud.google.com 뿐으로 재확인됨. 42번째 연속 조용한 날 (검증된 공격자 C2/캠페인 수준 신규 발견 없음, 스트릭: 2026-10-13 ~ 2026-11-28).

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
- [Google Cloud — Threat Intelligence Blog index](https://cloud.google.com/blog/topics/threat-intelligence) — 2026 — fetched (신규 CS 콘텐츠 없음)
- [Microsoft Security Blog — "cobalt strike" search](https://www.microsoft.com/en-us/security/blog/?s=cobalt+strike) — N/A — fetched (신규 CS 콘텐츠 없음, 2021년 글이 최상단)
- [Zscaler ThreatLabz — Tropic Trooper Pivots to AdaptixC2 and Custom Beacon Listener](https://www.zscaler.com/blogs/security-research/tropic-trooper-pivots-adaptixc2-and-custom-beacon-listener) — 2026-04-22 — blocked (search-snippet only, zscaler.com 기존 차단)
- [Gurucul — Tropic Trooper Pivots to AdaptixC2 and Custom Beacon Listener](https://community.gurucul.com/articles/ThreatResearch/Tropic-Trooper-Pivots-to-AdaptixC2-and-24-4-2026) — 2026-04 — blocked (ENOTFOUND, 신규 확인)
- [Technadu — Suspected Belarusian State Nexus Actors Target Ukraine with New Cobalt Strike Cyberespionage Campaign](https://www.technadu.com/?p=627880) — N/A — blocked (ENOTFOUND, 신규 확인)
- [GBHackers — Tropic Trooper Uses Custom Beacon](https://gbhackers.com/tropic-trooper-uses-custom-beacon/amp/) — N/A — blocked (ENOTFOUND, 기존 차단 재확인)
- [Censys — Recap of a Suspicious Surge in Cobalt Strike](https://censys.com/?p=778) — N/A — blocked (ENOTFOUND, 신규 확인)
- [ANY.RUN — Cobalt Strike malware trends](https://any.run/malware-trends/CobaltStrike) — 2026-03-20 (last seen) — search-snippet only (not fetched this run)
