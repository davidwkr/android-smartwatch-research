# Hands-on kernel research: moving the watch to Linux 4.14

**Status: research in progress; preliminary CVE candidate counts.**

## Subject

The same legacy Android smartwatch platform as the [4.4 research](../kernel-4.4/), now running a kernel ported
to the 4.14 line. The watch keeps its stock Android 8.1 userspace; only the kernel changes. Its stock kernel
is 4.4.83-based.

## Research objective

Continue the 4.4 work one LTS line up: port the device support to 4.14, carry the CVE fixes past the end of
upstream 4.14 support and test the result on real hardware. The question is the same as for 4.4: is
AI-assisted kernel building and backporting viable for maintaining a legacy device?

This brief shares the research method, candidate classifications and functional test observations.
Kernel source releases, downloadable builds and patch distribution are outside this repository's scope.

## Method (summary)

- Data: a public kernel CVE dataset (fixed-by and introduced-in versions) and the kernel CNA CVE records
  (files touched by each fix), snapshot of 2026-11-30/12-01. CVEs published later are not covered.
- Scope: every CVE that affects the 4.14 line, plus every candidate of the 4.4 ledger. CVEs whose fix touches
  no file in the build's own dependency records (about 5,000) are marked not built and left out of the
  published ledger, as are 86 whose fix touches only other CPU architectures. Candidate matching alone is
  not proof that a vulnerability is exploitable.
- Categories per CVE, as in the 4.4 ledger: stable-fixed (by the 4.14 stable releases), tree-fixed
  (by my CVE backport), present (the fix is already in the tree), not-affected or not-affected-hw
  (with evidence), OPEN, and unknown (record too vague to place).
- Backports: same workflow as 4.4. Batched by subsystem, ported and compiled by AI agents, reviewed by a
  second, independent model, ambiguous cases decided by me. No fix without an upstream reference.
- The GPU driver is not covered by the public CVE data; its CVEs are tracked by hand.

## Preliminary candidate counts

- My kernel: Linux 4.14.336 (final upstream 4.14 LTS) + my backports. Upstream 4.14 is end of life, so every
  later fix in this kernel is my own backport.
- 2,648 CVE candidates in build scope. The current ledger marks 2,192 fixed: 1,041 through the 4.14 stable
  releases and 1,151 through my CVE backports. 428 are reviewed as already present (250) or not affected (178),
  22 remain open and 6 are unknown.
- Of the 22 open: 14 have no upstream fix to port, 4 have a fix that needs infrastructure 4.14 lacks, and
  4 low-risk ones are deferred.
- The 1,254 candidates of the 4.4 ledger (all open on the stock 4.4.83 kernel), on 4.14:
  1,001 fixed (248 by stable, 753 by my backports), 219 present or not affected, 30 not built in the 4.14 configuration,
  4 open.
- GPU driver, tracked by hand: 2 CVEs fixed, 1 dormant (the vulnerable option is off and guarded at build
  time), 2 not applicable, 2 not yet assessed.

Limits: the status is per CVE id, so a partial backport is not detected. Runtime reachability (SELinux policy,
device-node access) was not checked.

The [full 4.14 CVE candidate ledger](CVE_LEDGER.tsv) records each in-scope candidate's stock 4.4.83 status
("n/a" when the CVE is not a 4.4 candidate), 4.14 classification, fix reference, full affected-file list and
description. Where the CVE record lists no files, the list is taken from the upstream fix commit;
"n/a (no fix commit)" marks the 57 CVEs that have none.

## Hardware validation

The 4.14 kernel boots on one watch with the stock Android 8.1 userspace. Functional bench tests so far:

- Working: phone calls, speaker, microphone, camera, Wi-Fi, Bluetooth.
- Not yet tested by hand: battery life.
- The battery gauge read 100% right after switching from 4.4 at 74%.

One lesson from the port: 4.14 switches off power rails that have no registered consumer, which 4.4 left on.
A sensor lost power this way; keeping those rails powered on fixed it.

![A watch running a 4.14.336 kernel, SELinux enforcing](img/watch-kernel-4.14.336.png)

A watch running a 4.14.336+ kernel build, reporting SELinux enforcing.
