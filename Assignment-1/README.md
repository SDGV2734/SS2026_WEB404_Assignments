# Assignment 1

![College of Science and Technology Logo.jpeg](Assignment%201/College_of_Science_and_Technology_Logo.jpeg)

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
\large \mathbf{\textsf{Assignment 1  }}
$$

$$
\large \mathbf{\textsf{Submitted by: Sonam Dorji Ghalley  }}
$$

$$
\large \mathbf{\textsf{Student No: 02230299  }}
$$

## 1. Introduction

Web applications may contain security weaknesses that attackers can exploit to access sensitive information or compromise a system. Vulnerability assessment helps identify these weaknesses so that they can be fixed before an attack occurs.

In this assignment, Nikto is used to perform a vulnerability assessment on Damn Vulnerable Web Application (DVWA). Nikto is an open-source web server scanner that detects potential security problems such as missing security headers, outdated server software, exposed files and insecure configurations.

DVWA is an intentionally vulnerable web application developed for cybersecurity learning and testing. It provides a safe environment for practicing vulnerability assessment techniques.

## 2. Objectives

The objectives of this assignment are:

1. To understand how the Nikto vulnerability scanner works.
2. To perform a vulnerability scan on DVWA.
3. To identify potential security weaknesses in the web server.
4. To interpret the findings and recommend possible solutions.

## 3. Tools Used

The following tools were used for this practical assignment:

| Tool | Purpose |
| --- | --- |
| Kali Linux | Operating system used for testing |
| Nikto | Web server vulnerability scanner |
| DVWA | Sample vulnerable web application |
| Firefox | Browser used to access DVWA |

**Target Website:** `http://127.0.0.1/dvwa/`

## 4. Methodology / Procedure

### Step 1: Accessing DVWA

DVWA was already installed in the Kali Linux virtual machine. The application was accessed by opening Firefox and entering the following address:

`http://127.0.0.1/dvwa/`

This confirmed that the DVWA website was running and accessible within the local testing environment.

![image.png](Assignment%201/image.png)

### Step 2: Checking Nikto Installation

The Kali Linux terminal was opened, and the following command was used to check whether Nikto was installed:

`nikto -Version`

This command displays information about the installed Nikto version.

![image.png](Assignment%201/image%201.png)

### Step 3: Checking the Web Server

Before scanning the website, the server response was checked using the following command:

`curl -I http://127.0.0.1/dvwa/`

The command retrieves HTTP response headers from the web server and helps confirm that the target is responding.

![image.png](Assignment%201/image%202.png)

### Step 4: Scanning DVWA Using Nikto

The following command was executed in the terminal:

`nikto -h http://127.0.0.1/dvwa/`

Nikto scanned the target web server and checked for potential vulnerabilities, including server misconfigurations, missing security headers and exposed resources.

![image.png](Assignment%201/image%203.png)

## 5. Results and Findings

The vulnerability assessment was conducted using Nikto v2.6.0 on the DVWA web application hosted locally at `http://127.0.0.1/dvwa/`.

The scan identified several potential security weaknesses, including missing HTTP security headers, enabled directory indexing, accessible configuration directories and exposed Git repository files.

The scan sent **8,040 HTTP requests**, encountered **16 errors** and reported **20 findings**. The web server was identified as Apache/2.4.66 (Debian).

The major findings are summarized in the following table.

| No. | Vulnerability / Finding | Risk Level |
| --- | --- | --- |
| 1 | Missing Content-Security-Policy (CSP) header | Medium |
| 2 | Missing X-Content-Type-Options header | Low |
| 3 | Missing Strict-Transport-Security (HSTS) header | Low* |
| 4 | Missing Referrer-Policy header | Low |
| 5 | Missing Permissions-Policy header | Low |
| 6 | Directory indexing enabled in `/dvwa/config/`, `/dvwa/tests/`, `/dvwa/database/` and `/dvwa/docs/` | Medium |
| 7 | Configuration information potentially exposed through `/dvwa/config/` | High (potential) |
| 8 | Git repository files exposed in `/dvwa/.git/` | High (potential) |
| 9 | `.gitignore` and `.dockerignore` files found | Low |
| 10 | Admin login page identified at `/dvwa/login.php` | Informational |

*HSTS is relevant to HTTPS deployments. Because this DVWA instance uses HTTP on localhost, the missing HSTS header is not considered an immediately exploitable issue in this laboratory.*

The risk levels represent preliminary assessments based on Nikto's output. Further verification would be required to confirm whether sensitive information can actually be accessed.

## 6. Interpretation of Findings

The Nikto scan identified several potential vulnerabilities and security configuration weaknesses in the DVWA web server.

### 6.1 Missing HTTP Security Headers

The scan reported that several recommended security headers were missing, including Content-Security-Policy, Strict-Transport-Security, Referrer-Policy, X-Content-Type-Options and Permissions-Policy.

These headers help browsers enforce security restrictions. For example, Content-Security-Policy can reduce certain cross-site scripting risks, while X-Content-Type-Options prevents browsers from incorrectly interpreting file content.

**Recommendation:** Configure appropriate HTTP security headers on the web server.

### 6.2 Directory Indexing Enabled

Nikto detected directory indexing in multiple DVWA directories, including `/config/`, `/tests/`, `/database/` and `/docs/`.

Directory indexing may allow visitors to view lists of files stored inside these directories. This could reveal information about the application's structure and potentially sensitive files.

**Recommendation:** Disable directory listing and restrict access to sensitive directories.

### 6.3 Potential Exposure of Configuration Information

Nikto reported that configuration information may be available through the `/dvwa/config/` directory.

Configuration files may contain database settings, credentials or other sensitive information. If such data is publicly accessible, it could increase the risk of unauthorized access.

The scan does not confirm that database passwords or other sensitive information were disclosed.

**Recommendation:** Restrict access to configuration directories and ensure sensitive files cannot be downloaded.

### 6.4 Exposed Git Repository Files

Nikto detected Git-related files, including `.git/HEAD`, `.git/config` and `.git/index`.

These files may reveal information about the application's source code and repository configuration. In some situations, exposed Git metadata can help attackers reconstruct portions of a website's source code.

**Recommendation:** Remove Git repository metadata from publicly accessible web directories or block HTTP access to `.git` files.

### 6.5 Admin Login Page Detected

Nikto identified an administrative login page at `/dvwa/login.php`.

A login page is a normal part of many web applications and is not automatically a vulnerability. However, authentication pages should have appropriate security protections.

**Recommendation:** Use strong authentication controls, secure session management and login attempt restrictions where appropriate.

### 6.6 Overall Interpretation

The assessment identified potentially significant weaknesses involving directory indexing, accessible configuration paths and Git repository exposure. Missing HTTP security headers were also reported.

The most important issues to investigate further are the configuration directory and exposed Git files because they may reveal sensitive application information.

Since DVWA is intentionally vulnerable for educational purposes, these results demonstrate how Nikto can help identify possible web server security weaknesses. However, the findings do not establish that every reported issue can be successfully exploited.

## 8. Conclusion

This practical assignment demonstrates how Nikto can be used to assess the security of a web server hosting DVWA. The scanning process helps identify potential vulnerabilities and security misconfigurations that may affect the safety of a web application.

The exercise also shows the importance of understanding scan results and recommending suitable security improvements. Although Nikto can identify many potential security issues, further verification may be required to confirm whether a reported issue is exploitable.

Overall, the assignment provides practical experience in using a vulnerability assessment tool and understanding basic web security risks.

## 9. References

1. Nikto. (n.d.). *Nikto Web Server Scanner*. [https://github.com/sullo/nikto](https://github.com/sullo/nikto)
2. OWASP. (n.d.). *Damn Vulnerable Web Application (DVWA)*. [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
3. OWASP. (n.d.). *Web Security Testing Guide*. [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)