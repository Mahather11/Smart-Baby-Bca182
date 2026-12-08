# BCA182 Project 1 — Smart Baby Monitoring System
## Goal
Monitor an infant's environment and alert caregivers on anomalies.
Classroom prototype — NOT a medical device.
## Monitored signals
- Temperature (AHT10): safe 20–38 °C
- Humidity (AHT10): safe 30–75 %
- Light + proximity (AP3216C): obstruction detection
- Motion (ICM20608): sleep / wake events
- Cry detection (ES8388 + mic + int8 CNN)
## Alert logic (hysteresis: 2 consecutive readings out of range)
high_temp, low_temp, high_humid, low_humid, obstruction,
movement, cry (prob > 0.70 for 2 of last 3 windows)
## Architecture
sensors → STM32F407 (FreeRTOS, 5 tasks) → RW007 → FastAPI → SQLite
→ web dashboard + Android app (Jetpack Compose + FCM)
## Upload cadence
JSON every 5 s with header X-API-Key; audio on cry detection only.
## Non-goals
Cloud-hosted (LAN is fine), medical-grade accuracy, battery power.
