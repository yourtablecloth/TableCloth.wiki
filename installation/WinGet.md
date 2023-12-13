# Windows 패키지 관리자를 통한 설치

> 주의: 이 문서의 내용은 컴퓨터 사용 경험이 많지 않은 사용자에게 어려울 수 있습니다. 컴퓨터와 Windows OS 사용 경험이 많지 않다면, Microsoft Store를 통하여 소프트웨어를 설치하는 것을 추천합니다. Microsoft Store를 이용한 식탁보 설치 방법은 [Microsoft Store를 통한 식탁보 설치](MicrosoftStore.md) 문서를 참고해주세요.

## 소개

식탁보를 Windows 패키지 관리자를 통하여 설치할 수 있습니다. Windows 패키지 관리자를 통하여 배포되는 버전은 최신 버전으로, Microsoft Store로 출시되는 버전보다 풍부한 기능을 제공합니다. 어느 정도 테스트를 거쳐 출시하는 버전이지만, 예기치 않은 문제가 발생할 수 있습니다. 문제가 발생할 경우, 문제가 어떻게 발생하는지 자세한 현상을 이슈 제보를 통하여 보고해주셔야 문제를 수정하여 출시할 수 있습니다.

## WinGet 설치 확인

1. 현재 사용 중인 Windows OS의 버전이 최신 버전의 Windows 10 또는 Windows 11으로 업그레이드한 상태인지 확인합니다.
1. [App Installer 패키지](https://www.microsoft.com/p/app-installer/9nblggh4nns1)가 최신 버전으로 설치되어있는지 확인합니다.
1. 선호하는 터미널 앱을 실행한 후, `winget --version`을 입력하여 WinGet이 설치되어 있는지 확인합니다.

## 식탁보 설치

1. 식탁보를 Windows 패키지 관리자를 통하여 설치하려면 다음 명령어를 입력합니다.
   ```powershell
   winget install -e --id TableClothProject.TableCloth
   ```
1. 식탁보 설치가 완료되면, 시작 메뉴에서 '식탁보' 아이콘을 찾아서 실행할 수 있습니다.
