# Cobalt Strike Snapshot — 2026-12-26 UTC

## 수집 상태
- 페치 성공: [Microsoft Security Insider: Manatee Tempest](https://www.microsoft.com/en-us/security/security-insider/manatee-tempest)
- 페치 차단: research.checkpoint.com, thedfirreport.com, unit42.paloaltonetworks.com, recordedfuture.com, hunt.io, silentpush.com (모두 ENOTFOUND로 확인; 기존 known-blocked 목록과 대부분 일치하며 recordedfuture.com·thedfirreport.com·unit42.paloaltonetworks.com·silentpush.com도 이번 실행에서 재확인됨)
- 검증: 6 / 미검증: 6 / 검토 필요: 53 (전일 대비 변동 없음)

## 최근 캠페인 (최근 60일)

이번 실행에서 60일 이내 신규 캠페인 확인 없음. 검색 결과는 대부분 기존에 기록된 캠페인의 재보도이거나 핵심 출처 페치가 차단되어 교차검증에 그쳤음:

### The Gentlemen RaaS (추가 교차검증만, 분류 변경 없음) — LockBit/Black Basta/Qilin 계열 제휴자
- 대상: 다수 산업, Check Point 기준 누적 피해자 320명 이상
- 초기 침투: CountLoader → Cobalt Strike 체인 (워터마크 1473793097/1357776117, 기존 기록)
- Cobalt Strike 역할: 로더 → 비콘 → 랜섬웨어 배포 전 단계
- 관측 시점: 2026 (정확한 월 미상)
- 출처: Silent Push(기존), Check Point Research "DFIR Report: The Gentlemen" — ⚠️ 미검증 (research.checkpoint.com 접속 차단, 검색 스니펫만). Check Point 스니펫이 기존 unverified-ips.txt의 91.107.247[.]163을 Cobalt Strike C2로 독립 재확인 — 2개 출처가 일치하지만 둘 다 1차 소스 페치 실패 상태라 승격하지 않음

### Fake KeePass → ESXi 랜섬웨어, Black Basta 연계 IAB (신규 언급, 분류 변경 없음)
- 대상: 불상 (WithSecure 리서치)
- 초기 침투: 가짜 KeePass 패스워드 매니저 트로이목마
- Cobalt Strike 역할: 비콘 워터마크가 Black Basta와 협업 이력이 있는 것으로 추정되는 IAB(Initial Access Broker)에 연결됨
- 관측 시점: 불상
- 출처: WithSecure 리서치, BleepingComputer 재보도 — ⚠️ 미검증 (bleepingcomputer.com 기존 차단 목록, 페치 시도 안 함). 구체적 워터마크 숫자·IP·도메인·해시 미공개 — 귀속 맥락으로만 기록

### Manatee Tempest (=DEV-0243, =EvilCorp) — 기존 기록에 세부사항 추가 (verified)
- 신규 IOC 없음. Microsoft Security Insider 프로필 페치 성공(이번 실행)으로 기존 DEV-0243 기록에 페이로드 이력 보강: WastedLocker(Mustard Tempest 제휴 초기) → PhoenixLocker·Macaw(자체 개발) → LockBit 2.0(2021-11~). Cobalt Strike 역할은 "커스텀 로더 공급"으로 재확인. IP/도메인/워터마크 수치/해시 없음.

업계 배경(IOC 아님): eSecurityPlanet 보도에 따르면 Fortra가 2026년 12월 사이버공격 이후 모든 현행 Cobalt Strike 라이선스 키를 폐기했다는 보도가 있었음(출처 페치 안 함, 차단 목록 외 도메인이나 이번 실행 범위에서 fetch하지 않음) — 크랙판 유통과는 별개로 정식 라이선스 키 관리 이슈이며 본 트래커의 IOC와 무관.

## 공격자 C2 팀서버 (차단 대상) (6)
- 108.61.242.65 — 기존 기록 (verified)
- 109.206.243.59 — 기존 기록 (verified)
- 146.70.78.43 — 기존 기록 (verified)
- 45.150.108.213 — 기존 기록 (verified)
- 87.120.254.39 — 기존 기록 (verified)
- 92.204.160.240 — 기존 기록 (verified)

변경 없음. 전체 목록 및 귀속 근거는 `iocs/ips.txt`, `iocs/needs-review.txt`, `iocs/watermarks-and-profiles.md` 참조.

## 검토 필요 — 스캐너 탐지만 된 팀서버 (차단 금지) (53)
변경 없음. 전체 목록은 `iocs/needs-review.txt` 참조.

## JARM 헌팅 신호 (차단 용도 아님)
변경 없음 (3개). 이번 실행 검색에서도 동일한 3개 후보값(기본 팀서버 JARM 변종 2종 + socat/iptables 리다이렉트 변종 1종)만 재확인됨 — 신규 값 없음. 전체 목록은 `iocs/jarm.txt` 참조.

## 워터마크 · 맬리어블 프로파일
- 워터마크 0 — 크랙판 공통값, 차단 신호 아님 (기존 기록, 변경 없음).
- 이번 실행 추가: Manatee Tempest 페이로드 이력 보강(위 참조), The Gentlemen 91.107.247[.]163 교차검증 메모, Black Basta 연계 IAB 워터마크 맥락 메모. 전체 내용은 `iocs/watermarks-and-profiles.md` 참조.

## 파일 해시 (8)
### SHA-256
변경 없음. 전체 목록은 `iocs/sha256.txt` 참조.

## 호스트 IOC · 행위
이번 실행에서 신규 항목 없음.

## 이번 실행 변경사항
- 신규 C2: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 분류 변경: 없음
- 신규 검증 콘텐츠(IOC 아님): Manatee Tempest 페이로드 이력(WastedLocker/PhoenixLocker/Macaw) — `iocs/watermarks-and-profiles.md`에 추가
- 67번째 연속 조용한 날 (차단 대상 IOC 기준; streak: 2026-10-13 ~ 2026-12-26, 2026-12-23은 스케줄 미실행)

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
- [Microsoft Security Insider: Manatee Tempest](https://www.microsoft.com/en-us/security/security-insider/manatee-tempest) — 2024-01-25 (page date) — fetched
- [Check Point Research: DFIR Report — The Gentlemen](https://research.checkpoint.com/2026/dfir-report-the-gentlemen/) — 2026 — blocked (ENOTFOUND)
- [Silent Push: No Place to Hide — The Gentlemen](https://www.silentpush.com/blog/gentlemen-ransomware/) — 2026-02 — blocked (ENOTFOUND, 재확인)
- [The DFIR Report: Cobalt Strike and a Pair of SOCKS Lead to LockBit Ransomware](https://thedfirreport.com/?p=41604) — 미상 — blocked (ENOTFOUND)
- [The DFIR Report: Lunar Spider](https://thedfirreport.com/?p=48447) — 미상 — blocked (ENOTFOUND, 재확인)
- [Unit42: Attackers Exploit Public Cobalt Strike Profiles](https://unit42.paloaltonetworks.com/attackers-exploit-public-cobalt-strike-profiles/) — 미상 — blocked (ENOTFOUND, 재확인)
- [Unit42: Cobalt Strike Team Server](https://unit42.paloaltonetworks.com/cobalt-strike-team-server/) — 미상 — blocked (ENOTFOUND, 재확인)
- [Recorded Future: 2025 Year in Review — Malicious Infrastructure](https://www.recordedfuture.com/research/2025-year-in-review-malicious-infrastructure) — 2025 — blocked (ENOTFOUND, 재확인)
- [Hunt.io: Rare Watermark Links Cobalt Strike Team Servers to Ongoing Suspicious Activity](https://hunt.io/blog/rare-watermark-links-cobalt-strike-team-servers-to-ongoing-suspicious-activity) — 미상 — blocked (ENOTFOUND, 재확인)
- WithSecure (via BleepingComputer) fake KeePass / ESXi ransomware — bleepingcomputer.com — not attempted (기존 차단 목록)
- eSecurityPlanet: Fortra Revokes All Cobalt Strike License Keys — 2026-12 — not fetched (검색 스니펫만, 본 실행 범위 외 도메인)
