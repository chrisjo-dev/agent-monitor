<img src="icon.png" width="96" alt="">

# Agent Monitor

Claude 데스크톱 앱(Code 탭)과 터미널의 Claude Code CLI에서 열어 둔 세션들이 지금 무엇을 하는지 메뉴 막대와 떠 있는 창으로 한눈에 보여 주는 macOS 앱입니다. 답을 기다리는 세션, 멈춘 것 같은 세션, 일하는 중인 세션, 끝난 세션을 나눠 보여 주고, 누르면 그 세션이 열립니다.

## 받기

[최신 릴리스](https://github.com/chrisjo-dev/agent-monitor/releases/latest)에서 `AgentMonitor-<버전>.dmg`를 받습니다.

## 설치

1. DMG를 열고 앱을 응용 프로그램 폴더로 끕니다.
2. 앱을 엽니다. 처음에는 "확인되지 않은 개발자"라며 막힙니다(애플 개발자 인증서가 없는 무료 배포라서).
3. 시스템 설정 > 개인정보 보호 및 보안을 열고 아래쪽의 "그래도 열기"를 누른 뒤, 한 번 더 "열기"를 누릅니다.
   - 터미널이 편하면 대신 아래 한 줄로 풀어도 됩니다.
     ```bash
     xattr -dr com.apple.quarantine "/Applications/Agent Monitor.app"
     ```
4. 상태 판정에 명령줄 개발자 도구의 `python3`를 씁니다. 없으면 macOS가 설치 창을 띄우니 "설치"를 누릅니다(직접 깔려면 `xcode-select --install`).

로그인할 때 자동으로 켜려면 메뉴 막대 아이콘을 오른쪽 클릭해 "로그인할 때 켜기"를 고릅니다.

## 필요한 것

- macOS 14 이상(애플 칩, 인텔)
- Claude 데스크톱 앱(Code 탭) 또는 Claude Code CLI

## 개인정보

앱은 이 맥에 있는 Claude 세션 기록을 읽기만 하고, 어디로도 보내지 않습니다.

## 문의

이 저장소의 Issues에 남겨 주세요.
