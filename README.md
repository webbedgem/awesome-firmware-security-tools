# Awesome Firmware Security and Analysis Tools

Firmware analysis tools unpack a device's firmware image, show what is inside, and test it for weaknesses. This list covers IoT, embedded and PC platform firmware, and follows the order an assessment usually runs.

> **Who maintains this:** Isaac ([@webbedgem](https://github.com/webbedgem)), who works in marketing at [Finite State](https://finitestate.io), a vendor of commercial product security software. Finite State sells a product in this space, so its links are marked † and held to the same [inclusion rules](CONTRIBUTING.md) as everyone else's. Competitors are listed. Corrections and additions are welcome by pull request.
>
> Test only devices and images you own or have permission to assess.

**In this repo:** [First look at a firmware image](first-look.md) · [IoT penetration testing tools](iot-penetration-testing.md)

## Contents

- [Firmware assessment workflow](#firmware-assessment-workflow)
- [Extraction and unpacking](#extraction-and-unpacking)
- [Automated firmware analysis tools](#automated-firmware-analysis-tools)
- [IoT firmware security guides](#iot-firmware-security-guides)
- [Reverse engineering](#reverse-engineering)
- [Emulation and rehosting](#emulation-and-rehosting)
- [Fuzzing](#fuzzing)
- [UEFI and platform firmware](#uefi-and-platform-firmware)
- [Secure boot and updates](#secure-boot-and-updates)
- [Firmware SBOMs and components](#firmware-sboms-and-components)
- [Practice targets](#practice-targets)
- [Commercial IoT firmware security platforms](#commercial-iot-firmware-security-platforms)
- [Related lists](#related-lists)

## Firmware assessment workflow

| Step | Question | Try first |
|---|---|---|
| 1. Get the image | Is it from the vendor, an update server or the flash chip? | flashrom |
| 2. Unpack | What file systems and blobs are inside? | unblob, Binwalk |
| 3. Inventory | Which components and versions? | EMBA, CVE Binary Tool |
| 4. Static checks | Hardcoded secrets, weak settings, missing hardening? | EMBA, FACT, checksec |
| 5. Look deeper | Is the suspicious code really vulnerable? | Ghidra, cwe_checker |
| 6. Run it | Does the issue trigger? | FirmAE, Penguin, Qiling |
| 7. Fix and verify | Is the fix in the shipped image, not only in source? | Repeat steps 2 to 4 |

## Extraction and unpacking

- [unblob](https://github.com/onekey-sec/unblob) - Extracts 78+ archive, compression and file system formats, recursively.
- [Binwalk](https://github.com/ReFirmLabs/binwalk) - The well-known firmware identifier and extractor, now rewritten in Rust.
- [Jefferson](https://github.com/onekey-sec/jefferson) - JFFS2 file system extractor.
- [vmlinux-to-elf](https://github.com/marin-m/vmlinux-to-elf) - Rebuilds an analyzable ELF, with symbols, from a raw Linux kernel image.
- [Firmware Mod Kit](https://github.com/rampageX/firmware-mod-kit) - Scripts to unpack and rebuild Linux-based images.
- [flashrom](https://github.com/flashrom/flashrom) - Reads, writes and verifies flash chips.

## Automated firmware analysis tools

- [EMBA](https://github.com/e-m-b-a/emba) - Full analysis pipeline for embedded Linux firmware: extraction, static checks, emulation, SBOM and report.
- [FACT](https://github.com/fkie-cad/FACT_core) - Unpacks, analyzes and compares firmware through a web interface.
- [cwe_checker](https://github.com/fkie-cad/cwe_checker) - Looks for common bug classes in compiled binaries.
- [mithril](https://github.com/nmatt0/mithril) - Scans unpacked firmware for secrets, components and CVEs.
- [BANG](https://github.com/armijnhemel/binaryanalysis-ng) - Unpacks and classifies firmware contents. The project calls its analysis scripts unstable.
- [blint](https://github.com/owasp-dep-scan/blint) - Checks security properties of executables.
- [checksec](https://github.com/slimm609/checksec) - Reports hardening flags such as PIE, RELRO and stack canaries.
- [FwAnalyzer](https://github.com/cruise-automation/fwanalyzer) - Rule-based checks on file system images. *(no commits in 2+ years)*

## IoT firmware security guides

- [OWASP Firmware Security Testing Methodology](https://github.com/scriptingxss/owasp-fstm) - Nine-stage method for testing firmware.
- [OWASP IoT Security Testing Guide](https://github.com/OWASP/owasp-istg) - Structured penetration testing method for IoT devices.
- [OWASP ISVS](https://github.com/OWASP/IoT-Security-Verification-Standard-ISVS) - Verification requirements for IoT products, currently a release candidate.
- [ETSI EN 303 645 (PDF)](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/02.01.01_60/en_303645v020101p.pdf) - Baseline requirements for consumer IoT.
- [NIST IR 8259](https://csrc.nist.gov/pubs/ir/8259/final) - Foundational activities for IoT device manufacturers.
- [Firmware and source code security compared](https://finitestate.io/blog/firmware-vs-source-code-security) † - What firmware analysis sees that source scanning does not.

## Reverse engineering

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Disassembler and decompiler from the NSA, with broad processor support.
- [radare2](https://github.com/radareorg/radare2) - Command-line reverse engineering framework.
- [Rizin](https://github.com/rizinorg/rizin) - Fork of radare2 focused on usability.
- [angr](https://github.com/angr/angr) - Python framework for binary analysis and symbolic execution.

## Emulation and rehosting

- [FirmAE](https://github.com/pr0v3rbs/FirmAE) - Automated emulation and vulnerability analysis, tested on router and camera images.
- [Penguin](https://github.com/rehosting/penguin) - Configuration-based rehosting in a monitored virtual environment.
- [Qiling](https://github.com/qilingframework/qiling) - Scriptable binary emulation framework.
- [Unicorn](https://github.com/unicorn-engine/unicorn) - Lightweight multi-architecture CPU emulator.
- [Firmware Analysis Toolkit](https://github.com/attify/firmware-analysis-toolkit) - Research toolkit for investigating device firmware.
- [FIRMADYNE](https://github.com/firmadyne/firmadyne) - The research system FirmAE improved on. *(no commits in 2+ years)*
- [avatar²](https://github.com/avatartwo/avatar2) - Coordinates debuggers, emulators and real hardware. *(no commits in 2+ years)*

## Fuzzing

- [AFL++](https://github.com/AFLplusplus/AFLplusplus) - Coverage-guided fuzzer with binary-only modes.
- [Fuzzware](https://github.com/fuzzware-fuzzer/fuzzware) - Fuzzes Cortex-M firmware without full device emulation.

## UEFI and platform firmware

- [CHIPSEC](https://github.com/chipsec/chipsec) - Tests PC platform security, including BIOS and UEFI settings.
- [UEFITool](https://github.com/LongSoft/UEFITool) - Viewer and editor for UEFI images.
- [efiXplorer](https://github.com/binarly-io/efiXplorer) - IDA plugin for UEFI analysis.
- [uefi-firmware-parser](https://github.com/theopolis/uefi-firmware-parser) - Python parser for UEFI volumes, capsules and flash descriptors.

## Secure boot and updates

- [MCUboot](https://github.com/mcu-tools/mcuboot) - Secure bootloader for 32-bit microcontrollers.
- [fwupd](https://github.com/fwupd/fwupd) - Firmware update service for Linux.
- [python-tuf](https://github.com/theupdateframework/python-tuf) - Reference implementation of The Update Framework.
- [ENISA advisory on secure update mechanisms](https://www.enisa.europa.eu/publications/enisa-technical-advisory-on-secure-update-mechanisms) - Guidance on designing updates.
- [Depthcharge](https://github.com/nccgroup/depthcharge) - Toolkit for assessing U-Boot. *(no commits in 2+ years)*

## Firmware SBOMs and components

- [CVE Binary Tool](https://github.com/ossf/cve-bin-tool) - Detects known components in binaries and reports CVEs.
- [meta-cyclonedx](https://github.com/iris-GmbH/meta-cyclonedx) - CycloneDX output for Yocto images.
- [mithril](https://github.com/nmatt0/mithril) - Component and CVE output from unpacked firmware.

More in [Awesome SBOM Tools](https://github.com/webbedgem/awesome-sbom-tools).

## Practice targets

- [IoTGoat](https://github.com/OWASP/IoTGoat) - Deliberately insecure firmware based on OpenWrt.
- [DVRF](https://github.com/praetorian-inc/DVRF) - Deliberately vulnerable router firmware for learning exploitation. *(no commits in 2+ years)*

## Commercial IoT firmware security platforms

Listed alphabetically. Inclusion is not an endorsement. Confirm current features and pricing with each vendor.

| Platform | Built for |
|---|---|
| [Binarly](https://www.binarly.io) | Firmware and software supply chain risk analysis |
| [Black Duck](https://www.blackduck.com) | Software composition analysis, including binary scanning |
| [Eclypsium](https://eclypsium.com) | Firmware and hardware monitoring for enterprise infrastructure |
| [Finite State](https://finitestate.io/platform/binary-analysis) † | Binary and firmware analysis for connected-product manufacturers |
| [NetRise](https://www.netrise.io/firmware-security) | Firmware and software component analysis |
| [ONEKEY](https://www.onekey.com) | Firmware analysis and product compliance, from the team behind unblob |

## Related lists

- [Awesome Connected Things Security](https://github.com/v33ru/awesome-connected-things-sec) - Broad IoT, embedded, industrial and automotive resources.
- [Awesome Embedded Security](https://github.com/hexsecs/awesome-embedded-security) - Hardware hacking, side channels and embedded tools.
- [Awesome Embedded and IoT Security](https://github.com/fkie-cad/awesome-embedded-and-iot-security) - Papers, books and tools. *(no commits in 2+ years)*
- [Awesome Firmware Security (PreOS)](https://github.com/PreOS-Security/awesome-firmware-security) - Earlier list focused on platform firmware. *(no commits in 2+ years)*

## More lists

- [Awesome CRA Compliance Tools](https://github.com/webbedgem/awesome-cra-compliance-tools) - Tools, checklist and templates for the EU Cyber Resilience Act.
- [Awesome SBOM Tools](https://github.com/webbedgem/awesome-sbom-tools) - Generate, check, merge and monitor SBOMs.
- [Awesome Reachability Analysis Tools](https://github.com/webbedgem/awesome-reachability-analysis-tools) - Work out which vulnerabilities your code can hit.

## Contributing

Read the [contribution rules](CONTRIBUTING.md), then open a pull request.

## License

Released under [CC0 1.0](LICENSE). GitHub links and project activity last checked on 29 December 2026.
