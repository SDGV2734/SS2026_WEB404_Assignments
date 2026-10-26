# Assignment 5

![College of Science and Technology Logo.jpeg](Assignment%205/College_of_Science_and_Technology_Logo.jpeg)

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
\large \mathbf{\textsf{Assignment 5}}
$$

$$
\large \mathbf{\textsf{Submitted by: Sonam Dorji Ghalley  }}
$$

$$
\large \mathbf{\textsf{Student No: 02230299  }}
$$

## 1. Introduction

SQL injection is a common web application vulnerability that occurs when user input is improperly included in database queries. Attackers can exploit this weakness to change how a database query operates, potentially gaining unauthorized access to information.

In this assignment, Damn Vulnerable Web Application (DVWA) is used to demonstrate different SQL injection techniques. DVWA is an intentionally vulnerable web application developed for cybersecurity training.

The practical focuses on understanding how SQL injection works, performing different injection tests, observing the responses, and learning how secure coding techniques can prevent these attacks.

## 2. Objectives

The objectives of this assignment are:

1. To understand SQL injection vulnerabilities in web applications.
2. To configure DVWA for SQL injection testing.
3. To perform basic, error-based, UNION-based, and boolean-based blind SQL injection tests.
4. To observe and interpret the results of the injection attempts.
5. To understand how input validation and prepared statements help prevent SQL injection.

## 3. Tools Used

| Tool | Purpose |
| --- | --- |
| Kali Linux | Operating system used for testing |
| DVWA | Vulnerable web application |
| Apache | Web server hosting DVWA |
| MariaDB/MySQL | Database system used by DVWA |
| PHP | Server-side programming language |
| Firefox | Browser used to perform SQL injection tests |

**Target Website:** [http://127.0.0.1/dvwa/](http://127.0.0.1/dvwa/)

**Testing Environment:** Local Kali Linux virtual machine

## 4. Methodology / Procedure

### Step 1: Accessing DVWA

DVWA was opened through Firefox in the Kali Linux virtual machine.

The security level was set to Low, and the SQL Injection module was selected from the navigation menu.

This module provides an input field where a user ID can be submitted to retrieve database information.

![image.png](Assignment%205/image.png)

### Step 2: Testing a Normal Database Query

The value `1` was entered into the User ID field.

This test was performed to observe how the application normally retrieves records from the database.

![image.png](Assignment%205/image%201.png)

### Step 3: Performing Basic SQL Injection

The following input was entered:

`1' OR '1'='1' #`

This input introduces a condition that is always true.

In a vulnerable SQL query, the condition may cause multiple database records to be returned instead of only the requested record.

![image.png](Assignment%205/image%202.png)

### Step 4: Performing an Error-Based SQL Injection Test

The following input was used:

`1'`

The single quotation mark was submitted to observe whether invalid SQL syntax caused the application to display a database error.

Error messages may reveal information about the SQL query or the database system.

![Screenshot 2569-10-26 at 3.03.43 PM.png](Assignment%205/Screenshot_2569-10-26_at_3.03.43_PM.png)

### Step 5: Performing UNION-Based SQL Injection

The following input was entered:

`1' UNION SELECT 'TEST','DEMO' #`

The UNION operator attempts to combine results from an additional SQL query with the original query.

Harmless test strings were used to observe whether additional values could be displayed by the application.

![image.png](Assignment%205/image%203.png)

### Step 6: Performing Boolean-Based Blind SQL Injection

The SQL Injection (Blind) module was selected in DVWA.

Two different inputs were tested.

True condition:

`1' AND '1'='1' #`

False condition:

`1' AND '1'='2' #`

The responses were compared to determine whether the application behaved differently depending on the logical condition.

![image.png](Assignment%205/image%204.png)

![image.png](Assignment%205/image%205.png)

### Step 7: Testing SQL Injection Prevention

The DVWA security level was changed to Impossible.

The SQL injection payload was tested again to observe whether the protected implementation prevented changes to the intended database query.

The source code was also examined to identify the use of prepared statements and input validation.

![image.png](Assignment%205/image%206.png)

source code for secure SQL injection

```php
<?php

if( isset( $_GET[ 'Submit' ] ) ) {
    // Check Anti-CSRF token
    checkToken( $_REQUEST[ 'user_token' ], $_SESSION[ 'session_token' ], 'index.php' );

    // Get input
    $id = $_GET[ 'id' ];

    // Was a number entered?
    if(is_numeric( $id )) {
        $id = intval ($id);
        switch ($_DVWA['SQLI_DB']) {
            case MYSQL:
                // Check the database
                $data = $db->prepare( 'SELECT first_name, last_name FROM users WHERE user_id = (:id) LIMIT 1;' );
                $data->bindParam( ':id', $id, PDO::PARAM_INT );
                $data->execute();
                $row = $data->fetch();

                // Make sure only 1 result is returned
                if( $data->rowCount() == 1 ) {
                    // Get values
                    $first = $row[ 'first_name' ];
                    $last  = $row[ 'last_name' ];

                    // Feedback for end user
                    echo "<pre>ID: {$id}<br />First name: {$first}<br />Surname: {$last}</pre>";
                }
                break;
            case SQLITE:
                global $sqlite_db_connection;

                $stmt = $sqlite_db_connection->prepare('SELECT first_name, last_name FROM users WHERE user_id = :id LIMIT 1;' );
                $stmt->bindValue(':id',$id,SQLITE3_INTEGER);
                $result = $stmt->execute();
                $result->finalize();
                if ($result !== false) {
                    // There is no way to get the number of rows returned
                    // This checks the number of columns (not rows) just
                    // as a precaution, but it won't stop someone dumping
                    // multiple rows and viewing them one at a time.

                    $num_columns = $result->numColumns();
                    if ($num_columns == 2) {
                        $row = $result->fetchArray();

                        // Get values
                        $first = $row[ 'first_name' ];
                        $last  = $row[ 'last_name' ];

                        // Feedback for end user
                        echo "<pre>ID: {$id}<br />First name: {$first}<br />Surname: {$last}</pre>";
                    }
                }

                break;
        }
    }
}

// Generate Anti-CSRF token
generateSessionToken();

?>
```

## 5. Results and Findings

The SQL injection tests were designed to demonstrate how insecure database queries may be manipulated through user input.

### Table 1: SQL Injection Testing Results

| No. | Test Performed | Expected Result | Security Risk |
| --- | --- | --- | --- |
| 1 | Normal User ID (`1`) | A matching user record is displayed | None |
| 2 | Basic SQL injection | Multiple records may be displayed | High |
| 3 | SQL syntax error test | Database error may be displayed | Medium |
| 4 | UNION-based injection | Additional test values may appear | High |
| 5 | Boolean-based blind injection (true) | Positive or valid response | High if injection is confirmed |
| 6 | Boolean-based blind injection (false) | Negative or missing-user response | High if injection is confirmed |
| 7 | SQL injection at Impossible level | Injected SQL is not executed | Protection expected |

*Note: The results above are expected outcomes. The actual observations must be verified using screenshots from DVWA.*

### Table 2: Types of SQL Injection Tested

| SQL Injection Type | Description |
| --- | --- |
| Basic SQL injection | Changes query logic using an always-true condition |
| Error-based testing | Uses invalid SQL syntax to observe database errors |
| UNION-based injection | Attempts to combine the results of multiple SQL queries |
| Boolean-based blind injection | Determines information from differences between true and false responses |

## 6. Interpretation of Findings

### 6.1 Basic SQL Injection

The basic SQL injection test demonstrates how improperly handled input can change the logic of a database query.

An always-true condition may cause the application to retrieve more records than intended.

This indicates that user-supplied data may be interpreted as SQL instructions rather than ordinary input.

### 6.2 Error-Based SQL Injection Test

The single quotation mark test checks how the application handles invalid SQL syntax.

A detailed SQL error may reveal information about the query structure or database system.

Such information can assist attackers in developing further injection attempts.

### 6.3 UNION-Based SQL Injection

UNION-based SQL injection attempts to add another query to the original database request.

If successful, additional values can appear alongside the application's normal results.

This demonstrates how insecure database queries may allow information beyond the intended query to be retrieved.

### 6.4 Boolean-Based Blind SQL Injection

Blind SQL injection occurs when the application does not directly display database information but reveals differences in its responses.

By comparing true and false conditions, a tester may determine how the database evaluates the injected statements.

This shows that hiding database output alone does not completely prevent SQL injection.

### 6.5 SQL Injection Prevention

The Impossible security level demonstrates stronger database handling practices.

Prepared statements separate SQL instructions from user-supplied values. This prevents input from changing the structure of the SQL query.

Input validation provides additional protection by ensuring that submitted values match expected formats.

### 6.6 Overall Interpretation

The tests demonstrate several ways that insecure SQL queries can be manipulated.

Basic injection can change query conditions, syntax errors may disclose information, UNION injection may introduce additional query results, and blind injection can reveal information through differences in application responses.

The comparison with DVWA's Impossible security level demonstrates the importance of secure database programming.

## 7. Recommendations

The following measures are recommended to prevent SQL injection:

1. **Use prepared statements:** Separate user input from SQL query structure.
2. **Validate input:** Accept only the expected data types and formats.
3. **Restrict database privileges:** Give application database accounts only the permissions they require.
4. **Avoid detailed database errors:** Do not expose internal error messages to users.
5. **Use secure coding practices:** Avoid constructing SQL queries through direct string concatenation.
6. **Conduct security testing:** Regularly assess web applications for injection vulnerabilities.
7. **Use WAF protection:** A Web Application Firewall can provide additional protection but should not replace secure code.

## 8. Conclusion

This assignment demonstrates different types of SQL injection attacks using DVWA in a controlled Kali Linux environment.

The practical covers basic SQL injection, error-based testing, UNION-based injection, and boolean-based blind SQL injection.

The exercises help explain how attackers may manipulate database queries when web applications fail to handle user input securely.

The assignment also demonstrates the importance of prepared statements, input validation and database security controls in preventing SQL injection.

Overall, the practical provides useful experience in identifying SQL injection vulnerabilities and understanding methods to reduce associated security risks.

## 9. References

1. OWASP. (n.d.). *SQL Injection Prevention Cheat Sheet*. [https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
2. OWASP. (n.d.). *Web Security Testing Guide: Testing for SQL Injection*. [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)
3. DVWA. (n.d.). *Damn Vulnerable Web Application*. [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
4. PortSwigger. (n.d.). *SQL Injection*. [https://portswigger.net/web-security/sql-injection](https://portswigger.net/web-security/sql-injection)