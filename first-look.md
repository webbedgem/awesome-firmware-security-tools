# First Look at a Firmware Image

A short routine for the first hour with an unknown firmware image, using open source tools. Work only on images you own or have permission to assess, and do it in a virtual machine or container.

Back to [Awesome Firmware Security and Analysis Tools](README.md)

**Tested on 29 December 2026** with unblob 26.11.26, Syft 1.58.0 and Trivy 0.77.0 on a small image we built. Steps marked *(not run here)* come from the project's documentation.

## 1. Check your extractor before you trust it

unblob relies on other programs for some formats. If one is missing, the contents stay packed, and it is easy to conclude the image is empty.

```bash
unblob --show-external-dependencies
```

Install anything marked with a cross. In our first run `7z` was missing: unblob unpacked the gzip layer, then stopped at an unopened `rootfs.tar`. The only warning was one line reading `ExtractorDependencyNotFoundReport`.

## 2. Unpack

```bash
unblob --report report.json -e out firmware.bin
```

Read the summary table. A large `UNKNOWN` share usually means encryption, an unusual format or a missing dependency.

## 3. List components

```bash
trivy rootfs --format cyclonedx --output sbom.cdx.json out/<extracted root filesystem>
syft scan dir:out/<extracted root filesystem>
```

Package scanners can miss statically linked C libraries. Look for version strings as well:

```bash
find out -type f -exec strings {} + | grep -iE 'openssl [0-9]|deflate [0-9]|busybox v[0-9]' | sort -u
```

[This test](https://github.com/webbedgem/awesome-sbom-tools/blob/main/quickstart.md#what-package-scanners-miss-in-firmware) shows two scanners missing a library that `strings` finds.

## 4. Look for quick wins

| Check | Command or place |
|---|---|
| Accounts and password hashes | `etc/passwd`, `etc/shadow` |
| Private keys | `grep -rl "PRIVATE KEY" out` |
| Services started at boot | `etc/init.d`, `etc/inittab`, systemd units |
| Debug access | Telnet, SSH or serial console settings |
| Update mechanism | Is the update signed, and is the signature checked? |

## 5. Run a full analysis *(not run here)*

```bash
sudo ./emba -l ~/log -f ~/firmware -p ./scan-profiles/default-sbom.emba
```

[EMBA](https://github.com/e-m-b-a/emba) runs extraction, component detection and many security checks, then writes a report. Other scan profiles go deeper and take longer.

## 6. Write down what you could not see

Note encrypted sections, unknown chunks and binaries you could not identify. A report without its blind spots reads as a clean result.
