# ondo — Mac menu bar temperature

**Your Mac’s temperature, always in the menu bar. Free beta.**

[한국어 설명은 아래에 있습니다 ↓](#한국어)

[![The ondo chip in the menu bar reads 58°. Below it, the card shows CPU, GPU, SSD and battery temperatures with CPU, memory, storage, battery and network details](media/ondo-en.png)](https://ondo-app.pages.dev/github)

Example values. [Try it on the website](https://ondo-app.pages.dev/github)

**[⬇ Download for Mac](https://github.com/s5jjmn28sj-cyber/ondo/releases/latest/download/ondo.dmg)** · [Website](https://ondo-app.pages.dev/github) · [Release notes](https://github.com/s5jjmn28sj-cyber/ondo/releases)

macOS 26 or later · Apple silicon Macs only · Notarized by Apple

## What it does

See how warm the CPU, GPU, SSD and battery are right now. Click the chip, and your system details open on one card.

- **Only what you want in the menu bar**: keep one part, or cycle through all four every few seconds. Turn the chip, the name and the number on or off. Read in Celsius or Fahrenheit.
- **Alerts when it’s hot**: the chip turns orange and its pins spin faster. Pass your limit and you get a Mac notification.
- **A scale for each part**: 50° is normal for a CPU and very hot for a battery, so each part changes color at its own temperatures.
- **The rest on one card**: CPU, memory, storage, battery, network with a speed test, ports and fan speed.

ondo only reads. It can’t control the fans.

Every feature is free during the beta, and there’s nothing to buy in the app.

## Is it right on my Mac?

Sensor names differ by model and Apple doesn’t publish them. So the app tells you how sure each reading is.

- **Tested, 14-inch MacBook Pro (M5)**: we put the CPU, GPU and SSD to work and measured which sensors rose, then matched the battery against macOS’s own reading.
- **Estimated, every other Apple silicon Mac**: grouped from public sensor data and naming rules. If a part’s sensor can’t be found, you see dashes instead of a made-up number.

Tell us whether it looks right on your Mac: in ondo, open **Settings → About → Send Report**. We’ll improve the next version. That’s why this is a beta.

## Install

1. Download `ondo.dmg` and double-click it.
2. Drag ondo into your **Applications** folder.
3. Open it from Applications. If your Mac asks the first time, click **Open**.

ondo has no Dock icon. Look for the chip in the menu bar. If you can’t see it, the menu bar is full and it’s hiding behind the notch: remove a few icons you don’t use.

To remove ondo, quit it and drag it from Applications to the Trash.

## Privacy

Your readings stay on your Mac. No account, no ads. The app goes online for only three things:

- checking for a new version once a day (GitHub). It sends nothing about you, and installs only when you click.
- running a speed test, when you click it (Apple’s servers)
- sending a report, when you press Send (Google Form). You can read all of it before sending.

Location permission is used only to show your Wi-Fi name. Your location isn’t read. [More about privacy](https://ondo-app.pages.dev/github#privacy)

## Feedback

- **The app doesn’t open**: [send a report on the web](https://ondo-app.pages.dev/report). No sign-up.
- **A temperature looks wrong**: use Send Report in the app. It includes the sensor list we need to fix it.
- **You’d like a reply**: [open an issue](https://github.com/s5jjmn28sj-cyber/ondo/issues). We don’t ask for your name or email in reports, so we can’t answer those.

## Open-source notices

ondo uses [Stats](https://github.com/exelban/stats) (sensor tables by chip generation), [CablePeek](https://github.com/diegobruegger-prog/cablepeek) (how ports are read) and [Sparkle](https://github.com/sparkle-project/Sparkle) (in-app updates), under the MIT License. The full notices are in the app, in **Settings → About**.

This repository is for downloads. It doesn’t contain the source code.

Apple, Mac, MacBook Pro and macOS are trademarks of Apple Inc., registered in the U.S. and other countries and regions.

---

## 한국어

**맥이 지금 몇 도인지 메뉴바에 늘 보입니다. 무료 시험판(베타)입니다.**

[![메뉴바의 ondo 칩이 58°를 보여 주고, 그 아래 창에 CPU · GPU · SSD · 배터리 온도와 CPU · 메모리 · 저장 공간 · 배터리 · 네트워크 정보가 펼쳐진 모습](media/ondo-ko.png)](https://ondo-app.pages.dev/github)

값은 예시입니다. [홈페이지에서 눌러 보기](https://ondo-app.pages.dev/github)

**[⬇ 무료로 내려받기](https://github.com/s5jjmn28sj-cyber/ondo/releases/latest/download/ondo.dmg)** · [홈페이지](https://ondo-app.pages.dev/github) · [업데이트 내역](https://github.com/s5jjmn28sj-cyber/ondo/releases)

macOS 26 이상 · 애플 실리콘 맥 전용 · 애플 공증 완료

### 이런 앱입니다

CPU · GPU · SSD · 배터리가 지금 몇 도인지 늘 보입니다. 칩을 누르면 시스템 정보까지 한 장에 펼쳐집니다.

- **메뉴바에는 보고 싶은 것만**: 부위 하나만 두거나, 몇 초마다 차례로 보게 할 수 있습니다. 칩 그림 · 이름 · 숫자를 따로 켜고 끕니다. 온도는 섭씨나 화씨로 봅니다.
- **뜨거우면 알림**: 뜨거워지면 칩이 주황색이 되고 핀이 빨리 돕니다. 정한 온도를 넘으면 맥 알림이 옵니다.
- **부위마다 다른 기준**: 같은 50°라도 CPU에는 보통이고 배터리에는 매우 뜨거운 온도입니다. 그래서 부위마다 색이 바뀌는 온도가 다릅니다.
- **나머지도 한 장에**: CPU · 메모리 · 저장 공간 · 배터리 · 네트워크(속도 측정) · 포트 · 팬 속도.

ondo는 읽기만 합니다. 팬 속도를 바꾸지는 못합니다.

시험판 동안 모든 기능이 무료이고, 앱 안에 살 것도 없습니다.

### 제 맥에서도 맞나요

온도 센서는 기종마다 이름이 다르고 애플이 공개하지 않습니다. 그래서 얼마나 확실한 값인지 앱 안에 적어 둡니다.

- **확인, MacBook Pro 14형 (M5)**: CPU · GPU · SSD에 일을 시켜 어느 센서가 올라가는지 재고, 배터리는 맥이 알려 주는 배터리 온도와 맞춰 봤습니다.
- **추정, 그 밖의 애플 실리콘 맥**: 공개된 센서 자료와 이름 규칙으로 묶은 값입니다. 센서를 못 찾은 부위는 숫자를 지어내지 않고 줄표로 둡니다.

쓰시는 맥에서 온도가 맞는지 ondo의 **설정 → 정보 → 제보 보내기**로 알려 주시면 다음 판에 반영합니다. 그래서 지금은 시험판입니다.

### 설치

1. `ondo.dmg`를 받아 더블클릭합니다.
2. ondo를 **응용 프로그램** 폴더로 끌어다 놓습니다.
3. 응용 프로그램 폴더에서 엽니다. 처음 한 번 맥이 물으면 **열기**를 누르세요.

ondo는 Dock에 아이콘이 없습니다. 메뉴바에서 칩을 찾아 주세요. 안 보이면 메뉴바가 꽉 차 노치 뒤에 숨은 것입니다. 안 쓰는 메뉴바 아이콘을 몇 개 줄이면 나타납니다.

지우려면 ondo를 끄고 응용 프로그램 폴더에서 휴지통으로 옮기면 됩니다.

### 개인정보

온도는 맥 안에만 있습니다. 계정도 광고도 없습니다. 앱이 인터넷을 쓰는 때는 세 가지뿐입니다.

- 하루 한 번 새 판이 있는지 볼 때 (GitHub). 보내는 정보는 없고, 설치는 직접 눌러야 됩니다.
- 속도 측정을 누를 때 (애플 서버)
- 제보를 보낼 때 (구글 설문지). 보내기 전에 전부 볼 수 있습니다.

위치 권한은 와이파이 이름을 보여 줄 때만 쓰고 위치는 읽지 않습니다. [개인정보 자세히 보기](https://ondo-app.pages.dev/github#privacy)

### 제보 · 문의

- **앱이 안 켜질 때**: [웹에서 제보 보내기](https://ondo-app.pages.dev/report). 가입은 필요 없습니다.
- **온도가 이상할 때**: 앱 안의 「제보 보내기」로 보내 주세요. 센서 목록이 같이 와야 고칠 수 있습니다.
- **답이 필요할 때**: [GitHub 게시판](https://github.com/s5jjmn28sj-cyber/ondo/issues)에 남겨 주세요. 제보는 이름이나 메일 주소를 묻지 않아 답장을 드리지 못합니다.

### 오픈 소스 고지

ondo는 [Stats](https://github.com/exelban/stats)(칩 세대별 센서 표) · [CablePeek](https://github.com/diegobruegger-prog/cablepeek)(포트를 읽는 방법) · [Sparkle](https://github.com/sparkle-project/Sparkle)(앱 안 업데이트)을 MIT License에 따라 씁니다. 원문은 앱의 **설정 → 정보**에 있습니다.

이 저장소는 다운로드용입니다. 소스 코드는 들어 있지 않습니다.

Apple, Mac, MacBook Pro, macOS는 미국 및 기타 국가와 지역에서 등록된 Apple Inc.의 상표입니다.
