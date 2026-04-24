# Testing

## Bench Tests

| Test | Result |
|------|--------|
| Throttle servo full sweep | PASS - 0 to 180 in 0.4s |
| Throttle cable travel | PASS - 2.5 cm measured |
| LiDAR scan rate | PASS - 10 Hz confirmed |
| GPS fix time | PASS - under 60s cold start |
| Serial RPi to ESP32 | PASS - stable at 115200 baud |
| LiFePO4 under load | PASS - stable at 23.8V |

---

## Field Tests

| Test | Status | Notes |
|------|--------|-------|
| Forward driving | Done | Stable at 0.3 m/s |
| Obstacle stop | Done | Stops at 50 cm |
| GPS logging | Done | approx 3 m drift observed |
| Engine throttle | Done | Smooth control |
| Tilling blade | Done | Effective on soft soil |
| Autonomous nav | In progress | Nav2 integration ongoing |

---

## Known Issues

| Issue | Fix Planned |
|-------|-------------|
| GPS drift on cloudy days | EKF fusion / RTK upgrade |
| LiDAR ground reflection noise | Height-based filtering |
| Engine vibration affects IMU | Vibration damping mount |
