# 착착 위키

착착의 설계·의사결정 문서는 GitHub Pages 사이트에서 볼 수 있습니다.

**[착착 설계·의사결정 문서 사이트 열기](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/)**

## 의사결정 기록

서비스를 만들며 무엇을 왜 골랐는지 한 주제에 한 문서로 정리했습니다. 결정이 이어진 흐름은 [의사결정 기록 목록](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/)에 있습니다.

| 번호 | 날짜 | 결정 |
| :--- | :--- | :--- |
| 01 | 2026-11-03 | [비접속 변경 요약과 사전 설문·장소 합의를 중심으로 한 그룹 여행 계획 서비스를 주제로 정한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/01-topic-selection.html) |
| 02 | 2026-11-03 ~ 11-18 | [조율 방의 합의는 전원 동의를 원칙으로 두고, 단계별 기한과 마감 규칙으로 교착을 막는다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/02-consensus-rules.html) |
| 03 | 2026-11-12 | [백엔드는 Spring Boot 4.1과 세션 JDBC·Flyway로 구성하고 단일 서버에 불필요한 인프라를 뺀다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/03-backend-foundation.html) |
| 04 | 2026-11-12 ~ | [실시간 변경 전파는 WebSocket 대신 SSE를 쓰고, 커밋 뒤 전송과 200건 재생으로 정합성을 지킨다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/04-realtime-sse.html) |
| 05 | 2026-11 ~ | [장소 후보 등록은 외부 Google 호출을 트랜잭션 밖으로 빼고, 호출 전에 권한·한도·중복을 먼저 검사한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/05-place-register-transaction.html) |
| 06 | 2026-11 ~ | [인증·방 생성·외부 API 호출에 Bucket4j와 Caffeine 메모리 기반 호출 제한을 건다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/06-api-rate-limiting.html) |
| 07 | 2026-11 ~ | [단일 EC2와 프라이빗 RDS 위에 GitHub Actions OIDC·S3·SSM 무키 배포를 구성한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/07-deployment-architecture.html) |
| 08 | 2026-11 ~ | [운영용 Google API 키를 로컬 개발용 키와 분리하고 호출 범위·상한·알림을 건다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/08-google-api-key-separation.html) |
| 09 | 2026-11 ~ | [기능 브랜치는 dev로 squash merge하고, dev에서 main으로는 merge commit을 유지한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/09-branch-merge-strategy.html) |
| 10 | 2026-11-27 ~ 11-30 | [조율 방 외에 자유 방을 추가하되, 1인 방은 따로 두지 않고 자유 방으로 흡수한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/10-room-types.html) |
| 11 | 2026-11-30 | [E2E 테스트의 핵심 흐름은 실제 백엔드를 띄우고 외부 Google 호출만 가짜로 바꾼다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/11-e2e-test-scope.html) |
| 12 | 2026-11-18 ~ 11-29 | [화면 디자인은 흰·검 바탕에 분홍 한 색을 강조로 두고, 티켓과 메모지 시각 언어로 정리한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/12-design-direction.html) |
| 13 | 2026-11-27 | [일정 화면은 세로 시간 흐름과 전체 보기를 두고, 프론트 버전 비교와 Maps Embed를 적용한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/13-schedule-screen.html) |
| 14 | 2026-11-27 | [새 소식 화면은 활동 기록을 세 구역으로 나누고, 같은 사람의 연속 행동을 한 줄로 묶는다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/14-news-screen.html) |
| 15 | 2026-11-27 ~ 11-29 | [네 모델 교차 리뷰로 99건의 결함을 정리하고, 우선순위가 높은 6건을 주제별 PR로 먼저 고친다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/15-multi-model-cross-review.html) |
| 16 | 2026-12-01 | [Google Place Photos API 호출을 전면 제거하고, 무료 범위의 지도 링크와 한글 분류명으로 바꾼다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/16-place-photos-to-maps-link.html) |
| 17 | 2026-12-02 | [조율 방 장소 후보에 동적 응답 기한과 미응답 처리를 두고, 기한 뒤에는 최소 2명 응답자 과반수로 확정한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/17-place-voting-deadline-and-majority.html) |
| 18 | 2026-12-02 | [최종 통합 QA에서 찾은 수정 사항은 한 번에 올리지 않고 도메인별 10개 PR로 나눠 검증·반영한다](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/decisions/18-final-qa-and-pr-splitting.html) |

## 아키텍처 결정 기록(ADR)

- [0001 방 활동 내역을 여러 도메인이 공유하는 영속 기록으로 관리](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/adr/0001-room-activity-history.html)
- [0002 방 종류를 방의 속성 하나로 두고, 조율 없는 방은 PLANNING 상태에 고정](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/adr/0002-room-types.html)

## 명세와 학습 가이드

- [방 활동 내역 공통 기록 명세](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/specs/room-activity-history.html)
- [방 초대 미리보기 및 합류 API 명세](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/specs/room-invite-apis.html)
- [방 목록 및 상세 조회 API 명세](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/specs/room-read-apis.html)
- [착착 백엔드 코드 학습 가이드](https://prgrms-be-devcourse.github.io/NBE12-14-final-piegeon/guides/backend-study-guide.html)

## 트러블슈팅

- [[실시간 소식(SSE)마다 불어나는 재조회 줄이기|트러블슈팅:-실시간-소식(SSE)마다-불어나는-재조회-줄이기]]

## 성능 개선

- [[변경 기록 5만 건 환경의 여행방 요약 API 응답 지연 49.1% 단축 (p95 4.53s → 2.31s)|성능-개선:-변경-기록-5만-건-환경에서-요약-API-응답-지연-49.1%-단축-및-처리량-80.2%-개선]]
