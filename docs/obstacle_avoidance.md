# Obstacle Avoidance

## Sensor: RPLiDAR A1

| Parameter | Value |
|-----------|-------|
| Range | 0.15 m to 12 m |
| Scan rate | 10 Hz |
| Interface | USB/UART |

---

## Mounting: 30 Downward Tilt

Tilting the LiDAR down allows detection of ground-level obstacles like rocks and soil mounds - not just upright objects.

---

## Detection Logic

```python
SAFE_DISTANCE = 0.5  # metres

def scan_callback(self, msg):
    ranges = msg.ranges
    n = len(ranges)
    front = list(ranges[:30]) + list(ranges[n-30:])
    valid = [r for r in front if msg.range_min < r < msg.range_max]

    cmd = Twist()
    if valid and min(valid) < SAFE_DISTANCE:
        cmd.linear.x = 0.0  # Stop
    else:
        cmd.linear.x = 0.3  # Move forward

    self.cmd_pub.publish(cmd)
```

---

## Response Table

| Scenario | Robot Action |
|----------|-------------|
| Path clear | Continue forward |
| Obstacle < 0.5m front | Stop immediately |
| Obstacle left | Steer right (planned) |
| Obstacle right | Steer left (planned) |
