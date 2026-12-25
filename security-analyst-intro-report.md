# SOC Investigation Report — TryHackMe Security Analyst Intro

Date: 25 December 2026
Analyst: Yakov Yakovlev
Room: Security Analyst Intro, SOC Level 1 path

## Summary
I reviewed the alert queue and investigated two events. One was a real attack. One was a false alarm.

## Event 1: Suspicious SSH login — real threat
- Alert: unauthorized login attempts to port 22, then a successful SSH login
- Source IP: 221.181.185.159
- IP Hunter check: malicious, involved in 4 cyber attacks, country China, categories Port Scan, C2 Server, PlugX
- Action: escalated to the senior security analyst and blocked the IP on the firewall
- Result: attacker stopped, investigation continues by senior analyst

## Event 2: Failed logins on APP-SERVER-04 — false alarm
- Alert: 8 failed logins in 3 minutes
- Cause: IT changed the automation account password. Scripts kept using the old password
- Action: confirmed false alarm, no escalation
- Result: closed

## What I learned
- Check the most important alerts first
- An IP reputation check helps decide if an alert is real
- Not every failed login is an attack. Check for a known cause first
- Write a clear handover so the next shift knows what happened
