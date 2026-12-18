# Network Bonding | 네트워크 본딩

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Version](https://img.shields.io/badge/Version-v0.0.2-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue)
![Language](https://img.shields.io/badge/Language-C%23-purple)
![Peak Speed](https://img.shields.io/badge/Measured%20Peak-1.85%20Gbps-brightgreen)

## 소개 | Overview

Windows 환경에서 유선 LAN과 스마트폰 USB 테더링 등 서로 다른 인터넷 회선을 동시에 사용하고, 실제 전송 성능을 측정하는 개인 네트워크 연구 프로젝트입니다.

This project explores simultaneous use and performance measurement of multiple network connections on Windows.

## 실험 환경 | Test Environment

| 항목 | 구성 |
|---|---|
| 운영체제 | Windows 11 Pro |
| CPU | Intel Core i5-12400F |
| RAM | DDR4 32GB |
| 개발 환경 | C# / .NET |
| 유선 회선 | KT 1Gbps |
| 모바일 회선 | Samsung Galaxy S26, 5G USB 테더링 |
| 측정 도구 | Ookla Speedtest CLI 1.2.0.84, PowerShell |

## 측정 결과 | Results

**측정일: 2026-12-18 · 국내 MOACK Data Center (서버 ID: 67564)**

| 항목 | KT 유선 | 5G USB 테더링 |
|---|---:|---:|
| Speedtest 다운로드 | 776.66 Mbps | 907.02 Mbps |
| Speedtest 업로드 | 870.29 Mbps | 74.71 Mbps |
| 지연시간 | 3.431 ms | 20.115 ms |

두 회선에서 Speedtest를 동시에 실행하고, Windows 네트워크 어댑터의 수신 바이트 증가량을 약 1초 간격으로 기록한 결과 **최대 순간 합산 수신 속도 1,848.64 Mbps**를 관측했습니다.

> 이 수치는 서로 다른 두 회선의 동시 수신량을 합산한 값입니다. 단일 TCP 연결 또는 단일 파일 다운로드에서 1.85Gbps를 달성했다는 의미는 아닙니다. 어댑터 수신량에는 테스트 외 트래픽과 프로토콜 오버헤드가 포함될 수 있습니다.

## 프로젝트 정보 | Project Info

- 현재 상태: 개인 연구 및 개발 진행 중
- 공개 버전: v0.0.2
- 소스 코드: 미공개
- 시작: 2026년 12월
- 개발자: **keuaang**
