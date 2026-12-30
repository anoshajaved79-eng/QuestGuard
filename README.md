# QuestGuard

**Manual QA Testing Project at SauceDemo**

**SkillMe Internship | Week 1**

A manual functional testing project focused on evaluating the core shopping workflow of [SauceDemo](https://www.saucedemo.com).

## Project Overview

QuestGuard covers the testing of an e-commerce shopping journey, from user login to order confirmation. The objective was to verify expected functionality, identify unexpected behavior, and document test results with supporting screenshots.

## Objectives

- Verify login and inventory functionality.
- Test product sorting and cart operations.
- Validate checkout information and required fields.
- Test successful and unsuccessful checkout scenarios.
- Identify, document, and report defects.

## Application and Test Environment

| Detail | Information |
|---|---|
| Application | SauceDemo |
| Testing Type | Manual Functional Testing |
| Operating System | Windows 10 Pro |
| Browser | Google Chrome 158.0.8127.88 (64-bit) |
| Test Account | standard_user |
| Test Cases | 15 |

## Test Execution Summary

| Result | Count |
|---|---:|
| Passed | 12 |
| Failed | 3 |
| Blocked | 0 |
| Total | 15 |
| Pass Rate | 80% |

## Defects Identified

### QG-BUG-01-Empty Cart Checkout

**Severity:** Medium | **Priority:** High

The application allowed checkout to continue with an empty cart. The checkout overview displayed a $0.00 total, and an order confirmation was generated.

### QG-BUG-02-Potential Postal-Code Validation Issue

**Severity:** Low | **Priority:** Low

The application accepted spaces-only and special-character-only postal-code inputs. The expected postal-code format requires confirmation because no specific format requirement was documented.

## Test Coverage

- Valid login
- Inventory display
- Product sorting
- Add and remove products
- Successful checkout
- Required-field validation
- Unusual postal-code inputs
- Empty-cart checkout
- Cancel checkout

## Project Structure

```text
QuestGuard/
│
├── README.md
├── Report/
│   └── QuestGuard_QA_Report.docx
│
└── Screenshots/
    ├── SS_01.png
    ├── SS_02.png
    └── ...
```

## Tools Used

- SauceDemo
- Google Chrome
- Microsoft Word
- Manual testing and screenshot documentation

## Testing Limitations

Testing was limited to manual functional testing on one browser and operating system. API, security, performance, database, and cross-browser testing were outside the project scope.
## Internship

This project was built during the remote [QA internship](https://www.skill-me-intern.in/internships/software-testing-qa?utm_source=github&utm_medium=readme&utm_campaign=project_readme) at [SkillMe](https://www.skill-me-intern.in/?utm_source=github&utm_medium=readme). Each weekly milestone was reviewed and approved by the SkillMe team.

[![SkillMe QA internship](https://img.shields.io/static/v1?label=SkillMe&message=QA%20internship&color=4f46e5)](https://www.skill-me-intern.in/portfolio.html?student_id=4491)

Verified Proof of Work: https://www.skill-me-intern.in/portfolio.html?student_id=4491

## Author

**Anosha Javed**  
Software Quality Assurance Intern  
Student of BS Information Technology 
SkillMe Internship - Week 1 Task
