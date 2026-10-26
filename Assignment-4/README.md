# Assignment 4

![College of Science and Technology Logo.jpeg](Assignment%204/College_of_Science_and_Technology_Logo.jpeg)

$$
\huge \begin{array}{c} \mathbf{\textsf{Royal University of Bhutan,}} \\ \mathbf{\textsf{College of Science and Technology}} \end{array}
$$

$$
\Large \mathbf{\textsf{WEB404: Secure Coding Practices}}
$$

$$
\Large \mathbf{\textsf{Computing Technologies Department  }}
$$

$$
\large \mathbf{\textsf{Assignment 4 }}
$$

$$
\large \mathbf{\textsf{Submitted by: Sonam Dorji Ghalley  }}
$$

$$
\large \mathbf{\textsf{Student No: 02230299  }}
$$

## 1. Introduction

Web applications can be exposed to security attacks such as SQL injection, cross-site scripting (XSS), command injection and unauthorized access attempts. These attacks may compromise sensitive information or affect the security of a web server.

A Web Application Firewall (WAF) is a security tool that monitors HTTP requests and helps detect or block suspicious activities before they reach a web application.

In this assignment, ModSecurity is configured with the OWASP Core Rule Set to protect Damn Vulnerable Web Application (DVWA), which is running on a Kali Linux virtual machine.

The practical demonstrates how to configure a WAF, test its detection and blocking functions, and analyze the results.

## 2. Objectives

The objectives of this assignment are:

1. To understand the purpose of a Web Application Firewall.
2. To install and configure ModSecurity on Apache.
3. To enable the OWASP Core Rule Set.
4. To test the WAF against common web attack patterns.
5. To analyze the WAF responses and security logs.

## 3. Tools Used

| Tool | Purpose |
| --- | --- |
| Kali Linux | Operating system used for testing |
| DVWA | Vulnerable web application used as a test target |
| Apache | Web server hosting DVWA |
| ModSecurity | Web Application Firewall |
| OWASP Core Rule Set | Security rules for detecting common attacks |
| Curl | Tool for sending HTTP requests |
| Firefox | Browser used to access DVWA |

**Target URL:** [http://127.0.0.1/dvwa/](http://127.0.0.1/dvwa/)

**Testing Environment:** Local Kali Linux virtual machine

## 4. Methodology / Procedure

### Step 1: Accessing DVWA

DVWA was opened through Firefox in Kali Linux to confirm that the web application was running before configuring the WAF.

![image.png](Assignment%204/image.png)

### Step 2: Installing ModSecurity

ModSecurity and the OWASP Core Rule Set were installed using the Kali Linux terminal.

Commands used:

`sudo apt install libapache2-mod-security2 modsecurity-crs -y`

The ModSecurity Apache module was enabled using:

`sudo a2enmod security2`

The loaded module was checked using:

`sudo apache2ctl -M | grep security2`

![image.png](Assignment%204/image%201.png)

### Step 3: Configuring ModSecurity

The ModSecurity configuration file was opened using:

`sudo nano /etc/modsecurity/modsecurity.conf`

The rule engine was initially configured in detection-only mode:

`SecRuleEngine DetectionOnly`

In this mode, suspicious requests can be detected and logged without being blocked.

![image.png](Assignment%204/image%202.png)

### Step 4: Enabling OWASP Core Rule Set

The OWASP Core Rule Set was installed to provide rules for detecting common web application attacks.

The Apache configuration was checked to verify that the CRS rules were included.

The configuration was tested using:

`sudo apache2ctl configtest`

Apache was then restarted:

`sudo systemctl restart apache2`

![image.png](Assignment%204/image%203.png)

### Step 5: Testing Attack Detection

A suspicious request containing a path traversal pattern was submitted using Curl.

Command:

`curl -i -G --data-urlencode "file=../../etc/passwd" http://127.0.0.1/dvwa/`

The WAF audit log was checked to determine whether the request was detected.

![image.png](Assignment%204/image%204.png)

### Step 6: Enabling WAF Protection

The ModSecurity configuration was changed from detection-only mode to blocking mode.

The following setting was applied:

`SecRuleEngine On`

Apache configuration was verified and the service was restarted.

![image.png](Assignment%204/image%205.png)

### Step 7: Testing Attack Blocking

A suspicious HTTP request was submitted to the local DVWA server using Curl.

The response was examined to determine whether the WAF blocked the request.

A WAF-generated HTTP 403 response indicates that the request was denied.

![image.png](Assignment%204/image%206.png)

### Step 8: Examining Security Logs

The ModSecurity audit log was examined using the following command:

`sudo tail -n 60 /var/log/apache2/modsec_audit.log`

The log was checked for suspicious requests, matched security rules and blocking events.

![image.png](Assignment%204/image%207.png)

### Step 9: Testing Additional Attack Patterns

Additional tests were performed using SQL injection and XSS patterns.

SQL injection test:

`curl -i -G --data-urlencode "id=1' OR '1'='1" http://127.0.0.1/dvwa/`

XSS test:

`curl -i -G --data-urlencode "name=<script>alert(1)</script>" http://127.0.0.1/dvwa/`

The responses and WAF logs were examined to determine whether the requests were detected or blocked.

![image.png](Assignment%204/image%208.png)

## 5. Results and Findings

The Web Application Firewall was tested to evaluate its ability to identify and block suspicious HTTP requests.

### Table 1: WAF Testing Results

| No. | Test Performed | Expected Result |
| --- | --- | --- |
| 1 | Accessing normal DVWA page | Request allowed |
| 2 | Path traversal pattern in detection-only mode | Suspicious request logged if matched |
| 3 | Enabling blocking mode | WAF rule engine activated |
| 4 | Suspicious path traversal and shell-path input | Request may be blocked with HTTP 403 |
| 5 | SQL injection pattern | Request detected or blocked if CRS rules match |
| 6 | XSS pattern | Request detected or blocked if CRS rules match |
| 7 | Checking audit logs | Matched rules and relevant request events recorded |

**Note:** These are expected results. Actual HTTP responses and rule matches must be recorded from the practical test.

### Table 2: WAF Security Features

| Security Feature | Purpose |
| --- | --- |
| Request inspection | Examines incoming HTTP requests |
| OWASP CRS | Detects common web attack patterns |
| Detection-only mode | Records suspicious activity without blocking |
| Blocking mode | Denies requests that trigger applicable blocking rules |
| Audit logging | Records security events for investigation |
| Anomaly scoring | Evaluates the combined severity of matched rules |

## 6. Interpretation of Findings

### 6.1 WAF Installation and Configuration

ModSecurity provides a security layer within the Apache web server.

The OWASP Core Rule Set supplies predefined rules that help identify suspicious web requests.

Together, they provide additional protection for DVWA.

### 6.2 Detection-Only Mode

In detection-only mode, ModSecurity monitors requests and records rule matches without actively blocking them.

This mode is useful during initial configuration because administrators can review alerts and identify possible false positives.

### 6.3 Blocking Mode

When the rule engine is enabled, ModSecurity can deny requests that violate configured security rules.

A WAF-generated HTTP 403 response provides evidence that a request has been blocked.

However, not every suspicious input is guaranteed to trigger a rule or exceed the configured blocking threshold.

### 6.4 Protection Against Common Attack Patterns

The OWASP Core Rule Set includes rules for detecting suspicious patterns associated with attacks such as SQL injection, cross-site scripting and path traversal.

The effectiveness of these rules depends on the WAF configuration and the characteristics of the request.

### 6.5 Security Logging

ModSecurity records security events in an audit log.

These logs can help administrators understand why requests were flagged or blocked, identify matched rules and investigate suspicious activity.

### 6.6 Overall Interpretation

The practical demonstrates how a Web Application Firewall can provide an additional layer of protection to a web application.

The configuration combines request inspection, attack detection, blocking rules and security logging.

Although a WAF helps reduce exposure to known attack patterns, it cannot prevent every attack and should be used together with secure coding and regular security assessments.

## 7. Recommendations

The following measures are recommended to improve web application security:

1. Keep ModSecurity and the OWASP Core Rule Set updated.
2. Use blocking mode after reviewing and tuning security rules.
3. Regularly monitor WAF alerts and audit logs.
4. Review false positives to avoid blocking legitimate users.
5. Restrict access to sensitive web application files and directories.
6. Continue using secure coding practices and vulnerability testing.
7. Avoid exposing deliberately vulnerable applications such as DVWA to public networks.

## 8. Conclusion

This assignment demonstrates the configuration and testing of a Web Application Firewall using ModSecurity, OWASP Core Rule Set and DVWA.

The practical covers installing and configuring the WAF, examining suspicious HTTP requests, enabling request blocking and checking security logs.

The exercise helps explain how WAFs can identify and reduce common web application threats while allowing normal application traffic.

Overall, the assignment highlights the importance of using Web Application Firewalls as part of a broader approach to web application security.

## 9. References

1. ModSecurity. (n.d.). *ModSecurity Documentation*. [https://modsecurity.org/](https://modsecurity.org/)
2. OWASP. (n.d.). *OWASP Core Rule Set*. [https://coreruleset.org/](https://coreruleset.org/)
3. OWASP. (n.d.). *Damn Vulnerable Web Application*. [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
4. OWASP. (n.d.). *Web Security Testing Guide*. [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)