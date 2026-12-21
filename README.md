<div align="center">

![SpecForge Banner](./docs/assets/banner.svg)

# SpecForge

**명세 분해 · 적대적 Pytest · 서브프로세스 자가 치유 · AST 변이 테스트 · Big-O 프로파일링 자율 멀티 에이전트 팩토리**  
*Autonomous 7-Role Multi-Agent Python Software Factory with Self-Healing & Mutation Testing*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white) ![Agents](https://img.shields.io/badge/Agents-7_Specialized_Roles-7C3AED?style=flat-square) ![Quality](https://img.shields.io/badge/Quality-AST_Mutation_%26_Big--O-059669?style=flat-square) [![CI](https://github.com/ll7098ll/specforge/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ll7098ll/specforge/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-8B5CF6?style=flat-square)](./LICENSE)

[✨ 핵심 기능](#-핵심-기능) · [🔄 아키텍처](#-아키텍처-및-워크플로) · [🚀 빠른 시작](#-빠른-시작-및-실행-방법) · [📁 프로젝트 구조](#-프로젝트-구조)

</div>

---

## ✨ 핵심 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f1.svg" width="32" align="left" hspace="10" alt="7역할 자율 멀티 에이전트 파이프라인" />
      <strong>7역할 자율 멀티 에이전트 파이프라인</strong><br/><br/>
      요구사항을 형식 명세(<code>SpecContract</code>)로 분해하고 설계·구현·검증·리팩터링을 전담 에이전트가 협업 수행합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f2.svg" width="32" align="left" hspace="10" alt="적대적 Pytest &amp; 서브프로세스 자가 치유" />
      <strong>적대적 Pytest &amp; 서브프로세스 자가 치유</strong><br/><br/>
      경계값·예외를 집요하게 공격하는 테스트를 생성하고, 격리된 서브프로세스 실행 로그를 분석해 코드를 자가 수복합니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f3.svg" width="32" align="left" hspace="10" alt="AST 기반 변이 테스트 (Mutation Testing)" />
      <strong>AST 기반 변이 테스트 (Mutation Testing)</strong><br/><br/>
      소스 코드 AST에 의도적 결함을 주입해 테스트 스위트의 실제 결함 탐지력(Mutation Score)을 정량 검증합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f4.svg" width="32" align="left" hspace="10" alt="실증적 Big-O 시간 복잡도 프로파일러" />
      <strong>실증적 Big-O 시간 복잡도 프로파일러</strong><br/><br/>
      입력 크기 증가에 따른 실제 실행 시간을 계측해 알고리즘이 명세된 성능 예산을 충족하는지 자동 검증합니다.
    </td>
  </tr>
</table>

---

## 🔄 아키텍처 및 워크플로

<div align="center">

![SpecForge Architecture & Workflow](./docs/assets/architecture.svg)

</div>

---

## 🧩 에이전트 파이프라인 상세

```
[1. ARCHITECT] ──(SpecContract & Invariants)──▶ [2. QA AGENT]
      │                                               │
      ▼                                      (Adversarial Suite)
[3. CODER AGENT] ───(Candidate Code / Diff)───▶ [4. SANDBOX]
      ▲                                               │
      │                                     (AST + Subprocess Run)
      └────(Repair Directives & Root Cause)─── [5. REVIEWER]
                                                      │
                                              (100% Pass Verified)
                                                      ▼
[2. QA AGENT] ◀──(Survived Mutants)── [6. AST MUTATOR] ──▶ [7. BIG-O PROFILER]
 (Killer Tests)                                             (tracemalloc & α)
```

---

## 🧪 내장 엔지니어링 미션 (4종)

| Mission ID | 주제 | Self-Healing | AST Mutation Hardening | Big-O Speedup ($N=800$) |
| :--- | :--- | :---: | :---: | :---: |
| `token_bucket_limiter` | 분산 API 토큰 버킷 레이트 리미터 | 3 Iters | `75.0% → 100.0%` (8 Mutants) | `O(N)` (`3.2x` vs Naive $O(N^2)$) |
| `dependency_toposort` | 마이크로서비스 빌드 DAG 웨이브 플래너 | 3 Iters | `80.0% → 100.0%` (5 Mutants) | `O(V + E log V)` (`14.6x` vs $O(V^2)$) |
| `circuit_breaker_fsm` | 결제 게이트웨이 서킷 브레이커 FSM | 3 Iters | `87.5% → 100.0%` (8 Mutants) | `O(N)` (`5.8x` vs Naive $O(N^2)$) |
| `financial_ledger_reconcile` | 다중 통화 원장(Ledger) 정밀 정산 | 2 Iters | `50.0% → 100.0%` (4 Mutants) | `O(N + K log K)` (`19.4x` vs $O(K\cdot N)$) |

---

## 🚀 빠른 시작 및 실행 방법

외부 의존성 없이 Python 3.10+ 표준 라이브러리만으로 실행됩니다.

```bash
# 1. 전체 유닛·통합 테스트 실행 (Self-Healing + AST Mutation + Big-O Profiler)
python3 -m unittest discover -s tests -v

# 2. 터미널 TUI로 단일 미션 3-Phase 파이프라인 실행
python3 -m specforge.cli --mission token_bucket_limiter

# 3. 4개 미션 전체 연속 실행
python3 -m specforge.cli --all

# 4. 로컬 API 및 웹 워크벤치 서버 실행 (http://127.0.0.1:8765)
python3 -m specforge.server

# (선택) CLI 엔트리포인트 설치 후 실행
pip install -e .
specforge --all
specforge-server
```

---

## 📁 프로젝트 구조

```text
specforge/
├── pyproject.toml              # 패키지 메타데이터 및 CLI 엔트리포인트 (specforge, specforge-server)
├── README.md
├── LICENSE
├── .github/workflows/ci.yml    # Python 3.11/3.12 자동 테스트 및 TUI 스모크 체크 CI
├── docs/assets/                # 배너, 아키텍처 다이어그램, 기능 아이콘
├── specforge/
│   ├── __init__.py
│   ├── cli.py                  # CLI 실행 진입점
│   ├── agents.py               # 명세 분해 · 구현 · 테스트 멀티 에이전트
│   ├── orchestrator.py         # 자가 치유(Self-Healing) 루프 오케스트레이터
│   ├── sandbox.py              # 격리된 서브프로세스 검증 샌드박스
│   ├── mutator.py              # AST 변이 테스트(Mutation Testing) 엔진
│   ├── profiler.py             # 경험적 시간 복잡도(Big-O) 프로파일러
│   ├── models.py               # 데이터 및 리포트 모델
│   └── server.py               # 실행 결과 웹 대시보드 서버
└── tests/
    └── test_specforge.py       # 단위·통합 검증 테스트 (8건)
```

---

## 📄 라이선스

이 프로젝트는 [MIT License](./LICENSE)에 따라 배포됩니다.
