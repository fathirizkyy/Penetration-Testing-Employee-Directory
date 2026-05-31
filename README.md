# Penetration Testing — Employee Directory

A penetration testing portfolio conducted on **Employee Directory**, a fullstack web application built with Laravel 12 that simulates an employee and asset management system.

This portfolio demonstrates a complete penetration testing workflow — from threat modeling to exploitation and documentation — performed on a real application I developed.

---

## Target Application

**Employee Directory** is a fullstack Laravel 12 application featuring:

- Employee Management (CRUD with search and pagination)
- Asset Management (CRUD with status and condition tracking)
- Dashboard with summary widgets and department pie chart
- Dark / Light / System theme support
- Admin authentication via Filaments

**Stack:** Laravel 12, Filament, Livewire, Alpine.js, MySQL

---

## Assessment Overview

| Item        | Detail                                                |
| ----------- | ----------------------------------------------------- |
| Tool        | Burp Suite Community Edition v2026.4.3                |
| Methodology | OWASP Testing Guide v4                                |
| Date        | May 29, 2026                                          |
| Total Tests | 5 scenarios                                           |
| Results     | 2 Vulnerable, 1 Partially Mitigated, 2 Not Vulnerable |

📄 [View Full Report](report/Pentest_Report_Employee_Directory.docx)

---

## Test Results Summary

| ID     | Scenario                                                        | Result                 |
| ------ | --------------------------------------------------------------- | ---------------------- |
| PT-001 | Information Disclosure via Response Headers                     | 🔴 Vulnerable          |
| PT-002 | Cookie Security — HttpOnly Flag Missing on XSRF-TOKEN           | 🔴 Vulnerable          |
| PT-003 | Cross-Site Scripting (XSS) via Search Input                     | 🟢 Not Vulnerable      |
| PT-004 | Insecure Direct Object Reference (IDOR) & Authentication Bypass | 🟢 Not Vulnerable      |
| PT-005 | Brute Force Login — Rate Limiting Check                         | 🟡 Partially Mitigated |

---

## Key Findings

**Vulnerable:**

- `X-Powered-By: PHP/8.3.30` exposed on every HTTP response
- `XSRF-TOKEN` cookie accessible via JavaScript (no HttpOnly flag)

**Positive Findings:**

- Filament authentication correctly redirects unauthenticated access
- Laravel Blade prevents XSS via automatic HTML escaping
- Livewire CSRF token mechanism indirectly prevents brute force automation
- `laravel-session` cookie correctly implements HttpOnly flag

---

## Repository Structure

```
pentest-employee-directory/
├── report/
│   └── Pentest_Report_Employee_Directory.docx
├── evidence/
│   ├── reconnaissance/
│   ├── exploitation/
│   └── results/
│
└── README.md
```

---

## Tools Used

| Tool                 | Version   | Purpose                                   |
| -------------------- | --------- | ----------------------------------------- |
| Burp Suite Community | v2026.4.3 | Proxy, HTTP interception, Intruder attack |
| Browser DevTools     | -         | Cookie analysis via document.cookie       |

---

## Related Portfolio

This pentest was conducted on the same application as my Vulnerability Assessment portfolio:
👉 [va-employee-directory](https://github.com/fathirizkyy/vulnerability-assessment-Employee-Directory)

---

## Author

**Nanda Fathi Rizky**
GitHub: [@fathirizkyy](https://github.com/fathirizkyy)
