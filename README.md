# 기타 튜너 업데이트

기타·베이스 튜너가 Wi-Fi로 받아 가는 설치 파일입니다. 직접 내려받을 필요는 없습니다.

## 업데이트하는 방법

1. 튜너에서 SET → MORE → UPDATE를 누릅니다.
2. 처음이면 SET WI-FI를 누르고, 폰 카메라로 QR을 찍어 Wi-Fi를 등록합니다. 2.4 GHz Wi-Fi만 됩니다.
3. UPDATE를 누릅니다. 끝날 때까지 전원을 끄지 마세요.

새 버전이 제대로 켜지지 않으면 튜너가 이전 버전으로 돌아갑니다.

## 파일

- `version.txt`: 최신 버전의 번호, 크기, 확인용 값
- `tuner-….bin`: 튜너 프로그램
- `NOTICE.txt`: 함께 쓴 프로그램과 글꼴의 저작권, 사용 조건
- `licenses`: 그 사용 조건의 원문
- `relink-….zip`: LGPL 라이브러리를 직접 고쳐서 펌웨어를 다시 만들 수 있는 파일 묶음

이 펌웨어에는 GNU LGPL 2.1을 따르는 Arduino core for ESP32가 들어 있습니다. 자세한 내용은 `NOTICE.txt`에 있습니다.
This firmware uses the Arduino core for the ESP32, which is covered by the GNU LGPL 2.1. See `NOTICE.txt`.
