# SlackMsgHelper-Hermes | 일반 ChatGPT 채팅과 로컬 Hermes를 Slack으로 연결

[AI 협업 시스템](README.md) · [포트폴리오 홈](../../README.md)

일반 ChatGPT 채팅에서 구상한 일을 로컬 작업공간의 Hermes에 맡기려면, 요청을 다른 앱에 다시 복사하고 결과를 찾는 일이 반복됩니다. 이를 줄이기 위해 Slack을 전달 통로로 쓰고 Windows에서 실행되는 중계 프로그램을 만들었습니다.

## 요청이 이동하는 경로

```text
일반 ChatGPT 채팅에서 맡길 작업 결정
    → Slack의 작업 인계 메시지(HANDOFF)
    → Windows 중계 프로그램이 인계를 수신
    → 로컬 Hermes CLI에서 실행
    → Hermes Bot이 원래 Slack 스레드에 결과 회신
```

중계 프로그램은 별도의 대화 에이전트가 아닙니다. 확인된 인계 메시지만 실행에 넘기고, Hermes가 올린 결과 메시지는 다시 작업으로 받지 않도록 분리했습니다. 원래 Slack 스레드에 회신하기 때문에 어떤 요청의 결과인지 대화에서 바로 찾을 수 있습니다.

## 제어 흐름도와 관계도

![명시적으로 인계된 요청만 데몬을 통해 로컬 Hermes가 실행하고 원래 Slack 스레드에 회신하는 흐름](assets/slack-helper-control.svg)

![ChatGPT, Slack 스레드, Helper 데몬, Hermes CLI의 구성과 연결](assets/slack-helper-relationship.svg)

## Windows에서 확인한 동작

프로젝트의 실행 기록 기준으로 **인계 수신 → 로컬 Hermes 실행 → 같은 Slack 스레드에 한 번 회신**하는 흐름을 실제 Windows PC에서 확인했습니다. 프로그램 창을 닫는 것과 데몬을 중단하는 것을 분리했으며, 중단 시에는 중계 프로그램이 시작한 프로세스만 종료하도록 만들었습니다.

이 방식은 일반 ChatGPT 채팅 전체를 자동 감시하거나 Slack 대화를 ChatGPT로 자동 복사하는 방식이 아닙니다. 사용자가 맡긴 작업의 인계 한 건을 중계합니다.
