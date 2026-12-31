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

```bash
uv tool install esphome        # 2026.12.3에서 확인
cp secrets.yaml.example secrets.yaml
openssl rand -base64 32        # 나온 값을 secrets.yaml의 ota_key에 넣기
esphome run ceiling-clock.yaml
```

첫 설치는 USB로 한다. 이후에는 Wi-Fi로 업데이트할 수 있다.

## Wi-Fi 연결

1. 전원을 켜면 OLED에 QR이 뜬다. 폰 카메라로 찍거나 Wi-Fi 목록에서 `Ceiling-Clock`에 접속한다.
2. 설정 창에서 집 Wi-Fi(2.4GHz)를 고른다. 창이 안 뜨면 `http://192.168.4.1`로 들어간다.
3. 집 Wi-Fi에서 `http://ceiling-clock.local`을 열어 설정한다. Home Assistant에는 새 기기로 자동 발견된다.

설정용 핫스팟과 설정 페이지에는 비밀번호가 없다. 믿을 수 있는 집 네트워크에서만 쓰고 외부에 열지 않는다.

## 기능

- 인터넷 시간(NTP) 자동 동기화, 연결이 끊겨도 내부 시계로 계속 표시
- 예약 표시(기본 22:00~08:00), 항상 켜기, 끄기, 밝기
- 글꼴 5종, 가운데 점 깜빡임, 12·24시간, 날짜와 요일
- 투사용 좌우 반전과 180도 회전
- 번인 완화: 예약 시간 밖에는 점만 깜빡이고, 숫자 위치를 5분마다 조금씩 이동
- 재시작 버튼, 재시작 원인, 마지막 시간 동기화, Wi-Fi 신호, 로그 수준 조절

### BOOT 버튼

- 짧게: 꺼져 있으면 1분 동안 보기, 켜져 있으면 끄기
- 10초: Wi-Fi와 모든 설정 초기화 (중간에 손을 떼면 취소)

## 알려진 문제

시험한 보드는 ESPHome의 기본 USB 로그를 켜면 부팅 직후 멈췄다. 그래서 `logger`를 `UART0`로 설정했다.
로그는 `esphome logs ceiling-clock.yaml`로 Wi-Fi를 통해 본다.

설계 배경은 [docs/2026-12-31-design.md](docs/2026-12-31-design.md)에 있다.
