# Home Lab Portfolio

David W. Rich

Notes from a small home lab: a recovered HP laptop, parts kept from a dead machine, a Raspberry Pi 5 security-research build, a portable PSP terminal, and an offline USB kit. Each folder is one project. Where the notes came from a separate repository, the table names it.

Local network names, addresses, and site details are placeholders: `<LAB_SSID>`, `192.168.x.x`, `<LAB_SITE>`, `<WIFI_COUNTRY>`.

Nmap, Aircrack-ng, Metasploit, and the other security tools in these notes are for this lab and for systems I am allowed to test.

## Projects

| Folder | Source repository | What the notes cover |
| --- | --- | --- |
| [ghost-node-psp](ghost-node-psp/) | [d-rich-cloud/ghost-node-psp](https://github.com/d-rich-cloud/ghost-node-psp) | PSP browser HUD. A Raspberry Pi 5 serves a small Flask page on a separate lab SSID. The page has no login; the project README records that risk and a simple authentication recommendation. |
| [Kali-Linux-raspberry-pi-build](Kali-Linux-raspberry-pi-build/) | Collected here | Hybrid Raspberry Pi OS and Kali toolset notes. The center of the write-up is the Wi-Fi Country 99 / DFS-UNSET failure: symptoms, diagnosis, and root cause. |
| [hp-ubuntu-workstation](hp-ubuntu-workstation/) | [d-rich-cloud/hp-ubuntu-workstation](https://github.com/d-rich-cloud/hp-ubuntu-workstation) | HP laptop moved from a failed Windows disk to Ubuntu 24.04.3 LTS for lab work. |
| [ops-toolkit-usb](ops-toolkit-usb/) | [d-rich-cloud/ops-toolkit-usb](https://github.com/d-rich-cloud/ops-toolkit-usb) | Layout of an ops USB stick. Images, manuals, and scripts stay on the stick. The README includes an ISO checksum and signature check. |
| [Salvaging-laptop-parts-for-home-lab-builds](Salvaging-laptop-parts-for-home-lab-builds/) | Collected here | Display, fans, speakers, Wi-Fi board, and SSD kept from a damaged Razer Blade, and what each part is for. |


## License

[MIT](LICENSE). Copyright 2026 David W. Rich.
