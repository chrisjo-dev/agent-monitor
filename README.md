<p align="center"><img src="icon.png" width="112" alt=""></p>

<h1 align="center">Agent Monitor</h1>

<p align="center">
Claude 세션 여러 개를 띄워 두고 일할 때, 지금 내 답을 기다리는 세션이 어디인지 바로 알려 주는 macOS 메뉴 막대 앱입니다.<br>
Claude 데스크톱 앱(Code 탭)과 터미널의 Claude Code CLI 세션을 함께 봅니다.
</p>

<p align="center">
<a href="https://github.com/chrisjo-dev/agent-monitor/releases/latest"><b>최신 버전 받기</b></a>
&nbsp;&nbsp;|&nbsp;&nbsp;
<a href="media/agent-monitor.mp4">소개 영상(mp4)</a>
</p>

<p align="center"><img src="media/monitor-tiles-dark.gif" width="640" alt="타일 보기: 상태가 바뀐 세션의 칸으로 다가가 빛나는 모습"></p>
<p align="center"><sub>세션이 답을 기다리고, 멈추고, 끝나고, 터미널에서 열리는 순간이 칸마다 바로 보입니다.</sub></p>

## 무엇을 해 주나요

세션을 여럿 돌리다 보면 어느 창이 질문을 던져 놓고 기다리는지, 어느 창이 조용히 멈췄는지 놓치기 쉽습니다. Agent Monitor는 이 맥에 남는 Claude 세션 기록을 읽어 세션마다 상태를 하나로 나누고, 급한 것부터 위에 보여 줍니다.

| 상태 | 뜻 |
|---|---|
| **내 답 기다림** | 세션이 질문을 남기고 멈췄습니다. 질문 내용이 그대로 보입니다. |
| **멈춤 의심** | 일하는 중인데 한참(12분) 아무 출력이 없거나, 오류로 멈췄습니다. |
| **일하는 중** | 지금 돌고 있습니다. 작업 목록이 있으면 몇 단계째인지 보입니다. |
| **터미널에서 열림** | 터미널의 CLI 세션이 턴을 마치고 다음 지시를 기다립니다. |
| **끝남** | 할 일을 마쳤습니다. 아직 열어 보지 않은 것은 "새로 끝남"으로 따로 모읍니다. |

줄을 누르면 그 세션이 Claude 앱에서 열립니다. CLI 세션은 쓰던 터미널 앱을 앞으로 가져옵니다.

## 화면

**목록 보기**: 화면 오른쪽 위에 떠 있는 창입니다. 답 기다림, 멈춤 의심, 새로 끝남, 일하는 중, 터미널에서 열림, 끝남 순으로 급한 것부터 위에 나뉩니다.

<p align="center"><img src="media/monitor-list-dark.gif" width="440" alt="목록 보기: 상태가 바뀐 줄로 다가가 빛나는 모습"></p>

<details>
<summary>밝은 모드로 보기</summary>
<p align="center">
<img src="media/monitor-tiles.gif" width="640" alt="밝은 모드 타일 보기"><br><br>
<img src="media/monitor-list.gif" width="440" alt="밝은 모드 목록 보기">
</p>
</details>

**타일 보기**: 세션을 칸으로 봅니다. 상태, 마지막으로 답한 모델, 지난 시간, 폴더가 칸마다 있고, 답 기다림과 멈춤은 색 테두리로 눈에 띕니다. 밝은 모드와 어두운 모드를 따릅니다.

<p align="center"><img src="media/tiles.png" width="880" alt="타일 보기, 밝게와 어둡게"></p>

**접어 두기**: 평소에는 한 줄 캡슐로 접어 두고 숫자만 봐도 됩니다. 메뉴 막대의 작은 얼굴도 답을 기다리는 세션이 있으면 주황 점과 개수를, 멈춘 세션이 있으면 빨간 점과 개수를 띄웁니다.

<p align="center"><img src="media/collapsed.png" width="440" alt="한 줄로 접은 창"></p>

## 설치

1. [최신 릴리스](https://github.com/chrisjo-dev/agent-monitor/releases/latest)에서 `AgentMonitor-<버전>.dmg`를 받습니다.
2. DMG를 열고 앱을 응용 프로그램 폴더로 끕니다.
3. 앱을 엽니다. 처음에는 "확인되지 않은 개발자"라며 막힙니다(애플 개발자 인증서가 없는 무료 배포라서).
4. 시스템 설정 > 개인정보 보호 및 보안을 열고 아래쪽의 "그래도 열기"를 누른 뒤, 한 번 더 "열기"를 누릅니다.
   - 터미널이 편하면 대신 아래 한 줄로 풀어도 됩니다.
     ```bash
     xattr -dr com.apple.quarantine "/Applications/Agent Monitor.app"
     ```

앱은 Dock에 나오지 않습니다. 메뉴 막대의 작은 얼굴과 화면 오른쪽 위의 작은 창으로 뜹니다. 아직 세션이 없으면 얼굴을 오른쪽 클릭해 "데모 보기"로 어떻게 보이는지 먼저 볼 수 있습니다.

## 쓰는 법

- **목록 열기**: 메뉴 막대 얼굴을 누르거나 어느 앱에서든 ⌃⌥A를 누릅니다. ↑↓로 고르고 Enter로 열고, 1~9로 바로 엽니다.
- **세션 열기**: 줄이나 칸을 누르면 그 세션이 열립니다. 답을 보내면 그 줄이 바로 내려갑니다.
- **질문 넘기기**: 지금 답하지 않을 질문은 ≫로 넘깁니다. 숫자에서 빠지고, 그 세션이 새로 물으면 다시 올라옵니다.
- **떠 있는 창**: 핀 단추로 펼친 목록을 띄워 두고, 한 번 더 누르면 한 줄 캡슐로 접습니다. 창의 가장자리를 끌어 크기를 바꿉니다.
- **알림**: 멈춤은 바로, 답 기다림은 설정에 따라(바로, 15분 뒤, 끄기) 맥 알림으로 한 번 알립니다. 알림을 누르면 그 세션이 열립니다.
- **설정**: 얼굴을 오른쪽 클릭해 "설정…"을 엽니다. 로그인할 때 켜기, 단축키, 화면 모드, 칸 크기, 메뉴 막대 얼굴 모양을 여기서 바꿉니다.

### 터미널 CLI 세션

터미널에서 연 `claude` 세션도 같은 목록에 섞여 보이고, 이름 옆에 `CLI` 표가 붙습니다. 이름은 그 세션의 폴더 이름입니다.

- 턴을 마치고 터미널에 열려 있으면 "터미널에서 열림"에 두고, 터미널을 닫으면 끝남으로 내려갑니다.
- 누르면 켜져 있는 터미널 앱(Ghostty, iTerm, Warp, WezTerm, kitty, Alacritty, Terminal)을 앞으로 가져옵니다. 어느 창인지는 알 수 없어 창은 직접 고릅니다.
- 끝난 CLI 세션을 누르면 이어서 열 명령(`cd <폴더> && claude --resume <id>`)을 복사합니다.
- `claude -p` 같은 스크립트 실행과 VS Code 같은 다른 앱에서 연 세션은 넣지 않습니다.

## 필요한 것

- macOS 14 이상(애플 칩, 인텔)
- Claude 데스크톱 앱(Code 탭) 또는 Claude Code CLI

## 개인정보

앱은 이 맥에 있는 Claude 세션 기록(`~/.claude/projects`, Claude 앱의 세션 목록)을 읽기만 하고, 어디로도 보내지 않습니다. 네트워크를 쓰지 않습니다.

## 알아 둘 점

- 상태는 Claude 앱이 남기는 기록 파일을 읽어 판단합니다. 공개된 약속이 아닌 형식이라 Claude 앱이 업데이트되면 잠시 어긋날 수 있습니다. 그럴 때는 Issues에 알려 주세요.
- 셸 명령의 권한 요청은 오래 도는 정상 명령과 구별되지 않아 12분 뒤에 멈춤 의심으로 드러납니다.

## 문의

이 저장소의 [Issues](https://github.com/chrisjo-dev/agent-monitor/issues)에 남겨 주세요.
