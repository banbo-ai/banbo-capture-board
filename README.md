# 반보 캡처보드 (Banbo Capture Board)

화면을 캡처하거나 영상으로 녹화하면 목록에 차곡차곡 쌓이고, 보드에 끌어다 놓고 화살표·번호·글자·모자이크를 바로 얹을 수 있는 Windows 앱입니다.
유튜브 채널 **반보AI**에서 게임 작업 비교 화면을 만들다가 필요해서 만들었고, 영상 봐 주시는 분들께 감사의 뜻으로 무료로 나눕니다.

## 받기
오른쪽 **Releases**에서 `BanboCaptureBoard-v1.6.0-win-x64-portable.zip`을 받아 압축을 풀고 `BanboCaptureBoard.exe`를 실행하세요. 설치 과정은 없습니다.

- 지원: Windows 10 / 11 (64비트). Windows에 들어 있는 Microsoft Edge WebView2를 사용합니다.
- 바탕화면·시작 메뉴 바로가기가 필요하면 `Create_Shortcuts.bat`을 실행하세요.
- 예전 버전을 쓰고 있다면 트레이에서 앱을 종료한 뒤 새 `BanboCaptureBoard.exe`로 바꾸세요. 캡처 목록과 설정은 그대로 이어집니다.

### "Windows의 PC 보호" 창이 뜨면
코드 서명을 하지 않은 개인 제작 앱이라 처음 실행할 때 이 경고가 뜰 수 있습니다. **추가 정보 → 실행**을 누르면 됩니다.
받은 파일이 원본인지 확인하려면 릴리스에 함께 올린 `SHA256SUMS.txt`의 값과 비교하세요.

```powershell
Get-FileHash .\BanboCaptureBoard-v1.6.0-win-x64-portable.zip -Algorithm SHA256
```

## 기본 단축키 (설정 ⚙에서 직접 입력해 변경 가능 — 마우스 측면/휠·F13–F24 지원)
| 동작 | 단축키 |
|---|---|
| 영역 캡처 | `Alt + Shift + S` |
| 직전 영역 다시 캡처 | 기본은 없음 (설정에서 지정) · `캡처` 버튼 우클릭 |
| 영상 녹화 시작/정지 | 기본은 없음 (설정에서 지정) · `녹화` 버튼 |
| 떠 있는 목록(오버레이) 보이기/숨기기 | `Alt + Shift + O` |
| 보드 열기 | `Alt + Shift + B` |
| Windows `Win + Shift + S` 캡처 | 자동으로 목록에 들어옴 (끌 수 있음) |

`Shift`+글자처럼 글자를 칠 때 쓰는 조합은 단축키로 받지 않습니다. 예전 버전에서 그렇게 지정해 두었다면 처음 켤 때 `Alt+Shift+`(같은 글자)로 바꾸고 알려 줍니다.

## 주요 기능
- **화면 녹화 (MP4)**: 드래그한 영역, 클릭한 창 하나, 모니터 전체. 컴퓨터 소리·마이크, 일시정지, 클릭 표시. 따로 설치할 것이 없습니다
- **GIF로 저장**: 녹화한 영상을 바로 움직이는 그림으로 (60초까지)
- **창 클릭 캡처**: 캡처 화면에서 창을 클릭하면 그 창만 찍습니다
- **그림 속 글자 복사**: Windows에 들어 있는 글자 인식을 쓰고, 인터넷에 보내지 않습니다
- **잠시 쉬기**: 게임이나 발표 중에 단축키와 자동 저장을 한 번에 끄기 (트레이 메뉴·설정)
- 항상 위에 떠 있는 캡처 목록 (위쪽 바 / 왼쪽·오른쪽 세로 도크, 접기)
- 탐색기처럼 여러 장 선택 (`Ctrl`·`Shift`·드래그 박스·`Ctrl+A`·`Del`)
- 키보드·마우스 측면/휠 버튼(`Mouse4`/`Mouse5`/`MiddleClick`)·`F13–F24` 매크로 키 직접 단축키 등록
- 캡처 직후 동작 4가지: 미리보기 알림 / 바로 편집 / 바로 보드에 추가 / 목록에만 조용히 저장
- 직전 영역 다시 캡처: 방금 잡은 영역을 영역 지정 없이 한 번에 다시 찍기 (같은 자리를 여러 번 비교할 때)
- 3초 뒤 캡처: `캡처` 버튼 `Shift`+클릭 — 메뉴나 툴팁을 펼쳐 놓고 찍을 수 있습니다
- 캡처 화면 돋보기: 마우스 주변을 크게 보여 주고 좌표와 색상값을 표시 (`C`를 누르면 색 코드 복사)
- 화면에 고정: 캡처를 항상 위에 떠 있는 작은 창으로 띄워 두기 (드래그 이동, 휠 크기, `Ctrl`+휠 투명도, `Esc` 닫기)
- 보드: 캔버스 크기 지정(1920×1080, 1080×1920 등), 이미지 끌어다 놓기·크기 조절
- 보드 자동 저장: 앱을 껐다 켜도 작업하던 보드가 그대로 돌아옵니다 (`새 보드`로 비우기)
- 편집 도구 12종: 선택 `V`, 자르기 `C`, 화살표 `A`, 직선 `L`, 사각형 `R`, 원 `E`, 펜 `P`, 형광펜 `H`, 번호 ①②③ `N`, 글자 `T`(더블클릭/F2 수정, `Shift+Enter` 줄바꿈), 모자이크 `M`, 강조 `S`(표시한 곳만 밝게, 나머지는 어둡게)
- 색은 기본 6색에 더해 아무 색이나 고를 수 있습니다
- 보드에서 이미지를 끌면 다른 이미지·보드 여백에 자동으로 줄이 맞습니다 (`Alt`로 끄기)
- 그리는 동안 `Shift`: 직선·화살표는 45° 단위, 사각형·원은 정사각형·정원. 그려 둔 도형은 핸들을 끌어 크기를 고칠 수 있습니다
- 복제 `Ctrl+D`, 방향키로 1px 이동(`Shift`+방향키 10px), 되돌리기 40단계, 클립보드 복사 `Ctrl+C`, PNG·JPG·WebP 파일 저장 `Ctrl+S`, 보드 파일 저장·열기
- 지운 캡처는 Windows 휴지통으로 가서 되살릴 수 있습니다

## 개인정보
인터넷에 연결하지 않습니다. 캡처와 설정은 내 컴퓨터의 `%LOCALAPPDATA%\BanboCaptureBoard\`에, 영상은 `동영상\BanboCaptureBoard\`(설정에서 변경 가능)에만 저장됩니다.

## 지우는 법
1. 설정(⚙)에서 **Windows 시작 시 자동 실행**을 켜 두었다면 먼저 끕니다.
2. 앱을 종료하고 압축을 푼 폴더를 지웁니다.
3. 캡처 기록까지 지우려면 `%LOCALAPPDATA%\BanboCaptureBoard\` 폴더도 지웁니다.

## 라이선스
[MIT](LICENSE) © 2026 banbo-ai. 함께 들어간 오픈소스 부품의 라이선스는 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)에 있습니다.

---

**English** — A free Windows screenshot overlay, screen recorder and board editor. Capture with `Alt+Shift+S` (or custom keyboard/mouse side buttons), collect shots in an always-on-top tray, drop them onto a board and annotate (arrow, line, box, ellipse, pen, highlighter, numbered badges, editable multi-line text, mosaic, spotlight). Record an area, a single window or a whole monitor to MP4 with system sound and microphone (nothing else to install), pause, and turn a clip into a GIF. Click a window to capture just that window, copy the text in a picture (offline Windows OCR), re-capture the last area with one action, capture after a 3-second delay, pin a capture on top of the screen, export as PNG, JPG or WebP. The board is saved automatically and comes back on the next launch; deleted captures go to the Recycle Bin. Portable, offline, no telemetry. If SmartScreen warns on first launch, choose *More info → Run anyway*. MIT licensed.
