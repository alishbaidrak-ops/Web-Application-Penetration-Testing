Mediroza Hospital – Web Application Penetration Testing
Week 4 Project | Networkwalks Cybersecurity Internship
Project Information
Field| Details
Project Title| Mediroza Hospital – Web Application Penetration Testing
Internship| Networkwalks Cybersecurity Internship
Batch| B084C
Week| Week 04
Pen Tester| Alishba
Target Application| Mediroza General Hospital (CTF Target)
Testing Type| Black-Box Web Application Penetration Testing
Assessment| Authorized CTF Engagement
Overall Risk Level| Critical
1. Project Overview
This project involved conducting an authorized penetration test against the Mediroza General Hospital web application, focusing on identifying security vulnerabilities, analyzing potential risks, and documenting security weaknesses.
The assessment covered multiple areas of web application security, including:
- Reconnaissance and information gathering.
- Directory listing and sensitive file exposure.
- SQL Injection and authentication bypass.
- Encrypted PDF password security testing.
- PDF metadata analysis.
- Sensitive database exposure.
- Risk assessment and security recommendations.
The main objective was to understand how security misconfigurations and application vulnerabilities can expose confidential information and affect overall application security.
2. Objectives
The key objectives of this assessment were:
1. Identify publicly accessible directories and sensitive files.
2. Examine authentication mechanisms for SQL Injection vulnerabilities.
3. Assess the security of encrypted PDF documents.
4. Analyze exposed files and database information.
5. Identify sensitive information disclosure.
6. Evaluate the severity of discovered vulnerabilities.
7. Provide practical remediation recommendations.
3. Tools & Technologies Used
The following tools and technologies were used during the assessment
Tool / Technology| Purpose
Browser| Web application inspection
cURL| HTTP requests and response analysis
Python 3.12| Scripting and security analysis
pikepdf| PDF security analysis
PyPDF2| PDF document processing
PyCryptodome| Cryptographic analysis
SecLists| Password wordlists
XATO Wordlists| Password testing
Custom Python Script| PDF password verification
Manual SQL Injection Testing| Authentication security assessment
4. Testing Methodology
The penetration testing process was divided into four milestones.
M1 – Reconnaissance & Unauthorized Access
Activities performed:
- Inspected the target web application.
- Reviewed the "robots.txt" file.
- Identified publicly accessible directories.
- Examined directory listing configurations.
- Tested the patient login functionality.
- Identified an SQL Injection vulnerability.
Key Findings:
- Exposed directories: "/old/", "/patient/", "/staff/"
- Publicly accessible SQL database backup.
- SQL Injection vulnerability in the patient login functionality.
- Authentication bypass through SQL Injection.
M2 – Encrypted PDF File Analysis
Activities performed:
- Accessed three encrypted PDF lab reports through the CTF patient portal.
- Examined PDF encryption mechanisms.
- Conducted password testing using wordlists.
- Analyzed PDF metadata.
- Performed known-plaintext metadata recovery.
Results:
Report| Testing Result
Report 1| Password successfully recovered
Report 2| Password successfully recovered
Report 3| Full content not decrypted; metadata recovered
Two PDF passwords were successfully recovered due to weak password protection.
The third report's metadata was recovered through cryptographic analysis.
M3 – Data Analysis & Sensitive Information Exposure
Activities performed:
- Analyzed the exposed SQL database backup.
- Identified database tables.
- Examined the categories of exposed information.
- Assessed the potential impact of unauthorized data access.
Exposed Database Information:
Database Table| Exposed Information
Staff| Employee details, contact information, identification data and salaries
Shareholders| Shareholder details, share percentages and shareholding information
Key Observation:
The publicly accessible database backup contained confidential employee and shareholder information, creating a significant data confidentiality risk.

M4 – Risk Assessment & Remediation
The final milestone focused on:
- Evaluating discovered vulnerabilities.
- Assigning risk severity levels.
- Assessing potential security impacts.
- Preparing recommendations.
- Documenting remediation measures.
5. Vulnerabilities Identified

The assessment identified the following security vulnerabilities:

ID| Vulnerability| Severity
F1| Exposed Directory Listings| Critical
F2| SQL Injection – Authentication Bypass| Critical
F3| Staff Login – No Successful Exploitation| Not Exploited
F4| Weak PDF Passwords| High
F5| Known-Plaintext Metadata Exposure| Medium
F6| Exposed SQL Database Backup| Critical
F7| Verbose SQL Error Disclosure| Low

5.1 Exposed Directory Listings

Description:

The application exposed multiple directories through directory indexing.

Affected Directories:

- "/old/"
- "/patient/"
- "/staff/"

Impact:

Unauthorized visitors could browse directory contents and access sensitive files, including a SQL database backup.

Severity: Critical

5.2 SQL Injection – Authentication Bypass

Description:

The patient login functionality was vulnerable to SQL Injection.

Testing identified that manipulated input could bypass the authentication mechanism and provide access to the patient portal.

Impact:

- Unauthorized portal access.
- Exposure of restricted patient reports.
- Potential compromise of confidential information.

Severity: Critical

5.3 Weak PDF Password Protection

Description:

Three encrypted PDF lab reports were examined. Two documents used weak passwords that were successfully recovered through password testing.

Impact:

Weak passwords reduced the effectiveness of document encryption.

Severity: High

5.4 PDF Metadata Exposure

Description:

A known-plaintext attack was used to recover metadata from the third encrypted PDF report.

Impact:

Sensitive document metadata was exposed, including report-related information and a reference to the database backup.

Severity: Medium

5.5 Exposed SQL Database Backup

Description:

A publicly accessible SQL database backup was identified in the exposed "/old/" directory.

The backup contained employee and shareholder information.

Impact:

- Confidential employee information exposure.
- Salary information disclosure.
- Personal identification data exposure.
- Shareholder information disclosure.

Severity: Critical

5.6 Verbose SQL Error Disclosure

Description:

The patient login functionality displayed detailed MySQL error messages.

Impact:

Technical information disclosure could help attackers understand the application's database behavior.

Severity: Low

---

 6. Risk Assessment Summary

Vulnerability| Risk Level| Potential Impact
Exposed Directory Listings| Critical| Unauthorized file access
SQL Injection| Critical| Authentication bypass
Exposed Database Backup| Critical| Confidential data exposure
Weak PDF Passwords| High| Unauthorized document access
PDF Metadata Exposure| Medium| Information disclosure
Verbose SQL Errors| Low| Technical information leakage

Overall Security Risk: CRITICAL

The combined vulnerabilities could allow an unauthenticated remote attacker to access confidential application data.

---

7. Recommendations & Remediation

The following security improvements are recommended:

No.| Security Recommendation
1| Disable directory indexing on the web server.
2| Remove database backups from publicly accessible web directories.
3| Implement parameterized queries and prepared statements.
4| Enforce strong and unique passwords for encrypted documents.
5| Disable detailed SQL error messages in production environments.
6| Implement proper authorization checks for document downloads.
7| Remove or randomize sensitive PDF metadata.
8| Upgrade outdated application components.
9| Review exposed personal information and follow appropriate data breach procedures.
10| Restrict sensitive path disclosure through "robots.txt" as an additional defensive measure.

---

⚠️ 8. Testing Limitations

The assessment had the following limitations:

- The third PDF report's full content could not be decrypted.
- Staff login did not respond successfully to the tested SQL Injection payloads.
- "/patient/error_log" and "/.git/" returned HTTP 403 Forbidden.
- Automated testing did not capture screenshots; evidence was documented through HTTP transcripts and recovered data.

---

📚 9. Key Learning Outcomes

Through this project, the following concepts were explored:

- Practical web application reconnaissance.
- Directory enumeration and information disclosure.
- SQL Injection vulnerability identification.
- Authentication security testing.
- PDF encryption and password security.
- Cryptographic analysis and metadata recovery.
- Database exposure assessment.
- Vulnerability classification and risk assessment.
- Security remediation and reporting.
This project strengthened my understanding of how multiple security weaknesses can combine to create serious risks for web applications.
10. Conclusion
The Mediroza Hospital penetration testing assessment demonstrated how exposed directories, weak authentication mechanisms, insecure document encryption, and publicly accessible database backups can compromise application security.
The assessment identified multiple vulnerabilities, including three critical-risk findings.
Implementing the recommended security controls can significantly improve the confidentiality and integrity of application data.
Project Credits
Role| Details
Pen Tester| Alishba
Internship Organization| Networkwalks
Internship Batch| B084C
Project| Week 4 – Web Application Penetration Testing

Learning through practical cybersecurity assessments and hands-on security testing.

#CyberSecurity #PenetrationTesting #WebApplicationSecurity #SQLInjection #Networkwalks #CyberSecurityInternship
