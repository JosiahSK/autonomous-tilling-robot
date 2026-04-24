# Throttle Control System

## Mechanism Design

- MG995 Servo Motor
- - 3D-printed rack and pinion
  - - Steel throttle cable connects rack to engine throttle lever
    - - Manual override lever for emergency takeover
     
      - ---

      ## Mechanical Calculation

      Total throttle cable travel: 2.5 cm
      Servo rotation: 0 to 180 (pi radians)

      Using arc length formula:
      s = r * theta
      r = s / theta = 2.5 / pi = 0.8 cm

      Pinion gear radius = 0.8 cm (3D printed)

      ---

      ## Servo Control Code (ESP32)

      ```cpp
      #include <ESP32Servo.h>

      Servo throttleServo;
      const int SERVO_PIN = 18;

      void setup() {
          throttleServo.attach(SERVO_PIN);
          throttleServo.write(0); // Idle
      }

      void setThrottle(int percent) {
          int angle = map(percent, 0, 100, 0, 180);
          throttleServo.write(angle);
      }
      ```

      ---

      ## Throttle Positions

      | Servo Angle | Throttle % | Engine State |
      |-------------|-----------|--------------|
      | 0 | 0% | Idle |
      | 45 | 25% | Low speed |
      | 90 | 50% | Medium speed |
      | 135 | 75% | High speed |
      | 180 | 100% | Full throttle |
      
