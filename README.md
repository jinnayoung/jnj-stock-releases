# JNJ Stock 설치 파일

한국투자증권(KIS) Open API 자동매매 데스크톱 앱의 설치 파일만 올리는 저장소입니다. 소스 코드는 여기 없습니다.

## 설치

[최신 버전 받기 (Releases)](https://github.com/jinnayoung/jnj-stock-releases/releases/latest)

| OS | 파일 |
|---|---|
| macOS (Apple Silicon) | `JNJ.Stock_<버전>_aarch64.dmg` |
| Windows (64비트) | `JNJ.Stock_<버전>_x64-setup.exe` |

코드 서명이 되어 있지 않아서 처음 실행할 때 한 번 허용해야 합니다.

- **macOS**: 앱을 응용 프로그램 폴더로 옮긴 뒤 **우클릭 → 열기 → 열기**
- **Windows**: "Windows의 PC 보호" 창에서 **추가 정보 → 실행**

## 사용

- 처음 실행하면 **Settings → KIS API 연결**에서 앱키·시크릿을 입력합니다. 키는 OS 키체인에 저장됩니다.
- 창을 닫아도 **트레이(메뉴바)에 남아 자동매매를 계속**합니다. 완전히 끄려면 트레이 아이콘 → 종료.
- 새 버전이 나오면 앱이 알려 주고, 확인을 누르면 설치 후 재시작합니다.
