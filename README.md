# NETWORKWALK-Aakash-B084-WK4.-CYBERSECURITY-LAB-SETUp
PENETRATION TESTING REPORT
Mediroza General Hospital
Project: Networkwalks – Week 4
Batch: B082
Target: https://medirozahospital.com
Assessment Type: Web Application Penetration Testing
Report Status: Final
Classification: Confidential
________________________________________
1. Executive Summary
A penetration testing assessment was conducted on the Mediroza General Hospital web application to identify security vulnerabilities, evaluate potential risks, and understand the exposure of confidential information.
The assessment covered initial reconnaissance, login-page security testing, PDF document access, password protection, metadata analysis, and database backup exposure.
The assessment identified seven security vulnerabilities, including SQL injection, username enumeration, weak PDF passwords, directory listing, and exposure of confidential employee and shareholder information.
These vulnerabilities could potentially allow unauthorized access to sensitive hospital information and compromise the confidentiality of organizational data.
2. Objectives
The main objectives of this penetration testing assessment were:
•	To identify security weaknesses in the hospital's web application.
•	To examine the login authentication mechanism.
•	To test the security of protected PDF documents.
•	To analyze document metadata for sensitive information.
•	To identify exposed directories and database backups.
•	To evaluate the potential impact of identified vulnerabilities.
•	To provide recommendations for improving overall security.
3. Scope of Assessment
The assessment covered the following areas:
Component	Assessment
Web application	Reconnaissance and security testing
Login page	Username enumeration and SQL injection
Patient reports	PDF access and password security
PDF metadata	Author and comment analysis
Old directory	Directory listing configuration
SQL backup	Employee and shareholder data exposure
Target: Mediroza General Hospital
4. Methodology
The assessment followed four milestones.
Milestone 1 – Initial Access
Reconnaissance was performed to identify publicly discoverable directories and the patient login page.
The login functionality was examined for username enumeration and SQL injection vulnerabilities.
The assessment demonstrated that different error messages revealed whether a username existed. SQL syntax errors also indicated insufficient input handling.
The solution document reports that authentication could be bypassed and three patient reports became accessible.
Milestone 2 – Crack the Encryption
Three encrypted PDF reports were examined to evaluate their password protection.
The assessment results were:
PDF Report	Password Assessment
patient_report_1.pdf	Weak password identified
patient_report_2.pdf	Weak password identified
patient_report_3.pdf	Password identified using a larger wordlist
The results demonstrated that the PDF documents were protected using passwords that could be recovered through wordlist-based testing.
Milestone 3 – Deep Reconnaissance
The metadata of the third PDF report was examined.
The following information was identified:
•	Author: j.malik
•	Comments: Database backup moved to the old directory before the website migration.
Further investigation identified an exposed old directory containing a database backup named:
mediroza_db_backup_2019.sql
The database contained two important tables:
1.	Staff – employee details and monthly salaries.
2.	Shareholders – shareholder names, ownership percentages and share classes.
The metadata author was linked to Jameel Malik, listed in the staff database as the IT Systems Administrator.
This connected the document metadata clue with the exposed database backup.
Milestone 4 – Penetration Testing Findings
5. Vulnerability Assessment Summary
The assessment identified seven vulnerabilities.
No.	Vulnerability	Location	Risk
1	Username enumeration	patient/login.php	Medium
2	SQL injection login bypass	patient/login.php	Critical
3	Encrypted PDFs accessible after login bypass	patient/reports/	High
4	Weak PDF passwords	patient_report_*.pdf	High
5	Sensitive PDF metadata exposure	patient_report_3.pdf	Medium
6	Directory listing enabled	old/	Critical
7	Confidential database backup exposure	old/mediroza_db_backup_2019.sql	Critical
6. Detailed Findings
Finding 1: Username Enumeration
Risk: Medium
Location: patient/login.php
The login page displayed different error messages for valid and invalid usernames.
This could allow an attacker to identify registered accounts.
Recommendation: Use identical authentication error messages for incorrect usernames and passwords.
Finding 2: SQL Injection
Risk: Critical
Location: patient/login.php
The login form was found vulnerable to SQL injection. Database error messages indicated that user input was not handled securely.
The assessment solution also demonstrated an authentication bypass.
Recommendation:
•	Use prepared statements and parameterized queries.
•	Validate user input.
•	Apply secure database access controls.
•	Avoid exposing database errors to users.
Finding 3: Unauthorized Access to Encrypted PDF Reports
Risk: High
Location: patient/reports/
The assessment demonstrated that patient PDF reports could be accessed after the login authentication bypass.
This indicated insufficient protection of sensitive documents.
Recommendation:
•	Store sensitive documents outside the public web directory.
•	Implement server-side authorization checks.
•	Restrict access to authorized users only.
Finding 4: Weak PDF Passwords
Risk: High
Location: patient_report_*.pdf
The PDF password protection was found to be weak because the passwords could be recovered through wordlist-based testing.
Recommendation:
•	Use strong, unique passwords.
•	Apply appropriate encryption standards.
•	Avoid common and predictable passwords.
•	Review document access policies.
Finding 5: Sensitive PDF Metadata Exposure
Risk: Medium
Location: patient_report_3.pdf
The PDF metadata contained an author identifier and a comment revealing information about the location of an old database backup.
Recommendation:
•	Remove unnecessary metadata before distributing documents.
•	Review PDF properties before publication.
•	Establish secure document-handling procedures.
Finding 6: Directory Listing Enabled
Risk: Critical
Location: old/
The old directory was accessible and displayed its contents because directory listing was enabled.
This exposed files that should not have been publicly accessible.
Recommendation:
•	Disable directory listing on web servers.
•	Restrict access to internal directories.
•	Remove unnecessary files from public web locations.
Finding 7: Confidential Database Backup Exposure
Risk: Critical
Location: old/mediroza_db_backup_2019.sql
An exposed SQL database backup contained confidential hospital information.
The database included:
•	Employee names and job titles.
•	Department information.
•	Monthly salaries.
•	Contact and identification information.
•	Shareholder names.
•	Share percentages and share classes.
Recommendation:
•	Never store database backups in public web directories.
•	Restrict backup access to authorized administrators.
•	Encrypt database backups.
•	Rotate potentially exposed credentials.
•	Review access logs and investigate possible unauthorized downloads.
7. Database Exposure Analysis
The exposed database backup contained two main tables.
Table 1: Staff
•	Total employee records: 30
•	Included employee names, job titles and departments.
•	Included monthly salary information.
Table 2: Shareholders
•	Total shareholder records: 10
•	Total shareholding: 100%.
•	Included shareholder names, ownership percentages and share classes.
The exposure of these records represents a serious confidentiality risk.
8. Risk Analysis
Risk Level	Identified Issues	Priority
Critical	SQL injection, directory listing, database backup exposure	Immediate
High	PDF access control, weak PDF passwords	High
Medium	Username enumeration, PDF metadata exposure	Moderate
The critical vulnerabilities should be addressed first because they could result in unauthorized access to application functionality and confidential organizational data.
9. Recommendations and Remediation
The following security improvements are recommended:
1.	Authentication Security: Implement secure authentication and consistent login error messages.
2.	SQL Injection Prevention: Use parameterized queries and prepared statements.
3.	PDF Access Control: Store sensitive reports securely and enforce authorization checks.
4.	Password Security: Use strong, unique passwords and suitable encryption.
5.	Metadata Protection: Remove unnecessary metadata before distributing documents.
6.	Directory Security: Disable directory listing and restrict access to sensitive folders.
7.	Database Backup Security: Store backups outside the public web root and encrypt them.
8.	Monitoring: Regularly monitor application logs and investigate suspicious access.
9.	Security Audits: Conduct periodic vulnerability assessments and configuration reviews.
10. Conclusion
The penetration testing assessment of Mediroza General Hospital identified seven security vulnerabilities across its web application, document storage, and database backup environment.
The most serious issues were SQL injection, directory listing, and confidential database backup exposure.
The assessment also demonstrated how weaknesses in authentication, document protection, and server configuration can combine to expose sensitive organizational information.
Implementing the recommended security controls will help strengthen the hospital's application security, protect confidential records, and reduce the risk of unauthorized access.
Final Assessment: Immediate remediation of all Critical findings is recommended, followed by the High and Medium findings.
________________________________________
Prepared For: Mediroza General Hospital
Project: Networkwalks – Batch B082, Week 4
Document: Final Penetration Testing Report
Confidentiality Notice: This report contains security assessment findings and references to confidential organizational information. It should only be shared with authorized personnel.
Authorization Notice: The assessment is based on the supplied educational project solution. Security testing must only be conducted on systems for which explicit authorization has been granted.
Some screenshot of project 
    
 
    
