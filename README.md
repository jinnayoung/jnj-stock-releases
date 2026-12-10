# JNJ Stock 설치 파일

한국투자증권(KIS) Open API 자동매매 데스크톱 앱의 설치 파일만 올리는 저장소입니다. 소스 코드는 여기 없습니다.

## 설치

**[다운로드 페이지](https://jinnayoung.github.io/jnj-stock-releases/)** — 내 컴퓨터에 맞는 설치 파일을 바로 받을 수 있습니다. · [최신 버전 받기 (Releases)](https://github.com/jinnayoung/jnj-stock-releases/releases/latest)

| OS | 파일 |
|---|---|
| macOS (Apple Silicon) | `JNJ.Stock_<버전>_aarch64.dmg` |
| Windows (64비트) | `JNJ.Stock_<버전>_x64-setup.exe` |

Apple·Microsoft 인증 서명이 없어서 처음 실행할 때 한 번 허용해야 합니다.

**macOS**
1. `.dmg`를 열고 **JNJ Stock**을 응용 프로그램 폴더로 옮깁니다.
2. 앱을 열면 "확인되지 않은 개발자" 경고가 뜹니다 → **완료**를 누릅니다.
3. **시스템 설정 → 개인정보 보호 및 보안**에서 아래로 내려 **"그래도 열기"**를 누릅니다.

> v0.1.0·v0.1.1에서 **"손상되었기 때문에 열 수 없습니다"**가 뜨면 *휴지통으로 이동하지 말고* **취소**를 누른 뒤,
> 터미널에서 아래 명령을 실행하고 다시 여세요. (v0.1.2부터는 이 문제가 없습니다.)
> ```sh
> xattr -dr com.apple.quarantine "/Applications/JNJ Stock.app"
> ```

**Windows**: "Windows의 PC 보호" 창에서 **추가 정보 → 실행**

앱 안에서 자동 업데이트로 받은 새 버전은 이 허용 절차가 다시 필요 없습니다.

## 사용

- 처음 실행하면 **Settings → KIS API 연결**에서 앱키·시크릿을 입력합니다. 키는 OS 키체인에 저장됩니다.
- 창을 닫아도 **트레이(메뉴바)에 남아 자동매매를 계속**합니다. 완전히 끄려면 트레이 아이콘 → 종료.
- 새 버전이 나오면 앱이 알려 주고, 확인을 누르면 설치 후 재시작합니다.
