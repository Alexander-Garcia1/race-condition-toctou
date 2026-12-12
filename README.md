# Race Condition (TOCTOU) Attack

Exploiting a time-of-check-to-time-of-use race in a root-owned Set-UID program to add a root account to `/etc/passwd`, then stopping the attack two different ways: a code fix (Principle of Least Privilege) and an OS-level defense (symlink protection).

Completed for COMP 452 (Computer Vulnerabilities) at Loyola University Chicago, Fall 2026, on the SEED race-condition lab.

## The vulnerability

`vulp.c` reads a line of input, then runs:

```c
if (!access(fn, W_OK)) {       // CHECK: is the real user allowed to write /tmp/XYZ?
    fp = fopen(fn, "a+");      // USE:   open and append
    ...
}
```

`access()` checks the **real** user's permission, but `fopen()` runs with the program's **root** privilege. Between the check and the open there is a tiny window. If `/tmp/XYZ` is a symlink that an attacker swaps during that window, the root-privileged write lands on whatever the symlink now points to.

## Attack

- `attack_process.c` loops forever, flipping `/tmp/XYZ` between a symlink to `/dev/null` (harmless, so the `access()` check passes) and a symlink to `/etc/passwd` (the real target).
- `target_process.sh` runs `vulp` over and over, each time feeding it a line that defines a new user `test` with UID/GID 0 and an empty password, and watches `/etc/passwd` for a change.

When the timing lines up, the root-privileged `fopen` writes to `/etc/passwd`. The script prints `STOP... The passwd file has been changed`. Running `su test` then gives a root shell, with no password.

> Ubuntu ships with `fs.protected_symlinks=1`, which blocks this. For the lab the attack is reproduced with it turned off; both fixes below are then tested.

## Mitigations tested

**1. Principle of Least Privilege (code fix).** Add one line, `seteuid(getuid())`, right after reading input and before the check/open. The program drops back to the real user's privilege, so even when the attacker wins the race, the write to `/etc/passwd` is denied. The race now prints `No permission` forever. See [`vulp_fixed.c`](vulp_fixed.c).

**2. Symlink protection (OS fix).** Re-enabling `fs.protected_symlinks=1` makes the kernel refuse to follow a symlink in a sticky, world-writable directory like `/tmp` unless the ownership lines up. The race then produces a mix of `No permission` and segfaults (because `vulp` never checks whether `fopen` succeeded), but never a successful write.

Either countermeasure alone stops the attack.

## Screenshots

**The vulnerable check-then-use in `vulp.c`**
![Vulnerable source](01-vulnerable-vulp-source.png)

**The race landing: STOP message after many failed attempts**
![Attack won](02-attack-won-stop.png)

**Root shell via `su test` with no password**
![Root shell](03-root-shell-via-su.png)

**The one-line least-privilege fix**
![Fix](04-least-privilege-fix.png)

## Files

- `vulp.c`: the vulnerable program
- `vulp_fixed.c`: the version with the `seteuid(getuid())` fix
- `attack_process.c`: swaps the symlink to win the race
- `target_process.sh`: drives `vulp` and detects the win
- `report.pdf`: full write-up
- `01`–`04` PNG files: screenshots

## Takeaway

A race condition can be only a few lines of code with a timing gap most people would never notice, yet it was enough to fully compromise the system. The two fixes show two philosophies for the same bug: least privilege fixes it inside the program by never holding dangerous power longer than needed, while symlink protection fixes it at the OS by refusing to trust symlinks in shared directories.

## Disclaimer

Performed in an isolated SEED lab VM for coursework. The `/etc/passwd` entry and credentials are lab artifacts. For educational purposes only.
