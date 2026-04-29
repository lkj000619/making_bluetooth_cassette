# Bluetooth Cassette Adapter - Project Instructions

## Architectural Principles
- **Modularity**: 펌웨어는 기능별로 모듈화되어야 함 (bt_sink, audio_output, display_manager, sensor_monitor).
- **Event-Driven**: 각 모듈은 FreeRTOS 큐와 이벤트를 통해 비동기적으로 통신함.
- **Power Efficiency**: 배터리 기반 장치이므로, Wi-Fi는 비활성화하고 Bluetooth Low Energy 및 Classic Bluetooth 최적화에 집중함.

## Technical Standards
- **Framework**: ESP-IDF v5.x 이상 사용.
- **Language**: C11 및 C++17 (필요 시) 사용.
- **Naming Convention**: 
    - 함수/변수: `snake_case`
    - 타입/구조체: `PascalCase_t`
    - 매크로: `UPPER_SNAKE_CASE`
- **Error Handling**: 모든 ESP API 호출은 `ESP_ERROR_CHECK()` 또는 적절한 에러 핸들링 로직을 포함해야 함.

## Hardware Mapping (Initial)
- **I2S DAC**:
    - BCK: GPIO 1
    - WS: GPIO 2
    - DATA: GPIO 3
- **E-paper (SPI)**:
    - MOSI: GPIO 11
    - SCK: GPIO 12
    - CS: GPIO 10
    - DC: GPIO 9
    - RST: GPIO 8
    - BUSY: GPIO 7
- **Hall Sensors**:
    - Left Reel: GPIO 4 (Interrupt)
    - Right Reel: GPIO 5 (Interrupt)
