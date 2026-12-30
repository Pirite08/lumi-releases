<div align="center">

# 루미 커서 (Lumi) · Windows용 고양이 마우스 커서

천천히 움직이면 걷고, 빠르게 움직이면 달려요. 파일을 끌 때는 두 앞발로 꼭 붙잡습니다.

**[Windows 설치 프로그램 받기](https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Setup.exe)**　·　[포터블 ZIP 받기](https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Portable.zip)　·　[버전별 변경 사항](https://github.com/Pirite08/lumi-releases/releases)

[루미 커서 공식 사이트](https://lumi-mouse.kro.kr/)　·　[설치 없이 루미와 놀기](https://lumi-mouse.kro.kr/play/)　·　[다운로드와 설치](https://lumi-mouse.kro.kr/download/)　·　[사용법과 단축키](https://lumi-mouse.kro.kr/guide/)

Windows 10 · 11 / x64

<img src="./lumi.webp" alt="루미가 포인터를 따라 걸어가 폴더를 앞발로 잡는 모습" width="330">

</div>

## 처음 실행하기

| 이용 방법 | 받은 파일로 할 일 |
| --- | --- |
| [설치형](https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Setup.exe) · 추천 | `Lumi.Starcat-win-Setup.exe`를 실행하세요. 다음부터는 시작 메뉴에서 **Lumi**를 찾을 수 있습니다. |
| [포터블](https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Portable.zip) | 쓰기 가능한 새 폴더에 ZIP을 **모두** 풀고 맨 위 폴더의 `Lumi.exe`를 실행하세요. 업데이트에 필요한 파일과 하위 폴더도 함께 보관하세요. |

두 가지 중 하나만 받으면 됩니다. 1.5.5 이하를 쓰고 있다면 `Ctrl + Alt + Q`로 종료하고 위 파일로 한 번 직접 교체하세요.

> **다운로드 안내**　설치 프로그램과 실행 파일에는 Windows 코드 서명이 없어 게시자 확인 경고가 표시될 수 있습니다. [최신 릴리스](https://github.com/Pirite08/lumi-releases/releases/latest)에서 파일의 SHA-256 값을 확인할 수 있습니다.

루미는 입력한 글자와 클립보드 내용을 읽지 않습니다. 마우스 움직임과 창 상태를 PC에서 처리하고, 업데이트를 확인할 때 GitHub에 접속합니다. [개인정보 처리 안내](PRIVACY.md)

## 루미와 놀기

발밑의 **하늘색 점**이 클릭 위치입니다. 작업 표시줄 오른쪽의 루미 아이콘을 우클릭하면 크기, 밤 모드, 울음소리와 Windows 로그인 시 자동 실행을 설정할 수 있습니다. 아이콘이 안 보이면 숨겨진 아이콘을 펼쳐 보세요.

| 해 볼 일 | 방법 |
| --- | --- |
| 쓰다듬기 | 위아래로 두 번 왕복하고 잠깐 멈춰 보세요. 6초 안에 반복하면 루미가 야옹 하고 대답해요. |
| 어지럼 | 좌우로 두 번 왕복하고 멈춰 보세요. |
| 장난감 꺼내기 | 트레이 메뉴의 **놀아 주기**에서 실뭉치, 별빛 낚시, 종이 상자를 고르세요. |
| 일시정지 또는 다시 시작 | `Ctrl + Alt + L` |
| 종료하고 포인터 복원 | `Ctrl + Alt + Q` |

루미를 종료한 뒤에도 포인터가 보이지 않으면 설치 또는 압축 해제 폴더의 `current\Restore-Pointer.cmd`를 실행하세요.

## 자동 업데이트

설치형과 포터블 모두 기본으로 켜져 있습니다. 루미가 실행 중일 때 12시간마다 이 저장소의 최신 정식 릴리스를 확인합니다. 새 버전을 받으면 **다음 실행 때** 적용합니다. 업데이트 목록의 전자서명과 패키지의 크기 및 SHA-256을 확인합니다.

- 지금 확인하려면 트레이 메뉴에서 **업데이트 확인**을 선택하세요.
- 다운로드가 끝나면 **업데이트 적용 후 다시 시작**으로 바로 적용할 수 있습니다.
- **자동 업데이트**를 끄면 직접 확인하고 적용할 수 있습니다.

1.6.1부터 자동 확인에 실패하면 5분, 15분, 1시간, 3시간, 이후 6시간 간격으로 다시 확인합니다. 서명이나 파일 검증에 실패하면 적용을 중단하고 알립니다. 연결 오류는 세 번 연속 발생했을 때 알립니다.

## 프로젝트 소개

루미는 [Bitan의 Cat cursor](https://www.catcursor.space/)에서 영감을 받아 만든 독립 프로젝트입니다. 야옹 효과음은 [OpenAI Sound](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)로 생성해 편집했습니다.

이 저장소는 Windows 배포와 웹 체험을 위한 공간입니다. GitHub에서 자동으로 제공하는 `Source code` 압축 파일에는 이 안내와 개인정보 처리 안내, 미리보기와 웹 체험 파일이 들어 있습니다. 앱을 사용하려면 위의 설치형 또는 포터블 링크를 이용하세요.
