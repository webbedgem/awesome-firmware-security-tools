# IoT Penetration Testing Tools

IoT penetration testing checks a connected device from end to end: hardware, firmware, radio, network services, apps and cloud. This page lists open source tools for each layer. Test only devices you own or have written permission to assess.

Back to [Awesome Firmware Security and Analysis Tools](README.md)

## Tools by layer

| Layer | What to check | Start with |
|---|---|---|
| Hardware | Debug ports, readable flash, boot settings | flashrom, Depthcharge |
| Firmware | Secrets, outdated components, weak hardening | unblob, EMBA |
| Radio | Pairing, encryption, replay | Ubertooth, HackRF |
| Network services | Open ports, default logins, exposed interfaces | Nmap, RouterSploit |
| Industrial and vehicle buses | Unauthenticated commands | See the related lists below |

## Methods and standards

- [OWASP IoT Security Testing Guide](https://github.com/OWASP/owasp-istg) - Test cases organized by device component. The best starting method.
- [OWASP Firmware Security Testing Methodology](https://github.com/scriptingxss/owasp-fstm) - Nine-stage method for the firmware part.
- [OWASP ISVS](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS) - Requirements to test against, currently a release candidate.

## Hardware and boot

- [flashrom](https://github.com/flashrom/flashrom) - Reads and verifies flash chips.
- [Depthcharge](https://github.com/nccgroup/depthcharge) - Toolkit for assessing U-Boot. *(no commits in 2+ years)*

## Firmware

- [unblob](https://github.com/onekey-sec/unblob) - Recursive extraction for 78+ formats.
- [EMBA](https://github.com/e-m-b-a/emba) - Automated analysis and reporting.
- [FirmAE](https://github.com/pr0v3rbs/FirmAE) - Automated emulation of router and camera firmware.
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Disassembler and decompiler for manual review.

## Radio

- [Ubertooth](https://github.com/greatscottgadgets/ubertooth) - Bluetooth experimentation platform with a Bluetooth Low Energy sniffer.
- [HackRF](https://github.com/greatscottgadgets/hackrf) - Open source software-defined radio.
- [KillerBee](https://github.com/riverloopsec/killerbee) - Tools for testing Zigbee and IEEE 802.15.4 networks. *(no commits in 2+ years)*

## Network services

- [Nmap](https://github.com/nmap/nmap) - Port and service discovery.
- [RouterSploit](https://github.com/threat9/routersploit) - Exploitation framework for embedded devices.

## Practice targets

- [IoTGoat](https://github.com/OWASP/IoTGoat) - Deliberately insecure OpenWrt-based firmware.
- [DVRF](https://github.com/praetorian-inc/DVRF) - Deliberately vulnerable router firmware. *(no commits in 2+ years)*

## Testing services

- [Finite State IoT penetration testing](https://finitestate.io/services/iot-penetration-testing) † - Commercial testing for connected-product manufacturers, from the company the list maintainer works for.
- [Praetorian IoT penetration testing](https://www.praetorian.com/services/iot-penetration-testing/) - Commercial testing service.

## Related lists

- [Awesome Connected Things Security](https://github.com/v33ru/awesome-connected-things-sec) - Large collection covering protocols, hardware and training.
- [Awesome Industrial Protocols](https://github.com/Orange-Cyberdefense/awesome-industrial-protocols) - Security resources for industrial network protocols.
- [Awesome CAN Bus](https://github.com/iDoka/awesome-canbus) - CAN tools for vehicle testing.

## FAQ

**How is an IoT penetration test different from a network penetration test?**
The tester has physical access to the device. That adds hardware attacks, firmware extraction and radio testing, which a network test never touches.

**Can a scanner replace a penetration test?**
No. Scanners find known components and common mistakes. A tester chains weaknesses together and shows what an attacker could do.
