<h1 align="center">
  <img src="./assets/readme/lumi-banner.png" width="100%" alt="루미 커서 (Lumi) · 마우스 끝에 사는 별꼬리 고양이">
</h1>

<p align="center">마우스 포인터가 고양이로 바뀌어요.<br>파일을 끌면 <strong>루미</strong>가 두 앞발로 꼭 잡아요.</p>

<p align="center">
  <a href="https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Setup.exe"><img src="./assets/readme/windows.png" width="244" alt="Windows용 루미 설치 파일 받기"></a>
  <a href="https://lumi-mouse.kro.kr/play/"><img src="./assets/readme/play.png" width="192" alt="설치 없이 웹에서 루미와 놀아 보기"></a>
</p>

<p align="center">무료 · Windows 10·11 (x64)</p>

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/readme/pet.png"><img src="./assets/readme/pet.webp" width="32%" alt="쓰다듬으면 눈을 감고 얼굴을 비비는 루미"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/readme/drag.png"><img src="./assets/readme/drag.webp" width="32%" alt="노란 폴더를 두 앞발로 잡고 뒷발로 바닥을 디디며 끄는 루미"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/readme/yarn.png"><img src="./assets/readme/yarn.webp" width="32%" alt="실뭉치를 앞발로 툭 쳐서 굴리는 루미"></picture>
</p>

## 처음 실행하기

1. [Windows 설치 파일](https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Setup.exe)을 받아 실행하세요.
2. 설치가 끝나면 시작 메뉴에서 **Lumi**를 열어 보세요.
3. 루미 발밑의 **하늘색 점**이 클릭 위치예요.

> Windows 코드 서명이 없어 게시자 확인 경고가 뜰 수 있어요. [공식 배포 페이지](https://github.com/Pirite08/lumi-releases/releases/latest)에서 파일 이름과 SHA-256 값을 확인할 수 있어요.

<details>
<summary>설치 없이 PC에서 쓸 수 있나요?</summary>

[포터블 ZIP](https://github.com/Pirite08/lumi-releases/releases/latest/download/Lumi.Starcat-win-Portable.zip)을 받아 파일을 저장할 수 있는 새 폴더에 **압축을 모두 풀고** 맨 위 폴더의 `Lumi.exe`를 실행하세요. GitHub의 `Source code` 압축 파일에는 Windows 앱이 들어 있지 않아요.

업데이트에 필요한 파일과 하위 폴더는 함께 두세요. 폴더를 옮기거나 삭제하기 전에는 루미 메뉴에서 **Windows 로그인 시 자동 실행**을 꺼 주세요.

</details>

## 🐾 루미와 놀아 보기

- **쓰다듬기** — 마우스를 위아래로 두 번 왕복하고 잠깐 멈춰 보세요. 울음소리를 켜고 6초 안에 한 번 더 쓰다듬으면 야옹 하고 대답해요.
- **파일 끌기** — 파일이나 폴더를 끌어 보세요. 루미가 두 앞발로 꼭 잡고 뒷발로 바닥을 디디며 따라와요.
- **실뭉치 굴리기** — 작업 표시줄 오른쪽의 루미 아이콘을 우클릭하고 **놀아 주기 → 실뭉치**를 고르세요. 별빛 낚시와 종이 상자도 있어요.

루미가 어지러워하는 모습도 궁금하다면 마우스를 **좌우로 두 번 왕복**하고 멈춰 보세요.

## 기본 포인터로 돌아가려면

| 하고 싶은 일 | 단축키 |
| --- | --- |
| 잠깐 멈추기 · 다시 켜기 | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>L</kbd> |
| 루미 종료하기 | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Q</kbd> |

<details>
<summary>종료했는데도 포인터가 안 보여요</summary>

설치 폴더나 압축을 푼 폴더에서 `current` 폴더를 열고 `Restore-Pointer.cmd`를 실행하세요.

</details>

## 자주 묻는 질문

<details>
<summary>크기를 줄이거나 야옹 소리를 끌 수 있나요?</summary>

작업 표시줄 오른쪽의 루미 아이콘을 우클릭하세요. **루미 크기**, **울음소리**, **밤 모드**, **Windows 로그인 시 자동 실행**을 바꿀 수 있어요. 루미가 안 보이면 숨겨진 아이콘을 펼쳐 보세요.

</details>

<details>
<summary>업데이트는 어떻게 받나요?</summary>

설치형과 포터블 모두 자동 업데이트가 기본으로 켜져 있어요. 루미가 실행 중일 때 12시간마다 GitHub에서 새 버전을 확인하고, 내려받은 업데이트는 다음 실행 때 적용해요.

- 바로 적용하려면 루미 아이콘을 우클릭하고 **업데이트 확인**을 선택하세요. 다운로드가 끝나면 **업데이트 적용 후 다시 시작**을 누르세요.
- 직접 확인하고 싶다면 같은 메뉴에서 **자동 업데이트**를 끄세요.
- **1.5.5 이하**를 쓰고 있다면 `Ctrl + Alt + Q`로 종료한 뒤 새 설치형 또는 포터블로 한 번 직접 교체하세요.

업데이트 목록의 전자서명과 파일 크기, SHA-256을 확인해요. 검증에 실패하면 업데이트를 중단하고 알려드려요.

</details>

<details>
<summary>제가 입력하는 글자도 읽나요?</summary>

루미는 **입력한 글자와 클립보드 내용을 읽지 않아요.** 마우스 움직임과 창 상태는 PC에서 처리해요. 업데이트를 확인할 때는 GitHub에 접속해요. [개인정보 처리 안내](PRIVACY.md)

</details>

---

[공식 홈페이지](https://lumi-mouse.kro.kr/) · [설치 가이드](https://lumi-mouse.kro.kr/download/) · [사용법](https://lumi-mouse.kro.kr/guide/) · [버전별 변경 사항](https://github.com/Pirite08/lumi-releases/releases)

루미는 [Bitan의 Cat cursor](https://www.catcursor.space/)에서 영감을 받아 만든 독립 프로젝트예요. 야옹 소리는 [OpenAI Sound](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)로 생성해 편집했어요.
