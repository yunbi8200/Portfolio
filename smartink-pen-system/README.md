# SmartInk: 다중 보드 스마트 필기 입력 시스템

> STM32 3대와 Arduino 1대가 **SPI · UART + 공통 CRC-8 패킷**으로 데이터를 모으고, 필압에 반응하는 필기음을 **PWM + DMA**로 출력하는 스마트 펜 시스템

저항막 터치패드가 펜 위치를, 펜 속 FSR 센서가 필압을 측정합니다. 메인 보드(STM32 #3)가 좌표 · 필압 · 모드를 하나로 통합해 PC 웹 화면에 필기를 그리고, 필압이 강할수록 크고 거친 필기음을 냅니다.
HAL 없이 **레지스터 직접 제어**(RCC, GPIO, USART, SPI, TIM, DMA, NVIC)로 구현했습니다.

| | |
|---|---|
| 과목 | 경희대학교 전자공학과 · 임베디드시스템설계 Project 2 (2026년 2학기) |
| 팀 | 4명 (보드별 분담) |
| **내 역할** | **STM32 #3 메인 보드** (다중 통신 수신 · 패킷 파서 · 데이터 통합 · PC 전송), **보드 간 공통 패킷 규격 설계**, **필압 연동 필기음** (기능 제안 · PWM/DMA 오디오 · 출력 회로), **Arduino 모드 컨트롤러**, **PC 웹 뷰어** |
| 팀원 담당 | STM32 #1 터치 좌표 측정 · 손떨림 필터, STM32 #2 필압 측정 |
| MCU / 환경 | STM32F103RB (Nucleo-F103RB, 72 MHz), Arduino Uno · C, STM32CubeIDE, HTML/JS (Web Serial API) |

| 스마트 펜 (PEN 모드, 녹색 LED) | ERASER 모드 (주황 LED) |
|---|---|
| ![](docs/images/mode_pen.jpg) | ![](docs/images/mode_eraser.jpg) |

---

## 1. 시스템 구성

```mermaid
flowchart LR
    T["STM32 #1<br/>터치 좌표<br/>(4선식 저항막, ADC+DMA)"]
    P["STM32 #2<br/>필압<br/>(FSR, ADC+DMA)"]
    U["Arduino Uno<br/>PEN / ERASER 버튼<br/>RGB LED"]
    M["<b>STM32 #3 메인 보드</b><br/>수신 · 검증 · 통합<br/>필기음 PWM+DMA<br/>(내 담당)"]
    W["PC 웹 뷰어<br/>Web Serial API<br/>(내 담당)"]
    S["LPF → LM386 → 스피커"]
    T -- "SPI2 ~500 kHz<br/>TOUCH 0x01, 100 Hz" --> M
    P -- "USART3 115200<br/>PRESSURE 0x02, 100 Hz" --> M
    U -- "USART1 19200<br/>MODE 0x03, 20 Hz" --> M
    M -- "USART2 115200 (ST-LINK VCP)<br/>SENSOR 0x10, 100 Hz" --> W
    M -- "TIM1_CH1 64 kHz PWM" --> S
```

| 경로 | 프레임 | 주기 | 링크 사용률 |
|---|---|---|---|
| STM32 #1 → #3 (SPI2, 500 kHz) | 11 B | 10 ms | 1.8 % |
| STM32 #2 → #3 (USART3, 115200) | 9 B | 10 ms | 7.8 % |
| Arduino → #3 (USART1, 19200) | 8 B | 50 ms | 8.3 % |
| **#3 → PC (USART2, 115200)** | 15 B | 10 ms | 13.0 % |

---

## 2. 공통 패킷 규격 (설계 담당)

모든 보드가 같은 헤더 [`common/smartink_protocol.h`](common/smartink_protocol.h) 하나로 패킷을 만들고 해석합니다.

```
+------+------+------+-----+--------------+------+
| 0xAA | 0x55 | TYPE | LEN | PAYLOAD[LEN] | CRC8 |
+------+------+------+-----+--------------+------+
  SOF 2B         └──── CRC-8 계산 범위 ────┘
```

| TYPE | 송신 → 수신 | LEN | PAYLOAD |
|---|---|---|---|
| `0x01` TOUCH | STM32 #1 → #3 | 6 | seq, x(u16), y(u16), touch |
| `0x02` PRESSURE | STM32 #2 → #3 | 4 | seq, pressure(u16), press |
| `0x03` MODE | Arduino → #3 | 3 | seq, mode(0 펜 / 1 지우개), options(bit0 음소거, 나머지 확장용 예약) |
| `0x10` SENSOR | #3 → PC | 10 | seq, x, y, pressure, press, touch, flags |

설계 원칙
- **CRC-8** (다항식 0x07, 초기값 0x00)을 TYPE~PAYLOAD에 적용, 수신 측은 다시 계산해 비교
- 구조체를 메모리 그대로 보내지 않고 **바이트 순서를 정해 직렬화** (리틀엔디언) → 보드·컴파일러마다 패딩이나 엔디언이 달라도 같은 값으로 해석
- **seq 번호**로 누락 확인, TOUCH의 `touch` 필드로 "펜을 뗀 상태"와 "통신 단절"을 구분
- `options` 필드에 예약 비트를 두어 규격 변경 없이 기능 확장 (음소거 기능을 이 비트로 추가)

SENSOR flags: `DRAW` (touch && press && 모드 유효) · `TOUCH_STALE` · `PRESS_STALE` · `MODE_STALE` · `ERASER` · `MUTE` · `RX_ERROR`

---

## 3. STM32 #3 메인 보드 구현 포인트 ([stm32_3/smartink_stm3.c](stm32_3/smartink_stm3.c))

### ① ISR은 1바이트 저장만, 해석은 메인 루프
세 경로(SPI2 · USART1 · USART3)가 동시에 들어오므로 **ISR은 받은 바이트를 경로별 256 B 링 버퍼에 넣고 즉시 종료**합니다 ([L159](stm32_3/smartink_stm3.c#L159), [L222](stm32_3/smartink_stm3.c#L222)).
메인 루프가 링 버퍼를 꺼내 **상태 기계 파서**([`pkt_parser_feed`](common/smartink_protocol.h#L199))로 SOF → TYPE → LEN → CRC를 검사합니다. 통과한 패킷만 내부 상태에 반영하고, 실패하면 오류 카운터를 올린 뒤 다음 SOF를 다시 찾아 **스스로 복구**합니다.

```c
void smartink_loop(void) {
    while (rx_ring_get(&s_rx_spi,   &b)) feed(&s_parser_spi,   b, now);
    while (rx_ring_get(&s_rx_mode,  &b)) feed(&s_parser_mode,  b, now);
    while (rx_ring_get(&s_rx_press, &b)) feed(&s_parser_press, b, now);
    spi_resync();
    ...
}
```

### ② SPI 비트 밀림 복구: 패킷마다 재동기화 ([L534](stm32_3/smartink_stm3.c#L534))
SPI는 UART와 달리 바이트마다 시작 비트가 없어서, 잡음으로 클럭이 하나 빠지거나 더해지면 **이후 모든 바이트의 비트 위치가 어긋나고 SOF(AA 55)조차 찾지 못합니다.**
그래서 패킷이 끝날 때마다(새 바이트를 다 처리했고 NSS가 HIGH) **SPI를 껐다 켜서 다음 패킷을 항상 첫 비트부터** 받고, 파서에 남은 잘린 패킷은 오류로 버립니다. 오류가 나도 그 패킷 하나만 잃고 다음 패킷부터 정상 수신됩니다.

```c
SPI2->CR1 &= ~SPI_CR1_SPE;     // 비트 카운터 초기화
SPI2->CR1 |=  SPI_CR1_SPE;
if (s_parser_spi.state != 0) { s_parser_spi.errors++; s_parser_spi.state = 0; }
```

### ③ 데이터별 Timeout (STALE 처리)
서로 다른 주기로 오는 데이터가 끊겼을 때 **이전 값이 계속 쓰이지 않도록** 종류별 유효 시간을 둡니다.

| 데이터 | 전송 주기 | Timeout | 끊겼을 때 |
|---|---|---|---|
| 좌표 | 10 ms | 50 ms | `TOUCH_STALE`, 필기 궤적 오염 방지 |
| 필압 | 10 ms | 250 ms | 압력 0 처리 → 필기 · 필기음 정지 |
| 모드 | 50 ms | 200 ms | `MODE_STALE`, **DRAW 해제** (잘못된 모드로 필기 방지) |

### ④ UART 보레이트를 실제 버스 클럭으로 계산
USART1은 APB2(72 MHz), USART2/3은 APB1(36 MHz)을 쓰므로 실제 버스 클럭을 읽어 BRR을 계산했습니다 ([L128](stm32_3/smartink_stm3.c#L128)).
USART1 19200 bps: BRR 3750 (오차 0 %) / USART2·3 115200 bps: BRR 313 → 115016 bps (오차 0.16 %)

### ⑤ 5 V ↔ 3.3 V 직결 고려
Arduino(5 V) TX를 STM32 PA10에 직접 연결하므로, 5 V를 견디는 FT 핀 조건(내부 풀업/풀다운 OFF)에 맞춰 PA10을 **floating input**으로 설정했습니다. USART3 RX(PB11)는 3.3 V 보드끼리 연결이라 풀업 입력으로 두었습니다.

---

## 4. 필압 연동 필기음: PWM + DMA 오디오 (제안 · 구현)

좌표 · 필압 수집에 더해 **연속 오디오 출력**을 넣어 DMA의 쓰임새를 분명히 보여 주자는 기능을 제안하고 구현했습니다.

- **DMA 더블 버퍼링**: TIM1 64 kHz PWM, 음원 샘플 16 kHz 갱신. DMA1 채널 5가 512샘플 순환 버퍼를 TIM1 CCR1로 자동 전송하고, **Half/Transfer Complete 인터럽트**([L278](stm32_3/smartink_stm3.c#L278))가 오면 메인 루프가 방금 다 재생한 256샘플 절반을 채웁니다 ([`audio_fill`](stm32_3/smartink_stm3.c#L330)). CPU는 샘플마다가 아니라 **16 ms마다 한 번** 개입합니다.
- **필압 → 소리**: FSR 300~1500을 0~1로 정규화. 음량 = 0.05 + 0.95 × 필압², 0.55 이상 강한 음 / 0.45 이하 약한 음 (**히스테리시스**로 경계 떨림 방지). 전환 시 **150 ms 크로스페이드**, 블록 안 음량 선형 보간으로 클릭 잡음 제거
- **음원**: 직접 녹음한 WAV → 16 kHz 8 bit로 변환해 Flash에 저장 (약 54 KB). 짧은 강한 음이 반복돼 들리지 않도록 "강한 음 ↔ 음량을 키운 약한 음"을 번갈아 재생
- **출력 회로**

| 부품 | 값 | 역할 |
|---|---|---|
| 분압 저항 | 10 kΩ / 1 kΩ | PWM 전압을 낮춰 LM386(이득 20) 입력 포화 방지 |
| 저역통과 커패시터 | 22 nF | 차단 주파수 약 8 kHz: 음성 대역 통과, 64 kHz 반송파 감쇠 |
| 결합 커패시터 | 1 µF | 평균 1.65 V 직류 성분 차단 |
| LM386 + 8 Ω 스피커 | 5 V | 증폭 · 출력 |

---

## 5. Arduino 모드 컨트롤러 · PC 웹 뷰어

- **Arduino** ([arduino/smartink_arduino](arduino/smartink_arduino/smartink_arduino.ino)): 30 ms 디바운싱한 버튼으로 PEN/ERASER 전환, RGB LED를 PWM으로 제어 (PEN 녹색 (0,180,0), ERASER 주황 (255,70,0)), SoftwareSerial 19200 bps로 MODE 패킷을 50 ms마다 전송 (#3 쪽 timeout 판정의 기준)
- **웹 뷰어** ([web/smartink_web.html](web/smartink_web.html)): 브라우저 **Web Serial API**로 ST-LINK 가상 COM 포트에 연결해 SENSOR 패킷을 JavaScript로 파싱하고 필기 · 지우개 · 모드 상태를 캔버스에 표시

| PC 웹 뷰어 | ERASER 동작 전 → 후 |
|---|---|
| ![](docs/images/web_viewer.png) | ![](docs/images/eraser_before.jpg) ![](docs/images/eraser_after.jpg) |

---

## 6. 팀 검증 결과

**DMA vs Polling CPU 사용률** (DWT 사이클 카운터로 측정, 1,000 samples/s 동일 조건, STM32 #1 · #2 팀원 측정)

| 보드 | DMA | Polling |
|---|---|---|
| STM32 #1 터치 | 12.2~12.9 % | 35.1~36.9 % |
| STM32 #2 필압 | **0.3 %** | 96.2~96.3 % (980 samples/s, 일부 샘플 누락) |

| STM32 #1 DMA (CPU 12.9 %) | STM32 #1 Polling (CPU 36.9 %) |
|---|---|
| ![](docs/images/cpu_touch_dma.jpg) | ![](docs/images/cpu_touch_polling.jpg) |

**손떨림 필터** (STM32 #1, Python 시뮬레이션 후 C 펌웨어와 4,850회 결과 일치 확인): 속도 적응형 EMA로 정지 떨림 0.26 → **0.07 mm**, 지연 4 ms 유지

![필터별 필기 결과 비교](docs/images/filter_comparison.jpg)

| 스마트 펜 구조 | 3D 모델 | 실물 |
|---|---|---|
| ![](docs/images/pen_cross_section.png) | ![](docs/images/pen_3d_model.jpg) | ![](docs/images/pen_photo.jpg) |

---

## 폴더 구조

```
common/smartink_protocol.h   # 보드 간 공통 패킷 규격 (내 담당)
stm32_3/                     # 메인 보드: 수신·파싱·통합·PC 전송·필기음 (내 담당)
arduino/smartink_arduino/    # PEN/ERASER 버튼, RGB LED, 모드 패킷 송신 (내 담당)
web/smartink_web.html        # PC 웹 뷰어, Web Serial (내 담당)
stm32_1/                     # 터치패널 좌표 측정, ADC+DMA, 손떨림 필터 (팀원)
stm32_2/                     # FSR 필압 측정, ADC+DMA (팀원)
docs/images/
```

빌드: 각 STM32 코드는 STM32CubeIDE 프로젝트(Nucleo-F103RB)의 `Core/Src`, `Core/Inc`에 넣어 빌드합니다. CubeMX에서 USART1/3, SPI2, TIM1/2, DMA는 활성화하지 않습니다(IRQHandler 중복 방지). Arduino 스케치는 `common/smartink_protocol.h`를 스케치 폴더에 복사한 뒤 빌드합니다.
