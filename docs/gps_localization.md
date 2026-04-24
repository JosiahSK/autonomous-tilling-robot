# GPS Localization

## Module: NEO-6M

| Parameter | Value |
|-----------|-------|
| Protocol | NMEA 0183 |
| Interface | UART 9600 baud |
| Position accuracy | approx 2.5 m CEP |
| Update rate | 1 Hz default |

---

## ROS 2 GPS Node

```python
import serial, pynmea2, rclpy
from rclpy.node import Node
from sensor_msgs.msg import NavSatFix

class GPSNode(Node):
    def __init__(self):
        super().__init__('gps_node')
        self.pub = self.create_publisher(NavSatFix, '/gps/fix', 10)
        self.ser = serial.Serial('/dev/ttyAMA0', 9600, timeout=1)
        self.create_timer(1.0, self.read_gps)

    def read_gps(self):
        line = self.ser.readline().decode('utf-8', errors='ignore')
        if line.startswith('$GPRMC'):
            try:
                msg_parsed = pynmea2.parse(line)
                fix = NavSatFix()
                fix.latitude = msg_parsed.latitude
                fix.longitude = msg_parsed.longitude
                fix.header.stamp = self.get_clock().now().to_msg()
                self.pub.publish(fix)
            except Exception as e:
                self.get_logger().warn(str(e))
```

---

## Planned Improvements

| Upgrade | Benefit |
|---------|---------|
| RTK GPS | Centimetre accuracy |
| EKF fusion | Smooth, drift-free position |
| Geofencing | Keep robot in field boundary |
