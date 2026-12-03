# Multi-Stage APT Attack – Cybersecurity Investigation

## 1. Project Overview

This project documents a multi-stage Advanced Persistent Threat (APT) attack scenario in a controlled Ubuntu lab environment.

The project covers Red Team attack stages, Blue Team detection and investigation, and Threat Intelligence recommendations.

## 2. Project Objectives

- Understand the stages of a multi-stage APT attack.
- Identify suspicious login activities.
- Analyse possible persistence and privilege-related activities.
- Understand potential lateral movement and data exfiltration.
- Document security findings and recommend mitigation measures.

## 3. Attack Stages

The investigation documents the following stages:

1. **Initial Access:** Repeated failed login attempts followed by a successful administrator login.
2. **Persistence:** Creation of a scheduled task named System Update.
3. **Privilege Escalation:** Suspicious administrator access requiring further investigation.
4. **Lateral Movement:** Documented as a simulated attack stage; no actual movement between systems was performed.
5. **Data Exfiltration:** Unusual external network activity and a large outbound data transfer were identified.

## 4. Blue Team Investigation Findings

The event log analysis identified:

- Multiple failed login attempts for user Alice.
- Successful administrator login from the same source IP.
- Unexpected scheduled task creation.
- Unusual external network connection.
- Large outbound data transfer.

These activities may indicate a potential security incident and require further investigation.

## 5. Threat Intelligence and Mitigation

Potential indicators and recommended security measures include:

- Monitor repeated failed login attempts.
- Investigate unexpected administrator access.
- Review scheduled tasks for suspicious activity.
- Monitor unusual outbound network connections.
- Use YARA rules for suspicious file identification.
- Use Sigma rules for security event detection.
- Enable multi-factor authentication.
- Maintain and regularly review system logs.

## 6. Tools and Environment

- Ubuntu Linux
- Linux Terminal
- Nano Text Editor
- APT Event Logs
- Basic Linux Log Analysis Commands

YARA and Sigma are included as recommended detection approaches; they were not executed in this lab.

## 7. Project Structure

```text
APT-Multi-Stage-Attack/
│
├── APT-Incident-Response-Report.txt
│
├── Red-Team/
│   └── Attack-Simulation.txt
│
├── Blue-Team/
│   └── Detection-Investigation.txt
│
├── Threat-Intelligence/
│   └── IoCs-YARA-Sigma-Mitigation.txt
│
├── Project-Structure.jpeg
├── Red-Team.jpeg
├── Blue-Team.jpeg
└── Threat-Intelligence.jpeg
```

## 8. Conclusion

This project provided practical experience in documenting a multi-stage APT scenario, analysing suspicious log events, understanding attack techniques, and identifying defensive measures.

It demonstrates the importance of continuous monitoring, threat detection, incident investigation, and collaboration between Red Team and Blue Team operations
