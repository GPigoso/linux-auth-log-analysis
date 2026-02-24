# Linux Log Analysis Commands Used

---

## View authentication logs

cat /var/log/auth.log

---

## Identify failed login attempts

grep "Failed password" auth.log

---

## Count failed login attempts

grep "Failed password" auth.log | wc -l

---

## Identify sudo activity

grep "sudo" auth.log

---

## Search for specific IP

grep "192.168.1.100" auth.log

---

## Purpose

These commands help SOC Analysts detect:

• Unauthorized access attempts  
• Brute force attacks  
• Privilege escalation  
• Suspicious activity  
