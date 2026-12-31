# 천장 투사 시계

ESP32-C3와 작은 OLED, 볼록렌즈로 천장에 시간을 비추는 시계다. 펌웨어는 [ESPHome](https://esphome.io)으로 만들었다.
Home Assistant에 연결할 수 있고, 없어도 혼자 작동한다.

> OLED가 어두워서 **완전히 어두운 방**에서만 보인다. 케이스는 아직 설계 전이다.

## 부품과 배선

- ESP32-C3 SuperMini
- 1.3인치 백색 OLED (SH1106, 128×64, I2C)
- 볼록렌즈 (지름 50mm, 초점거리 150mm)

| OLED | ESP32-C3 |
|---|---|
| VDD | 3.3 |
| GND | G |
| SCK | 3 |
| SDA | 4 |

## 설치

[최신 Release](https://github.com/hdream0322/projection-clock-esp/releases/latest)에서 `ceiling-clock.factory.bin`을 받아 USB로 한 번만 설치한다.
Chrome이나 Edge에서 [ESPHome Web](https://web.esphome.io)을 열고 보드를 연결한 뒤 파일을 고르면 된다.

직접 빌드하려면:

```bash
uv tool install esphome        # 2026.12.3에서 확인
esphome run ceiling-clock.yaml
```

## 업데이트

시계가 1시간마다 새 Release를 확인한다. `자동 업데이트`가 켜져 있으면(기본값) 시계를 보여 주지 않는 시간에 설치하고,
`항상 켜기`라면 낮 12시대에 설치한다. 설치 중에는 OLED에 진행률이 나온다.
끄면 Home Assistant나 설정 페이지에서 직접 설치할 수 있다. 직접 빌드한 `dev` 버전은 자동으로 업데이트하지 않는다.

새 버전을 배포하려면 `release-notes/v1.2.3.md`에 개선된 점을 간단히 적어 커밋하고, 같은 이름의 태그를 푸시한다. GitHub Actions가 빌드해서 Release에 올린다.

## Wi-Fi 연결

1. 전원을 켜면 OLED에 QR이 뜬다. 폰 카메라로 찍거나 Wi-Fi 목록에서 `Ceiling-Clock`에 접속한다.
2. 설정 창에서 집 Wi-Fi(2.4GHz)를 고른다. 창이 안 뜨면 `http://192.168.4.1`로 들어간다.
3. 집 Wi-Fi에서 `http://ceiling-clock.local`을 열어 설정한다. Home Assistant에는 새 기기로 자동 발견된다.

설정용 핫스팟과 설정 페이지에는 비밀번호가 없다. 믿을 수 있는 집 네트워크에서만 쓰고 외부에 열지 않는다.

## 기능

- 인터넷 시간(NTP) 자동 동기화, 연결이 끊겨도 내부 시계로 계속 표시
- 시간을 받기 전에는 준비 중 화면, 2분 넘게 걸리면 해결 방법 안내
- 예약 표시(기본 22:00~08:00), 항상 켜기, 끄기, 밝기
- 글꼴 5종, 가운데 점 깜빡임, 12·24시간, 날짜와 요일
- 투사용 좌우 반전과 180도 회전
- 번인 완화: 예약 시간 밖에는 점만 깜빡이고, 숫자 위치를 5분마다 조금씩 이동
- GitHub Release 자동 업데이트
- 재시작 버튼, 재시작 원인, 마지막 시간 동기화, Wi-Fi 신호, 로그 수준 조절

### BOOT 버튼

- 짧게: 꺼져 있으면 1분 동안 보기, 켜져 있으면 끄기
- 10초: Wi-Fi와 모든 설정 초기화 (중간에 손을 떼면 취소)

## 알려진 문제

시험한 보드는 ESPHome의 기본 USB 로그를 켜면 부팅 직후 멈췄다. 그래서 `logger`를 `UART0`로 설정했다.
로그는 `esphome logs ceiling-clock.yaml`로 Wi-Fi를 통해 본다.

설계 배경은 [docs/2026-12-31-design.md](docs/2026-12-31-design.md)에 있다.
