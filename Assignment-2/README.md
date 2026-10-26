# Assignment 2

![College of Science and Technology Logo.jpeg](Assignment%202/College_of_Science_and_Technology_Logo.jpeg)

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
\large \mathbf{\textsf{Assignment 2 }}
$$

$$
\large \mathbf{\textsf{Submitted by: Sonam Dorji Ghalley  }}
$$

$$
\large \mathbf{\textsf{Student No: 02230299  }}
$$

## 1. Introduction

Command injection is a web security vulnerability that occurs when a web application allows user input to influence operating-system commands without proper validation. Attackers may exploit this weakness to execute unauthorized commands on the server.

In this assignment, Damn Vulnerable Web Application (DVWA) is used to demonstrate how command injection works. A separate secure command interface is then developed using PHP to demonstrate how such attacks can be prevented.

The practical focuses on understanding command injection, testing the vulnerability and implementing security measures such as input validation and safe command execution.

## 2. Objectives

The objectives of this assignment are:

1. To understand command injection vulnerabilities in web applications.
2. To demonstrate command injection using DVWA.
3. To develop a secure web-based command interface using PHP.
4. To implement safeguards against command injection.
5. To test and compare vulnerable and protected applications.

## 3. Tools Used

| Tool | Purpose |
| --- | --- |
| Kali Linux | Operating system used for testing |
| DVWA | Vulnerable application for demonstration |
| PHP | Programming language used to develop the secure interface |
| Apache | Web server used to host the application |
| Firefox | Browser used for testing |

**DVWA URL:** [http://127.0.0.1/dvwa/](http://127.0.0.1/dvwa/)

**Secure Application URL:** [http://127.0.0.1/safe-cli.php](http://127.0.0.1/safe-cli.php)

## 4. Methodology / Procedure

### Step 1: Accessing the DVWA Application

DVWA was opened using Firefox in Kali Linux. The application security level was set to Low, and the Command Injection module was selected.

This module allows users to enter an IP address and execute a ping request.

![image.png](Assignment%202/image.png)

### Step 2: Testing a Normal Command

The IP address `127.0.0.1` was entered into the input field.

The application was used to execute a ping request against the localhost address.

![image.png](Assignment%202/image%201.png)

### Step 3: Demonstrating Command Injection

The following input was used to test command injection:

`127.0.0.1; whoami`

The semicolon separates the original ping command from the additional `whoami` command.

In an insecure application, this input can cause both commands to execute, demonstrating how user input may influence the operating system.

![image.png](Assignment%202/image%202.png)

### Step 4: Examining the Vulnerable Source Code

The View Source option in DVWA was used to examine how the application executes commands.

The code was reviewed to understand how insufficient input validation and unsafe command construction can lead to command injection.

code from the DVWA 

```php
<?php

if( isset( $_POST[ 'Submit' ]  ) ) {
    // Get input
    $target = $_REQUEST[ 'ip' ];

    // Determine OS and execute the ping command.
    if( stristr( php_uname( 's' ), 'Windows NT' ) ) {
        // Windows
        $cmd = shell_exec( 'ping  ' . $target );
    }
    else {
        // *nix
        $cmd = shell_exec( 'ping  -c 4 ' . $target );
    }

    // Feedback for the end user
    echo "<pre>{$cmd}</pre>";
}

?>
```

![image.png](Assignment%202/image%203.png)

### Step 5: Creating a Secure Command Interface

A separate PHP application was created to provide a web-based command interface.

The application allows users to enter an IPv4 address and perform a ping test. It does not allow users to submit arbitrary operating-system commands.

The following command was used to create the PHP file:

`sudo nano /var/www/html/safe-cli.php`

The application was then accessed through Firefox.

![image.png](Assignment%202/image%204.png)

### Step 6: Implementing Security Measures

The following safeguards were implemented:

- **Input validation:** Only valid IPv4 addresses are accepted.
- **Fixed command:** The application executes only the predefined ping command.
- **Safe process execution:** The command and its arguments are supplied separately without using a shell.
- **Output encoding:** Special HTML characters are escaped before output is displayed.

These safeguards reduce the possibility of attackers injecting additional commands through the input field.

### Step 7: Testing the Secure Application

The secure interface was tested using a normal IP address:

`127.0.0.1`

The application was expected to execute the permitted ping command and display its output.

![image.png](Assignment%202/image%205.png)

The following injection input was then tested:

`127.0.0.1; whoami`

The input was expected to be rejected because it is not a valid IPv4 address.

![image.png](Assignment%202/image%206.png)

## 5. Results and Findings

The experiment compares how the vulnerable DVWA module and the protected PHP application handle user input.

| No. | Test Performed | Expected Result |
| --- | --- | --- |
| 1 | Normal IP address in DVWA | Ping command executes |
| 2 | `127.0.0.1; whoami` in DVWA at Low security | Additional command may execute |
| 3 | Normal IP address in secure application | Ping command executes |
| 4 | `127.0.0.1; whoami` in secure application | Input rejected |
| 5 | `127.0.0.1 && whoami` in secure application | Input rejected |
| 6 | `127.0.0.1 | whoami` in secure application | Input rejected |

**Note:** The table describes expected results. The final submission should confirm the actual outcomes using the screenshots collected during testing.

## 6. Interpretation of Findings

### 6.1 Command Injection in DVWA

DVWA's Low security Command Injection module demonstrates how unsafe handling of user input can allow additional operating-system commands to be executed.

The input `127.0.0.1; whoami` combines a valid IP address with an additional command.

If the application passes this input directly to a shell, both commands may be executed.

This shows how command injection can allow attackers to perform actions beyond the intended functionality of a web application.

### 6.2 Input Validation

The protected PHP application uses input validation to accept only valid IPv4 addresses.

Inputs containing characters such as semicolons, pipes or additional shell commands fail validation.

This prevents these inputs from being passed to the operating-system command.

### 6.3 Secure Command Execution

The secure application uses a predefined executable and supplies command arguments separately.

It does not create a shell command by joining user input with a command string.

This prevents shell command separators from being interpreted as additional instructions.

### 6.4 Comparison Between Vulnerable and Secure Applications

The vulnerable DVWA module demonstrates the risks associated with unsafe command execution.

In comparison, the secure PHP interface limits user input to an IPv4 address and restricts execution to a predefined command.

Together, input validation and safe command execution provide stronger protection against command injection attacks.

## 7. Recommendations

The following measures are recommended to prevent command injection in web applications:

1. **Validate user input:** Accept only expected input formats.
2. **Avoid unsafe shell execution:** Use safe programming interfaces instead of building shell command strings.
3. **Restrict commands:** Allow only predefined operations required by the application.
4. **Limit user permissions:** Run web applications with minimum necessary system privileges.
5. **Test regularly:** Conduct security testing to identify and fix potential vulnerabilities.

## 8. Conclusion

This assignment demonstrates the concept of command injection using DVWA and the development of a protected command interface using PHP.

The DVWA exercise illustrates how improper handling of user input may lead to unauthorized command execution. The secure application demonstrates how input validation, fixed commands and safe process execution can help prevent such attacks.

Overall, the practical provides an understanding of command injection vulnerabilities and the importance of secure coding practices in web application development.

## 9. References

1. OWASP. (n.d.). *OS Command Injection Defense Cheat Sheet*. [https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
2. DVWA. (n.d.). *Damn Vulnerable Web Application*. [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
3. PortSwigger. (n.d.). *OS Command Injection*. [https://portswigger.net/web-security/os-command-injection](https://portswigger.net/web-security/os-command-injection)