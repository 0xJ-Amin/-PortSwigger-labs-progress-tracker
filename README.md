# PortSwigger Web Security Academy - Solved Labs

![Total Labs](https://img.shields.io/badge/Total%20Labs%20Solved-17-blue) ![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--06--22-yellow) ![Level](https://img.shields.io/badge/Level-NEWBIE-green) ![Vulnerability labs](https://img.shields.io/badge/Completed-0%25-purple)

This file tracks my progress through [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs. I focus on web app pentesting, documenting key labs as full writeups (linked below) and logging all solves here for reference. Full writeups are reserved for first-time techniques, complex exploits, or custom tools.

## Level progress
- **Apprentice**: 16 of 61
- **Practitioner**: 13 of 174
- **Expert**: 0 of 39

## Categories Covered

- **Authentication vulnerabilities**: 0/14 lab
- **SQL injection**: 13/18 lab
- **Path traversal**: 6/6
- **Access control**: 0/13 lab
- **OS command injection**: 3/5

## Notes
- **Full Writeups**: Only for significant labs (e.g., chained exploits or scripted solutions). See `platforms/portswigger/` for details.
- **Tools Used**: Burp Suite

## How to Read
- **Columns**: 
  - `No`: Sequential lab number.
  - `Date`: When I solved it (YYYY-MM-DD).
  - `Topic`: Vulnerability category (e.g., API Testing, XSS).
  - `Lab Title`: Exact name from PortSwigger.
  - `Difficulty`: Apprentice, Practitioner, or Expert.
  - `Writeup Link`: Links to full writeup (if exists) or "N/A" for quick solves.

---

## Solved Labs

| No | Date       | Topic          | Lab Title                                   | Difficulty  | Writeup Link |
|----|------------|----------------|---------------------------------------------|-------------|--------------|
| 1  | 2026-06-15 |  SQL injection | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data  | APPRENTICE | N/A |
| 2  | 2026-06-15 |  SQL injection | SQL injection vulnerability allowing login bypass  | APPRENTICE | N/A |
| 3  | 2026-06-15 |  SQL injection   | SQL injection UNION attack, determining the number of columns returned by the query  | PRACTITIONER | N/A |
| 4  | 2026-06-16 |  SQL injection | SQL injection UNION attack, retrieving data from other tables | PRACTITIONER | N/A |
| 5  | 2026-06-17 |  SQL injection | SQL injection UNION attack, retrieving multiple values in a single column | PRACTITIONER | N/A |
| 6  | 2026-06-17 |  SQL injection | SQL injection attack, querying the database type and version on MySQL and Microsoft | PRACTITIONER | N/A |
| 7  | 2026-06-19 |  SQL injection | SQL injection UNION attack, finding a column containing text | PRACTITIONER | N/A |
| 8  | 2026-06-19 |  SQL injection | SQL injection attack, listing the database contents on non-Oracle databases | PRACTITIONER | N/A |
| 9  | 2026-06-19 |  SQL injection | Blind SQL injection with conditional responses | PRACTITIONER | N/A |
| 10  | 2026-06-19 |  SQL injection | Blind SQL injection with conditional errors | PRACTITIONER | N/A |
| 11  | 2026-06-19 |  SQL injection | Visible error-based SQL injection | PRACTITIONER | N/A |
| 12  | 2026-06-20 |  SQL injection |  Blind SQL injection with time delays and information retrieval | PRACTITIONER | N/A |
| 13  | 2026-06-21 |  SQL injection | Blind SQL injection with out-of-band interaction | PRACTITIONER | N/A |
| 14  | 2026-06-26 | Authentication  | Username enumeration via different respons | APPRENTICE | N/A |
| 15  | 2026-06-26 | Authentication | Username enumeration via subtly different responses | PRACTITIONER | N/A |
| 16  | 2026-06-27 | Authentication | Username enumeration via response timing | PRACTITIONER | N/A |
| 17  | 2026-06-30 | Path traversal | File path traversal, simple case | APPRENTICE | N/A |
| 18  | 2026-06-30 | Path traversal | File path traversal, traversal sequences blocked with absolute path bypass | PRACTITIONER | N/A |
| 19  | 2026-06-30 | Path traversal | File path traversal, traversal sequences stripped non-recursively | PRACTITIONER | N/A |
| 20  | 2026-06-30 | Path traversal | File path traversal, traversal sequences stripped with superfluous URL-decode | PRACTITIONER | N/A |
| 21  | 2026-06-30 | Path traversal |  File path traversal, validation of start of path | PRACTITIONER | N/A |
| 22  | 2026-06-30 | Path traversal | File path traversal, validation of file extension with null byte bypass | PRACTITIONER | N/A |
| 23  | 2026-07-9 | OS command injection | OS command injection, simple case | APPRENTICE | N/A |
| 24  | 2026-07-9 | OS command injection | Blind OS command injection with time delays | PRACTITIONER | N/A |
| 25  | 2026-07-9 | OS command injection | Blind OS command injection with output redirection | PRACTITIONER | N/A |
| 26  | 2026-07-9 | OS command injection | Blind OS command injection with out-of-band interaction | PRACTITIONER | N/A |
| 27  | 2026-07-9 | business logic vulnerabilities | Excessive trust in client-side controls | APPRENTICE | N/A |
| 28  | 2026-07-9 | business logic vulnerabilities | 2FA broken logic | PRACTITIONER | N/A |
| 29  | 2026-07-11 | Access control | Unprotected admin functionality | APPRENTICE | N/A |
| 30  | 2026-07-11 | Unprotected admin functionality with unpredictable URL | APPRENTICE | N/A |
| 31  | 2026-07-11 | Access control | User role controlled by request parameter | APPRENTICE | N/A |
| 32  | 2026-07-11 | Access control | User role can be modified in user profile | APPRENTICE | N/A |
| 33  | 2026-07-11 | Access control | Insecure direct object references | APPRENTICE | N/A |
| 34  | 2026-07-19 | file upload vulnerability | Remote code execution via web shell upload | APPRENTICE | N/A |
| 35  | 2026-07-19 | file upload vulnerability | Web shell upload via Content-Type restriction bypass | APPRENTICE | N/A |
| 36  | 2026-07-19 | file upload vulnerability | Web shell upload via path traversal | PRACTITIONER | N/A |
| 37  | 2026-07-11 | DOM-based XSS | DOM XSS in document.write sink using source location.search | APPRENTICE | N/A |
| 38  | 2026-07-11 | DOM-based XSS | DOM XSS in document.write sink using source location.search inside a select element | PRACTITIONER | N/A |
| 39  | 2026-07-11 | DOM-based XSS | IDOM XSS in innerHTML sink using source location.search | APPRENTICE | N/A |
| 40  | 2026-07-11 | Access control | URL-based access control can be circumvented | PRACTITIONER | N/A |
| 41  | 2026-07-11 | Access control | Method-based access control can be circumvented | PRACTITIONER | N/A |
| 42  | 2026-08-2 | SSRF | Basic SSRF against the local server | APPRENTICE | N/A |
| 43  | 2026-08-2 | SSRF | Basic SSRF against another back-end system | APPRENTICE | N/A |
| 44  | 2026-08-2 | SSRF | SSRF with blacklist-based input filter | PRACTITIONER | N/A |
| 45  | 2026-08-2 | SSRF | SSRF with filter bypass via open redirection vulnerability | PRACTITIONER | N/A |
| 46  | 2026-08-9 | API testing | Exploiting an API endpoint using documentation | APPRENReflected XSS into attribute with angle brackets HTML-encodedTICE | N/A |
| 47  | 2026-08-9 | API testing | Finding and exploiting an unused API endpoint | PRACTITIONER | N/A |
| 48  | 2026-08-9 | API testing | Exploiting a mass assignment vulnerability | PRACTITIONER | N/A |
| 49  | 2026-08-2 | GraphQL API | Accessing private GraphQL posts | APPRENTICE | N/A |
| 50  | 2026-08-2 | GraphQL API | Accidental exposure of private GraphQL fields | PRACTITIONER | N/A |
| 51  | 2026-08-2 | GraphQL API | Finding a hidden GraphQL endpoint | PRACTITIONER | N/A |
| 52  | 2026-09-6 | XSS | Reflected XSS into HTML context with nothing encoded | APPRENTICE | N/A |
| 53  | 2026-09-6 | XSS | Stored XSS into HTML context with nothing encoded | APPRENTICE | N/A |
| 54  | 2026-09-6 | XSS | DOM XSS in document.write sink using source location.search | APPRENTICE | N/A |
| 55  | 2026-09-6 | XSS | DOM XSS in innerHTML sink using source location.search | APPRENTICE | N/A |
| 56  | 2026-09-6 | XSS | DOM XSS in jQuery anchor href attribute sink using location.search source | APPRENTICE | N/A |
| 57  | 2026-09-6 | XSS | DOM XSS in jQuery selector sink using a hashchange event | APPRENTICE | N/A |
| 58  | 2026-09-6 | XSS | Reflected XSS into attribute with angle brackets HTML-encoded | APPRENTICE | N/A |
| 59  | 2026-09-13 |  XSS | Stored XSS into anchor href attribute with double quotes HTML-encoded | APPRENTICE | N/A |
| 60  | 2026-09-13 |  XSS | Reflected XSS into a JavaScript string with angle brackets HTML encoded | APPRENTICE | N/A |
| 61  | 2026-09-13 |  XSS | DOM XSS in document.write sink using source location.search inside a select element | PRACTITIONER | N/A |
| 62  | 2026-09-13 |  XSS | DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded | PRACTITIONER | N/A |
| 63  | 2026-09-13 |  XSS | Reflected DOM XSS | PRACTITIONER | N/A |
| 64  | 2026-09-13 |  XSS | Stored DOM XSS | PRACTITIONER | N/A |
| 65  | 2026-09-19 |  XSS | Reflected XSS into HTML context with most tags and attributes blocked | PRACTITIONER | N/A |
| 66  | 2026-09-19 |  XSS | Reflected XSS into HTML context with all tags blocked except custom ones | PRACTITIONER | N/A |
| 67  | 2026-09-19 |  XSS | Reflected XSS with some SVG markup allowed | PRACTITIONER | N/A |
| 68  | 2026-09-19 |  XSS | Reflected XSS in canonical link tag | PRACTITIONER | N/A |
| 69  | 2026-09-19 |  XSS | Reflected XSS into a JavaScript string with single quote and backslash escaped | PRACTITIONER | N/A |
| 70  | 2026-09-19 |  XSS | Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped | PRACTITIONER | N/A |
| 71  | 2026-09-19 |  XSS | Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped | PRACTITIONER | N/A |
| 72  | 2026-09-19 |  XSS | Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped | PRACTITIONER | N/A |





