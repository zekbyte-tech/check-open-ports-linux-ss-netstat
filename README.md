# check-open-ports-linux-ss-netstat

Check open ports in Linux using `ss -tuln` and `netstat -tuln`, compare both commands, and learn how to identify listening ports, TCP vs UDP ports, and troubleshoot port-related issues quickly.

---

## Problem

Many Linux users cannot understand which ports are open or why a service is not reachable.

---

## Solution

Use `ss` or `netstat` to inspect open and listening ports on your system.

---

## Commands Used

### ss (modern tool)
```bash
ss -tuln
```

### netstat (legacy tool)
```bash
netstat -tuln
```

## What You Learn
- How to list open ports in Linux  
- Difference between TCP and UDP ports  
- Meaning of LISTEN state  
- Difference between ss and netstat  

---

## Key Differences
- ss → faster, modern, recommended  
- netstat → older, sometimes not installed by default  

---

## Video Explanation

https://youtu.be/E5GKOEmbzE8
