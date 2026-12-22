# AI 협업 시스템 설계·구현

[포트폴리오 홈](../../README.md)

AI에게 일을 맡길 때 필요한 세 가지를 나눠 설계했습니다. **누가 실행하는지, 어떤 기준으로 일하는지, 요청과 결과를 어디로 전달하는지**입니다.

| 프로젝트 | 해결한 문제 | 구현·확인 범위 |
| --- | --- | --- |
| [HerWorkerConnect](her-worker-connect.md) | Hermes에서 조정·구현·검토·운영·조사를 어떤 에이전트에 맡길지 | 5개 역할별 프로파일, 공통·개별 스킬, 실행 권한을 나눈 설정 템플릿 |
| [SkillStack](skill-stack.md) | ChatGPT에서 반복 업무에 쓰는 스킬·규칙·예약을 어떻게 관리할지 | 업무 방법과 전문 자료를 실행 자산에서 분리하고, 등록 릴리스와 예약 설정을 Git으로 버전 관리 |
| [SlackMsgHelper-Hermes](slack-helper.md) | 일반 ChatGPT 채팅에서 요청한 일을 로컬 Hermes에 어떻게 넘기고 결과를 받을지 | Windows 중계 프로그램을 통해 요청 수신, 로컬 실행, 원래 Slack 스레드에 회신하는 경로 확인 |

[PJ-WBS: 설계 승인과 변경 검증을 구분하는 방법](../pj-wbs/README.md)
