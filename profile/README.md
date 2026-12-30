<p align="center">
  <img src="korvena-logo.png" alt="Korvena" width="320">
</p>

<p align="center"><b>Physical AI for machines: a small AI that runs on the machine, offline, and cannot break your rules.</b></p>

Describe a machine and its rules in one file. Korvena runs an open model on a Raspberry Pi, a Jetson or your laptop, and checks every action the model picks against your limits before it reaches the hardware. If a check fails, the action does not happen.

### Open source

- **[korvena-edge](https://github.com/korvena/korvena-edge)**: the on-device runtime (Apache-2.0). Safety checks, web playground, offline voice, MCP for Claude and Cursor, Modbus/serial/MQTT/CAN/ROS 2 adapters, and 59 DIY kits you can run in a simulator before you wire anything.

### Try it

```bash
git clone https://github.com/korvena/korvena-edge && cd korvena-edge
pipx install .
korvena-edge run --device kits/library/desk-rover/device.json
```

### More

- [getkorvena.com](https://getkorvena.com): describe a machine in plain words, simulate it in 3D, fine-tune on your manuals, manage a fleet
- [DIY kits](https://getkorvena.com/marketplace) and the [community gallery](https://getkorvena.com/marketplace)
- [Security reports](https://getkorvena.com/security)
- [LinkedIn](https://www.linkedin.com/company/getkorvena)
