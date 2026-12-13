# Honeypot Lab: PenTBox HTTP Honeypot

Ran PenTBox's low-interaction HTTP honeypot on Kali Linux and sent it one browser visit from a Windows machine on the same network, to see what a basic honeypot records.

**Scope:** one test visit from a machine I controlled. No real attack traffic was captured.

## Lab

| Role | System | IP |
|---|---|---|
| Honeypot | Kali Linux, PenTBox 1.8 (Ruby 3.3.8) | 10.0.0.109 |
| Test client | Windows (User-Agent: Windows NT 10.0), Firefox 151 | 10.0.0.62 |

## Setup

```bash
sudo apt update && sudo apt upgrade
git clone https://github.com/technicaldada/pentbox
cd pentbox
tar -zxvf pentbox.tar.gz
cd pentbox-1.8
sudo ./pentbox.rb
```

PenTBox menu: `2` Network tools → `3` Honeypot → `1` Fast Auto Configuration.

The honeypot reported: `HONEYPOT ACTIVATED ON PORT 80 (2026-06-09 23:54:19 -0400)`.

## Test

From the Windows machine, opened `http://10.0.0.109` in a browser.

## Results

**Browser side:** the page showed "Access denied / IP Address login failed" and the timestamp `2026-06-09 23:54:19 -0400`. That timestamp matches when the honeypot started, not when the visit happened, so the fake page seems to show a fixed time.

**Honeypot side:** that one page load produced 2 log entries:

| Time (-0400) | Source | Request |
|---|---|---|
| 2026-06-10 00:02:10 | 10.0.0.62:53423 | `GET / HTTP/1.1` |
| 2026-06-10 00:02:13 | 10.0.0.62:53425 | `GET /favicon.ico HTTP/1.1` |

Each entry has the source IP and port, a timestamp, the request line and all request headers, including the User-Agent.

## Findings

1. **One visit can produce several "intrusion attempts."** The browser fetched `/favicon.ico` by itself, so PenTBox logged 2 entries for 1 page load. Counting log entries is not the same as counting visitors.
2. **PenTBox calls every connection an intrusion.** The log says "INTRUSION ATTEMPT DETECTED" for an ordinary page load. On a real network, any visit, scan or crawler would look the same.
3. **The fake page doesn't change.** It shows the honeypot's start time, not the visit time. An attacker who loads the page twice could notice that.

## Limitations

- The only traffic was 1 benign visit from my own machine, not an attack.
- I sent no scans, brute-force attempts or exploit payloads.
- Only port 80 and the Fast Auto settings were tested.
- Logs were read in the terminal. They weren't saved to a file or sent to a SIEM.

## Evidence

[`HoneyPOT  LAB.pdf`](HoneyPOT%20%20LAB.pdf), 4 pages:
1. Browser showing the fake "Access denied" page
2. PenTBox terminal showing the activation line and the 2 logged requests
3. PenTBox Network tools menu and Honeypot options
4. PenTBox main menu

## What I learned

- How a low-interaction honeypot works: it listens on a port, serves a fake response and logs whatever connects.
- What one HTTP request contains: request line, Host, User-Agent and other headers.
- Why raw honeypot hit counts need context: browsers send extra requests, and the tool labels every hit as an intrusion.

## Author

Mofolorunsho Adeleke · [github.com/Mo200909](https://github.com/Mo200909)
