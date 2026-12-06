# DC-1 — VulnHub Walkthrough

**Platform:** VulnHub · **Difficulty:** Beginner · **Result:** full root, via unauthenticated RCE then a SUID misconfiguration

DC-1 is a Drupal-based boot-to-root. Run in an isolated lab. The box advertises "multiple ways to root" — the main route is documented below, with the alternatives explained at the end.

---

## Reconnaissance

Target found with an ARP sweep on the isolated lab network:

```bash
sudo arp-scan --interface=eth2 --localnet
# → target identified on the lab subnet (referred to as $TARGET below)
```

Two-pass port scan — wide first, then service/version detection on what was open:

```bash
nmap -p- $TARGET
nmap -sV -sC -p 22,80,111 $TARGET
```

| Port | Service | Version |
|---|---|---|
| 22 | SSH | OpenSSH 6.0p1 |
| 80 | HTTP | Apache 2.2.22 — **Drupal 7** |
| 111 | rpcbind | 2–4 |

`nmap`'s `http-generator` script fingerprinted the site as **Drupal 7**, and the whole box pivots on that CMS.

---

## Foothold — Drupalgeddon 2 (CVE-2018-7600)

Drupal 7 is vulnerable to **Drupalgeddon 2**: a flaw in Drupal's Form API lets an unauthenticated attacker smuggle a renderable array into a form submission (on Drupal 7, through the `user/password` endpoint) and have the server execute OS commands.

Finding the right exploit is a triage exercise — `searchsploit drupalgeddon` returns a wall of entries.

The entry that fits is **EDB 44449** — Drupalgeddon **2**, covers Drupal 7 (`< 7.58`), and is a **standalone Ruby PoC**:

```bash
searchsploit -m php/webapps/44449.rb
sudo gem install highline      # dependency the PoC needs
ruby 44449.rb http://$TARGET/
# → "Target seems to be exploitable (Code execution)!"
# → drops into a command loop running as the web user
id
# uid=33(www-data)
```

*(The renderable-array injection is handled inside the PoC; the raw payload is described, not reproduced here.)*

---

## Looting — config file to database credentials

Drupal keeps its configuration in a predictable location; find it by name:

```bash
find / -name "settings.php" 2>/dev/null
# → /var/www/sites/default/settings.php
```

It holds the database connection details in cleartext (by Drupal's design): a dedicated DB user and password for the Drupal database. Those credentials open an alternative route to admin (below).

---

## Privilege escalation — SUID `find`

Landed as `www-data`, the next phase is its own repeatable checklist. Enumerate SUID binaries — programs that run with their *owner's* privileges regardless of who launches them:

```bash
find / -perm -4000 -type f 2>/dev/null
```

One entry stands out: **`/usr/bin/find` is SUID root.** A general-purpose file utility has no business carrying that bit — and `find` can run arbitrary commands through its `-exec` option. Because the binary executes as root, so does whatever `-exec` runs. GTFOBins documents the technique.

The textbook move is an interactive root shell (`find . -exec /bin/sh -p \;`), but it didn't apply cleanly here: this box's `/bin/sh` rejects `-p`, and the foothold was a *stateless, non-interactive* web RCE (each command is a separate HTTP request — no TTY). So instead of a shell, I had `find` run single root commands directly, pointed at one file so it runs once rather than once per match:

```bash
find /usr/bin/find -exec whoami \;
# → root   (every -exec command from here runs as root)
```

From there it's game over: `-exec` can read any root-owned file, add an account, or drop a root shell. The box is owned. (From a proper TTY — e.g. after upgrading to a reverse shell as `www-data` — `find . -exec /bin/sh \;` spawns a full interactive root shell directly.)

---

## Other paths

DC-1 advertises multiple routes. They **diverge at the foothold and converge at the privilege escalation** — SUID `find` is the intended root path for all of them. Understanding *why* each foothold works is worth more than the keystrokes.

**A — Drupalgeddon 1 (SQL injection, CVE-2014-3704).** On older Drupal 7 (≤ 7.31), a pre-authentication SQL injection in the database layer lets you inject into a login request to *write yourself an administrator account* or dump password hashes. *Principle: pre-auth SQLi in core means you add yourself to the users table rather than exploiting a form renderer.*

**B — Database credentials to admin (the `settings.php` route).** With the cleartext creds, log into MySQL directly. You can't easily crack the admin's hashed password — but you don't need to. Drupal ships a hashing helper (`scripts/password-hash.sh`) that mints a valid hash; `UPDATE` the admin row with a password of your own and log into the dashboard. From there, a CMS admin account *is* a code-execution primitive (enable the PHP filter, edit a template, install a crafted module). *Principle: don't need to crack a hash you can replace — and legitimate admin access in a CMS is RCE.*

**C — Privilege escalation (shared).** However you get in, you land as `www-data` and escalate the same way: enumerate SUID/SGID, `sudo -l`, cron jobs, kernel version.

---

## Remediation

| Priority | Fix |
|---|---|
| Critical | Patch or retire Drupal 7 — closes Drupalgeddon 1 **and** 2 (advisory SA-CORE-2018-002) |
| High | Remove the SUID bit from `/usr/bin/find` (`chmod u-s`); audit all SUID/SGID binaries |
| High | Restrict `settings.php` permissions; use a least-privilege DB account; rotate the weak password |
| Low | Update OpenSSH; restrict SSH exposure |

---

## Takeaways

- **Fingerprint the application, not just the server.** The whole box pivots on identifying *Drupal 7*; the Apache version is a distraction.
- **A `searchsploit` title's version range answers "does this fit?"** You don't need the exact point release — and a `.rb` file isn't automatically Metasploit.
- **Match the exploit to the target version** before deciding something isn't vulnerable (the Drupal 8 PoC on a Drupal 7 box says "not exploitable" for the wrong reason).
- **SUID + a binary that can run other commands = root.** `find -exec` is the canonical example; GTFOBins catalogues the rest.
- **Adapt the technique to the shell you have.** A non-interactive web RCE can't attach an interactive root shell — so run root commands directly instead.
- **A foothold isn't the goal.** Privilege escalation is its own phase, a repeatable checklist independent of how you got in.

---

## References

- CVE-2018-7600 — Drupal core "Drupalgeddon 2" RCE (SA-CORE-2018-002)
- CVE-2014-3704 — Drupal core "Drupalgeddon" SQL injection
- Exploit-DB 44449 — Drupalgeddon 2 standalone Ruby PoC (Drupal < 7.58)
- GTFOBins — `find` (SUID)
- VulnHub — DC-1 (DCAU7)
