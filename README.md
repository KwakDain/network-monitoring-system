# 네트워크 모니터링 시스템

서버 자원과 네트워크 지표를 수집하고 장애 징후를 확인하는 모니터링 프로젝트입니다.

> 2026.05–2026.08 팀 프로젝트의 설계 및 담당 업무를 정리한 포트폴리오 문서입니다. 현재 원본 소스 코드는 포함되어 있지 않습니다.

## 주요 기능

- CPU, Memory, Disk, 트래픽, 지연시간, 패킷 손실률 수집
- 서버별 최신 상태 및 측정 이력 조회
- WebSocket 기반 실시간 상태 전달
- 임계값 기반 INFO, WARNING, CRITICAL 경보

## 시스템 구성

```mermaid
flowchart LR
    A[Agent] --> B[NATS]
    B --> C[Spring Boot]
    C --> D[(Redis)]
    C --> E[(MySQL)]
    C --> F[REST API]
    C --> G[WebSocket]
    F --> H[Dashboard]
    G --> H
```

## 담당 영역

3인 팀에서 백엔드 설계 및 개발을 담당했습니다. 아키텍처와 DB 구조 설계, 수집 데이터의 저장·조회, 실시간 상태 전달 및 경보 기능을 중심으로 진행했습니다.

## 주요 설계 사항

- 최신 상태는 Redis, 측정 이력은 MySQL로 분리하여 조회 목적에 맞게 접근
- 지표별 임계값을 바탕으로 경보의 심각도 구분
- 공통 메시지 형식을 기반으로 Agent, 백엔드, 대시보드 연동

## 기술 스택

Java, Spring Boot, MySQL, Redis, NATS, Docker, REST API, WebSocket
