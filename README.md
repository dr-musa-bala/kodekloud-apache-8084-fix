
# KodeKloud Lab: Fix Apache Not Reachable on Port 8084 (stapp01)

## Problem Summary
Monitoring reported that **Apache on `stapp01` was not reachable on port `8084`** (expected Apache port).  
From the jump host, this test failed:

```bash
curl http://stapp01:8084
````

Goal: Restore reachability from the jump host **without weakening security**, and **without modifying `index.html`**.

---

## Environment / Hosts

* **Jump host**: `jumphost` (user: `thor`)
* **App server**: `stapp01` (user: `tony`, root via sudo)
* Service: Apache (`httpd`)
* Expected port: **8084/tcp**

---

## Initial Symptoms

From jumphost:

```bash
curl -I http://stapp01:8084
```

Result:

* `curl: (7) Failed to connect ... No route to host`

This was a key clue: **“No route to host”** commonly indicates a firewall REJECT (often `icmp-host-prohibited`) rather than Apache itself.

---

## Investigation & Troubleshooting (Step-by-Step)

### 1) Check what is listening on port 8084 (on stapp01)

On `stapp01`:

```bash
sudo -i
netstat -lntp | grep :8084
```

Output showed:

* `127.0.0.1:8084` was **already in use**
* Process: **sendmail**
* Listener was bound to localhost only (`127.0.0.1`), meaning it was not reachable externally anyway.

✅ Conclusion: **Port conflict** + wrong service occupying the expected port.

---

### 2) Free the port by stopping/disabling the conflicting service

Stopped and disabled sendmail:

```bash
systemctl stop sendmail
systemctl disable sendmail
```

Re-checked:

```bash
netstat -lntp | grep :8084
```

✅ Result: port 8084 was free.

---

### 3) Ensure Apache is running and listening on port 8084

Restarted Apache and confirmed binding:

```bash
systemctl restart httpd
systemctl enable httpd
netstat -lntp | grep :8084
```

Expected result:

* `httpd` listening on `0.0.0.0:8084`

Local test:

```bash
curl -I http://localhost:8084
```

This returned:

* `HTTP/1.1 403 Forbidden` (or similar HTTP response)

✅ Important note:
A **403** still proves Apache is reachable and responding; it’s not a network failure.
(Also, per lab instructions, we did **not** edit `index.html`.)

---

### 4) Still failing from jump host → check firewall (iptables)

Even with Apache listening on `0.0.0.0:8084`, the jump host still showed:

* `No route to host`

On `stapp01`, checked iptables rules:

```bash
iptables -L INPUT -n --line-numbers -v
```

Key finding:

* SSH (22) was allowed
* Everything else was being **REJECTed** with:
```text
reject-with icmp-host-prohibited
```

This is exactly what makes curl show **“No route to host.”**

✅ Conclusion: **iptables was blocking inbound 8084.**

---
Added a rule to allow NEW inbound connections on 8084 **above the REJECT rule**:

```bash
iptables -I INPUT 5 -p tcp --dport 8084 -m conntrack --ctstate NEW -j ACCEPT
```

Also applied the same using iptables-legacy (because the system warned legacy tables exist):

```bash
iptables-legacy -I INPUT 5 -p tcp --dport 8084 -m conntrack --ctstate NEW -j ACCEPT
```

Re-check:

```bash
iptables -L INPUT -n --line-numbers -v
iptables-legacy -L INPUT -n --line-numbers -v
```

✅ Security reasoning:

* Did NOT open “all ports”
* Only allowed exactly what the task required: **tcp/8084**
* Left the REJECT rule intact for everything else

(Optional persistence if required):

```bash
iptables-save > /etc/sysconfig/iptables 2>/dev/null || true
iptables-legacy-save > /etc/sysconfig/iptables 2>/dev/null || true
```

---

## Final Validation

From jumphost:

```bash
curl -I http://stapp01:8084
curl http://stapp01:8084
```

Result:

* Successful HTTP response (CentOS Apache test page HTML displayed)

✅ Task completed and marked **PASSED**.

---

## Root Cause

Two issues combined:

1. **Port 8084 was occupied by sendmail**, bound to localhost:

   * `sendmail` listening on `127.0.0.1:8084`

2. **iptables rule was rejecting external access**:

   * Only SSH was allowed; everything else hit:

     * `REJECT ... icmp-host-prohibited`

---

## Fix Summary (What I changed)

* Stopped and disabled sendmail so it no longer occupied 8084.
* Ensured Apache (`httpd`) is running and listening on `0.0.0.0:8084`.
* Updated iptables to allow inbound TCP/8084 **without weakening overall firewall posture**.

---

## Lessons / Notes

* If `curl` says **Connection refused** → service not listening.
* If `curl` says **No route to host** → often firewall REJECT (`icmp-host-prohibited`).
* A **403 response** still confirms service reachability (it’s an application-level response).
* Always confirm:

  * What is listening (`netstat/ss`)
  * What process owns the port (`lsof`)
  * Firewall rules (`iptables -L ... --line-numbers`)
  * End-to-end test from jump host (`curl http://host:port`)

---

## Commands Quick Reference

### On stapp01

```bash
netstat -lntp | grep :8084
systemctl stop sendmail && systemctl disable sendmail
systemctl restart httpd && systemctl enable httpd
curl -I http://localhost:8084

iptables -L INPUT -n --line-numbers -v
iptables -I INPUT 5 -p tcp --dport 8084 -m conntrack --ctstate NEW -j ACCEPT

iptables-legacy -L INPUT -n --line-numbers -v
iptables-legacy -I INPUT 5 -p tcp --dport 8084 -m conntrack --ctstate NEW -j ACCEPT
```

### On jumphost

```bash
curl -I http://stapp01:8084
curl http://stapp01:8084
```

---

## Author

Documented by: **Dr. Musa Bala Audu**

```

If you want, I can also:
- turn this into a **clean incident report format** (Impact → Timeline → Root cause → Fix → Prevention),
- add **screenshots/terminal output sections** (recommended for GitHub authenticity),
- and create a **short “TL;DR fix”** at the top for recruiters.
```

### 5) Minimal + secure fix: allow only TCP/8084 before REJECT



