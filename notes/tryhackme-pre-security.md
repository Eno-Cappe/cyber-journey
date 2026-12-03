# TryHackMe — Pre Security

> Key takeaways only. No flags or answers.

| Module | Room | Status |
|---|---|---|
| 1 — Intro to Cyber | Offensive Security Intro | ✅ |
| 1 — Intro to Cyber | Defensive Security Intro | ✅ |
| 1 — Intro to Cyber | Careers in Cyber | ✅ |
| 2 — Computer Fundamentals | Inside a Computer System | ✅ |
| 2 — Computer Fundamentals | Computer Types | ✅ |
| 2 — Computer Fundamentals | Client-Server Basics | ✅ |

---

## 🗡️ Offensive security
- Goal: think like an attacker to find weaknesses **before** real attackers do — always on authorized targets.
- **Hidden ≠ protected**: unlinked pages (e.g. an admin panel) can still be found and used if there is no access control.
- **Directory enumeration** with `dirb`:
  ```bash
  dirb http://target.thm
  ```
  Lines starting with `+` = pages found.

## 🛡️ Defensive security
Defender workflow:
1. **Triage** — spot the one real alert among the noise.
2. **Investigate** — understand what the attacker is after (which pages, which IP).
3. **Contain** — block the IP, slow the traffic (rate limiting), turn on protection.

## 💼 Careers
50+ roles. Main ones: **penetration tester** (attack), **SOC analyst** (monitor), **incident responder** (react), **threat intelligence** (research), **security engineer** (build).

---

## 🔌 Boot sequence (know by heart)
1. **Power button** → the PSU powers the components
2. **UEFI** starts (modern replacement for the BIOS)
3. **POST** (Power-On Self Test) → checks all components work
4. **Boot order** → UEFI picks the boot device
5. **Bootloader** → loads the OS into **RAM**, then UEFI hands control to the OS

## 🖥️ Computer types
| Type | Key point |
|---|---|
| Laptop | Portable, limited sustained performance (heat, battery) |
| Desktop | Fixed, better cooling, steady performance |
| Workstation | Reliability and precision (ECC RAM) |
| Server | No screen, serves many users, redundancy |
| IoT | Single purpose, **connected** to a network |
| Embedded | Built into another device, **not necessarily connected** |

- **IoT vs embedded** = connectivity.
- **ECC RAM**: detects and corrects a flipped bit (servers, workstations).
- **Redundancy**: spare parts (2 PSUs, mirrored disks) to avoid downtime.
- Every design is a **trade-off**: mobility vs power, reliability vs cost.

## 🌐 Client-server model (know by heart)
- The **client always initiates** the request; the server responds.
- **Protocol** = the rules: commands, structure, syntax, expected responses, errors.
- **Port** = identifies a specific **service** on a server (one server, several services, several ports).
- **DNS** = turns a domain name into an **IP address**.

## 📡 HTTP(S)
- **Stateless**: each request is independent → sessions are kept with a **cookie / token**.
- 9 methods: `GET` `POST` `PUT` `DELETE` `PATCH` `HEAD` `OPTIONS` `CONNECT` `TRACE`
- `GET` = retrieve a resource.
- `200 OK` = success.
- Response = **header** (metadata) + **body** (content).
- Inspect requests: **F12 → Network** tab (scheme, host, file, IP address, status).
