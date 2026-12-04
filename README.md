
# Network Bonding | 네트워크 본딩

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Version](https://img.shields.io/badge/Version-v0.0.2-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue)
![Language](https://img.shields.io/badge/Language-C%23-purple)
![Speed](https://img.shields.io/badge/Aggregate%20Speed-800%2B%20Mbps-green)

## 프로젝트 소개 | Overview

유선 LAN, Wi-Fi, 스마트폰 모바일 네트워크 등 여러 네트워크 회선을 동시에 활용하여 대역폭을 확장하는 기술 연구 프로젝트입니다.

기존의 단일 네트워크 연결 방식에서 벗어나 다중 네트워크 환경의 성능, 안정성 및 효율성을 연구합니다.

An experimental research project exploring multi-network bandwidth aggregation using Ethernet, Wi-Fi, and mobile networks on Windows.

## 연구 목표 | Research Goals

- 다중 네트워크 회선 동시 활용
- 네트워크별 전송 성능 분석
- TCP 연결 및 전송 효율 최적화
- 다중 스마트폰 테더링 실험
- 합산 전송 속도 1Gbps 돌파
- 실제 단일 연결 본딩 기술 구현
- 네트워크 장애 대응 및 안정성 개선

## 시스템 구조 | Architecture

```mermaid
flowchart TD
    A[Ethernet] --> D[Network Aggregation]
    B[Wi-Fi] --> D
    C[Mobile Tethering] --> D
    D --> E[Performance Measurement]
    E --> F[Research Results]
```

## 실험 환경 | Test Environment

| 항목 | 사양 |
|---|---|
| 운영체제 | Windows 11 Pro |
| CPU | Intel Core i5-12400F |
| RAM | DDR4 32GB |
| GPU | NVIDIA GeForce RTX 4060 |
| 개발 언어 | C# / .NET |
| 유선 네트워크 | KT Internet |
| 모바일 장치 | Samsung Galaxy |

## 초기 실험 결과 | Preliminary Results

| 항목 | 결과 |
|---|---|
| 다중 회선 동시 측정 | 성공 |
| 합산 전송 속도 | 800 Mbps 이상 |
| 단일 연결 본딩 | 검증 예정 |
| 장시간 안정성 | 검증 예정 |

현재 측정 결과는 여러 네트워크 연결의 합산 전송 속도입니다. 단일 TCP 연결에서 동일한 성능을 달성했다는 의미는 아닙니다.

상세 실험 조건과 측정 자료는 추가 검증 후 공개할 예정입니다.

## 개발 현황 | Development Status

### v0.0.2

- [x] 네트워크 인터페이스별 측정
- [x] 다중 네트워크 동시 측정
- [x] 회선별 성능 비교
- [x] TCP 설정 실험
- [ ] 측정 정확도 개선
- [ ] 서버 요청 제한 대응
- [ ] 실시간 성능 그래프
- [ ] 실제 네트워크 본딩 구현

## 향후 계획 | Roadmap

### Phase 1 — 측정 시스템 안정화

- 측정 정확도 개선
- 오류 처리 및 안정성 개선
- 반복 실험 및 데이터 수집

### Phase 2 — 다중 회선 확장

- 추가 네트워크 장치 연결
- 다중 스마트폰 테더링
- 1Gbps 이상 합산 전송 속도 실험

### Phase 3 — 네트워크 본딩 구현

- 다중 경로 전송
- 단일 연결 대역폭 통합
- 네트워크 장애 대응

## 연구 자료 | Research Materials

실험 사진, 영상, 측정 데이터 및 기술 문서는 순차적으로 공개할 예정입니다.

## 프로젝트 상태 | Project Status

현재 개인 기술 연구 및 개발 단계입니다.

소스 코드는 아직 공개하지 않으며, 연구 과정과 실험 결과를 중심으로 공개합니다.

## 개발자 | Developer

**keuaang**

Independent Technology Research & Development

---

Started in December 2026.
