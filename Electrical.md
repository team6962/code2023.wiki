# Radio
- _MUST_ be wired either to the `VRM` or to the [REV Radio Power Module](https://www.revrobotics.com/rev-11-1856/)
- We prefer the `Radio Power Module` because it uses a more stable [Ethernet](https://github.com/Team6962RobotiX/RN4/wiki/Ethernet-and-Networking) connection.
- The `VRM` or `Radio Power Module` _MUST_ be wired to a specific port on the `PDP`. (See the game manual).

# Limelight(s)
- _MUST_ be wired directly to the `PDP` or via a [REV PoE Injector Cable](https://www.revrobotics.com/rev-11-1210/)
- We prefer the `PoE Injector Cable` because it uses a more stable [Ethernet](https://github.com/Team6962RobotiX/RN4/wiki/Ethernet-and-Networking) connection.
- Can be wired to any `PDP` port not in use for something else, and needs appropriate circuit breaker (5A, 10A, 20A, etc)

# RoboRIO
- _MUST_ be wired directly to the `PDP` to the specific port reserved for it (see the game manual).

# Ethernet Switch (SW-005)
- Can be wired to any `PDP` port not in use for something else.
- Can probably be wired to the `VRM` in a pinch, since the [spec sheet](https://www.brainboxes.com/files/catalog/product/SW/SW-005/documents/SW-005-datasheet.pdf) says it shouldn't need much amperage:
  - `1.1 Watts Max : 220 mAmps@+5VDC/36mAmps@+30VDC` 
- [Product Page](https://www.brainboxes.com/product/industrial-ethernet-switches/fast-ethernet/sw-005)

