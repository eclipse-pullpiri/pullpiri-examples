<!--
SPDX-FileCopyrightText: Copyright 2026 LG Electronics Inc.
SPDX-License-Identifier: Apache-2.0
-->

# QoSNetworkSimulator

이 예제는 무선 대역폭이 부족해질 때 Pullpiri가 Model의 중요도와 다운로드
기한에 따라 대역폭을 어떻게 나누는지 보여 줍니다. 그래프용 가상 수치가 아니라
Linux 네트워크를 통과하는 실제 송수신량(TCP 또는 UDP)을 관측합니다. 다만 차량 이동과
4G/5G 환경은 실험용 에뮬레이션이며, 실제 모뎀이나 차량에 연결되는 예제는 아닙니다.

## 기본 Model 유형은 4가지입니다

CONFIG에는 다음 4가지 Model 유형이 있으며 기본적으로 모두 Deploy가 선택됩니다.
이름과 QoS Level은 사용자가 바꿀 수 있습니다. 아래 이름은 코드의 기본 표시값입니다.

| 기본 이름 | 용도 | 기본 QoS Level | Max rate | Download |
|---|---|---|---:|---:|
| `EmergncyLocation` | 긴급 위치 정보 트래픽 | Emergency | 7 Mbps | 0 MB: 연속 전송 |
| `VideoPhone` | 영상 통화 트래픽 | Realtime | 15 Mbps | 0 MB: 연속 전송 |
| `VideoStream` | 영상 스트리밍 트래픽 | BestEffort | 30 Mbps | 0 MB: 연속 전송 |
| `ADMapDownload` | 도착 전 지도 다운로드 | Deadline | 80 Mbps | 500 MB |

**Model 유형 수**와 **Pullpiri에 배포되는 Model 수**는 다릅니다. Model 유형마다
Original과 QoS 비교군에 송신 워커와 수신 워커가 하나씩 필요하므로, 4가지 유형을 모두 켜면
`4가지 Model 유형 × 2개 비교군 × 송신/수신 2개 = 16개`의 워커가 만들어집니다.
이 중 Pullpiri에 배포를 요청(artifact API)하는 것은 QoS 비교군의 Model 4개뿐입니다
(Download는 수신 Model, Upload는 송신 Model). 나머지 12개는 SimulatorControl이 직접 만듭니다.
외부 Simulator Pod 3개(무선 Simulator 1개, DDS Publisher·Receiver 2개)도 직접 만들므로
실험 워커는 모두 19개입니다.
DDS Simulator는 가상 차량의 속도와 목적지 도착 예상 시간(ETA)을 실험망과 분리된 전용 DDS 경로
(`10.254.0.0/30`)로 보내며, Pullpiri는 수신한 ETA를 Deadline의 남은 시간으로 사용합니다.
Deploy를 일부 해제하면 선택한 Model 유형 수에 비례해 Model 수도 줄어듭니다.

CONFIG에는 Model마다 **Traffic Generator** 카드가 있습니다. 여기서 Protocol(TCP/UDP),
TCP 혼잡 제어(BBR, CUBIC, Reno), 송신 최대 속도를 정합니다. UDP 송신은 수신 쪽이 알려 준
손실률에 맞춰 속도를 조절하며(UDP rate adaptation, 기본값 켜짐), 실제 UDP 서비스와 같은 방식입니다.
이 기능을 끄면 손실을 무시하고 무선 링크를 계속 가득 채우므로 QoS로도 다른 Model을 보호할 수 없습니다.
트래픽 생성기는 `traffic_gen.py`입니다.

## 무엇을 비교하나요?

- **Original**: Network 문서의 `wanQoS` 없이 동일한 워커를 실행하는 비교군입니다.
- **QoS / Pullpiri**: 차량 쪽 Model(Download는 수신, Upload는 송신)의 Network 문서 `wanQoS`를 등록하여 제품 배분기가 대역폭을 나눕니다.
- 두 비교군은 같은 무선 용량 설정을 사용하지만 큐와 손실은 독립적입니다.
  따라서 한 번의 실행 결과만으로 성능 개선이나 기한 내 완료를 보장할 수는 없습니다.

예를 들어 무선 용량이 20 Mbps로 줄면 Emergency 7 Mbps를 먼저 처리하고 Realtime에
남은 13 Mbps를 배분합니다. 그 순간에는 Deadline과 BestEffort의 목표 할당이 0일 수
있습니다. 용량이 회복되면 남은 다운로드 크기와 시간에 맞춰 Deadline 수요를 다시
계산합니다. 화면의 할당 목표와 실제 수신 속도는 손실·재전송 때문에 다를 수 있습니다.

**Deadline은 부하 분산(Load Balancing)용 Priority입니다.** 지도처럼 큰 다운로드를 받는 동안
현재 무선 대역폭으로 서비스 중인 다른 Model의 대역폭을 최대한 지키기 위해, 기한 안에 끝내는 데
필요한 속도(`남은 크기 ÷ 남은 시간`)만 받습니다. 남는 용량이 있을 때만 그보다 빨리 받습니다.

## Simulator 화면

Web은 제품 QoS를 설명하고 비교하기 위한 Simulator이며 실제 서비스 배포의 필수 구성요소가
아닙니다. 아래 캡처는 화면 구성을 보여 줍니다. 캡처 속 수치는 촬영 시 설정이므로
실행 시에는 문서의 기본값과 저장한 CONFIG를 기준으로 확인하세요.

### Web Dashboard

![Original과 Pullpiri의 QoS를 비교하는 Web Dashboard](docs/images/overview.png)

두 비교군의 실제 RX, 할당 목표, 다운로드 진행률을 함께 확인합니다. Internal은
수집된 호출 활동을 보여 주며, 할당 목표가 실제 처리량이나 완료 시간을 보장하지는 않습니다.

### CONFIG Settings

![Model QoS와 무선 용량 및 주행 조건을 지정하는 CONFIG](docs/images/configuration.png)

배포할 Model, QoS 등급, 선택적 Min, 다운로드 크기, Traffic Generator(Protocol, TCP 혼잡 제어, 송신 최대 속도)와 무선·주행 조건을
지정합니다. 각 항목은 [CONFIG 사용법](CONFIGURATION_KO.md)에서 설명합니다.
이 화면은 Simulator 조건을 설정하는 것이며 실제 네트워크 인터페이스를 생성·배치하는 도구는 아닙니다.

## 테스트할 수 있는 것

| 테스트 | CONFIG | 확인할 것 |
|---|---|---|
| 용량이 줄 때의 우선순위 보호 | 4G/5G 범위(기본 경로 4G → 5G → 4G → 5G) 또는 Min/Max를 같게 한 고정 용량 | QoS 비교군의 Emergency, Realtime RX를 Original과 비교 |
| 무선 손실 | 무선별 PER(%), 0~100 | 모든 Model의 RX와 Deadline 완료 여부 |
| 유휴 대역폭 대여와 회수 | 상위 Model의 송신 최대 속도를 낮추거나 고정 용량 사용 | QoS 상태의 `borrowing`(`state`, `poolKbit`, `borrowedKbit`), `kernelCeilMbps` |
| Deadline | Deadline Model의 Download(MB), 재생 배속 | 수신 바이트, `secondsLeft`, 수신 완료 카운터 |
| 전송 방식 동작 | Traffic Generator: Protocol, BBR / CUBIC / Reno, UDP rate adaptation | 같은 QoS에서 흐름마다 반응이 어떻게 다른지 |
| 방향 | Download 또는 Upload | Downlink는 WAN bridge의 HTB, Uplink는 모뎀 인터페이스의 HTB |
| 선점된 흐름의 회복 | Emergency + Realtime보다 낮은 고정 4G(예: 15 Mbps) 뒤 고정 5G | Deadline 흐름이 다시 10 Mbps를 넘는 데 걸린 시간 |

이 예제로 다루지 않는 것: 실제 모뎀이나 차량, nightly와 `bpf-linker` 없이 빌드한 이미지의 eBPF 경로(이때는 대체(CLI) 분류기를
씁니다), HTB Burst 설정, 작은 예산에서 4가지를 넘는 Model 유형, 반복 재현성(Min과 Max가 같지 않으면 4G/5G 용량 순서는 무작위입니다).

## 지금까지 수행한 테스트

아래 실행은 [eclipse-pullpiri/pullpiri#562](https://github.com/eclipse-pullpiri/pullpiri/pull/562)의 HTB + fq_codel 변경으로,
실험실 호스트 1대에서 2026년 12월에 했습니다. 표시한 곳은 두 번째 실험실 호스트(LXC)가 같은 종류의 실행을 보고한 내용입니다.
설정: 75초 실행(거리 2.5 km, 속도 Min = Max = 120 km/h, 재생 1×), Deadline Model은 TCP 125 MB, 나머지 세 Model은 UDP(rate
adaptation 켬), 고정 용량을 적지 않은 경우 4G 8~25 Mbps / 5G 50~100 Mbps가 3초마다 변합니다.
QoS 비교군의 Deadline 수신량(MB, 실행마다 한 값, TCP BBR)입니다.

| 조건 | 선점 하한 1 KB/s | 선점 하한 8 KB/s |
|---|---|---|
| PER 0 % | 57.1, 0.2 | 122.3, 115.1, 123.0 |
| PER 1 % | 0.2, 125.0 | 125.0, 106.2, 119.9 |
| PER 3 % | 59.8, 125.0 | 119.6, 125.0, 92.6 |
| 처음 18초 고정 4G 15 Mbps 뒤 고정 5G 80 Mbps, PER 3 % | 0.2, 0.2, 0.2 | 119.5, 119.6, 118.2 |

- TCP BBR에서 Deadline 흐름이 1 KB/s 하한에 약 18초 머물면, 용량이 돌아온 뒤에도 일부 실행에서 0 Mbps 근처에 멈췄습니다. 두 번째
  호스트가 `ss -ti`로 기록했는데, 하한 1 KB/s에서는 BBR pacing rate가 약 7.5 kbit/s에 머물렀고 8 KB/s에서는 약 8초 뒤 벗어났습니다
  (각 통제 실행 3회: 0.18 / 51.2 / 0.17 MB 대 90.0 / 122.2 / 121.8 MB).
- TCP CUBIC에서는 하한 차이가 없었습니다(고정 용량 실행에서 약 27 MB, PER 3 %가 한계).
- 하한 8 KB/s의 9회 실행에서 Emergency는 모두 Original보다 많이 받았고 Realtime은 8회였습니다. VideoStream(BestEffort)은 모든
  실행에서 적게 받았습니다(PER 3 %에서 약 72~74 % 적음). 두 번째 호스트는 이 감소의 절반가량을 시뮬레이터의 UDP rate
  adaptation 탓으로 보았습니다(`UDP_LOSS_HOLD` 2 %가 PER 3 %보다 낮음). adaptation을 끄면 VideoStream은 더 받았지만
  Emergency에 대한 QoS의 이점은 사라졌습니다.
- 하한 8 KB/s의 9회 중 Deadline이 125 MB를 완료한 것은 2회였습니다. **기한 내 완료는 보장되지 않습니다.**
- 두 번째 호스트는 Upload(PER 0 / 1 / 3 %와 고정 용량 실행)도 실행했고, 첫 호스트에서는 nightly와 `bpf-linker`로 빌드한 이미지가
  3회 실행에서 eBPF 분류기(`ebpf-model-wan-ip`, TCX)를 보고했습니다.

한계: 조건당 2~3회 실행, 무작위 용량 순서, 대부분 대체(CLI) 분류기, 한 번의 실행은 개선의 증거가 아닙니다. 자세한 내용과 제품 쪽
측정은 [제품 Network QoS](https://github.com/eclipse-pullpiri/pullpiri/blob/main/doc/guides/network-qos_KO.md)를 참고하세요.


## 문서 안내

1. [설치 및 초기 설정](INSTALL_RUN_KO.md): 준비물, 빌드, 서비스 설정과 첫 실행 순서입니다.
   Podman 컨테이너 실행은 [Podman 실행 안내](container/CONTAINER_KO.md)를 참고하세요.
2. [화면과 CONFIG 사용법](CONFIGURATION_KO.md): 4가지 Model 유형의 설정, 비교군, 그래프를 읽는 방법입니다.
3. [전송 YAML 조회](YAML_VIEW_KO.md): 실제 API 요청과 외부 Simulator 정보를 구분합니다.
4. [제품 Network QoS](https://github.com/eclipse-pullpiri/pullpiri/blob/main/doc/guides/network-qos_KO.md): 제품 인터페이스와 지원 범위입니다.

[English overview](README.md)도 제공합니다. Web 접속 주소는 `config/web.conf`에서 설정합니다.

## 실험 전 알아둘 제한

표준 커널의 HTB class와 fq_codel 리프로 보장 속도와 상한을 적용하고 쓰지 않는 대역폭을 빌려 쓰므로 커널 패치가 필요하지 않습니다.
할당이 0이어도 TCP 연결을 유지할 수 있도록 8 KB/s(64 kbit/s)의 하한을 두므로 완전한 차단은 아닙니다(eclipse-pullpiri/pullpiri#562의 HTB 변경 전에는 1 KB/s).
그래프를 만들기 위해 ACK를 따로 주입하거나 수신 Model의 읽기를 중단하는 방식은 쓰지 않습니다.
이 관리 화면은 인증 없는 HTTP로 제공되므로 접근이 통제된 실험망에서만 사용하세요.
