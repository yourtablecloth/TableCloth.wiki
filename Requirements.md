# 식탁보 요구 사양

## 식탁보 하드웨어 요구 사양

식탁보가 제공하는 기능을 활용하려면, 반드시 Windows Sandbox를 사용할 수 있는 환경이 필요합니다.

대부분의 최신 컴퓨터에서 Windows Sandbox는 큰 이상 없이 잘 작동합니다. 그러나 최신 사양을 갖추었더라도 다음의 경우에는 식탁보를 사용할 수 없습니다.

- 애플 실리콘 기반의 MacBook, iMac, MacStudio에서는 Windows를 설치하더라도 macOS와 하드웨어의 기능 제한으로 인해 식탁보를 사용할 수 없습니다.
- 식탁보를 가상 컴퓨터 위에서 실행하려는 경우, 중첩 가상화 기능을 탑재한 CPU를 쓰는 컴퓨터가 아닌 경우 식탁보를 사용할 수 없습니다.

## Windows OS 요구 사양

하드웨어 요구 사양을 충족한다면, Windows OS 요구 사양도 확인해야 합니다. Windows Sandbox를 사용하기 위해서는 Windows 10 Pro 또는 Windows 11 Pro 이상의 운영 체제가 필요합니다.

지금 사용 중인 Windows OS의 버전을 확인하려면 [식탁보 설치 방법](Installation) 문서를 확인하세요.

### 왜 Windows Pro 버전에서만 Sandbox를 사용할 수 있나요?

Microsoft는 Windows Home Edition 판매 단가에 가상 PC를 생성하고 활용할 수 있는 기능을 제공하지 않는 것으로 제품을 설계하고 유지 보수 정책을 구성하였습니다. 식탁보가 의존하는 Windows Sandbox는 Home Edition의 판매 단가에 포함되어있지 않은 Pro용 고급 기능으로, 무료 기능이 아닌 유료 기능입니다. 따라서 Windows Sandbox를 사용하기 위해서는 반드시 Pro 버전으로 업그레이드를 진행해야 합니다.
