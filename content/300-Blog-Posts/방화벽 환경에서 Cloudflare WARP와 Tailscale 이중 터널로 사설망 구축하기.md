---
title: 방화벽 환경에서 Cloudflare WARP와 Tailscale 이중 터널로 사설망 구축하기
date: 2026-12-05
tags:
  - network
  - tailscale
  - cloudflare-warp
  - wireguard
  - macos
  - linux
  - troubleshooting
description: 사내·학교 방화벽이 Tailscale 제어 서버를 차단할 때, Cloudflare WARP(WireGuard)와 Homebrew tailscaled를 조합해 우회 메시 네트워크를 구축하는 원리와 실전 가이드
---

> 사내, 학교, 공용 와이파이처럼 특정 VPN이나 제어 도메인을 차단하는 네트워크 환경에서도 내 맥북, 집 서버, 리눅스 워크스테이션을 하나의 Tailscale 사설망(`100.64.0.0/10`)으로 묶는 방법과 그 과정에서 마주치는 네트워크 핵심 개념을 정리했습니다.

---

## 1. 문제 진단: 왜 Tailscale이 오프라인에 묶일까?

Tailscale이 동작하려면 두 가지 경로가 모두 열려 있어야 합니다.

1. **Control Plane (제어 평면)**: `controlplane.tailscale.com` (HTTPS 443)
   - 기기 인증, 키 교환, 다른 기기의 IP/DERP 위치 목록(네트워크 맵) 동기화 담당
2. **Data Plane (데이터 평면)**: UDP P2P 직접 통신 또는 DERP 릴레이 서버(`derp*.tailscale.com`)
   - 실제 패킷(SSH, HTTP 등)을 주고받는 통로

### 진단 커맨드

```bash
# 1) 현재 Tailscale 상태 및 헬스체크 확인
tailscale status

# 2) UDP / NAT / DERP 릴레이 상태 확인
tailscale netcheck

# 3) 제어 서버 vs 로그인/릴레이 서버 도달 여부 분리 테스트
curl -I -m 5 https://controlplane.tailscale.com
curl -I -m 5 https://login.tailscale.com
```

방화벽 환경에서는 종종 `login.tailscale.com`이나 UDP STUN은 정상인데 **`controlplane.tailscale.com`만 Connection timed out**이 발생하는 경우가 있습니다. 이 경우 제어 평면이 막혀 기기가 계속 `offline` 상태로 남게 됩니다.

---

## 2. 1차 함정: Cloudflare WARP가 연결 중(`Connecting`)에서 멈출 때

제어 서버 차단을 우회하기 위해 Cloudflare WARP를 설치하면, 최신 macOS 클라이언트에서는 기본 터널 프로토콜이 **MASQUE (HTTP/3, UDP 8095 포트)** 로 설정되어 있는 경우가 많습니다.

하지만 엄격한 방화벽에서는 8095 포트가 막혀 WARP 자체가 연결 중 상태에서 멈추고 DNS(`127.0.2.2`)만 꼬이는 현상이 발생할 수 있습니다.

### 해결: 터널 프로토콜을 `WireGuard`로 변경

```bash
# WARP CLI 경로 (macOS 기준)
WARP_CLI="/Applications/Cloudflare WARP.app/Contents/Resources/warp-cli"

"$WARP_CLI" registration new
"$WARP_CLI" tunnel protocol set WireGuard
"$WARP_CLI" connect
"$WARP_CLI" status
```

`Status update: Connected / Network: healthy`가 출력되면 WARP 터널(`utun` 인터페이스)이 방화벽을 통과해 정상 연결된 것입니다.

---

## 3. 2차 함정: WARP는 붙었는데 왜 macOS `Tailscale.app`은 여전히 막힐까?

WARP 연결 후 `curl https://controlplane.tailscale.com`은 `HTTP/2 302`로 정상 응답하는데, 정작 **GUI `Tailscale.app`은 여전히 타임아웃(`no route to host` 등)**으로 연결되지 않는 현상이 발생합니다.

이유는 **macOS의 `Network Extension` 동작 방식** 때문입니다.

```mermaid
flowchart LR
    subgraph App["1. 기존 GUI Tailscale.app (실패)"]
        direction LR
        T1["Tailscale.app<br/>(NEPacketTunnelProvider)"] -->|"다른 VPN(utun) 우회<br/>물리 인터페이스로 직행"| EN0_1["en0 (Wi-Fi)"]
        EN0_1 -->|"방화벽 차단"| FW1["controlplane.tailscale.com ❌"]
    end

    subgraph CLI["2. Homebrew tailscaled (성공)"]
        direction LR
        T2["tailscaled<br/>(일반 Go 데몬)"] -->|"OS 기본 라우팅 테이블 따름"| WARP["Cloudflare WARP<br/>(WireGuard utun)"]
        WARP -->|"암호화 터널 통과"| FW2["controlplane.tailscale.com ✅"]
    end
```

* **GUI `Tailscale.app` (App Store / Standalone)**: macOS `NEPacketTunnelProvider` 기반으로 동작합니다. 자기 패킷이 다른 VPN 터널로 루프되는 것을 막기 위해 소켓을 물리 인터페이스(`en0`)에 직접 바인딩하는 특성이 있어, **WARP 터널을 건너뛰고 방화벽에 그대로 막힙니다.**
* **Homebrew `tailscaled` (CLI 데몬)**: 일반 macOS 프로세스로 동작하므로 OS 기본 라우팅 테이블을 그대로 따릅니다. 따라서 모든 제어·통신 트래픽이 **자연스럽게 WARP 터널(`utun`)을 타고 방화벽을 통과**합니다.

---

## 4. 전체 아키텍처: 이중 터널 (WARP 안에 Tailscale)

결론적으로 **WARP가 방화벽을 뚫는 "외투" 역할**을 하고, **그 안에서 `tailscaled`가 내 기기들을 연결하는 "내선 망" 역할**을 맡는 이중 터널 구조가 됩니다.

```mermaid
flowchart TB
    Local["내 MacBook 앱 / 터미널"] -->|"100.64.0.x 또는<br/>SOCKS5 127.0.0.1:1055"| TS["tailscaled (Tailscale 데몬)"]
    TS -->|"제어 및 피어 패킷"| WARP["Cloudflare WARP (WireGuard)"]
    WARP -->|"암호화된 UDP/WireGuard"| FW["사내·학교 방화벽 통과"]
    FW --> CP["Tailscale Control Plane ✅"]
    FW --> Home["집 Home Server (100.64.0.20)"]
    FW --> Linux["같은 망 Linux PC (100.64.0.30)<br/>(동일하게 WARP 경유)"]
```

---

## 5. 실전 구축 가이드

### A. macOS 설정

#### 1) 기존 GUI 앱 종료 및 Homebrew `tailscale` 설치

```bash
osascript -e 'quit app "Tailscale"'
brew install tailscale
```

#### 2) 방식 선택: `userspace` 임시 테스트 vs `utun` 시스템 서비스(권장)

**옵션 1. `userspace-networking` 모드 (`sudo` 불필요, 프록시 방식)**

로컬 프록시 포트를 열어서 원하는 앱만 Tailscale 망에 태울 수 있습니다.

```bash
mkdir -p ~/.local/state/tailscale

# 백그라운드 데몬 실행
/opt/homebrew/opt/tailscale/bin/tailscaled \
  --tun=userspace-networking \
  --state="$HOME/.local/state/tailscale/tailscaled.state" \
  --socket="$HOME/.local/state/tailscale/tailscaled.sock" \
  --socks5-server=127.0.0.1:1055 \
  --outbound-http-proxy-listen=127.0.0.1:1056 &

# 로그인 및 연결
/opt/homebrew/bin/tailscale --socket="$HOME/.local/state/tailscale/tailscaled.sock" up
```

* SSH 접속 시 프록시 경유 예시:
  ```bash
  ssh -o ProxyCommand="nc -X 5 -x 127.0.0.1:1055 %h %p" user@100.64.0.20
  ```

**옵션 2. 시스템 데몬 영구 등록 (`utun` 가상 랜카드 생성, 권장)**

재부팅 후에도 `ssh 100.64.0.20`처럼 프록시 옵션 없이 바로 쓰려면 `brew services`로 등록합니다.

```bash
sudo brew services start tailscale
sudo /opt/homebrew/bin/tailscale up
```

---

### B. 같은 네트워크의 Linux 기기 설정

Linux는 macOS처럼 `Network Extension` 제약이 없기 때문에, WARP를 `WireGuard` 모드로 연결한 뒤 `tailscaled`만 재시작하면 바로 동작합니다.

```bash
# 1) Cloudflare WARP 등록 및 WireGuard 연결
warp-cli registration new
warp-cli tunnel protocol set WireGuard
warp-cli connect

# 2) Tailscale 데몬 재시작 및 로그인
sudo systemctl restart tailscaled
sudo tailscale up
```

---

## 6. 네트워크 리소스 제어 및 트레이드오프

이중 터널 환경에서는 필요에 따라 트래픽 경로와 리소스를 세밀하게 조절할 수 있습니다.

| 조절 항목 | 제어 방법 | 특징 / 참고 사항 |
| :--- | :--- | :--- |
| **특정 앱만 Tailscale 태우기** | `userspace-networking` + SOCKS5(`127.0.0.1:1055`) | 프록시를 지정한 앱만 사설망 사용, 나머지는 영향 없음 |
| **특정 IP/도메인 WARP 제외** | `warp-cli tunnel ip` / `warp-cli tunnel host` | 사내·학교 내부망이나 대용량 트래픽을 일반 와이파이로 분리 가능 *(단, Tailscale 제어 서버 대역은 WARP 경유 유지 필요)* |
| **인터넷 출구(Exit Node) 전환** | 집 서버에서 `--advertise-exit-node` 활성화 | 특정 작업 시 집 IP로 인터넷 출구 변경 가능 |
| **전송 속도/대역폭 제한** | `rsync --bwlimit`, `scp -l` 또는 macOS `dnctl` + `pfctl` | WARP/Tailscale 자체에는 속도 상한(QoS) 내장 옵션이 없음 |
| **필요 시 즉시 해제** | `warp-cli disconnect` | 일반 작업 시 원래 와이파이 속도로 즉시 복귀 |

### 고려할 점 (Trade-offs)

* **이중 암호화 오버헤드**: WireGuard(WARP) 내부에 WireGuard(Tailscale)가 중첩되므로 MTU 감소와 약간의 지연시간(latency) 증가가 발생합니다.
* **배터리 및 CPU**: 유휴 상태에서는 CPU 1% 미만, 메모리 수십 MB 수준으로 가볍지만, 대용량 파일 전송을 장시간 수행할 때는 단일 터널 대비 CPU 사용량이 소폭 늘어납니다.
