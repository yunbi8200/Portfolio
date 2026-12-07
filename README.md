# Embedded Firmware Portfolio · 임윤비

**경희대학교 전자공학과** 4학년 (2027.02 졸업 예정) · 임베디드 펌웨어 / 하드웨어 인터페이스

여러 보드가 함께 동작하는 시스템에서 **보드 간 통신 규격을 바이트 단위로 설계하고, 깨진 데이터를 끝까지 추적해 원인을 찾는 일**을 좋아합니다.
MCU 레지스터를 직접 다루며 인터럽트 · DMA · 직렬 통신(UART / SPI / I²C)으로 실시간 데이터를 안정적으로 주고받는 펌웨어를 만들어 왔습니다.

---

### 📌 Projects

| 프로젝트 | 내용 | 내 역할 | 핵심 기술 |
|---|---|---|---|
| [**다중 보드 자동 감시 · 표적 조준 시스템**](embedded-target-tracking/) | Arduino 4대가 감지 · 판단 · 표시 · 조준을 분담하고 두 포탑이 레이저로 교차 조준 · [시연 영상](https://youtu.be/OpTgW8evwVk) | **중앙 제어기 펌웨어** (세 통신의 허브, 판단 로직) | UART · SPI 슬레이브 · I²C(TWI 레지스터) 동시 운용, 48B 프레임 + CRC-8, 짧은 ISR + 이중 버퍼, 비차단 루프 |
| [**SmartInk 스마트 필기 시스템**](smartink-pen-system/) | STM32 3대 + Arduino로 터치 좌표 · 필압 · 모드를 통합해 PC 웹에 필기, 필압 연동 필기음 출력 | **메인 보드(STM32 #3)**, 공통 패킷 규격, 필기음(PWM+DMA), Arduino · 웹 뷰어 | HAL 없는 레지스터 제어, 링 버퍼 + 상태 기계 파서, SPI 재동기화, DMA 더블 버퍼 오디오, Web Serial |

**주요 경험 키워드**
- **통신 프로토콜 설계**: SOF / TYPE / LEN / PAYLOAD / CRC 패킷, 시퀀스 번호 기반 수락 확인, 리틀엔디언 직렬화, 데이터별 timeout
- **통신 트러블슈팅**: SoftwareSerial 인터럽트가 SPI 수신을 지연시켜 CRC 오류가 나던 문제 → 하드웨어 UART로 분리해 해결 / SPI 비트 밀림 → 패킷 단위 재동기화
- **실시간 처리**: ISR 최소화, 이중 버퍼 · 링 버퍼, DMA (ADC 수집 · PWM 오디오), 비차단 메인 루프

---

### 🛠 Skills

| 분야 | 내용 |
|---|---|
| Embedded | STM32 (F103, 레지스터 직접 제어), Arduino / AVR ATmega328P, UART · SPI · I²C, Interrupt, Timer, ADC, DMA, PWM |
| Language | C / C++, Python, Verilog, MATLAB, JavaScript |
| HW / 계측 | 오실로스코프, DC 전원, 함수발생기, DMM, LCR 미터 · PSpice, LTspice, ANSYS Q3D |
| Tools | STM32CubeIDE, Arduino IDE, Git |

---

### 📁 이 저장소 구성

```
├── embedded-target-tracking/   # Project 1: 다중 보드 자동 감시·표적 조준 시스템 (중앙 제어기 펌웨어, 프로토콜 문서)
└── smartink-pen-system/        # Project 2: SmartInk 스마트 필기 시스템 (STM32·Arduino 펌웨어, 웹 뷰어)
```
