# Security policy

## Reporting problems with this repository's tooling

The scripts in this lab modify kernel module state (block-tls-module.sh,
build-and-install-patched-tls.sh) and boot parameters (the BPF LSM
instructions). If you find a way one of them could damage a system that
runs it, please use GitHub's private vulnerability reporting (Security tab)
or open a regular issue if the problem is not sensitive.

## Vulnerabilities in the Linux kernel itself

This lab documents published kernel research; it is not a reporting
channel for new kernel bugs. Report those to the kernel community:
security@kernel.org, per
https://www.kernel.org/doc/html/latest/process/security.html

## Status

Research artifacts, provided as-is for study and defense on systems you
are authorized to test. See LICENSE for what the license covers.
