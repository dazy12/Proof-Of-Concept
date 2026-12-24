# Proof-Of-Concept
TryHackMe: Mindgames — Proof of Concept (PoC)
Overview
This PoC documents the exploitation of the Mindgames CTF machine. Initial access was obtained by abusing a custom web-based Brainfuck interpreter to execute a reverse shell. Privilege escalation from the mindgames user to root was achieved by exploiting a dangerous Linux capability (cap_setuid+ep) assigned to /usr/bin/openssl.

Target Info
Target IP: 10.48.142.209
Initial User: mindgames
Final Goal: root
