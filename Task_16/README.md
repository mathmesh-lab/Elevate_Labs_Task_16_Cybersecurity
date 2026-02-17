# Task 16: Incident Response & Security Breach Simulation

# Objective

The objective of this task is to simulate a basic security incident, analyze system logs to identify suspicious activity, perform incident response actions, and document the complete incident handling process.

# Tools Used

- Linux System Logs
- SSH Service
- Operating System: Kali Linux

# Incident Simulated

- Repeated Failed SSH Login Attempts (Unauthorized Access / Brute Force Attempt)

This incident was chosen because it is a common real-world attack scenario and can be safely simulated on a local system.

# Scope & Environment

- Target System: Localhost
- IP Address: 127.0.0.1
- Service Affected: SSH (Port 22)

# Incident Detection

The incident was detected by monitoring Linux authentication logs:

- Log file analyzed:

/var/log/auth.log

Multiple failed login attempts were observed for an invalid user, indicating a possible brute-force attack.

# Incident Classification

- Attack Type: Unauthorized Access / Brute Force
- Severity: Medium to High
- Impact: Risk of credential compromise and unauthorized system access

# Containment Actions

To prevent further unauthorized access:

- SSH access was restricted
- Authentication attempt limits were enforced
- Suspicious login attempts were blocked

These actions helped stop the incident from spreading or causing further damage.

# Eradication & Root Cause Analysis

1. Root Cause

- Lack of authentication attempt limits
- SSH service exposed without sufficient restrictions

2. Actions Taken

- Hardened SSH configuration
- Reduced allowed authentication attempts
- Disabled unnecessary access paths

# Recovery

- SSH service was restarted after configuration changes
- System logs were monitored to ensure no further suspicious activity
- System was restored to a secure operational state

# Incident Timeline

Time	Event
T1	Failed SSH login attempts detected
T2	Authentication logs analyzed
T3	Incident classified as brute force attack
T4	SSH access restricted (containment)
T5	Security configurations hardened
T6	System restored and monitored

# Preventive Security Recommendations

- Enable intrusion prevention tools such as Fail2Ban
- Enforce strong password policies
- Use SSH key-based authentication
- Monitor system logs regularly
- Disable unused services and accounts

# Final Outcome

This task provided hands-on experience in:

- Incident detection using system logs
- Incident classification and severity assessment
- Containment, eradication, and recovery processes
- Documentation of incident response activities