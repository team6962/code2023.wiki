# Wiring Diagram
![Ethernet Wiring Diagram](https://docs.limelightvision.io/en/latest/_images/wiring.jpg)

# Wiring Notes
- Always wire all devices to a central hub, rather than directly into the radio (unless it's a test chassis with only a radio and a RoboRIO).
- Use a non-PoE hub, since the FRC components don't support normal PoE voltages and instead require lower voltage supplied by custom FRC injectors like the [REV PoE Injector Cable](https://www.revrobotics.com/rev-11-1210/) and [REV Radio Power Module](https://www.revrobotics.com/rev-11-1856/)
- Use PoE when possible (Radios, Limelights, etc) instead of electrical wiring to the PDP since Ethernet is more a more stable connection (it "clicks" in place, etc).
- _Never_, *ever*, plug the PoE side into a RoboRIO (or any other device not designed for PoE)! It will kill it.
- Use good wiring standards, such as good strain relief, to ensure components stay connected.

# IP Addresses
- Manually configure IP addresses rather than allowing dynamic assignment
  - `10.69.62.1`   Radio
  - `10.69.62.2`   RoboRIO
  - `10.69.62.11`  Limelight 1
  - `10.69.62.12`  Limelight 2
  - ... etc ...