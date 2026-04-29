# Bluetooth Cassette Adapter Project

이 프로젝트는 블루투스 오디오 수신기 기능을 가진 카세트 어댑터 개발 프로젝트입니다.

## 프로젝트 구조
- `firmware/`: ESP32-S3 기반 펌웨어 소스 코드 (ESP-IDF 예정)
- `hardware/`: KiCad 회로도 및 PCB 레이아웃 파일
- `docs/`: 설계 문서, 데이터시트, 참고 자료
- `plans/`: 구현 계획서 (Gemini CLI 관리)

## 펌웨어 주요 기능 (Phase 1)
1. Bluetooth A2DP Sink (오디오 스트리밍)
2. AVRCP (곡 정보 수신 및 제어)
3. I2S DAC (PCM5102A) 오디오 출력
4. SPI E-paper 디스플레이 제어
5. Hall 센서 모션 감지 알고리즘

## 개발 환경
- Framework: ESP-IDF v5.x (권장)
- Language: C / C++
