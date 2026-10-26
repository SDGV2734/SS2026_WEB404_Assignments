# Assignment 3

![College of Science and Technology Logo.jpeg](Assignment%203/College_of_Science_and_Technology_Logo.jpeg)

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
\large \mathbf{\textsf{Assignment 3 }}
$$

$$
\large \mathbf{\textsf{Submitted by: Sonam Dorji Ghalley  }}
$$

$$
\large \mathbf{\textsf{Student No: 02230299  }}
$$

## 1. Introduction

File uploading is a common feature in web applications that allows users to submit documents, images and other files. However, insecure file upload systems can allow attackers to submit malicious files that may compromise the web server or expose sensitive information.

In this assignment, Damn Vulnerable Web Application (DVWA) is used to demonstrate insecure file upload functionality. A separate secure file upload application is then developed using PHP to demonstrate how security measures can prevent potentially dangerous file uploads.

The assignment focuses on file validation, file size restrictions, secure storage and safe handling of uploaded files.

## 2. Objectives

The objectives of this assignment are:

1. To understand the security risks associated with file uploads.
2. To demonstrate insecure file uploads using DVWA.
3. To develop a secure file upload feature using PHP.
4. To implement file type, size and content validation.
5. To test whether the application rejects potentially dangerous uploads.

## 3. Tools Used

| Tool | Purpose |
| --- | --- |
| Kali Linux | Operating system used for testing |
| DVWA | Vulnerable application for demonstration |
| PHP | Programming language used to develop the upload feature |
| Apache | Web server used to host the application |
| Firefox | Browser used to access and test the application |

**DVWA URL:** [http://127.0.0.1/dvwa/](http://127.0.0.1/dvwa/)

**Secure Application URL:** [http://127.0.0.1/secure-upload.php](http://127.0.0.1/secure-upload.php)

## 4. Methodology / Procedure

### Step 1: Accessing DVWA

DVWA was accessed through Firefox in Kali Linux. The security level was set to Low, and the File Upload module was selected.

The module provides a file selection option that allows users to upload files to the web application.

![image.png](Assignment%203/image.png)

### Step 2: Uploading a Normal File

A normal text file named `test.txt` was created and selected for upload.

The file was submitted through the DVWA upload interface to observe how the application handles normal file uploads.

![image.png](Assignment%203/image%201.png)

### Step 3: Testing an Insecure File Upload

A harmless test file named `test-upload.php` was created and submitted through the DVWA File Upload module.

The purpose of this test was to determine whether the application accepts files with potentially dangerous extensions.

If accepted, it demonstrates insufficient file extension restrictions in the vulnerable application.

![image.png](Assignment%203/image%202.png)

### Step 4: Examining the Vulnerable Source Code

The View Source feature in DVWA was used to examine how files are uploaded.

The source code was reviewed to identify possible weaknesses related to file-type validation and storage location.

```php
<?php

if( isset( $_POST[ 'Upload' ] ) ) {
    // Where are we going to be writing to?
    $target_path  = DVWA_WEB_PAGE_TO_ROOT . "hackable/uploads/";
    $target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ] );

    // Can we move the file to the upload folder?
    if( !move_uploaded_file( $_FILES[ 'uploaded' ][ 'tmp_name' ], $target_path ) ) {
        // No
        echo '<pre>Your image was not uploaded.</pre>';
    }
    else {
        // Yes!
        echo "<pre>{$target_path} succesfully uploaded!</pre>";
    }
}

?>
```

### Step 5: Developing a Secure File Upload Application

A separate PHP application was developed to provide secure file upload functionality.

The application allows users to upload JPEG and PNG images while restricting unsupported file types.

The PHP file was created using the following command:

`sudo nano /var/www/html/secure-upload.php`

The application was accessed using Firefox.

![image.png](Assignment%203/image%203.png)

### Step 6: Implementing Security Measures

The following security measures were implemented:

**File Type Validation:** Only JPG, JPEG and PNG extensions are accepted.

**Content Validation:** The actual file type is checked using PHP functions instead of relying only on the filename.

**File Size Restriction:** Files larger than 2 MB are rejected.

**Random File Naming:** Uploaded files are given random names to reduce filename collisions and prevent unsafe use of user-supplied filenames.

**Secure Storage:** Uploaded files are stored outside the public web directory.

**CSRF Protection:** A session-based token is used to validate upload form submissions.

These measures help reduce the risk of malicious file uploads.

### Step 7: Testing a Valid File

A valid JPEG or PNG image smaller than 2 MB was selected and uploaded through the secure application.

The expected result was a successful upload message.

![image.png](Assignment%203/image%204.png)

### Step 8: Testing a Restricted File

The `test-upload.php` file was selected and submitted through the secure application.

The application was expected to reject the file because PHP is not included in the allowed file types.

![image.png](Assignment%203/image%205.png)

### Step 9: Testing File Content Validation

A text file named `fake.jpg` was created to test whether the secure application checks actual file content.

Although the file had a `.jpg` extension, its contents were not valid JPEG image data.

The application was expected to reject the file.

![image.png](Assignment%203/image%206.png)

### Step 10: Checking Secure File Storage

The storage directory was checked using the following command:

`sudo ls -lh /var/lib/dvwa-secure-uploads/`

This step was used to verify that successfully uploaded files were saved outside the public web directory with randomly generated filenames.

![image.png](Assignment%203/image%207.png)

## 5. Results and Findings

The practical compares file upload handling in DVWA and the protected PHP application.

### Table 1: File Upload Testing Results

| No. | Test Performed | Expected Result |
| --- | --- | --- |
| 1 | Normal text file uploaded in DVWA | File accepted at Low security |
| 2 | PHP extension uploaded in DVWA | File may be accepted at Low security |
| 3 | Valid JPG/PNG uploaded in secure application | Upload successful |
| 4 | PHP file uploaded in secure application | File rejected |
| 5 | Fake JPG containing plain text uploaded | File rejected |
| 6 | File larger than 2 MB uploaded | File rejected |
| 7 | Stored filename inspected | Randomly generated filename |

The table presents the expected results. The actual outcomes should be checked using the screenshots collected during testing.

### Table 2: Security Measures Implemented

| Security Measure | Purpose |
| --- | --- |
| File extension validation | Restricts unsupported file extensions |
| MIME type validation | Checks the detected file content type |
| Image validation | Checks whether the file has a recognized image structure |
| File size limit | Prevents uploads exceeding the configured limit |
| Random filenames | Reduces filename conflicts and unsafe filename handling |
| Storage outside webroot | Prevents direct web access to uploaded files |
| CSRF token | Protects the form against certain unauthorized submissions |

## 6. Interpretation of Findings

### 6.1 Insecure File Upload in DVWA

DVWA provides an intentionally vulnerable file upload module for cybersecurity training.

At the Low security level, the application may accept files without adequate validation of their extensions or contents.

Allowing unrestricted uploads can create security risks, particularly when uploaded files are stored in locations where server-side scripts can be executed.

### 6.2 File Type Validation

The secure upload application restricts accepted extensions to JPG, JPEG and PNG.

This prevents users from directly uploading files with unsupported extensions such as PHP.

### 6.3 File Content Validation

The application also checks the actual content of uploaded files.

For example, a text file renamed to `fake.jpg` should be rejected because changing a filename does not change the file's actual format.

This demonstrates why checking only file extensions is not sufficient.

### 6.4 File Size Restriction

A maximum file size of 2 MB was implemented.

This helps prevent excessively large file uploads from consuming unnecessary server resources.

### 6.5 Secure File Storage

Uploaded files are stored outside the public web directory.

The application also generates random filenames instead of storing files using their original names.

These measures reduce the risk of direct web access to uploaded files and filename-related problems.

### 6.6 Overall Interpretation

The DVWA exercise demonstrates how insecure file upload handling can introduce security risks.

The protected PHP application uses multiple safeguards to reduce these risks, including file type validation, content checking, file size restrictions and secure storage.

Although these controls improve security, further measures such as authentication, malware scanning and resource limits would be needed for a production application.

## 7. Recommendations

The following security practices are recommended:

1. Allow only file types required by the application.
2. Validate actual file content instead of trusting filenames.
3. Set appropriate maximum upload sizes.
4. Store uploaded files outside publicly accessible web directories.
5. Generate safe, random filenames.
6. Implement user authentication and access controls.
7. Use malware scanning when appropriate.
8. Regularly update and test the file upload application.

## 8. Conclusion

This assignment demonstrates the development and testing of a secure file upload feature using PHP, with DVWA serving as an intentionally vulnerable comparison application.

The practical shows how insufficient file upload restrictions can create security risks and how measures such as file validation, size restrictions, random filenames and protected storage can reduce those risks.

Overall, the assignment provides practical experience in identifying insecure file upload functionality and implementing safer web application development practices.

## 9. References

1. OWASP. (n.d.). *File Upload Cheat Sheet*. [https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
2. DVWA. (n.d.). *Damn Vulnerable Web Application*. [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
3. PortSwigger. (n.d.). *File Upload Vulnerabilities*. [https://portswigger.net/web-security/file-upload](https://portswigger.net/web-security/file-upload)