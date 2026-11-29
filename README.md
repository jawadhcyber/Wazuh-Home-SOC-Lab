# Wazuh Home SOC Lab

## Project Overview
A hands-on Security Operations Center (SOC) lab built using Wazuh to practise security monitoring, threat detection, alert investigation, and incident response.

## Lab Environment
- Wazuh SIEM
- Wazuh Manager
- Ubuntu Linux Endpoint
- Wazuh Agent
- VirtualBox
- Host-only Network

## Project Objectives
- Monitor endpoint security events.
- Detect authentication failures.
- Monitor file integrity changes.
- Investigate security alerts.
- Create custom detection rules.
- Practise incident investigation and reporting.
- Build a SOC monitoring dashboard.

## Practical Work
The project follows these 10 practical phases:

1. Wazuh Manager and Agent Verification
2. Security Event Monitoring
3. File Integrity Monitoring
4. Linux Authentication Monitoring
5. Failed Login Detection
6. Security Alert Investigation
7. Custom Detection Rules
8. Incident Investigation and Reporting
9. SOC Dashboard Development
10. Project Documentation

## Detection Examples
- Failed sudo authentication
- PAM login failures
- Successful sudo activity
- File integrity changes
- Systemd service failures

## Custom Detection Rule
- Rule ID: 100002
- Description: Failed sudo authentication detected
- Severity: Level 8

## Learning Outcomes
- SIEM monitoring and alert analysis
- Linux authentication log investigation
- File integrity monitoring
- Custom Wazuh detection rules
- Security event investigation
- SOC dashboard monitoring

## Lab Architecture

- Wazuh Manager: 192.168.56.101
- Ubuntu Agent: 192.168.56.104
- Wazuh Agent Name: ubuntu-wazuh-agent
- SIEM Platform: Wazuh 4.14.8
- Virtualization: Oracle VirtualBox
- Network: Host-only (192.168.56.0/24)

The Ubuntu endpoint sends security events to the Wazuh Manager for centralized monitoring and analysis.
![Wazuh Home SOC Lab Architecture](wazuh-soc-lab-architecture.png)
## Evidence and Screenshots
[View Evidence Screenshots](Evidence/)

Screenshots documenting the practical work include:

- Wazuh dashboard overview
- Security event monitoring
- File integrity monitoring alerts
- Linux authentication events
- Failed login detection
- Security alert investigation
- SOC dashboard panels

- ## Disclaimer
This project was conducted in an isolated home lab for educational and defensive cybersecurity practice.
