# Studing_L230309

Winsock2 기반 TCP 서버/클라이언트 예제를 담은 C++ 학습용 저장소입니다.

Last updated: 2026-12-20

## 주요 기능 / 용도

`TCPServer/server.cpp` 하나에 서버와 클라이언트 기능이 함께 들어 있습니다. 실행하면 콘솔에서 모드 번호를 반복 입력받습니다.

- `1` 입력 → `ServerFunc()` 실행: TCP 소켓을 열고 `5001` 포트에서 바인딩·리슨 후 클라이언트 연결을 받아, 수신한 데이터를 그대로 다시 전송합니다.
- `2` 입력 → `CliFunc()` 실행: 콘솔에서 문자열을 입력받아 `5001` 포트로 접속해 전송하고, 돌려받은 메시지를 출력합니다.

그 외 번호는 아무 동작도 하지 않고 다시 입력 대기로 돌아갑니다.

## 사용법

1. Visual Studio에서 `TCPServer.sln`을 엽니다.
2. `Debug`/`Release` × `Win32`/`x64` 구성으로 빌드합니다.
3. 실행 파일을 실행한 뒤 콘솔 안내에 따라 모드 번호(`1` 또는 `2`)를 입력합니다.

별도의 패키지 설치나 외부 라이브러리는 필요하지 않으며, Winsock 라이브러리 `ws2_32.lib`는 소스의 `#pragma comment(lib, "ws2_32.lib")`로 링크됩니다.

## 저장소 구조

```text
Studing_L230309/
├── TCPServer.sln               # Visual Studio 솔루션
├── TCPServer/
│   ├── server.cpp              # 서버/클라이언트 구현 (main, ServerFunc, CliFunc)
│   ├── TCPServer.vcxproj       # VC++ 프로젝트 파일
│   └── TCPServer.vcxproj.filters
└── .gitignore
```

## 요구사항 / 주의사항

- Windows 전용입니다. 소스가 `<winsock2.h>`와 `ws2_32.lib`에 의존합니다.
- Visual Studio 프로젝트의 플랫폼 도구 집합은 `v142`, Windows 대상 플랫폼 버전은 `10.0`으로 설정되어 있습니다.
- 서버와 클라이언트 모두 포트 `5001`을 사용합니다. 클라이언트가 접속하는 주소는 코드에 문자열 `"127.0.1"`로 하드코딩되어 있습니다.
- `ServerFunc()`의 수신 루프는 메시지를 한 번 수신해 되돌려 보낸 뒤 `break`로 빠져나와 소켓을 닫습니다. 즉 호출 1회당 요청 1건을 처리합니다.
- 클라이언트 입력은 `cin >> sendMessage`로 읽으므로 공백이 포함된 메시지는 한 번에 입력되지 않습니다.
- 학습/연습 목적의 코드로, 오류 처리는 `ErrorHandling()`에서 메시지를 출력하고 `exit(1)`로 종료하는 방식입니다.
