# Linux Authentication Log Investigation Report

---

## Incident Overview

Authentication logs were analyzed to identify suspicious login attempts and potential security incidents.

The investigation focused on detecting failed login attempts and abnormal authentication activity.

---

## Log Source

Linux authentication log:

/var/log/auth.log

---

## Analysis Process

The following commands were used to review the logs:

- cat auth.log
- grep "Failed password" auth.log
- grep "sudo" auth.log

---

## Findings

Multiple failed login attempts were identified.

Repeated login failures may indicate brute force attempts.

No successful unauthorized logins were confirmed.

---

## Security Impact

Potential brute force attack attempt.

No confirmed system compromise.

---

## Recommendations

Implement:

• SIEM monitoring  
• Alerting on failed login thresholds  
• Account lockout policies  

---

## Conclusion

Authentication log analysis successfully identified suspicious activity patterns.

Continuous monitoring is recommended.

---

## Analyst

Guilherme Pigoso Garcia  
SOC Analyst (Entry-Level)
