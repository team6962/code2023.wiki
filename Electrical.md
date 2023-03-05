# Wiring Diagram
![REV Robotics PDH Wiring Diagram ](https://2589213514-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-Mkh6svOZ8GctMkXj5PD%2Fuploads%2FJ0Kt8SlIjGfFrN6pVBsq%2Fcontrol%20system%20rev.png?alt=media&token=f9f7a86f-acd0-4f89-aa43-5cb32da561b9)

# Power Distribution Hub (PDH)
- [Instructions](https://docs.revrobotics.com/rev-11-1850/getting-started-with-the-power-distribution-hub/wiring-the-power-distribution-hub)

# Radio
- _MUST_ be wired either to the `VRM` or to the [REV Radio Power Module](https://www.revrobotics.com/rev-11-1856/)
- We prefer the `Radio Power Module` because it uses a more stable [Ethernet](https://github.com/Team6962RobotiX/RN4/wiki/Ethernet-and-Networking) connection.
- The `VRM` or `Radio Power Module` _MUST_ be wired to a specific port on the `PDH`. (See the game manual).

# Limelight(s)
- _MUST_ be wired directly to the `PDH` or via a [REV PoE Injector Cable](https://www.revrobotics.com/rev-11-1210/)
- We prefer the `PoE Injector Cable` because it uses a more stable [Ethernet](https://github.com/Team6962RobotiX/RN4/wiki/Ethernet-and-Networking) connection.
- Can be wired to any `PDH` port not in use for something else, and needs appropriate circuit breaker (5A, 10A, 20A, etc)

# RoboRIO
- _MUST_ be wired directly to the `PDH` to the specific port reserved for it (see the game manual).

# Ethernet Switch (SW-005)
- Can be wired to any `PDH` port not in use for something else.
- Can probably be wired to the `VRM` in a pinch, since the [spec sheet](https://www.brainboxes.com/files/catalog/product/SW/SW-005/documents/SW-005-datasheet.pdf) says it shouldn't need much amperage:
  - `1.1 Watts Max : 220 mAmps@+5VDC/36mAmps@+30VDC` 
- [Product Page](https://www.brainboxes.com/product/industrial-ethernet-switches/fast-ethernet/sw-005)

