# 업무 사례 정리 — LIMS 유지보수·고도화

제약·바이오 시험연구기관용 LIMS(실험실 정보관리 시스템)를 유지보수하고 구조를 개선하며 한 일을 정리한 저장소입니다.
회사 소스와 고객사 정보는 업무상 비밀이라 올리지 않았습니다. 고객사·내부 시스템 이름과 식별자는 일반 용어로 바꿨고, 코드 대신 문제·판단·조치·결과를 적었습니다.

## 담당

- 시험연구기관 LIMS 주 개발자로 개발·운영
- 고객 요청 처리, 운영 결함 조치, 배포(회차 릴리즈) 관리
- 레거시 구조 개선(도메인 모델 정리, 다중 고객사 모듈화)
- 개발 자동화(Claude Code 하네스, 무인 야간 개발, 매시 통합 빌드)

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 백엔드 | Java 8/21, Spring, MyBatis, Maven 멀티모듈 |
| 화면 | JSP, jQuery, AUIGrid, SpreadJS |
| DB | Oracle, MS SQL |
| 형상·빌드 | Git(Gitea), SVN 이관, Jenkins |
| 자동화 | Claude Code(훅·스킬·서브에이전트), Python, Node.js |

## 사례

| # | 주제 | 키워드 |
|---|---|---|
| 1 | [이식 브랜치 폐지와 회차 릴리즈 전환](cases/01-release-flow.md) | Git 브랜치 전략, 배포 |
| 2 | [단일 고객 LIMS를 다중 고객사 구조로](cases/02-multi-customer-core.md) | 아키텍처, 멀티모듈 |
| 3 | [공유 저장 모듈(core-store) 분리](cases/03-shared-store-module.md) | 리팩토링, 포트/어댑터 |
| 4 | [입력 길이 상한을 DB 메타데이터에서 읽기](cases/04-column-length-registry.md) | 설계, 중복 제거 |
| 5 | [인증 우회 경로 점검과 보완 절차](cases/05-unauth-endpoint-audit.md) | 보안, 실측 검증 |
| 6 | [구조 부채를 꾸준히 줄이는 운영 규칙](cases/06-tech-debt-operating-rules.md) | 래칫, 동등성 테스트 |
| 7 | [AI 에이전트 기반 개발 자동화](cases/07-ai-dev-automation.md) | Claude Code, CI |
| 8 | [품질 래칫: 나빠지지 않게 막고, 좋아지면 기준선을 내린다](cases/08-quality-ratchet.md) | 아키텍처 테스트, 코드 품질 지표 |
| 9 | [외부 시스템과의 DB 결합을 포트로 바꾸기](cases/09-external-system-port.md) | 포트/어댑터, 동등성 검증 |
| 10 | [골든 테스트로 거대 클래스 나누기](cases/10-golden-test-decomposition.md) | 골든 테스트, 리팩토링 |
| 11 | [복제 화면 3벌 수렴](cases/11-clone-screen-convergence.md) | 중복 제거, 동등성 검증 |
| 12 | [빌드·검증 시간 단축](cases/12-build-verify-time.md) | 캐시, 컴파일 데몬, 동등성 검증 |
