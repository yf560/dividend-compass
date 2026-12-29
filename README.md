**한국어** · [English](README.en.md)

# 배당나침반

**올해 배당금으로 여행 경비를 모으려면 얼마가 더 필요할까?**

![내 자산에서 배당 구성 가이드로 이동해 연간 목표 범위를 조절하는 세 화면](docs/showcase/flow-ko.png)

내 자산에서 올해 받은 배당금을 확인하고, 구성 가이드에서 여행 예산에 맞는 금액대를 살펴봅니다. 예를 들어 연간 100만~150만 원을 선택해도 내 자산의 연간 목표는 그대로입니다. 여러 계획을 비교하는 동안 기존 목표를 유지할 수 있습니다.

[팀 데모 열기](https://jyleo2k2.github.io/dividend-compass/) · [기획 보고서](docs/dividend-compass.md) · [결정 기록 5건](docs/adr/README.md) · [시연 점검표](docs/verification.md)

## 직접 확인할 세 가지

| 질문 | 데모에서 해 볼 일 | 결정 기록 |
| --- | --- | --- |
| 예산이 아직 정확하지 않다면? | 배당나침반 → 구성 가이드에서 두 손잡이로 금액대를 좁힙니다. | [범위 선택](docs/adr/0002-target-range.md) |
| 이번 달 배당을 모두 쓸 수 있을까? | 내 자산의 받은 금액과 받을 예정인 금액을 재투자 설정의 예시와 비교합니다. | [입금 상태](docs/adr/0004-cash-availability.md) |
| 크루에 들어가면 내 구성도 공개될까? | 크루 대화와 멤버의 공개 포트폴리오가 어디에서 열리는지 비교합니다. | [공개 범위](docs/adr/0005-crew-consent.md) |

## 프로젝트와 기여 범위

iM증권 디지털솔루션 2팀의 [공동 프로토타입](https://github.com/jyleo2k2/dividend-compass)을 포크했습니다. 김병조는 배당나침반의 주요 구조와 화면 흐름을 맡고 개인 최종보고서를 작성했습니다. [화면 구현 이력](https://github.com/yf560/dividend-compass/commits/main/index.html)은 원본 기여자별로 확인할 수 있습니다.

저장소의 ZIP을 내려받아 압축을 풀고 [index.html](index.html)을 브라우저에서 엽니다. 계좌와 금액은 시연용 예시입니다. 저장 안내가 뜨더라도 실제 주문이나 계좌 변경은 일어나지 않습니다.
