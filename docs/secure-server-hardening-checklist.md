# Secure Linux Server Hardening Checklist

## SSH Security
- [x] SSH server installed and available.
- [x] SSH public key generated.
- [x] Public key added to authorized_keys.
- [x] SSH key login tested.
- [x] Root SSH login disabled.
- [x] Password-based SSH authentication disabled.
- [x] Public key authentication enabled.

## Firewall Security
- [x] UFW firewall enabled.
- [x] SSH port 22 allowed.
- [x] HTTP port 80 allowed.
- [x] Default incoming traffic denied.
- [x] Default outgoing traffic allowed.
- [x] Firewall status verified.

## Network Testing
- [x] Listening ports inspected.
- [x] Unauthorized port 2222 connection tested.
- [x] Blocked connection confirmed.
- [x] UFW blocking logs inspected.

## Services Audit
- [x] Running services reviewed.
- [x] FTP service checked.
- [x] Telnet service checked.
- [x] No matching FTP/Telnet service units found.

## Evidence and Documentation
- [x] Screenshots collected.
- [x] Linux hardening report prepared.
- [x] Secure server checklist prepared.
- [ ] Documentation committed to GitHub.
- [ ] Repository updated.
- [ ] Submission completed.

## Result

The Linux server has been hardened by securing SSH access, enabling UFW, restricting incoming connections, checking exposed ports, reviewing services, and testing firewall blocking behavior.