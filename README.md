# Hi, I'm Marlo

I'm a self-taught IT / help desk candidate in Eugene, OR. I build and break (my own) networks to learn.

Everything here is from my personal projects, which I document as I go. I do not have a degree, a certification, or professional IT experience. I am looking for entry-level remote IT support / help desk roles.

## What I'm doing now

- I have been running a home lab since October 2026: DNS filtering with a backup resolver, remote access with Tailscale, Docker Compose services, and a managed switch.
- I'm building a pentest laptop on EndeavourOS (Arch-based), with a Kali VM under KVM. My isolated lab network is still a plan.
- I'm studying networking and security fundamentals toward Network+ and Security+. I have no certifications yet. I have no exam date.

## Featured repos

| Repo | What it is |
|---|---|
| [homelab](https://github.com/mrgravityrune/homelab) | My home network: DNS, Tailscale, the media server, the switch, and the mistakes. |
| [security-lab](https://github.com/mrgravityrune/security-lab) | My ThinkPad, my Kali VM, and a study plan I have not checked off. |

## Write-ups

- [DNS stopped for the whole house](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-01-dns-bootstrap.md) because my bootstrap DNS depended on a VPN.
- [The workstation lost the LAN](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-02-tailscale-routes.md) after it accepted a Tailscale subnet route it did not need.
- [The switch web page was the wrong device](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-05-hp1810-unreachable.md) until I used HP's factory address.

## Skills

Each line is something I have done at home, or study I can point at. I do not list planned tools.

| Skill | Evidence |
|---|---|
| DNS filtering and resilience | I run AdGuard Home as primary, plus a backup resolver. I traced a bootstrap-DNS outage. My details of the checks are thin. [Incident 01](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-01-dns-bootstrap.md). I built this. |
| Remote access without open ports | I use Tailscale subnet routing. I have no port-forward design for lab services. I found an accept-routes conflict and turned it off on LAN devices. I built this. |
| Linux administration | I administer Ubuntu, Debian, Fedora, and EndeavourOS (Arch-based). I work with systemd, fstab, SSH key login, fail2ban, and Samba. I built this. I use Docker Compose for services I run. I built this. I do not publish a container count. |
| Network hardware | I factory-reset, locked down, and deployed a used HP managed switch. I looked up an old firmware CVE and decided to keep it on the LAN. I built this. |
| Windows administration | I did disk-space recovery, left Defender Controlled Folder Access on, set up Wake-on-LAN, and did setup for a family member who is not technical. I built this. |
| Troubleshooting | I separate DNS from connectivity. I read logs and boot entries. I check the vendor's document instead of guessing. Incidents 04 through 08 are work I have done. I built this. |
| Virtualisation | I run KVM/libvirt on EndeavourOS (Arch-based). The default NAT network on my host was active on Dec 7 2026. I have the Kali VM defined, and it was shut off. My USB Wi-Fi adapter was not detected that day. I built this for the hypervisor. Recording a VM boot is still open for me. |
| Firmware hygiene | I have three matching chip reads, I keep the original, and I recover from a failed flash. [T470 write-up](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md). I built this. |
| Documentation | I use Git, `.gitignore` for secrets, and sanitised config examples. I built this. |
| Security concepts (study, not a job) | I study defence in depth, least privilege (read-only mounts), and segmentation (I have VLANs planned). I have a written scope rule for testing. My Security+ study is in progress. I have no certifications. |

## Looking for

I am looking for entry-level remote IT support / help desk roles.

## Contact

My GitHub: [mrgravityrune](https://github.com/mrgravityrune)
