# 식탁보 요구 사양

## 식탁보 하드웨어 요구 사양

식탁보가 제공하는 기능을 활용하려면, 반드시 Windows Sandbox를 사용할 수 있는 환경이 필요합니다.

대부분의 최신 컴퓨터에서 Windows Sandbox는 큰 이상 없이 잘 작동합니다. 그러나 최신 사양을 갖추었더라도 다음의 경우에는 식탁보를 사용할 수 없습니다.

- 애플 실리콘 기반의 MacBook, iMac, MacStudio에서는 Windows를 설치하더라도 macOS와 하드웨어의 기능 제한으로 인해 식탁보를 사용할 수 없습니다.
- 식탁보를 가상 컴퓨터 위에서 실행하려는 경우, 중첩 가상화 기능을 탑재한 CPU를 쓰는 컴퓨터가 아닌 경우 식탁보를 사용할 수 없습니다.

## Windows OS 요구 사양

하드웨어 요구 사양을 충족한다면, Windows OS 요구 사양도 확인해야 합니다.

Windows Sandbox를 사용하기 위해서는 Windows 10 Pro 또는 Windows 11 Pro 이상의 운영 체제가 필요합니다.

현재 Windows 10 Home이나 Windows 11 Home을 사용하고 있을 경우, 반드시 Pro로 업그레이드해야 합니다. 업그레이드 과정에서 Pro 라이선스를 할인된 가격으로 Microsoft Store에서 구입하고, 즉시 업그레이드를 진행할 수 있습니다.

<!-- To Do: 실제 Windows 10 Home에서 Windows 10 Pro로 제자리 업그레이드가 이루어지는지 확인해보기 (2023년 12월 현재 Windows 10 Pro의 일반 소매 판매는 중단되었기 때문에 확인이 필요한 부분.) -->

- [Windows 10 Home에서 Windows 10 Pro로 업그레이드하기](https://support.microsoft.com/en-us/windows/upgrade-windows-home-to-windows-pro-ef34d520-e73f-3198-c525-d1a218cc2818#WindowsVersion=Windows_10)
- [Windows 11 Home에서 Windows 11 Pro로 업그레이드하기](https://support.microsoft.com/en-us/windows/upgrade-windows-home-to-windows-pro-ef34d520-e73f-3198-c525-d1a218cc2818#WindowsVersion=Windows_11)

### 왜 Windows Pro 버전에서만 Sandbox를 사용할 수 있나요?

Microsoft는 Windows Home Edition 판매 단가에 가상 PC를 생성하고 활용할 수 있는 기능을 제공하지 않는 것으로 제품을 설계하고 유지 보수 정책을 구성하였습니다. 식탁보가 의존하는 Windows Sandbox는 Home Edition의 판매 단가에 포함되어있지 않은 Pro용 고급 기능으로, 무료 기능이 아닌 유료 기능입니다. 따라서 Windows Sandbox를 사용하기 위해서는 반드시 Pro 버전으로 업그레이드를 진행해야 합니다.

## Windows Sandbox 설치하기

식탁보를 사용하기 위해서는 반드시 Windows Sandbox를 먼저 설치해야 합니다.

### Windows 기능 활성화

Windows Sandbox는 다음의 순서대로 설치할 수 있습니다.

1. '제어판'을 엽니다. 시작 메뉴에서 '제어판'을 검색하고 엽니다.
1. '프로그램'을 선택한 후, '프로그램 및 기능'을 클릭합니다. 또는 '프로그램 및 기능' 링크가 바로 보인다면, 곧 바로 엽니다.
1. 왼쪽 메뉴에서 'Windows 기능 켜기/끄기'를 선택합니다.
1. 나타나는 목록에서 'Windows Sandbox'를 찾아 체크하고 '확인'을 클릭합니다.
1. 컴퓨터를 다시 시작해야 한다는 메시지가 나타나면, 모든 작업을 저장하고 컴퓨터를 다시 시작합니다.

### Windows Sandbox 설치 확인

Windows Sandbox가 잘 설치되었는지 확인합니다.

1. 시작 메뉴에서 'Windows Sandbox'를 검색하고 엽니다.
1. Sandbox가 성공적으로 설치되면 새로운 데스크톱 창이 열립니다. 처음 실행할 때에는 초기화 시간이 다소 걸릴 수 있습니다.
1. 작은 창 안에 새로운 바탕 화면과 작업 표시줄이 보이면 잘 설치된 것입니다. Sandbox 창을 닫습니다.

### 다음 단계 진행하기

이제 식탁보를 설치하여 사용할 준비가 다되었습니다. 선호하는 방법으로 식탁보를 설치할 수 있습니다.

- [Microsoft Store를 통하여 설치하기](MicrosoftStore.md)
- [GitHub Release 페이지를 통하여 설치하기](GitHubReleases.md)
- [WinGet 패키지 관리자를 통하여 설치하기](WinGet.md)
