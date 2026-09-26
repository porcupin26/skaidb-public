# Security policy

Please report a security vulnerability in skaidb — the server, a driver, the
BI node, the MQTT broker or the web UI — **privately**, not as a public
issue:

- **[Open a private vulnerability report](https://github.com/porcupin26/skaidb-public/security/advisories/new)**
  (GitHub → Security → Report a vulnerability), or
- use the [contact form](https://skaidb.org/contact) and ask for a private
  channel.

Include the affected version (`skaidb --version`, or the driver version), the
configuration that matters (TLS, authentication mechanism, cluster or
standalone), and the steps that reproduce it. You will get an answer, and
the fix is released as a normal skaidb or driver release; the advisory is
published once a fixed release is available.

Fixes go into the latest release only; upgrade to it to receive them.
