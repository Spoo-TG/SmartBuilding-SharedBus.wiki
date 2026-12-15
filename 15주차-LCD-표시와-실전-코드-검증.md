# 15주차 · 2026-12-08 ~ 12-15 · LCD 표시와 실전 코드 검증

> **[기록용]** 이 주차에 한 일을 남긴 기록이다. 현재 기준은 [[핀 배치와 배선]] · [[설정]] · [[아두이노 코드]]를 본다.
> LCD 핀은 [[핀 배치와 배선]]에 반영했다. 시연 모드, 팬 동작 변경, `Mega_Main` 코드는 아직 기준 문서에 반영하지 않았다.

## 목표

1. 메가에 LCD를 달아 중재·명령 과정을 화면에 보여 준다.
2. 실전 코드(`Mega_Main` + `Nano_Main`)에서 남은 미검증 항목(화재 끼어들기, 시연 모드 화재 순서)을 확인한다.
3. 시연 때 쓸 전원 구성을 정한다.

## 결과 요약

| 날짜 | 할 일 | 결과 |
|---|---|---|
| 12-08 | 메가에 LCD 1602A 추가 (`Mega_Main` 변경, `LCD_Test` 새로 작성) | ✔ REQ·건물 상태, GRANT·CMD 표시 |
| 12-08 | 시연 모드 추가 (`d` 키) | ✔ |
| 12-08 | 팬 동작을 "마지막 조작 우선"으로 변경 | 코드 변경. 전체 동작은 미검증 |
| 12-08 | 실전 코드에서 다른 노드가 대기 중일 때 화재 끼어들기 | ✔ |
| 12-08 ~ 12-15 | 시연 모드 화재 순서 (GRANT → 명령 4개) | ✔ (확인 날짜 기록 없음) |
| 12-08 ~ 12-15 | 시연 전원 구성 변경 | 어댑터 계획 → 메가 노트북 USB + 나노 1대 USB. 이 구성에서 화재 순간 장치 동작은 미검증 |

Nano ①~⑥은 12-04 `Nano_Main` 그대로다. 이번 주에는 `Mega_Main`만 바꿨다.

## 진행 순서

### 1. LCD 1602A (12-08)

메가에 4비트로 연결했다. LCD만 따로 시험하는 `LCD_Test`(메가)를 새로 만들었다.

| LCD 핀 | 연결 |
|---|---|
| RS | 메가 D28 |
| E | 메가 D29 |
| D4 · D5 · D6 · D7 | 메가 D30 · D31 · D32 · D33 |
| RW · VSS · K | GND |
| VDD | 5V |
| A (백라이트) | 저항 → 5V |
| V0 | 명암 조절 |

기존 메가 핀(D4, 18, 19, D22~D27)과 겹치지 않는다. 자세한 표는 [[핀 배치와 배선]].

LCD 화면

| 줄 | 예 | 뜻 |
|---|---|---|
| 윗줄 | `REQ 1-3-5- FIRE` | REQ 선 상태(요청 중인 노드 번호, 아니면 `-`)와 건물 상태 `OK` · `GAS` · `FIRE` · `EXT` |
| 아랫줄 | `GRANT S3 OPEN` | 허가받은 노드와 그 보고로 일어난 일 |
| 아랫줄 | `CMD   S4 RED` | 메가가 보내는 명령 |
| 아랫줄 | `GRANT -  WAIT` | 요청을 보여 주며 기다리는 중 |

### 2. 시연 모드 (12-08)

`d` 키로 켜고 끈다. 켤 때 기본은 켜짐이다.

| 항목 | 시연 모드 켜짐 | 꺼짐 (12-04 동작) |
|---|---|---|
| 허가 | 요청을 LCD에 **2초** 보여 준 뒤 허가. 화재(S1)도 같다 | 바로 허가 |
| 슬롯 | 2초 | 1초 |
| 명령 | 허가 뒤 GRANT 줄을 2초 보여 주고, 명령을 **2초 간격으로 하나씩** 보내며 LCD에 표시 | 한 번에 보냄 |
| 버스 | 명령이 끝날 때까지 메가가 버스를 쥐고 있어 다른 요청은 기다린다 | 슬롯 1초 |

시리얼 키: `d`를 더했다. 나머지 `p s y r z Z`는 그대로다.

### 3. 팬 동작 변경: 마지막 조작 우선 (12-08)

| 조작 | 12-04 | 12-08 |
|---|---|---|
| 가스 감지 / 해제 | 가스 상태와 수동 상태를 따로 기억 | 감지 → 켜짐, 해제 → 꺼짐 |
| S6 팬 버튼 | 수동 켜기/끄기 | 지금 상태의 반대 |
| 화재 중 | 항상 켜짐, 팬 버튼 무시 | 같음 |
| 소화 후 | 가스·수동 상태대로 | 가스 상태대로 |

### 4. 실전 코드 검증

| 항목 | 결과 |
|---|---|
| 다른 노드가 대기 중일 때 화재 끼어들기 (12-08) | ✔ 진행 중인 슬롯이 끝난 뒤 S1이 대기 중인 노드보다 먼저 허가됨 |
| 시연 모드 화재 순서 | ✔ GRANT → 명령 4개가 아래 순서로 나옴 |

| 순서 | 내용 | 장치 |
|---|---|---|
| 1 | GRANT S1 (화재 보고) | — |
| 2 | 명령 S4 | 빨강 |
| 3 | 명령 S3 | 문 열림 |
| 4 | 명령 S5 | 1층 |
| 5 | 명령 S6 | 팬 켜짐 |

- 1글자 코드로는 11-27, 12-02에 화재 끼어들기를 확인했다. 이번에는 실전 코드(9바이트 프레임) 기준이다.

### 5. 시연 전원 구성 변경

| 항목 | 내용 |
|---|---|
| 이전 계획 (12-04) | 5V 4A 어댑터 → DC 잭 터미널 → 빵판 레일 |
| 변경 | **노트북 USB를 메가에** 꽂고, **나노 1대에 USB를 하나 더** 꽂는다 (나노 번호: 확인 후 기입) |
| 화재 순간 장치 동작 (이 구성) | 미검증 |

- 메가 USB 하나로는 서보가 돌지 않았던 기록은 [[14주차 노드 6대 중재]] 10절.

### 6. 그 밖에

- 장치가 움직인 뒤 LCD 글자가 깨진 적이 있다. 메가 리셋 버튼을 누르면 정상으로 나온다. 자동 복구(주기적으로 LCD 다시 설정)는 넣지 않기로 했다.
- 서보에는 위치 센서가 없다. 명령한 각도로 움직이지만, 문이 실제로 움직였는지는 시스템이 알지 못한다.
- 나노 ③은 켜질 때 잠깐 닫힘 위치(170°)로 간다. 시작 각도를 열림으로 바꿀지는 정하지 않았다.

### 7. 최종 상태 사진 (12-08)

| 사진 | 설명 |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-wiring-all.webp" width="360" alt="wiring-all"> | 메가와 빵판 3개(나노 6대) 배선. 선은 케이블 타이로 묶었다 |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-lcd-display.webp" width="360" alt="lcd-display"> | 메가 LCD 1602A. 윗줄 `REQ ------ GAS`, 아랫줄 `GRANT S4 EXTING` |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-s4-rgb-led.webp" width="360" alt="s4-rgb-led"> | S4 소화 표시 RGB LED (평상시 초록) |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-s2-gas-pot.webp" width="360" alt="s2-gas-pot"> | S2 가스 모의 가변저항 (B10K) |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-s6-fan.webp" width="360" alt="s6-fan"> | S6 환기 팬 |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-s5-elevator-shaft.webp" width="360" alt="s5-elevator-shaft"> | S5 승강기 통로와 카 |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-s5-elevator-motor.webp" width="360" alt="s5-elevator-motor"> | S5 승강기 모터 28BYJ-48 (건물 위, 실을 감는 축) |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-s3-door.webp" width="360" alt="s3-door"> | S3 출입문 (경첩, 뒤쪽에 서보) |
| <img src="https://raw.githubusercontent.com/wiki/Spoo-TG/SmartBuilding-SharedBus/images/w14-node-buttons.webp" width="360" alt="node-buttons"> | 노드 버튼 6개 (빵판 2개에 3개씩) |

## 아직 확인하지 않은 것 (미검증)

- 팬 "마지막 조작 우선" 동작 전체
- LCD를 연결한 상태에서 오래 켜 두었을 때 동작
- 노트북 USB + 나노 USB 구성에서 화재 순간(서보·승강기·팬 동시) 장치 동작

## 문제와 해결

| 증상 | 원인 | 해결 |
|---|---|---|
| 장치가 움직인 뒤 LCD 글자가 깨짐 (12-08) | 확인 못 함 | 메가 리셋 버튼 |
