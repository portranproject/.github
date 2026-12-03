<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/portran-slogan-dark-transparent.png">
    <img src="./assets/portran-slogan-light-transparent.png" alt="PortRAN — Passive security for the 5G RAN" width="560">
  </picture>
</p>

# PortRAN

PortRAN은 5G 가상화 무선 접속망(vRAN)의 제어평면에서 위협을 탐지하는 프로젝트입니다. 기지국 중앙 장치(CU)에서 eBPF로 표준 인터페이스인 F1-C와 N2의 메시지를 수동 관측하고, 단말별 연결 상태 변화와 셀별 지표를 바탕으로 이상 징후를 찾습니다. 관제자는 Grafana에서 경보가 발생한 시점의 연결 시도·성공 건수를 살펴보고 탐지 근거를 확인할 수 있습니다.

## PortRAN 설치 및 실행

[main](https://github.com/portranproject/main)은 PortRAN의 계측 엔진과 탐지 엔진을 설치하고 함께 실행하는 통합 저장소입니다. CU가 동작하는 Ubuntu 24.04 호스트에서 [사전 준비](https://github.com/portranproject/main#prerequisites)를 마친 뒤 다음 명령을 실행하세요.

```sh
git clone https://github.com/portranproject/main.git
cd main/portran-project
./build.sh
./run.sh
```

`build.sh`에서는 빌드된 엔진 묶음을 내려받는 방법과 소스에서 빌드하는 방법 중 하나를 선택합니다. `run.sh`에서는 관측할 네트워크 환경을 설정하고 두 엔진을 시작합니다. 대시보드를 사용하는 경우 경보와 지표를 보낼 수집 주소도 이 단계에서 지정할 수 있습니다.

## 테스트베드 가상 머신 이미지

CU가 동작하는 호스트가 없어도 PortRAN을 실행해 볼 수 있도록, 5G 테스트베드를 CU와 DU 가상 머신 이미지로 묶어 [v1.0.0 릴리스](https://github.com/portranproject/main/releases/tag/v1.0.0)에 배포합니다. 무선 장비 없이 ZMQ로 단말과 기지국을 연결하며, PortRAN 실행 파일과 공격 재현 도구가 이미지에 들어 있습니다.

| 이미지 | 구성 | 크기 |
| --- | --- | --- |
| CU | Open5GS 코어, OCUDU CU, PortRAN 솔루션(실행 파일) | 8.3 GiB |
| DU | OCUDU DU, 공격별로 미리 빌드한 OAI 단말, 공격 재현 도구 | 5.7 GiB |

두 이미지 모두 Ubuntu 24.04(x86_64) 기반의 VMDK입니다. 릴리스에서 이미지 조각과 `SHA256SUMS`, `assemble.sh`를 한 폴더에 내려받아 다음 명령을 실행하면, 체크섬을 대조한 뒤 조각을 이미지로 합칩니다. 두 이미지를 모두 합치려면 약 28 GiB의 여유 공간이 필요합니다.

```sh
bash assemble.sh        # CU, DU 모두
bash assemble.sh cu     # CU만
```

가상 머신 설정, 첫 로그인, 테스트베드 실행 순서는 릴리스에 첨부된 `README.md`를, 포함된 오픈소스의 라이선스는 `THIRD_PARTY_NOTICES.md`를 참고하세요.

> 이 테스트베드는 연구와 교육을 위한 것입니다. 공격 재현 도구는 테스트베드 안에서만 사용하세요.

## 구성 요소별 저장소

| 구분 | 저장소 | 역할 |
| --- | --- | --- |
| 계측 | [telemetry](https://github.com/portranproject/telemetry) | F1AP·NGAP·RRC·NAS 메시지를 해석해 단말별 이벤트를 만들고, 셀별 연결 시도와 실패를 집계합니다. |
| 탐지 | [detection](https://github.com/portranproject/detection) | 단말 이벤트와 셀 지표에 탐지 규칙을 적용해 경보를 생성하고, 판정에 사용한 근거를 기록합니다. |
| 관제 | [dashboard](https://github.com/portranproject/dashboard) | 경보와 지표를 수집해 Grafana에서 셀별 연결 현황과 탐지 결과를 시간대별로 보여줍니다. |
| 공격 도구 | [ran-attack-reproducers](https://github.com/portranproject/ran-attack-reproducers) | 격리된 테스트베드에서 탐지 엔진의 동작을 검증할 수 있는 시나리오를 제공합니다. 테스트베드 DU 이미지에 포함되어 있습니다. |

[PortRAN의 모든 저장소 보기 →](https://github.com/orgs/portranproject/repositories)
